# Docs generation

A server's reference pages, written from the server itself: its tools, its config and its HTTP
routes. The pages live in the server's wiki and are checked in CI like the generated files. This
area covers `python -m kubed.mcp.docs`.

## Use cases

- A person browsing the wiki reads every tool's arguments, every config field with its env var and
  flag, and every route with a curl line that runs as written, all current with the code.
- A page carries hand-written notes below its generated part, and regenerating keeps them.
- CI fails when a page is stale.
- A server adds a page of its own, such as one page per action, through the same command.

## Neighbours

**DOC-1.** The tools are FastMCP's, read with `get_tool` as registered (APP-14). The config's
schema is CFG-15's. The routes are the OpenAPI document's ([openapi](openapi.md), OAS-6).

## The pages

**DOC-2.** `python -m kubed.mcp.docs APP --write --wiki <dir>` writes:
- `Tools.md`: every tool the server registered, named by FastMCP's provider listing and read with
  `get_tool`, or as listed when it is disabled; never listed with `list_tools`, which is shaped per
  caller: its name, description and each argument's type, default and description, the resource
  tools of a plugin or a library among them. An argument that holds a model is followed by that
  model's fields, written as `arg.field`, `arg[].field` for a list's items and `arg.*.field` for a
  map's values, every model of a union with its own rows, each naming the model when there is more
  than one;
- `Configuration.md`: every config item at any depth: its path, env var, flag, type, default,
  whether it is sensitive, and its description. The fields of a list's items are under
  `<path>[].`, those of a map's values under `<path>.*.`, and every model of a union has its
  fields, each row naming the model it belongs to when there is more than one;
- `Endpoints.md`: a `sh` block that sets `URL`, and `TOKEN` when a route needs auth (DOC-7);
  then every described route: its method and path, summary, a curl line (DOC-8), its path, query
  and header parameters, its responses, and a section per schema.

- `Resources.md`, for a server that has a [resource library](resources.md): each
  library's scheme, collections, items and specials, with what each does (RES-15).

`APP` and `--config` are OAS-12's.

**DOC-3.** Each page, a `--pages` writer's too, opens with a line naming its source and the
command that wrote it. After its generated part, the page appends `<wiki>/notes/<Page>.notes.md`
when that file exists, after a `---` line. The `.notes.md` suffix keeps a GitHub wiki from serving
the notes file as the page.

**DOC-4.** `--check` writes nothing and exits 1, listing each stale page, when a page differs from
what `--write` would write, and 0 otherwise.

**DOC-5.** `--pages module:attribute`, repeatable, names extra page writers, each a function
`(server, document) -> {filename: text}`, given the server and its OpenAPI document. Their pages
are written, checked and followed by their notes like the others. A page named like a built-in
page, or like another writer's, and a writer that raises, exit 2.

**DOC-6.** A server with a resource library gets the `Resources.md` page of DOC-2, and one with
none gets no such page. The resource tools are on `Tools.md` with a plugin or a library. The page
opens with the source `the server's resource libraries` (DOC-3), and is written, checked and
followed by its notes as the others are (DOC-3, DOC-4). A `--pages` writer that returns
`Resources.md` beside a library exits 2 (DOC-5).

## The curl lines

**DOC-7.** The Endpoints page opens with a `sh` block that sets `URL` to `http://localhost:`, the
server's `server.port`, and the first relative url the server gave `openapi_servers`, without its
trailing `/`. When any route needs auth, the block also sets `TOKEN`, a placeholder to replace.

**DOC-8.** A route's curl line runs as written once that block has run. It fills each path
parameter and sends each required query and header parameter, `Authorization: Bearer $TOKEN` when
the route needs auth, and its JSON body with `--json`. A value is the schema's default, const,
first enum value or first example, and an object's is made of its required fields' values. A
parameter with no value takes one of its type. The body is the body model's own example, else its
required fields' values, and when a required field has no value the line sends no body.
