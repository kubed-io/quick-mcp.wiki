# The store by name, with the prefix as the base Implementation Plan

> **History.** Written on 2026-12-03 for sub-issue #149, PR #157: Task 2 of [the config-surface
> plan](2026-12-03-config-surface.md), with the parent's two rulings (the tasks bridge, and the bus
> on `subscriber()`) and what checking it against `issue-147`'s code found. This file is Task 2's
> record and overrides that plan's Task 2 text where they differ. Built in PR #157. It builds
> [store](../specs/store.md) STO-15 to STO-20, [entry points](../specs/entrypoints.md) ENT-13 and
> CMP-7's store sentence, and STO-21 for the store and `mcp.store_prefix` (its bus and Docket
> clauses stay *(proposed)* for Tasks 3 and 4). It overtakes `store.url`, `STORE_URL`, the `rediss`
> entry and the choice of engine by URL scheme.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The store's engine is chosen by name (`store.engine`: `memory` or `redis`), the `redis`
engine gets its clients from Task 1's `Redis` resource, and `mcp.store_prefix` is the one base prefix.

**Architecture:** An `Engine` is now an instance the container builds from `stores.mcp.kubed.io` by
name, with `client()`, `subscriber()` and `where`. `Store` asks its engine for the running loop's
client on every operation and owns no client. `Bus` still wraps a `Store` until Task 3, and takes
every client it uses from `subscriber()`. `tasks.py` gets a bridge so it runs without `store.url`
until Task 4 deletes its section.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pydantic `>=2.12`, redis-py 8.2, burner-redis
0.1.7, pydocket 0.33.2, pytest with `pytest-asyncio` (`asyncio_mode = "auto"`), ruff.

**Spec:** the rows in [store.md](../specs/store.md) (STO-15 to STO-21) and
[entrypoints.md](../specs/entrypoints.md) (ENT-13), already in the spec as *(proposed)*, and
[the design](2026-12-03-config-surface-design.md). This change needs no spec file of its own: the
design it settles is below.

## The design this settles

- **The section.** `store` (`StoreSettings`) has `engine: str = "memory"` (`STORE_ENGINE`,
  `--store-engine`) and `prefix: str | None`, not empty (`STORE_PREFIX`, `--store-prefix`). There is
  no `url`. A field validator checks `engine in STORES.names`, which imports no engine, and fails
  with `unknown engine '<name>'; use <names joined with " or ">`. A `RuntimeError` from an empty
  group becomes the `ValueError` the config layer names the field of, as `_checked` did.
- **The engines.** `Engine` is the group's interface. `MemoryEngine()` takes nothing and keeps one
  burner-redis per event loop, process-wide, in `store._engines` keyed by `id(loop)`.
  `RedisEngine(redis: Redis)` is `remote`, and returns the `Redis` resource's `client()` and
  `subscriber()`. The container builds both from `Implementations[Engine].load(name)` (ENT-1,
  ENT-10). `pyproject.toml` registers `memory` and `redis` only, and `STORES` has no `scheme_attr`.
  `Group.for_url`, `Group.scheme_attr` and `Implementations.load_url` stay: `LOADERS` uses the
  first two, and the third is public.
- **The store.** `Store(engine, *, prefix)` asks `await engine.client()` on every operation through
  `_conn()`, so a store built on one loop works on another. `__aenter__` pings a `remote` engine and
  `__aexit__` closes nothing: the `Redis` resource owns the clients (STO-19). Anything but an
  `Engine` is a `TypeError` (Review Focus 1).
- **The guard.** `_guarded(engine, noun)` is a module-level async context manager in `store.py`. On a
  `remote` engine it turns redis-py's `MaxConnectionsError` into
  `StoreUnavailable("the <noun> at <where> has no free connection: the pool is full")`, and a
  `ConnectionError` or `TimeoutError` into
  `StoreUnavailable("the <noun> at <where> can't be reached: <ErrorType>")`, both `from None`. Every
  other error, and every error on a non-remote engine, passes through. Every message names
  `engine.where`, never a credential, so `_masked` goes.
- **The built-in.** `_StoreComponent.register` registers `Store` and `Bus` on
  `engine=settings.engine, prefix=mcp.store_prefix`. `start` logs `store: <engine>, prefix <prefix>`
  and, when `STORES.get(engine).remote`, resolves `Store`, so a failed ping fails the boot.
- **The prefix.** `QuickMCP.store_prefix` is read-only: `store.prefix`, else the server's name.
- **The bus (ruling).** `Bus(engine, *, prefix)` still wraps `Store(engine, prefix=prefix)`. Every
  client it uses, `publish` included, comes from `await engine.subscriber()` through the async
  `Bus._subscriber()`, which replaces the `_client` property. Its guard is `_guarded(engine, "store")`,
  and its subscribe-timeout message names `where`. Task 3 moves `publish` to `client()` and renames
  the noun.
- **The tasks bridge (ruling).** Until Task 4 deletes it, `tasks.py` checks `tasks.url`'s scheme
  itself (`memory`, `redis` or `rediss`, else `unknown scheme '<s>'; use memory://, redis:// or
  rediss://`). With `tasks.url` unset it uses `redis.url` under the `redis` engine and `memory://`
  under any other. Docket's name falls back to `<store_prefix>-tasks`, and the clash check compares
  against `mcp.store_prefix`. This is TSK-14's behaviour and earns no CHANGELOG line.

### Checked against the code (`issue-147`, Task 1 merged)

What the notes say holds: `_provided` is set (`app.py:385`) before the components register
(`:465`); `STORES.names` imports nothing; `Implementations.load` builds through the container; Task 1
left `tasks.py` as on `main`. Beyond the notes:

1. **`test_bus.py:278` and `:301` break here, not in Task 3.** The new guard drops the
   `?max_connections` advice, and `Bus` takes no URL. Task 2 rewrites `:278` and deletes `:301`.
2. **Server-level tests need environment variables, not an `Engine`.** Twelve tests in
   `test_store_builtin.py` and `test_tasks.py` build a `QuickMCP` on the redis leg. So the conftest
   has one parametrized `engine_name`, with `engine` and `store_environ` both built from it.
3. **`test_store.py` has more URL tests than the notes list.** All are named under Task 1's
   "Breaks on purpose", with what each becomes.
4. **`test_entrypoints.py` needs no change.** Its `Store` is a class of its own, and its `for_url`
   tests use groups of their own, which stay.
5. **The issue's `test_masked_hides_credentials`** exists twice: under that name in
   `test_store_builtin.py:204` and as `test_a_url_is_masked_for_a_message` in `test_store.py:185`.
   Both are deleted.
6. **Spec text Task 2 makes false outside `store.md`:** BUS-2's "built from the `store` section's
   URL (STO-2)", BUS-6's `?max_connections=N`, TSK-1's and TSK-3's "the store's url" and their STO-2
   links, and components.md's `store` bullet and table. Task 2 corrects only those clauses (see
   Task 2 below). No tag moves in `bus.md` or `tasks.md`. Dr K settled this: the parent's "no spec
   change for the bridge" meant no new requirement for it, not leaving clauses false.

## Global Constraints

- **Git.** Every commit is signed (never `--no-gpg-sign`). Stage exact paths with `git add <path>`:
  never `git add -A`, `git add .` or `git commit -a`. Never force-push and never `git stash`.
- **Every task ends green:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and
  `.venv/bin/ruff check .` from the repository root (CI runs `pytest` and `ruff check .`). After
  `pyproject.toml` changes, run `.venv/bin/pip install -e .[test,tasks] --no-deps` first, because
  entry points are read from the installed `dist-info`.
- **The redis legs are CI-only.** The pod has no Redis, so each leg that needs one skips unless
  `STORE_TEST_REDIS_URL` is set. CI sets `redis://localhost:6379/0` beside a `redis:8` service with no
  password. A test that can run without a server must: a client built and never connected, the
  unreachable `127.0.0.1:1`, or a spy engine. Never report a CI-only leg as verified here.
- **Never loosen an assertion.** A test that must change asserts at least as much of the new
  behaviour. A test of something removed is deleted and named under "Breaks on purpose".
- **Hosts go in module constants** (`HOST = "127.0.0.1"`) and asserts compare whole strings or the
  constant, because CodeQL flags host-looking literals in `in` asserts.
- **No secret in an error, a log line or a repr.** Test secrets are made-up strings (`s3cret`).
  No real hostnames or names: `127.0.0.1`, `localhost`, `example.com`, "Dr K".
- **`kubed/` stays a PEP 420 namespace**, with no `__init__.py`. `kubed.mcp.store` imports no engine
  module at import time: `burner_redis` and `redis` are imported in `check()` and `client()` only.
- **`store.py` imports `Redis` at module level** (`from .redis import Redis`), because the container
  reads `RedisEngine.__init__`'s annotation at runtime. `kubed.mcp.redis` imports no `redis` module.
- **Tests** carry `pytestmark = pytest.mark.unit`, go through `QuickMCP(...)`, `Client`,
  `mcp.resolve` and the public classes, and set sources with `environ=`, `argv=`, `config=` and
  `environ={"CONFIG_FILE": path}`.
- **The spec goes in the same PR.** Commit in the wiki (`docs/`) on this sub-issue's wiki branch,
  `issue-149` (this plan is already there), push with
  `git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-149`, then commit the
  `docs` pointer here. Never push the wiki's `issue-147` or `master`: `issue-147` takes these
  commits when this PR merges. Spec text is present tense, with no issue numbers and no names but
  Dr K.

## Review Focus

1. **A 0.9 caller passes a URL to `Store(...)` or `Bus(...)`.** A person upgrading expects an error
   that says what changed, not an `AttributeError` from inside. Task 1,
   `test_a_url_is_no_engine`.
2. **`STORE_ENGINE=Redis`, or another near-miss.** A person expects the load to fail and list the
   names, never to start silently on `memory`. Task 1, `test_an_unknown_engine_is_a_load_error`'s
   `Redis` case.
3. **A store used from a second event loop**, such as a worker thread's `asyncio.run`. A person
   expects it to work on that loop's client. Task 1, `test_a_store_built_on_one_loop_is_used_on_another`.
4. **`STORE_ENGINE=redis` with nothing listening.** A person expects the boot to fail naming the
   host and port, never the password. Task 1,
   `test_an_unreachable_redis_fails_the_boot_naming_host_and_port_only`.
5. **A 0.9 deployment that still sets `STORE_URL`.** Until CFG-21 (the epic's Task 5) it is ignored,
   and the server starts on `memory`. Task 1's `test_the_store_url_is_gone` pins that, and Task 5
   turns that leg into CFG-21's load error.

---

### Task 1: The engine by name, the store on it, and the bus and tasks bridged

**Delivers:** STO-15 to STO-20, ENT-13, CMP-7's store sentence, and STO-21 for the store and
`mcp.store_prefix`.

**Files:**
- Modify: `kubed/mcp/store.py` (module docstring, `_engines`, `_masked` deleted, `Engine`,
  `MemoryEngine`, `RedisEngine`, `_guarded`, `STORES`, `_make_store`, `Store`)
- Modify: `kubed/mcp/bus.py` (module and class docstrings, imports, `Bus.__init__`, `_subscriber`,
  `publish`, `listen`, `_Listener._next`, `_make_bus`)
- Modify: `kubed/mcp/_builtins.py` (`_scheme` and `_checked` deleted, `StoreSettings`,
  `_StoreComponent`, `_builtin_components`)
- Modify: `kubed/mcp/app.py` (`QuickMCP.store_prefix`, the `StoreSettings` import)
- Modify: `kubed/mcp/tasks.py` (the `_checked` import, `TasksSettings._known_scheme`, the `url`
  field's `doc`, `TasksComponent.register`)
- Modify: `pyproject.toml:94` (the `rediss` line goes)
- Test: `tests/conftest.py`, `tests/test_store.py`, `tests/test_store_builtin.py`,
  `tests/test_store_notify.py`, `tests/test_bus.py`, `tests/test_tasks.py`,
  `tests/test_components.py`

**Interfaces:**
- Consumes (Task 1 of the epic, in `kubed/mcp/redis.py`): `RedisSettings(host, port, db, username,
  password, ssl)` with `url -> SecretStr`; `Redis(settings)` with `async client()`,
  `async subscriber()`, `address` and `aclose()`, a container singleton entered and closed by the
  container.
- Produces, in `kubed/mcp/store.py`:

```python
class Engine:
    remote: ClassVar[bool] = False         # True: a redis-py client; guarded and pinged
    @classmethod
    def check(cls) -> None: ...            # import what it needs, or ImportError
    async def client(self) -> Any: ...     # raises NotImplementedError
    async def subscriber(self) -> Any: ... # default: await self.client()
    @property
    def where(self) -> str: ...            # default: type(self).__name__

class MemoryEngine(Engine):                # where == "memory"; subscriber is client
    def __init__(self) -> None: ...
class RedisEngine(Engine):                 # remote = True; where == redis.address
    def __init__(self, redis: Redis) -> None: ...

@asynccontextmanager
async def _guarded(engine: Engine, noun: str) -> AsyncIterator[None]: ...

STORES = Group("stores.mcp.kubed.io", base=Engine, required=True, distribution="kubed-mcp")

class Store:
    def __init__(self, engine: Engine, *, prefix: str) -> None: ...
    async def _conn(self) -> Any: ...      # await self._engine.client()

async def _make_store(engines: Implementations[Engine], *, engine: str, prefix: str) -> Store: ...
```

- Produces, elsewhere:

```python
# bus.py
class Bus:
    def __init__(self, engine: Engine, *, prefix: str) -> None: ...
    async def _subscriber(self) -> Any: ...   # await self._store._engine.subscriber()
async def _make_bus(engines: Implementations[Engine], *, engine: str, prefix: str) -> Bus: ...
# _builtins.py
class StoreSettings(Config): engine: str; prefix: str | None
class _StoreComponent(Component):
    def __init__(self) -> None: ...
# app.py
QuickMCP.store_prefix: str                    # read-only property
```

- Produces, in `tests/conftest.py`: `engine_name` (params `memory`, `redis`; the redis leg skips
  unless `STORE_TEST_REDIS_URL` is set), `store_environ(engine_name) -> dict[str, str]`
  (`STORE_ENGINE`, plus `REDIS_HOST`, `REDIS_PORT`, `REDIS_DB`, and `REDIS_USERNAME`,
  `REDIS_PASSWORD` and `REDIS_SSL=true` when the URL has them), and the async `engine(engine_name)`
  (`MemoryEngine()`, or `RedisEngine(Redis(RedisSettings(**parts)))` whose `Redis` is closed after
  the test). One helper `_redis_parts(url) -> dict[str, Any]` reads `urlsplit`: host, port (default
  6379), db from the path (default 0), username, password `unquote`d, and `ssl` for `rediss`.
  `store_url` goes.

- [ ] **Step 1: Test support.** Write the `conftest.py` fixtures above. `store` builds
  `Store(engine, prefix=...)`, and its cleanup scans and deletes through `await entered._conn()`.
  `bus` builds `Bus(engine, prefix=...)`. Every test that took `store_url` takes `engine`,
  `store_environ` or both. A test that skipped on `store_url == "memory://"` skips on
  `not engine.remote`, or on `engine_name == "memory"` where it has no engine.

- [ ] **Step 2: Write the failing tests in `tests/test_store_builtin.py`.** Module constant
  `HOST = "127.0.0.1"`.
  - `test_every_server_has_a_store_section_at_its_defaults`: `mcp.config.store.engine == "memory"`,
    `prefix is None`, `"store"` in `config_schema()["properties"]`, and `"url"` not in
    `config_schema()["$defs"]["StoreSettings"]["properties"]`.
  - `test_an_unknown_engine_is_a_load_error` (STO-16, Review Focus 2): `ConfigError` for each of
    `environ={"STORE_ENGINE": "nope"}` (text holds `store.engine (env STORE_ENGINE)`),
    `argv=["--store-engine", "nope"]` (`store.engine (arg --store-engine)`), and a `CONFIG_FILE`
    holding `store: {engine: nope}` (`store.engine (file <path>)`). Each text holds
    `unknown engine 'nope'; use memory or redis`. `STORE_ENGINE=Redis` gives
    `unknown engine 'Redis'; use memory or redis`.
  - `test_the_store_url_is_gone` (STO-15, Review Focus 5): `config={"store": {"url": "redis://x"}}`
    raises `ConfigError` matching `store\.url`. With `environ={"STORE_URL": "redis://x"}`,
    `mcp.config.store.engine == "memory"` and no key of `mcp.config_sources` starts with `store.url`.
    `STORE_ENGINE=redis://` is the unknown-engine error for `'redis://'`.
  - `test_the_redis_engine_uses_the_redis_resource` (STO-17), with no lifespan entered:
    `mcp = QuickMCP("t", environ={"STORE_ENGINE": "redis"})`,
    `engines = await mcp.resolve(Implementations[Engine])`, `engine = await engines.load("redis")`
    and `redis = await mcp.resolve(Redis)`. Then `await engine.client() is await redis.client()`,
    `await engine.subscriber() is await redis.subscriber()`, and `engine.where == redis.address`.
    Nothing connects.
  - `test_an_added_engine_takes_what_it_needs_by_annotation` (ENT-13, ENT-1): inside
    `with STORES.add("mc", Fake):`, where `Fake(MemoryEngine)` has `__init__(self, redis: Redis)`
    keeping `self.redis` (defined at module level, where the container can resolve `Redis` from
    the module's globals), a server with `STORE_ENGINE=mc` runs a tool taking `Inject[Store]` and
    `Inject[Redis]`. The tool returns `store._engine.redis is redis` and `type(store._engine) is Fake`,
    and both are true.
  - `test_the_start_line_names_the_store` (STO-20): the `kubed.mcp.store` records at INFO are
    exactly `[(INFO, "store: memory, prefix t")]` for `QuickMCP("t", environ={})`. Inside
    `with STORES.add("redis", Spy, replace=True):`, where `Spy(MemoryEngine)` is not remote,
    `environ={"STORE_ENGINE": "redis", "STORE_PREFIX": "base"}` gives exactly
    `[(INFO, "store: redis, prefix base")]`. No record holds `://`.
  - `test_a_server_that_never_asks_opens_nothing`: spies on `MemoryEngine.client`,
    `Store.__aenter__` and `Store.__init__` record nothing across a `Client(mcp.server)` session.
    Add a subprocess leg (`sys.executable, "-I", "-c"`) that builds `QuickMCP("t")`, enters
    `Client(mcp.server)` under `asyncio.run`, and asserts that neither `burner_redis` nor `redis` is
    in `sys.modules`. If FastMCP itself imports `redis`, stop and report: do not drop the assertion.
  - `test_an_unreachable_redis_fails_the_boot_naming_host_and_port_only` (STO-18, Review Focus 4),
    with no Redis server: `environ={"STORE_ENGINE": "redis", "REDIS_HOST": HOST, "REDIS_PORT": "1",
    "REDIS_USERNAME": "u", "REDIS_PASSWORD": "s3cret"}`. Entering `Client(mcp.server)` raises, and
    `_found(error, StoreUnavailable)` has
    `str(error) == f"the store at {HOST}:1 can't be reached: ConnectionError"` and
    `__cause__ is None`. `"s3cret"` is in neither `str(error)` nor `caplog.text` at DEBUG. This
    replaces `test_a_refused_redis_fails_the_boot_without_its_password` at its exact-string strength.
  - `test_a_refused_credential_fails_the_boot` (CI-only, on `store_environ`'s redis leg): add
    `REDIS_USERNAME=nobody` and `REDIS_PASSWORD=s3cret`. Boot raises `StoreUnavailable` whose text
    starts with `f"the store at {host}:{port} can't be reached: "` and holds no `s3cret`.
  - `test_a_redis_store_is_pinged_at_start` (CI-only): kept, on `store_environ`.
  - `test_the_boot_line_hides_the_redis_password`: with `REDIS_PASSWORD=s3cret`, `caplog.text`
    holds `redis.password=***` and no `s3cret`. This replaces
    `test_the_boot_line_hides_a_set_store_url`.
  - `test_the_redis_resource_closes_at_shutdown_and_the_store_is_built_again` (STO-19), with no
    server: wrap `Redis.aclose` with a counter. Inside `with STORES.add("redis", Spy, replace=True)`,
    where `Spy(RedisEngine)` sets `remote = False`, a tool takes `Inject[Store]` and `Inject[Redis]`
    and returns `[id(store), id(redis)]` without an operation. Two `Client` sessions give the count
    1 after the first and 2 after the second, and different store ids and redis ids.
  - `test_store_prefix_is_the_servers_base` (STO-21): `QuickMCP("srv", environ={}).store_prefix ==
    "srv"`, and with `STORE_PREFIX=base` it is `"base"`. `mcp.store_prefix = "x"` raises
    `AttributeError`. Through tools on the base server, `Store.put("k", 1)`, then
    `await (await store._conn()).get("base:k") == b"1"`, and `bus._channel("t") == "base:bus:t"`.

- [ ] **Step 3: Write the failing tests in `tests/test_store.py`.** The conformance suite stays on
  the `store` fixture. Every `store._client.X(...)` becomes `(await store._conn()).X(...)`.
  - `test_a_store_built_on_one_loop_is_used_on_another` (Review Focus 3): a
    `Store(MemoryEngine(), prefix="p")` built in the test is used in
    `asyncio.to_thread(asyncio.run, work(store))`, where `work` does `put("k", 1)` and returns
    `get("k")`, which is 1. A spy engine whose `client()` records `id(asyncio.get_running_loop())`
    and returns that loop's burner shows two different loop ids after one `get` on each loop.
  - `test_two_stores_on_one_loop_share_records_by_prefix`: replaces
    `test_two_stores_on_one_memory_url_share_records`. Two `MemoryEngine()` stores with prefix `p`
    share `k`, a third with prefix `q` reads None, and a store entered after the first two left still
    reads the value.
  - `test_the_builtin_engines_are_memory_and_redis` (ENT-13): `STORES.names == ("memory",
    "redis")`, `STORES.scheme_attr is None`, `STORES.get("memory") is MemoryEngine`,
    `STORES.get("redis") is RedisEngine`, both subclasses of `Engine`, and
    `not MemoryEngine.remote and RedisEngine.remote`. This absorbs
    `test_the_three_builtin_schemes_are_the_groups_names` and `test_the_engines_name_their_schemes`.
  - `test_the_builtin_entries_are_in_the_distributions_metadata`: kept, now `{"memory", "redis"}`.
  - `test_a_store_unreachable_message_names_the_engine_not_a_credential`: a spy with `remote = True`
    and `where = "h:1"`. In `async with _guarded(spy, "store")`, raising redis-py's
    `ConnectionError("s3cret")` gives exactly `the store at h:1 can't be reached: ConnectionError`,
    and `TimeoutError` gives `... TimeoutError`. `MaxConnectionsError("s3cret")` gives exactly
    `the store at h:1 has no free connection: the pool is full`. Each has `__cause__ is None`. The
    same three under `noun="bus"` say `the bus at`. A non-remote spy re-raises the original error.
  - `test_a_refused_redis_is_unavailable_without_its_password`: rewritten on
    `RedisEngine(Redis(RedisSettings(host=HOST, port=1, username="u", password="secret")))`.
    `await store.__aenter__()` raises `StoreUnavailable`, with `str == f"the store at {HOST}:1 can't
    be reached: ConnectionError"`, no `secret`, and `__cause__ is None`. Afterwards `aclose()` the
    `Redis`.
  - `test_without_the_extra_building_a_store_names_it` (STO-12): parametrized over the factories
    `MemoryEngine` and `lambda: RedisEngine(Redis(RedisSettings()))`, with the engine modules
    hidden. `Store(factory(), prefix="p")` raises `ImportError` matching
    `^the store needs kubed-mcp\[store\]$`.
  - `test_a_url_is_no_engine` (Review Focus 1): `Store("memory://", prefix="p")` raises
    `TypeError` matching `^Store takes an Engine, got str$`, and `Bus("memory://", prefix="p")`
    raises one matching `^Bus takes an Engine, got str$`.
  - `test_an_unknown_engine_lists_the_installed_names`: replaces
    `test_an_unknown_scheme_lists_the_installed_schemes`. `StoreSettings(engine="amqp")` raises
    `ValueError` matching `unknown engine 'amqp'; use memory or redis`.
  - `test_a_distribution_adds_an_engine`: replaces `test_a_distribution_adds_a_scheme`. The temp
    dist registers `memcache` as `CacheEngine(MemoryEngine)` with no `schemes`, and the patched group
    has no `scheme_attr`. `"memcache" in group.names`. `StoreSettings(engine="memcache")` validates
    while the dist's `eng` module is still absent from `sys.modules`.
    `Store(group.get("memcache")(), prefix="p")` round-trips `k`. `StoreSettings(engine="amqp")`
    matches `unknown engine 'amqp'; use .*memcache`.
  - `test_a_missing_dependency_names_a_third_party_engine`: kept. The store is built as
    `Store(module.STORES.get("needy")(), prefix="p")`, with the same four asserts.
  - `test_the_store_group_is_required`: with no entry points, `module.STORES.names` raises
    `RuntimeError` matching `install kubed-mcp `, and `StoreSettings(engine="memory")` raises
    `ValueError` matching the same.
  - `test_a_server_that_never_opens_a_store_imports_no_engine`: the subprocess runs
    `StoreSettings(engine='redis'); STORES.names`.
  - `_engines_dist` builds its group without `scheme_attr`.
    `test_an_engine_works_beside_a_broken_sibling` replaces
    `test_a_scheme_works_beside_a_broken_sibling` (STO-16's last sentence):
    `StoreSettings(engine="memcache")` validates, `Store(group.get("memcache")(), ...)` round-trips,
    and `amqp` matches `unknown engine 'amqp'; use .*memcache`.
  - `test_an_engine_is_built_by_the_container` and
    `test_an_engine_that_cannot_be_built_names_the_group_and_distribution`: their config is
    `{"store": {"engine": "memcache"}}`, and the dist's engines drop `schemes`. The asserts are
    unchanged.

- [ ] **Step 4: Rewrite the bus, notify, tasks and components tests.**
  - `tests/test_bus.py`: the fixture sites take `engine`. `:112` reads `bus._store._prefix`
    unchanged. `:166`'s raw publish is `(await bus._subscriber()).publish`.
    `test_the_bus_never_uses_the_stores_client(engine, store)`: with `mine = await bus._subscriber()`
    and `theirs = await store._conn()`, on a non-remote engine `mine is theirs`, and on a remote one
    `mine is not theirs` and `mine.connection_pool is not theirs.connection_pool`. `:247` and `:269`
    patch `bus._store._engine`'s `subscriber` with an async function returning `_Fake(...)`. The
    match at `:248` is unchanged, and `:254` skips on `not engine.remote`.
    `test_a_full_pool_says_no_free_connection` replaces `:278`: through
    `_guarded(spy, "store")` on a remote spy, `MaxConnectionsError` gives text holding
    `no free connection` and neither `max_connections` nor `can't be reached`.
    `test_without_the_extra_building_a_bus_names_it` is parametrized over the two engine
    factories, as in the store's test.
  - `tests/test_store_notify.py`: `:144` takes `engine` and skips on `not engine.remote`. `:159`
    and `:184` take `real = await store._conn()` and
    `monkeypatch.setattr(store, "_conn", <async fn returning NoPublish(real) / Broken(real)>)` in
    place of assigning `store._client`. The asserts are unchanged.
  - `tests/test_store_builtin.py`, the rest: each `config={"store": {"url": store_url, ...}}` becomes
    `environ=store_environ | {...}`, with `STORE_PREFIX` for a prefix.
    `test_a_servers_own_store_url_says_to_hook_the_built_in` becomes
    `..._own_store_engine_...` with `engine: str = Field("x", env="STORE_ENGINE")` and the exact text
    `The env var 'STORE_ENGINE' is declared by both engine and store.engine; to keep your own, hook
    the built-in: hooks={'store': ...}`. `test_a_lost_connection_is_store_unavailable` skips on
    `not store._engine.remote` and patches `get` on `await store._conn()`.
    `test_the_store_closes_at_shutdown_and_is_built_again` keeps every id and value assert, cleans
    up with `Store(engine, prefix=name)`, and asserts `not hasattr(stores[0], "_client")` where it
    asserted `_client is None`. `test_the_bus_closes_at_shutdown_and_is_built_again` asserts
    `first._closed` where it asserted `first._store._client is None`.
  - `tests/test_tasks.py`: `test_the_section_defaults_to_the_stores_url_and_prefix` uses
    `environ={"STORE_PREFIX": "p"}` and expects `"memory://"` and `"p-tasks"`. It adds a redis case:
    `environ={"STORE_ENGINE": "redis", "REDIS_HOST": "localhost", "REDIS_PORT": "6380",
    "REDIS_DB": "3"}` gives `url == "redis://localhost:6380/3"`, with nothing entered.
    `test_the_store_never_sees_dockets_keys(engine, store_environ)` builds the server on
    `store_environ | {"STORE_PREFIX": prefix}`, opens `Store(engine, prefix=prefix)`, and scans
    through `await store._conn()` when `engine.remote`. `test_a_bad_tasks_value_is_a_load_error`
    and `test_a_tasks_name_equal_to_the_store_prefix_is_refused` are unchanged and must pass.
  - `tests/test_components.py`: `:75` asserts `mcp.config.store.engine == "memory"`, and `:111`
    becomes `("store.engine", "STORE_ENGINE", "--store-engine")`.

- [ ] **Step 5: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_store.py tests/test_store_builtin.py tests/test_bus.py tests/test_store_notify.py tests/test_tasks.py tests/test_components.py`
  Expected: errors on `MemoryEngine()` taking arguments, the missing `engine` field and
  `store_prefix`, and `_guarded` missing from `kubed.mcp.store`.

- [ ] **Step 6: Implement `store.py`, in this order.** `Engine` and the two engines (the memory
  body is today's `open` without the URL), `_guarded`, then `Store` (an `isinstance(engine, Engine)`
  check first, then today's `check()` and `ImportError` handling on `type(engine)`), `_conn()`, the
  remote ping in `__aenter__`, and every operation's client from `await self._conn()` inside
  `_guarded(self._engine, "store")`. Then `_make_store` (`Store(await engines.load(engine),
  prefix=prefix)`) and `STORES` without `scheme_attr`. Delete `_masked`, `Engine.schemes`,
  `Engine.closes`, `Engine.open`, `_close`, `_guard`, `_url`, `_closes` and `_client`. The
  docstrings say engine and name, not URL.

- [ ] **Step 7: Implement `_builtins.py` and `app.py`.** Add `StoreSettings.engine` with its
  `field_validator("engine")` (as the design says), delete `url`, `_known_scheme`, `_scheme` and
  `_checked`, and drop the imports ruff then reports as unused. `_StoreComponent()` takes no name:
  `register` sets `self._prefix = mcp.store_prefix` and registers `functools.partial(_make_store,
  engine=settings.engine, prefix=self._prefix)` and the same for `_make_bus`, and `start` logs and
  pings as the design says. `_builtin_components` builds `_StoreComponent()`. Add
  `QuickMCP.store_prefix` (property, no setter) returning
  `cast(StoreSettings, self._provided[StoreSettings]).prefix or self.server.name`.

- [ ] **Step 8: Implement `bus.py` (the ruling).** `Bus.__init__` raises `TypeError(f"Bus takes an
  Engine, got {type(engine).__name__}")` for a non-`Engine`, then wraps
  `Store(engine, prefix=prefix)`. Add `async def _subscriber(self)`, and delete the `_client`
  property. `publish` and `listen` take their client from it, and every `self._store._guard()`
  (`:104`, `:122`, `:222`) becomes `_guarded(self._store._engine, "store")`. The `:139` message is
  `f"the store at {self._store._engine.where} can't be reached: TimeoutError"`. `_make_bus` is
  `Bus(await engines.load(engine), prefix=prefix)`. The docstrings say engine, and drop
  `?max_connections=N`.

- [ ] **Step 9: Implement the tasks bridge (the ruling).** In `tasks.py`, replace the `_checked`
  import with a private `_docket_scheme(url: str) -> str`, which lower-cases the scheme and accepts
  `memory`, `redis` or `rediss`, else raises
  `ValueError(f"unknown scheme {scheme!r}; use memory://, redis:// or rediss://")`.
  `_known_scheme` calls it. The `url` field's `doc` says
  `"The tasks' engine, memory:// or redis://; redis.url with the redis store engine, else memory://, when unset."`.
  `register` takes the URL from `settings.url`, else
  `mcp._provided[RedisSettings].url.get_secret_value()` when `store.engine == "redis"`, else
  `"memory://"`. The name is `settings.name or f"{mcp.store_prefix}-tasks"`, and the clash compares
  `name == mcp.store_prefix` (keep the error text).

- [ ] **Step 10: Remove the `rediss` entry point and refresh the install.** Delete
  `rediss = "kubed.mcp.store:RedisEngine"` from `pyproject.toml`, then run
  `.venv/bin/pip install -e .[test,tasks] --no-deps`.

- [ ] **Step 11: Run the new tests, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_store.py tests/test_store_builtin.py tests/test_bus.py tests/test_store_notify.py tests/test_tasks.py tests/test_components.py`, then `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected: everything passes, the redis legs skip (`STORE_TEST_REDIS_URL is not set`), and ruff
  prints `All checks passed!`. Report the CI-only tests as unverified here.

- [ ] **Step 12: Commit.**

```bash
git add kubed/mcp/store.py kubed/mcp/bus.py kubed/mcp/_builtins.py kubed/mcp/app.py kubed/mcp/tasks.py pyproject.toml tests/conftest.py tests/test_store.py tests/test_store_builtin.py tests/test_store_notify.py tests/test_bus.py tests/test_tasks.py tests/test_components.py
git commit -m "feat(store): choose the store's engine by name, on the Redis resource"
```

**Breaks on purpose** (each is rewritten as above or deleted, never loosened):
- **Rewritten:** every `Store("memory://...")`, `Store(url, ...)`, `Bus(url, ...)`, `store_url`,
  `STORE_URL`, `store._client` and `bus._store._client` in the seven test files listed. In
  `test_store_builtin.py`: `test_an_unknown_scheme_is_a_load_error`,
  `test_a_refused_redis_fails_the_boot_without_its_password`,
  `test_the_boot_line_hides_a_set_store_url` and the start-line test. In `test_bus.py`: `:204`,
  `:247`, `:269` and `:278`. In `test_tasks.py`: `:54` and `:253-271`. In `test_components.py`:
  `:75` and `:111`.
- **Deleted, because the thing is gone:**
  - `test_store.py`: `test_an_unknown_scheme_is_refused` (`:150`, replaced by the engine-name tests),
    `test_a_url_is_masked_for_a_message` (`:185`) and `test_the_engines_name_their_schemes`
    (`:489`, absorbed as above).
  - `test_store.py:189`, `test_an_unreadable_url_is_a_value_error_without_its_password`: no URL is
    parsed any more. The client is built from the parts, and Task 1's reserved-characters test
    covers the password.
  - `test_store_builtin.py:204`, `test_masked_hides_credentials`.
  - `test_bus.py:301`, `test_an_unknown_scheme_is_refused`: a `Bus` takes no URL. Review Focus 1
    and STO-16's tests replace it.
  - The `memory://other` isolation case (STO-17: "no successor").

**Verify:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`. In
CI, `Test results` runs the redis legs.

---

### Task 2: The spec and the CHANGELOG

**Delivers:** STO-15 to STO-20 and ENT-13 lose *(proposed)*. The text they overtake goes, so
`store.md`, `entrypoints.md`, `components.md`, `bus.md`, `tasks.md`, `queue.md` and
`Specification.md` are true of Task 1's code. STO-21 stays *(proposed)*.

**Files:**
- Modify (wiki, `docs/superpowers/specs/`): `store.md`, `entrypoints.md`, `components.md`,
  `bus.md`, `tasks.md`, `queue.md`, `Specification.md`
- Modify: `CHANGELOG.md` (`[Unreleased]`)

**Interfaces:**
- Consumes: Task 1's names, as built. Produces nothing code reads.

- [ ] **Step 1: `store.md`.**
  - Drop the tag from STO-15 to STO-20, and delete their "It overtakes ..." sentences, STO-17's
    `memory://other` sentence with them.
  - Delete STO-2 and STO-11 whole. STO-16 already holds STO-2's one surviving sentence ("an engine
    that fails to import doesn't fail a name it isn't named by").
  - STO-4: "from the `store` section, on first use, or at start with the `redis` engine (STO-18)",
    and delete its *(proposed)* sentence except "STO-21 the prefix", which is reworded as
    "*(proposed)* STO-21 makes the prefix the server's one base".
  - STO-10 keeps only what STO-18 doesn't say: `StoreUnavailable` is a `RuntimeError` raised when the
    engine can't be reached, its message names `where` and no credential, and a database index out
    of range is Redis's own error at the first command, not the ping.
  - STO-13: delete the line clause. Keep "the boot line (CFG-11) shows every secret as `***`", now
    of `redis.password`.
  - Every other `memory://` and `redis://` in `store.md` (STO-3, STO-8, STO-9, STO-14) names the
    engine: "the `memory` engine", "the `redis` engine".
  - The area intro and "## The URL" heading say the engine by name.
  - STO-21: delete "and the inbox's boxes go under the base (QUE-4)", and keep the tag.
- [ ] **Step 2: `entrypoints.md`.** Drop ENT-13's tag and its "It overtakes" sentence. Delete
  "and inbox" from it. In ENT-11, delete the store sentence (`memory`, `redis` and `rediss` ... lists
  the installed schemes) and its *(proposed)* pointer, and keep the loader text.
- [ ] **Step 3: `components.md`.** CMP-7's store sentence becomes: "with the `redis` engine its
  start builds the `Store` and pings it (STO-18)". Delete both *(proposed)* clauses, moving the
  `Inbox` one into QUE-11. In the built-ins list, the `store` bullet reads "the engine and prefix of
  the server's `Store` and `Bus` ([store](store.md), STO-15)". The `store` table row becomes
  `engine`, as in STO-15.
- [ ] **Step 4: `bus.md`, `tasks.md` and `queue.md` (only what Task 1 makes false; no tag moves).**
  - BUS-2: "built from the `store` section's URL (STO-2)" becomes "built on the store's engine
    (STO-15)". On the `redis` engine it uses the `Redis` resource's subscriber client and pool
    (RDS-5), and on `memory` both use the process's one engine. Delete BUS-8's "built from the
    `store` section's URL" from its overtakes sentence.
  - BUS-6: delete "`?max_connections=N` on the URL raises the cap". BUS-9's tag and its overtakes
    sentence stay.
  - The intro of `bus.md`: "rides the store's engine". Every other `memory://` and `redis://` in
    `bus.md` (BUS-2, BUS-3, BUS-6) names the engine, as in `store.md`.
  - TSK-1: "The URL is the store's (STO-2)" becomes "The backend follows the store's engine
    (TSK-14)".
  - TSK-3: the `url` default cell becomes "`None`: `redis.url` with the `redis` engine, else
    `memory://`", and "(STO-2)" becomes "(TSK-14)".
  - QUE-11: add that the inbox gets its engine from `Implementations[Engine]` (ENT-13), and that the
    store built-in registers `Inbox` (CMP-7). It keeps its tag, because there is no `Inbox` yet.
- [ ] **Step 5: `Specification.md`.** The Store row reads "The `store` section and its engine by
  name (`memory`, `redis`), `Store`: ...", with no *(proposed)*. The Bus row reads "... on the store's
  engine". The Tasks row is unchanged.
- [ ] **Step 6: `CHANGELOG.md`.** Under `[Unreleased]`, add to `### Added`:
  "`mcp.store_prefix` is the one base prefix everything a server keeps starts from." Add a
  `### Changed` after `### Added` with the two lines:
  - "**BREAKING:** `store.url` and `STORE_URL` are replaced by `store.engine` (`STORE_ENGINE`,
    `memory` or `redis`) and the `redis` section; the `rediss` engine is gone, TLS is `redis.ssl`."
  - "**BREAKING:** `Store(...)` and `Bus(...)` take an `Engine`, not a URL, and `Engine` is now built
    by the container with `client()` and `subscriber()` in place of `schemes` and `open(url)`: a
    distribution's `stores.mcp.kubed.io` entry changes with it."
- [ ] **Step 7: Check the text.** Run
  `grep -rn "STORE_URL\|store\.url\|rediss\|memory://\|STO-2)\|STO-11\|(STO-13)" docs/superpowers/specs`.
  Expected: no hit in `store.md`, `bus.md`, `entrypoints.md` or `components.md`. The hits left are
  `redis.md` (RDS-3's `rediss://` URL), `config.md` (CFG-21's `STORE_URL`), `queue.md` (QUE-4 to
  QUE-7 and QUE-11, which Task 3 and later own) and `tasks.md` (TSK-3's `url`, which takes
  `memory://`, and TSK-14). Then run the suite and `ruff check .` again (no code changed).
- [ ] **Step 8: Commit.** In `docs/`, on the wiki branch `issue-149`: `git add` the seven spec
  files by path, `git commit -m "spec: the store's engine by name"`, and
  `git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-149`. Then, here,
  `git add docs CHANGELOG.md` and
  `git commit -m "docs: the store by engine name in the spec and changelog"`.

**Verify:** the grep above, `.venv/bin/python -m pytest -q -p no:cacheprovider` and
`.venv/bin/ruff check .`. The PR description says that QUE-11 stays *(proposed)* because there is no
`Inbox`, and that the inbox clauses of STO-21, ENT-13 and CMP-7 moved into it.
