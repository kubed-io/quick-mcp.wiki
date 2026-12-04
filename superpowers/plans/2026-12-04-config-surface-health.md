# Health in code Implementation Plan

> **History.** Written on 2026-12-04 for sub-issue #154, PR #163: Task 7 of [the config-surface
> plan](2026-12-03-config-surface.md). It includes the parent's CFG-21 ruling, the five decisions in
> #154's notes (which the parent's checklist on #147 confirms), and what a check against
> `issue-147`'s code after #156 to #162 found. This file is Task 7's record and overrides that
> plan's Task 7 text where they differ. Built in PR #163. It builds [health](../specs/health.md)
> HLT-9 and HLT-10, the last of [components](../specs/components.md) CMP-9 and CMP-12 and of
> [config](../specs/config.md) CFG-20, and the `HEALTH_*` entries of CFG-21. It overtakes 0.9's
> `health` section, `HealthSettings`, its two env vars and flags, the hook key `health`, HLT-7, and
> HLT-8's never-built store entry.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The health built-in has no config. Its timings are the arguments of
`kubed.mcp.health.HealthComponent(*, ready_timeout=5, ready_ttl=2)`, and a server that wants others
passes its own instance in `components=`. A leftover `HEALTH_*` variable fails the load. Every
`/health` reports the store's engine and prefix, and `/ready` pings a Redis store.

**Architecture:** `_builtins._HealthComponent` moves to `health.py` as the public `HealthComponent`,
with no section and `name = "health"`, and `HealthSettings` is deleted, so `BUILTINS` holds six
sections and the hook keys are six with no other change. `QuickMCP.__init__` puts a server's own
`HealthComponent` in the built-in's slot; `load_config` refuses two. `_StoreComponent` gains
`health_model = StoreHealth`, `health()` and `ready()`; the ping is `Store`'s own, shared with
`__aenter__`.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pydantic `>=2.12`, anyio, Starlette, redis-py,
pytest with `pytest-asyncio` (`asyncio_mode = "auto"`), `openapi-spec-validator`, `jsonschema`, ruff.

**Spec:** [health.md](../specs/health.md) HLT-2, HLT-5, HLT-7 to HLT-10,
[components.md](../specs/components.md) CMP-4, CMP-6, CMP-7, CMP-9 and CMP-12,
[config.md](../specs/config.md) CFG-15, CFG-20 and CFG-21, [facade.md](../specs/facade.md) FAC-2,
FAC-11 and FAC-14, and [the design](2026-12-03-config-surface-design.md) D8 (D10 for the prefix).
This change needs no spec file of its own: the design it settles is below.

## The design this settles

- **`HealthComponent` (HLT-9), in `kubed/mcp/health.py`**, which gains
  `__all__ = ["HealthComponent"]`:

  ```python
  class HealthComponent(Component):
      name = "health"
      def __init__(self, *, ready_timeout: float = 5, ready_ttl: float = 2) -> None: ...
  ```

  - No `section` (the `Component` default, None). `name = "health"` keeps its key, as
    `_OpenAPIComponent`'s `name = "openapi"` does, so `HealthComponents` stays `server, telemetry,
    delivery, logging, openapi, health, redis, store`.
  - `__init__` keeps `self._ready_timeout` and `self._ready_ttl` as floats, and the three fields
    `_HealthComponent.__init__` has today. `register` and `start` are `_HealthComponent`'s, moved
    as they are, but for `_Health(mcp, self._ready_timeout, self._ready_ttl)` and the imports from
    `.health` becoming local names. The "served twice" text is unchanged.
  - **Bounds**, checked in `__init__` by one module helper
    `_seconds(name: str, value: object, *, zero: bool) -> float`, as `tasks._seconds` does:
    - a `bool` or a non-number (`int | float` only) is
      `ValueError(f"{name}= takes a number of seconds, got {type(value).__name__}")`;
    - `ready_timeout` not finite or `<= 0`:
      `ValueError(f"ready_timeout= must be a finite number of seconds above 0, got {value!r}")`;
    - `ready_ttl` not finite or `< 0`:
      `ValueError(f"ready_ttl= must be a finite number of seconds, 0 or more, got {value!r}")`.
  - The docstring: "The health built-in: the public `/started`, `/health` and `/ready` probes.
    `ready_timeout` is the seconds each component's `ready()` gets, and `ready_ttl` the seconds an
    answer of `/ready` is reused (0 reuses none). Every server has one; a server that wants other
    timings passes its own in `components=`, which takes the built-in's place."
  - The module docstring: "The health built-in, `HealthComponent`, and the probes' models and
    logic: `/started`, `/health`, `/ready` and their access lines."
- **`_Health(mcp, ready_timeout: float, ready_ttl: float)`** replaces its `settings` argument;
  `readiness` reads `self._ready_ttl` and `_run` reads `self._ready_timeout`. The `TYPE_CHECKING`
  import of `HealthSettings` goes.
- **No `health` section (CMP-9, CMP-12, CFG-20).** `HealthSettings` is deleted from `_builtins.py`,
  `BUILTINS` and `kubed/mcp/__init__.py` (docstring, import, `__all__`). `BUILTINS` is
  `(ServerSettings, TelemetrySettings, DeliverySettings, LoggingSettings, RedisSettings, StoreSettings)`.
  `_builtin_keys()` follows it, so `hooks={"health": ...}` and `config_schema(hooked=["health"])`
  are the existing `ValueError`s and a `health:` file key is CFG-6's unknown key. The lists of
  sections and hook keys in docstrings lose `health`: `_builtins.py`'s module docstring ("…
  `server`, `telemetry`, `delivery`, `logging`, `redis` and `store`, and the components that take
  them, with the `openapi` and `health` components, which have none."), `QuickMCP`'s
  (`app.py:314-316`, `:335-336`) and `_load`'s (`_config.py:1803-1804`).
- **The built-in's slot.** `_builtin_components(name: str, health: Component | None = None)` puts
  `health` at the sixth place, else a new `HealthComponent()`, importing `HealthComponent` from
  `.health` inside the function (FAC-11 keeps `_builtins` free of `anyio`). In
  `QuickMCP.__init__` (`app.py:418-426`), the `HealthComponent` instances of `checked` go out of
  the server's list, and the one there is, if any, is passed as `health=`. So the key, the start
  order and the `/health` schema's order don't depend on where the server listed it. `app.py`
  imports `HealthComponent` at module level; it imports FastMCP anyway.
- **Two are a `ValueError`, in `load_config`** (`_config.py:1968`), right after `_components()`,
  so `QuickMCP(...)`, `loaded=` and `Cli`'s `check` all raise it. Only when `checked` is not empty,
  it imports `HealthComponent` from `.health` and counts `isinstance(c, HealthComponent)`; two or
  more (the same instance twice included) raise
  `ValueError(f"components= holds {n} HealthComponent instances: pass one, which takes the health built-in's place")`.
  The guard keeps `load_config(environ={})` from loading `kubed.mcp.health`, which
  `test_importing_kubed_mcp_imports_no_fastmcp` pins.
- **CFG-21.** `_REMOVED_ENV` gains, after the `OPENAPI_*` rows:

  ```python
  "HEALTH_READY_TIMEOUT": "pass HealthComponent(ready_timeout=...) in components=",
  "HEALTH_READY_TTL": "pass HealthComponent(ready_ttl=...) in components=",
  ```

  The removed flags are already unknown flags (`no item takes this flag`).
- **The store's report (HLT-10).** In `_builtins.py`, beside `TelemetryHealth`:

  ```python
  class StoreHealth(BaseModel):
      """The store's engine and the prefix of every key it writes."""
      engine: str
      prefix: str
  ```

  `_StoreComponent.health_model = StoreHealth`, and:
  - `health(section) -> StoreHealth`: `StoreHealth(engine=<the section's engine>, prefix=self._prefix)`,
    no I/O. Every server reports it, the memory engine included.
  - `async ready(section) -> Readiness | None`: None when `STORES.get(engine).remote` is false.
    Otherwise it resolves `Store` from `self._container`, awaits `store._ping()`, and returns
    `Readiness(status="ok")`. A raise is `_Health._run`'s: `failed`, `raised StoreUnavailable`,
    logged by type only. A hang is its timeout.
  - `Store._ping(self) -> None` (new, private, `store.py`): on a remote engine,
    `async with _guarded(self._engine, "store"): await (await self._conn()).ping()`; nothing on
    another. `__aenter__` calls it, so the boot's ping (STO-18) and `/ready`'s are one code path.
  - The key is `store`, from the section. The docstring of `_StoreComponent` gains: "It reports
    its engine and prefix on `/health`, and on a remote engine `/ready` pings the store."
- **Facade.** `tests/test_facade.py`: `FACADES` gains `"kubed.mcp.health"`, with
  `SOURCES["kubed.mcp.health"] = {}` and `OWN["kubed.mcp.health"] = {"HealthComponent"}`;
  `OWN["kubed.mcp"]` loses `"HealthSettings"`. Whether `kubed.mcp` itself exports
  `HealthComponent` is FAC-14's, Task 8's.
- **CHANGELOG**, `[Unreleased]`:
  - `### Changed`, after the existing lines: "**BREAKING:** the `health` section and its
    `HEALTH_*` variables are gone, and a leftover one fails the boot: pass
    `HealthComponent(ready_timeout=, ready_ttl=)` from `kubed.mcp.health` in `components=` to
    change the timings."
  - `### Added`, after the existing lines: "`/health` reports the store's engine and prefix, and
    `/ready` pings a Redis store."

### Checked against the code (`issue-147` after #162; the wiki at `983dc14`)

1. **`HealthSettings` is read in two places only**: `_HealthComponent.register`
   (`_builtins.py:406`) and `_Health` (`health.py:98-100`, `:149`, `:159`).
2. **`parts` is built before any component registers** (`app.py:418-428`, register at `:496-497`),
   so swapping the instance there keeps `/health`'s model, built in `register` from `mcp._parts`,
   in step.
3. **`load_config` is the one door**: `QuickMCP` calls it (`app.py:394`), `loaded=` comes from it,
   and `Cli` calls it for every command that reads config (`cli.py:376`).
4. **`_StoreComponent` already keeps `_prefix`, `_container` and `Store`** (`_builtins.py:482-494`),
   and its `start` uses `STORES.get(engine).remote` (`:514`). `Store.__aenter__` pings inside
   `_guarded` (`store.py:329-333`).
5. **No `Health` schema snapshot exists** (`grep -rn HealthComponents tests` hits only
   `test_health.py:390, :401`), and no test reads `_Health.settings`.
6. **`_config` and `_builtins` may import `.health` inside a function**: the AST check in
   `test_the_config_modules_import_only_pydantic_and_the_standard_library` walks module level only.
7. **The wiki branch is `issue-154`**, as Tasks 2 to 6 used their own. `issue-147` takes it when
   this PR merges.

## Global Constraints

- **Git.** Every commit is signed (never `--no-gpg-sign`). Stage exact paths with `git add <path>`:
  never `git add -A`, `git add .` or `git commit -a`. Never force-push and never `git stash`.
- **Every task ends green:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and
  `.venv/bin/ruff check .` from the repository root (CI runs `pytest` in `test.yml` and
  `ruff check --output-format=github .` in `lint.yml`). No `pyproject.toml` change, so no
  reinstall.
- **The redis legs are CI-only.** They skip unless `STORE_TEST_REDIS_URL` is set. Never report one
  as verified here. Every other test of this plan runs without a Redis server, on a spy engine.
- **Never loosen an assertion.** A test that must change asserts at least as much of the new
  behaviour. A test of something removed is deleted and named under "Breaks on purpose".
- **Hosts go in module constants**, and asserts compare whole strings, for CodeQL.
- **No secret in an error, a log line, a probe's body or a repr.** No real hostnames or names.
- **Names.** Exactly `HealthComponent`, `ready_timeout`, `ready_ttl`, `StoreHealth`, `engine`,
  `prefix`, and the key `health`. `kubed/` stays a PEP 420 namespace, with no `__init__.py`.
- **Tests** carry `pytestmark = pytest.mark.unit` (each file already does), go through
  `QuickMCP(...)`, `load_config(...)`, `OpenAPI(mcp)` or `TestClient` as their neighbours do, and
  set a source with `environ=`, `argv=` or a `CONFIG_FILE`.
- **The spec goes in the same PR.** In `docs/`, commit on the wiki branch `issue-154`, push with
  `git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-154`, then commit the
  `docs` pointer here. Never push the wiki's `issue-147` or `master`. Spec text is present tense,
  with no issue numbers and no names but Dr K.

## Review Focus

1. **A Redis that goes down after the boot, its error text holding a credential.** The person
   expects `/ready` to answer 503 with `store` failed, `/health` to stay 200, and neither body nor
   log to carry the credential. Task 2, `test_a_remote_store_is_ready_by_a_ping`.
2. **A Redis that accepts the connection and never answers the ping.** The person expects
   `/ready` to answer within `ready_timeout`, not to hang the kubelet's probe. Task 2,
   `test_a_hung_store_ping_times_out`.
3. **The same `HealthComponent` instance listed twice**, or one in a shared list and one added
   later. The person expects the boot to say there are two, not to serve the probes twice or
   start one twice. Task 1, `test_two_health_components_are_a_value_error`.
4. **A deployment that still sets `HEALTH_READY_TTL=0`.** The person expects the boot to fail
   naming the variable and `HealthComponent(ready_ttl=...)`, never to run quietly on 2 s. Task 1,
   `test_there_is_no_health_section_or_env`.
5. **A downstream validating real `/health` bodies against the server's OpenAPI document**
   (mcp-kb does). The person expects the default body, with its new `store`, to validate. Task 2,
   `test_the_store_reports_its_engine_and_prefix`.

---

### Task 1: `HealthComponent`, no `health` section, `HEALTH_*` refused

**Delivers:** HLT-9; the `health` parts of CMP-9, CMP-12 and CFG-20; CFG-21's `HEALTH_*` names.

**Files:**
- Modify:
  - `kubed/mcp/health.py`: `__all__`, `_seconds`, `HealthComponent`, `_Health`'s signature, the
    module docstring.
  - `kubed/mcp/_builtins.py`: `HealthSettings` deleted (`:121-138`), `BUILTINS` (`:182-190`),
    `_HealthComponent` deleted (`:370-458`), `_builtin_components` (`:519-532`), the module
    docstring.
  - `kubed/mcp/app.py` (the slot, `:418-426`; docstring `:314-316`, `:335-336`),
    `kubed/mcp/_config.py` (`_REMOVED_ENV` `:1256-1268`, `load_config` `:1968`, docstring
    `:1803-1804`), `kubed/mcp/__init__.py` (`:10`, `:26`, `:89`).
  - `CHANGELOG.md`.
- Test: `tests/test_health.py`, `tests/test_ready.py`, `tests/test_components.py`,
  `tests/test_config.py`, `tests/test_openapi_builtin.py`, `tests/test_load_config.py`,
  `tests/test_facade.py`.

**Interfaces:**
- Consumes: `Component`, `Readiness`, `_declare`, `_keys`, `_health_model`, `_quiet_probes`,
  `_PROBES`, `_REMOVED_ENV`, `_components`.
- Produces: `kubed.mcp.health.HealthComponent(*, ready_timeout: float = 5, ready_ttl: float = 2)`
  with `name = "health"` and no section; `_Health(mcp, ready_timeout: float, ready_ttl: float)`;
  `_builtin_components(name: str, health: Component | None = None) -> tuple[Component, ...]`;
  the hook keys `server`, `telemetry`, `delivery`, `logging`, `redis`, `store`.

- [ ] **Step 1: Write the new tests.** Every new test imports
  `from kubed.mcp.health import HealthComponent`.
  - **`tests/test_health.py`:**
    - `test_the_defaults_are_5_and_2` (HLT-9): `inspect.signature(HealthComponent).parameters`
      has `ready_timeout` and `ready_ttl`, both `KEYWORD_ONLY`, with defaults `5` and `2`;
      `HealthComponent().name == "health"`, `HealthComponent.section is None`, and
      `HealthComponent(ready_timeout=0.2, ready_ttl=0)` constructs.
    - `test_a_bad_value_is_a_value_error(kwargs, text)` (HLT-9), parametrized; each raises
      `ValueError` whose `str` is exactly `text`:

      | `kwargs` | `text` |
      |---|---|
      | `{"ready_timeout": 0}` | `ready_timeout= must be a finite number of seconds above 0, got 0` |
      | `{"ready_timeout": -1}` | `… got -1` |
      | `{"ready_timeout": math.nan}` | `… got nan` |
      | `{"ready_timeout": math.inf}` | `… got inf` |
      | `{"ready_timeout": True}` | `ready_timeout= takes a number of seconds, got bool` |
      | `{"ready_timeout": "5"}` | `ready_timeout= takes a number of seconds, got str` |
      | `{"ready_ttl": -1}` | `ready_ttl= must be a finite number of seconds, 0 or more, got -1` |
      | `{"ready_ttl": math.nan}` | `… got nan` |
      | `{"ready_ttl": math.inf}` | `… got inf` |
      | `{"ready_ttl": True}` | `ready_ttl= takes a number of seconds, got bool` |

      Each `…` is the row above's text up to "got"; write every text out in full.
    - `test_there_is_no_health_section_or_env` (HLT-9, CFG-21, Review Focus 4):
      - `"health" not in config_schema()["properties"]`, `"HealthSettings" not in config_schema()["$defs"]`,
        and `"health" not in type(QuickMCP("t", environ={}).config).model_fields`.
      - `QuickMCP("t", environ={"HEALTH_READY_TTL": "17"})` raises `ConfigError` holding
        `"  the environment (env HEALTH_READY_TTL): no item reads it any more; pass HealthComponent(ready_ttl=...) in components="`
        and not `"17"`.
      - `QuickMCP("t", environ={}, argv=["--health-ready-ttl", "0"])` raises `ConfigError` holding
        `"--health-ready-ttl"` and `"no item takes this flag"`.
      - `exec("from kubed.mcp import HealthSettings", {})` raises `ImportError`.
    - `test_a_servers_own_instance_takes_the_built_ins_place` (HLT-9):
      - `own = HealthComponent(ready_ttl=30)`;
        `mcp = QuickMCP("t", environ={}, components=[Backend(), own])`.
      - `[type(c).__name__ for c, _ in mcp._parts] == ["_ServerComponent", "_TelemetryComponent", "_DeliveryComponent", "_LoggingComponent", "_OpenAPIComponent", "HealthComponent", "_RedisComponent", "_StoreComponent", "Backend"]`
        and `mcp._parts[5][0] is own`.
      - The document's `HealthComponents` property names are
        `["server", "telemetry", "delivery", "logging", "openapi", "health", "redis", "store", "backend"]`.
      - Under `TestClient(mcp.server.http_app())`, `/started`, `/health` and `/ready` each answer
        200 (no "served twice").
    - `test_two_health_components_are_a_value_error` (HLT-9, Review Focus 3). With
      `text = "components= holds 2 HealthComponent instances: pass one, which takes the health built-in's place"`:
      - `load_config(environ={}, components=[HealthComponent(), HealthComponent(ready_ttl=0)])`
        raises `ValueError` whose `str` is `text`;
      - `h = HealthComponent()`; `QuickMCP("t", environ={}, components=[h, h])` raises the same;
      - `load_config(environ={}, components=[HealthComponent()])` loads.
  - **`tests/test_ready.py`:**
    - `test_a_servers_own_ttl_reuses_an_answer` (HLT-9): `clock` monkeypatched as in
      `test_an_answer_is_reused_for_the_ttl`; with `_server(Counting(), HealthComponent(ready_ttl=30))`,
      probes at 100, 125 and 131 run `ready()` 1, 1 and 2 times in all.
  - **`tests/test_components.py`:**
    - `test_the_hook_keys_are_the_six_in_order` (CMP-12): `hooks` given in the order `store`,
      `server`, `redis`, each appending its key to `calls` and returning `StoreSettings()`,
      `ServerSettings()`, `RedisSettings()`, give `calls == ["server", "redis", "store"]`.
      `QuickMCP("t", environ={}, hooks={"health": lambda c: c})` and
      `config_schema(hooked=["health"])` each raise `ValueError` holding
      `"one of 'server', 'telemetry', 'delivery', 'logging', 'redis', 'store'; got 'health'"`.
- [ ] **Step 2: Port the tests that name the section.** Each asserts the new shape, as strictly:
  - **`test_ready.py`:** `:112` passes `HealthComponent(ready_timeout=0.2)` among the
    components; `:164` and `:222` pass `HealthComponent(ready_ttl=0)`; `:340` passes
    `HealthComponent(ready_ttl=30)`. Every assertion is kept.
  - **`test_health.py`:** the import list drops `HealthSettings` and `ValidationError`.
  - **`test_components.py`:** `:59-68` and `:76-86` lose `"health"`, and the test is renamed
    `test_every_server_has_the_six_built_in_sections_with_their_defaults` (CMP-9). `:243`
    parametrizes over `"serving"`, `"tasks"`, `"openapi"` and `"health"`. `:1070`, `:1199` and
    `:1309` lose `'health'`, so they read `'server', 'telemetry', 'delivery', 'logging', 'redis', 'store'`.
  - **`test_config.py:928`** and **`test_openapi_builtin.py:228`:** lose `health`.
  - **`test_load_config.py:310-328`:** two rows, `("HEALTH_READY_TIMEOUT", "pass HealthComponent(ready_timeout=...) in components=")`
    and `("HEALTH_READY_TTL", "pass HealthComponent(ready_ttl=...) in components=")`.
  - **`test_facade.py`:** `FACADES`, `SOURCES` and `OWN` as the design says.
- [ ] **Step 3: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_health.py tests/test_ready.py tests/test_components.py tests/test_load_config.py tests/test_facade.py`
  Expected: collection fails on `ImportError: cannot import name 'HealthComponent'`.
- [ ] **Step 4: Implement the design's `HealthComponent`, `_Health`, slot, two-instance check,
  `BUILTINS`, `_REMOVED_ENV` rows and docstrings**, in `health.py`, `_builtins.py`, `app.py`,
  `_config.py` and `__init__.py`.
- [ ] **Step 5: Add the BREAKING line** under `[Unreleased]` → `### Changed`.
- [ ] **Step 6: Run the touched files, then the suite.**
  Run the Step 3 command with `tests/test_config.py tests/test_openapi_builtin.py` added, then
  `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected:
  - Everything passes; the redis legs skip; `test_importing_kubed_mcp_imports_no_fastmcp`
    passes unchanged.
  - `grep -rn "HealthSettings\|_HealthComponent\|HEALTH_READY\|config\.health" kubed/ tests/`
    hits only `_REMOVED_ENV` and the CFG-21 tests.
  - ruff prints `All checks passed!`.
- [ ] **Step 7: Commit.**

```bash
git add kubed/mcp/health.py kubed/mcp/_builtins.py kubed/mcp/app.py kubed/mcp/_config.py kubed/mcp/__init__.py CHANGELOG.md tests/test_health.py tests/test_ready.py tests/test_components.py tests/test_config.py tests/test_openapi_builtin.py tests/test_load_config.py tests/test_facade.py
git commit -m "feat(health)!: the health timings are HealthComponent's arguments"
```

**Breaks on purpose:**
- `test_the_section_has_its_names` (`test_health.py:237-247`): the section, its env vars and its
  flags are gone. `test_the_defaults_are_5_and_2`, `test_a_bad_value_is_a_value_error` and
  `test_there_is_no_health_section_or_env` pin what replaces each of its legs (the defaults, the
  `ready_timeout=0` refusal, the names) at least as strictly; its `HEALTH_READY_TTL=0` leg is now
  `test_a_servers_own_ttl_reuses_an_answer` and the ported `:164`.

---

### Task 2: The store's report and readiness

**Delivers:** HLT-10.

**Files:**
- Modify: `kubed/mcp/_builtins.py` (`StoreHealth`, `_StoreComponent`), `kubed/mcp/store.py`
  (`Store._ping`, `__aenter__`), `CHANGELOG.md`
- Test: `tests/test_health.py`, `tests/test_store_builtin.py`

**Interfaces:**
- Consumes: `HealthComponent` (Task 1), `STORES`, `_guarded`, `StoreUnavailable`, `Readiness`.
- Produces: `StoreHealth(BaseModel)` with `engine: str` and `prefix: str`;
  `_StoreComponent.health_model`, `.health(section) -> StoreHealth`,
  `.ready(section) -> Readiness | None`; `Store._ping(self) -> None`.

- [ ] **Step 1: Write the new tests.**
  - **`tests/test_health.py`**, with a module constant `STORE = {"engine": "memory", "prefix": "t"}`
    beside `OFF`:
    - `test_the_store_reports_its_engine_and_prefix` (HLT-10, Review Focus 5):
      - a default server's `/health` has `components["store"] == STORE`;
      - `QuickMCP("t", environ={"STORE_PREFIX": "base"})` has `{"engine": "memory", "prefix": "base"}`;
      - the document's `StoreHealth` has `set(properties) == {"engine", "prefix"}` and
        `sorted(required) == ["engine", "prefix"]`, and `"StoreHealth"` is in
        `str(HealthComponents["properties"]["store"])`;
      - the default body validates:
        `Draft202012Validator({"components": doc["components"], "$ref": "#/components/schemas/Health"}).validate(body)`.
  - **`tests/test_store_builtin.py`**, with `SECRET = "u:s3cret@cache.example.com"` and
    `_Pinged(MemoryEngine)`: `remote = True`; its `client()` returns an object whose
    `async ping()` counts the call in a class-level counter, raises
    `redis.exceptions.ConnectionError(f"auth failed at {SECRET}")` while the class's `down` is
    set, and `await anyio.sleep(10)` while its `hang` is set. Each test resets the class state in
    a `finally`.
    - `test_a_remote_store_is_ready_by_a_ping` (HLT-10, Review Focus 1). Under
      `STORES.add("pinged", _Pinged)`, `QuickMCP("t", environ={"STORE_ENGINE": "pinged"}, components=[HealthComponent(ready_ttl=0)])`,
      in `TestClient` with `caplog` at error on `kubed.mcp.health`:
      - after start the ping count is 1 (STO-18);
      - `/ready` is 200 with `components["store"] == {"status": "ok", "detail": None}`, and the
        count is 2;
      - `/health`'s `components["store"] == {"engine": "pinged", "prefix": "t"}`;
      - with `down` set, `/ready` is 503, `status` `failed`, and
        `components["store"] == {"status": "failed", "detail": "raised StoreUnavailable"}`;
        `/health` is still 200;
      - `SECRET` is in neither response's text nor `caplog.text`, and
        `"_StoreComponent ready() raised StoreUnavailable"` is in `caplog.text`.
    - `test_a_hung_store_ping_times_out` (Review Focus 2): the same, with `hang` set after start
      and `HealthComponent(ready_timeout=0.2, ready_ttl=0)`: `/ready` is 503 within 2 s, with
      `components["store"] == {"status": "failed", "detail": "timed out after 0.2s"}`.
    - `test_a_memory_store_reports_no_readiness`: `await _StoreComponent().ready(StoreSettings()) is None`,
      and a default server's `/ready` is `200 {"status": "ok", "components": {}}`.
    - `test_a_redis_store_is_ready_by_a_ping(store_environ, engine_name)` (HLT-10, **CI-only** on
      its redis leg): `/ready`'s `components` has no `store` on `memory`, and
      `{"status": "ok", "detail": None}` on `redis`.
- [ ] **Step 2: Rewrite the exact `/health` dicts** in `test_health.py` (`:124-131`, `:139-143`,
  `:150-154`, `:166-169`, `:186`, `:291-294`): each gains `"store": STORE`, every other key kept.
- [ ] **Step 3: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_health.py tests/test_store_builtin.py`
  Expected: the store tests and the rewritten dicts fail on the missing `store` key;
  `test_a_memory_store_reports_no_readiness` passes already (the default `ready()` is None).
- [ ] **Step 4: Implement** `StoreHealth`, `_StoreComponent`'s `health_model`, `health` and
  `ready`, and `Store._ping` with `__aenter__` calling it, as the design says, the docstrings
  included.
- [ ] **Step 5: Add the `### Added` line.**
- [ ] **Step 6: Run the files, then the suite.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_health.py tests/test_store_builtin.py tests/test_store.py tests/test_ready.py`,
  then `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected: all pass, the redis legs skip, ruff prints `All checks passed!`.
- [ ] **Step 7: Commit.**

```bash
git add kubed/mcp/_builtins.py kubed/mcp/store.py CHANGELOG.md tests/test_health.py tests/test_store_builtin.py
git commit -m "feat(health): /health reports the store, /ready pings a remote one"
```

**Rewritten, not loosened:** the six exact `components` dicts of `test_health.py` hold one key more,
since HLT-10 puts the store in every server's report.

---

### Task 3: The spec

**Delivers:** HLT-9, HLT-10, CMP-9, CMP-12 and CFG-20 lose *(proposed)*; CFG-21 lists `HEALTH_*`;
the text they overtake goes. HLT-8 keeps its tag for its tasks entry, and FAC-14 keeps its tag for
Task 8. Every built row is true of Tasks 1 and 2.

**Files:**
- Modify (wiki, `docs/superpowers/specs/`): `health.md`, `components.md`, `config.md`, `facade.md`
  and `Specification.md`.

**Interfaces:**
- Consumes: the behaviour of Tasks 1 and 2, as built, and their exact texts. Produces nothing that
  code reads.

- [ ] **Step 1: `health.md`.**
  - **Intro (`:4-5`):** "and the `health` section" becomes "and the health built-in,
    `HealthComponent`". **Use cases (`:11`):** "the store's scheme" becomes "the store's engine".
  - **HLT-5:** "within `health.ready_timeout` seconds" becomes "within `ready_timeout` seconds
    (HLT-9)", "for `health.ready_ttl` seconds" becomes "for `ready_ttl` seconds (HLT-9)", and
    "*(proposed)* HLT-9 overtakes the two settings it names." goes.
  - **"The section" heading and HLT-7** are deleted whole; HLT-9 goes under a heading "The health
    built-in".
  - **HLT-9** becomes, whole: "There is no `health` section, and `HEALTH_READY_TIMEOUT` and
    `HEALTH_READY_TTL` fail the load (CFG-21). The health built-in is
    `kubed.mcp.health.HealthComponent(*, ready_timeout=5, ready_ttl=2)`, keyed `health`:
    `ready_timeout` is the seconds HLT-5 gives each `ready()`, a finite number `> 0`, and
    `ready_ttl` the seconds an answer is reused, a finite number `>= 0`. A `bool`, a value that
    isn't a number, or one outside its bound is a `ValueError` naming the argument when it is
    constructed. A server that wants others passes its own instance in `components=`, which takes
    the built-in's place: its key, start order and place in `/health`'s schema are the built-in's,
    and each probe is served once. Two `HealthComponent`s in `components=`, or one instance twice,
    are a `ValueError` from `load_config` and `QuickMCP` alike. The probes are unchanged (HLT-3 to
    HLT-6)."
  - **HLT-8:** the store bullet is deleted, and "Serving and delivery report nothing." becomes
    "Server and delivery report nothing.". It keeps its tag.
  - **HLT-10** becomes, whole, untagged: "The store built-in reports at the key `store`, typed
    `StoreHealth` in the OpenAPI document: `health()` is `{"engine": <store.engine>, "prefix":
    <mcp.store_prefix>}` on every server, the `memory` engine included. On a remote engine, the
    `redis` engine, `ready()` pings the store as its start does (STO-18) and answers `ok`; a ping
    that fails is `failed` with `raised StoreUnavailable`, and one that hangs is HLT-5's timeout.
    On `memory` it reports no readiness."
- [ ] **Step 2: `components.md`.**
  - **CMP-4:** the opening and list become "Every server has eight built-in components,
    registered and started before any component of the server's, in the order server, telemetry,
    delivery, logging, openapi, health, redis, store. Six take the sections of CMP-9, whose fields
    are in [The built-ins' settings](#the-built-ins-settings); two take none:", then the
    `openapi` bullet as it is and "**health**, `HealthComponent`, keyed `health`: the public
    `/started`, `/health` and `/ready` probes, with its timings as arguments
    ([health](health.md), HLT-3 to HLT-6, HLT-9).". The bullets of the six sectioned built-ins go
    (CMP-9 has them). `logging`'s LOG-2 line stays. The *(proposed)* line at `:90` goes. The taken
    keys lose `health`: `server`, `telemetry`, `delivery`, `logging`, `redis` or `store`.
  - **CMP-6:** the keys and the hook order lose `health`.
  - **CMP-7:** gains "It reports its engine and prefix on `/health`, and with the `redis` engine
    `/ready` pings the store (HLT-10)."
  - **CMP-9:** drop *(proposed)*. "It overtakes CMP-4's list. The `openapi` section is the item
    `server.openapi` (OAS-16), and the `health` section has no successor: its two values are code
    (HLT-9). The openapi and health built-ins are still components, with no section (CMP-2)."
    becomes "There is no `openapi` section, its switch being `server.openapi` (OAS-16), and no
    `health` section, its two values being `HealthComponent`'s arguments (HLT-9): both built-ins
    are components with no section (CMP-4)." The rest stays.
  - **CMP-12:** drop *(proposed)*. "It overtakes CMP-6's keys: `serving` is `server`, and `openapi`
    and `health` are no longer keys, so each is CMP-6's `ValueError`." becomes "`serving`,
    `openapi` and `health` are not keys, so each is CMP-6's `ValueError`."
  - **"The built-ins' settings":** the `health` table (`:239-244`) is deleted.
- [ ] **Step 3: `config.md`, `facade.md` and `Specification.md`.**
  - **`config.md`:**
    - **CFG-15 (`:211-214`):** the list loses `'health', ` and the *(proposed)* sentence goes.
    - **"Setting the config":** `:251`'s list loses `health`, and `:270`'s loses `HEALTH_*`.
    - **CFG-20:** drop *(proposed)* and the sentence "It overtakes CFG-3, CFG-15 and the examples
      above where they name `serving`, `openapi` or `health`: those are `server`, the item
      `server.openapi` and no section."
    - **CFG-21:** the list of vars gains, after `OPENAPI_SERVERS`'s parenthesis, ", and
      `HEALTH_READY_TIMEOUT` and `HEALTH_READY_TTL` (`HealthComponent`'s arguments, HLT-9)". The
      *(proposed)* paragraph at `:414` is deleted.
  - **`facade.md`:** FAC-2's `kubed.mcp` row and FAC-11's list lose `HealthSettings`. FAC-14
    keeps its tag; `ServingSettings` in FAC-2 and the module table are Task 8's.
  - **`Specification.md`:** the Components row becomes "The component interface, start and stop,
    the built-ins (server, telemetry, delivery, logging, openapi, health, redis, store), six of
    them with a section, the config's own `transport`, `server.openapi`, and the hook that
    supplies a built-in's section in code". The Health row becomes "The components' `health()`
    and `ready()`, the `/started`, `/health` and `/ready` probes, `HealthComponent`'s timings, and
    the store's report".
- [ ] **Step 4: Check the text.** Run, in `docs/`:
  - `grep -n "HealthSettings\|health\.ready_\|HEALTH_" superpowers/specs/*.md`
  - `grep -n "^\*\*\(HLT-9\|HLT-10\|CMP-9\|CMP-12\|CFG-20\)\.\*\* \*(proposed)" superpowers/specs/*.md`

  Expected:
  - The first grep hits only HLT-9's and CFG-21's `HEALTH_READY_*` names, and FAC-14 (Task 8's).
  - The second prints nothing.
  - Then run the suite and `ruff check .` again. No code changed.
- [ ] **Step 5: Commit.** In `docs/`, on the wiki branch `issue-154`:

```bash
git add superpowers/specs/health.md superpowers/specs/components.md superpowers/specs/config.md superpowers/specs/facade.md superpowers/specs/Specification.md superpowers/plans/2026-12-04-config-surface-health.md
git commit -m "spec: health in code, the store's report"
git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-154
```

  Then, here: `git add docs` and `git commit -m "docs: health in code in the spec"`.

**Verify:**
- The greps above, `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`.
- The PR description says:
  - CFG-21 now lists `HEALTH_READY_TIMEOUT` and `HEALTH_READY_TTL`, the last of its staged names.
  - The slot, the two-instance `ValueError` and `inf` refused are this plan's decisions.
  - HLT-8 keeps its tag for the tasks entry, and FAC-14 for Task 8.
  - Downstream (rc2): `from kubed.mcp.health import HealthComponent`, and
    `HealthComponent(ready_timeout=, ready_ttl=)` in `components=` replaces `health:` and
    `HealthSettings`; `/health` gains `components.store = {engine, prefix}` on every server, and
    the document's `Health` gains `store: StoreHealth`; `/ready` gains `store` on a Redis store.
