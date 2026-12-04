# The config surface Implementation Plan

> **History.** Written on 2026-12-03 for [the config-surface
> design](2026-12-03-config-surface-design.md) (D1 to D10), the plan of epic
> [#147](https://github.com/kubed-io/quick-mcp/issues/147). Built by PRs #156 to #164 on the epic's
> branch `issue-147`, which #161 merges to main. Its eight tasks are the epic's sub-issues, in
> dependency order, each one pull request on the epic's branch `issue-147`. Every requirement it
> delivers was *(proposed)* in the spec and lost the tag in the task that made the last clause of it
> true; HLT-8's tasks clause and QUE-11 keep theirs. It overtakes 0.9's `serving.transport`,
> `store.url` and the scheme choice of the store's engine, and the `tasks`, `openapi` and `health`
> sections.
> **Overtaken:** its "Not buildable as written" 2 and 5: FAC-15 says the two settings import with
> the others (Task 8), and a leftover variable fails the boot (CFG-21, Tasks 5 to 7).

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A server's config says only what a caller chooses: one `redis` section, the store by engine
name, a top-level `transport`, a `server` section for HTTP, and nothing for what code can decide
(tasks, OpenAPI's text, health's timings).

**Architecture:** `kubed/mcp/redis.py` (new) holds `RedisSettings` and the `Redis` resource, a
container singleton that gives the store, the bus and server code their clients. The store's engines
are chosen by name from `stores.mcp.kubed.io` and take `Redis` by annotation. `transport` becomes a
field of the composed config's top (`_Top` in `_config.py`), not a section. Tasks, health and OpenAPI
move their settings to constructor arguments and one boolean.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pydantic `>=2.12`, redis-py 8.2 (`>=6.2,!=8.1.0,<9`),
burner-redis 0.1.7, pydocket 0.33.2, pytest with `pytest-asyncio`, ruff.

**Spec:** [`redis.md`](../specs/redis.md) (RDS-1 to RDS-7), [`components.md`](../specs/components.md)
(CMP-7, CMP-9 to CMP-12), [`config.md`](../specs/config.md) (CFG-20), [`store.md`](../specs/store.md)
(STO-15 to STO-21), [`bus.md`](../specs/bus.md) (BUS-8, BUS-9), [`tasks.md`](../specs/tasks.md)
(TSK-13 to TSK-15), [`health.md`](../specs/health.md) (HLT-9, HLT-10),
[`openapi.md`](../specs/openapi.md) (OAS-16 to OAS-18), [`app.md`](../specs/app.md) (APP-17, APP-18),
[`cli.md`](../specs/cli.md) (CLI-9), [`facade.md`](../specs/facade.md) (FAC-14, FAC-15),
[`entrypoints.md`](../specs/entrypoints.md) (ENT-13), [`queue.md`](../specs/queue.md) (QUE-11), and
[the design](2026-12-03-config-surface-design.md). The tasks cite ids and never restate them: read
the row before the task that builds it. `git diff 2bf2372..HEAD -- superpowers/specs` in the wiki
shows every row this epic added.

## Global Constraints

- **Git.** Every commit is signed (`commit.gpgsign` is on; never `--no-gpg-sign`). Stage exact paths
  with `git add <path>`: never `git add -A`, `git add .` or `git commit -a`. Never force-push and
  never `git stash`. One task is one sub-issue and one pull request into `issue-147`.
- **Every task ends green:** the whole suite and `ruff check .` pass from the repository root,
  after `pip install -e .[test,tasks] --no-deps` when a task changes `pyproject.toml`. Run the suite
  as `.venv/bin/python -m pytest -q -p no:cacheprovider`. The pod has no Redis server, so the
  `redis` legs of the `engine` fixture (Task 2) skip unless `STORE_TEST_REDIS_URL` names one.
  A test that can run without a server must (a client built and never connected, an unreachable
  `127.0.0.1:1`, a spy engine). A leg that needs a server is named in its task as CI-only, and a task
  never reports it as verified here.
- **Spec in the same PR.** A behaviour change edits its spec area in the same pull request: drop
  *(proposed)* from the rows it builds, and delete the text a built row overtakes (the "It overtakes
  ..." sentences and the old clause), so the row reads present tense. A row loses the tag only when
  every clause of it is true of the code. Spec wording: present tense, no issue numbers, no names but
  Dr K. The wiki is the `docs` submodule: commit there on `issue-147`, `git push
  git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-147`, then commit the `docs`
  pointer in this repository. Never push the wiki's `master`.
- **Never loosen an assertion.** A test that must change is rewritten to assert at least as much of
  the new behaviour. A test of something removed is deleted, and its task names it under "Breaks on
  purpose". A listed test that is not rewritten or deleted is a red build, not a skip.
- **CodeQL flags `"x.y.z" in text` asserts on host-looking literals.** Put a host in a module
  constant (`HOST = "127.0.0.1"`) and assert on the constant, or compare whole strings.
- **No hostnames or personal names** in a file, a test, a commit message or a PR: this repository is
  public. Tests use `127.0.0.1`, `localhost`, `example.com`-style placeholders and "Dr K" only.
  A secret in a test is a made-up string, and no error, log line or repr carries one (STO-18).
- **CHANGELOG.** Only `[Unreleased]`, one short line per user-visible change under `### Added`,
  `### Changed`, `### Fixed` or `### Removed` (in that order), no version heading. A line the
  design's breaking list names, and a change to a public name or to the `stores.mcp.kubed.io`
  contract (AGENTS.md: an entry-point group is an interface), starts **BREAKING:** and may run long.
  Internal work gets no line. Each task writes its own lines; Task 8 audits them.
- **Names.** The env var and flag of every item that survives keep their names (`TRANSPORT`, `HOST`,
  `PORT`, `GRACEFUL_TIMEOUT`, `STORE_PREFIX`). `kubed/` stays a PEP 420 namespace: no `__init__.py`.
  `kubed.mcp.redis` imports only the standard library, pydantic and `._config`; `redis-py` is
  imported when a client is built (FAC-15).
- **Tests** carry `pytestmark = pytest.mark.unit` as their neighbours do, go through the entry point
  a caller uses (`QuickMCP(...)`, `Client`, `mcp.resolve`, `Cli`), and read `mcp.config`,
  `mcp.config_sources` and `loaded.boot_line` for config. `QuickMCP("t", environ={...}, argv=[...],
  config=...)` is how a test sets a source.
- **No backward compatibility** (AGENTS.md, no-second-user rule): the old shape is removed, and
  mcp-kb and selenium-flow adopt in their own pull requests. The plan changes neither.

## Review Focus

These are the inputs the spec implies and no requirement row pins. Each has a test in the task named.

1. **A Redis password holding `@`, `/`, `:` or `%`.** A person sets it as it is and expects the
   server to connect and the URL Docket gets to be escaped, never a "bad URL" error that quotes it.
   Task 1, `test_a_password_with_reserved_characters_reaches_the_client_raw_and_the_url_escaped`.
2. **A store used from a second event loop** (a worker thread's `asyncio.run`, a test's own loop).
   A person expects it to work on that loop's client, not fail on the first loop's. Task 2,
   `test_a_store_built_on_one_loop_is_used_on_another`.
3. **`STORE_ENGINE=redis` with nothing listening.** A person expects the boot to fail naming the
   host and port, and never the password. Task 2,
   `test_an_unreachable_redis_fails_the_boot_naming_host_and_port_only`.
4. **`TRANSPORT=stdio` in an image beside a file that says `transport: http`.** D1's cost: the env
   var wins, and the server serves stdio. Task 5, `test_an_env_transport_beats_the_files`.
5. **A 0.9 file's `serving:` key.** A person expects the load to fail naming `serving` and the file,
   not to start on defaults. Task 5, `test_a_0_9_files_serving_key_fails_the_load`.

---

## Where each requirement is built

| Id | Task | Tag drops |
|---|---|---|
| RDS-2, RDS-3, RDS-4, RDS-5 | 1 | 1 |
| RDS-1, RDS-6, RDS-7 | 1, 4 | 4 (QUE-11's clause stays, see below) |
| STO-15 to STO-20, ENT-13 | 2 | 2 |
| STO-21 | 2, 3, 4 | 4 |
| CMP-7 (redis, store sentences) | 1, 2 | 2 |
| BUS-8, BUS-9 | 3 | 3 |
| TSK-13, TSK-14, TSK-15 | 4 | 4 |
| CMP-10, APP-17, APP-18, CLI-9 | 5 | 5 |
| CMP-11 | 5, 6 | 6 |
| CFG-20 | 5, 6, 7 | 7 |
| OAS-16, OAS-17, OAS-18 | 6 | 6 |
| HLT-9, HLT-10 | 7 | 7 |
| CMP-9, CMP-12 | 1, 5, 6, 7 | 7 |
| FAC-14, FAC-15 | 1, 5, 6, 7 (names), 8 | 8 |
| QUE-11 | 3 | **never in this epic** |

**QUE-11 and the inbox.** `kubed/mcp` has no `queue.py`, no `Inbox` and no `add_inbox_backend`
(`ls kubed/mcp`), so no code can make QUE-11 true. The same holds for every clause that names the
inbox: RDS-1 and RDS-5 ("the inbox's waits"), STO-21 ("the inbox's boxes"), CMP-7 ("registers
`Inbox`") and ENT-13 ("and inbox"). Task 3 builds what the inbox will stand on (the bus pattern: an
engine from the group, the resource's clients) and leaves QUE-11 *(proposed)*. In each row that
names the inbox, the task that would drop the tag instead moves the inbox clause into QUE-11, so
the row is true of the code and QUE-11 stays the one place the inbox waits. Each pull request says so
in its description, because Dr K owns that spec call.

## Not buildable as written

1. **QUE-11 and every inbox clause** (RDS-1, RDS-5, STO-21, CMP-7, ENT-13). There is no `Inbox`.
   Handled above; QUE-11 stays *(proposed)*.
2. **FAC-15 contradicts FAC-11.** FAC-11's list is the names that do *not* resolve on first use
   (`DeliverySettings`, `StoreSettings` and the rest are imported eagerly by `kubed/mcp/__init__.py`),
   while FAC-15 says the two new settings "resolve on first use, as FAC-11 says of the other
   built-ins' settings". Task 8 builds them eager and fixes FAC-15.
3. **RDS-5's "closes every client it built"** can't await a client of another, still-open event loop
   from the loop that shuts down (a redis-py client's connections are bound to the loop that made
   them). Task 1 closes the running loop's clients and the sync client and drops the rest; the row's
   wording is narrowed in the same PR.
4. **HLT-10 overtakes a row that was never built.** HLT-8's store entry (and the component's
   `health()` and `ready()`) is *(proposed)* and `_StoreComponent` has neither. Task 7 builds the
   store's report from HLT-10, which puts a `store` key in every server's `/health`.
5. **Gaps in the design's breaking list**, which Tasks 2 and 8 add: the `Store(url, ...)`,
   `Bus(url, ...)` and `Engine` contract changes, and the `rediss` entry point. A leftover `STORE_URL`,
   `TASKS_*`, `OPENAPI_*` or `HEALTH_*` *environment variable* is ignored silently (only an unknown
   file key fails the load, CFG-6), so a 0.9 deployment that set `STORE_URL` quietly starts on the
   `memory` engine. Dr K decides whether the boot should warn; this plan adds nothing for it.

---

### Task 1: The `redis` section and the `Redis` resource

**Delivers:** RDS-2, RDS-3, RDS-4, RDS-5, the `redis` built-in's sentence of CMP-7; the `redis` part
of CMP-9 and CMP-12 and of FAC-14 (names).

**Files:**
- Create: `kubed/mcp/redis.py`, `tests/test_redis.py`
- Modify: `kubed/mcp/_builtins.py` (`BUILTINS`, a `_RedisComponent`, `_builtin_components`),
  `kubed/mcp/__init__.py` (export `RedisSettings`), `tests/test_facade.py` (`FACADES`, `OWN`)
- Spec: `redis.md`, `components.md` (CMP-7), `Specification.md` (the Redis row loses its tag)

**Interfaces:**
- Produces, in `kubed/mcp/redis.py` (`__all__ = ["Redis", "RedisSettings"]`):

```python
@config("redis")
class RedisSettings(Config):
    host: str          # Field("localhost", min_length=1, env="REDIS_HOST", arg="--redis-host")
    port: int          # 6379, ge=1, le=65535, REDIS_PORT, --redis-port
    db: int            # 0, ge=0, REDIS_DB, --redis-db
    username: str | None   # None, REDIS_USERNAME, --redis-username
    password: SecretStr | None   # None, REDIS_PASSWORD, --redis-password
    ssl: bool          # False, REDIS_SSL, --redis-ssl
    @property
    def url(self) -> SecretStr: ...   # RDS-3; a property, never a field

class Redis:
    def __init__(self, settings: RedisSettings) -> None: ...
    async def client(self) -> "redis.asyncio.Redis": ...        # the running loop's, kept
    async def subscriber(self) -> "redis.asyncio.Redis": ...    # the loop's second client, own pool
    def sync_client(self) -> "redis.Redis": ...                 # one per process
    @property
    def address(self) -> str: ...                               # "host:port", for messages
    async def aclose(self) -> None: ...
    async def __aenter__(self) -> "Redis": ...                  # returns self
    async def __aexit__(self, *exc: object) -> None: ...        # aclose()
```

  `Redis` is registered as a container singleton by the new `_RedisComponent` (`register` only;
  `start` does nothing). It has `__aenter__`, so the container enters it and exits it at teardown
  (DI-10), and it can't be built with no event loop (`Container.build_now` refuses it). Server code
  takes it as `Inject[Redis]` or `await mcp.resolve(Redis)`.
- Consumes: `Field`, `Config`, `config` from `_config`; `Component` from `components`.

- [ ] **Step 1: Write the failing tests** in `tests/test_redis.py`. Each builds the object it tests
  through `QuickMCP("t", environ=..., argv=...)` or `Redis(RedisSettings(...))`:
  - `test_the_section_defaults`: `QuickMCP("t", environ={}).config.redis` has `localhost`, `6379`, `0`,
    `None`, `None`, `False`.
  - `test_each_item_has_its_env_and_flag` (parametrized over the six): `environ={"REDIS_PORT": "6380"}`
    and `argv=["--redis-port", "6380"]` both give 6380, with sources `Source("env", "REDIS_PORT")`
    and `Source("arg", "--redis-port")` in `mcp.config_sources["redis.port"]`.
  - `test_a_bad_value_is_a_load_error` (host `""`, port `0` and `65536`, db `-1`): `ConfigError`
    whose text names `redis.port` (and so on) and its source.
  - `test_the_url_is_assembled` (RDS-3), exact strings: no credentials `redis://h:1/2`; password
    only `redis://:pw@h:1/0`; username only `redis://u@h:1/0`; both `redis://u:pw@h:1/0`; `ssl=True`
    gives `rediss://`; the value is a `SecretStr` and `repr(settings)` holds neither it nor the
    password.
  - `test_a_password_with_reserved_characters_reaches_the_client_raw_and_the_url_escaped` (Review
    Focus 1): `username="u@x"`, password `"p/w:@%"` gives the URL userinfo `u%40x:p%2Fw%3A%40%25`,
    and `(await Redis(settings).client()).connection_pool.connection_kwargs["password"]` is the raw
    password (built, never connected).
  - `test_the_url_is_no_item` (RDS-3): no `url` in `config_schema()["properties"]["redis"]["properties"]`;
    `config={"redis": {"url": "x"}}` raises `ConfigError` naming `redis.url`; `REDIS_URL` in `environ`
    changes nothing; with `REDIS_PASSWORD=s3cret` the boot line shows `redis.password=***` and
    neither `s3cret` nor `redis.url`.
  - `test_the_client_is_built_from_the_parts` (async): host, port, db, username and password in
    `connection_kwargs`; `ssl=True` makes the pool's `connection_class` redis-py's `SSLConnection`.
  - `test_a_client_is_kept_for_its_loop_and_dropped_when_the_loop_closes`: the same `client()` twice
    on one loop is one object; a second loop run to completion in a thread gets another; afterwards
    `client()` on the first loop still returns the first, and `aclose()` completes.
  - `test_the_subscriber_has_a_pool_of_its_own`: `(await r.subscriber()).connection_pool is not
    (await r.client()).connection_pool`; `subscriber()` twice is one object.
  - `test_the_sync_client_is_one_per_process`: `r.sync_client() is r.sync_client()`, an instance of
    `redis.Redis`, and a thread asking gets the same.
  - `test_nothing_is_built_until_asked`: a subprocess (`python -I -c`) that imports
    `kubed.mcp.redis` and builds a default `QuickMCP` has neither `redis` nor `redis.asyncio` in
    `sys.modules`; `await mcp.resolve(Redis)` builds the resource and still no client (patch
    `redis.asyncio.Redis` with a counter, expect 0).
  - `test_closing_closes_every_client_and_the_next_use_builds_again`: with a counting spy for
    `redis.asyncio.Redis`, `async with Redis(settings) as r:` builds a client and a subscriber and
    closes both on exit; a second `client()` after exit builds a new one.
  - `test_without_the_store_extra_it_names_the_extra` (RDS-5): `sys.modules["redis"] = None`, then
    `await r.client()` raises `ImportError` matching `kubed-mcp\[store\]`; the section still loads.
  - `test_a_server_gives_one_redis_to_whoever_asks`: a tool with `Inject[Redis]` and
    `await mcp.resolve(Redis)` see one object.
- [ ] **Step 2: Run them and see them fail.**
  `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_redis.py` fails on the missing
  module.
- [ ] **Step 3: Implement `kubed/mcp/redis.py`** as the interface block says. Clients are built from
  the parts as keyword arguments (`redis.asyncio.Redis(host=..., port=..., db=..., username=...,
  password=raw, ssl=...)`), never by parsing the URL back, so the password is never re-escaped. Keep
  per-loop clients in a dict keyed by `id(loop)` with the loop beside it, and drop the entries whose
  loop `is_closed()` on each access. `aclose()` closes the running loop's two clients and the sync
  client and forgets every client it holds, since a client of another open loop can't be awaited
  here. The missing-extra error reuses the store's text, `the store needs kubed-mcp[store]`. The
  `url` property quotes with `urllib.parse.quote(value, safe="")`.
- [ ] **Step 4: Register it.** In `_builtins.py` import `RedisSettings` from `.redis`, add it to
  `BUILTINS` immediately before `StoreSettings`, add `_RedisComponent` (`section = RedisSettings`;
  `register` calls `mcp.singleton(Redis)`), and put it before `_StoreComponent(name)` in
  `_builtin_components`, widening its return annotation. Export `RedisSettings` from
  `kubed/mcp/__init__.py`'s `__all__` and its eager import block, beside the other settings.
  Add `kubed.mcp.redis` to `FACADES` in `tests/test_facade.py`.
- [ ] **Step 5: Run the new tests, then the suite.** The new file passes.
- [ ] **Step 6: Spec and CHANGELOG.** Drop the tag from RDS-2 to RDS-5 and the redis sentence of
  CMP-7; RDS-5's `subscriber()` row says "the bus's waits (BUS-9)", with the inbox clause moved to
  QUE-11. Add to `### Added`: "`Redis`: one `redis` section (`REDIS_HOST`, `REDIS_PORT`, `REDIS_DB`,
  `REDIS_USERNAME`, `REDIS_PASSWORD`, `REDIS_SSL`) and an injectable `Redis` that gives async, subscriber
  and sync clients."
- [ ] **Step 7: Commit** `kubed/mcp/redis.py kubed/mcp/_builtins.py kubed/mcp/__init__.py
  tests/test_redis.py tests/test_facade.py CHANGELOG.md` and, in the wiki, the spec files.

**Breaks on purpose:** every test that lists the built-in keys or sections: the `hooks=` and
`config_schema(hooked=...)` error text (`one of 'serving', ..., 'store'`) in `tests/test_components.py`
and `tests/test_config.py` now holds `'redis'`, and a test that counts `BUILTINS` or `_compose([]).items`
gains six items. Each is updated to the new list: no assertion is loosened.

**Verify:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`.

---

### Task 2: The store by name, with the prefix as the base

**Delivers:** STO-15, STO-16, STO-17, STO-18, STO-19, STO-20, STO-21 (the store and `mcp.store_prefix`;
the bus and Docket clauses finish in Tasks 3 and 4), ENT-13, the store sentence of CMP-7.

**Files:**
- Modify: `kubed/mcp/_builtins.py` (`StoreSettings`, `_scheme` and `_checked` deleted,
  `_StoreComponent`), `kubed/mcp/store.py` (`Engine`, `MemoryEngine`, `RedisEngine`, `STORES`,
  `_make_store`, `Store`, `_guard`, `_masked`), `kubed/mcp/bus.py` (constructor and `_make_bus`
  only), `kubed/mcp/app.py` (`QuickMCP.store_prefix`), `pyproject.toml` (the `rediss` entry point)
- Test: `tests/conftest.py` (fixtures), `tests/test_store.py`, `tests/test_store_builtin.py`,
  `tests/test_store_notify.py`, `tests/test_bus.py` (fixture use only), `tests/test_entrypoints.py`
- Spec: `store.md`, `entrypoints.md`, `components.md`, `Specification.md`

**Interfaces:**
- Consumes: Task 1's `Redis`, `RedisSettings`.
- Produces:

```python
class StoreSettings(Config):   # engine: str = "memory" (STORE_ENGINE, --store-engine)
    ...                        # prefix: str | None, min_length=1 (STORE_PREFIX, --store-prefix)

class Engine:
    remote: ClassVar[bool] = False        # True: a redis-py client; the Store guards and pings it
    @classmethod
    def check(cls) -> None: ...           # import what it needs, or ImportError
    async def client(self) -> Any: ...    # the async client of the running event loop
    async def subscriber(self) -> Any: ...  # a client for connections held open
    @property
    def where(self) -> str: ...           # "memory", or "host:port": for messages, never credentials

class MemoryEngine(Engine): ...           # no arguments; one burner-redis per event loop, process-wide
class RedisEngine(Engine):                # remote = True
    def __init__(self, redis: Redis) -> None: ...   # built by the container (ENT-1)

class Store:
    def __init__(self, engine: Engine, *, prefix: str) -> None: ...

async def _make_store(engines: Implementations[Engine], *, engine: str, prefix: str) -> Store: ...
QuickMCP.store_prefix: str                # read-only property: store.prefix, else the server's name
```

  `Engine.schemes`, `Engine.closes`, `Engine.open(url)`, `STORES`'s `scheme_attr`, `store._masked`
  and `_builtins._scheme`/`_checked` are gone. `MemoryEngine.client()` keeps the module's
  `_engines` dict, keyed by `id(loop)` alone (the URL is gone), so every `MemoryEngine` on a loop
  shares one burner-redis, as every `memory://` store did. `Store` asks `await self._engine.client()`
  at each operation through one private helper, so a store built on one loop works on another; it
  ends the old `_client` attribute. `Store.__aenter__` pings a `remote` engine's client through the
  guard and `__aexit__` closes nothing (STO-19: the `Redis` resource closes).
  The guard becomes a module-level `_guarded(engine, noun)` in `store.py` (`noun` is `"store"` or
  `"bus"`), with `StoreUnavailable("the <noun> at <where> can't be reached: <ErrorType>")` and, for
  redis-py's `MaxConnectionsError`, `"the <noun> at <where> has no free connection: the pool is
  full"` (no `?max_connections` advice: no setting raises it).

- [ ] **Step 1: Test support first.** In `tests/conftest.py` replace `store_url` with an `engine`
  fixture, params `memory` and `redis`: the memory leg yields a `MemoryEngine()`; the redis leg
  skips unless `STORE_TEST_REDIS_URL` is set, and builds a `RedisEngine(Redis(RedisSettings(...)))`
  from that URL's parts with `urllib.parse.urlsplit` (host, port, db from the path, username,
  password, `ssl` from a `rediss` scheme), closing the `Redis` after the test. `store` and `bus`
  fixtures build from `engine` (`Store(engine, prefix=...)`, and the cleanup reads
  `await entered._conn()`, the helper named above). Every file that took `store_url` takes `engine`.
- [ ] **Step 2: Write the failing tests.**
  `tests/test_store_builtin.py`:
  - `test_every_server_has_a_store_section_at_its_defaults`: `engine == "memory"`, `prefix is None`.
  - `test_an_unknown_engine_is_a_load_error` (STO-16): `STORE_ENGINE=nope` raises `ConfigError`
    naming `store.engine`, its source `env STORE_ENGINE`, and the text `unknown engine 'nope'; use
    memory or redis`; the same through `argv=["--store-engine", "nope"]` and a file.
  - `test_the_store_url_is_gone` (STO-15): a file with `store: {url: ...}` is `ConfigError` naming
    `store.url`; `STORE_URL` in `environ` changes nothing; `redis://` in `store.engine` is the
    unknown-engine error.
  - `test_the_redis_engine_uses_the_redis_resource` (STO-17): `STORE_ENGINE=redis` server;
    `engine = await Implementations[Engine]`'s `load("redis")` (through a tool taking it) has
    `await engine.client() is await (await mcp.resolve(Redis)).client()`, and the subscriber the same.
  - `test_an_added_engine_takes_what_it_needs_by_annotation` (ENT-13, ENT-1): `STORES.add("mc",
    Fake)` where `Fake.__init__(self, redis: Redis)` records it; `STORE_ENGINE=mc` builds the store
    on it and `Fake` got the server's `Redis`.
  - `test_the_start_line_names_the_store` (STO-20): caplog on `kubed.mcp.store` is exactly
    `store: memory, prefix t`, and with `STORE_PREFIX=base` and `STORE_ENGINE=redis` (spy engine
    to skip the ping) `store: redis, prefix base`; no URL appears.
  - `test_a_server_that_never_asks_opens_nothing` (memory): no `burner_redis` or `redis` module is
    imported and nothing is pinged before the first use.
  - `test_an_unreachable_redis_fails_the_boot_naming_host_and_port_only` (STO-18, Review Focus 3):
    `HOST = "127.0.0.1"`, `REDIS_HOST=HOST`, `REDIS_PORT=1`, `REDIS_PASSWORD=s3cret`,
    `STORE_ENGINE=redis`: entering the server's lifespan raises `StoreUnavailable` whose text has
    `f"{HOST}:1"` and not `s3cret`. Runs with no server.
  - `test_a_refused_credential_fails_the_boot` and `test_a_redis_store_is_pinged_at_start`: CI-only
    (need `STORE_TEST_REDIS_URL`).
  - `test_the_boot_line_hides_the_redis_password`: `REDIS_PASSWORD=s3cret` gives
    `redis.password=***` in `loaded.boot_line`.
  - `test_the_redis_resource_closes_at_shutdown_and_the_store_is_built_again` (STO-19): a spy
    `Redis.aclose` runs once on shutdown and the next lifespan builds a new `Store`.
  - `test_store_prefix_is_the_servers_base` (STO-21): `QuickMCP("srv").store_prefix == "srv"`,
    `STORE_PREFIX=base` gives `"base"`, assigning it is `AttributeError`; a tool's `Store.put("k",
    1)` writes `base:k` (read through the engine's client) and a `Bus` channel is `base:bus:<topic>`.
  `tests/test_store.py` (the conformance suite stays, on `engine`):
  - `test_a_store_built_on_one_loop_is_used_on_another` (Review Focus 2): a `Store` with a
    `MemoryEngine` is used from `asyncio.run` on a worker thread and writes there; on a `redis`-shaped
    spy engine, `client()` is asked on each loop.
  - `test_two_stores_on_one_loop_share_records_by_prefix`: the old "shared URL" test, now two
    `MemoryEngine()` on one loop with equal prefixes share records and with different prefixes do not.
  - `test_the_builtin_engines_are_memory_and_redis` (ENT-13): `STORES.names == ("memory", "redis")`,
    the installed entry points of `kubed-mcp` in the group are the same two, `STORES.scheme_attr is
    None`.
  - `test_a_store_unreachable_message_names_the_engine_not_a_credential`: with `remote` spy engine
    raising redis-py's `ConnectionError`, the text is `the store at <where> can't be reached:
    ConnectionError`; with `MaxConnectionsError`, it says `no free connection`.
  - `test_the_store_needs_the_extra_when_the_engine_cannot_import`: kept from today, on `Store(
    MemoryEngine(), ...)` with `burner_redis` hidden.
- [ ] **Step 3: Run them and see them fail.** `pytest tests/test_store_builtin.py tests/test_store.py`.
- [ ] **Step 4: Implement the store.** Order: `Engine` and the two engines; `_guarded`; `Store`
  (`_conn()` helper, `__aenter__` ping for `remote`); `_make_store`; `STORES` without
  `scheme_attr`; `StoreSettings` with a `field_validator("engine")` that imports `STORES` inside the
  function (as `_scheme` did, since `store.py` imports `_builtins`) and checks `name in STORES.names`,
  which imports no engine, raising `unknown engine '<name>'; use <names joined with "or">`;
  `_StoreComponent.register` partials `engine=settings.engine` and `prefix=mcp.store_prefix`;
  `_StoreComponent.start` logs the STO-20 line and, when `STORES.get(settings.engine).remote`,
  resolves `Store` so the ping fails the boot. `QuickMCP.store_prefix` is a property over
  `self._provided[StoreSettings].prefix or self.server.name`; the component no longer keeps `_name`.
- [ ] **Step 5: Adapt `bus.py` mechanically.** `Bus.__init__(self, engine: Engine, *, prefix: str)`
  still wraps a `Store(engine, prefix=prefix)`; `_make_bus(engines, *, engine: str, prefix: str)`
  loads the engine by name; `listen` takes `pubsub()` from `await self._store._conn()`. Task 3
  replaces the wrapper.
- [ ] **Step 6: Remove `rediss`** from `[project.entry-points."stores.mcp.kubed.io"]` in
  `pyproject.toml` and run `pip install -e . --no-deps` in `.venv`: `importlib.metadata` reads the
  installed `dist-info`, not `pyproject.toml`, so the entry-point test fails until it is refreshed.
- [ ] **Step 7: Run the new tests, then the suite.**
- [ ] **Step 8: Spec and CHANGELOG.** Drop the tag from STO-15 to STO-20 and ENT-13; delete what
  they overtake (STO-2's URL row and scheme error, STO-4's URL, STO-10's URL clause, STO-11, STO-13's
  line, ENT-11's `rediss` and scheme sentences) so each reads present tense. STO-21 keeps its tag
  for the bus, Docket and inbox clauses (the inbox clause moves to QUE-11, see above). Add
  `### Changed`: "**BREAKING:** `store.url` and `STORE_URL` are replaced by `store.engine`
  (`STORE_ENGINE`, `memory` or `redis`) and the `redis` section; the `rediss` engine is gone, TLS is
  `redis.ssl`." and "**BREAKING:** `Store(...)` and `Bus(...)` take an `Engine`, not a URL, and
  `Engine` is now built by the container with `client()` and `subscriber()` in place of `schemes` and
  `open(url)`: a distribution's `stores.mcp.kubed.io` entry changes with it." Add `### Added`:
  "`mcp.store_prefix` is the one base prefix everything a server keeps starts from."
- [ ] **Step 9: Commit** the code, tests, `pyproject.toml` and `CHANGELOG.md` by path; the wiki
  files in the wiki; then the pointer.

**Breaks on purpose:** every `Store("memory://...")`, `Store(url, ...)`, `Bus(url, ...)`,
`store_url` and `STORE_URL` in `tests/test_store.py` (23 sites), `test_store_builtin.py` (28),
`test_bus.py` (18), `test_store_notify.py` (4), `test_tasks.py` (the `store_url` param of
`test_the_store_never_sees_dockets_keys` and the `STORE_URL` setters, which Task 4 finishes),
`test_components.py` (2) and `test_entrypoints.py` (3). Deleted because the thing is gone (STO-15,
STO-17): `test_the_engines_name_their_schemes` and the three scheme-error tests (`unknown scheme
... use memory://, redis:// or rediss://`) which become the engine-name tests above; the
`memory://other` isolation case ("no successor", STO-17); `test_masked_hides_credentials` (the
function is deleted: the new message never holds a URL). Their replacements assert the same of
the engine, never less.

**Verify:** the suite and `ruff check .`; the redis legs are CI-only.

---

### Task 3: The bus follows the store

**Delivers:** BUS-8, BUS-9; the bus clause of STO-21. QUE-11 is not delivered (no `Inbox` exists:
see above); this task is the pattern it will copy.

**Files:**
- Modify: `kubed/mcp/bus.py` (`Bus`, `_Listener`, `_make_bus`), `kubed/mcp/store.py` (`_guarded`'s
  noun)
- Test: `tests/test_bus.py`, `tests/test_store_builtin.py`
- Spec: `bus.md`, `store.md` (STO-21), `queue.md` (QUE-11's wording only), `Specification.md`

**Interfaces:**
- Consumes: Task 2's `Engine.client()`, `Engine.subscriber()`, `Engine.where`, `_guarded`.
- Produces: `Bus.__init__(self, engine: Engine, *, prefix: str)` with no `Store` inside: `publish`
  uses `await engine.client()`; `listen` and `wait_for` take their `pubsub()` from
  `await engine.subscriber()`; every guard is `_guarded(engine, "bus")`; `__aenter__` only clears
  `_closed` and `__aexit__` ends every listener, closing no client (the `Redis` resource owns them).
  `_make_bus(engines: Implementations[Engine], *, engine: str, prefix: str) -> Bus` loads the same
  engine instance the store got (the group's singletons), so the two share one.

- [ ] **Step 1: Write the failing tests.**
  - `test_the_bus_and_the_store_share_one_engine` (BUS-8): `(await mcp.resolve(Bus))._engine is
    (await mcp.resolve(Store))._engine`, on memory and with `STORE_ENGINE` set to an added spy engine.
  - `test_a_bus_on_the_redis_engine_asks_the_resources_clients` (BUS-8): a spy engine records calls:
    `publish` asks `client()`, `listen`, `wait` and `wait_for` ask `subscriber()` and never `client()`
    (BUS-9).
  - `test_a_full_subscriber_pool_says_the_bus_has_no_free_connection` (BUS-9): the spy's
    `subscribe` raises redis-py's `MaxConnectionsError`: `StoreUnavailable` text matches `the bus at
    .* has no free connection` and does not contain `max_connections`.
  - `test_the_buses_channels_follow_the_base_prefix` (BUS-8, STO-21): with `STORE_PREFIX=base`, a
    message published on `t` reaches a raw subscriber of `base:bus:t` on the engine's client.
  - `test_a_listener_and_a_wait_for_end_when_their_server_stops`: kept, on the new constructors.
  - CI-only, `test_open_waits_cannot_starve_the_store`: the redis leg sets
    `(await redis.subscriber()).connection_pool.max_connections = 2`, holds two `listen` blocks, and
    shows a third raises `StoreUnavailable` while `Store.put` and `get` still succeed.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement `Bus` over the engine** as the interface block says, keeping `_topic`,
  `_seconds`, the subscribe handshake and `_POLL` as they are. `_Listener._next` guards with the
  bus's guard.
- [ ] **Step 4: Run the new tests and the suite.**
- [ ] **Step 5: Spec and CHANGELOG.** Drop the tag from BUS-8 and BUS-9; delete BUS-2's "built from
  the `store` section's URL" and "a client and pool of its own" and BUS-6's `?max_connections=N`
  with their "overtakes" pointers. STO-21 keeps its tag for Docket (Task 4). QUE-11 keeps its tag.
  `### Changed`: "Open `Bus` waits hold connections of their own pool, apart from the store's, so
  they can't starve it." (BUS-9's cap is redis-py's 100 per pool.)
- [ ] **Step 6: Commit** by path, wiki, pointer.

**Breaks on purpose:** `test_bus.py` line ~288, which asserts `?max_connections=N` in the message:
it now asserts the message has `no free connection` and does not suggest a URL option (stricter);
line ~303's `unknown scheme` becomes the engine-name error; the `bus` fixture and the 18 `Bus(url, ...)`
sites take an engine.

**Verify:** the suite and `ruff check .`.

---

### Task 4: Tasks without config

**Delivers:** TSK-13, TSK-14, TSK-15, RDS-1, RDS-6, RDS-7, the Docket clause of STO-21; QUE-10's and
QUE-8's pointers (text only).

**Files:**
- Modify: `kubed/mcp/tasks.py` (`TasksSettings` deleted, `TasksComponent.__init__` and `register`,
  `__all__`, the `_checked` import), `kubed/mcp/__init__.py` (nothing: `TasksSettings` was never
  exported there)
- Test: `tests/test_tasks.py`, `tests/test_facade.py`
- Spec: `tasks.md`, `queue.md`, `redis.md`, `store.md`, `Specification.md`

**Interfaces:**
- Consumes: Task 1's `RedisSettings.url`, Task 2's `mcp.store_prefix` and `StoreSettings.engine`.
- Produces:

```python
class TasksComponent(Component):          # no section
    def __init__(self, *, concurrency: int = 10, check_interval: float = 0.05,
                 execution_ttl: float = 900, encryption_key: SecretStr | str | None = None,
                 before_drain=(), carry=None, work=()) -> None: ...
```

  A bound outside TSK-13's table (and a `bool` or non-number) is a `ValueError` at construction, as
  `_callables` already raises `TypeError` for `before_drain` and `work`. `register(mcp, section)`
  ignores `section` and builds the extension with `url` = `"memory://"` for the `memory` engine and
  `mcp._provided[RedisSettings].url.get_secret_value()` for `redis`, and `name =
  f"{mcp.store_prefix}-tasks"`. Any other `store.engine` is a `ValueError` naming the engine. The
  extension's keyword arguments are unchanged.

- [ ] **Step 1: Write the failing tests** in `tests/test_tasks.py`:
  - `test_the_arguments_have_their_defaults_and_set_in_code` (TSK-13): through a server whose worker
    turns at `check_interval` (the existing `test_the_worker_turns_at_the_check_interval`, now with
    `TasksComponent(check_interval=1)`), and `inspect.signature(TasksComponent)` pins `10`, `0.05`,
    `900`, `None`.
  - `test_a_bad_argument_is_a_value_error` (parametrized): `concurrency=0`, `check_interval=0` and
    `-1`, `execution_ttl=0`, `concurrency=True`, `check_interval="1"`.
  - `test_there_is_no_tasks_section_and_no_tasks_env` (TSK-13): no `tasks` in `config_schema()`; a
    `tasks:` file key is `ConfigError` naming `tasks`; `TASKS_CONCURRENCY=1` in `environ` leaves the
    worker's concurrency at 10.
  - `test_the_backend_follows_the_stores_engine` (TSK-14): patch `_extension_class` to record its
    keyword arguments, build `QuickMCP("srv", components=[TasksComponent()])`: `url == "memory://"`,
    `name == "srv-tasks"`. With `STORE_ENGINE=redis`, `REDIS_HOST=localhost`, `REDIS_PORT=6380`,
    `REDIS_DB=3`: `url == "redis://localhost:6380/3"`. With `STORE_PREFIX=base`: `name == "base-tasks"`.
    Nothing connects.
  - `test_an_engine_that_is_not_memory_or_redis_is_refused` (TSK-14): `STORES.add("mc", Fake)` and
    `STORE_ENGINE=mc`: `ValueError` naming `mc` when the server is built.
  - `test_the_encryption_key_is_the_arguments`: `TasksComponent(encryption_key="k")` and a
    `SecretStr("k")` both set the process-wide key during the lifespan and put it back after (the
    old `test_the_encryption_key_is_the_sections`); `test_the_key_never_reaches_the_boot_line_or_a_repr`.
  - `test_the_store_never_sees_dockets_keys` (kept, on `engine`): Docket's keys sit under
    `<prefix>-tasks`, the store's under `<prefix>:`.
  - `test_fastmcp_docket_variables_are_never_read`: kept unchanged.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement.** Delete `TasksSettings` and its `field_validator`, drop `_checked`,
  `SecretStr`'s section use and `StoreSettings` imports that go unused, remove `"TasksSettings"` from
  `__all__`. Validate in `__init__` with one private helper per kind (number `> 0`, `>= 1` int),
  rejecting `bool`. Hold `encryption_key` as `SecretStr | None`.
- [ ] **Step 4: Run the new tests and the suite.**
- [ ] **Step 5: Spec and CHANGELOG.** Drop the tag from TSK-13 to TSK-15, RDS-1, RDS-6, RDS-7 and
  STO-21; delete TSK-3's table and its "TSK-13 to TSK-15 overtake" clause, and rewrite QUE-10 and
  QUE-8's pointers to the arguments and the two engines. `### Changed`: "**BREAKING:** the `tasks`
  section and every `TASKS_*` variable are gone: `TasksComponent(concurrency=, check_interval=,
  execution_ttl=, encryption_key=)` sets them in code, the tasks always run on the store's engine
  (`redis.*` with the `redis` engine), and Docket is named `<prefix>-tasks`."
- [ ] **Step 6: Commit** by path, wiki, pointer.

**Breaks on purpose:** in `tests/test_tasks.py`, `test_the_section_defaults_to_the_stores_url_and_prefix`,
`test_each_tasks_item_has_its_names`, `test_each_tasks_item_has_its_flag`,
`test_a_bad_tasks_value_is_a_load_error` and `test_the_encryption_key_has_its_flag` (the section and
its env and flags are removed: TSK-13) are replaced by the tests above; `test_a_tasks_name_equal_to_the_store_prefix_is_refused`
(near line 904) is deleted because TSK-15 makes the two unequal by construction (a test of that
property is the `-tasks` name test); `test_the_boot_line_masks_the_encryption_key` becomes the
repr test. Every `TASKS_*`/`STORE_URL` setter in the file moves to arguments or `STORE_ENGINE`.
`TasksSettings` leaves `tests/test_facade.py`'s expected `kubed.mcp.tasks` names.

**Verify:** the suite and `ruff check .`.

---

### Task 5: `transport` at the top, `serving` becomes `server`

**Delivers:** CMP-10, CMP-11 (all but `openapi`), APP-17, APP-18, CLI-9; the `transport` and
`server` parts of CMP-9, CMP-12, CFG-20 and FAC-14 (names).

**Also delivers CFG-21** (controller's ruling, after the plan was written): the load refuses the removed
variables, each naming its replacement. Put the list in `_config.py` beside the root checks, with one
test per variable family (`STORE_URL`, a `TASKS_*`, a `HEALTH_*`, `OPENAPI_ENABLED`, `OPENAPI_TITLE`) through
`load_config`, and one test that an unrelated unknown variable is still ignored.

**Files:**
- Modify: `kubed/mcp/_config.py` (`_Top` gains `transport`; the root checks in `_compose`; the
  docstring of `_load` and `_BAD_HOOKED`), `kubed/mcp/_builtins.py` (`ServingSettings` becomes
  `ServerSettings`, `_ServingComponent` becomes `_ServerComponent`), `kubed/mcp/app.py` (the import,
  `_refuse_serving_options`, `_set_it`'s callers, `run`, `_serve`, the docstrings),
  `kubed/mcp/__init__.py` (`ServerSettings` for `ServingSettings`)
- Test: `tests/test_components.py`, `tests/test_load_config.py`, `tests/test_cli.py`,
  `tests/test_logging.py`, `tests/test_app.py`, `tests/test_generate.py`, `tests/test_facade.py`,
  `tests/test_config.py`
- Spec: `components.md`, `config.md`, `app.md`, `cli.md`, `Specification.md`

**Interfaces:**
- Produces: `loaded.config.transport: Literal["stdio","http","sse","streamable-http"]` (default
  `"stdio"`, `TRANSPORT`, `--transport`), a field of `_Top`, which is why `_compose([]).items` lists
  it (the autouse env scrub in `tests/conftest.py` reads that list, so `TRANSPORT` stays scrubbed).
  `_Top` is defined above `Field` in `_config.py`: move the class below `Field`'s definition.
  `@config("server") class ServerSettings(Config)` with `host`, `port`, `graceful_timeout` exactly
  as `ServingSettings` had them (`"127.0.0.1"`, `8000`, `15` with `ge=0`; same env, flag and doc),
  minus `transport`. `QuickMCP.run()` reads `self._config.transport` and, off stdio,
  `self._provided[ServerSettings]`; on stdio it reads nothing of `server`. `BUILTINS` is now
  `ServerSettings, TelemetrySettings, DeliverySettings, LoggingSettings, OpenAPISettings,
  HealthSettings, RedisSettings, StoreSettings` (the last two removals are Tasks 6 and 7), so
  `_builtin_keys()` and the hook keys follow by themselves.
  `_compose` raises `ValueError` ("is a field of the root section" wording, CFG-3) for a root
  section with a field or attribute `transport` and for a section keyed `transport`, beside the check
  it already has for the root's other fields.

- [ ] **Step 1: Write the failing tests.**
  - `test_transport_is_a_top_level_item_defaulting_to_stdio` (CMP-10): `QuickMCP("t",
    environ={}).config.transport == "stdio"`; `_compose([]).items` holds one item with path
    `transport`, env `TRANSPORT`, arg `--transport`, and none at `server.transport`;
    `config_schema()["properties"]["transport"]` has the four values.
  - `test_transport_is_read_from_every_source` (parametrized): file, env, flag each give `http` with
    `Source("file"|"env"|"arg", ...)`; `config={"transport": "http"}` gives `Source("code")`.
  - `test_an_env_transport_beats_the_files` (Review Focus 4, D1): a file with `transport: http` and
    `environ={"TRANSPORT": "stdio"}` loads `stdio`, `mcp.config_sources["transport"] ==
    Source("env", "TRANSPORT")`; a flag beats the env var.
  - `test_a_bad_transport_is_a_load_error`: `ftp` names `transport`.
  - `test_the_boot_line_lists_transport_only_when_set`: `config: all defaults` by default;
    `TRANSPORT=http` gives `transport="http" (env TRANSPORT)` in the line.
  - `test_server_has_host_port_and_graceful_timeout_with_the_old_names` (CMP-11): the three keep
    types, defaults, `HOST`, `PORT`, `GRACEFUL_TIMEOUT`, `--host`, `--port`, `--graceful-timeout`;
    a file `server: {port: 9000}` sets the port.
  - `test_a_0_9_files_serving_key_fails_the_load` (Review Focus 5, CMP-9): a file with `serving:
    {port: 9000}` is `ConfigError` naming `serving` and the file; so are `openapi:`, `health:` and
    `tasks:` only after Tasks 4, 6 and 7 (this test grows a row in each).
  - `test_run_reads_transport_and_server` (APP-17, the `ran` fixture): `TRANSPORT=http HOST=0.0.0.0
    PORT=9 GRACEFUL_TIMEOUT=3` passes `transport="http"`, `host`, `port=9` and
    `timeout_graceful_shutdown=3`; stdio passes exactly `transport="stdio", show_banner=False` even
    with `PORT=9` set.
  - `test_serve_is_stdio_unless_a_source_says_otherwise` (CLI-9): a `Cli` with `argv=["--port",
    "9"]` serves `transport="stdio"`.
  - `test_run_refuses_a_serving_setting_naming_the_new_key` (APP-18): exact strings for `run(port=1)`
    (`run() takes no 'port': set server.port in the config (PORT, --port, a server: file key) or
    through hooks={'server': ...}`), `run(host=...)`, `run(uvicorn_config={"timeout_graceful_shutdown":
    1})`, and `run(transport="http")`, which is `run() takes no 'transport': set transport in the
    config (TRANSPORT, --transport, a transport: file key)` with no mention of a hook.
  - `test_a_hooked_server_leaves_transport_to_the_sources` (CMP-12): with `hooks={"server": ...}` and
    `TRANSPORT=http`, `mcp.config.transport == "http"`; `hooks={"transport": ...}` is a `ValueError`
    naming the built-in keys.
  - `test_a_server_with_its_own_transport_name_is_refused` (CMP-9): a root section with a field
    `transport`, one with a property `transport`, and a `@config("transport")` section each raise
    `ValueError`.
  - `test_restating_server_host_keeps_its_names` (CFG-20): a subclass `@config("server")` that
    redefines `host` without `env`/`arg` raises the `TypeError` text
    `server.host: redefines ServerSettings.host without its env='HOST' and arg='--host': restate
    Field(..., env='HOST', arg='--host') to keep them`; with them restated it loads and `HOST` sets it.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement** `_Top.transport` and the `_compose` checks; rename the section and
  component; port `app.py` (`_refuse_serving_options` takes `ServerSettings`, uses `_set_it(server,
  "server", key)` for `host`, `port` and `graceful_timeout`, and a fixed string for `transport`).
  `__init__.py` exports `ServerSettings` and drops `ServingSettings`, updating its docstring list.
- [ ] **Step 4: Run the new tests and the suite.**
- [ ] **Step 5: Spec and CHANGELOG.** Drop the tag from CMP-10, APP-17, APP-18, CLI-9; CMP-11 keeps
  it until Task 6 (the `openapi` row); CMP-9, CMP-12 and CFG-20 until Task 7. Delete the overtaken
  text: CMP-4's `serving` row and `transport` line, APP-7's and APP-8's `serving` wording, and the
  `serving` examples in `config.md`. `### Changed`: "**BREAKING:** `serving:` is `server:`, and
  `serving.transport` is the top-level `transport` (still `stdio` by default): a server that
  restated it as `http` drops that, and its image sets `TRANSPORT=http`. `ServingSettings` is
  `ServerSettings`, and the hook key `serving` is `server`."
- [ ] **Step 6: Commit** by path, wiki, pointer.

**Breaks on purpose:** the widest of the epic. `tests/test_components.py` has 102 `serving` and 29
`ServingSettings` references (hook keys, `config.serving`, error texts, the keys list): each moves to
`server` or `transport`. `tests/test_load_config.py` (6/3), `tests/test_logging.py` (the APP-8 error
texts, 7/4), `tests/test_app.py` (5/3), `tests/test_cli.py` (the boot line `config: serving.port=9000
(arg --port)` becomes `server.port=9000`, the `--help` row `serving.port`, `config.serving.port`,
the `hooks={"serving": ...}` case), `tests/test_generate.py` (`{"serving": {"port": 9000}}` in a
`$schema` file), `tests/test_facade.py` and `tests/test_config.py`. Every one asserts the new key and
value. The `TRANSPORT` and `PORT` env vars in `tests/gateway_server.py`, `shutdown_server.py` and
`log_server.py` are unchanged: only a file or `config=` key moves.

**Verify:** the suite and `ruff check .`.

---

### Task 6: `server.openapi` and the document in code

**Delivers:** OAS-16, OAS-17, OAS-18, the `openapi` field of CMP-11, the `openapi` part of CMP-9
and CMP-12; `mcp.openapi_servers`.

**Files:**
- Modify: `kubed/mcp/_builtins.py` (`ServerSettings.openapi`, `OpenAPISettings` deleted,
  `_OpenAPIComponent`), `kubed/mcp/openapi.py` (`OpenAPI._settings` deleted, `_build`'s `info` and
  `servers`), `kubed/mcp/app.py` (`QuickMCP.openapi_servers`), `kubed/mcp/__init__.py`
  (`OpenAPISettings` removed)
- Test: `tests/test_openapi_builtin.py`, `tests/test_openapi.py`, `tests/test_routes.py`,
  `tests/test_facade.py`
- Spec: `openapi.md`, `components.md`, `app.md`, `Specification.md`

**Interfaces:**
- Produces: `ServerSettings.openapi: bool` (`Field(True, doc=..., env="OPENAPI", arg="--openapi")`);
  `QuickMCP.openapi_servers(self, servers: Sequence[Mapping[str, Any]]) -> None`, which raises
  `RuntimeError` once serving has started (the `_serving` flag `add_group` uses) and is otherwise
  kept in `self._openapi_servers` for `OpenAPI._build` to write as `doc["servers"]`. `_OpenAPIComponent`
  has no `section`: its `register` reads `mcp._provided[ServerSettings].openapi` and remembers it for
  `start`'s warning (OAS-5). `info.title` is `mcp.server.name` and `info.description` the
  distribution's summary, with no override.

- [ ] **Step 1: Write the failing tests:**
  - `test_server_openapi_defaults_true_with_its_names` (OAS-16, CMP-11): default `True`, `OPENAPI=false`
    and `--openapi false` (read how the suite's other booleans take a flag) set it.
  - `test_with_openapi_false_the_document_is_not_served_and_the_routes_are`: the three paths answer
    404 (`asgi_server`, as the existing test does), a `mcp.route` route still answers, and starting
    warns nothing on `kubed.mcp.openapi` for an undeclared `custom_route` (OAS-5).
  - `test_the_title_and_description_are_the_servers` (OAS-17): `info.title` is the server's name and
    `info.description` the distribution's summary (the existing fake distribution fixture);
    `OPENAPI_TITLE`, `OPENAPI_DESCRIPTION` and `OPENAPI_SERVERS` in `environ` change nothing.
  - `test_servers_is_left_out_by_default` (OAS-17): `"servers" not in doc`, and the document
    validates with `openapi_spec_validator`.
  - `test_a_server_mounted_under_a_path_gives_servers_in_code` (OAS-18):
    `mcp.openapi_servers([{"url": "/api"}])` gives `doc["servers"] == [{"url": "/api"}]`; called after
    `mcp.server.http_app()` it is `RuntimeError`.
  - `test_a_server_serving_its_own_document_restates_openapi_false` (OAS-16): a subclass
    `@config("server")` restating `openapi` with default `False` serves none of the three built-in
    routes and its own `custom_route("/openapi.yaml")` answers, with no "served twice" error.
  - `test_the_old_openapi_section_is_gone`: an `openapi:` file key is `ConfigError` naming `openapi`;
    `OPENAPI_ENABLED` is not read; `config_schema()` has no `openapi` section; and the
    `test_a_0_9_files_serving_key_fails_the_load` of Task 5 gains an `openapi` row.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement.** Add the field with a doc line; delete `OpenAPISettings` and take it out
  of `BUILTINS`; `_OpenAPIComponent` drops `section`; `OpenAPI._build` writes `title` from
  `mcp.server.name`, `description` from `about.summary` and `servers` from `mcp._openapi_servers`
  when it is not empty. `_declare` and the three handlers are unchanged.
- [ ] **Step 4: Run the new tests and the suite.**
- [ ] **Step 5: Spec and CHANGELOG.** Drop the tag from OAS-16 to OAS-18 and CMP-11; delete OAS-6's
  `title`, `description` and `servers` text, OAS-10's table and OAS-11's parenthetical, and APP-6's
  `(proposed)` on `mcp.openapi_servers`. `### Changed`: "**BREAKING:** the `openapi` section is
  `server.openapi` (`OPENAPI`, `--openapi`), a boolean; `OPENAPI_ENABLED`, `OPENAPI_TITLE`,
  `OPENAPI_DESCRIPTION` and `OPENAPI_SERVERS` are gone." `### Added`: "`mcp.openapi_servers(...)`
  gives a server mounted under a path its OpenAPI `servers`."
- [ ] **Step 6: Commit** by path, wiki, pointer.

**Breaks on purpose:** `tests/test_openapi_builtin.py` (32 `openapi` references, 8 `OPENAPI_*`: the
section, the three overrides and `OpenAPISettings` imports), `tests/test_openapi.py` (2 `OPENAPI_*`),
`tests/test_routes.py` (1), `tests/test_facade.py`. A test of the removed overrides is deleted, and
the tests above assert the new fixed behaviour.

**Verify:** the suite and `ruff check .`.

---

### Task 7: Health in code

**Delivers:** HLT-9, HLT-10; the last of CMP-9, CMP-12 and CFG-20 (six built-in sections, six hook
keys), FAC-14's `kubed.mcp.health` name.

**Files:**
- Modify: `kubed/mcp/health.py` (`HealthComponent` moved here from `_builtins._HealthComponent`, `_Health`,
  `__all__`), `kubed/mcp/_builtins.py` (`HealthSettings` deleted, `BUILTINS` final,
  `_builtin_components` imports `HealthComponent` inside the function, `_StoreComponent` health),
  `kubed/mcp/app.py` (the built-in is replaced by a server's own instance), `kubed/mcp/__init__.py`
- Test: `tests/test_health.py`, `tests/test_ready.py`, `tests/test_components.py`,
  `tests/test_openapi.py`, `tests/test_facade.py`
- Spec: `health.md`, `components.md`, `config.md`, `Specification.md`

**Interfaces:**
- Produces:

```python
class HealthComponent(Component):                    # kubed.mcp.health.__all__ = ["HealthComponent"]
    def __init__(self, *, ready_timeout: float = 5, ready_ttl: float = 2) -> None: ...
class StoreHealth(BaseModel):                        # in _builtins.py
    engine: str
    prefix: str
```

  `ready_timeout` must be a number `> 0` and `ready_ttl` a number `>= 0`, `bool` and `nan`
  refused, else `ValueError` at construction. `_Health.__init__(mcp, ready_timeout, ready_ttl)`
  replaces its `settings` argument. `_builtins` imports `.health` only inside `_builtin_components`
  (`health.py` imports `anyio` at module level, and FAC-11 keeps the built-ins' module light).
  `QuickMCP.__init__` builds `parts` from the built-ins minus the default `HealthComponent` when
  `checked` holds one, and raises `ValueError` when it holds two. `_StoreComponent` gets
  `health_model = StoreHealth`, `health()` returning `StoreHealth(engine=..., prefix=...)`, and
  `ready()`, which for a `remote` engine awaits a ping of the `Redis` resource's client and answers
  `Readiness(status="ok")`, and answers `None` for `memory`. Its key on `/health` is `store`, from
  its section.

- [ ] **Step 1: Write the failing tests.**
  - `test_the_defaults_are_5_and_2` (HLT-9): `inspect.signature(HealthComponent).parameters`
    defaults.
  - `test_a_bad_value_is_a_value_error` (parametrized): `ready_timeout` of `0`, `-1`, `True`, `"5"`,
    `nan`; `ready_ttl` of `-1`, `True`.
  - `test_there_is_no_health_section_or_env` (HLT-9): no `health` in `config_schema()`; a `health:`
    file key is `ConfigError` naming `health`; with `HEALTH_READY_TIMEOUT=0.2` in `environ` a `ready()`
    that takes 0.5 s is still `ok` (the default 5 holds).
  - `test_a_servers_own_instance_takes_the_built_ins_place` (HLT-9): `components=[HealthComponent(
    ready_ttl=30)]` reuses an answer for 30 s (the existing TTL test, on the instance), serves each
    probe once (no "served twice" error), and `HealthComponent(ready_timeout=0.2)` times a slow
    `ready()` out.
  - `test_two_health_components_are_a_value_error` (HLT-9).
  - `test_the_probes_are_unchanged` (HLT-3 to HLT-6): the existing probe tests pass untouched.
  - `test_the_store_reports_its_engine_and_prefix` (HLT-10): a default server's `/health` has
    `components["store"] == {"engine": "memory", "prefix": "t"}`, and the OpenAPI `Health` schema has
    a `store` property typed `StoreHealth`.
  - `test_a_remote_store_is_ready_by_a_ping` (HLT-10): a `remote` spy engine whose ping succeeds at
    start gives `/ready` a `store` of `ok`, and one that then fails gives `503` with `store` `failed`.
    `memory` reports no `ready()`.
  - `test_the_hook_keys_are_the_six_in_order` (CMP-12): `hooks` with `server`, `redis`, `store`
    are called in the order `server, redis, store`; `hooks={"openapi": ...}`, `{"health": ...}`,
    `{"serving": ...}` and `config_schema(hooked=["health"])` raise `ValueError` listing `'server',
    'telemetry', 'delivery', 'logging', 'redis', 'store'`.
  - `test_the_built_in_sections_are_six` (CMP-9): the composed config's keys are exactly those six
    plus the item `transport`; a `0.9` file's `serving`, `openapi`, `health` and `tasks` keys are each
    `ConfigError`.
- [ ] **Step 2: Run them and see them fail.**
- [ ] **Step 3: Implement** the move and constructor, the `QuickMCP` replacement and two-instance
  check, `_StoreComponent.health`/`ready`, then delete `HealthSettings` and take it out of `BUILTINS`
  and `__init__.py`.
- [ ] **Step 4: Run the new tests and the suite.**
- [ ] **Step 5: Spec and CHANGELOG.** Drop the tag from HLT-9, HLT-10, CMP-9, CMP-12 and CFG-20;
  delete HLT-7, HLT-5's `health.ready_timeout` and `health.ready_ttl`, and HLT-8's store line (HLT-8
  keeps its tag for the tasks entry, which this epic does not build). `### Changed`: "**BREAKING:** the
  `health` section and `HEALTH_*` are gone: pass `HealthComponent(ready_timeout=, ready_ttl=)` in
  `components=` to change the timings." `### Added`: "`/health` reports the store's engine and prefix, and
  `/ready` pings a Redis store."
- [ ] **Step 6: Commit** by path, wiki, pointer.

**Breaks on purpose:** the exact-dict assertions on `/health`'s `components` in `tests/test_health.py`
(lines near 128 to 186, 291, 393 to 402) now hold a `store` key, since HLT-10 puts the store in every
server's report: each is rewritten to include it, never to test less. `tests/test_health.py`'s
`HealthSettings` tests (near 241 to 246), `tests/test_ready.py`'s `HEALTH_READY_TIMEOUT` and
`HEALTH_READY_TTL` setters (4), and the `Health` schema snapshots.

**Verify:** the suite and `ruff check .`.

---

### Task 8: The facade, the CHANGELOG and the docs pointers

**Delivers:** FAC-14, FAC-15; the epic's CHANGELOG audit; the last spec and wiki references.

**Files:**
- Modify: `kubed/mcp/__init__.py` (docstring, `__all__`, eager block), `tests/test_facade.py`,
  `CHANGELOG.md`
- Wiki: `superpowers/specs/facade.md` (FAC-2, FAC-11, FAC-12, FAC-14, FAC-15),
  `superpowers/specs/Specification.md`, `HTTP-Surface-Guide.md`, `superpowers/plans/README.md` if it
  lists plans

- [ ] **Step 1: Write the failing tests** in `tests/test_facade.py`:
  - `FACADES` holds `kubed.mcp.redis` and `kubed.mcp.health`; `OWN` has `ServerSettings` and
    `RedisSettings` and none of `ServingSettings`, `OpenAPISettings`, `HealthSettings`;
    `kubed.mcp.tasks.__all__ == ["Docket", "TasksComponent", "heartbeat"]`; `kubed.mcp.health.__all__ ==
    ["HealthComponent"]`; `kubed.mcp.redis.__all__ == ["Redis", "RedisSettings"]`.
  - `test_the_removed_names_are_gone` (FAC-14): `from kubed.mcp import ServingSettings`,
    `OpenAPISettings`, `HealthSettings` and `from kubed.mcp.tasks import TasksSettings` raise.
  - `test_importing_the_redis_module_imports_only_the_light_modules` (FAC-15), a subprocess: after
    `import kubed.mcp.redis`, no `fastmcp`, `mcp`, `redis`, `anyio` or `starlette` is in `sys.modules`;
    after `from kubed.mcp import ServerSettings, RedisSettings`, no `fastmcp` either.
- [ ] **Step 2: Run them and see which fail.** Names the earlier tasks already moved pass; fix the
  rest in `__init__.py`.
- [ ] **Step 3: Settle FAC-15's wording** (see "Not buildable as written"): the built-ins' settings
  are the names `kubed.mcp` imports eagerly (FAC-11's exception list, and `__init__.py` today), so
  `ServerSettings` and `RedisSettings` join that list, and FAC-15 says "import with the other
  built-ins' settings, and load no FastMCP", not "resolve on first use". Edit FAC-2's table, FAC-11's
  list and FAC-12's list to match, and say so in the PR.
- [ ] **Step 4: Sweep the old names.** `grep -rnE "ServingSettings|OpenAPISettings|HealthSettings|
  TasksSettings|STORE_URL|TASKS_|OPENAPI_(ENABLED|TITLE|DESCRIPTION|SERVERS)|HEALTH_(READY)|store\.url|
  serving:" kubed tests README.md AGENTS.md CONTRIBUTING.md` in the code repository, and the same
  over `docs/*.md` and `docs/superpowers/specs`: only dated plans and the design keep them
  (history). Fix `HTTP-Surface-Guide.md`'s `serving:` example to `server:`. Search the specs for the
  tag: every remaining `*(proposed)*` is QUE-11, the inbox clauses moved into it, and the
  HLT-8 tasks entry, and nothing of this epic.
- [ ] **Step 5: Audit the CHANGELOG** against the design's breaking list. `[Unreleased]` holds, in
  order, under `### Added`: `Redis`; `mcp.store_prefix`; `mcp.openapi_servers`; the `/health` store
  report and the `/ready` ping. Under `### Changed`, each **BREAKING:**: renamed (`serving` to
  `server`), moved (`transport`), replaced (`store.url` to `store.engine` and `redis.*`; the
  `openapi` section to `server.openapi`), removed (`tasks:`/`TASKS_*`, `health:`/`HEALTH_*`,
  `OPENAPI_TITLE`, `OPENAPI_DESCRIPTION`, `OPENAPI_SERVERS`), narrowed (tasks and the store share one
  backend), plus the `Store`/`Bus`/`Engine` contract line. No version heading.
- [ ] **Step 6: Run the suite and `ruff check .`.**
- [ ] **Step 7: Commit** the code, tests and `CHANGELOG.md` by path; in the wiki, commit the spec
  and guide edits on `issue-147`, push, then commit the `docs` pointer.

**Verify:** the suite and `ruff check .`; `grep -rn "(proposed)" docs/superpowers/specs` in the code
repository names only QUE-11, the inbox clauses and HLT-8's tasks entry, and no row of this epic.
