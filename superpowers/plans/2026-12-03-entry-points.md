# Entry points and the container's edges Implementation Plan

> **History.** Written for [the entry-points design](2026-12-03-entry-points-design.md). Shipped in
> 0.9.0: part 1 (DI-18, DI-19) by the store epic's first sub-issue (#110), part 2 (ENT-1 to ENT-12)
> by #124 (PR #144). The rows live in [entry points](../specs/entrypoints.md) and
> [container](../specs/container.md).
> Since then: `serving` is `server`, `store.url` is `store.engine` beside the `redis` section, and
> the `tasks`, `openapi` and `health` sections are code arguments or `server.openapi` (0.10.0,
> CFG-21). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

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

- **No new dependencies.** No new public names but `QuickMCP.resolve` in part 1; part 2 adds
  `kubed.mcp.entrypoints` (`Group`, `Implementations`) and `QuickMCP.add_group`.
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

6. **A URL with a password in an entry-point error** (Part 2). A person expects the error to name
   the group, the scheme and the installed names, and never the URL. Pinned in Task 3's
   predecessor, Task 1, by `test_a_url_error_never_carries_the_url`.
7. **A singleton that takes a transient group's `Implementations`** (Part 2). A person expects a
   `TypeError` naming both keys and both lifetimes, not an instance that outlives its call.
   Pinned in Task 3 by `test_a_singleton_cannot_take_a_transient_groups_implementations`.

---

## Part 1: the container's edges (DI-18, DI-19): built by #110

**Built.** Both rows are untagged in `container.md`, and `QuickMCP.resolve` is in
`kubed/mcp/app.py`. The commits, from `git log --oneline -- kubed/mcp/app.py kubed/mcp/container.py`:
- `b54fb85` fix(container): evaluate a factory's parameter annotations only (Task 1, DI-19);
- `3f82184` feat(container): mcp.resolve(T) for code outside an MCP call (Task 2, DI-18);
- hardening beside them: `6be1978` (a wrapper loop is an error, and a class reads the method its
  signature does) and `33745d4` (its test fails instead of hanging).

The tasks below are kept as the record of what was built. Do not rebuild them.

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

## Part 2: entry-point groups (ENT-1 to ENT-12)

Builds ENT-1 to ENT-12, in five tasks, each reviewable alone and each ending green. The new
module `kubed/mcp/entrypoints.py` imports no FastMCP and nothing from the app: it takes
`importlib.metadata`, `typing`, pydantic (for `union` only, imported there) and
`kubed.mcp.container`.

### The design this settles

The rows say what a caller sees. These are the calls below them, each from the code as it is.

1. **A group reads metadata once and imports on demand.** `Group.__init__` stores its arguments
   and nothing else (ENT-2). The first of `names`, `get`, `discover`, `for_url`, `union` or `add`
   reads `importlib.metadata.entry_points(group=name)` into `_points: dict[str, EntryPoint]`, and
   a duplicate or a `required` empty group is raised from that read (ENT-3, ENT-5). `_loaded` keeps
   each checked implementation, and `_added` the additions (ENT-7), which win over `_points`.
2. **Checks run in one place.** `Group._check(name, obj, source)` is the one function that applies
   `base` and `name_attr`, used by `get` for an installed entry and by `add` for an added one, so
   ENT-7's "checked as an installed one is" is one code path. `source` is the distribution's name,
   or `"added in a test"`, and goes into the message.
3. **Messages never carry a config value.** Every error is built by `Group._fail(kind, name,
   source, detail)`: the group, the name, the source, `detail`, then `installed: a, b` (or `none`).
   `for_url` passes only the URL's scheme, never the URL, which can hold a password.
4. **`Implementations` is a plain generic class, and its container key is the subscripted
   alias.** `Implementations[Backend]` is a `typing._GenericAlias`: hashable, equal for equal
   arguments, so the container's `register`, `knows` and `lookup` (a `functools.cache` keyed by
   the key) take it as they take a class, and `_key_of` leaves it alone since its origin is not
   `Annotated`. One thing in the container does not: `name_of` reads `__qualname__`, which an alias
   forwards to `Implementations`, so a DI-9 error would say `Implementations` for every group. Task
   3 makes `name_of` use `repr` for an alias.
5. **`load` registers the class on first ask.** `Implementations.load(name)` takes the class from
   `group.get(name)`; if the container has no recipe, value or override for it
   (`Container.knows`), it registers `Recipe(cls, lifetime)`; then `await container.resolve(cls)`.
   So an `mcp.override(cls, fake)` (ENT-8, DI-11) and an explicit `mcp.singleton(cls, factory)`
   both win, and DI-3 builds the rest by annotation. Nothing wraps `__init__` (ENT-1).
6. **`add_group` registers a singleton or a transient recipe for the alias** whose factory is
   `lambda: Implementations(group, self._container)`. DI-9 then applies to anything that takes
   `Implementations[Base]`, with no new check.
7. **Groups are fixed when serving starts**, by the flag `QuickMCP._serving` (set by
   `_serving_starts`, which `run()`, `http_app()` and the lifespan call). The same flag guards
   `mcp.auth`.
8. **Entry-point targets in `pyproject.toml`.** `[project.entry-points."stores.mcp.kubed.io"]`
   names the three engines. The built-in engines are not special-cased by `Group`: they are the
   same entries a third-party distribution writes.

### Test support

Create `tests/entrypoint_dists.py`, used by Tasks 1 to 5. A fake distribution is a real
`.dist-info` directory in `tmp_path` put on `sys.path`, so `importlib.metadata` reads it as it
reads any install:

```python
"""Fake installed distributions for entry-point tests."""

from __future__ import annotations

import importlib
import sys
import textwrap
import uuid
from pathlib import Path


def dist(root: Path, name: str, group: str, points: dict[str, str], **modules: str) -> str:
    """Writes ``<name>-1.0.dist-info`` and the modules it names into ``root``.

    ``points`` maps an entry's name to ``"module:attr"``; ``modules`` maps a module name to
    its source. Returns a prefix that makes each module's name unique to this call, so no
    test sees another's import (sys.modules keeps imports for the process).
    """
    tag = uuid.uuid4().hex[:8]
    info = root / f"{name.replace('-', '_')}-1.0.dist-info"
    info.mkdir(exist_ok=True)
    (info / "METADATA").write_text(f"Metadata-Version: 2.1\nName: {name}\nVersion: 1.0\n")
    lines = [f"[{group}]"] + [f"{k} = {v.replace('@', f'm{tag}_')}" for k, v in points.items()]
    existing = info / "entry_points.txt"
    prior = existing.read_text() if existing.exists() else ""
    existing.write_text(prior + "\n".join(lines) + "\n")
    for module, source in modules.items():
        (root / f"m{tag}_{module}.py").write_text(textwrap.dedent(source))
    return f"m{tag}_"


def installed(monkeypatch, root: Path) -> None:
    """Puts ``root`` on sys.path, as a pip install would."""
    monkeypatch.syspath_prepend(str(root))
    importlib.invalidate_caches()
```

In a test, `"@mod:Cls"` in `points` is written as `m<tag>_mod:Cls`, so a point names the module the
same call writes. 

### Task 1: `Group`: names, get, discover, for_url (ENT-2 to ENT-5)

**Spec rows:** ENT-2, ENT-3, ENT-4, ENT-5. Each loses *(proposed)* when the task is green,
except the clauses for `union` (ENT-6) and `add` (ENT-7) that these rows mention, which stay
*(proposed)* in their own rows. ENT-2's `lifetime` and `required` clauses are built here too.

**Files:**
- Create: `kubed/mcp/entrypoints.py`
- Create: `tests/entrypoint_dists.py` (above)
- Create: `tests/test_entrypoints.py` (`pytestmark = pytest.mark.unit`)

**Interfaces:**
- Produces, in `kubed/mcp/entrypoints.py`, with `__all__ = ["Group", "Implementations"]` (the
  second arrives in Task 3):
  - `class Group`:
    - `__init__(self, name: str, *, base: type | None = None, name_attr: str | None = None,
      scheme_attr: str | None = None, lifetime: str = "singleton", required: bool = False)`.
      A `lifetime` that is not `"singleton"` or `"transient"` is a `ValueError` (see the
      questions). It reads nothing and imports nothing.
    - `names -> tuple[str, ...]`: sorted, installed and added (a property, as ENT-3 says
      "`group.names`").
    - `get(name: str) -> Any`, `discover() -> dict[str, Any]`, `for_url(url: str) -> Any`.
    - `_read() -> dict[str, EntryPoint]`, `_check(name, obj, source) -> Any`,
      `_fail(kind, name, source, detail) -> NoReturn`.

- [ ] **Step 1: Write the failing tests** in `tests/test_entrypoints.py`:

```python
import sys

import pytest

from kubed.mcp.entrypoints import Group

from .entrypoint_dists import dist, installed

GROUP = "backends.demo.kubed.io"


class Backend:
    kind = ""


def test_constructing_a_group_reads_and_imports_nothing(tmp_path, monkeypatch):  # ENT-2
    prefix = dist(tmp_path, "demo-x", GROUP, {"echo": "@echo:Echo"}, echo="raise SystemExit\n")
    installed(monkeypatch, tmp_path)
    Group(GROUP, base=Backend)
    assert not any(m.startswith(prefix) for m in sys.modules)


def test_names_are_sorted_and_import_nothing(tmp_path, monkeypatch):  # ENT-3
    prefix = dist(tmp_path, "demo-x", GROUP, {"zed": "@m:Z", "alpha": "@m:A"}, m="raise SystemExit\n")
    installed(monkeypatch, tmp_path)
    assert Group(GROUP).names == ("alpha", "zed")
    assert not any(m.startswith(prefix) for m in sys.modules)


def test_the_metadata_is_read_once_per_group(tmp_path, monkeypatch):  # ENT-3
    dist(tmp_path, "demo-x", GROUP, {"a": "@m:A"}, m="class A: ...\n")
    installed(monkeypatch, tmp_path)
    group = Group(GROUP)
    assert group.names == ("a",)
    dist(tmp_path, "demo-y", GROUP, {"b": "@n:B"}, n="class B: ...\n")
    installed(monkeypatch, tmp_path)
    assert group.names == ("a",)  # a new Group would see b


def test_get_imports_one_and_returns_the_class(tmp_path, monkeypatch):  # ENT-4
    # two entries, two modules; get("a") imports only a's module; the same object twice


def test_discover_maps_every_name_in_name_order(tmp_path, monkeypatch):  # ENT-4


def test_for_url_takes_the_scheme_as_the_name(tmp_path, monkeypatch):  # ENT-4
    # entry "redis"; group.for_url("redis://h:1/0") is its class; "REDIS://" too


def test_for_url_reads_scheme_attr_for_a_scheme_a_name_cannot_spell(tmp_path, monkeypatch):
    # class Git: schemes = ("git+https", "git+ssh"); entry "git";
    # Group(GROUP, scheme_attr="schemes").for_url("git+ssh://x/y") is Git


def test_an_unknown_name_is_a_lookup_error_naming_group_and_installed(tmp_path, monkeypatch):  # ENT-5
    with pytest.raises(LookupError) as e:
        group.get("nope")
    assert GROUP in str(e.value) and "'nope'" in str(e.value) and "alpha, zed" in str(e.value)


def test_a_url_error_never_carries_the_url(tmp_path, monkeypatch):  # ENT-5, Review Focus 1
    with pytest.raises(LookupError) as e:
        group.for_url("amqp://user:hunter2@host/")
    assert "hunter2" not in str(e.value) and "amqp" in str(e.value)


def test_a_failing_import_is_an_import_error_with_its_cause(tmp_path, monkeypatch):  # ENT-5
    # module body: raise RuntimeError("boom"); the error names group, entry and "demo-x"
    assert isinstance(e.value.__cause__, RuntimeError)


def test_a_missing_attribute_is_an_import_error(tmp_path, monkeypatch):  # entry names @m:Gone


def test_an_implementation_that_is_not_a_subclass_of_base_is_a_type_error(tmp_path, monkeypatch):


def test_name_attr_must_equal_the_entrys_name(tmp_path, monkeypatch):
    # class Echo(Backend): kind = "other"; entry "echo"; Group(..., name_attr="kind").get("echo")
    # is a TypeError naming 'kind', 'other' and "echo"


def test_two_distributions_registering_one_name_is_a_type_error_naming_both(tmp_path, monkeypatch):
    dist(tmp_path, "demo-x", GROUP, {"echo": "@m:E"}, m="class E: ...\n")
    dist(tmp_path, "demo-y", GROUP, {"echo": "@n:E"}, n="class E: ...\n")
    installed(monkeypatch, tmp_path)
    with pytest.raises(TypeError, match=r"demo-x.*demo-y|demo-y.*demo-x"):
        Group(GROUP).names


def test_a_group_with_no_base_takes_any_callable(tmp_path, monkeypatch):  # ENT-2: a function


def test_required_and_empty_says_to_install_the_distribution(tmp_path):  # ENT-2
    with pytest.raises(RuntimeError, match=r"pip install -e \."):
        Group("none.demo.kubed.io", required=True).names


def test_an_empty_group_that_is_not_required_has_no_names():
    assert Group("none.demo.kubed.io").names == ()


def test_a_bad_lifetime_is_refused():
    with pytest.raises(ValueError, match="singleton.*transient"):
        Group(GROUP, lifetime="session")
```

- [ ] **Step 2: Run them to see them fail**

Run: `.venv/bin/python -m pytest tests/test_entrypoints.py -v`
Expected: FAIL with `ModuleNotFoundError: No module named 'kubed.mcp.entrypoints'`.

- [ ] **Step 3: Implement** `kubed/mcp/entrypoints.py`:

```python
"""Entry-point groups: interfaces that installed distributions implement.

A distribution names an implementation in a ``pyproject.toml`` entry-point group, and a
server picks one by name, from a URL's scheme or a config entry's ``kind``. ``Group``
reads the metadata and imports on demand; the container builds what it returns. This
module imports no FastMCP.
"""

from __future__ import annotations

from importlib import metadata
from typing import Any, NoReturn

_LIFETIMES = ("singleton", "transient")


class Group:
    def __init__(self, name, *, base=None, name_attr=None, scheme_attr=None,
                 lifetime="singleton", required=False) -> None:
        if lifetime not in _LIFETIMES:
            raise ValueError(f"lifetime is 'singleton' or 'transient', not {lifetime!r}")
        self.name, self.base = name, base
        self.name_attr, self.scheme_attr = name_attr, scheme_attr
        self.lifetime, self.required = lifetime, required
        self._points: dict[str, metadata.EntryPoint] | None = None
        self._added: dict[str, Any] = {}
        self._loaded: dict[str, Any] = {}

    def _read(self) -> dict[str, metadata.EntryPoint]:
        if self._points is None:
            points: dict[str, metadata.EntryPoint] = {}
            for point in metadata.entry_points(group=self.name):
                if point.name in points:
                    self._fail(TypeError, point.name, _dist(point), "...also registered by "
                               f"{_dist(points[point.name])}")
                points[point.name] = point
            self._points = points
            if self.required and not points:
                raise RuntimeError(f"{self.name}: no implementations are installed; "
                                   "install this server's distribution (pip install -e . in a checkout)")
        return self._points
```

  `_dist(point)` is `point.dist.name if point.dist else "an unknown distribution"`.
  - `names`: `tuple(sorted({*self._read(), *self._added}))`.
  - `get(name)`: an addition first (already checked); else `self._loaded[name]`; else
    `point = self._read().get(name)`, `None` raises `LookupError` through `_fail`; `point.load()`
    inside `try/except Exception as error` (a `# noqa: BLE001`, the cause kept) raises `ImportError`
    through `_fail(..., from error)`; the loaded object goes through `_check` and is kept.
  - `_check(name, obj, source)`: with `base`, `isinstance(obj, type) and issubclass(obj, base)`
    else `TypeError`; with `name_attr`, `getattr(obj, name_attr, None) == name` else `TypeError`
    saying what the attribute is.
  - `discover()`: `{name: self.get(name) for name in self.names}`.
  - `for_url(url)`: `scheme = url.partition("://")[0].lower() if "://" in url else ""`. A name
    that is `scheme` returns `get(scheme)`. Else, with `scheme_attr`, the first implementation of
    `discover()` whose `getattr(cls, scheme_attr, ())` holds it. Else `LookupError` through
    `_fail` with `scheme` and no URL.
  - `_fail` builds `f"{group}: {name!r} {detail} (registered by {source}); installed: {names}"`,
    where `names` comes from `_points` and `_added` directly, so that a failure inside `_read`
    can't recurse.

- [ ] **Step 4: Run** `.venv/bin/python -m pytest -q` and `.venv/bin/ruff check .`.
  Expected: all pass.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from ENT-2 to ENT-5.
  - Under `[Unreleased]` `### Added`: `- **Entry points:** kubed.mcp.entrypoints.Group finds the implementations of an interface in a pyproject entry-point group, by name or URL scheme, and fails naming the group, the name and the distribution.`

- [ ] **Step 6: Commit** (wiki first, then here): `feat(entrypoints): Group finds and checks an interface's implementations`

---

### Task 2: `union` and `add` (ENT-6, ENT-7, ENT-8)

**Spec rows:** ENT-6, ENT-7, ENT-8.

**Files:**
- Modify: `kubed/mcp/entrypoints.py`: `Group.union`, `Group.add`, `Addition`
- Test: `tests/test_entrypoints.py`

**Interfaces:**
- Consumes: Task 1's `_read`, `_check`, `_fail`, `get`, `discover`.
- Produces:
  - `Group.union(attr: str, *, discriminator: str) -> Any`: the models `getattr(impl, attr)` of
    `discover().values()`, in name order. One model is returned as is. Several are
    `Annotated[Union[models], pydantic.Field(discriminator=discriminator)]`. Each model's
    `discriminator` field must be a `Literal` of exactly its implementation's name, else
    `TypeError` naming the model (through `_fail`). The result is kept in `_unions[(attr,
    discriminator)]`, so it is fixed when first taken (ENT-7's last two sentences).
  - `Group.add(name, implementation, *, replace=False) -> Addition`: `_check`s as an
    installed one is; a name in `names` and not `replace` is a `ValueError`; keeps it in `_added`
    (and drops `_loaded[name]`).
  - `class Addition`: `remove()`, `__enter__` (returns itself), `__exit__` (calls `remove`). It
    restores what the addition shadowed: a replaced addition, else nothing, so the installed
    entry reads again.

- [ ] **Step 1: Write the failing tests:**

```python
from typing import Literal

from pydantic import BaseModel, TypeAdapter


class EchoConfig(BaseModel):
    kind: Literal["echo"]
    text: str = ""

class ShoutConfig(BaseModel):
    kind: Literal["shout"]

def test_union_of_two_is_discriminated_on_the_field(tmp_path, monkeypatch):  # ENT-6
    # entries echo -> Echo(config = EchoConfig), shout -> Shout(config = ShoutConfig)
    adapter = TypeAdapter(group.union("config", discriminator="kind"))
    assert isinstance(adapter.validate_python({"kind": "shout"}), ShoutConfig)
    with pytest.raises(ValueError, match="kind"):
        adapter.validate_python({"kind": "other"})

def test_union_of_one_is_that_model_alone(tmp_path, monkeypatch):
    assert group.union("config", discriminator="kind") is EchoConfig

def test_a_model_that_does_not_narrow_the_discriminator_is_a_type_error(tmp_path, monkeypatch):
    # model with `kind: str`: TypeError naming the model

def test_a_model_whose_literal_is_another_name_is_a_type_error(tmp_path, monkeypatch):

def test_union_imports_every_implementation(tmp_path, monkeypatch):  # ENT-6: both modules are in sys.modules

def test_the_union_is_fixed_when_taken(tmp_path, monkeypatch):  # ENT-7
    first = group.union("config", discriminator="kind")
    group.add("late", Late)   # Late.config = LateConfig
    assert group.union("config", discriminator="kind") is first
    assert "late" in group.names

def test_add_shows_in_names_get_and_discover():
    group = Group(GROUP, base=Backend)
    with group.add("fake", Fake):
        assert group.names == ("fake",) and group.get("fake") is Fake
        assert group.discover() == {"fake": Fake}
    assert group.names == ()

def test_add_is_checked_as_an_installed_one_is():  # base, name_attr: TypeError naming the group and 'fake'

def test_add_refuses_a_name_that_is_installed_or_added(tmp_path, monkeypatch):
    with pytest.raises(ValueError, match="echo"):
        group.add("echo", Fake)

def test_replace_shadows_the_installed_one_and_remove_restores_it(tmp_path, monkeypatch):
    handle = group.add("echo", Fake, replace=True)
    assert group.get("echo") is Fake
    handle.remove()
    assert group.get("echo").__name__ == "Echo"

def test_remove_twice_is_harmless():

def test_replacing_one_in_a_container_is_the_containers_override():  # ENT-8
    # mcp.override(Echo, fake): the Task 3 test, once Implementations exists; here only
    # that Group.add is not needed for it (the pin lives in Task 3)
```

- [ ] **Step 2: Run them to see them fail**

Run: `.venv/bin/python -m pytest tests/test_entrypoints.py -v -k "union or add or replace or remove"`
Expected: FAIL with `AttributeError: 'Group' object has no attribute 'union'`.

- [ ] **Step 3: Implement.** `union` reads each model's `model_fields[discriminator].annotation`
  and checks `typing.get_origin(a) is Literal and typing.get_args(a) == (name,)`; a model without
  `model_fields` or without the field is the same `TypeError`. Import `pydantic` inside `union`,
  so a group that never asks for one imports no pydantic. `add` is `_check`, the shadow rule,
  then `self._added[name] = implementation`, `self._loaded.pop(name, None)`, and
  `Addition(self, name, previous)`.

- [ ] **Step 4: Run** `.venv/bin/python -m pytest -q` and `.venv/bin/ruff check .`.
  Expected: all pass.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from ENT-6 and ENT-7. ENT-8 keeps its tag until Task 3 pins it.
  - Under `[Unreleased]` `### Added`: `- **Entry points:** Group.union types a config field by its implementations' models, and Group.add adds, replaces and removes an implementation in a test.`

- [ ] **Step 6: Commit** (wiki first, then here): `feat(entrypoints): union for a config field and add for tests`

---

### Task 3: `Implementations[Base]` and `mcp.add_group` (ENT-1, ENT-8 to ENT-10)

**Spec rows:** ENT-1, ENT-8, ENT-9, ENT-10.

**Files:**
- Modify: `kubed/mcp/entrypoints.py`: `Implementations`
- Modify: `kubed/mcp/container.py`: `name_of` for an alias
- Modify: `kubed/mcp/app.py`: `QuickMCP.add_group`, `self._groups: dict[type, Group]`
- Test: `tests/test_entrypoints.py`, `tests/test_app.py` (the `name_of` pin)

**Interfaces:**
- Consumes: `Group.get`, `Group.names`, `Group.base`, `Group.lifetime`; `Container.register`,
  `Container.knows`, `Container.resolve`, `Recipe`, `SINGLETON`, `TRANSIENT`.
- Produces:
  - `class Implementations(Generic[B])`: `__init__(self, group: Group, container: Container)`;
    `names -> tuple[str, ...]`; `async load(self, name: str) -> B`.
    `load` is `cls = self._group.get(name)`; if `not container.knows(cls)`, `container.register(cls,
    Recipe(cls, SINGLETON if lifetime == "singleton" else TRANSIENT))`; `return await
    container.resolve(cls)`.
  - `QuickMCP.add_group(self, group: Group) -> None`: `TypeError` for no `base`; `RuntimeError`
    once `self._serving`; `ValueError` naming both groups for a `base` already added; else
    `self._container.register(Implementations[group.base], Recipe(factory, lifetime))` with
    `factory = lambda: Implementations(group, self._container)`.
  - `name_of(key)`: `repr(key)` when `typing.get_origin(key)` is not None, so a DI-9 error names
    `kubed.mcp.entrypoints.Implementations[...Backend]`.

- [ ] **Step 1: Write the failing tests.** In `tests/test_entrypoints.py`, with `mcp =
  QuickMCP("t", environ={})`, `Client(mcp.server)` as `tests/test_app.py` does:

```python
class Backend:
    kind = ""

async def test_a_tool_takes_implementations_and_loads_by_name(tmp_path, monkeypatch):  # ENT-9, ENT-10
    # entry "echo" -> Echo(Backend), kind = "echo"; Echo.__init__(self, config: Config)
    mcp.add_group(Group(GROUP, base=Backend, name_attr="kind"))

    @mcp.tool
    async def run(kind: str, backends: Inject[Implementations[Backend]]) -> str:
        return type(await backends.load(kind)).__name__

    async with Client(mcp.server) as client:
        assert (await client.call_tool("run", {"kind": "echo"})).data == "Echo"

async def test_an_implementation_is_built_by_annotation_with_nothing_wrapped(...):  # ENT-1
    # Echo.__init__(self, store: Store): load("echo").store is the container's Store;
    # Echo.__init__ is the function the class defined (no __wrapped__)

async def test_a_singleton_group_builds_once_and_keeps_it():  # ENT-10
    assert await backends.load("echo") is await backends.load("echo")

async def test_a_transient_group_builds_once_per_call():  # DI-8
    # two loads in one call: one object; a second call: another object

async def test_load_answers_only_the_groups_names():  # ENT-10, ENT-5
    # load("Counter") where Counter is registered in the container but not the group: LookupError

async def test_names_are_the_groups_names():

async def test_a_singleton_cannot_take_a_transient_groups_implementations():  # ENT-10, DI-9
    mcp.add_group(Group(GROUP, base=Backend, lifetime="transient"))
    mcp.singleton(Service)   # Service.__init__(self, backends: Implementations[Backend])
    with pytest.raises(TypeError, match=r"Service is a singleton and cannot depend on .*Implementations.*transient"):
        await mcp.resolve(Service)

async def test_override_replaces_one_implementation():  # ENT-8
    mcp.override(Echo, fake)
    assert await backends.load("echo") is fake

async def test_an_explicit_recipe_for_the_class_wins():  # mcp.singleton(Echo, lambda: Echo(config=x))

def test_add_group_without_a_base_is_a_type_error():  # ENT-9
def test_add_group_twice_for_one_base_is_a_value_error():  # names both groups
async def test_add_group_after_serving_starts_is_a_runtime_error():  # ENT-9
    # mcp.server.http_app() sets _serving; add_group raises RuntimeError, as mcp.auth does
async def test_mcp_resolve_of_implementations_is_a_singleton_outside_a_call():  # DI-18: a route handler can load
```

  In `tests/test_app.py`: `test_a_name_of_a_subscripted_key_names_its_argument` (`name_of(list[int])`
  is `"list[int]"`, as `repr` gives).

- [ ] **Step 2: Run them to see them fail**

Run: `.venv/bin/python -m pytest tests/test_entrypoints.py -v -k "implementations or add_group or load"`
Expected: FAIL with `ImportError: cannot import name 'Implementations'`.

- [ ] **Step 3: Implement** as under Interfaces. In `add_group`, put the `base is None` and
  `_serving` checks first, the duplicate-base check next, and keep `self._groups[group.base] =
  group` after `register`. Import `Implementations` and `Recipe` at the top of `app.py`; both
  modules import no FastMCP, so `app.py`'s import cost does not change.

- [ ] **Step 4: Run** `.venv/bin/python -m pytest -q` and `.venv/bin/ruff check .`.
  Expected: all pass.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from ENT-1 and ENT-8 to ENT-10. Add `add_group` to app.md's list of
    what `QuickMCP` adds, and `Implementations` to container.md's neighbours, if each lists its
    members.
  - Under `[Unreleased]` `### Added`: `- **Entry points:** mcp.add_group(group) injects Implementations[Base], whose load(name) builds an implementation through the container.`

- [ ] **Step 6: Commit** (wiki first, then here): `feat(entrypoints): Implementations[Base] and mcp.add_group`

---

### Task 4: The store's engines are the group `stores.mcp.kubed.io` (ENT-11, first half)

**Spec rows:** ENT-11 (the store), STO-2's last paragraph (the error that lists the installed
schemes). The row keeps *(proposed)* until Task 5.

**Files:**
- Modify: `pyproject.toml`: `[project.entry-points."stores.mcp.kubed.io"]`
- Modify: `kubed/mcp/store.py`: the engines, `STORES = Group(...)`
- Modify: `kubed/mcp/_builtins.py`: `_scheme`
- Test: `tests/test_store.py`, `tests/test_store_builtin.py`, `tests/test_entrypoints.py`

**Interfaces:**
- Consumes: `Group.names`, `Group.get`, `Group.for_url`, `Group.add`.
- Produces:
  - In `pyproject.toml`: `memory = "kubed.mcp.store:MemoryEngine"`, `redis =
    "kubed.mcp.store:RedisEngine"`, `rediss = "kubed.mcp.store:RedisEngine"`.
  - In `store.py`: `class Engine` (the `base`), `MemoryEngine` and `RedisEngine`, and `STORES =
    Group("stores.mcp.kubed.io", base=Engine, required=True)`. Each engine is today's `_engine`
    branch moved: `MemoryEngine.open(url)` is the shared burner-redis of the loop, with
    `_engines` beside it; `RedisEngine.open(url)` is `redis.asyncio.Redis.from_url(url)`, and
    `closes = True`. `Store.__init__` and `__aenter__` ask `STORES.for_url(url)` for the engine
    in place of `_scheme(url) == "memory"`.
  - `_scheme(url)` in `_builtins.py`: a scheme not in `STORES.names` is a `ValueError` `unknown
    scheme '<scheme>'; use <names joined by ' or ', each as name://>`, so with the three built
    in it is the text today's tests match. `_builtins` imports `STORES` from `store.py` lazily,
    inside `_scheme`, since `store.py` imports `_builtins`.

  The engine's interface is a question (below): this sketch is the smallest move of today's code,
  and is not a design the spec states.

- [ ] **Step 1: Write the failing tests.**

```python
def test_the_three_builtin_schemes_are_the_groups_names():  # ENT-11
    assert STORES.names == ("memory", "redis", "rediss")

def test_the_builtin_entries_are_in_the_distributions_metadata():  # pyproject is the source
    from importlib import metadata
    points = metadata.entry_points(group="stores.mcp.kubed.io")
    assert {p.name for p in points} == {"memory", "redis", "rediss"}
    assert {p.dist.name for p in points} == {"kubed-mcp"}

def test_an_unknown_scheme_lists_the_installed_schemes():  # STO-2, ENT-11
    with pytest.raises(ValueError, match=r"unknown scheme 'amqp'; use memory://, redis:// or rediss://"):
        StoreSettings(url="amqp://x")

async def test_a_distribution_adds_a_scheme(tmp_path, monkeypatch):
    # a fake dist registers "memcache" -> an Engine subclass in stores.mcp.kubed.io; a new Group
    # for the same name takes the scheme; Store("memcache://x", prefix="p") opens on it
    # (STORES is module-level and read once, so the test builds Store with a fresh group
    # through monkeypatch.setattr(store, "STORES", Group(...)))

async def test_a_server_that_never_opens_a_store_imports_no_engine():  # ENT-3
    # after StoreSettings(url="redis://x") no `redis` module is newly imported: names read metadata only

async def test_the_existing_store_suite_is_unchanged():  # tests/test_store.py, test_bus.py, test_store_builtin.py
```

  The two existing tests that match `use memory:// or redis://` (`tests/test_store.py:149`,
  `tests/test_bus.py:303`) change their regex to the new text: that is a change of the message the
  spec rows now say, STO-2's last paragraph, and it is edited in the same commit.

- [ ] **Step 2: Run them to see them fail**

Run: `.venv/bin/python -m pytest tests/test_store.py tests/test_entrypoints.py -v -k "scheme or STORES or builtin"`
Expected: FAIL with `ImportError: cannot import name 'STORES'`.

- [ ] **Step 3: Implement** as under Interfaces. Entry points are read from installed metadata, so
  `.venv`'s editable install must be refreshed after editing `pyproject.toml`:
  `.venv/bin/pip install -e .[test,tasks]` (the worktree's `kubed_mcp.egg-info` has no
  `entry_points.txt` today). CI does it as test.yml does.

- [ ] **Step 4: Run** `.venv/bin/python -m pytest -q` and `.venv/bin/ruff check .`.
  Expected: all pass.

- [ ] **Step 5: Spec and changelog.**
  - STO-2's last paragraph now says `unknown scheme '<scheme>'; use <the installed schemes>`,
    and says a distribution adds a scheme through the group.
  - Under `[Unreleased]` `### Added`: `- **Store:** the store's engines are the entry-point group stores.mcp.kubed.io (memory, redis, rediss), so an installed distribution adds a scheme.`

- [ ] **Step 6: Commit** (wiki first, then here): `feat(store): the engines are the group stores.mcp.kubed.io`

---

### Task 5: Plugin loaders, and ENT-12's limits (ENT-11, ENT-12)

**Spec rows:** ENT-11 (loaders, and the whole row), ENT-12.

**Files:**
- Modify: `pyproject.toml`: `[project.entry-points."loaders.mcp.kubed.io"]`
- Modify: `kubed/mcp/plugins.py`: `LOADERS = Group(...)`, `Plugins._loader_for`
- Test: `tests/test_plugins.py`, `tests/test_entrypoints.py`

**Interfaces:**
- Consumes: `Group.for_url`, `Group.scheme_attr`; `PluginLoader.schemes` (`tuple[str, ...]`).
- Produces:
  - `pyproject.toml`: `file = "kubed.mcp.plugins:LocalLoader"`.
  - `LOADERS = Group("loaders.mcp.kubed.io", scheme_attr="schemes")` in `plugins.py`.
    `PluginLoader` is a `runtime_checkable` `Protocol` with a data member (`schemes`), which
    `issubclass` refuses, so the group takes no `base` (a question).
  - `Plugins._loader_for(address)`: `self._loaders.get(scheme)` first, so `add_loader` (PLUG-9) and
    PLUG-61's replacement keep their meaning; on a miss, `LOADERS.for_url(address)` and a new
    instance of the class it returns, kept in `self._loaders` for every scheme it lists. An
    address with no scheme is a `file` address, as today. A scheme nobody answers is still
    PLUG-9's error, `no loader for <scheme>:// addresses: register one with mcp.add_loader()`,
    now with `or install a distribution that registers one in loaders.mcp.kubed.io` appended
    and the installed names listed (the wording is the orchestrator's, below).
  - `LocalLoader` stays registered at `__init__` (`self.add_loader(LocalLoader())`), so
    `file` is answered with no group read: a server that never serves a non-file address reads
    no metadata (ENT-3's spirit).

- [ ] **Step 1: Write the failing tests.**

```python
def test_a_distribution_adds_a_loader_for_its_scheme(tmp_path, monkeypatch):  # ENT-11
    # fake dist: entry "git" -> class GitLoader: schemes = ("git+https",); materialise(a) -> a folder
    # a plugin_set added at "git+https://x/y" is read from the folder it returned

def test_add_loader_still_wins_over_an_installed_one():  # PLUG-9
def test_a_second_add_loader_for_an_installed_scheme_is_still_a_value_error():
def test_the_unknown_scheme_error_lists_the_installed_loaders():  # extends tests/test_plugins.py:272
def test_file_needs_no_group_read():
    # monkeypatch.setattr(plugins.LOADERS, "_read", boom); an add_plugin(path) works

def test_installing_a_distribution_adds_no_component_tool_or_route(tmp_path, monkeypatch):  # ENT-12
    # a fake dist in every kubed.mcp group-looking name ("components.mcp.kubed.io",
    # "tools.mcp.kubed.io"): the server's tools, routes and components are unchanged

def test_kubed_mcp_defines_no_filesystem_interface_and_no_exporter_group():  # ENT-12
    # no entry-point group of this distribution is named *filesystems* or *exporters*:
    # {p.group for p in metadata.distribution("kubed-mcp").entry_points} ==
    #     {"stores.mcp.kubed.io", "loaders.mcp.kubed.io", "console_scripts"-if-any}
```

- [ ] **Step 2: Run them to see them fail**

Run: `.venv/bin/python -m pytest tests/test_plugins.py tests/test_entrypoints.py -v -k "loader or ENT or installing"`
Expected: FAIL with `no loader for git+https:// addresses`.

- [ ] **Step 3: Implement** as under Interfaces. Refresh the editable install as in Task 4.

- [ ] **Step 4: Run** `.venv/bin/python -m pytest -q` and `.venv/bin/ruff check .`.
  Expected: all pass.

- [ ] **Step 5: Spec and changelog.**
  - Drop *(proposed)* from ENT-11 and ENT-12. The inbox clause of ENT-11 stays *(proposed)*
    until the inbox exists (a question: the code has no `Inbox` and no `add_inbox_backend`), so
    ENT-11 is split into two rows, or its inbox sentence moved to queue.md's QUE-7.
  - PLUG-9 names the group as the second way a loader is registered.
  - Under `[Unreleased]` `### Added`: `- **Plugins:** loaders are the entry-point group loaders.mcp.kubed.io beside mcp.add_loader, so an installed distribution adds an address scheme.`

- [ ] **Step 6: Commit** (wiki first, then here): `feat(plugins): loaders are the group loaders.mcp.kubed.io`

---

## Questions for the orchestrator

Spec and code disagree, or the spec is silent. Each is a call the plan does not make.

1. **The inbox does not exist.** ENT-11 and the issue name `inboxes.mcp.kubed.io` beside
   `mcp.add_inbox_backend` (QUE-7). `kubed/mcp` has no `queue.py`, no `Inbox` and no
   `add_inbox_backend`, and QUE-7 itself is *(proposed)* with "details settle when its first
   caller is built". Task 5 leaves the inbox out. Options: drop it from #124 and move that
   sentence to QUE-7; or build the group with no engines.
2. **The store has no engine interface to register.** ENT-11 says kubed-mcp registers `memory`,
   `redis` and `rediss` in `stores.mcp.kubed.io`, but today the engines are `store._engine(url)`
   and `_scheme(url)`: no class, no registry. Task 4 sketches `Engine`, `MemoryEngine` and
   `RedisEngine` as the smallest move of the existing branches, and `Bus` (`bus.py`) uses the same
   URL, so it needs the engine too. Is that the interface, or does the spec want a registry of
   something else, such as a factory callable?
3. **STO-2's message against ENT-11's.** STO-2 says the failure reads `unknown scheme
   '<scheme>'; use memory:// or redis://`, and two tests match that text. ENT-11 says it lists the
   installed schemes. The plan changes the text to list `memory://, redis:// or rediss://`, and the
   two tests. Confirm, or keep the fixed text.
4. **`required=True` for the store.** A checkout that is not reinstalled has no entry points
   (`kubed_mcp.egg-info` has no `entry_points.txt` here), and a `required` store group would make
   every `StoreSettings` fail validation until `pip install -e .` is run. Should the store group
   be `required`? If yes, the config's load error is the "install the server's distribution"
   one, for every server.
5. **`PluginLoader` is a Protocol with a data member**, which `issubclass` refuses, so
   `loaders.mcp.kubed.io` has no `base` and `scheme_attr="schemes"`. Is a loader group with no
   `base` right, or should there be a loader base class?
6. **Exception classes the rows leave open:** `required` and empty (the plan raises
   `RuntimeError`), a bad `lifetime` (`ValueError`; ENT-2 allows only two), and `add` of a name
   that is installed or added without `replace` (`ValueError`, as ENT-9's duplicate base). Also
   whether a name added with `replace=True` is restored by `remove()` to the installed entry (the
   plan) or to a previous addition first.
7. **When a duplicate is raised.** ENT-5 says two distributions registering one name is a
   `TypeError`, but ENT-3 says `names` reads metadata only. The plan raises it from the first read
   of a group (`names` included). The alternative is only `get` of that name.
8. **`for_url` and `scheme_attr`** imports every implementation to read the attribute, and a
   broken unrelated one fails the lookup (ENT-5, no skipping). The plan tries the entry name
   first and scans only when that misses. Is the scan acceptable, or should `scheme_attr` be read
   from entry-point metadata?
9. **`union` of an empty group** and `union` for a group with no `name_attr`: ENT-6 says one model
   is that model alone, and is silent on none. The plan returns nothing special: it is a
   `TypeError` saying the group has no implementations. Confirm.
10. **"Once per process" (ENT-4)** is kept per `Group`, with Python's `sys.modules` making a
    second `Group`'s import free. Is a process-wide cache of loaded implementations wanted?
11. **`Implementations` of a group with a session lifetime** is not offered: ENT-2 says
    `"singleton"` or `"transient"` only. Confirmed as written.
12. **Part 1's wording.** Spec text for DI-19 says "in the globals of the module that defines the
    factory" and the code reads the globals of the function that defines it, `__init__` for a
    class, after unwrapping (`container._globals_of`). Identical for every case but a factory
    defined in one module and imported into another, where the function's module is the one used.
    No change needed here; noted because `Implementations` builds classes of other distributions.

## Self-review

- Part 1 has a test for every DI-18 and DI-19 clause, and is built.
- Every ENT row is built by one task: ENT-2 to ENT-5 by 1, ENT-6 to ENT-8 by 2 (ENT-8 pinned in
  3), ENT-1 and ENT-9 and ENT-10 by 3, ENT-11 by 4 and 5, ENT-12 by 5. ENT-11's inbox sentence
  waits on question 1.
- Review Focus items 6 and 7 are pinned by the tests named there.
- No task depends on a later one: Task 3 needs 1 and 2, Tasks 4 and 5 need 3 only for
  `Implementations`, which neither uses, so they may run beside it.

## Orchestrator rulings (12-03)

The spec wins wherever it speaks. These settle what it leaves open. Dr K can override 2 and 4.

1. **Inbox:** drop it from #124. ENT-11's inbox sentence moves to QUE-7, which stays *(proposed)*;
   the inbox's own issue (#113) builds its group.
2. **Engine interface:** Task 4's `Engine`, `MemoryEngine` and `RedisEngine` are the interface,
   each with a `schemes` attribute for `scheme_attr`. `Bus` takes its engine the same way.
3. **Message:** follow ENT-11. The error lists the installed schemes. STO-2's row and the two
   tests change with it.
4. **`required=True` for the store group.** Built-ins register the same way as everything else,
   so a stale editable install fails with ENT's "install the server's distribution" error rather
   than falling back. CI and every pip install have the entry points.
5. **A loader group with no `base`** is right while `PluginLoader` is a Protocol.
6. **Exceptions as the plan has them:** `RuntimeError`, `ValueError` and `ValueError`.
   `remove()` restores the installed entry.
7. **Duplicates** are raised on the first read of the group, `names` included.
8. **Entry name first,** scanning only on a miss.
9. As the plan says.
10. Per `Group`.
11. Confirmed.
12. No change.
