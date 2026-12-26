# Facade

The FastMCP and MCP SDK names a server imports, re-exported from `kubed.mcp` so a server imports
neither directly, and the one reader of a request's query and headers. This area covers
`kubed/mcp/__init__.py`, `protocol.py`, `auth.py` and `request.py`, and the names
`kubed.mcp.skills` re-exports.

## Use cases

- A tool module imports `QuickMCP`, `Inject`, `Context`, `ToolResult` and the errors from
  `kubed.mcp`, and nothing from `fastmcp`.
- A server's protocol code, its extensions, providers and error replies, imports from
  `kubed.mcp.protocol`.
- A server's HTTP auth imports its verifiers from `kubed.mcp.auth`.
- A server reads its per-request settings, a library or a workspace, out of `request_values()`, the
  same way on a live request and in a background task's worker.

## Neighbours

**FAC-1.** `QuickMCP` is the [app](app.md)'s, `Delivery` is [delivery](delivery.md)'s (DLV-4),
`TelemetrySettings` is the [telemetry](telemetry.md) area's, `Component`, `ServerSettings`,
`DeliverySettings` and `StoreSettings` are [components](components.md)' (CMP), `RedisSettings` and
`Redis` are [redis](redis.md)'s (RDS), `HealthComponent` is [health](health.md)'s (HLT-9), `Store`,
`StoreConflict` and `StoreUnavailable` are the [store](store.md)'s (STO), `Config`, `Field`,
`NoDecode`, `Source`, `config` and `config_schema` are [config](config.md)'s (CFG), and `Inject`,
`lookup` and `Depends`'s use are the [container](container.md)'s. The FastMCP range the names are
checked against is the [package](package.md)'s (PKG-9). What each server reads out of
`request_values()` belongs to that server.

## The modules

**FAC-2.** Fourteen modules, each with an explicit `__all__`:

| Module | `__all__` |
|---|---|
| `kubed.mcp` | `QuickMCP`, `Component`, `Readiness`, `Config`, `Field`, `NoDecode`, `Source`, `config`, `config_schema`, `load_config`, `LoadedConfig`, `ConfigError`, `ServerSettings`, `TelemetrySettings`, `DeliverySettings`, `LoggingSettings`, `RedisSettings`, `StoreSettings`, `Delivery`, `Logs`, `Cli`, `Command`, `Refused`, `Inject`, `lookup`, `Depends`, `Context`, `ToolResult`, `Image`, `TextContent`, `Middleware`, `ToolError`, `NotFoundError`, `ResourceError`, `PromptError`, `ValidationError`, `FastMCPError`, `Resource`, `TextResource`, `ResourceResult`, `ResourceContent`, `ResourceTemplate`, `Prompt`, `PromptArgument` |
| `kubed.mcp.protocol` | `AdvertiseLegacyExtensions` ([skills](skills.md), SKL-22), `ServerExtension`, `MethodBinding`, `Provider`, `Tool`, `PromptsAsTools`, `VersionSpec`, `MCPError`, `PARSE_ERROR`, `INVALID_REQUEST`, `METHOD_NOT_FOUND`, `INVALID_PARAMS`, `INTERNAL_ERROR`, `RequestParams`, `PaginatedRequestParams`, `client_supports_extension`, `MODERN_PROTOCOL_VERSIONS`, `AppConfig`, `ResourceCSP`, `UI_EXTENSION_ID`, `ToolAnnotations`, `PromptReference`, `ResourceTemplateReference`, `InputRequiredPromptResult`, `TaskConfig`, `TasksExtension`, `types` |
| `kubed.mcp.auth` | `AuthProvider`, `TokenVerifier`, `JWTVerifier`, `MultiAuth`, `AccessToken`, `get_access_token`, and *(proposed)* `TokenAuth`, `OidcAuth`, `AuthSettings`, `OidcSettings`, `Principal`, `principal` ([auth](auth.md), FAC-16) |
| `kubed.mcp.bus` | `Bus` ([bus](bus.md)) |
| `kubed.mcp.request` | `request_values`, `Values`, `get_context`, `get_http_request` |
| `kubed.mcp.skills` | `Skill`, `SkillFileResource`, and the serving rules of [skills](skills.md): `EntryOnlySkillProvider`, `SkillsExtension`, `NameTheIndex`, `FolderNotFound`, `Folders`, `load_skill`, `without_reserved`, `serve` |
| `kubed.mcp.openapi` | `OpenAPI`, `Param`, `tool` ([openapi](openapi.md), OAS-4, OAS-8) |
| `kubed.mcp.health` | `HealthComponent` ([health](health.md), HLT-9) |
| `kubed.mcp.resources` | `Library`, `collection`, `item`, `special`, `Entry`, `Caller`, `NotFound`, `LibraryError`, `RESERVED_SCHEMES`, `libraries_group`, `resource_link`, `duration` ([resources](resources.md)) |
| `kubed.mcp.queue` | `Inbox` ([queue](queue.md)) |
| `kubed.mcp.redis` | `Redis`, `RedisSettings` ([redis](redis.md)) |
| `kubed.mcp.store` | `Engine`, `MemoryEngine`, `RedisEngine`, `STORES`, `Store`, `StoreConflict`, `StoreSettings`, `StoreUnavailable` |
| `kubed.mcp.tasks` | `Docket`, `TasksComponent`, `heartbeat` |
| `kubed.mcp.client` | `Client`, `current` ([client](client.md), CLT-16) |

**FAC-3.** A re-export is the same object as FastMCP's or the SDK's, so `isinstance` and pydantic
keep working. Its repr and a traceback still name the module it came from.

**FAC-4.** `kubed.mcp.protocol.types` is the MCP SDK's `mcp_types` module, whole, for the wire types
the table does not name.

**FAC-5.** No name FastMCP deprecates is re-exported. A test imports every name in every `__all__`
with `DeprecationWarning` as an error, and checks each re-export is the original object.

**FAC-6.** Every name needs only the base install except `TasksExtension`, `Docket` and
`TasksComponent`, which need the `tasks` extra, and `Store`, which needs the `store` extra when one
is built. Without the `tasks` extra, importing `TasksExtension` or `Docket` raises an `ImportError`
naming it, and the rest of `kubed.mcp.protocol` and `kubed.mcp.tasks` imports as usual. Without the
`store` extra, `kubed.mcp.store` still imports, and building a `Store`
raises the `ImportError` that names it (STO-12).

**FAC-7.** `kubed.mcp.skills` re-exports two FastMCP names: `Skill`, the snapshot a catalogue holds,
and `SkillFileResource`, the row a skill's file is served as. Its other names are this package's own
building blocks for the plugin layer ([skills](skills.md)). No other `fastmcp.skills` name is
re-exported: FastMCP's providers and results stay behind them.

## Reading a request

**FAC-8.** `request_values()` returns `(query parameters, headers)` for the current request: two
dicts of lists, because a repeated name is how a client says "any of these". Header names are
lowercased; query parameter names keep their case. Off HTTP, as on stdio, it returns None.

**FAC-9.** Off a live request, a background task's worker still has the headers FastMCP snapshotted
when the task was submitted, every header included. `request_values()` returns those with no query
parameters, after passing them through `snapshot` when the caller gives one, so a server can
rewrite what a worker must not trust.

**FAC-10.** `request_values(request)` reads a given Starlette `Request`, such as a custom route's,
by the rules of FAC-8: lists, lowercased header names. It needs no live MCP request. `snapshot`
does not apply to a given request, which has its own headers; it is for FAC-9's worker alone.

## Importing

**FAC-11.** `kubed.mcp` resolves every name in its `__all__` but `Component`, `Config`,
`ConfigError`, `DeliverySettings`, `Field`, `LoadedConfig`, `LoggingSettings`, `Logs`, `NoDecode`,
`Readiness`, `RedisSettings`, `ServerSettings`, `Source`, `StoreSettings`, `TelemetrySettings`,
`config`, `config_schema` and `load_config` on first use. Importing `kubed.mcp`,
`kubed.mcp.telemetry`, `kubed.mcp.logs`, `kubed.mcp.components`, `kubed.mcp.client` or
`kubed.mcp.redis`, importing any of those names, writing `config_schema(...)` or calling
`load_config(...)`, imports no FastMCP or MCP SDK module, so a server's config layer can declare its
sections and components and write their schema without loading FastMCP. The first FastMCP-backed
name a caller uses imports it. `__all__` and `dir(kubed.mcp)` name every export as before, each the
same object (FAC-3), and an unknown name raises `AttributeError` as in any module. A submodule such
as `kubed.mcp.protocol` is reached by importing it. `kubed.mcp.resources.resource_link` imports the
MCP SDK when it is called, never at import, so importing `kubed.mcp.resources` loads no MCP SDK
module. At module level, `kubed.mcp.components` imports only pydantic and the standard library,
`kubed.mcp.telemetry` and `kubed.mcp.logs` each those and the config module, and the built-ins'
module those, the config module, `kubed.mcp.components`, `kubed.mcp.telemetry`, `kubed.mcp.logs` and
`kubed.mcp.redis`; it imports `kubed.mcp.health`, which loads anyio, only inside the function that
builds the built-ins. The config module imports only pydantic, PyYAML, the standard library and
`kubed.mcp.components`. `kubed.mcp.redis` imports only the standard library, pydantic and the config
module. `kubed.mcp.entrypoints` imports only the standard library at module level. `kubed.mcp.store`
imports only the standard library, the built-ins' module, `kubed.mcp.entrypoints` and
`kubed.mcp.redis`, and no engine until a `Store` is built, so importing it loads no FastMCP, anyio
or Redis module. `kubed.mcp.bus` imports the standard library, `kubed.mcp.store` and
`kubed.mcp.entrypoints` only, and so does `kubed.mcp.queue`. `kubed.mcp.resources` imports only the
standard library and `kubed.mcp.entrypoints` at module level, so importing it and declaring a
library loads no FastMCP, MCP SDK or Redis module, and a library written against it needs none
(RES-2).

**FAC-12.** `kubed.mcp.store` exports `Store`, `StoreSettings`, `StoreConflict`, `StoreUnavailable`,
and the engines: `Engine`, `MemoryEngine`, `RedisEngine` and `STORES`, and `kubed.mcp` exports
`StoreSettings` beside the other built-ins' settings. `kubed.mcp.tasks` exports `TasksComponent` and
`heartbeat`, and re-exports Docket's `Docket` for `Inject[Docket]` (QUE-2). `kubed.mcp.bus` exports
`Bus`, `kubed.mcp.redis` exports `Redis` and `RedisSettings`, and `kubed.mcp.queue` exports `Inbox`.
Each needs its extra (PKG-23, FAC-6) only when it is used: importing the module never fails, and
building what needs the extra raises the `ImportError` that names it.

**FAC-13.** `kubed.mcp` exports `Cli`, `Command`, `ConfigError`, `Refused` ([cli](cli.md)), `Logs`
and `LoggingSettings` ([logging](logging.md)). Importing `kubed.mcp.cli` imports no FastMCP until
a command's stage needs it (CLI-4).

**FAC-14.** The built-ins' settings are `ServerSettings`, `TelemetrySettings`, `DeliverySettings`,
`LoggingSettings`, `RedisSettings` and `StoreSettings`, one per section (CMP-9), and `kubed.mcp`
exports all six. The health built-in is a component with no section, `HealthComponent`, which
`kubed.mcp.health` exports and `kubed.mcp` does not, as `TasksComponent` is `kubed.mcp.tasks`'s.
`Redis` is `kubed.mcp.redis`'s ([redis](redis.md), RDS-5).

**FAC-15.** `ServerSettings` and `RedisSettings` are imported with the other built-ins' settings
(FAC-11), so importing either loads no FastMCP or MCP SDK module. Importing `kubed.mcp.redis`,
computing `RedisSettings.url` or building a `Redis` loads no FastMCP, MCP SDK, Redis, anyio or
Starlette module; Redis's package is imported when a client is first asked for (RDS-5).

**FAC-16.** *(proposed)* `kubed.mcp.auth` exports sign-in's own names, `TokenAuth`, `OidcAuth`,
`AuthSettings`, `OidcSettings`, `Principal` and `principal` ([auth](auth.md)), and `kubed.mcp` does
not, as `TasksComponent` is `kubed.mcp.tasks`'s (FAC-14). Importing `kubed.mcp.auth`, or any of
those names, and writing the schema of a config with its sections imports no FastMCP or MCP SDK
module; the FastMCP re-exports beside them are resolved on first use, as FAC-11 says of `kubed.mcp`.
Mismatch: the code imports FastMCP when `kubed.mcp.auth` is imported.
