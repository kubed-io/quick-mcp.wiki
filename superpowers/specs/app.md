# App

`QuickMCP`: the object a server's factory builds, what it passes through to FastMCP, and how it
runs. This area covers `kubed/mcp/app.py`: `QuickMCP`, `mcp.auth` and `run()`.

## Use cases

- A server's `create_app(settings)` builds a `QuickMCP`, registers its recipes and its tools, and
  returns it; its `main()` calls `run()`.
- A tool author writes `@mcp.tool`, `@mcp.resource` and `@mcp.prompt` exactly as on FastMCP.
- A server serves HTTP routes beside MCP, a health probe or its OpenAPI document, with
  `@mcp.custom_route`, and reshapes what it lists with `mcp.add_transform`.
- A server calls `run()` with nothing: it serves as the config's `transport` and `server` section say, set by
  `TRANSPORT`, `--port` or the file, or, for `server`, by a hook from the server's own config (CMP-6).
- A server's auth is built from its config after construction and set as `mcp.auth`, by the server
  or by one of its components.
- A server serves its plugin folder, skills, commands and agents, with `mcp.add_plugin(PLUGIN_DIR)`.
- A server reaches FastMCP for what `QuickMCP` does not cover through `mcp.server`.

## Neighbours

**APP-1.** Recipes, lifetimes and `Inject[T]` are the [container](container.md)'s. What a plugin
serves and how is the [plugins](plugins.md) area's. The names
re-exported from FastMCP are the [facade](facade.md)'s, and the FastMCP pin is the
[package](package.md)'s (PKG-9). The config and its loading are [config](config.md)'s (CFG), and the
components and the built-in sections [components](components.md)' (CMP). A server's own sections and
its logging configuration belong to that server, but for the root logger's level (APP-9).

## The object

**APP-2.** `QuickMCP(name, *, loaded=None, sections=None, components=None, hooks=None, config=None,
argv=None, environ=None, header_prefix=None, distribution=None, **fastmcp_options)` builds one
FastMCP server, named `name`, with `fastmcp_options` passed through unchanged but for `version`,
which is filled in when not given (OAS-15). `header_prefix`
names the server's own headers (DLV-16). `distribution` names the Python distribution the server
describes itself from (OAS-15), and `mcp.distribution` reads it back. `mcp.server` is that
instance, public, for what `QuickMCP` does not cover.
`QuickMCP` wraps FastMCP and never subclasses it.

`mcp.auth` is the server's auth provider, `mcp.server.auth`, and None serves without auth. It may be
set after construction, by the server or a component's `register`, until serving starts. Serving
starts when `run()` is called, the HTTP app is built (`mcp.server.http_app()`, which FastMCP's own
HTTP run calls too) or the lifespan is entered, and stays started: FastMCP reads `auth` only when
it builds the HTTP app. Setting it after that is a `RuntimeError`, `auth is fixed once serving
starts: set mcp.auth before run() or http_app()`. An `auth` option still sets it at construction.

**APP-3.** `sections` registers the server's config sections (CFG-2, CFG-3), and `config`, when
given, is the config's values in code (CFG-17). `components` are the server's components (CMP-2),
and `hooks` supply built-ins' sections (CMP-6). `mcp.config` is the loaded config, read-only, from
construction on (CFG-11). `argv` is the server's flags and `environ` its env vars (CFG-8): with
`argv=None` no flag is read, and with `environ=None` env vars come from `os.environ`. Passing
either with `config` is a `TypeError`. `mcp.config_sources` is the record of where each item came
from (CFG-12). `loaded` is a config `load_config()` loaded, and the server is built from it
(CFG-18): passing it with `sections`, `components`, `hooks`, `config`, `argv` or `environ` is a
`TypeError`.

**APP-4.** `mcp.prompt`, `mcp.add_middleware`, `mcp.add_provider`, `mcp.add_extension`,
`mcp.add_transform` and `mcp.custom_route` are FastMCP's own methods of `mcp.server`, so each takes
what FastMCP takes and a decorator returns the function it was given. `mcp.resource` has FastMCP's
signature and passes what it is given through to `mcp.server.resource`, except that it refuses
`prompt://`, `agent://` and `rule://` once the server has a plugin (PLUG-72), and any scheme a
registered library serves (RES-5). `mcp.tool` has FastMCP's
signature and passes what it is given through to `mcp.server.tool`, except that it refuses
`list_resources` and `read_resource` once the server has a plugin or a library (DLV-7).

**APP-5.** The lifespan `QuickMCP` gives FastMCP does this on every entry:
1. marks serving as started (APP-2);
2. logs the config's boot line (CFG-11);
3. starts each component in order, the built-ins first (CMP-3);
4. marks the server started, once every start has returned, which `/started` and `/ready` read
   (HLT-3, HLT-5);
5. runs a `lifespan` option as the server's own lifespan;
6. marks the server no longer started, then stops the started components in reverse;
7. runs the container's shutdown (DI-10) last.

The container's shutdown runs also when a start or the lifespan fails. A start that fails stops the
components already started, the server's own lifespan doesn't run, and the boot fails with its
error.

Serving starts with FastMCP's session-state store already loaded, so a session's first request
doesn't load it: FastMCP warms it itself when its lifespan starts (4.2.8 on, quick-mcp's floor).

**APP-6.** `QuickMCP` puts one middleware of its own on the server, ahead of any passed as an option
or added later. Only the call metrics (TEL-16) come before it, when `otel` is on, so they record
what the client received. A `resources/read`'s slot opens earlier still, at FastMCP's low-level
server (APP-19), and is torn down here, inside the metrics, as every other call's is. This
middleware opens the per-call slot transients are kept in (DI-8), so every middleware and handler
inside it sees the same call.

**APP-19.** FastMCP asks every provider for a `resources/read`'s address before its middleware
runs. So, for a `resources/read` alone, `QuickMCP` opens the request's call slot (APP-6), resolves
its inputs (DLV-3), opens its pin (PLUG-51) and takes its gateway prefix off (GW-4), in that order,
before FastMCP looks the address up. The middleware that does this for every other request shares
what is open. A request made inside the read opens its own call slot, as it does anywhere else, and
shares the rest. A read made inside another request, through the `read_resource` tool or
`ctx.read_resource`, is looked up by FastMCP as sent: the middleware takes its prefix after the
lookup, so a prefixed address misses there, and the read is still served.

The scopes open in a middleware of FastMCP's low-level server, reached through the private
`mcp.server._mcp_server`, right after FastMCP's own `FastMCPServerMiddleware`, where the request's
HTTP request and session are bound. Without that server, its `middleware` list, or FastMCP's
middleware in it, one warning is logged on `kubed.mcp._seam`, naming only the error's type when
there is one. The read is then served with the scopes the middleware opens, and FastMCP's lookup
pins and resolves on its own. A `QuickMCP` mounted on another server is reached through a provider,
never its low-level server, and its lookup pins on its own too.

**APP-13.** `mcp.websocket_route(path, endpoint, *, name=None)` serves a Starlette WebSocket
endpoint at `path` on the HTTP app, beside the custom routes. *(proposed)* It takes `public=False`
too, and sign-in checks it unless `public=True` ([auth](auth.md), AUTH-16). `path` is used as given,
as `custom_route`'s is, so a prefix is the caller's to put in it. It is one of three places
`QuickMCP` touches FastMCP's private route list, which has no public way to add a WebSocket route;
the other two read the routes served with `custom_route`: the OpenAPI document's, to warn of those
it leaves out (OAS-5), and the health built-in's start, to refuse a route on a probe's path (HLT-6).
Nothing is served on stdio.

**APP-14.** `await mcp.get_tool(name)` is FastMCP's own, passed through: the tool as registered, with
its full schema and none of what a caller is shown, or None. It is never built from `list_tools`,
which is shaped per caller. An injected parameter is not in its schema (DI-14).

**APP-12.** `mcp.add_plugin(address, *, namespace=None)` serves a plugin and returns it (PLUG-2,
PLUG-3), `mcp.add_loader(loader)` registers a loader for its schemes (PLUG-9), and `mcp.plugins` is
the tuple of plugins served, in the order added (PLUG-4). They are `QuickMCP`'s own, not FastMCP's.
`mcp.add_library(library)` serves a resource library instance and returns it, and `mcp.libraries` is
the tuple of the library classes served, in the order added (RES-4). `mcp.binary_pointer(fn)` says where a
binary's link is listed (DLV-6).
`mcp.delivery_default(fn)` sets a client's defaults from its `clientInfo` (DLV-14).
`mcp.add_client(name, *, client_info=(), user_agent=())` names a client the server knows, and
`mcp.ignore_client(*names)` skips a gateway's own `clientInfo` name (CLT-9).
`mcp.instructions(fn)` writes the instructions per request (DLV-11).
`mcp.route(method, path, ...)` serves a described route (OAS-2) and `mcp.schema(model)` registers a
model the OpenAPI document describes (OAS-3). `mcp.openapi_servers(servers)` gives the
document its `servers` (OAS-18). `mcp.store_prefix` is the base prefix of everything the server
keeps (STO-21).

## Running

**APP-7.** `run()` reads the config's `transport`, the `server` section off stdio (APP-17), and the
`logging` section (LOG-2), as the config loaded them at construction.

SIGTERM, Kubernetes' stop, is a clean stop on both transports: on the main thread, with SIGTERM's
handler the default, `run()` has it unwind the serving, so every component's stop runs, and `run()`
returns. The previous handler is put back when it does. uvicorn's graceful stop is unchanged.
Without this, uvicorn raises SIGTERM again inside FastMCP's lifespan and the process dies with -15
before any stop runs.

**APP-8.** `mcp.run(**http_options)` takes no serving settings of its own. A `transport`, `host`,
`port`, `log_level` or `show_banner` in `http_options` is a `TypeError` before anything runs, and
serving hasn't started. It names the key and where it is set: `run() takes no 'port': set
server.port in the config (PORT, --port, a server: file key) or through hooks={'server': ...}`,
or for `show_banner`, `run() takes no 'show_banner': no banner is ever printed`. A `log_level` says
`run() takes no 'log_level': set logging.level in the config (LOG_LEVEL, --log-level, a logging:
file key) or through hooks={'logging': ...}`. A `uvicorn_config` holding
`timeout_graceful_shutdown` is the same `TypeError`: `run() takes no
uvicorn_config['timeout_graceful_shutdown']: set server.graceful_timeout in the config
(GRACEFUL_TIMEOUT, --graceful-timeout, a server: file key) or through hooks={'server': ...}`. So
is one holding `log_config` or `log_level`, which names `logging.level` as above.
Serving starts when it is called, so `mcp.auth` is fixed from then on (APP-2).

**APP-9.** Before serving, `run()` sets logging up as LOG-3's embedded clause says: the root
logger's level from `logging.level`, a handler only on a root that has none, and the libraries'
loggers made to propagate to root. Nothing is set on logging at construction.

**APP-10.** On `stdio`, `run()` serves with `transport="stdio"` and `show_banner=False`, and nothing
else. On any other transport it serves with that transport, `host`, `port` and `show_banner=False`,
plus `http_options`. Its `uvicorn_config` is the caller's, with `timeout_graceful_shutdown` set to
`graceful_timeout` and `log_config` None (APP-16). Its `middleware` is the listen-ender (APP-15)
first, then the caller's. The rest of `http_options`, such as `path`, is unchanged. No banner is
ever printed, so FastMCP never asks PyPI for a newer release at start.

**APP-11.** `run()` never passes a log level to FastMCP: given one, FastMCP's run puts its own
handlers back on the `fastmcp` logger, undoing APP-9's setup. It also stops that logger propagating,
for the life of the process.

**APP-15.** On HTTP, open `subscriptions/listen` streams end cleanly when the server begins to stop,
on a stop signal: each gets a complete response with an empty final body, and nothing is logged
above DEBUG for it. Every other request keeps `graceful_timeout` seconds to finish. A request still
running past `graceful_timeout` is cancelled, and uvicorn logs it. A stop by signal ends listen
streams at once; a programmatic stop waits up to `graceful_timeout` for them. The listen-ender
hooks uvicorn's signal handler, so a stop made by setting `should_exit` directly leaves open
listen streams to uvicorn, which waits out the full `graceful_timeout` while one is open. A server
that stops itself in code can set `graceful_timeout` lower.

**APP-20.** `mcp.stopping` is an `asyncio.Event` that is set when the server begins to
stop on HTTP: at the stop signal that ends APP-15's listen streams and answers every waiting read
(RES-21), before uvicorn drains. A server's own long poll, such as a `custom_route` that waits for a
change, waits on it beside its own wait and answers at the stop, so it holds the drain no longer
than a listen stream does. It is read in the server's event loop, a route's or a tool's: read with
no running loop it raises `RuntimeError`, and read after the stop it is already set. Each `run()`
starts it unset. On stdio nothing sets it, since stdio has no drain, and neither does a stop made
by setting uvicorn's `should_exit` directly (APP-15).

**APP-16.** `run()` passes uvicorn `log_config=None` (LOG-3), and reads the level from
`logging.level` (LOG-2).

**APP-17.** `run()` reads the top-level item `transport` and logging (LOG-2), and, on
a transport other than `stdio`, the `server` section's `host`, `port` and `graceful_timeout`
(CMP-10, CMP-11): on `stdio` it reads nothing of `server`. It serves as APP-10 says with those.
APP-10 and APP-15's `graceful_timeout` is `server.graceful_timeout`.

**APP-18.** The `TypeError` of APP-8 names the `server` section for `host`, `port` and
`graceful_timeout`, and for `transport` says `run() takes no 'transport': set transport in the
config (TRANSPORT, --transport, a transport: file key)`, with no hook, since none reaches it
(CMP-12).
