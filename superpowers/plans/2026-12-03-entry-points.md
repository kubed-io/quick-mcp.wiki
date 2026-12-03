# Entry points and the container's edges Implementation Plan

> **History.** Written for [the entry-points design](2026-12-03-entry-points-design.md). Part 1
> (DI-18, DI-19) is built in the store epic's first sub-issue, beside the store, because hotline
> adopts that release first. Part 2 (ENT-1 to ENT-12) is its own sub-issue in the foundations
> epic, and is planned in full when that sub-issue starts: below, it is the outline the plan will
> fill. Each row loses *(proposed)* in the task that makes it true.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `await mcp.resolve(T)` for the code a server runs outside an MCP call, and factories
whose return annotation is never evaluated. Then (part 2) entry-point groups that the container
builds from.

**Architecture:** `QuickMCP.resolve` in `kubed/mcp/app.py` calls `Container.resolve` inside a call
slot. Outside one, it first checks the key's recipe and refuses a transient or a session. Part 2
adds `kubed/mcp/entrypoints.py`, which imports no FastMCP.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pydantic, pytest, ruff.

**Spec:** [`container.md`](../specs/container.md) (DI-18, DI-19),
[`entrypoints.md`](../specs/entrypoints.md), and [the design](2026-12-03-entry-points-design.md).

## Global Constraints

- **No new dependencies.** No new public names but `QuickMCP.resolve` in part 1.
- **Errors name keys and lifetimes, never values.** Each uses the container's `name_of(key)`.
- **No private FastMCP state is read.**
- **Every task ends green:** `pytest` and `ruff check .` pass from the repository root, after
  `pip install -e .[test,tasks]`.
- **`docs/` is the wiki.** Commit there on the wiki branch named after the pull request's branch,
  push it, then commit the `docs` pointer here. Never push the wiki's `master`.
- **Spec wording:** present tense, no issue numbers, no names but Dr K. A row loses *(proposed)*
  only when every clause of it is true of the code.
- **CHANGELOG:** only `[Unreleased]`, one line per task under `### Added` or `### Fixed`.

## Review Focus

1. **A factory defined inside a function,** whose return type names a module that function
   imported (`def client() -> httpx.AsyncClient` under a local `import httpx`). A person expects
   the singleton to build. Pinned in Task 1 by `test_a_nested_factorys_return_type_is_never_read`.
2. **`mcp.resolve` of a transient in a route handler.** A person expects a `LookupError` naming the
   key and "transient", not a new object every request that lives until shutdown. Pinned in Task 2
   by `test_resolve_outside_a_call_refuses_a_transient`.

---

## Part 1: the container's edges (DI-18, DI-19)

### Task 1: A factory's return annotation is never read (DI-19)

**Files:**
- Modify: `kubed/mcp/container.py`: `_parameters`
- Test: `tests/test_app.py`

**Interfaces:**
- Produces: `_parameters(factory) -> list[inspect.Parameter]`, whose annotations are evaluated
  (when they are strings) in the globals of the function that defines the factory: the factory
  itself, `__init__` for a class, after `inspect.unwrap`. The return annotation is not evaluated.
  A parameter annotation that can't be evaluated still raises `NameError`, as today.

- [ ] **Step 1: Write the failing tests** in `tests/test_app.py`:

```python
async def test_a_nested_factorys_return_type_is_never_read():  # Review Focus 1
    mcp = QuickMCP("t", environ={})
    def register():
        import json as lazy  # a module only this function sees
        def build(config: Config) -> lazy.JSONDecoder:
            return lazy.JSONDecoder()
        mcp.singleton(json.JSONDecoder, build)
    register()
    @mcp.tool
    async def decode(d: Inject[json.JSONDecoder]) -> str:
        return type(d).__name__
    async with Client(mcp.server) as client:
        assert (await client.call_tool("decode", {})).data == "JSONDecoder"

async def test_a_string_parameter_annotation_still_resolves(): ...
    # a module-level factory under `from __future__ import annotations` style (a string
    # annotation naming a registered key) gets its dependency, as DI-3 says

def test_a_parameter_annotation_that_names_nothing_is_a_name_error(): ...
    # def build(x: "Missing") -> None — resolving its key raises NameError naming 'Missing'
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_app.py -v -k "return_type or string_parameter or names_nothing"`
Expected: `test_a_nested_factorys_return_type_is_never_read` fails with
`NameError: name 'lazy' is not defined`. The other two pass already: they pin what doesn't
change.

- [ ] **Step 3: Implement** `_parameters` as under Interfaces. Use `inspect.signature(factory)`
  without `eval_str`, then evaluate each `str` parameter annotation with `eval(annotation,
  globals_of_factory)`. Keep a builtin with no signature taking nothing.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from DI-19.
  - Under `[Unreleased]` `### Fixed`: `- **Container:** a factory's return annotation is never evaluated, so a factory defined inside a function may name a type imported there.`

- [ ] **Step 6: Commit** (wiki first, then here): `fix(container): evaluate a factory's parameter annotations only`

---

### Task 2: `mcp.resolve(T)` (DI-18)

**Files:**
- Modify: `kubed/mcp/app.py`: `QuickMCP.resolve`
- Modify: `kubed/mcp/container.py`: `Container.lifetime_of(key) -> str | None`, or the equivalent
  check inside `resolve`, used by `QuickMCP.resolve`
- Test: `tests/test_app.py`

**Interfaces:**
- Produces: `async def resolve(self, key: type[T]) -> T` on `QuickMCP`, with a docstring that says
  it is for the edges (a route handler, a component's `start`, a worker's entry point), and that
  tools and factories take `Inject[T]`.
  - Inside a call slot (`_CALL` holds this container), it returns `await
    self._container.resolve(key)`.
  - Outside one, an override, a provided value or a config section resolves, and so does a
    singleton.
  - A transient or a session outside a call is `LookupError(f"{name_of(key)} is a {lifetime}:
    mcp.resolve() outside a call resolves only what lives until shutdown")`.
  - A key with no recipe is the container's own `LookupError`.

- [ ] **Step 1: Write the failing tests** in `tests/test_app.py`:

```python
async def test_resolve_in_a_route_returns_the_singleton():
    # mcp.singleton(Counter); a custom_route handler returns id(await mcp.resolve(Counter));
    # a tool returns id of Inject[Counter]; over one streamable-HTTP app (httpx ASGITransport,
    # as the existing route tests do): the two ids are equal

async def test_resolve_outside_a_call_refuses_a_transient():  # Review Focus 2
    mcp = QuickMCP("t", environ={})
    mcp.transient(Counter)
    with pytest.raises(LookupError, match=r"Counter is a transient: mcp.resolve\(\) outside a call"):
        await mcp.resolve(Counter)

async def test_resolve_outside_a_call_refuses_a_session(): ...  # "is a session"
async def test_resolve_returns_an_override_and_a_section(): ...  # override(T, v) -> v; the loaded ServingSettings
async def test_resolve_inside_a_tool_shares_the_calls_transient(): ...
    # a tool takes Inject[Counter] (transient) and also awaits mcp.resolve(Counter): the same object
async def test_resolve_of_an_unknown_key_names_it(): ...  # LookupError "is not registered with this QuickMCP"
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_app.py -v -k resolve`
Expected: FAIL with `AttributeError: 'QuickMCP' object has no attribute 'resolve'`.

- [ ] **Step 3: Implement** `resolve` as under Interfaces.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from DI-18. container.md's intro names `resolve`.
  - app.md's list of what `QuickMCP` adds names `resolve`, if it lists methods.
  - Under `[Unreleased]` `### Added`: `- **Container:** await mcp.resolve(T) hands a route handler, a component's start or a worker the server's singletons.`

- [ ] **Step 6: Commit** (wiki first, then here): `feat(container): mcp.resolve(T) for code outside an MCP call`

---

## Part 2: entry-point groups (ENT-1 to ENT-12), outline

Planned in full when its sub-issue starts. The tasks, in order:
1. `Group`: `names`, `get`, `discover` and `for_url`, with the checks and errors (ENT-2 to ENT-5).
   Fake distributions in tests come from a `tmp_path` `.dist-info` on `sys.path`, so the real
   `importlib.metadata` path is exercised.
2. `union` (ENT-6) and `add` (ENT-7, ENT-8).
3. `Implementations[Base]` and `mcp.add_group` (ENT-9, ENT-10), including DI-9's check against
   the group's lifetime.
4. kubed-mcp's own groups (ENT-11): `stores.mcp.kubed.io` registered in `pyproject.toml`;
   `loaders.mcp.kubed.io` and `inboxes.mcp.kubed.io` read beside `add_loader` and
   `add_inbox_backend`; STO-2's error lists the installed schemes. ENT-12's limits are tests that
   nothing else changes.

## Self-review

- Every DI-18 and DI-19 clause has a test in part 1.
- Review Focus items are pinned.
- No task depends on part 2.
