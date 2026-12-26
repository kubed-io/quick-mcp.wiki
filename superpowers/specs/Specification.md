# The kubed-mcp spec

What the library does, one area per file. Each requirement is numbered, says one thing, and is true
of the code unless it is tagged *(proposed)*. An agent that reads every file here can rebuild the
package: the requirements and use cases are in the area files.

The spec holds the present only. Why a requirement is the way it is, and what it replaced, is in
the dated designs and plans in [plans/](../plans/), each of which opens with a History header naming
the requirement ids that hold it now. Setting up the repo, running the tests and shipping are in
CONTRIBUTING.md.

## Areas

| Area | IDs | Covers |
|---|---|---|
| [Package](package.md) | PKG | The distribution and its import path, the namespace, the Python range, the dependency on FastMCP, versions, publishing, the release notes |
| [App](app.md) | APP | `QuickMCP`: the FastMCP server it wraps, what it passes through, its lifespan and call middleware, `mcp.auth` and `run()` |
| [Container](container.md) | DI | Recipes keyed by type, the singleton, session and transient lifetimes, the order rule, teardown, overrides, `Inject[T]`, `lookup` and `resolve` |
| [Entry points](entrypoints.md) | ENT | Interfaces that installed distributions implement: `Group` and its checks, picking by name, scheme or `kind`, the typed config union, test additions, `Implementations[Base]` in the container, and kubed-mcp's own groups |
| [Facade](facade.md) | FAC | The names each of the fourteen modules exports, the FastMCP and MCP SDK names among them the same objects, what importing them loads, and `request_values()` |
| [Plugins](plugins.md) | PLUG | `add_plugin`, `add_loader` and the registry, loaders, the Claude plugin manifest, namespaces, and serving a plugin's skills, its commands as prompts, its agents and its rules |
| [Skills](skills.md) | SKL | The serving rules the plugin layer applies to every skill: catalogues, strict loading, the entry-only listing, reserved names, hidden paths, folders and their indexes, the Skills extension and its SEP-2640 conformance |
| [Telemetry](telemetry.md) | TEL | The `telemetry` section, the signals' lifetime, the start line, profiles to Pyroscope and their source links, OpenTelemetry from the standard `OTEL_*` variables, the link from spans to profiles, trace ids on log records, FastMCP's call metrics, and the client on request spans |
| [Rules](rules.md) | RUL | A plugin's rules: how they are found, the trigger and globs each is listed with, `rule://` resources and their folders, the `io.kubed/rules` extension (`rules/list`, `rules/get`), and what a client does with an entry |
| [Delivery](delivery.md) | DLV | What a client can take and what is listed for it: `X-MCP-Resources` and the resource tools, `X-MCP-Listed`, the `X-MCP-Via` preset, the `X-MCP-Max` skills cap, the `X-MCP-Show` tools shown whatever the client can take, defaults per config and per client, instructions per request |
| [Client](client.md) | CLT | Which client is calling: one `Client` per request from a cascade of an explicit header or query, the `clientInfo` and the `User-Agent`, a gateway's own name ignored, the table of known clients and how a server adds to it, and the span attributes |
| [Bundles](bundles.md) | BND | *(proposed; not scheduled)* A server's plugins as a Claude Code marketplace: the routes, the archive per bundle, and translating served text back into a local plugin's forms |
| [Config](config.md) | CFG | The one composed config: sections registered by key, items sourced from the file, env vars and arguments with explicit names, provenance, sensitive values, the schema, injection by section, and the removed env vars it refuses |
| [Components](components.md) | CMP | The component interface, start and stop, the built-ins (server, telemetry, delivery, logging, openapi, health, redis, store), six of them with a section, the config's own `transport`, `server.openapi`, and the hook that supplies a built-in's section in code |
| [Resources](resources.md) | RES | Resource libraries: a scheme with its collections, items and specials answered by a per-request hook, found by entry point or `mcp.add_library`, their folders and indexes, listing, unlisted specials, `resource_link`, completion and the Resources page |
| [Gateway](gateway.md) | GW | Serving through a multiplexing gateway: the resource prefix a route injects, taken off incoming addresses and written into every address in served text |
| [Redis](redis.md) | RDS | The `redis` section's parts and its computed secret `url`, the `Redis` resource that gives the store, the bus and a server's own code their clients, and the one base prefix |
| [Store](store.md) | STO | The `store` section and its engine by name (`memory`, `redis`), `Store`: values by key, compare-and-set by `update`, expiry and `touch`, listing by prefix, the connection and the conformance suite |
| [Bus](bus.md) | BUS | `Bus`: publish, listen and wait for a change on a topic, at most once, on the store's engine |
| [Queue](queue.md) | QUE | Server work as Docket tasks through `Inject[Docket]`, and `Inbox`: messages for one named reader, kept until acknowledged, on the store's engine |
| [Tasks](tasks.md) | TSK | `TasksComponent`: MCP tasks through FastMCP's `TasksExtension` on the store's engine, its settings as code arguments, work before the drain, and values carried into the worker |
| [OpenAPI](openapi.md) | OAS | Routes declared with `mcp.route`, their request and response models, the OpenAPI 3.1 document built from pydantic's schemas, the served `/openapi.yaml`, `/openapi.json` and `/config.schema.json`, and the `generated/` folder |
| [Health](health.md) | HLT | The components' `health()` and `ready()`, the `/started`, `/health` and `/ready` probes, `HealthComponent`'s timings, and the store's report |
| [Auth](auth.md) | AUTH | *(proposed in part)* Sign-in as two components: one server token, JWTs from an OIDC issuer, both or nothing, who gets in on `/mcp` and on routes, and the `Principal` a call, a route and a background task get |
| [Docs generation](docgen.md) | DOC | The Tools, Configuration and Endpoints wiki pages written from the server, with notes and `--check` |
| [CLI](cli.md) | CLI | `kubed.mcp.Cli`: the command word, the stages, commands from components, a command's own arguments, help from the config, and exit codes |
| [Logging](logging.md) | LOG | The `logging` built-in: one handler and format, the libraries' loggers brought under it, traffic and held loggers, and `Logs` |

An area file avoids the names of the wiki's top-level pages. A GitHub wiki addresses a page by its
basename, ignoring case and folder, so `specs/home.md` would answer to the same address as
`Home.md`.

## Ids

- An id is the area's prefix and a number: `PKG-3`. Numbers count up within an area and are never
  reused. A removed requirement leaves a gap.
- A requirement that is not built yet is written like the others and tagged *(proposed)*. The tag
  comes off in the change that builds it. A proposed requirement that replaces a built one names
  it.
- A behaviour change edits its area file in the same change.
- Each rule has one owner, the area whose subject it is. Another area that needs it links the id
  instead of restating it, and a requirement reduced to a pointer keeps its id.
- Requirements cite each other by id, and code by symbol name (`kubed.mcp.__version__`), never by
  line number.
- Statements only: present tense, no dates, issue numbers or history. The repository is public, so
  no hostnames or personal names. The maintainer is Dr K, and examples use `example.com`.
