# OpenAPI

A server's HTTP routes, described as an OpenAPI 3.1 document built from what the server declares:
each route's path and method, its request and response models, and their schemas, which pydantic
generates. The document is served, and written to the server's `generated/` folder with its config
schema. This area covers `mcp.route`, `mcp.schema`, `server.openapi`, `mcp.openapi_servers` and
`python -m kubed.mcp.generate`.

## Use cases

- A server declares `PUT /flows/{name}` with a request and a response model, and its OpenAPI
  document describes both, with no hand-written schema.
- A route whose body is a tool's arguments takes the tool's own input schema, so the route and the
  tool never drift apart.
- A client fetches `/openapi.json` and generates a client library from it.
- A person writing a config file adds its `$schema` line and gets autocomplete from the published
  `config.schema.json`.
- CI fails when a route or a config field changed and `generated/` wasn't regenerated.
- A release carries the server's `openapi.yaml` and `config.schema.json` as downloads.

## Neighbours

**OAS-1.** `mcp.custom_route` stays FastMCP's (APP-4), and a route declared with it is
served but not described. The config's JSON Schema is the [config](config.md)'s (CFG-15). The probes
are [health](health.md)'s, and they are described here like any route. Enforcing auth on a route is
[auth](auth.md)'s (AUTH-13), and a route's `security` describes it (OAS-9).

## Declaring a route

**OAS-2.** `mcp.route(method, path, *, body=None, body_required=True,
response=None, responses=None, errors=None, parameters=(),
media_type="application/json", tags=(), public=False, include_in_schema=True, mcp_tool=None, mcp_resource=None)` is a
decorator over `mcp.custom_route`. It serves the function as FastMCP serves a custom route, and
records the route in the server's own registry. Each `QuickMCP` has its own registry, so two servers
in one process never share routes.
- `method` is one HTTP method, or a list of them.
- `body` and `response` are each a pydantic model class, a type pydantic can describe
  (`list[Model]`), a JSON Schema dict, or `tool("<name>")` (OAS-4).
- `body_required` is the request body's `required`: `False` describes a body the handler may
  receive empty or absent, and the route still serves such a request as the handler answers it.
- `responses` maps a status code to `(description, model)` for any other answer, and `errors` maps a
  status code to a description of an answer whose body is the built-in `Error` model (OAS-6).
- A route's summary and description are its function's docstring: the first line, then the rest.
  Its `operationId` is the function's name.
- `mcp_tool` and `mcp_resource` name the route's MCP twin, written as `x-mcp-tool` and
  `x-mcp-resource` on the operation.
- Path parameters come from the path. `parameters` adds query and header parameters, each
  `kubed.mcp.openapi.Param(name, in_="query" | "header", schema=str, required=False,
  description=None)`. `media_type`
  is the body's, such as `multipart/form-data`.
- A function serving several methods has the `operationId` `<name>_<method>`. A method and path
  declared twice is a `ValueError`, and so is an `operationId` used twice.
- `include_in_schema=False` serves a route that the document leaves out: an admin page, a signed
  download, an alias of a described route. A WebSocket is APP-13's and is never described.

**OAS-3.** `mcp.schema(model)` registers a model the document describes even when no
route names it, such as one a raw JSON Schema dict refers to by `$ref`. It may be used as a class
decorator, and returns the class.

**OAS-4.** `kubed.mcp.openapi.tool(name)` is, as a `body`, the named tool's input
schema, and as a `response`, its output schema, each read with `get_tool` (APP-14), never with
`list_tools`, and written inline. Its `$defs` are lifted beside pydantic's and become components
(OAS-7). A tool `get_tool` doesn't
find fails the build, naming the route and the tool.

**OAS-5.** Every route is described or explicitly left out. A route served with
`mcp.custom_route`, and not through `mcp.route`, is left out, and the server logs one warning per
such route at start, on the logger `kubed.mcp.openapi`: `GET /plain is served but not described:
declare it with mcp.route, or pass include_in_schema=False`. A path is warned once however many
times serving starts, and with `server.openapi` false (OAS-16) the server warns nothing.

## The document

**OAS-6.** The document is OpenAPI 3.1.0:
- `info.title` is the server's name and `info.description` the distribution's summary (OAS-17).
  `info.version` is the server's version, and
  `0.0.0` in the written file (OAS-12). `info.license` is the distribution's license expression.
- `servers` is the list `mcp.openapi_servers` gave, else none (OAS-17, OAS-18).
- `paths` has one entry per described route, sorted by path, with Starlette's path converters
  stripped (`{id:int}` is `{id}`). HEAD isn't described.
- Each operation lists its responses: `response` as `200`, each of `responses` (a `201` is one of
  them), and each of `errors` with the `Error` schema.
- `Error` is a built-in model: `{"error": str, "detail": str | None}`.

**OAS-7.** `components.schemas` comes from pydantic in one call,
`TypeAdapter.json_schemas`, with `ref_template="#/components/schemas/{model}"`, over every type the
routes and `mcp.schema` name, `list[Model]` included. `mcp.schema`'s models are in serialization
mode. A request body is described in validation mode and a
response in serialization mode, so a model whose two modes differ appears as `<Name>-Input` and
`<Name>-Output`, as pydantic names them. A raw dict's and a tool's `$defs` are added under their
own names, their `#/$defs/` references repointed. Two schemas under one name are compared with
every `title` key removed, since FastMCP strips the titles pydantic keeps, so a model that a tool's
arguments and a route's response both use is one component. Two that still differ fail the build:
`schema <name> is defined twice`. A `$ref` to no schema fails it too:
`schema <name> is referenced but not defined`.

**OAS-8.** The document is built once, on its first request or its first write, and
kept until the server's routes change or `mcp.openapi_servers` is called (OAS-18).
It is a container singleton, `Inject[OpenAPI]`.

**OAS-9.** `components.securitySchemes` is derived from `mcp.auth`: a bearer scheme for a token
verifier, `openIdConnect` at `<issuer>/.well-known/openid-configuration` for OIDC, the union of its
parts, as alternatives, for a `MultiAuth`, and a bearer scheme for any other provider. A route with
`public=False` carries the server's schemes in `security`, and a public route, the probes and the
document's own routes carry `security: []`. A server with no auth has no `securitySchemes`,
`security: []` at the top level and no `security` on any operation. The document
describes the server's auth and enforces nothing itself. *(proposed)* Sign-in enforces it
([auth](auth.md), AUTH-13).

## The switch and what the document says

**OAS-16.** There is no `openapi` section. The one item is `server.openapi`, a `bool`,
default `True`, env `OPENAPI`, flag `--openapi` (CMP-11). With it false, the three routes OAS-11
names aren't served and the start warns of no route left out (OAS-5), and the routes a server
declared are still served. It means nothing on stdio, where nothing is served. A server that
serves its own document restates it with the default `False`, keeping `env='OPENAPI'` and
`arg='--openapi'` (CMP-11, CFG-3); with it on, the server's route fails the start (OAS-11). A
hooked `server` supplies it (CMP-6), and `OPENAPI_ENABLED` fails the load (CFG-21).

**OAS-17.** The document's `info.title` is the server's name and its
`info.description` the distribution's summary (OAS-15), and no setting changes either. `servers` is
left out, which OpenAPI reads as one server at `/`, relative to where the document is served, so it
is right behind any host or gateway. `OPENAPI_TITLE`, `OPENAPI_DESCRIPTION` and
`OPENAPI_SERVERS` fail the load (CFG-21).

**OAS-18.** A server mounted under a path gives the document its `servers` in code:
`mcp.openapi_servers(servers)`, a list of OpenAPI server objects, each a mapping with a string
`url`. It is `QuickMCP`'s own, as `mcp.route` is (APP-12). The list is copied, a second call
replaces the first, and `[]` leaves `servers` out again. The next document has it, one built
before the call included (OAS-8). A `str`, anything else that isn't a sequence, or an item that
isn't a mapping is a `TypeError`, and an item without a string `url` is a `ValueError`:
`openapi_servers: item 0 has no 'url'`. Once serving has started (`run()`,
`mcp.server.http_app()` or the lifespan entered), it is a `RuntimeError`:
`the OpenAPI servers are fixed once serving starts: call mcp.openapi_servers before run() or http_app()`.
With it, `servers` is the list, else none (OAS-17).

## Serving and writing

**OAS-11.** With `server.openapi` (OAS-16), every server serves,
without auth:
- `GET /openapi.yaml`, `application/yaml`;
- `GET /openapi.json`, `application/json`;
- `GET /config.schema.json`, the config's JSON Schema (CFG-15) as the server composed it, its
  components' sections included, `application/schema+json`.

A `GET` declared with `mcp.route` on one of the three paths fails at declaration (OAS-2), and any
other route served there fails the start, with a `ValueError` naming it and `server.openapi`, as
the built-in owns them.

**OAS-12.** `python -m kubed.mcp.generate APP --write [--out generated]` writes the
server's generated files into its `generated/` folder:
- `openapi.yaml`, the document with `info.version` `0.0.0`, so the file changes only when the routes
  or models do;
- `config.schema.json`, the config's JSON Schema, with an `$id` of the file's raw GitHub URL on
  the default branch (`HEAD`), when the distribution's metadata names a GitHub `Repository` URL. A
  relative `--out` replaces `generated` in that URL.

`APP` is `module:attribute`, a `QuickMCP` or a callable that returns one. While it loads,
`sys.argv[1:]` is empty, so a module-level server built from it reads none of the command's flags.
`--config FILE` is the `CONFIG_FILE` it loads with (CFG-17), so a server can describe its auth. It
only reaches a server that reads `os.environ`. `--check` writes nothing: it exits 0
when every file matches, and 1 with a unified diff when one differs or is missing, or when the
folder holds a file the command doesn't write. A file it can't
read is exit 2. Everything in `generated/` is written by this command and never by hand.

**OAS-13.** A config file names its schema with `$schema`, the raw GitHub URL of
`generated/config.schema.json` on the default branch, or a release's asset for a pinned version
(OAS-14). The config loader ignores a top-level `$schema` key, and the config's JSON Schema
(CFG-15) declares `$schema` as a string property of its root, so a file that names its schema
validates against it.

**OAS-14.** *(proposed)* A server's release attaches every file in `generated/` to its GitHub
release as a download. The server's own publish workflow does it, after the version is tagged and
after `--check` passes on the tagged commit.

## The distribution

**OAS-15.** `QuickMCP(..., distribution=None)` names the server's Python distribution.
The server's version is FastMCP's `version=` when given, else the distribution's, else `0.0.0`.
`QuickMCP` hands it to FastMCP, so `initialize`, `/health` (HLT-4) and `info.version` all name it,
and none names FastMCP's own. The distribution's summary is `info.description`'s default, its
license is `info.license`, and its `Repository` URL gives `config.schema.json` its `$id`. With no
distribution installed, those are left out. `Cli` takes its own `distribution` for `--version`
(CLI-6).

## Not now

- **Validating a request body against its model in the route wrapper.** A route parses its own
  body; a typed handler is a later step.
- **Entry-point discovery of servers.** `APP` is named on the command line.
