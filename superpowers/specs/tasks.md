# Tasks

MCP tasks (SEP-2663, the `io.modelcontextprotocol/tasks` extension) run through FastMCP's
`fastmcp-tasks` on Docket. The tasks component wires them into a server: a backend that follows the
[store](store.md)'s engine, settings in the config, the server's own work run before Docket drains,
and the request's values carried into the worker. This area covers `kubed.mcp.tasks.TasksComponent`.

## Use cases

- A tool that waits for a person runs as a task. A client that takes tasks polls `tasks/get`, and
  one that doesn't gets a capped wait.
- A server keeps its tasks in memory while developing and in Redis in production, with the same
  env var as its store.
- A stray `FASTMCP_DOCKET_URL` in the environment never moves a server's tasks.
- A task's worker sees the workspace and caller the request named.

## Neighbours

**TSK-1.** The protocol, the `tasks/*` methods and the worker are FastMCP's
`TasksExtension` and `TaskConfig` (FAC-6). quick-mcp re-exports them and wraps no handler. The
values a worker reads are FAC-9's `request_values()`. The backend follows the [store](store.md)'s
engine (TSK-14).

## The component

**TSK-2.** `TasksComponent`, in the `tasks` extra, is passed in `components=`. Its
`register` adds FastMCP's `TasksExtension` to the server with the arguments its section gives
(TSK-3). FastMCP starts the extension's Docket and worker after the components start, and stops
them before the components stop. A server with a `task=True` tool and no tasks component fails at
start, as FastMCP fails it.

**TSK-3.** Its section is `tasks` (`TasksSettings`), which TSK-13 to TSK-15 *(proposed)* overtake:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `url` | `SecretStr \| None` | `None`: `redis.url` with the `redis` engine, else `memory://` | `TASKS_URL` | `--tasks-url` |
| `name` | `str \| None` | `None`, the store's prefix and `-tasks` | `TASKS_NAME` | `--tasks-name` |
| `concurrency` | `int`, `>= 1` | `10` | `TASKS_CONCURRENCY` | `--tasks-concurrency` |
| `check_interval` | `float`, seconds, `> 0` | `0.05` | `TASKS_CHECK_INTERVAL` | `--tasks-check-interval` |
| `execution_ttl` | `float`, seconds, `> 0` | `900` | `TASKS_EXECUTION_TTL` | `--tasks-execution-ttl` |
| `encryption_key` | `SecretStr \| None` | `None`, unencrypted | `TASKS_ENCRYPTION_KEY` | `--tasks-encryption-key` |

The default `name` keeps Docket's keys apart from the store's on a shared Redis: Docket writes
`<name>:stream`, `<name>:queue` and `<name>:runs:*`, which `<prefix>:` would otherwise hold.
A `name` equal to the store's prefix is refused at load, with a `ValueError` naming `TASKS_NAME` and
`STORE_PREFIX`, never their values.
`encryption_key` encrypts the request snapshot a task keeps, which holds the caller's token and the
carried values (TSK-6).

`url` takes `memory://`, `redis://` or `rediss://` (TSK-14). Each value is passed to
`TasksExtension` explicitly, the URL always, so `FASTMCP_DOCKET_*` variables and `.env` files are
never read for them. The settings this section doesn't hold, the worker's name and its redelivery
and reconnection timings, are still FastMCP's own.

**TSK-4.** `check_interval` is both the worker's minimum check interval and its
scheduling resolution: how soon an idle worker sees a task that came due. It is set through
`TasksExtension`'s own arguments where they exist. Where FastMCP has none, it is set in one place
that names the FastMCP version it was checked against, and a test fails when FastMCP moves it.

## Set in code

**TSK-13.** *(proposed)* There is no `tasks` section and no `TASKS_*` variable. The values TSK-3
holds are arguments of the component, with these defaults:

| Argument | Type | Default |
|---|---|---|
| `concurrency` | `int`, `>= 1` | `10` |
| `check_interval` | `float`, seconds, `> 0` | `0.05` |
| `execution_ttl` | `float`, seconds, `> 0` | `900` |
| `encryption_key` | `SecretStr \| str \| None` | `None`, unencrypted |

`TasksComponent(check_interval=1)` sets one. An argument outside its type or bound is a
`ValueError` when the component is constructed. `check_interval` is still TSK-4's, and
`encryption_key` is still TSK-3's, which encrypts the request snapshot a task keeps. It overtakes
TSK-3's table, whose `url` and `name` are TSK-14's and TSK-15's.

**TSK-14.** *(proposed)* The backend follows the store's engine ([store](store.md), STO-15): the
`memory` engine runs Docket on `memory://`, and the `redis` engine runs it on `redis.url`
([redis](redis.md), RDS-3). It is passed to `TasksExtension` explicitly, as TSK-3 says, so
`FASTMCP_DOCKET_*` variables and `.env` files are never read for it. Docket runs on those two
only (QUE-8): with any other engine the component's `register` raises a `ValueError` that names
the engine. So the tasks can't be on another Redis than the store. It overtakes TSK-3's `url`.

**TSK-15.** *(proposed)* Docket's name is the store's base prefix and `-tasks`
(`<prefix>-tasks`, STO-21), which keeps its keys apart from the store's on a shared Redis, and it
has no setting. It overtakes TSK-3's `name` and its refusal of a `name` equal to the prefix: the
two can't be equal.

## Before the drain

**TSK-5.** `TasksComponent(before_drain=[fn, ...])` runs each `fn()`, a coroutine
function, in order, when the server stops, before Docket's worker drains its running tasks. Each
`fn` is called as a factory is (DI-3): a parameter annotated `Inject[T]` is resolved, so `async def
stop_hub(hub: Inject[Hub])` stops a container singleton that no code holds when the component is
constructed. A task that waits on the server's own state, such as a person, is ended by it instead
of waiting out the drain. An `fn` that raises is logged at error, never raised, and the next one
runs.

## Carried values

**TSK-6.** `TasksComponent(carry=fn)` sets, for each HTTP request that calls a tool, the headers
`fn(request)` returns, a mapping of names to `str` or None, on the request before FAC-9's snapshot.
Names are lowercased. Every header of a returned name the client sent is dropped, and each value
that is a `str` is added, so a client can't supply a carried value itself; a value of None drops
the name and adds nothing. Off HTTP there is no snapshot, and `fn` isn't called. So a `task=True`
tool's worker, through `request_values()`, sees the values the request resolved, such as a
workspace or a caller, even when the client sent them another way. A `work` function has no
snapshot: it takes them as arguments. An `fn` that raises, or returns a name or value that isn't a
`str` or isn't latin-1, fails that call with `-32603` and the message `the request's carried
values failed`, and logs at error on `kubed.mcp.tasks` the error's type and the tool's name, never
its text.

## Clients without tasks

**TSK-7.** A client that doesn't declare the extension gets a `task=True` tool's
result the way FastMCP gives it, by waiting. quick-mcp adds no cap and no fallback tool. A server
that needs a capped wait, as one that waits on a person does, writes it in the tool.

**TSK-9.** `TasksComponent(work=[fn, ...])` registers each function with the server's
Docket before its worker starts. A function registered that way runs on every replica's worker, and
one that takes Docket's `Perpetual(automatic=True)` or `Cron` is scheduled from the start. A
function added only at request time with `docket.add` is known to that process alone: on `redis://`
with several replicas, another replica's worker drops it (QUE-2). A `work` function runs outside any
MCP request, so the component makes the server's container the one `lookup(T)` finds in its worker:
a parameter annotated `Inject[T]` resolves as `mcp.resolve(T)` does (DI-18).

**TSK-8.** Without the `tasks` extra, constructing `TasksComponent` raises an
`ImportError` that names the extra, as importing `TasksExtension` does (FAC-6).

## Heartbeats

**TSK-10.** `kubed.mcp.tasks.heartbeat(ctx, *, every=15.0, message, total=None,
progress=None)` is an async context manager that reports progress while its block runs. It uses
core FastMCP only, so it needs no extra.
- **Timing.** It reports once on entry, then every `every` seconds, through `ctx.report_progress`
  and nothing else.
- **What it reports.** `message` is a string or a function returning one, read at each report.
  `progress` is the seconds since entry, or the value of the function `progress` when one is given,
  and is kept strictly rising. `total` is passed as given.
- **Reporting at once.** The block's `beat.now(message=None)` reports immediately, as on a step
  change, and the next timed report counts from it.
- **Stopping.** The loop ends before the block's result is returned, so no notification follows it.
- **Failures.** A report that fails is logged once at warning and never fails the block. The
  block's own exception propagates as itself, never as an `ExceptionGroup`.
- **No context.** With `ctx=None` it reports nothing and the block runs as written.
- **Bad arguments.** An `every` of 0 or less is a `ValueError`.

**TSK-11.** Where a heartbeat goes is FastMCP's routing, and the heartbeat adds none:

| The call | Each report | Its effect |
|---|---|---|
| a request with a `progressToken` | `notifications/progress` | resets Claude Code's idle timeout (5 minutes over HTTP), but not its hard limit |
| a request without one | nothing: FastMCP drops it | the tool's own cap must answer in time (TSK-7) |
| inside a task (`task=True`, a client that takes tasks) | the task's progress message, which `tasks/get` serves as `statusMessage` | shown to a client that polls; no notification is sent, as SEP-2663 requires |

**TSK-12.** The default of 15 seconds is well inside the shortest idle window a client
is known to keep, and it matches the transport's own keep-alive ping. A server whose callers show
the message, such as an elapsed time, sets a shorter `every`.
