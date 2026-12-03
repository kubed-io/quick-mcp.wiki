# Entry points and the container: design

> **History.** Designed with hotline, the first server whose interface (its agent backends) other
> distributions implement. What it asks for lives in the living spec as *(proposed)* rows:
> [entry points](../specs/entrypoints.md) (ENT-1 to ENT-12), [container](../specs/container.md)
> (DI-18, DI-19), [tasks](../specs/tasks.md) (TSK-5's and TSK-9's injection) and
> [health](../specs/health.md) (HLT-2's `name`). The plan is
> [2026-12-03-entry-points.md](2026-12-03-entry-points.md). The research behind it is summarised
> under Sources.

## Why

Dr K's inspiration is duploctl: a host that loads implementations it never imports, by name, and
hands each the collaborators it needs. His example is a filesystem that could be local, WebDAV or
S3. Each implementation is registered in a `pyproject.toml` entry-point group, and the server's
container builds the one that is configured.

Three callers already do this by hand, or will:
- **hotline:** `backends.hotline.kubed.io`. The entry's name is the backend's `kind`; the config's
  `agents:` is a union of each kind's model; one instance serves every agent of its kind.
- **krm-py:** `krm.kubed.io` and its subgroups, which resolve to functions.
- **duploctl:** `duplocloud.net`, `clients.duplocloud.net` and `formats.duplocloud.net`.

Three of kubed-mcp's own registries pick an implementation by URL scheme:
- the plugin loaders (PLUG-9, shipped);
- the store's engines (STO-2);
- the inbox's engines (QUE-7).

## How pyproject entry points work

- **`[project.scripts]`** is the group `console_scripts`. pip makes each entry a command, which is
  what the CLI uses.
- **`[project.entry-points."<group>"]`** is any group a program chooses. A distribution names
  `name = "module:attr"`. The program reads `importlib.metadata.entry_points(group=...)`, which
  reads metadata and imports nothing, and calls `.load()` on the one it wants, which imports it.
  Installing a distribution adds implementations without the program changing.

## What duploctl teaches, and what we do differently

| duploctl | kubed-mcp |
|---|---|
| The entry's name is the kind, and `@Resource("tenant")` sets `cls.kind` too | `name_attr="kind"`: the class says its name and the group checks that the two agree |
| The decorators wrap `__init__` to set `self.client` and `self.tenant_svc` | The container builds the implementation, whose `__init__` asks by annotation. Nothing wraps it (ENT-1) |
| `load_client` keeps one per name; `load(kind)` builds one per call | The group's `lifetime`: singleton or transient |
| `duplo.load("tenant")`, called from resource code | `Implementations[Base].load(name)`, injected, for a name that is data (ENT-10). A collaborator a class could declare is declared, not loaded |
| `entry_points()` at module import, kept process-wide | Read once per `Group`; implementations imported on first use (ENT-3, ENT-4) |
| An unknown name lists the available ones | The same, in every group error (ENT-5) |

## Decisions

1. **Groups are named `<what>.<project>.kubed.io`,** as duploctl and krm-py name theirs.
2. **Discovery reads metadata; loading imports.** `names` imports nothing, and `get` imports one
   implementation, as fsspec defers its imports. `union` imports every implementation, because the
   config's schema needs every model. That cost is accepted, and paid when the config's module is
   imported.
3. **Fail fast and name everything.** An unknown name, a broken import, a wrong type or a name two
   distributions both register is an error naming the group, the name and the distribution, and
   listing what is installed. Nothing is skipped with a warning. stevedore's `DriverManager`,
   OpenTelemetry's exporter lookup and pluggy all fail fast. `EntryPoints[name]` returns the first
   match silently, so the group checks for duplicates itself, as stevedore's
   `error_on_conflict`, Guice's `MapBinder` and fsspec's `clobber=False` do.
4. **`Implementations[Base]` is a keyed service, not a service locator.** It matches .NET 8's keyed
   services, Guice's `MapBinder`, Spring's `Map<String, T>` and wireup's `Mapping[K, T]`. It is
   one group's implementations of one `Base`, injected by annotation, and the name it takes is
   data (a config entry's `kind`, a URL's scheme). It answers only its own group's names.
5. **`mcp.resolve(T)` is for the edges.** It resolves the root objects where a framework hands the
   server control: a route handler, a component's `start`, a worker's entry point. That is the
   "resolve" of Register-Resolve-Release. Tools, prompts and factories take `Inject[T]` or a
   parameter. Outside a call it resolves only what lives until shutdown. A transient or a session
   there is refused, because nothing would end it, and .NET's scope validation refuses the same.
6. **Lifetimes are checked as every recipe is.** `Implementations` carries its group's lifetime,
   and DI-9's order rule applies to whatever depends on it, so a singleton can't capture a
   transient group's instances. This is Seemann's captive dependency.
7. **Groups are fixed before the first call.** `add_group` after serving starts is an error.
   Adding a group late is temporal coupling.
8. **Tests add, replace and remove.** `Group.add(..., replace=False)` refuses to shadow a name
   unless asked, and its handle removes the addition, as wireup's override and FastAPI's
   `dependency_overrides` restore. Replacing one implementation in a container is the container's
   `override`, keyed by its class.
9. **What kubed-mcp moves onto groups:** the store's engines, the inbox's engines and the plugin
   loaders. Each keeps its programmatic `add_*`.
10. **What kubed-mcp doesn't do:**
    - Components are never discovered. Installing a package would add tools to a server silently,
      so a server names its components.
    - OpenTelemetry's exporters stay OpenTelemetry's.
    - A filesystem is fsspec's: it already picks an `AbstractFileSystem` by URL through its own
      entry points.

## Found with hotline, built elsewhere

- **DI-19:** `inspect.signature(..., eval_str=True)` evaluates the return annotation too, so a
  factory defined inside a function with a lazily imported return type fails at its first resolve
  with a `NameError`.
- **TSK-5 and TSK-9:** `before_drain` and `work=` functions run with no MCP request, so they need
  the container bound to find `Inject[T]`.
- **HLT-2:** a component with a root section reports under its class name; `name` fixes that.

## Not now

- **`mcp.scope()` for transients outside a call.** No caller needs one yet.
- **CLI subcommands contributed by a group,** as duploctl's resources bring commands.
- **dishka-fastmcp** is prior art for a scoped container on FastMCP. Its session caveats are worth
  reading before kubed-mcp's session lifetime changes.

## Sources

- **Fowler,** "Inversion of Control Containers and the Dependency Injection pattern": constructor
  injection by default; DI against a service locator; separate configuration from use.
- **Seemann:** Composition Root, Register-Resolve-Release, service locator as a role and not a
  mechanism, captive dependency, temporal coupling, ambient context.
- **Microsoft.Extensions.DependencyInjection:** lifetimes, scope validation and keyed services.
- **Guice Multibindings and Spring's autowired maps.**
- **Python plugin systems:** the PyPA guide "Creating and discovering plugins",
  `importlib.metadata`, pluggy, stevedore, fsspec's registry and OpenTelemetry's configuration.
- **Python containers:** dishka, svcs, dependency-injector, wireup, that-depends, punq and
  FastAPI's `Depends`, with their lifetimes, cleanup, overrides and keyed lookups.
