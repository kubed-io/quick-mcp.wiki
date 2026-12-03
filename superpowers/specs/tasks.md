# Tasks

MCP tasks (SEP-2663, the `io.modelcontextprotocol/tasks` extension) run through FastMCP's
`fastmcp-tasks` on Docket. The tasks component wires them into a server: one URL shared with the
[store](store.md), settings in the config, the server's own work run before Docket drains, and the
request's values carried into the worker. This area covers `kubed.mcp.tasks.TasksComponent`.

## Use cases

- A tool that waits for a person runs as a task. A client that takes tasks polls `tasks/get`, and
  one that doesn't gets a capped wait.
- A server keeps its tasks in memory while developing and in Redis in production, with the same
  env var as its store.
- A stray `FASTMCP_DOCKET_URL` in the environment never moves a server's tasks.
- A task's worker sees the workspace and caller the request named.

## Neighbours

**TSK-1.** *(proposed)* The protocol, the `tasks/*` methods and the worker are FastMCP's
`TasksExtension` and `TaskConfig` (FAC-6). quick-mcp re-exports them and wraps no handler. The
values a worker reads are FAC-9's `request_values()`. The URL is the [store](store.md)'s (STO-2).

## The component

**TSK-2.** *(proposed)* `TasksComponent`, in the `tasks` extra, is passed in `components=`. Its
`register` adds FastMCP's `TasksExtension` to the server with the arguments its section gives
(TSK-3). FastMCP starts the extension's Docket and worker after the components start, and stops
them before the components stop. A server with a `task=True` tool and no tasks component fails at
start, as FastMCP fails it.

**TSK-3.** *(proposed)* Its section is `tasks` (`TasksSettings`):

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `url` | `SecretStr \| None` | `None`, the store's `url` | `TASKS_URL` | `--tasks-url` |
| `name` | `str \| None` | `None`, the store's prefix and `-tasks` | `TASKS_NAME` | `--tasks-name` |
| `concurrency` | `int`, `>= 1` | `10` | `TASKS_CONCURRENCY` | `--tasks-concurrency` |
| `check_interval` | `float`, seconds, `> 0` | `0.05` | `TASKS_CHECK_INTERVAL` | `--tasks-check-interval` |
| `execution_ttl` | `float`, seconds, `> 0` | `900` | `TASKS_EXECUTION_TTL` | `--tasks-execution-ttl` |
| `encryption_key` | `SecretStr \| None` | `None`, unencrypted | `TASKS_ENCRYPTION_KEY` | `--tasks-encryption-key` |

The default `name` keeps Docket's keys apart from the store's on a shared Redis: Docket writes
`<name>:stream`, `<name>:queue` and `<name>:runs:*`, which `<prefix>:` would otherwise hold.
`encryption_key` encrypts the request snapshot a task keeps, which holds the caller's token and the
carried values (TSK-6).

`url` takes `memory://` or `redis://` (STO-2). Each value is passed to `TasksExtension` explicitly,
the URL always, so `FASTMCP_DOCKET_*` variables and `.env` files are never read for them. The
settings this section doesn't hold, the worker's name and its redelivery and reconnection timings,
are still FastMCP's own.

**TSK-4.** *(proposed)* `check_interval` is both the worker's minimum check interval and its
scheduling resolution: how soon an idle worker sees a task that came due. It is set through
`TasksExtension`'s own arguments where they exist. Where FastMCP has none, it is set in one place
that names the FastMCP version it was checked against, and a test fails when FastMCP moves it.

## Before the drain

**TSK-5.** *(proposed)* `TasksComponent(before_drain=[fn, ...])` runs each `fn()`, a coroutine
function, in order, when the server stops, before Docket's worker drains its running tasks. A task
that waits on the server's own state, such as a person, is ended by it instead of waiting out the
drain. An `fn` that raises is logged at error, never raised, and the next one runs.

## Carried values

**TSK-6.** *(proposed)* `TasksComponent(carry=fn)` sets, for each HTTP request that calls a tool,
the headers `fn(request)` returns, a mapping of names to values, on the request before FAC-9 takes
its snapshot. Each name it returns replaces any header of that name the client sent, and a value of
None removes it, so a client can't supply a carried value itself. Off HTTP there is no snapshot, and
`fn` isn't called. So a worker's `request_values()` sees the values the request resolved, such as a
workspace or a caller, even when the client sent them another way. An `fn` that raises fails that
request with `-32603`, logged at error.

## Clients without tasks

**TSK-7.** *(proposed)* A client that doesn't declare the extension gets a `task=True` tool's
result the way FastMCP gives it, by waiting. quick-mcp adds no cap and no fallback tool. A server
that needs a capped wait, as one that waits on a person does, writes it in the tool.

**TSK-9.** *(proposed)* `TasksComponent(work=[fn, ...])` registers each function with the server's
Docket before its worker starts. A function registered that way runs on every replica's worker, and
one that takes Docket's `Perpetual(automatic=True)` or `Cron` is scheduled from the start. A function
added only at request time with `docket.add` is known to that process alone: on `redis://` with
several replicas, another replica's worker drops it (QUE-2).

**TSK-8.** *(proposed)* Without the `tasks` extra, constructing `TasksComponent` raises an
`ImportError` that names the extra, as importing `TasksExtension` does (FAC-6).
