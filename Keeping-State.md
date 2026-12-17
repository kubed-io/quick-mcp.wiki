# Keeping state

A server that remembers anything between calls needs somewhere to keep it, and a server with more
than one replica needs that place shared. kubed-mcp gives a tool four things to ask for: a store,
a bus, an inbox and tasks. All four run in the process while you develop and on [Redis][] in
production, and one setting moves them. The exact rules are the [store](store), [bus](bus),
[queue](queue) and [tasks](tasks) spec areas, and Redis's settings are [redis](redis).

## Install the extras

The store, the bus and the inbox need the `store` extra, tasks the `tasks` extra, which includes
it. Quote the brackets, since zsh reads them as a pattern:

```sh
pip install "kubed-mcp[store,tasks]"
```

Without the extra, a tool that asks for a `Store` fails with `the store needs kubed-mcp[store]`.

## Memory or Redis

`STORE_ENGINE` picks the engine: `memory`, the default, or `redis`. The `redis` section says where
Redis is. To try Redis with [Docker][]:

```sh
docker run -d --name redis -p 6379:6379 redis:8
STORE_ENGINE=redis REDIS_HOST=localhost python server.py
```

Every key is written under a prefix, the server's name unless `STORE_PREFIX` sets another, so two
servers sharing one Redis never see each other's keys. The `memory` engine forgets everything when
the process ends, and a second replica sees none of it. Remove the container with
`docker rm -f redis` when you are done.

## The store: records by key

A tool asks for the `Store` by type and gets the server's one instance:

```python
import sys

from kubed.mcp import Inject, QuickMCP
from kubed.mcp.store import Store

mcp = QuickMCP("counter", argv=sys.argv[1:])


@mcp.tool
async def visit(page: str, store: Inject[Store]) -> int:
    """Count a visit to a page and return the total."""
    return await store.update(f"visits:{page}", lambda n: (n or 0) + 1, create=True)


if __name__ == "__main__":
    mcp.run()
```

`update` is a compare-and-set. If another caller changed the value between the read and the write,
it reads again and calls your function again, so two replicas counting at the same moment don't
overwrite each other.
A value is anything JSON holds.

| Method | Does |
|---|---|
| `get(key)` | the value, or None |
| `put(key, value, ttl=None)` | writes it, expiring after `ttl` seconds, or never |
| `update(key, fn, create=False)` | writes `fn(value)` only if the value is still what was read |
| `delete(key)` | removes it |
| `touch(key, ttl)` | resets its expiry and keeps the value |
| `keys(prefix)` | every key under a prefix, as an async iterator |

## The bus and the inbox: messages

The bus tells whoever is listening now that something happened. Nothing is kept: a message sent
while nobody listens is gone. The inbox keeps messages for one named reader until it acknowledges
them. This server uses both, so a reader can wait for mail and then take it:

```python
import sys

from kubed.mcp import Inject, QuickMCP
from kubed.mcp.bus import Bus
from kubed.mcp.queue import Inbox

mcp = QuickMCP("mail", argv=sys.argv[1:])


@mcp.tool
async def send(to: str, text: str, inbox: Inject[Inbox], bus: Inject[Bus]) -> str:
    """Leave a message for someone."""
    message_id = await inbox.send(to, {"text": text})
    await bus.publish(f"mail:{to}", {"id": message_id})
    return message_id


@mcp.tool
async def read(me: str, inbox: Inject[Inbox]) -> list[str]:
    """Take your messages and mark them read."""
    messages = await inbox.take(me, reader=me)
    await inbox.ack(me, [message_id for message_id, _ in messages])
    return [message["text"] for _, message in messages]


@mcp.tool
async def wait_for_mail(me: str, bus: Inject[Bus], seconds: float = 30) -> bool:
    """Wait up to `seconds` for a message to arrive for you."""
    return await bus.wait(f"mail:{me}", timeout=seconds) is not None


if __name__ == "__main__":
    mcp.run()
```

`wait_for_mail` returns true the moment `send` publishes for that reader, and false after the
timeout. A message taken and never acknowledged stays in the box, and `retake` hands it to another
reader after it has sat idle. On Redis, every replica hears the bus and shares the boxes.

## Tasks: tools that take a while

An [MCP tasks][] tool runs in a worker. A client that speaks the tasks extension gets a task to
follow, and a client that doesn't waits for the answer as for any call. Add `TasksComponent` and
mark the tool:

```python
import asyncio
import sys

from kubed.mcp import QuickMCP
from kubed.mcp.tasks import TasksComponent

mcp = QuickMCP("reports", argv=sys.argv[1:], components=[TasksComponent()])


@mcp.tool(task=True)
async def build_report(topic: str) -> str:
    """Build a report. It takes a while, so it runs as a task."""
    await asyncio.sleep(2)
    return f"Report on {topic}: all quiet."


if __name__ == "__main__":
    mcp.run()
```

Tasks run on [Docket][], on the store's engine, so `STORE_ENGINE=redis` moves them too. The
server's own background work can be Docket tasks as well, through `Inject[Docket]`: the
[queue](queue) spec area says how.

---

See also: [Configuring a server](Configuring-a-Server) · [store](store) · [queue](queue) ·
[tasks](tasks)

[Docker]: https://www.docker.com/
[Docket]: https://github.com/chrisguidry/docket
[MCP tasks]: https://modelcontextprotocol.io/specification/draft/basic/utilities/tasks
[Redis]: https://redis.io/
