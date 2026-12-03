# Components

The parts of a server that join its lifecycle. A component contributes a config section, registers
its objects in the container, and starts and stops with the server. quick-mcp's own features (serving,
telemetry, delivery, logging, openapi, health, store) are components, and a server adds its own
the same way. The container provides everything common, and a server adds itself by implementing
the interface that gets injected. The design is
[2026-11-25-config-design](../plans/2026-11-25-config-design.md).

## Use cases

- A server gets serving, telemetry, delivery, logging, openapi, health and a store without wiring
  them. Each is in its config whether the server uses it or not, and switching one off is a config
  value.
- A server adds a component of its own, such as a backend client. The component gets its own
  section and its own place in startup and shutdown.
- A server that already holds its own run settings hands them to a built-in in code, so the
  built-in's env vars and file keys aren't read.

## Neighbours

**CMP-1.** The config sections a component registers are [config](config.md)'s (CFG). The
container's recipes and lifetimes are the [container](container.md)'s (DI). The lifespan components
start and stop in is the [app](app.md)'s (APP-5).

## The interface

**CMP-2.** A component is an instance of `kubed.mcp.Component`, whose members are each optional
and do nothing until overridden:
- `section`, a class attribute: a section class carrying its own `@config(key)` (CFG-2), or None
  for no section;
- `register(mcp, section)`, which may add tools, middleware, routes, container recipes or
  `mcp.auth` (APP-2);
- `async start(section)`;
- `async stop()`;
- `health(section)` and `async ready(section)`, what it reports on `/health` and `/ready`, with
  the class attributes `health_model`, the model `health()` returns, and `name`, the key it is
  reported under, both None by default ([health](health.md), HLT-2).

A server passes its components as `QuickMCP(components=[...])`, or as
`load_config(components=[...])` for `QuickMCP(loaded=...)` (CFG-18). A component's section is
composed into the config as `sections=` are, so a section without its own `@config` is CFG-2's
`TypeError` and two components naming one key follow CFG-3. The `section` each method is given is
the loaded instance of the class that won the key, a server's subclass included, and None when the
component names none. Anything in `components` that isn't a `Component` instance, a `Component`
subclass itself included, is a `TypeError`.

**CMP-3.** The components join the server's life in this order:
- each `register` runs once, at the end of `QuickMCP(...)`, after the config loads (CFG-11), the
  built-ins' first and then the server's in the order given;
- at each lifespan entry, after the config's boot line is logged (CFG-11), each `start` runs in the
  same order, before the server's own `lifespan` (APP-5);
- when that entry exits, after the server's own `lifespan`, the started components stop in reverse;
- every stop runs: one that raises an `Exception` is logged at error on `kubed.mcp.components` by
  the component's class and the error's type, never its text, and isn't raised:
  `BackendComponent did not stop cleanly: RuntimeError`. Anything else, a cancellation, is raised
  once every stop has run;
- a start that raises stops the components already started, in reverse, and fails the boot with
  its error. The one that raised isn't stopped, and the server's own `lifespan` doesn't run;
- the container closes last (DI-10), also when a start fails.

A component's start decides from its section whether it does anything. Entries may overlap: two
lifespan entries racing at start-up each run every `start` before either runs a `stop`. So a start
may run again before the earlier entry's stop, and a component keeps no single-slot state it can't
share.

## Built-ins

**CMP-4.** Every server has seven built-ins, registered and started before any component of the
server's, each with its section in the config and the schema (their fields are in [The built-ins'
settings](#the-built-ins-settings)):
- **serving** at the key `serving`, `ServingSettings`: transport, host, port and the graceful
  timeout, which `run()` reads (APP-7);
- **telemetry** at the key `telemetry`, `TelemetrySettings`: TEL's settings and signals (TEL-2);
- **delivery** at the key `delivery`, `DeliverySettings`: the config's defaults that DLV's resolver
  reads (DLV-4);
- **logging** at the key `logging`, `LoggingSettings`: the level, format and levels of every log
  line, which `run()` reads (LOG-2);
- **openapi** at the key `openapi`, `OpenAPISettings`: whether the server serves its OpenAPI
  document and config schema, and what the document says of it (OAS-10);
- **health** at the key `health`, `HealthSettings`: how `/ready` runs the components' `ready()`.
  It serves the public `/started`, `/health` and `/ready` probes and has no switch
  ([health](health.md), HLT-3 to HLT-7);
- **store** at the key `store`, `StoreSettings`: the URL and prefix of the server's `Store` and `Bus`
  ([store](store.md), STO-2).

`logging`'s fields are in LOG-2, not in the built-ins' settings below.

*(proposed)* CMP-9 overtakes the list and the keys above: `serving` is `server`, and `openapi`
and `health` are no sections.

A built-in that's switched off is still registered, and its section is still in the config and the
schema. A server changes a built-in by subclassing its class under the same key (CFG-3). The
built-ins' keys are taken: a server's own section at `serving`, `telemetry`, `delivery`, `logging`,
`openapi`, `health` or `store` that doesn't subclass the built-in's class is CFG-3's `ValueError`,
`the section 'serving' is claimed by both ServingSettings and Mine; one must subclass the other`.
Their env names and flags are taken too: a server's own item that declares one, such as `PORT`, is
CFG-7's `ValueError` naming both items, unless that built-in is hooked (CMP-6). The error says so:
`The env var 'PORT' is declared by both port and serving.port; to keep your own, hook the built-in:
hooks={'serving': ...}`. A clash between two of the server's own items has no such hint.

**CMP-5.** `QuickMCP` never finds a section by attribute name on a server's object.
Every section it reads, it reads through registration (CFG-3).

**CMP-7.** The **store** built-in registers `Store` and `Bus` as container singletons
([store](store.md), [bus](bus.md)). It starts after the other built-ins, and with a `redis://` URL
its start builds the `Store` and pings it (STO-10). *(proposed)* It also registers `Inbox`
([queue](queue.md)). *(proposed)* With the `redis` engine, not a
`redis://` URL, its start builds the `Store` and pings it (STO-18). The **redis** built-in
registers `Redis` as a container singleton (RDS-5) and starts nothing.

**CMP-8.** A component has an optional member, `commands`, the subcommands it adds to the CLI
([cli](cli.md), CLI-5).

## The built-ins' form

**CMP-9.** *(proposed)* Every server has six built-in sections, registered and started before any
component of the server's, and one item at the top level:
- the item **`transport`** (CMP-10);
- **server** at the key `server`, `ServerSettings`: what matters over HTTP (CMP-11);
- **telemetry**, **delivery** and **logging**, as CMP-4 has them;
- **redis** at the key `redis`, `RedisSettings`: the one Redis ([redis](redis.md), RDS-2);
- **store** at the key `store`, `StoreSettings`: the engine and prefix of the server's `Store` and
  `Bus` ([store](store.md), STO-15).

It overtakes CMP-4's list. The `openapi` section is the item `server.openapi` (OAS-16), and the
`health` section has no successor: its two values are code (HLT-9). The openapi and health
built-ins are still components, with no section (CMP-2). `tasks` has no section either (TSK-13). A
key named in a file that is no longer a section, `serving`, `openapi`, `health` or `tasks`, is
CFG-6's unknown key. A server's root section with a field or attribute named `transport`, or a
section registered at the key `transport`, is CFG-3's `ValueError`.

**CMP-10.** *(proposed)* The item `transport`, at the top of the config:

| Item | Type | Default | env | arg |
|---|---|---|---|---|
| `transport` | `Literal["stdio", "http", "sse", "streamable-http"]` | `"stdio"` | `TRANSPORT` | `--transport` |

The values are the transports FastMCP's `run` takes. A process started with no config is a local
stdio server, and whether any `server` item means anything depends on it: with `stdio` the whole
`server` section is unused. An image that serves HTTP sets `ENV TRANSPORT=http`, so overriding its
command, `docker run image check` or a Kubernetes `args:`, never turns HTTP off. A source sets
`transport` as CFG-8 says, the file lowest and a flag highest, so a file's `transport:` can't beat
an image's `TRANSPORT`. It overtakes the `transport` row of `serving` above, which has the same
type, default, env and flag.

**CMP-11.** *(proposed)* The section `server`, `ServerSettings`, holds what matters over HTTP:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `host` | `str` | `"127.0.0.1"` | `HOST` | `--host` |
| `port` | `int` | `8000` | `PORT` | `--port` |
| `graceful_timeout` | `float`, `>= 0` | `15` | `GRACEFUL_TIMEOUT` | `--graceful-timeout` |
| `openapi` | `bool` | `True` | `OPENAPI` | `--openapi` |

It overtakes `serving`: the section is renamed, its `transport` is CMP-10's, and its other three
items keep their types, defaults, env names and flags, so a deployment changes only the file key.
`openapi` is the document's switch (OAS-16). The graceful timeout is as the `serving` text above
says (APP-15). A server adds HTTP settings of its own by subclassing the section under the key
`server`, restating each field it changes with its `env` and `arg` (CFG-3), as `route_prefix` is
added beside `host`. A server that serves its own OpenAPI document restates `openapi` with the
default `False`.

## The escape hatch

**CMP-6.** A server supplies a built-in's section from its own config with
`QuickMCP(hooks={"serving": fn})`. The keys of `hooks` are built-ins' keys, `serving`, `telemetry`,
`delivery`, `logging`, `openapi`, `health` or `store`: any other is a `ValueError`, and a `hooks`
that isn't a mapping, or a value
that isn't callable, is a `TypeError`.
- A hooked section's file entries, env vars, flags and `config=` values aren't read. Its env vars
  are ignored, its flags are unknown flags (CFG-14), and its entries in the file and in `config=`
  are dropped. So it loads at its defaults, and a hooked section's every field needs a default.
- Once the config validates, each hook is called with it, in the order serving, telemetry, delivery,
  logging, openapi, health, store. It returns an instance of the class holding the key, the
  server's subclass when one replaces the built-in, and anything else is a `TypeError`. A hook that
  raises propagates as it is.
- The instance is validated as its class. A field it doesn't hold, or a value its class refuses, is
  a load error naming `(hook)`, `  serving.port (hook): Field required`, reported with the others
  in one `ValueError` (CFG-14). The whole config is then validated again with each hooked section
  in place, so the root's validators see it.
- Its items record `hook` (CFG-12).
- A hooked section's env names and flags are out of the clash check (CFG-7), so a server's own
  `PORT` doesn't clash with a hooked `serving`.
- A hooked section's class is still checked when the config is composed (the subclass rule,
  CFG-3), so a subclass that drops a field's `env` or `arg` is refused whether it's hooked or not.

`config_schema(hooked=["serving"])` composes the same way (CFG-15). Without a hook, the built-in's
registered section is used.

**CMP-12.** *(proposed)* The keys of `hooks`, and of `config_schema(hooked=...)`, are `server`,
`telemetry`, `delivery`, `logging`, `redis` and `store`, and a hook is called in that order. It
overtakes CMP-6's seven keys: `serving` is `server`, and `openapi` and `health` are no longer
keys, so each is CMP-6's `ValueError`. A hooked `server` supplies the `server` section alone:
`transport` is not a section, so it is read from the sources as CMP-10 says, whatever is hooked.

## The built-ins' settings

Each field's env var and flag are used exactly as written (CFG-7).

**`serving`**, `ServingSettings`:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `transport` | `Literal["stdio", "http", "sse", "streamable-http"]` | `"stdio"` | `TRANSPORT` | `--transport` |
| `host` | `str` | `"127.0.0.1"` | `HOST` | `--host` |
| `port` | `int` | `8000` | `PORT` | `--port` |
| `graceful_timeout` | `float`, `>= 0` | `15` | `GRACEFUL_TIMEOUT` | `--graceful-timeout` |

The transports are the ones FastMCP's `run` takes. The log level is the `logging` section's (LOG-2).
The graceful timeout is the seconds in-flight HTTP requests get to finish when the server stops
(APP-15): a stop by signal ends listen streams at once; a programmatic stop waits up to
`graceful_timeout` for them. stdio doesn't read it. A subclass that changes a default restates
`Field(default, env=..., arg=...)` on each field it changes, as `host: str = Field("0.0.0.0",
env="HOST", arg="--host")`. pydantic drops a field's metadata when a subclass redefines it, so a
bare `host: str = "0.0.0.0"` is refused when the config is composed (CFG-3): `serving.host:
redefines ServingSettings.host without its env='HOST' and arg='--host': restate Field(...,
env='HOST', arg='--host') to keep them`.

**`telemetry`**, `TelemetrySettings`:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `profiles` | `SecretStr \| None` | `None` | `TELEMETRY_PROFILES` | `--telemetry-profiles` |
| `profile_cpu` | `bool` | `True` | `TELEMETRY_PROFILE_CPU` | `--telemetry-profile-cpu` |
| `profile_memory` | `bool` | `True` | `TELEMETRY_PROFILE_MEMORY` | `--telemetry-profile-memory` |
| `otel` | `bool` | `False` | `TELEMETRY_OTEL` | `--telemetry-otel` |
| `tags` | `dict[str, str]` | `{}` | `TELEMETRY_TAGS`, a JSON object | `--telemetry-tags` |

**`delivery`**, `DeliverySettings`:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `resources` | `str \| None` | `None` | `DELIVERY_RESOURCES` | `--delivery-resources` |
| `listed` | `str \| None`, a comma string | `None` | `DELIVERY_LISTED` | `--delivery-listed` |
| `via` | `str \| None` | `None` | `DELIVERY_VIA` | `--delivery-via` |
| `max` | `str \| int \| None`, a whole number or `all` | `None` | `DELIVERY_MAX` | `--delivery-max` |

**`openapi`**, `OpenAPISettings`:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `enabled` | `bool` | `True` | `OPENAPI_ENABLED` | `--openapi-enabled` |
| `title` | `str \| None` | `None`, the server's name | `OPENAPI_TITLE` | `--openapi-title` |
| `description` | `str \| None` | `None`, the distribution's summary | `OPENAPI_DESCRIPTION` | `--openapi-description` |
| `servers` | `list[dict]` | `[]` | `OPENAPI_SERVERS`, a JSON array | `--openapi-servers` |

**`health`**, `HealthSettings`:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `ready_timeout` | `float`, `> 0` | `5` | `HEALTH_READY_TIMEOUT` | `--health-ready-timeout` |
| `ready_ttl` | `float`, `>= 0` | `2` | `HEALTH_READY_TTL` | `--health-ready-ttl` |
**`store`**, `StoreSettings`:

| Field | Type | Default | env | arg |
|---|---|---|---|---|
| `url` | `SecretStr` | `memory://` | `STORE_URL` | `--store-url` |
| `prefix` | `str \| None`, not empty | `None`, the server's name | `STORE_PREFIX` | `--store-prefix` |

## Writing a component

For a server author. This states no rule the rows above don't.

```python
import logging
import sys

import httpx
from pydantic import BaseModel

from kubed.mcp import Component, Config, Field, QuickMCP, config

log = logging.getLogger(__name__)


@config("backend")
class Backend(Config):
    url: str = Field(
        "https://backend.example.com", doc="The backend's address.", env="BACKEND_URL"
    )


class BackendComponent(Component):
    section = Backend

    def register(self, mcp: QuickMCP, section: BaseModel | None) -> None:
        assert isinstance(section, Backend)
        url = section.url
        mcp.singleton(httpx.AsyncClient, lambda: httpx.AsyncClient(base_url=url))

    async def start(self, section: BaseModel | None) -> None:
        assert isinstance(section, Backend)
        log.info("backend: %s", section.url)


mcp = QuickMCP("grid", components=[BackendComponent()], argv=sys.argv[1:])
```

A tool takes `client: Inject[httpx.AsyncClient]`, and the operator sets `BACKEND_URL`. The
container owns the client: it builds and enters it on first use (DI-4), closes it when serving ends
and builds it again on first use after (DI-10), so the component needs no `stop`. `register` runs
once, at construction, and `start` at each lifespan entry, so a `start` does only what is safe to
repeat.
