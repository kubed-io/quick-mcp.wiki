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

## Neighbours

**BUS-1.** *(proposed)* State that is kept is the [store](store.md)'s. Work that must be done, and
done once, is the [queue](queue.md)'s. A Docket task's own state and progress are Docket's
`Execution.subscribe()`, which the bus doesn't repeat.

## The interface

**BUS-2.** *(proposed)* `Bus` is a class in `kubed.mcp.bus`, a container singleton built from the
`store` section's URL (STO-2) on first use. It uses its own client, apart from the store's. Its
topics are written under the store's prefix (STO-4). Its methods are async:

| Method | Does |
|---|---|
| `publish(topic, message)` | sends `message`, a JSON value (STO-5), to everyone listening on `topic` now; returns how many listeners took it |
| `listen(topic)` | an async context manager whose value is an async iterator of the messages sent on `topic` after it was entered |
| `wait(topic, *, timeout)` | the next message on `topic`, or None after `timeout` seconds |

**BUS-3.** *(proposed)* A message is delivered at most once to each listener, in the order it was
sent, and never to a listener that started after it was sent. A listener that is slow is never
blocked by another.

**BUS-4.** *(proposed)* To wait for a change without missing one that happens just before, a
caller enters `listen(topic)` first, then reads the current state, and only then waits on the
listener. `Bus.wait_for(topic, check, *, timeout)` does exactly that: it listens, calls `check()`,
returns its value when that value is not None, and otherwise calls `check()` again after each
message, until a value or the timeout. It returns None after the timeout.

## With the store

**BUS-5.** *(proposed)* `Store.update` and `Store.put` take `notify=False`. With `notify=True`
they publish `{"key": key}` on the topic `changed:<key>` after the write, and `Store.delete` does
the same. A caller waits for a record to change with
`bus.wait_for(f"changed:{key}", check, timeout=...)`.

## Limits

**BUS-6.** *(proposed)* On `memory://` the bus reaches only listeners in the same process. On
`redis://` it reaches every process connected to that Redis and that prefix.

**BUS-7.** *(proposed)* The bus is not FastMCP's resource notifications. A server that wants a
change on one replica to reach a client listening on another listens on the bus and calls
`notify_resource_updated` on its own replica.
