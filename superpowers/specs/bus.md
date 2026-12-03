# Bus

Telling whoever is listening now that something changed. Nothing is kept: a message sent while
nobody listens is gone. The bus rides the [store](store.md)'s URL, so it is in-process on
`memory://` and shared by every replica on `redis://`. This area covers `kubed.mcp.bus`. Its first
caller waits for a task record to change through `Bus.wait_for` and `notify=` (BUS-4, BUS-5).

## Use cases

- A request waits up to 30 seconds for a task record to change, and returns the moment another
  request changes it.
- An admin page follows a workspace's changes as they happen.
- Two replicas behind one Redis each hear a change made on the other.
- A waiter on a record that expires ends at its timeout: an expiry publishes nothing.

## Neighbours

**BUS-1.** State that is kept is the [store](store.md)'s. Work that must be done, and
done once, is the [queue](queue.md)'s. A Docket task's own state and progress are Docket's
`Execution.subscribe()`, which the bus doesn't repeat.

## The interface

**BUS-2.** `Bus` is a class in `kubed.mcp.bus`, a container singleton built from the
`store` section's URL (STO-2) on first use. On `redis://` it uses a client and pool of its own,
apart from the store's; on `memory://` both use the process's one engine. Its topics are written
under the store's prefix (STO-4): the channel is `<prefix>:bus:<topic>`, apart from every key and
from Docket's channels. *(proposed)* BUS-8 overtakes the URL and the client it is built from. Its
methods are async:

| Method | Does |
|---|---|
| `publish(topic, message)` | sends `message`, a JSON value (STO-5), to everyone listening on `topic` now; returns how many listeners took it |
| `listen(topic)` | an async context manager whose value is an async iterator of the messages sent on `topic` after it was entered |
| `wait(topic, *, timeout)` | the next message on `topic`, or None after `timeout` seconds |

A topic follows the key's rules (STO-4): an empty one, or one with whitespace or a control
character, is a `ValueError`, and a non-`str` a `TypeError`. A message that is not a JSON value that
reads back equal, `None` included, is a `TypeError`. `listen` returns once the server holds the
subscription, so a message published after entering it is heard. `listen` and `wait` take no
wildcard: `*`, `?` and `[` in a topic are literal.

**BUS-3.** A message is delivered at most once to each listener, in the order it was
sent, and never to a listener that started after it was sent. A listener that is slow is never
blocked by another. A listener has a connection of its own on `redis://`. redis-py reconnects and
resubscribes when it can, and a message published in between is lost; a loss it can't restore
ends the listener with `StoreUnavailable`, with no replay. A listener ends when its server stops:
closing the bus closes every listener still open, so an `async for` over one finishes within a
second and a `wait_for` returns None.

**BUS-4.** To wait for a change without missing one that happens just before, a
caller enters `listen(topic)` first, then reads the current state, and only then waits on the
listener. `Bus.wait_for(topic, check, *, timeout)` does exactly that: it listens, calls `check()`,
returns its value when that value is not None, and otherwise calls `check()` again after each
message, until a value or the timeout. It returns None after the timeout. `check` is a function or
a coroutine function. `timeout` is a finite number of seconds `>= 0`, else a `ValueError`;
`timeout=0` checks once; there is no check at the deadline.

## With the store

**BUS-5.** `Store.put`, `Store.update` and `Store.delete` take a keyword-only `notify=False`. With
`notify=True` they publish `{"key": key}` on the topic `changed:<key>` after the write. `update`
publishes only when it wrote or deleted, and `delete` only when a key was removed; `touch` and an
expiry never publish. A notify that fails is logged at warning by its type, never raised, and the
write stands. A caller waits for a record to change with
`bus.wait_for(f"changed:{key}", check, timeout=...)`.

## Limits

**BUS-6.** On `memory://` the bus reaches only listeners in the same process. On
`redis://` it reaches every process connected to that Redis and that prefix. On `redis://` each
open `listen` or `wait_for` holds one connection for its wait. The default pool is 100 per process
(redis-py's default), so the 101st at once fails with `StoreUnavailable` saying the store has no
free connection; `?max_connections=N` on the URL raises the cap. *(proposed)* BUS-9 overtakes the
cap.

**BUS-7.** The bus is not FastMCP's resource notifications. A server that wants a
change on one replica to reach a client listening on another listens on the bus and calls
`notify_resource_updated` on its own replica.

## Following the store

**BUS-8.** *(proposed)* The bus follows the store ([store](store.md), STO-15 to STO-17). It is a
container singleton built on first use with the store's engine, and it has no URL of its own: with
the `memory` engine both use the process's one engine, and with the `redis` engine the bus takes the
async client of the `Redis` resource ([redis](redis.md), RDS-5), the client the store uses, not a
pool of its own. A listener's connection, a subscription, is still one of its own. Its channels are
under the store's base prefix (STO-21): `<prefix>:bus:<topic>`, a suffix that is code and no
setting.
It overtakes BUS-2's "built from the `store` section's URL" and "a client and pool of its own".

**BUS-9.** *(proposed)* On the `redis` engine each open `listen` or `wait_for` holds one connection
of the `Redis` resource's subscriber client for its wait (RDS-5), never of the client the store's
commands use, so open waits can't starve the store. Each pool keeps redis-py's default of 100
connections per process; the 101st wait at once fails with `StoreUnavailable` saying the bus has no
free connection. There is no setting to raise it. It overtakes BUS-6's `?max_connections=N`, which
is part of a URL.
