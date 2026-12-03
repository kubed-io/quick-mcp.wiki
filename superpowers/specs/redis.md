# Redis

The one Redis a server keeps everything on, when it keeps anything on one: the `redis` section's
parts, the secret URL computed from them, and the `Redis` resource the container builds from it.
The [store](store.md)'s `redis` engine, the [bus](bus.md), the inbox and the server's own code take
their connections from it, and Docket is handed its URL. A server configures Redis once, whatever
uses it. This area covers the built-in `redis` section and `kubed.mcp.redis`.

## Use cases

- An operator points a server at its Redis with `REDIS_HOST` and `REDIS_PASSWORD`, and the store,
  the bus and the tasks all use it, with no second setting.
- A server author whose own code needs Redis takes `Inject[Redis]` and gets an async client for the
  event loop and a sync client for a thread.
- A server on the `memory` engine, with no tasks and no code that asks for Redis, opens no
  connection and imports no Redis module.
- An operator whose password holds an `@` or a `/` sets it as it is: the URL is assembled from the
  parts, and escapes it.

## Neighbours

**RDS-1.** *(proposed)* The section is a built-in [component](components.md)'s (CMP-9), and `Redis`
is a container singleton ([container](container.md), DI-5). Its items come from the sources the
[config](config.md) reads (CFG-8). What keeps keys on it is the [store](store.md)'s `redis` engine
(STO-17), the [bus](bus.md)'s (BUS-8), the inbox's ([queue](queue.md), QUE-11) and the
[tasks](tasks.md)' Docket (TSK-14).

## The section

**RDS-2.** The built-in section `redis` (`RedisSettings`) has:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `host` | `str`, not empty | `"localhost"` | `REDIS_HOST` | `--redis-host` |
| `port` | `int`, 1 to 65535 | `6379` | `REDIS_PORT` | `--redis-port` |
| `db` | `int`, `>= 0` | `0` | `REDIS_DB` | `--redis-db` |
| `username` | `str \| None` | `None` | `REDIS_USERNAME` | `--redis-username` |
| `password` | `SecretStr \| None` | `None` | `REDIS_PASSWORD` | `--redis-password` |
| `ssl` | `bool` | `False` | `REDIS_SSL` | `--redis-ssl` |

The section has no item for a key prefix, and no component has one: the prefix is the store's
(STO-15, STO-21).

**RDS-3.** The section has a read-only computed `url`, a `SecretStr`: `redis://`, or
`rediss://` with `ssl`, then the userinfo, the host, the port and `/<db>`. The userinfo is
`<username>:<password>@`, with only the parts that are set, and a username or password is
percent-encoded. It is a property of the class (CFG-5), not an item: it has no file key, env var or
flag, it isn't in the schema, and it isn't in the boot line (CFG-12). A `url` key in the file is
CFG-6's unknown key. Nobody sets the URL, and what needs one reads it (RDS-6).

**RDS-4.** The section describes one standalone server. It takes no whole URL, no
Sentinel and no cluster.

## The resource

**RDS-5.** `Redis` is a class in `kubed.mcp.redis`, a container singleton built from
the `redis` section on first use. Its members are:

| Member | Does |
|---|---|
| `await client()` | the `redis.asyncio` client of the running event loop, built the first time that loop asks and kept |
| `await subscriber()` | a second `redis.asyncio` client of the running event loop, with its own pool, for connections held open: the bus's waits (BUS-9) |
| `sync_client()` | the sync `redis.Redis` client, one per process, safe to use from threads |

Each client is built from the section's parts. A client of an event loop that has closed is
dropped. Closing the resource at shutdown (DI-10) closes the clients of the running loop and the
sync client, and drops every other it holds, since a client of another open loop can't be awaited
from there; the next first use builds them again. Nothing is built, entered or imported until
something asks: a server that never takes `Redis`, and whose store, bus and tasks run on the `memory` engine, opens no connection.
Building a client without the `store` extra (PKG-23) raises an `ImportError` that names it.

**RDS-6.** *(proposed)* Docket is handed `redis.url` (TSK-14) and keeps its own connections, apart
from the resource's clients. quick-mcp reaches into nothing of Docket's: its pub/sub is private
API, and only a server that runs tasks has a Docket.

## The prefix

**RDS-7.** *(proposed)* Redis holds one base prefix for the whole server, `store.prefix` (STO-15),
which is the server's name unless it is set. The `redis` section has none. What keeps keys on
Redis appends a suffix of its own to the base and takes no prefix setting (STO-21): the store under
`<prefix>:`, the bus under `<prefix>:bus:` (BUS-2), Docket as `<prefix>-tasks` (TSK-15), and a
server's own component as it chooses.
