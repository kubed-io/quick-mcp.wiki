# App

`QuickMCP`: the object a server's factory builds, what it passes through to FastMCP, and how it
runs. This area covers `kubed/mcp/app.py`: `QuickMCP`, `Serving` and `run()`.

## Use cases

- A server's `create_app(settings)` builds a `QuickMCP`, registers its recipes and its tools, and
  returns it; its `main()` calls `run()`.
- A tool author writes `@mcp.tool`, `@mcp.resource` and `@mcp.prompt` exactly as on FastMCP.
- A server serves HTTP routes beside MCP, a health probe or its OpenAPI document, with
  `@mcp.custom_route`, and reshapes what it lists with `mcp.add_transform`.
- A server whose config holds its run settings passes nothing to `run()`; a server that keeps them
  apart, as an argparse `Namespace`, passes them to `run(args)`.
- A server serves its plugin folder, skills, commands and agents, with `mcp.add_plugin(PLUGIN_DIR)`.
- A server reaches FastMCP for what `QuickMCP` does not cover through `mcp.server`.

## Neighbours

**APP-1.** Recipes, lifetimes and `Inject[T]` are the [container](container.md)'s. What a plugin
serves and how is the [plugins](plugins.md) area's. The names
re-exported from FastMCP are the [facade](facade.md)'s, and the FastMCP pin is the
[package](package.md)'s (PKG-9). A server's config schema, its loader and its logging configuration
belong to that server.

## The object

**APP-2.** `QuickMCP(name, *, sections=(), config=None, argv=None, environ=None,
header_prefix=None, **fastmcp_options)` builds one FastMCP server, named `name`, with
`fastmcp_options` passed through unchanged. `header_prefix` names the server's own headers
(DLV-16). `mcp.server` is that instance, public, for what `QuickMCP` does not cover. `QuickMCP`
wraps FastMCP and never subclasses it.

**APP-3.** `sections` registers the server's config sections (CFG-2, CFG-3), and `config`, when
given, is the config's values in code (CFG-17). `mcp.config` is the loaded config, read-only, from
construction on (CFG-11). `argv` is the server's flags and `environ` its env vars (CFG-8): with
`argv=None` no flag is read, and with `environ=None` env vars come from `os.environ`. Passing
either with `config` is a `TypeError`. `mcp.config_sources` is the record of where each item came
from (CFG-12).

**APP-4.** `mcp.prompt`, `mcp.add_middleware`, `mcp.add_provider`, `mcp.add_extension`,
`mcp.add_transform` and `mcp.custom_route` are FastMCP's own methods of `mcp.server`, so each takes
what FastMCP takes and a decorator returns the function it was given. `mcp.resource` has FastMCP's
signature and passes what it is given through to `mcp.server.resource`, except that it refuses
`prompts://` and `agents://` once the server has a plugin (PLUG-72). `mcp.tool` has FastMCP's
signature and passes what it is given through to `mcp.server.tool`, except that it refuses
`list_resources` and `read_resource` once the server has a plugin (DLV-7).

**APP-5.** A `lifespan` option runs as the server's lifespan, and the container's shutdown (DI-10)
runs after it ends, also when it fails.

**APP-6.** `QuickMCP` puts one middleware of its own on the server, ahead of any passed as an option
or added later. Only the call metrics (TEL-16) come before it, when `otel` is on, so they record
what the client received. It opens the per-call slot transients are kept in (DI-8), so every
middleware and handler inside it sees the same call.

**APP-13.** `mcp.websocket_route(path, endpoint, *, name=None)` serves a Starlette WebSocket endpoint
at `path` on the HTTP app, beside the custom routes. `path` is used as given, as `custom_route`'s
is, so a prefix is the caller's to put in it. It is the one place `QuickMCP` touches FastMCP's
private route list, which has no public way to add a WebSocket route. Nothing is served on stdio.

**APP-14.** `await mcp.get_tool(name)` is FastMCP's own, passed through: the tool as registered, with
its full schema and none of what a caller is shown, or None. It is never built from `list_tools`,
which is shaped per caller. An injected parameter is not in its schema (DI-14).

**APP-12.** `mcp.add_plugin(address, *, namespace=None)` serves a plugin and returns it (PLUG-2,
PLUG-3), `mcp.add_loader(loader)` registers a loader for its schemes (PLUG-9), and `mcp.plugins` is
the tuple of plugins served, in the order added (PLUG-4). They are `QuickMCP`'s own, not FastMCP's.
`mcp.binary_pointer(fn)` says where a binary's link is listed (DLV-6).
`mcp.delivery_default(fn)` sets a client's defaults from its `clientInfo` (DLV-14).
`mcp.instructions(fn)` writes the instructions per request (DLV-11).

## Running

**APP-7.** `Serving` is a `Protocol` of three read-only attributes: `transport`, `host` and `port`.
They are the only serving settings `QuickMCP` reads; besides them it reads only the config's
`telemetry` (see [telemetry](telemetry.md), TEL-2), never the rest of a config. A pydantic settings
model with those fields satisfies it, and so does an `argparse.Namespace` that has them, whatever else
either holds.

**APP-8.** `mcp.run(serving=None, **http_options)` reads its `Serving` from `serving`, or from
`mcp.config` when `serving` is None and the config has all three attributes. Otherwise it refuses
with a `TypeError` before anything runs.

**APP-9.** Before serving, `run()` removes every handler on the `fastmcp` logger and makes it
propagate, so FastMCP's records reach whatever handlers the server configured. It sets no level.

**APP-10.** On `stdio`, `run()` serves with `transport="stdio"` and `show_banner=False`, and
nothing else. On any other transport it serves with that transport, `host`, `port` and
`show_banner=False`, plus `http_options` unchanged (`path`, `middleware`, `uvicorn_config`).
No banner is ever printed, so FastMCP never asks PyPI for a newer release at start.

**APP-11.** `run()` never passes a log level to FastMCP, even when its `Serving` holds one. Given
one, FastMCP's run puts its own handlers back on the `fastmcp` logger and stops it propagating,
undoing APP-9 for the life of the process. The level is the server's logging's to set.
