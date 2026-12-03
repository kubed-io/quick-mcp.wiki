# Store

A server's state, kept by key: records it reads, changes with a compare-and-set, and lets expire.
One URL picks the backend, `memory://` in the process or `redis://` on a Redis server, the same
URL FastMCP's tasks take. This area covers `kubed.mcp.store`, the built-in `store` section and the
`Store` the container hands to a tool.

## Use cases

- A server keeps per-workspace records that slide their expiry on every use, and holds them in
  memory while developing and in Redis in production by changing one env var.
- Two callers race to claim one new name, and exactly one of them holds it: the other's update sees
  the first one's record and is refused.
- A record a person configured is kept with no expiry, and goes back to expiring when the
  configuration is removed.
- An admin view lists every record under a prefix.
- A server that never asks for a `Store` installs nothing for it and opens no connection.

## Neighbours

**STO-1.** The section is a built-in [component](components.md)'s (CMP-7), and the
`Store` is a container singleton ([container](container.md), DI-5). Publishing that a record changed
is the [bus](bus.md)'s; `notify=` on a write does it (BUS-5). Work queued for a worker is the
[queue](queue.md)'s, and MCP tasks are [tasks](tasks.md)'.

## The URL

**STO-2.** The built-in section `store` (`StoreSettings`) has:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `url` | `SecretStr` | `memory://` | `STORE_URL` | `--store-url` |
| `prefix` | `str \| None`, not empty | `None`, the server's name | `STORE_PREFIX` | `--store-prefix` |

The URL is secret because a Redis URL can hold a password. Its scheme picks the backend:
- `memory://`, optionally with a name (`memory://other`), is an in-process engine, one per URL and
  event loop. Two `Store`s on one `memory://` URL in one loop see the same records.
- `redis://` and `rediss://` connect to a Redis server, with the database, credentials and TLS the
  URL names, as `redis.asyncio.Redis.from_url` reads them.

The schemes are the names of the entry-point group `stores.mcp.kubed.io` and the schemes its engines
list (ENT-11), so an installed distribution adds one. An engine that fails to import doesn't fail a
URL it isn't named by. Any other scheme fails the config's load, the error naming `store.url` and
saying `unknown scheme '<scheme>'; use <the installed schemes>`, as `use memory://, redis:// or
rediss://` with only the built-in three. The URL is never logged with its credentials (STO-13).
*(proposed)* STO-15 to STO-17 overtake the `url` item and the choice of engine by scheme.

**STO-3.** The `memory://` engine is burner-redis, the engine FastMCP's tasks run on
for `memory://`. Everything a `Store` does is written once against the operations both engines
answer the same way, so a test passes on both or fails on both (STO-14). `memory://` lives in the
process only: its records are lost when the process ends, and a second replica sees none of them.

## The interface

**STO-4.** `Store` is a class in `kubed.mcp.store`. The container builds one per server, a
singleton, from the `store` section, on first use, or at start on a `redis://` URL (STO-10). On
`memory://` a server that never asks for it builds none (DI-5). Every key is written under
`<prefix>:`, the section's `prefix` or else the server's name, so two servers sharing a Redis never
see each other's keys. *(proposed)* STO-17 overtakes the URL it is built from, and STO-21 the
prefix. Its methods are async:

| Method | Does |
|---|---|
| `get(key)` | the value, or None |
| `get_many(keys)` | a list of values in the same order, None for each missing one |
| `put(key, value, *, ttl=None, notify=False)` | writes the value, expiring after `ttl` seconds, or never when `ttl` is None |
| `update(key, fn, *, ttl=None, create=False, notify=False)` | a compare-and-set (STO-6) |
| `delete(key, *, notify=False)` | removes it; True when there was one |
| `touch(key, ttl)` | resets its expiry to `ttl` seconds, or to none with `ttl=None`, keeping the value (STO-8) |
| `keys(prefix="")` | an async iterator of the keys under `prefix`, without the store's own prefix |

A key is a non-empty string. One with whitespace or a control character is a `ValueError`.

**STO-5.** A value is anything `json.dumps` writes and `json.loads` reads back as
equal: a dict, a list, a string, a number, a boolean, or None inside a container. `put` refuses any
other value with a `TypeError` naming the key, before anything is written. A stored value that no
longer parses reads as missing, and is logged once at error with its key.

## Compare-and-set

**STO-6.** `update(key, fn, *, ttl, create, notify)` reads the value, calls `fn(value)` and
writes what it returns, only if the value is still what was read:
- `fn` takes the value, or None when there is none, and returns the new value. It may be a
  coroutine function. It returns `Store.DELETE` to delete the key, or `Store.KEEP` to leave it as it
  is and return the value read.
- With `create=False`, a missing key is not passed to `fn`: `update` returns None and writes
  nothing.
- When another writer changed the value between the read and the write, `update` reads again and
  calls `fn` again, up to 10 times in all. After the tenth, it raises `StoreConflict`, naming the
  key.
- It returns the value written, the value kept, or None after a delete.

**STO-7.** The write is atomic on both engines. A script runs on the engine itself,
compares the bytes stored with the bytes read, and writes only when they match. No transaction or
WATCH is used. So of two callers that both read an empty key with `create=True`, exactly one writes
first, and the other's `fn` is called again with that one's value. That is how a claim on a new name
leaves one holder.

## Expiry

**STO-8.** A value's expiry is what its last write set: `put` and `update` set it from
`ttl`, and `ttl=None` writes a value that never expires. `touch` resets the expiry of a value that is
there and changes nothing else. `touch(key, None)` makes it never expire, by writing it again with
no expiry, since the `memory://` engine has no PERSIST. A sliding expiry is a `touch` on each use. No
write keeps an earlier expiry by itself: every write states its own.

## Listing

**STO-9.** `keys(prefix)` yields every key under the store's prefix that starts with
`prefix`, in no set order, each once. It reads the keyspace in pages. On `memory://` it reads all of
it, so it is for admin views and sweeps, not for a request's hot path.

## The engine by name

**STO-15.** *(proposed)* The built-in section `store` (`StoreSettings`) has:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `engine` | `str` | `"memory"` | `STORE_ENGINE` | `--store-engine` |
| `prefix` | `str \| None`, not empty | `None`, the server's name | `STORE_PREFIX` | `--store-prefix` |

It overtakes STO-2's table: `url` and `STORE_URL` are removed, and a `store.url` key in the file is
CFG-6's unknown key. `prefix` is the server's one base prefix (STO-21). Nothing else in the section
is set: where the engine connects is the `redis` section's (RDS-2).

**STO-16.** *(proposed)* `engine` is a name in the entry-point group `stores.mcp.kubed.io`
(ENT-13), `memory` or `redis` with only the built-in two, so an installed distribution adds one. A
name that isn't in the group fails the config's load, the error naming `store.engine` and saying
`unknown engine '<name>'; use <the installed names>`, as `use memory or redis`. An engine that
fails to import doesn't fail a name it isn't named by. It overtakes STO-2's scheme error.

**STO-17.** *(proposed)* An engine gets its connection from the container, so it takes what it
needs by annotation (ENT-1). The `memory` engine is STO-3's burner-redis, one per event loop. The
`redis` engine uses the `Redis` resource's async client for the running loop ([redis](redis.md),
RDS-5), so the store, the [bus](bus.md) and the tasks are configured by the one `redis` section.
It overtakes STO-2's `memory://` and `redis://` schemes and STO-4's URL. A `memory://` name
(`memory://other`) has no successor: the `memory` engine is one per event loop.

**STO-18.** *(proposed)* With the `redis` engine, the store's built-in builds the `Store` and pings
it when it starts (CMP-7), so an unreachable server or a refused credential fails the boot with
`StoreUnavailable`. Its message names the host and port, never the credentials. With the `memory`
engine nothing is built or pinged until the first use. It overtakes STO-10's URL.

**STO-19.** *(proposed)* The store has no client or pool of its own: it uses the `Redis`
resource's, which the container closes at shutdown (DI-10). It shares the `redis` section with
Docket (TSK-14), never Docket's pool. It overtakes STO-11.

**STO-20.** *(proposed)* The store's built-in logs one info line when it starts, as telemetry's
does (TEL-20): `store: <engine>, prefix <prefix>`. No URL is in it. It overtakes STO-13's line.

## The prefix

**STO-21.** *(proposed)* `store.prefix`, else the server's name, is the base for every key the
server keeps in Redis or in memory: `mcp.store_prefix`, a read-only string, is it. What keeps keys
appends its own suffix to the base, and takes no prefix setting of its own: the store writes under
`<prefix>:` (STO-4), the bus under `<prefix>:bus:` (BUS-2), Docket is named `<prefix>-tasks`
(TSK-15), and the inbox's boxes go under the base (QUE-4). A server's own component does the same:
it reads `mcp.store_prefix` and appends a suffix its code chooses, such as `<prefix>:workspace:`.
That suffix is a name no key the server writes with `Store` starts with, so the two never meet.
No section has a prefix item of its own, `redis` included (RDS-2).

## Errors and the connection

**STO-10.** `StoreUnavailable`, a `RuntimeError`, is raised when the engine can't be
reached. Its message names the URL without its credentials. With a `redis://` URL, the store's
built-in builds the `Store` and pings it when it starts (CMP-7), so an unreachable server or a
refused credential fails the boot with `StoreUnavailable`. A URL redis-py can't read is a
`ValueError` naming the masked URL. A database index out of range is Redis's own error at the first
command, not the ping. With `memory://`, nothing is built or pinged
until the first use, so a server that never asks for a `Store`, on the default URL, opens nothing.
*(proposed)* STO-18 overtakes the URL in this requirement.

**STO-11.** The store owns one client and its pool, opened when the `Store` is built
and closed at shutdown (DI-10). It shares the URL with Docket (TSK-3), never Docket's pool.
*(proposed)* STO-19 overtakes it.

**STO-12.** Without the `store` extra (PKG-23), building a `Store` raises an
`ImportError` that names the extra: `the store needs kubed-mcp[store]`. The section is still in the
config and the schema.

**STO-13.** The store's built-in logs one info line when it starts, as telemetry's does (TEL-20):
`store: <url>, prefix <prefix>`, the URL with its whole userinfo, user and password alike, written
`***`, as `redis://***@cache.example.com:6379/2`, and a query value named `username` or ending in `password` written
`***` too, and the rest as given. A token passed as the user is a secret too. The boot line (CFG-11)
shows the URL whole as `***`, as it shows every secret. *(proposed)* STO-20 overtakes the line.

## Conformance

**STO-14.** The store's tests run against both engines: every test that exercises a
`Store` runs once on `memory://` and once on a real Redis named by `STORE_TEST_REDIS_URL`. CI
always provides one as a service, so in CI both legs run. Without the variable, as on a machine with
no Redis, the Redis leg is skipped with that reason and the `memory://` leg still runs. A test that
passes on one engine and fails on the other is a bug in the store, never a test to skip. This is the
one place the unit suite reaches a network service, and the repository's test notes say so.
