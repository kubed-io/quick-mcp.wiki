# QuickMCP, the container and the facade: design

> **History.** Shipped in 0.1.0. Approved by Dr K, and built on main, `kubed.mcp.skills` lifted from
> selenium-flow#194 last. What it asked for now lives in the living spec: [app](../specs/app.md)
> (APP-2 to APP-10), [container](../specs/container.md) (DI-2 to DI-16),
> [facade](../specs/facade.md) (FAC-2 to FAC-9), [skills](../specs/skills.md) (SKL-1 to SKL-23)
> and [package](../specs/package.md) (PKG-9, PKG-21).
> **Overtaken:**
> - `kubed.mcp.skills` is not "the supported skills API with sf's overrides" for a server to call:
>   it is the serving rules a plugin layer applies, and re-exports only `Skill` (FAC-7, SKL-1).
>   A server will register a plugin, not skills; until that layer lands, `serve()` composes them
>   (SKL-4). The provider serves any catalogue, nested paths included, and derives its folders
>   per request (SKL-2, SKL-3);
> - a factory is wired by its annotations, so the `lambda settings: Grid(...)` example cannot be;
>   a factory names its types, `def grid(settings: Settings) -> Grid` (DI-3);
> - `run()` also takes the HTTP transport's own options, `path`, `middleware` and
>   `uvicorn_config`, which both servers pass today (APP-10);
> - `end_session` is awaited, because a session's teardown is (DI-7), and a value's sessions
>   share one idle clock, the shortest `ttl` among them (DI-7);
> - the facade names more than the table below: `Serving`, `Tool`, `PromptsAsTools`,
>   `InputRequiredPromptResult`, the five JSON-RPC error codes, `types` (the SDK's `mcp_types`),
>   `get_context`, `get_http_request`, and a `snapshot` hook on `request_values()` (FAC-2, FAC-9).
> Since then: `serving` is `server`, `store.url` is `store.engine` beside the `redis` section, and
> the `tasks`, `openapi` and `health` sections are code arguments or `server.openapi` (0.10.0,
> CFG-21). Read the body as history; the spec has the present.

## Why

selenium-flow and mcp-kb are both built straight on FastMCP, and keep the same protocol details
level by hand. Phase 2 makes `kubed-mcp` their one route to FastMCP. The servers stop importing
`fastmcp`, depend on `kubed-mcp` for it, and gain three things through it:

- an object built by a factory, `QuickMCP`;
- a small inversion-of-control container that builds what the servers now build by hand;
- one injection spelling for tools, `Inject[T]`.

Nothing here is speculative. Every part names the code in selenium-flow (sf) or mcp-kb (kb) that it
replaces. What has no such code is under [Not now](#not-now).

## Decided

| # | Decision | Why |
|---|---|---|
| D1 | The class is `QuickMCP`: `mcp = QuickMCP("selenium-flow")` | mirrors `FastMCP("…")`; `App` clashes with MCP Apps (`fastmcp.apps`, sf `mcp/apps.py`) |
| D2 | It wraps FastMCP and never subclasses it; `mcp.server` is the FastMCP instance, public as an escape hatch | `FastMCP` has five bases; FastMCP's documented seams are small bases (Provider, Middleware, ServerExtension); both servers already wrap |
| D3 | Tools inject with `Inject[T]`, which is `Annotated[T, Depends(lookup(T))]` | FastMCP's own DI does the per-call work and hides the parameter from the schema; a direct call with explicit arguments needs no container |
| D4 | No autowiring by type | an unregistered pydantic type would silently become a required tool argument |
| D5 | Our own container, about 60 lines, on FastMCP's DI | FastMCP's DI lacks lifetimes beyond one call and test overrides; no library has a session that fits stateless MCP |
| D6 | Three lifetimes: singleton, session, transient. Transient is once per call; there is no fourth "request" lifetime | each replaces code below; FastMCP already caches a dependency for one call |
| D7 | Keys are types; a name key waits for the first entry-point group | every use case below is a type; ruling 6's names belong to entry points, of which there are none yet |
| D8 | The server supplies its resolved config; `run()` reads only the `Serving` protocol | the loaders differ by design (sf's 1037-line `config.py`, kb's `config.schema.json`); only four settings are shared |
| D9 | No deprecated FastMCP name is re-exported; quick-mcp owns the FastMCP pin, floor 4.2 | `Annotated` injection and `fastmcp.skills` need 4.2; `SkillProvider` goes in 4.3 |
| D10 | Skills are strict | sf's only skill passes; the lenient path hid mistakes |
| D11 | Zero entry-point groups | no implementation lives outside the server that uses it (ruling 7) |

## The public API

```python
from kubed.mcp import QuickMCP, Inject

def create_app(settings: Settings) -> QuickMCP:
    mcp = QuickMCP("selenium-flow", config=settings, instructions=..., auth=...)
    mcp.singleton(Grid, lambda settings: Grid(settings.grid.url))
    mcp.singleton(Actions)                       # built from its typed __init__
    mcp.transient(Caller, clients.caller)        # once per call
    tools.register(mcp)
    return mcp

@mcp.tool                                        # in tools.register
async def navigate(url: str, actions: Inject[Actions]) -> dict:
    ...                                          # schema: {"url": ...} only

def main(argv=None):
    create_app(config.load(argv).settings).run()
```

### `QuickMCP`

- **`QuickMCP(name, *, config=None, **fastmcp_options)`.**
  - It builds the FastMCP instance with the options passed through.
  - It registers `config` as a singleton under its own type.
  - It adds the per-call middleware.
- **`mcp.tool`, `mcp.resource`, `mcp.prompt`, `mcp.add_middleware`, `mcp.add_provider`,
  `mcp.add_extension`:** FastMCP's own, passed through unchanged.
- **`mcp.singleton(T, factory=None)`, `mcp.session(T, factory=None, *, by, ttl)`,
  `mcp.transient(T, factory=None)`:** register a recipe. With no factory, `T` itself is the factory.
- **`mcp.override(T, value)`:** replaces what `T` resolves to, for tests. It's FastAPI's
  `dependency_overrides`.
- **`mcp.run(serving=None)`:**
  - reads transport, host, port and log level from `serving`, or from the config when `serving` is None;
  - removes FastMCP's logging handlers so the server's own logging rules (both servers do this today);
  - runs with `show_banner=False`.
- **`mcp.server`:** the FastMCP instance, for what the facade doesn't cover.

### `Inject[T]` and `lookup`

- **`Inject[T]`** is `Annotated[T, Depends(lookup(T))]`. In `def` lines it reads as `T` to type
  checkers.
- **`lookup(T)`** returns one stable resolver per key, so FastMCP's per-call cache dedupes it. It
  resolves through the `QuickMCP` that is serving the call.
- **It works in tools, resource templates and prompts,** and through sf's `_forwarding` wrapper
  (spiked).
- **Outside MCP,** the function is a plain function: pass the argument and nothing is resolved.
- **A client that sends an injected name** is refused by FastMCP as an unexpected argument (spiked).

### The container

- **Recipes:** a key maps to a factory, a lifetime and, for a session, the key it's keyed by.
- **Building:** a factory's parameters whose annotations are registered keys are built first. Other
  parameters must have defaults. Constructors run here, never in server code.
- **Lifetimes:**
  - **singleton:** built once per `QuickMCP`, on first use.
  - **session:** built once per value of `by`, which is itself a registered key, for example sf's
    workspace name. It's kept until `ttl` passes without use, or until `mcp.end_session(by_value)`.
    It lives in process only.
  - **transient:** built once per call. The per-call slot is a `ContextVar` set by QuickMCP's
    middleware, not FastMCP's private `_request_state`. A transient built as a nested dependency
    shares the slot (the spike found uncalled-for's cache misses that case).
- **Order rule:** a longer lifetime never depends on a shorter one. A singleton that asks for a
  transient is refused when it's built, with both keys named.
- **Async:**
  - a factory may be sync or async;
  - a factory that is an async context manager is entered on build and exited on teardown, which covers
    sf's `monitor.start()` / `collector.start()` pairs;
  - teardown runs at server shutdown for singletons, and at session end for sessions, in reverse
    creation order.

### Config

- **The server owns its schema, sources and resolution.** sf's `config.load`, kb's `load_config` and
  `config.schema.json` stay as they are.
- **The resolved object goes in with `QuickMCP(name, config=resolved)`** and is injectable as its own
  type.
- **`Serving` is a `Protocol`** with `transport`, `host`, `port` and `log_level`. sf's `Settings` and
  kb's argparse `Namespace` already satisfy it (mypy-checked in the spike). These four are the only
  settings both servers share, with the same environment names and defaults.
- **No shared resolver.** ts-convict, node-convict and pydantic-settings are the prior art for when a
  second server needs one.

### The facade

| Module | Holds | From |
|---|---|---|
| `kubed.mcp` | `QuickMCP`, `Inject`, `lookup`, `Depends`, `Context`, `ToolResult`, `Image`, `TextContent`, `Middleware`, the errors (`ToolError`, `NotFoundError`, `ResourceError`, `PromptError`, `ValidationError`, `FastMCPError`), `Resource`, `TextResource`, `ResourceResult`, `ResourceContent`, `ResourceTemplate`, `Prompt`, `PromptArgument` | the names a tool author touches |
| `kubed.mcp.protocol` | `ServerExtension`, `MethodBinding`, `Provider`, `VersionSpec`, `MCPError`, the `mcp_types` request params and error codes, `client_supports_extension`, `MODERN_PROTOCOL_VERSIONS`, the MCP Apps names, `ToolAnnotations`, the prompt and template references | each server's protocol code |
| `kubed.mcp.auth` | `AuthProvider`, `TokenVerifier`, `JWTVerifier`, `MultiAuth`, `AccessToken`, `get_access_token` | sf's `http/auth.py` |
| `kubed.mcp.request` | `request_values()`: the header and query reader | sf `clients.py:59` and kb `request.py:64`, the same function twice |
| `kubed.mcp.skills` | after selenium-flow#193: the supported skills API with sf's overrides | sf `mcp/skill.py`, `directories.py`, `skill_extension.py` |

- **Re-exports are the same objects,** so `isinstance` and pydantic keep working.
- **A test imports every name** in each `__all__`, across the supported FastMCP range.
- **Tasks:** `kubed-mcp[tasks]` installs `fastmcp[tasks]` for sf's `TaskConfig` and `TasksExtension`,
  which are re-exported from `kubed.mcp.protocol`.

## Order

1. **selenium-flow#193:** sf serves its skill with `fastmcp.skills`, strictly. It's in sf's repo
   because sf is the base case.
2. **quick-mcp 0.1.0:** `QuickMCP`, the container, `Inject`, `Serving`, the facade with
   `kubed.mcp.request`, and `kubed.mcp.skills` lifted from #193. It carries tests that run a real
   `Client` against a `QuickMCP`, and owns `fastmcp>=4.2,<5`.
3. **selenium-flow:**
   - depend on `kubed-mcp[tasks]>=0.1,<0.2` and drop `fastmcp`;
   - import every FastMCP name through the facade;
   - `create_app()` returns a `QuickMCP`;
   - `main` calls `run()`;
   - one injected object: `Actions` as a singleton (`server.py:105`), through `Inject[Actions]` in the
     tools.
   
   **Done when:** `grep -rn "fastmcp\|^from mcp\|import mcp_types" kubed/` finds nothing.
4. **mcp-kb:** the same, with `Catalogue` as a transient over the `KnowledgeBase` singleton
   (`main.py:150`) replacing the `catalogue()` getters it touches. kb's test off
   `fastmcp.utilities.skills` comes first.

## Not now

| Idea | Why not yet |
|---|---|
| Entry-point groups (`loaders`, `clients`, `auth`) | nothing lives in another project yet (ruling 7) |
| A shared config resolver, `QuickMCP.from_env()` | the two loaders share four settings and differ by design |
| Moving all of sf's ~18 hand-built objects and 7 session caches | phase 2 proves one each; the rest move one at a time |
| Autowiring, class tools, duploctl's `@Command` / `Arg` | rejected or unneeded (D4; FastMCP builds schemas from signatures) |
| A "request" lifetime | transient covers every tool |
| mount, proxy, tool modes, profiles, convention-based discovery | neither server uses them |
| `X-MCP-Listed`, the resources-off tools, the mode header | they move in after selenium-flow settles them (design "moves in" table) |
| Health pings on clients | each server reports health its own way |

## Done when (phase 2)

- `kubed-mcp` 0.1.0 is on PyPI with `QuickMCP`, the container, `Inject`, the facade and
  `kubed.mcp.skills`.
- Neither server imports FastMCP, the MCP SDK or `mcp_types` directly, and neither declares `fastmcp`.
- Each server injects one object through `Inject[T]`, tested through a real `Client`.
- The living spec has `app.md`, `container.md` and `facade.md`, each requirement true of the code.
