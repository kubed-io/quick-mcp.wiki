# The facade, the CHANGELOG and the docs pointers Implementation Plan

> **History.** Written on 2026-12-04 for sub-issue #155, PR #164: Task 8, the last, of [the
> config-surface plan](2026-12-03-config-surface.md). It includes the parent's rulings on #155's
> decisions D1 to D4, and what a check against `issue-147`'s code after #156 to #163 (the wiki at
> `625c711`) found. This file is Task 8's record and overrides that plan's Task 8 text where they
> differ. Built in PR #164. It builds [facade](../specs/facade.md) FAC-14 and FAC-15, settles FAC-1,
> FAC-2, FAC-11 and FAC-12 to match, drops the last *(proposed)* tags of the epic (CFG-1, and HLT-8
> but for its tasks entry), and audits the epic's CHANGELOG lines.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The facade the epic left is pinned by tests and described truly by the spec; a number of
seconds too large to hold says so; the `[Unreleased]` notes read as the release's; no page of the
wiki still names a removed setting.

**Architecture:** Almost all of it is already true in the code (see "Checked against the code").
Code changes are two error messages, one `cast` and two test-hygiene edits. The rest is tests that
pin what is there, the spec, the guide and the CHANGELOG.

**Tech Stack:** Python 3.11+, pydantic `>=2.12`, pytest with `pytest-asyncio`, ruff.

**Spec:** [facade.md](../specs/facade.md) FAC-1, FAC-2, FAC-7, FAC-11, FAC-12, FAC-14, FAC-15;
[config.md](../specs/config.md) CFG-1; [health.md](../specs/health.md) HLT-8, HLT-9, HLT-10;
[tasks.md](../specs/tasks.md) TSK-13; [app.md](../specs/app.md) APP-16;
[logging.md](../specs/logging.md); [the design](2026-12-03-config-surface-design.md). This change
needs no spec file of its own: the design it settles is below.

## The design this settles

### Rulings carried in (the parent, on #147)

- **D1.** The "Review Focus N" comments in `tests/test_bus.py` stay: they are the house convention
  across more than 30 test files.
- **D2.** `mcp.openapi_servers`'s check order stays as it is; OAS-18 holds either way.
- **D3.** CHANGELOG line 41 (a leftover `STORE_URL` or `TASKS_*` fails the boot) is folded into the
  store and tasks lines, as the openapi and health lines already say it for their own variables,
  and is deleted.
- **D4.** Overflow gets its own message in both `_seconds` helpers, `tasks.py` and `health.py`.
- **FAC-14.** `HealthComponent` is exported by `kubed.mcp.health` only, not by top-level
  `kubed.mcp`, as `TasksComponent` is `kubed.mcp.tasks`'s.

### Decisions this plan adds (Dr K's to overrule)

- **D5. The History headers.** Every file of the epic says "Not built yet." Each becomes true at
  this PR's merge: the sub-plans say "Built in PR #N.", the design and the main plan "Built by PRs
  #156 to #164 on the epic's branch `issue-147`, which #161 merges to main.", and the main plan
  records what overtook its "Not buildable as written" 2 and 5. That is the README's History form.
- **D6. FAC-2 lists each `__all__` whole, and FAC-7 is corrected.** FAC-2 says its table is each
  module's `__all__`, but the `kubed.mcp` row lacks ten names the code exports (`Cli`, `Command`,
  `ConfigError`, `Refused`, `Logs`, `LoggingSettings`, `LoadedConfig`, `load_config`, and the two
  new settings), and the `kubed.mcp.skills` row lacks `SkillFileResource`, which `skills.py:75`
  exports and `test_facade.py:100` pins as `fastmcp.skills.provider`'s. FAC-7 says `Skill` is the
  only FastMCP name `kubed.mcp.skills` re-exports, which is false of the code since before this
  epic. The table is rewritten from `SOURCES` and `OWN`, and FAC-7 names both re-exports. No code
  changes for it.
- **D7. HLT-8's "report nothing" list is whole.** Only telemetry and store define `health()`
  (`_builtins.py:198`, `:377`); the sentence names every other built-in, not only server and
  delivery.

### The overflow message (D4)

A number of seconds that passes the bound but can't be held is `ValueError(f"{name}= is too large, got {value!r}")`.
The bound is checked first, with comparisons only, which never overflow, even on a huge int:

- **`kubed/mcp/tasks.py` `_seconds(name, value)`** (`:318-334`): the type check stays. NaN, `inf`,
  and a value `<= 0` keep `f"{name}= must be a finite number of seconds above 0, got {value!r}"`;
  `-10**400` is `<= 0` and gets that one. Then `timedelta(seconds=value)`: its `OverflowError`
  (a huge int, or a float past timedelta's 999,999,999 days, such as `1e15`) is the too-large
  message, raised `from None`.
- **`kubed/mcp/health.py` `_seconds(name, value, *, zero)`** (`:208-225`): the type check stays.
  NaN, `±inf` and a value outside the bound (`< 0` with `zero`, `<= 0` without) keep today's two
  texts. Then `float(value)`: its `OverflowError` (an int past a float, such as `10**400`) is the
  too-large message, raised `from None`. A huge finite float (`1e308`) is a valid number of seconds
  here, as today.
- The comment above each check says which line catches what. No spec text changes: HLT-9 and
  TSK-13 say a value outside its bound is a `ValueError`, and both are.

### The facade's tests (FAC-14, FAC-15)

In `tests/test_facade.py`:

- **`test_the_removed_names_are_gone(module, name)`** (FAC-14), parametrized over
  `("kubed.mcp", "ServingSettings")`, `("kubed.mcp", "OpenAPISettings")`,
  `("kubed.mcp", "HealthSettings")`, `("kubed.mcp", "HealthComponent")` and
  `("kubed.mcp.tasks", "TasksSettings")`. Each: `exec(f"from {module} import {name}", {})` raises
  `ImportError` matching `rf"^cannot import name '{name}' from '{re.escape(module)}'"`, and
  `name not in importlib.import_module(module).__all__`. The `HealthComponent` row pins the FAC-14
  ruling.
- **`test_importing_the_redis_module_loads_no_server_library`** (FAC-15), through `_fresh`, so the
  interpreter is `-I`. The code, before `REPORT`:

  ```python
  import sys
  from kubed.mcp.redis import Redis, RedisSettings
  settings = RedisSettings(password="p@ss")
  settings.url
  Redis(settings).address
  bad = [m for m in ("fastmcp", "fastmcp_tasks", "mcp", "mcp_types", "redis", "anyio", "starlette") if m in sys.modules]
  assert not bad, bad
  ```

  `_fresh(code)` equals the same dict as `test_importing_kubed_mcp_imports_no_fastmcp`'s (the six
  `kubed.mcp.*` modules, `missing_from_dir` empty): importing the module, computing `url` and
  building a `Redis` load nothing past the package's eager imports. `REPORT` lists only the FastMCP
  and `kubed.mcp.*` modules, so the in-code `assert` is what checks Redis, anyio and Starlette.
- **`test_importing_kubed_mcp_imports_no_fastmcp`** gains the parameter
  `"from kubed.mcp import ServerSettings, RedisSettings"`.

### `run()`'s typing

`QuickMCP.run()` (`app.py:1015`) reads `transport` off `self._config`, typed `Config`; the field
lives on `_Top` (`_config.py:220`), the base of every composed config. It becomes
`cast(_Top, self._config).transport`, with `_Top` imported from `._config` beside `Config`, as
`run()` already casts its two sections. No behaviour change, so no new test; CI runs no type
checker, and ruff must stay clean.

### The spec text

Every row below is written whole, present tense.

- **FAC-1:** after "`Component`, `ServerSettings`, `DeliverySettings` and `StoreSettings` are
  [components](components.md)' (CMP),", insert "`RedisSettings` and `Redis` are
  [redis](redis.md)'s (RDS), `HealthComponent` is [health](health.md)'s (HLT-9),". The rest stays.
- **FAC-2:** "Eight modules" becomes "Eleven modules". The rows, in `FACADES`' order:

  | Module | `__all__` |
  |---|---|
  | `kubed.mcp` | `QuickMCP`, `Component`, `Readiness`, `Config`, `Field`, `NoDecode`, `Source`, `config`, `config_schema`, `load_config`, `LoadedConfig`, `ConfigError`, `ServerSettings`, `TelemetrySettings`, `DeliverySettings`, `LoggingSettings`, `RedisSettings`, `StoreSettings`, `Delivery`, `Logs`, `Cli`, `Command`, `Refused`, `Inject`, `lookup`, `Depends`, `Context`, `ToolResult`, `Image`, `TextContent`, `Middleware`, `ToolError`, `NotFoundError`, `ResourceError`, `PromptError`, `ValidationError`, `FastMCPError`, `Resource`, `TextResource`, `ResourceResult`, `ResourceContent`, `ResourceTemplate`, `Prompt`, `PromptArgument` |
  | `kubed.mcp.protocol` | unchanged |
  | `kubed.mcp.auth` | unchanged |
  | `kubed.mcp.bus` | `Bus` ([bus](bus.md)) |
  | `kubed.mcp.request` | unchanged |
  | `kubed.mcp.skills` | `Skill`, `SkillFileResource`, and the serving rules of [skills](skills.md): `EntryOnlySkillProvider`, `SkillsExtension`, `NameTheIndex`, `FolderNotFound`, `Folders`, `load_skill`, `without_reserved`, `serve` |
  | `kubed.mcp.openapi` | unchanged |
  | `kubed.mcp.health` | `HealthComponent` ([health](health.md), HLT-9) |
  | `kubed.mcp.redis` | `Redis`, `RedisSettings` ([redis](redis.md)) |
  | `kubed.mcp.store` | unchanged |
  | `kubed.mcp.tasks` | `Docket`, `TasksComponent`, `heartbeat` |

  The `kubed.mcp` row holds 44 names, `set(SOURCES["kubed.mcp"]) | OWN["kubed.mcp"]` exactly.
- **FAC-7** (D6) becomes: "`kubed.mcp.skills` re-exports two FastMCP names: `Skill`, the snapshot
  a catalogue holds, and `SkillFileResource`, the row a skill's file is served as. Its other names
  are this package's own building blocks for the plugin layer ([skills](skills.md)). No other
  `fastmcp.skills` name is re-exported: FastMCP's providers and results stay behind them."
- **FAC-11:**
  - The eager list gains `RedisSettings` (alphabetical, after `Readiness`).
  - "Importing `kubed.mcp`, `kubed.mcp.telemetry`, `kubed.mcp.logs` or `kubed.mcp.components`"
    becomes "Importing `kubed.mcp`, `kubed.mcp.telemetry`, `kubed.mcp.logs`,
    `kubed.mcp.components` or `kubed.mcp.redis`".
  - The built-ins' module clause becomes "and the built-ins' module those, the config module,
    `kubed.mcp.components`, `kubed.mcp.telemetry`, `kubed.mcp.logs` and `kubed.mcp.redis`; it
    imports `kubed.mcp.health`, which loads anyio, only inside the function that builds the
    built-ins."
  - After the config module's sentence, insert: "`kubed.mcp.redis` imports only the standard
    library, pydantic and the config module."
  - The store's sentence: "the built-ins' module and `kubed.mcp.entrypoints`" becomes "the
    built-ins' module, `kubed.mcp.entrypoints` and `kubed.mcp.redis`".
- **FAC-12:** "`kubed.mcp.tasks` exports `TasksComponent`, `TasksSettings` and `heartbeat`"
  becomes "`kubed.mcp.tasks` exports `TasksComponent` and `heartbeat`"; "`kubed.mcp.bus` exports
  `Bus`, and `kubed.mcp.queue` exports `Inbox` *(proposed)* until built" becomes "`kubed.mcp.bus`
  exports `Bus`, `kubed.mcp.redis` exports `Redis` and `RedisSettings`, and `kubed.mcp.queue`
  exports `Inbox` *(proposed)* until built". The rest stays.
- **FAC-14**, whole, untagged: "The built-ins' settings are `ServerSettings`, `TelemetrySettings`,
  `DeliverySettings`, `LoggingSettings`, `RedisSettings` and `StoreSettings`, one per section
  (CMP-9), and `kubed.mcp` exports all six. The health built-in is a component with no section,
  `HealthComponent`, which `kubed.mcp.health` exports and `kubed.mcp` does not, as `TasksComponent`
  is `kubed.mcp.tasks`'s. `Redis` is `kubed.mcp.redis`'s ([redis](redis.md), RDS-5)."
- **FAC-15**, whole, untagged: "`ServerSettings` and `RedisSettings` are imported with the other
  built-ins' settings (FAC-11), so importing either loads no FastMCP or MCP SDK module. Importing
  `kubed.mcp.redis`, computing `RedisSettings.url` or building a `Redis` loads no FastMCP, MCP SDK,
  Redis, anyio or Starlette module; Redis's package is imported when a client is first asked for
  (RDS-5)."
- **CFG-1:** "Delivery's are [delivery](delivery.md)'s (DLV), and the store's are
  [store](store.md)'s (STO), and *(proposed)* Redis's are [redis](redis.md)'s (RDS)." becomes
  "Delivery's are [delivery](delivery.md)'s (DLV), the store's are [store](store.md)'s (STO), and
  Redis's are [redis](redis.md)'s (RDS)."
- **health.md**, so the rows read 8, 9, 10 down the page:
  - "## The built-ins' reports" with HLT-8 moves above "## The health built-in".
  - **HLT-8**, whole: "The built-ins report through the same members. The telemetry built-in's
    `health()` is `{"signals": ["profiles" | "otel", ...]}`, the signals that are on, `[]` with
    none, typed `TelemetryHealth` in the OpenAPI document. The store's report is HLT-10's. Server,
    delivery, logging, openapi, health and redis report nothing. *(proposed)* `TasksComponent`'s
    `health()` is `{"concurrency", "worker": "running" | "stopped"}`."
  - HLT-10 goes under a new heading after HLT-9, "## The store's report", its text unchanged.
- **app.md APP-16:** ", which replaces `serving.log_level`" goes; the row ends at "(LOG-2).".
- **logging.md:34:** "`level` replaces `serving.log_level`, keeping `LOG_LEVEL` and `--log-level`,
  read case-insensitively." becomes "`level` is read case-insensitively."
- **Specification.md**, the Facade row's text: "The names each of the eleven modules exports, the
  FastMCP and MCP SDK names among them the same objects, what importing them loads, and
  `request_values()`".
- **HTTP-Surface-Guide.md:75:** `serving:` becomes `server:`.

### The CHANGELOG, `[Unreleased]` only

`### Added` (lines 30-33) stays as it is, in its order. `### Changed` becomes these six lines, in
this order (renamed and moved, replaced, removed, the contract), each written exactly:

1. `- **BREAKING:** \`serving:\` is \`server:\`, and \`serving.transport\` is the top-level \`transport\` (still \`stdio\` by default): a server that restated it as \`http\` drops that, and its image sets \`TRANSPORT=http\`. \`ServingSettings\` is \`ServerSettings\`, and the hook key \`serving\` is \`server\`.` (today's line 40, unchanged)
2. `- **BREAKING:** \`store.url\` and \`STORE_URL\` are replaced by \`store.engine\` (\`STORE_ENGINE\`, \`memory\` or \`redis\`) and the \`redis\` section, and a leftover \`STORE_URL\` fails the boot; the \`rediss\` engine is gone, TLS is \`redis.ssl\`.`
3. `- **BREAKING:** the \`openapi\` section is \`server.openapi\` ...` (today's line 42, unchanged)
4. `- **BREAKING:** the \`tasks\` section (\`TasksSettings\`), its six \`TASKS_*\` variables and its \`--tasks-*\` flags are gone, and a leftover variable fails the boot: pass \`TasksComponent(concurrency=, check_interval=, execution_ttl=, encryption_key=)\`. Tasks always run on the store's engine, \`memory\` or \`redis\`, and Docket is named \`<prefix>-tasks\`.`
5. `- **BREAKING:** the \`health\` section ...` (today's line 43, unchanged)
6. `- **BREAKING:** \`Store(...)\` and \`Bus(...)\` take an \`Engine\`, not a URL. A distribution's \`stores.mcp.kubed.io\` engine is built by the container and gives \`client()\` and \`subscriber()\`, \`remote\` and \`where\`, in place of \`schemes\`, \`closes\` and \`open(url)\`.`

Today's line 41 is deleted (D3). There is no bus line (Task 3 ruled the bus's pools internal), no
line for this task's own work, and nothing below `[Unreleased]` changes; line 188's 0.x
`ServingSettings` is history.

### Checked against the code (`issue-147` after #163; the wiki at `625c711`)

1. **Already true, no work:** `kubed/mcp/__init__.py` imports `ServerSettings` and `RedisSettings`
   eagerly (`:24-43`) and its docstring says so (`:9-15`); no `ServingSettings`,
   `OpenAPISettings`, `HealthSettings` or `TasksSettings` is defined or exported anywhere in
   `kubed/`; `FACADES` (`test_facade.py:16-28`) holds the eleven modules and `OWN`/`SOURCES` match
   each `__all__`; the AST test pins `kubed.mcp.redis` to `._config` (`:306`); the no-FastMCP test
   already lists `kubed.mcp.redis` as loaded (`:247`); `test_health.py:347` and
   `test_openapi_builtin.py:227` check two removed names one way each. AGENTS.md lists hotline.
2. **`redis.py` imports** `asyncio`, `threading`, `urllib.parse`, pydantic and `._config` at module
   level, and `redis` only in `_import()` (`:129-135`) and under `TYPE_CHECKING`. `url` and
   `address` touch neither.
3. **The overflow paths.** `tasks._seconds` already short-circuits `value > 0` before
   `isfinite`, so `-10**400` gets the bound text today; `health._seconds` calls `isfinite` first, so
   `-10**400` raises `OverflowError` there and gets the bound text only because every failure
   shares it. The new order keeps it.
4. **The pinned texts:** `test_tasks.py:96` (`1e15`) and `:97-100` (`10**400`);
   `test_health.py:302-311` (`10**400`, both arguments). No spec row quotes them.
5. **The rename.** `test_store_builtin.py:381` checks that the store is built again and its value
   kept across a restart, nothing about closing (that is `:328`'s, on `Redis`). Its bus twin at
   `:556` asserts `first._closed`, so it keeps its name.
6. **`_Remote`'s docstring** (`test_bus.py:323`) has single backticks; `test_store.py:222`'s has
   none.
7. **The `(proposed)` tags left in the specs** are, after this task: `Specification.md:4` and
   `:49` (the rule itself), BND-1 to BND-14, `cli.md:50`, OAS-14, OAS-15, QUE-1 and QUE-4 to
   QUE-11, FAC-12's `Inbox` clause, and HLT-8's tasks clause. None is a row of this epic but QUE-11,
   which waits for the inbox.
8. **The old names in the wiki's pages** (`docs/*.md`, not the dated plans): only
   `HTTP-Surface-Guide.md:75`. In the specs: FAC-2, FAC-12, FAC-14, APP-16 and `logging.md:34`.

## Global Constraints

- **Git.** Every commit is signed (never `--no-gpg-sign`). Stage exact paths with `git add <path>`:
  never `git add -A`, `git add .` or `git commit -a`. Never force-push and never `git stash`.
- **Every task ends green:** `.venv/bin/python -m pytest -q -p no:cacheprovider` and
  `.venv/bin/ruff check .` from the repository root (CI runs `pytest` in `test.yml` and
  `ruff check --output-format=github .` in `lint.yml`). No `pyproject.toml` change, so no
  reinstall.
- **The redis legs are CI-only.** They skip unless `STORE_TEST_REDIS_URL` is set. Never report one
  as verified here. Nothing in this plan needs a Redis server.
- **Never loosen an assertion.** The overflow rows change their expected text to a different exact
  text; no row is removed.
- **No public name changes.** Error text and a `cast` only, so no rc3 and no downstream message.
- **No secret, hostname or personal name** in a file, test, commit or PR. Tests use made-up
  passwords and `localhost`.
- **The spec goes in the same PR.** In `docs/`, commit on the wiki branch `issue-155`, push with
  `git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-155`, then commit the
  `docs` pointer here. Never push the wiki's `issue-147` or `master`. Spec text is present tense,
  with no issue numbers and no names but Dr K.
- **The CHANGELOG:** only `[Unreleased]`, no version heading. This PR adds no entry of its own; if
  the PR check asks for one, the PR takes `no changelog`.

## Review Focus

1. **A huge negative number of seconds** (`-10**400`). A person expects the bound's message ("must
   be a finite number of seconds above 0"), not "too large". Task 2, the `-10**400` rows in both
   files.
2. **A finite float past timedelta's range** (`execution_ttl=1e15`). A person expects "too large",
   not "must be finite", since `1e15` is finite. Task 2, the `1e15` row.
3. **A config module importing only `kubed.mcp.redis`** to read `RedisSettings(...).url` at import
   time, for a CLI's `check`. A person expects no FastMCP, Redis client, anyio or Starlette loaded.
   Task 1, `test_importing_the_redis_module_loads_no_server_library`.
4. **A server that writes `from kubed.mcp import HealthComponent`.** A person expects the
   standard `ImportError` naming the name and the module, never a lazy load that succeeds. Task 1,
   the `HealthComponent` row of `test_the_removed_names_are_gone`.
5. **Someone copying the guide's `$schema` example into a 0.10 config file.** A person expects
   it to load; with `serving:` it fails as an unknown key. Task 5, the guide edit and its grep.

---

### Task 1: The facade's tests

**Delivers:** FAC-14 and FAC-15, pinned.

**Files:**
- Test: `tests/test_facade.py`

**Interfaces:**
- Consumes: `_run`, `_fresh`, `REPORT`, `importlib`, the existing `pytest` import; add `import re`.
- Produces: nothing code reads.

- [ ] **Step 1: Write the tests** the design names: `test_the_removed_names_are_gone` (five rows),
  `test_importing_the_redis_module_loads_no_server_library`, and the new parameter of
  `test_importing_kubed_mcp_imports_no_fastmcp`. The redis test's expected dict is the literal of
  the no-FastMCP test (`"loaded"`: `kubed.mcp._builtins`, `kubed.mcp._config`,
  `kubed.mcp.components`, `kubed.mcp.logs`, `kubed.mcp.redis`, `kubed.mcp.telemetry`;
  `"missing_from_dir": []`); lift it to a module constant `LIGHT` and use it in both.
- [ ] **Step 2: Run them.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_facade.py`
  Expected: all pass, since the code is already true. A failure is a finding, not a test to bend:
  stop and report which module loaded what.
- [ ] **Step 3: Run the suite and ruff.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`
  Expected: all pass, the redis legs skip, ruff prints `All checks passed!`.
- [ ] **Step 4: Commit.**

```bash
git add tests/test_facade.py
git commit -m "test(facade): the removed names are gone, and kubed.mcp.redis loads no server library"
```

---

### Task 2: An overflowing number of seconds says it is too large

**Delivers:** D4.

**Files:**
- Modify: `kubed/mcp/tasks.py` (`_seconds`, `:318-334`), `kubed/mcp/health.py` (`_seconds`,
  `:208-225`)
- Test: `tests/test_tasks.py` (`:76-113`), `tests/test_health.py` (`:262-317`)

**Interfaces:**
- Consumes: nothing new.
- Produces: the text `f"{name}= is too large, got {value!r}"`; the signatures of both helpers are
  unchanged.

- [ ] **Step 1: Rewrite and add the rows.**
  - `test_tasks.py`, in `test_a_bad_argument_is_a_value_error`, with a constant
    `_TOO_LARGE = "is too large, got"` beside `_NOT_ABOVE_0`:
    - `({"execution_ttl": 1e15}, f"execution_ttl= {_TOO_LARGE} 1000000000000000.0")`;
    - `({"check_interval": 10**400}, f"check_interval= {_TOO_LARGE} {10**400!r}")`;
    - new: `({"check_interval": -(10**400)}, f"check_interval= {_NOT_ABOVE_0} {-(10**400)!r}")`.
  - `test_health.py`, in `test_a_bad_value_is_a_value_error`:
    - `({"ready_timeout": 10**400}, f"ready_timeout= is too large, got {10**400!r}")`;
    - `({"ready_ttl": 10**400}, f"ready_ttl= is too large, got {10**400!r}")`;
    - new: `({"ready_timeout": -(10**400)}, f"ready_timeout= must be a finite number of seconds above 0, got {-(10**400)!r}")`;
    - new: `({"ready_ttl": -(10**400)}, f"ready_ttl= must be a finite number of seconds, 0 or more, got {-(10**400)!r}")`.
- [ ] **Step 2: Run them and see them fail.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_tasks.py tests/test_health.py -k "bad_argument or bad_value"`
  Expected: the four too-large rows fail on the old "finite" text; the `-(10**400)` rows pass
  already.
- [ ] **Step 3: Implement** both helpers in the design's order: bound by comparison, then the
  conversion whose `OverflowError` is the too-large message, `from None`.
- [ ] **Step 4: Run the files, then the suite and ruff.**
  Run: the Step 2 command without `-k`, then `.venv/bin/python -m pytest -q -p no:cacheprovider`
  and `.venv/bin/ruff check .`
  Expected: all pass, the redis legs skip, ruff prints `All checks passed!`.
- [ ] **Step 5: Commit.**

```bash
git add kubed/mcp/tasks.py kubed/mcp/health.py tests/test_tasks.py tests/test_health.py
git commit -m "fix(tasks,health): a number of seconds too large to hold says so"
```

---

### Task 3: `run()`'s typing and two test tidies

**Delivers:** no behaviour; `run()` reads true, and a test's name says what it checks.

**Files:**
- Modify: `kubed/mcp/app.py` (`:40`, `:1015`)
- Test: `tests/test_bus.py` (`:323`), `tests/test_store_builtin.py` (`:381`)

**Interfaces:**
- Consumes: `_Top` from `kubed/mcp/_config.py`.
- Produces: nothing.

- [ ] **Step 1: Make the three edits.**
  - `app.py`: import `_Top` from `._config`; `run()` passes `cast(_Top, self._config).transport`.
  - `test_bus.py:323`: `` `subscriber` `` becomes ``` ``subscriber`` ```; nothing else in the
    docstring changes.
  - `test_store_builtin.py:381`: rename to `test_the_store_is_built_again_after_a_restart`, its
    body and assertions as they are. `:556`'s bus test keeps its name (it asserts `_closed`).
- [ ] **Step 2: Run the touched files, then the suite and ruff.**
  Run: `.venv/bin/python -m pytest -q -p no:cacheprovider tests/test_app.py tests/test_components.py tests/test_logging.py tests/test_shutdown.py tests/test_bus.py tests/test_store_builtin.py`
  (the first four hold `run()`'s tests), then `.venv/bin/python -m pytest -q -p no:cacheprovider`
  and `.venv/bin/ruff check .`
  Expected: the same pass count as before the edits, the redis legs skip, ruff prints
  `All checks passed!`.
- [ ] **Step 3: Commit.**

```bash
git add kubed/mcp/app.py tests/test_bus.py tests/test_store_builtin.py
git commit -m "chore: run() reads transport off the composed config's type; a test says what it checks"
```

---

### Task 4: The CHANGELOG audit

**Delivers:** D3; `[Unreleased]` in the design's order.

**Files:**
- Modify: `CHANGELOG.md` (`### Changed`, `:37-43`)

**Interfaces:**
- Consumes: nothing. Produces: nothing code reads.

- [ ] **Step 1: Rewrite `### Changed`** as the design's six lines, in its order; delete line 41.
  `### Added` and everything from `## [0.9.0]` down stay byte for byte.
- [ ] **Step 2: Check it.**
  Run: `git diff CHANGELOG.md` and `grep -n "Bus" CHANGELOG.md`
  Expected: the diff touches only lines between `### Changed` and `## [0.9.0]`; under
  `[Unreleased]` the only `Bus` is the contract line's `Bus(...)`; no version heading is added;
  `STORE_URL` and `TASKS_` each appear in exactly one `[Unreleased]` line.
- [ ] **Step 3: Commit.**

```bash
git add CHANGELOG.md
git commit -m "docs(changelog): the config surface's breaking lines in order, leftover variables folded in"
```

---

### Task 5: The spec, the guide and the History headers

**Delivers:** FAC-1, FAC-2, FAC-7, FAC-11, FAC-12, FAC-14, FAC-15, CFG-1, HLT-8, APP-16, the
logging table's note, the guide, D5.

**Files:**
- Modify (wiki, `docs/`):
  - `superpowers/specs/facade.md`, `config.md`, `health.md`, `app.md`, `logging.md`,
    `Specification.md`
  - `HTTP-Surface-Guide.md`
  - `superpowers/plans/2026-12-03-config-surface-design.md`, `2026-12-03-config-surface.md`,
    `2026-12-03-config-surface-store.md`, `2026-12-03-config-surface-bus.md`,
    `2026-12-03-config-surface-tasks.md`, `2026-12-03-config-surface-server.md`,
    `2026-12-04-config-surface-openapi.md`, `2026-12-04-config-surface-health.md`, and this file

**Interfaces:**
- Consumes: Tasks 1 to 4 as built. Produces nothing code reads.

- [ ] **Step 1: The spec rows and the guide**, as the design writes them.
- [ ] **Step 2: The History headers (D5).** In each file, the sentence "Not built yet." (wrapped
  over two lines in `2026-12-03-config-surface.md`) becomes:
  - store "Built in PR #157.", bus "Built in PR #158.", tasks "Built in PR #159.", server "Built
    in PR #160.", openapi "Built in PR #162.", health "Built in PR #163.", this file "Built in PR
    #164.";
  - the design and the main plan "Built by PRs #156 to #164 on the epic's branch `issue-147`, which
    #161 merges to main.";
  - the main plan's header gains a last line: "> **Overtaken:** its \"Not buildable as written\" 2
    and 5: FAC-15 says the two settings import with the others (Task 8), and a leftover variable
    fails the boot (CFG-21, Tasks 5 to 7)."
- [ ] **Step 3: Check the text.** Run, from the repository root:
  - `grep -rn "(proposed)" docs/superpowers/specs`
  - `grep -rnE "\bserving[.:]|ServingSettings|OpenAPISettings|HealthSettings|TasksSettings" docs/*.md docs/superpowers/specs`
  - `grep -rnE "ServingSettings|OpenAPISettings|HealthSettings|TasksSettings|serving:" kubed tests README.md AGENTS.md CONTRIBUTING.md`
  - `grep -n "Not built" docs/superpowers/plans/2026-12-0*-config-surface*.md`

  Expected:
  - The first names only the rows of "Checked against the code" 7.
  - The second prints nothing.
  - The third hits only `test_health.py:333`, `:347`, `test_openapi_builtin.py:227` and
    `test_facade.py`'s removed-names rows.
  - The fourth prints nothing.
  - Then the suite and `ruff check .` again; no code changed.
- [ ] **Step 4: Commit.** In `docs/`, on the wiki branch `issue-155`:

```bash
git add superpowers/specs/facade.md superpowers/specs/config.md superpowers/specs/health.md superpowers/specs/app.md superpowers/specs/logging.md superpowers/specs/Specification.md HTTP-Surface-Guide.md superpowers/plans/2026-12-03-config-surface-design.md superpowers/plans/2026-12-03-config-surface.md superpowers/plans/2026-12-03-config-surface-store.md superpowers/plans/2026-12-03-config-surface-bus.md superpowers/plans/2026-12-03-config-surface-tasks.md superpowers/plans/2026-12-03-config-surface-server.md superpowers/plans/2026-12-04-config-surface-openapi.md superpowers/plans/2026-12-04-config-surface-health.md superpowers/plans/2026-12-04-config-surface-facade.md
git commit -m "spec: the facade as built, the epic's last tags, the guide's server key"
git push git@github.com:kubed-io/quick-mcp.wiki.git HEAD:refs/heads/issue-155
```

  Then, here: `git add docs` and `git commit -m "docs: the facade and the config surface's last spec rows"`.

**Verify:**
- The greps above, `.venv/bin/python -m pytest -q -p no:cacheprovider` and `.venv/bin/ruff check .`.
- The PR description says:
  - No public name changes, so no rc3; downstream needs nothing from this PR.
  - D5, D6 and D7 are this plan's decisions, Dr K's to overrule; D1 to D4 are the parent's.
  - The `(proposed)` tags left are QUE-11 and the inbox clauses, HLT-8's tasks clause, and rows
    outside the epic (BND-*, `cli.md:50`, OAS-14/15, QUE-*).
  - The redis legs are CI-only and were not run here.
