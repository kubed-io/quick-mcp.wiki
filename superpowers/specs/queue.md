# Queue

Work that must be done and messages that must be read, kept until someone takes them. A server's
work is **Docket**'s, the queue FastMCP's tasks already run on, and quick-mcp writes no queue of
its own for it. An inbox, messages for one named reader, is a thin layer on the
[store](store.md)'s URL. This area covers injecting Docket and `kubed.mcp.queue.Inbox`. The inbox
is specified ahead of its first caller, and its details settle when that caller is built.

## Use cases

- A server runs a backend call in the background with retries, and on a schedule a sweep that
  expires old records, each as a Docket task.
- A peer that is not a worker, such as a hook on another machine, drains its own inbox over HTTP
  and acknowledges what it handled. What it didn't acknowledge is delivered again.
- A deployment pairs Redis for state with another broker for the inbox, by a scheme a component
  adds.

## Neighbours

**QUE-1.** *(proposed)* The Docket a server uses is the one the [tasks](tasks.md) component starts
(TSK-2). State is the [store](store.md)'s, and "something changed" is the [bus](bus.md)'s.

## Work

**QUE-2.** A server's background work is Docket tasks. With the tasks component
registered, `Docket` resolves in the container to the server's Docket, so a tool takes
`docket: Inject[Docket]` and calls `docket.add(fn, key=...)(...)`. A task uses Docket's own
dependencies (`Retry`, `Timeout`, `Perpetual`, `Cron`, `ConcurrencyLimit`, `Progress`) as written.
quick-mcp adds no wrapper, no retry and no scheduling of its own.

**QUE-3.** `Docket` resolves only while the server serves, from the first request on:
FastMCP starts it after the components (TSK-2). A component's `start` can't take it. FastMCP starts a
Docket only when the server has a `task=True` tool or the tasks component has `work` (TSK-9).
Otherwise, and without the tasks component, resolving `Docket`, by `mcp.resolve` as well, fails
with a `LookupError` naming the reason. Work a server schedules, and work that must run on any replica, is registered with `work`
(TSK-9); a function added only at request time runs in that process alone.

**QUE-10.** *(proposed)* A task never waits on other work queued to the same Docket. A `task=True`
tool's execution holds a worker slot while it runs, so when every slot holds a task waiting on work
behind it, nothing runs and every one of them waits forever. A task does its work inside its own
execution, or hands it on and returns. `concurrency`, an argument of `TasksComponent`, bounds how
many run at once (TSK-13); it is no fix for a task that waits on another.

## The inbox

**QUE-4.** *(proposed)* `Inbox` is a class in `kubed.mcp.queue`, a container singleton built from
the `store` section's URL on first use, with its own client. QUE-11 overtakes the URL and the
client. A box is named by a string, written
under the store's prefix. Its methods are async:

| Method | Does |
|---|---|
| `send(box, message)` | appends `message`, a JSON value, and returns its id |
| `take(box, *, reader, count=10, wait=0)` | up to `count` messages not yet given to any reader, waiting up to `wait` seconds for one; each `(id, message)` |
| `ack(box, ids)` | marks them handled; they are never given again |
| `retake(box, *, reader, idle, count=10)` | messages given to a reader more than `idle` seconds ago and not acknowledged, now given to `reader` |

**QUE-5.** *(proposed)* A box keeps at most `max_len` messages, 10,000 unless a box is opened with
another, and drops the oldest first. Delivery is at least once: a message is given to one reader at
a time and given again by `retake` until it is acknowledged.

**QUE-6.** *(proposed)* On `memory://` and `redis://` a box is a stream with one consumer group.
Both engines answer the same (STO-3, STO-14).

## Other brokers

**QUE-7.** *(proposed)* QUE-11 overtakes this requirement. The inbox
picks its engine by the URL's scheme, as the store does. A
component adds a scheme with `mcp.add_inbox_backend(scheme, factory)`, where `factory(url)` returns
an object with `Inbox`'s four methods, and a distribution adds one as an entry in the group
`inboxes.mcp.kubed.io`. So an `amqp://` or `kafka://` inbox is a component or a distribution, and
`STORE_URL` stays the store's. The inbox then reads its own URL from `queue.inbox_url`, which is
the store's URL when unset.

**QUE-8.** *(proposed)* Docket runs only on `memory://` and `redis://`, so MCP tasks and server
work stay there whatever broker the inbox uses. The two are the `memory` and `redis` engines now
(TSK-14).

**QUE-9.** *(proposed)* An inbox backend for another broker meets the same conformance suite as
the built-in ones (STO-14), run against that broker.

## Following the store

**QUE-11.** *(proposed)* The inbox follows the store, as the bus does (BUS-8): it is built on first
use with the store's engine, which it gets from `Implementations[Engine]`
([entry points](entrypoints.md), ENT-13), and the store's built-in registers `Inbox` as a container
singleton beside `Store` and `Bus` ([components](components.md), CMP-7). The `redis` engine gives it
the `Redis` resource's async client, and its subscriber for the inbox's waits ([redis](redis.md),
RDS-5). It has no URL, no `queue.inbox_url` and no scheme choice of its own. A box is written under
the store's base prefix with a suffix that is code (STO-21). It overtakes
QUE-4's URL and client, and QUE-7: another broker's inbox is left until a caller needs one.
QUE-6's `memory://` and `redis://` are the `memory` and `redis` engines.
