# The store, the bus and the queue: design

> **History.** Designed for Epic 8 (#109). Shipped in 0.9.0 (PR #125), and reshaped by 0.10.0's
> [config surface](2026-12-03-config-surface-design.md). Its requirements live in
> [store](../specs/store.md) (STO-1 to STO-21; STO-2 and STO-11 were withdrawn),
> [bus](../specs/bus.md), [queue](../specs/queue.md), [tasks](../specs/tasks.md),
> [components](../specs/components.md) (CMP-7), [package](../specs/package.md) (PKG-23) and
> [facade](../specs/facade.md) (FAC-12). The plan is [2026-12-02-store.md](2026-12-02-store.md).

## Why

Two kubed servers keep state, and both wrote the same store by hand:
- **selenium-flow's `workspace/store.py`:** a `WorkspaceStore` protocol with a memory and a Redis
  implementation. Records carry a sliding TTL, and `upsert`/`change` is an optimistic
  compare-and-set (WATCH/MULTI, retried). The compare-and-set keeps "two callers opening one new
  session name leave one holder" (its WS-84) true, at about 16 call sites.
- **hotline's draft spec:** a `TaskStore` modelled on it, with `update_task(id, mutator)` as the
  same compare-and-set. It adds a wait for a change over pub/sub, sorted-set indexes, and a per-peer
  inbox on streams.

mcp-kb keeps no state. Its one `ctx.set_state` is per session, and FastMCP 4 mints a session per
request, so a store is nothing to it, and it pays nothing.

Dr K's model:
- the interface lives in the container, the default is in memory, and Redis is optional, as
  telemetry is;
- a store and a queue are different things that Redis happens to do both of. A queue is driven by
  work; a key and its value are state. Someone could pair RabbitMQ or Kafka for the queue with Redis
  for the state, or memory with Kafka.

## What FastMCP already decided

FastMCP's tasks run on **Docket** (pydocket), configured by one URL: `memory://` or `redis://`.
That is the choice already made, and this design builds on it.
- **`redis://`** is real Redis.
- **`memory://`** is **burner-redis**, an in-process Redis engine in Rust with an async client
  shaped like `redis.asyncio.Redis`. It holds one instance per URL and event loop, and is lost on
  restart.
- **Docket is a full work queue.** Tasks are functions, added with a key that makes them
  idempotent. It has `Retry`, `Timeout`, `Perpetual`, `Cron`, `ConcurrencyLimit`, `Debounce`,
  `RateLimit` and `Progress`. Delivery is at-least-once on a Redis stream with one consumer group,
  and abandoned work is redelivered.
- **Docket is a narrow bus.** A task's state and progress are published, and
  `Execution.subscribe()` reads them.
- **`docket.redis()` is public.** It is the shared client: `redis.asyncio.Redis`, or `BurnerRedis`
  on `memory://`.
- **Docket can't address a message to one consumer** (any worker takes any task), and has no
  compare-and-set.

FastMCP's other stores don't fit:
- **py-key-value's `AsyncKeyValue`** (session state, OAuth storage, caching) is get, put and delete
  with a TTL. It has no compare-and-set, which FastMCP's own `event_store.py` comment says.
- **The MCP SDK's in-memory `SubscriptionBus`** for resource notifications can't be swapped from
  FastMCP.

burner-redis, probed on 2026-12-02 (0.1.7):

| Works | Missing or broken |
|---|---|
| SET with EX, PX and NX; GET; MGET with `*keys`; EXPIRE; TTL; `scan_iter(match=)` (it is KEYS, O(N)) | WATCH, MULTI and transactions; PERSIST; PTTL; INCR; SET `keepttl=` |
| EVAL, atomic: 200 racing read-modify-writes ended at 200 | Inside Lua: TTL, PERSIST, INCR, MGET, SETNX, `cjson` |
| PUBLISH, SUBSCRIBE, PSUBSCRIBE, `get_message(timeout)` | `SET … KEEPTTL` in Lua returns OK and **drops the TTL** |
| XADD with `maxlen`, XREADGROUP with `block`, XACK, XPENDING, XAUTOCLAIM | XADD `approximate=` |
| ZADD, ZRANGEBYSCORE, ZREM, ZCARD | ZRANGEBYSCORE with LIMIT; ZREVRANGE |

Its authors call it experimental.

## The split

| Interface | Is | Backed by | Callers |
|---|---|---|---|
| **Store** | state, read and changed | the store URL's client | selenium-flow, hotline |
| **Bus** | "this changed", to whoever listens now; nothing kept | the same client's pub/sub | hotline's wait; selenium-flow's `LocalBus`, later |
| **Queue: work** | jobs a worker takes, retries and finishes | **Docket itself**, injected | hotline's backend turns and sweeps; any server's background work |
| **Queue: inbox** | messages for one named reader, kept until acknowledged | the same client's streams | hotline's per-peer inbox |

- **The store is built in this epic.** It has two real callers.
- **The bus and the inbox are specified now as *(proposed)*.** They are built when hotline needs
  them, and hotline's build shapes their details. Each is a thin layer on the same client, so
  specifying them now costs nothing.
- **Work is Docket.** quick-mcp writes no queue of its own; a server injects `Docket` and adds tasks.

## Decisions

Dr K's calls:
1. **The store, the bus and the queue are three interfaces,** not one.
2. **Build on FastMCP and Docket before bypassing them.** The URL scheme picks the backend, as
   Docket's does, and the work queue is Docket.
3. **One epic** for the store, with the tasks component in it. The bus and the inbox are specified
   in it and built with hotline.

My calls, for Dr K to check:
4. **A built-in `store` section, not a `redis` component.** The URL in it, `memory://` or
   `redis://`, picks the backend. Its default is `memory://`, and it is always in the config, as
   telemetry is, because "off" is a value. A server that never asks for a `Store` pays nothing; mcp-kb
   is one. Docket made the same choice, and a new backend is a new scheme, not a new section.
5. **`memory://` is burner-redis,** FastMCP's own in-memory engine, so one implementation serves
   both URLs. A pure-Python memory store would be a second implementation to keep identical. The
   price is burner-redis's gaps:
   - compare-and-set is a Lua script that compares the bytes it read, since WATCH doesn't exist;
   - "keep forever" is a SET without EX, since PERSIST doesn't exist;
   - KEEPTTL is never used;
   - ordering and limits are done in Python.

   A conformance suite runs every test against both `memory://` and a real Redis.
6. **Async.** The store is `async`, as FastMCP and Docket are. selenium-flow's sync store moves onto
   it when selenium-flow adopts it, about 16 call sites, through the epic's "Upgrade `kubed-mcp`"
   issue.
7. **quick-mcp owns its client and shares Docket's URL, not Docket's pool.** Docket exists only
   when tasks are on, and only after the components start. Docket alone opens five pools on
   `redis://`, so one more is no cost.
8. **Values are JSON.** A record is what `json.dumps` writes; anything else is a `TypeError` at
   `put`. Both callers store JSON today.
9. **The tasks component always passes its URL to `TasksExtension`.** A stray `FASTMCP_DOCKET_URL`
   can't move it, which is what selenium-flow pins in code today.

## Not now

- **RabbitMQ or Kafka.** A queue scheme a component adds (`amqp://`, `kafka://`) fits the inbox's
  interface (QUE-5), but no caller needs one. Docket takes only `memory://` and `redis://`, so MCP
  tasks stay on those.
- **A Postgres store.** It is a scheme away, and nobody needs it.
- **Bridging the bus to FastMCP's resource notifications** across replicas. The MCP SDK's bus
  can't be injected.
- **Sorted-set indexes in the store.** They are hotline's, and they come with hotline's build if it
  needs them in quick-mcp.
- **Telemetry spans for store calls.**

## The epic's parts, in order

| # | Repo | Part | Requirements |
|---|---|---|---|
| 1 | quick-mcp | The store: the section, the backends, the interface, compare-and-set, sliding expiry, the conformance suite, the extra | STO-1 to STO-14, CMP-7, PKG-23, FAC-12 |
| 2 | quick-mcp | The tasks component: `TasksExtension` on the store's URL, the env pin, a hook before the drain, the carried headers, work registered up front | TSK-1 to TSK-9, QUE-2, QUE-3 |
| 3 | quick-mcp | Heartbeats: progress every N seconds through `ctx.report_progress` | TSK-10 to TSK-12 |
| 4 | quick-mcp | The bus, with `notify=` on the store's writes | BUS-1 to BUS-7 |
| 5 | quick-mcp | The inbox: built with hotline's peers | QUE-4 to QUE-9 |

- Parts 1 to 4 run in the agent flow. The epic cuts an rc after part 4, and selenium-flow's
  "Upgrade `kubed-mcp`" issue moves its store and its `waiting.Tasks` onto them.
- hotline is the bus's first caller: its task records wait for a change with `Bus.wait_for` and
  `update(notify=True)`. So the bus is built in this epic, and its plan is written for part 3 when
  part 2 is merged, from hotline's spec.
- Part 5, the inbox, waits for hotline's peers.
