# The config surface — design

> **History.** Designed with Dr K on 2026-12-03 for epic #147. Shipped in 0.10.0 (PRs #156 to #164,
> merged by #161). Its requirements are built and live in [config](../specs/config.md) (CFG-20,
> CFG-21), [store](../specs/store.md), [queue](../specs/queue.md), [tasks](../specs/tasks.md),
> [health](../specs/health.md), [openapi](../specs/openapi.md), [redis](../specs/redis.md) and
> [facade](../specs/facade.md) (FAC-14, FAC-15). It overtook 0.9's `serving.transport`, `store.url`,
> the `tasks`, `openapi` and `health` sections, and the URL-scheme choice of the store's engine.

## The rule

**A server's config says only what a caller chooses.** Anything code can decide, or that never
changes, is set in code. Every item in the config can come from a flag, an env var or the config
file (CFG). Every item is a promise to callers, so an item that wraps a library's own knob ties our
interface to that library.

## What 0.9 got wrong

Seen in mcp-kb and selenium-flow adopting 0.9:

- **Redis is configured twice.** A server's own `redis:` section, and the built-in `store.url`, whose
  URL scheme also chooses the store's engine.
- **Docket's settings are our config.** The `tasks` section's `url`, `name`, `concurrency`,
  `check_interval`, `execution_ttl` and `encryption_key` are Docket's constructor arguments under
  our names. If FastMCP changed its queue, the config would change with it.
- **OpenAPI is a whole section** for one real choice. `title` and `description` already default from
  the server's name and the package summary, and `servers` needs no setting.
- **`serving` mixes kinds of setting.** It holds `transport` beside HTTP-only settings, while HTTP-only
  values such as selenium-flow's `route_prefix` and `public_base_url` sit at the top level.
  `serving` is also a verb: the section is the server's settings.

## Decisions

**D1. `transport` is a top-level item, and its default is `stdio`.** It's the choice that decides
whether any HTTP setting means anything. A process started with no config is a local stdio server. An
image sets HTTP with `ENV TRANSPORT=http`, so overriding the command (`docker run image check`, k8s
`args:`) never quietly turns HTTP off. It is still overridden by `-e TRANSPORT=stdio` or
`--transport stdio`. The cost is that a config file's `transport:` can't beat an image's env var,
because env outranks the file. The values stay `stdio`, `http`, `sse` and `streamable-http`.

**D2. `serving` is renamed `server`, and it holds only what matters over HTTP:** `host`, `port`,
`graceful_timeout` and `openapi`, plus a server's own HTTP settings, which it adds by restating the
section the way selenium-flow adds `route_prefix`, `public_base_url` and `link_ttl`. With
`transport: stdio` the whole section is unused. The env names stay as they are (`HOST`, `PORT`,
`GRACEFUL_TIMEOUT`), so a deployment changes only the file key.

**D3. OpenAPI is `server.openapi`, a boolean, default true** (env `OPENAPI`, flag `--openapi`). The
rest is code:
- the title is the server's name and the description the distribution's summary;
- `servers` is left out, which OpenAPI reads as one server at `/`, relative to where the document is
  served, so it is right behind any host or gateway;
- a server mounted under a path passes `servers` in code.

A server that serves its own document turns the built-in off in code, by restating
`server.openapi` with default false. An override file merged over the generated document is an idea
for later.

**D4. One `redis:` section, the parts only:** `host` (default `localhost`), `port` (6379), `db` (0),
`username`, `password` (secret), `ssl` (false), with env `REDIS_*` and flags `--redis-*`. It also has
a **read-only computed `url`**, a secret: `redis://` or, with `ssl`, `rediss://`, with the
credentials and db. Nobody sets the URL, and everything that needs one reads it. The parts follow
the ts-convict model: a caller sets each part, and the code assembles the whole. Sentinel and
cluster are out of scope, as is a full-URL input.

**D5. Redis has one config and two kinds of consumer.**
- **Docket** is handed `redis.url` and keeps its own connections, Sentinel and cluster handling
  included. We don't reach into it: its pub/sub is private API, and only servers that run tasks
  have a Docket.
- **Everything else** asks the container for the `Redis` resource: a loader built on first use (a
  singleton) that gives an async client per event loop to `Store` and `Bus`, and a sync client to
  code such as selenium-flow's workspace store. It is never built if nothing asks.

**D6. `store` chooses its engine by name.**
- `store.engine` names one of the `stores` entry-point group: `memory` (the default) or `redis`
  (env `STORE_ENGINE`). An unknown name fails the boot with the installed names.
- An engine gets its connection from the container, so `redis` uses the `Redis` resource.
- `store.prefix` (env `STORE_PREFIX`) defaults to the server's name and is the only other item.
- `store.url` and the engine's choice by URL scheme are removed.

**D7. Tasks have no config.**
- The backend follows the store: `memory://` with the memory engine, `redis.url` with the redis
  engine.
- Docket's name is the store's prefix plus `-tasks`.
- A server sets code defaults as arguments to `TasksComponent`: `check_interval`, `concurrency`,
  `execution_ttl`. selenium-flow passes `check_interval=1`.
- The `tasks` section and every `TASKS_*` variable are removed.

**D8. Health timings are code.** `ready_timeout` (5 s) and `ready_ttl` (2 s) become defaults a
server can pass in code. The `health` section is removed. The probes themselves are unchanged
(HLT-3 to HLT-6).

**D9. The bus follows the store.** It uses the store's engine and the `Redis` resource, with no URL
of its own. Its waits hold connections for minutes, so the resource gives them a subscriber client
with its own pool, apart from the store's commands, and open waits can never starve the store. Still
no setting (BUS-9, RDS-5).

**D10. `store.prefix` is the app's one base prefix.** It defaults to the server's name, so a server
never needs to set it. Everything that keeps keys appends its own suffix in code, never a setting:
the store under `<prefix>:`, the bus under `<prefix>:bus:`, Docket as `<prefix>-tasks`, and a
server's own component as it chooses, such as selenium-flow's `<prefix>:workspace:`. The `redis`
section has no prefix (STO-21, RDS-7).

## The config, whole

```yaml
transport: http            # TRANSPORT; default stdio

server:                    # only when transport is http
  host: 0.0.0.0            # HOST
  port: 8000               # PORT
  graceful_timeout: 15     # GRACEFUL_TIMEOUT
  openapi: true            # OPENAPI

redis:                     # one Redis for everything; url is computed
  host: localhost          # REDIS_HOST
  port: 6379               # REDIS_PORT
  db: 0                    # REDIS_DB
  username: null           # REDIS_USERNAME
  password: <secret>       # REDIS_PASSWORD
  ssl: false               # REDIS_SSL

store:
  engine: redis            # STORE_ENGINE: memory (default) or redis
  prefix: my-server        # STORE_PREFIX: default the server's name

logging: {...}             # unchanged
delivery: {...}            # unchanged
telemetry: {...}           # unchanged
```

## Breaking changes, for the release notes

- **Renamed:** `serving:` is now `server:`.
- **Moved:** `serving.transport` is now the top-level `transport`. Its default stays `stdio`; a
  server that restated it as `http` (mcp-kb, selenium-flow) drops that, and its image sets
  `TRANSPORT=http`.
- **Narrowed:** the tasks and the store always share a backend; `tasks.url` could point elsewhere.
- **Replaced:**
  - `store.url` / `STORE_URL` is now `store.engine` with `redis.*`;
  - the `openapi` section and `OPENAPI_*` are now `server.openapi` / `OPENAPI`.
- **Removed:**
  - `tasks:` and `TASKS_*`;
  - `health:` and `HEALTH_*`;
  - `OPENAPI_TITLE`, `OPENAPI_DESCRIPTION` and `OPENAPI_SERVERS`.

There is no compatibility layer: quick-mcp's
downstreams, mcp-kb and selenium-flow, are its only users, and each adopts it in its own PR.

## Downstream

- **selenium-flow** (#259): drops its `redis` section for the built-in one, keeping the names it
  already uses. It restates `server` to add `route_prefix`, `public_base_url` and `link_ttl`. Its
  workspace store takes the sync client from the `Redis` resource. `TasksComponent(check_interval=1)`
  replaces #262's `tasks` restatement, and `server.openapi` defaults false.
- **mcp-kb:** renames `serving`, and restates `server.openapi` as false in place of its `openapi`
  section.
