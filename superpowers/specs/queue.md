# Queue

Work that must be done and messages that must be read, kept until someone takes them. A server's
work is **Docket**'s, the queue FastMCP's tasks already run on, and quick-mcp writes no queue of
its own for it. An inbox, messages for one named reader, is a thin layer on the
[store](store.md)'s engine. This area covers injecting Docket and `kubed.mcp.queue.Inbox`. Hotline's
boxes are the inbox's first caller.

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

**QUE-4.** `Inbox` is a class in `kubed.mcp.queue`, a container singleton built on first use
(QUE-11). A box is named by a string, written under the store's prefix. Its methods are async. A box
and a reader are non-empty strings with no whitespace or control character, as a key is (STO-4);
anything else is a `TypeError` or `ValueError`. `wait` and `idle` are seconds: a bool, NaN,
infinite, negative or too large for a float is a `ValueError`, and an `idle` past 2**53
milliseconds is as good as 2**53. An id is a message id as `send` and `take` return it, and
anything else is a `ValueError`:

| Method | Does |
|---|---|
| `send(box, message, *, max_len=10_000, ttl=None)` | appends `message`, a JSON value that is not None, and returns its id; the box then keeps at most `max_len` messages (QUE-5) and, with a `ttl`, expires after it (QUE-12) |
| `take(box, *, reader, count=10, wait=0)` | up to `count` messages not yet given to any reader, waiting up to `wait` seconds for one; each `(id, message)` |
| `ack(box, ids)` | removes them for good, whether or not they were taken; how many it removed. `ids` is an iterable of `str`, and a bare `str` or `bytes` is a `TypeError` |
| `size(box)` | how many messages the box holds that are not acknowledged, taken or not; 0 for a box that doesn't exist. It makes nothing |
| `retake(box, *, reader, idle, count=10)` | messages given to a reader more than `idle` seconds ago and not acknowledged, now given to `reader` |
| `peek(box, count)` | up to `count` messages from the box, oldest first, taken or not, each `(id, message)`, without taking them (QUE-13) |
| `pending(box, reader)` | the ids of the messages `reader` holds: taken and not yet acknowledged (QUE-14) |
| `delete(box)` | removes the box and its messages; True when it existed |

**QUE-5.** A box keeps at most `max_len` messages, 10,000 unless `send` is given another, and drops
the oldest first, taken or not. Delivery is at least once: a message is given to one reader at
a time and given again by `retake` until it is acknowledged. A take cancelled while it waits may
leave its messages with that reader, for `retake`. A take whose box is deleted while it waits
returns `[]` and does not make the box again. A take or retake never makes a box: on a box that
doesn't exist it returns `[]`, and a take that waits keeps waiting, making nothing, until a send
makes the box or its `wait` ends.

**QUE-6.** On `memory://` and `redis://` a box is a stream with one consumer group. The key is
`<prefix>:inbox:<box>` and the group is made at the first take or retake of a box that exists.
Both engines answer the same (STO-3, STO-14).

**QUE-12.** A box expires. `send` takes a `ttl` as the store's `put` does (STO-8): a number of
seconds above 0, or None; rounded up to whole seconds, at least 1, at most 2**53; a bool, NaN,
infinite or too large for a float is a `ValueError`, before any call. With a `ttl` the box expires
that many seconds after its latest send, and every send with one starts it again. A send with no
`ttl` leaves the box's expiry as it is. A box with no expiry never expires, and Redis never evicts
it for memory (`volatile-lru`). `size`, `delete` and `ack` are as before, and `ack` on a box that
is gone counts 0.

**QUE-13.** `peek(box, count)` changes nothing: it takes no message, gives none to a
reader, and returns `[]` for a box that doesn't exist, without making it (QUE-5). `count` is checked
as `take`'s is. It never waits, and returns up to `count` messages oldest first, taken or not. It
is for a listing that consumes nothing (RES-10). An entry that holds no message is skipped and left
in place, and `count` messages are returned whenever the box holds that many.

**QUE-14.** `pending(box, reader)` returns the ids, as `send` and `take` return them,
of the messages given to `reader` and not acknowledged, and `[]` for a reader with none or a box
that doesn't exist. It makes no box and takes no message. A caller acknowledges what it last gave a
reader with `ack` before it takes the next one. A message another reader retook is listed under that
reader and no longer under this one, and one `max_len` pushed out stays listed until it is
acknowledged.

## Other brokers

**QUE-7.** *(proposed)* QUE-11 overtakes this requirement. The inbox
picks its engine by the URL's scheme, as the store does. A
component adds a scheme with `mcp.add_inbox_backend(scheme, factory)`, where `factory(url)` returns
an object with `Inbox`'s four methods, and a distribution adds one as an entry in the group
`inboxes.mcp.kubed.io`. So an `amqp://` or `kafka://` inbox is a component or a distribution, and
`STORE_URL` stays the store's. The inbox then reads its own URL from `queue.inbox_url`, which is
the store's URL when unset.

**QUE-8.** Docket runs only on the `memory` and `redis` engines (TSK-14), so MCP
tasks and server work stay there whatever broker the inbox uses.

**QUE-9.** *(proposed)* An inbox backend for another broker meets the same conformance suite as
the built-in ones (STO-14), run against that broker.

## Following the store

**QUE-11.** The inbox follows the store, as the bus does (BUS-8): it is built on first use with the
store's engine, which it gets from `Implementations[Engine]` ([entry points](entrypoints.md),
ENT-13), and the store's built-in registers `Inbox` as a container singleton beside `Store` and
`Bus` ([components](components.md), CMP-7). The `redis` engine gives it the `Redis` resource's async
client, and its subscriber for the inbox's waits ([redis](redis.md), RDS-5). It has no URL, no
`queue.inbox_url` and no scheme choice of its own. A box is written under the store's base prefix
with a suffix that is code (STO-21). It overtakes QUE-7: another broker's inbox is left until a
caller needs one. QUE-6's `memory://` and `redis://` are the `memory` and `redis` engines.
