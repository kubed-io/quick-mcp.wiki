# Config loader: `load_config()`, and `QuickMCP(loaded=)` built from what it loaded: plan

> **History.** Shipped in 0.5.0. Written 2026-11-26 for Dr K. It is the plan of record for #64, built in #68 on
> `issue-64`, which merges into `main`. It adds [config](../specs/config.md) CFG-18, and edits
> CFG-11, [app](../specs/app.md) APP-2 and APP-3, [components](../specs/components.md) CMP-2 and
> [facade](../specs/facade.md) FAC-11. It builds on [the config sources plan](2026-11-26-config-sources.md)
> and the epic's [config design](2026-11-25-config-design.md), and replaces neither. Built in #68.
> Since then: `serving` is `server`, `store.url` is `store.engine` beside the `redis` section, and
> the `tasks`, `openapi` and `health` sections are code arguments or `server.openapi` (0.10.0,
> CFG-21). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

**Goal:** a server loads its config before it builds `QuickMCP`, reads what it needs for FastMCP's
constructor options (`lifespan=`, `cache_ttl=`), and builds the server from that one load, with the
same values and sources as loading inside `QuickMCP`.

**Architecture:** `load_config()` lives in the FastMCP-free `kubed/mcp/_config.py`. It checks
`components=` and calls `_load` exactly as `QuickMCP` does today, then wraps the private `_Loaded`
and the components in a public `LoadedConfig`. `QuickMCP` gets every config the same way. Without
`loaded=` it calls `load_config()` itself. With `loaded=` it uses the given one as it is. So there
is one composition path, and the two paths can't drift.

**Tech Stack:** Python 3.11–3.14, pydantic 2, FastMCP, pytest, ruff.

**Spec:** #64's notes, approved by Dr K on 2026-11-26, with his ruling that `loaded=` refuses
`sections=` and `components=` too. There is no separate spec file. The design below is that spec,
checked against the code on `issue-64`, and Task 3 writes the rows.

## The design this settles

Dr K's rulings, not to reopen:
- `load_config(*, sections=(), components=(), argv=None, environ=None, config=None, hooks=None)` is
  exported from `kubed.mcp`;
- `QuickMCP(name, loaded=…)` uses what it's given and never reads a source again;
- with `loaded=`, each of `sections=`, `components=`, `hooks=`, `config=`, `argv=` and `environ=` is
  a `TypeError`. Each is declared once, in `load_config(...)`.

Where the spec left a detail open, the choice made here is marked **(settled here)**.

1. **`load_config`**, in `kubed/mcp/_config.py`, keyword-only, with the signature above. Its types
   are `QuickMCP`'s today: `sections: Iterable[type[BaseModel]]`, `components: Iterable[Component]`,
   `argv: Sequence[str] | None`, `environ: Mapping[str, str] | None`,
   `config: Mapping[str, Any] | BaseModel | Iterable[BaseModel] | None`,
   `hooks: Mapping[str, Callable[[Config], BaseModel]] | None`. It returns `LoadedConfig`.
   - Its body is the two lines that open `QuickMCP.__init__` today:
     - `checked = _components(components)`;
     - `_load([[c.section for c in checked if c.section is not None], sections], config, argv=argv,
       environ=environ, hooks=hooks)`.
   - So it composes the built-ins as `QuickMCP` does, and raises what `QuickMCP` raises for the
     same arguments, with the same texts.
   - It logs nothing (CFG-11 holds). The boot line is built and kept, and the server logs it.
   - Inside the function, the parameter `config` shadows the module's `config` decorator. The body
     doesn't need the decorator, so the public name stays as Dr K wrote it **(settled here)**.
2. **`LoadedConfig`**, in `kubed/mcp/_config.py`. It is a plain class with
   `__slots__ = ("_loaded", "_components")`, not a NamedTuple, so nothing private can be unpacked or
   indexed **(settled here)**.
   - `__init__(self, loaded: _Loaded, components: tuple[Component, ...])`. Only `load_config` calls
     it, and the docstring says so.
   - `config -> Config` and `sources -> Mapping[str, Source]` are read-only properties, returning
     `_loaded.config` and `_loaded.sources` (already a `MappingProxyType`).
   - `provided`, the boot line and the components stay private, for `QuickMCP`.
   - The sections aren't kept apart from the config: the composition is already in
     `_loaded.config` and `_loaded.provided`, and nothing reads them again. The components are kept,
     because `QuickMCP` registers and starts them **(settled here)**.
   - **A `LoadedConfig` builds one server** (Dr K's ruling on the plan). Two servers built from one
     would share its component instances, and start and stop each twice. So `QuickMCP(loaded=...)`
     claims it, and a second `QuickMCP(loaded=same)` is a `TypeError`. Task 2 adds the claim: a
     third slot, `_built`, and `_claim()`, which raises
     `TypeError("loaded= builds one server, and this one already built a server: call load_config() again for another")`
     **(the text settled here)**. The docstring says so.
3. **`_components` and `_what` move** from `kubed/mcp/app.py` to `kubed/mcp/components.py`,
   unchanged. `_config.py` imports `Component` and `_components` from `.components` at module level.
   `components.py` imports nothing from the package at runtime, so there is no cycle. `app.py`
   imports `_what` from `.components`.
4. **`QuickMCP`**:
   - The signature becomes `QuickMCP(name, *, loaded: LoadedConfig | None = None, sections:
     Iterable[type[BaseModel]] | None = None, components: Iterable[Component] | None = None,
     hooks=None, config=None, argv=None, environ=None, header_prefix=None, **fastmcp_options)`.
   - `sections` and `components` default to `None` in place of `()`, so "given" means "not `None`"
     for all six, as it already does for the other four **(settled here)**. It only widens the
     signature: every call that works today works the same.
   - The order of the checks:
     1. A `loaded` that is given and isn't a `LoadedConfig` is
        `TypeError(f"loaded= takes what load_config() returns, got {_what(loaded)}")`.
     2. With `loaded` given, the six are checked in the order sections, components, hooks, config,
        argv, environ. If any is not `None`, it is the `TypeError`
        `loaded= is already loaded: pass sections=, argv= to load_config(), not with loaded=`, naming
        each one given, `", "`-joined, each with its `=` **(settled here)**. An empty value given
        (`sections=[]`, `hooks={}`, `environ={}`) counts as given.
     3. `loaded._claim()` runs immediately before the first component registers, once
        `header_prefix` and FastMCP's options have passed too: a `LoadedConfig` that already built
        a server is the one-server `TypeError` (design item 2). A call refused for any argument
        leaves the load unbuilt. Once registration starts it stays claimed, as its components may
        be attached to the half-built server **(settled in the build: the review found that a claim
        before `header_prefix` used up the load on a refused call)**.
     4. Without `loaded`, `loaded = load_config(sections=() if sections is None else sections,
        components=() if components is None else components, hooks=…, config=…, argv=…,
        environ=…)`.
   - The rest of `__init__` is as today. It reads `loaded._loaded` where it reads `_Loaded` now, and
     `loaded._components` where it reads the checked components. The built-in components are still
     made per server, by `_builtin_components(name)`, since the telemetry one takes the server's
     name.
   - `header_prefix` and every FastMCP option go with `loaded=` as they do without it.
5. **Exports.** `LoadedConfig` and `load_config` join the eager names in `kubed/mcp/__init__.py`,
   its `__all__` and its docstring's list. `from kubed.mcp import load_config;
   load_config(environ={})` imports no FastMCP (FAC-11).
6. **Release:** `release:minor`, with one changelog line under `[Unreleased]`, `### Added`. Nothing
   is breaking. mcp-kb#103 builds on the release that ships this. selenium-flow needs no change.

## Global Constraints

- `from __future__ import annotations` at the top of every module. `kubed/` gets no `__init__.py`.
- At module level, `kubed/mcp/_config.py` imports only pydantic, PyYAML, the standard library and
  `kubed.mcp.components`, and never FastMCP. `kubed/mcp/components.py` stays at pydantic and the
  standard library.
- New public names: `load_config` and `LoadedConfig` in `kubed.mcp`, both eager, and `QuickMCP`'s
  `loaded=`. `QuickMCP`'s `sections` and `components` default to `None`. No other public name
  changes.
- **Tests:** no network, `tmp_path` for files, and fixtures at module level. Every test that loads a
  config passes `environ=` or `config=`, and never reads the process's env.
- **Checks**, as CI (`lint.yml`, `test.yml`) and this repository's rules run them:
  - `ruff check .`;
  - `ruff format --check .`;
  - `pytest`, after `pip install -e .[test,tasks]`.
- Wiki edits stay in the `docs/` checkout. The job commits them on the wiki branch `issue-64` and
  moves the pointer here. No git runs inside `docs/`, and the wiki's `master` is never pushed. Spec
  text is in the present tense, with no issue numbers and no names but Dr K's.
- `.github/` is not touched.

## Review Focus

1. **An empty argument beside `loaded=`.** `QuickMCP("t", loaded=l, sections=[])`, `hooks={}` or
   `environ={}` must be the `TypeError`, not quietly accepted because it holds nothing (Task 2,
   `test_loaded_takes_no_other_config_argument`).
2. **A source that changes between the load and the build.** If the config file is deleted or the
   `environ` mapping changes after `load_config`, the server keeps what was loaded. Nothing is read
   or composed again (Task 2, `test_a_server_built_from_a_load_reads_no_source_again`).
3. **A bad config fails at `load_config`, in `QuickMCP`'s words.** A bad env var, a class in
   `components=`, or `config=` with `argv=` raises from `load_config` with the exact exception
   `QuickMCP` raises for the same arguments (Task 1, `test_load_config_refuses_what_quick_mcp_refuses`).
4. **FastMCP's options beside `loaded=`**, which are kb's reason for all of this. `instructions=` and
   `lifespan=` reach FastMCP, and the server's lifespan runs inside the components (Task 2,
   `test_fastmcp_options_go_through_beside_loaded`).
5. **One load, one server.** A second `QuickMCP(loaded=same)` is the one-server `TypeError`, and
   the component registered once. A call refused for its arguments doesn't claim the load (Task 2,
   `test_a_load_builds_one_server`).

---

### Task 1: `load_config()` and `LoadedConfig`

**Files:**
- Modify: `kubed/mcp/components.py`: gains `_components` and `_what`, moved verbatim from
  `kubed/mcp/app.py:155-174`. The module docstring says a server passes its components to
  `QuickMCP(components=...)` or `load_config(components=...)`.
- Modify: `kubed/mcp/app.py`: `_components` and `_what` go. It imports `_components` from
  `.components` for now, and Task 2 removes that use.
- Modify: `kubed/mcp/_config.py`: imports `Component` and `_components` from `.components`, and
  adds `LoadedConfig` and `load_config` after `_load` (around line 1744).
- Modify: `kubed/mcp/__init__.py`: the import, `__all__` and the docstring's eager list gain
  `LoadedConfig` and `load_config`.
- Modify: `tests/test_facade.py`:
  - `OWN["kubed.mcp"]` gains `"LoadedConfig"` and `"load_config"`;
  - `test_importing_kubed_mcp_imports_no_fastmcp` gains the case
    `"from kubed.mcp import LoadedConfig, load_config\nassert isinstance(load_config(environ={}), LoadedConfig)"`,
    with the same expected `loaded` list;
  - in `test_the_config_modules_import_only_pydantic_and_the_standard_library`, the
    `kubed.mcp._config` row's `allowed` becomes `{"components"}`.
- Test: `tests/test_load_config.py` (new, `pytestmark = pytest.mark.unit`), section `# -- the loader`.

**Interfaces:**
- Consumes: `_load(sources, values, *, argv, environ, hooks) -> _Loaded` and `_Loaded(config,
  provided, sources, boot_line)`, both unchanged.
- Produces, in `kubed/mcp/_config.py`, exported from `kubed.mcp`:
  - `class LoadedConfig`: `__init__(self, loaded: _Loaded, components: tuple[Component, ...])`,
    `config -> Config`, `sources -> Mapping[str, Source]`, private `_loaded` and `_components`;
  - `load_config(*, sections: Iterable[type[BaseModel]] = (), components: Iterable[Component] = (),
    argv: Sequence[str] | None = None, environ: Mapping[str, str] | None = None, config: Mapping[str,
    Any] | BaseModel | Iterable[BaseModel] | None = None, hooks: Mapping[str, Callable[[Config],
    BaseModel]] | None = None) -> LoadedConfig`.
- Produces, in `kubed/mcp/components.py`: `_components(components: Iterable[Component]) ->
  tuple[Component, ...]` and `_what(value: object) -> str`.

- [ ] **Step 1: Write the failing tests**

Module-level fixtures, which Task 2 reuses:
- `Root`: `@config()`, a `Config` with `name: str = Field("kb", env="KB_NAME")` and
  `title: str = "t"`;
- `Store`: `@config("store")`, a `Config` with
  `url: str = Field("mem://", env="STORE_URL", arg="--store-url")`;
- `Keeper(Component)`: `section = Store`. Its `__init__` sets `self.registered: list = []`, and
  `register(self, mcp, section)` appends `(mcp, section)`;
- `to_one(c)`: a hook returning `ServingSettings(port=1)`.

```python
# -- the loader

def test_load_config_gives_the_config_and_its_sources() -> None:
    loaded = load_config(sections=[Root], components=[Keeper()],
                         environ={"KB_NAME": "env"}, argv=["--store-url", "s://"])
    assert (loaded.config.name, loaded.config.store.url) == ("env", "s://")
    assert loaded.sources["name"] == Source("env", "KB_NAME")
    assert loaded.sources["store.url"] == Source("arg", "--store-url")
    assert loaded.sources["serving.port"] == Source("default")


def test_load_config_takes_hooks_and_values_in_code() -> None:
    assert load_config(hooks={"serving": to_one}, environ={}).sources["serving.port"] == Source("hook")
    assert load_config(sections=[Root], config={"name": "c"}).sources["name"] == Source("code")


def test_load_config_logs_nothing(caplog) -> None:
    with caplog.at_level(logging.DEBUG):
        load_config(environ={"PORT": "9000"})
    assert not [r for r in caplog.records if r.name.startswith("kubed.mcp")]


@pytest.mark.parametrize(
    "kwargs",
    [
        dict(components=[Keeper], environ={}),
        dict(components=Keeper(), environ={}),
        dict(config={}, argv=[]),
        dict(environ={"PORT": "x"}),
        dict(hooks={"nope": to_one}, environ={}),
    ],
)
def test_load_config_refuses_what_quick_mcp_refuses(kwargs) -> None:
    with pytest.raises((TypeError, ValueError)) as by_server:
        QuickMCP("t", **kwargs)
    with pytest.raises(type(by_server.value)) as by_loader:
        load_config(**kwargs)
    assert str(by_loader.value) == str(by_server.value)


def test_a_loaded_config_is_read_only() -> None:
    loaded = load_config(sections=[Root], environ={})
    with pytest.raises(AttributeError):
        loaded.config = None
    with pytest.raises(AttributeError):
        loaded.extra = 1
    with pytest.raises(TypeError):
        loaded.sources["name"] = Source("code")
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_load_config.py tests/test_facade.py -v`
Expected: `tests/test_load_config.py` fails to collect with `ImportError: cannot import name
'load_config'`. The facade tests FAIL on `__all__`, and on the new import case.

- [ ] **Step 3: Implement**

As design items 1, 2, 3 and 5 say. `load_config`'s docstring says:
- that it loads as `QuickMCP(...)` does with the same arguments, and raises what that raises;
- that it logs nothing and imports no FastMCP;
- that its result goes to `QuickMCP(name, loaded=...)`, which reads nothing again.

`LoadedConfig`'s docstring says it is made by `load_config()`, never directly, and is passed to
`QuickMCP(name, loaded=...)`. Task 2 adds that it builds one server, with the check.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_load_config.py tests/test_facade.py tests/test_components.py -v`
Expected: PASS, `test_components_takes_component_instances` included.

- [ ] **Step 5: Checks and commit**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add kubed/mcp/_config.py kubed/mcp/components.py kubed/mcp/app.py kubed/mcp/__init__.py tests/test_load_config.py tests/test_facade.py
git commit -m "feat(config): load_config() loads a server's config without QuickMCP"
```

### Task 2: `QuickMCP(loaded=)`

**Files:**
- Modify: `kubed/mcp/app.py`: `QuickMCP.__init__` (lines 239–286) and the class docstring
  (202–237). It drops its `_components` import and imports `LoadedConfig` and `load_config` from
  `._config`, and `_what` from `.components`.
- Modify: `kubed/mcp/_config.py`: `LoadedConfig` gains the `_built` slot, set `False` in
  `__init__`, and `_claim()` (design item 2). Its docstring says it builds one server.
- Test: `tests/test_load_config.py`, section `# -- a server from a load`.

**Interfaces:**
- Consumes: Task 1's `LoadedConfig` (`_loaded: _Loaded`, `_components: tuple[Component, ...]`),
  `load_config(...)` and `_what`.
- Produces: `QuickMCP.__init__(self, name: str, *, loaded: LoadedConfig | None = None, sections:
  Iterable[type[BaseModel]] | None = None, components: Iterable[Component] | None = None, hooks:
  Mapping[str, Callable[[Config], BaseModel]] | None = None, config: Mapping[str, Any] | BaseModel |
  Iterable[BaseModel] | None = None, argv: Sequence[str] | None = None, environ: Mapping[str, str] |
  None = None, header_prefix: str | None = None, **fastmcp_options: Any)`.

- [ ] **Step 1: Write the failing tests**

A helper in the file. It makes fresh components each call, so the two paths don't share a `Keeper`:

```python
def every_source(f):
    return dict(sections=[Root], components=[Keeper()], argv=["--store-url", "s://"],
                environ={"CONFIG_FILE": str(f), "KB_NAME": "env"}, hooks={"serving": to_one})
```

```python
# -- a server from a load

def lines(caplog):
    return [r.getMessage() for r in caplog.records if r.name == "kubed.mcp.config"]


async def test_a_load_passed_in_is_the_load_quick_mcp_does(tmp_path, caplog) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("title: from-file\n")
    with caplog.at_level(logging.INFO, logger="kubed.mcp.config"):
        inside = QuickMCP("t", **every_source(f))
        outside = QuickMCP("t", loaded=load_config(**every_source(f)))
        assert lines(caplog) == []  # nothing at load or construction
        for mcp in (inside, outside):
            async with Client(mcp.server):
                pass
    assert outside.config.model_dump() == inside.config.model_dump()
    assert dict(outside.config_sources) == dict(inside.config_sources)
    assert [outside.config_sources[p] for p in ("title", "name", "store.url", "serving.port", "delivery.via")] == [
        Source("file", str(f)), Source("env", "KB_NAME"), Source("arg", "--store-url"),
        Source("hook"), Source("default")]
    first, second = lines(caplog)
    assert first == second


def test_a_server_built_from_a_load_reads_no_source_again(tmp_path, monkeypatch) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("title: from-file\n")
    environ = {"CONFIG_FILE": str(f), "STORE_URL": "env://"}
    keeper = Keeper()
    loaded = load_config(sections=[Root], components=[keeper], environ=environ)
    f.unlink()
    environ["STORE_URL"] = "changed://"

    def boom(*args, **kwargs):
        raise AssertionError("read again")

    for name in ("_load", "_compose", "_read_file", "_read_env", "_read_argv"):
        monkeypatch.setattr(kubed.mcp._config, name, boom)
    mcp = QuickMCP("t", loaded=loaded)
    assert mcp.config is loaded.config and mcp.config_sources is loaded.sources
    assert (mcp.config.title, mcp.config.store.url) == ("from-file", "env://")
    assert keeper.registered == [(mcp, loaded.config.store)]


@pytest.mark.parametrize(
    "given, names",
    [
        (dict(sections=[]), "sections="),
        (dict(components=[]), "components="),
        (dict(hooks={}), "hooks="),
        (dict(config={}), "config="),
        (dict(argv=[]), "argv="),
        (dict(environ={}), "environ="),
        (dict(environ={}, sections=[Root], argv=["--port", "1"]), "sections=, argv=, environ="),
    ],
)
def test_loaded_takes_no_other_config_argument(given, names) -> None:
    loaded = load_config(environ={})
    with pytest.raises(TypeError, match=rf"^loaded= is already loaded: pass {re.escape(names)} to load_config\(\), not with loaded=$"):
        QuickMCP("t", loaded=loaded, **given)


@pytest.mark.parametrize(
    "bad, what",
    [(object(), "an instance of object"), (LoadedConfig, "the class LoadedConfig"),
     ({"port": 1}, "an instance of dict")],
)
def test_loaded_takes_only_what_load_config_returns(bad, what) -> None:
    with pytest.raises(TypeError, match=rf"^loaded= takes what load_config\(\) returns, got {what}$"):
        QuickMCP("t", loaded=bad)
    # and the private _Loaded inside one is refused too:
    with pytest.raises(TypeError, match=r"got an instance of _Loaded"):
        QuickMCP("t", loaded=load_config(environ={})._loaded)


async def test_fastmcp_options_go_through_beside_loaded() -> None:
    entered: list[str] = []

    @asynccontextmanager
    async def lifespan(server):
        entered.append("lifespan")
        yield {}

    loaded = load_config(environ={})
    mcp = QuickMCP("t", loaded=loaded, instructions="hi", lifespan=lifespan, header_prefix="Kb")
    assert mcp.server.instructions == "hi"
    async with Client(mcp.server):
        pass
    assert entered == ["lifespan"]


def test_a_load_builds_one_server() -> None:
    keeper = Keeper()
    loaded = load_config(components=[keeper], environ={})
    with pytest.raises(TypeError):
        QuickMCP("refused", loaded=loaded, environ={})  # refused: doesn't claim the load
    a = QuickMCP("a", loaded=loaded)
    with pytest.raises(TypeError, match=r"^loaded= builds one server, and this one already built a server: call load_config\(\) again for another$"):
        QuickMCP("b", loaded=loaded)
    assert [m for m, _ in keeper.registered] == [a]
```

`re`, `logging`, `asynccontextmanager`, `fastmcp.Client` and `kubed.mcp._config` are imported at
the top of the file.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_load_config.py -v`
Expected: the new tests FAIL with `TypeError: QuickMCP.__init__() got an unexpected keyword argument
'loaded'`.

- [ ] **Step 3: Implement in `kubed/mcp/app.py`**

As design item 4 says. The class docstring gains a paragraph:
- `loaded` is a config `load_config()` loaded, and the server is built from it as it is: no source
  is read again, `mcp.config_sources` is its record, and its components register and start as
  `components=` do;
- passing it with `sections`, `components`, `hooks`, `config`, `argv` or `environ` raises
  `TypeError`, as does a `loaded` that isn't a `LoadedConfig`.

The `components` paragraph keeps its wording, and the default `()` is no longer named.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_load_config.py tests/test_components.py tests/test_app.py tests/test_config_sources.py -v`
Expected: PASS.

- [ ] **Step 5: Checks and commit**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add kubed/mcp/app.py tests/test_load_config.py
git commit -m "feat(app): QuickMCP(loaded=) builds the server from a load_config() result"
```

### Task 3: The rows, the config page and the changelog

**Files:**
- Modify (wiki, branch `issue-64`): `docs/superpowers/specs/config.md`, `app.md`, `components.md`
  and `facade.md`, and this file's History.
- Modify: `CHANGELOG.md` (`[Unreleased]`), then the `docs` pointer.

**Interfaces:**
- Consumes: Tasks 1 and 2, built and green. Each row below must be true of the code as built. Check
  each against the code before writing it, and where a detail differs, correct the row, not the
  code.
- Produces: nothing code reads.

- [ ] **Step 1: The config rows.** In `config.md`, CFG-11's first sentence becomes the one below,
  and the rest of the row stays. CFG-18 is new, after CFG-17:

```markdown
**CFG-11.** The config loads once: in `QuickMCP(...)`, or before it in `load_config(...)` (CFG-18),
and either way before any component registers (CMP-3) and before the server's own build code reads
it: `mcp.config` holds it from construction on, and no section registers after construction.
```

```markdown
**CFG-18.** `load_config(*, sections=(), components=(), argv=None, environ=None, config=None,
hooks=None)` loads a config with no `QuickMCP`. It composes and reads it exactly as `QuickMCP(...)`
does given the same arguments (CFG-8, CFG-17, CMP-2, CMP-6), and refuses what that refuses, with the
same error. It returns a `LoadedConfig`: `.config` is the loaded config and `.sources` its record
(CFG-12), both read-only, and it carries the components it was given. It logs nothing, and calling
it imports no FastMCP (FAC-11).

`QuickMCP(name, loaded=...)` is built from it as it is: nothing is composed again and no file, env
var or flag is read again. `mcp.config` is `.config`, `mcp.config_sources` is `.sources`, the
components it carries register and start as `components=` do (CMP-3), and the boot line is logged as
CFG-11 says. Passing `sections`, `components`, `hooks`, `config`, `argv` or `environ` with `loaded`
is a `TypeError` naming each one given, an empty one included:
`loaded= is already loaded: pass sections= to load_config(), not with loaded=`. A `loaded` that isn't
a `LoadedConfig` is a `TypeError`. A `LoadedConfig` builds one server: a second
`QuickMCP(loaded=...)` with it is a `TypeError`, and a call refused for its arguments doesn't count.
```

- [ ] **Step 2: The config page.** In `config.md`'s `## Writing a server's config`, after the
  entry-point paragraphs and before **Tests**, add one paragraph and example. It states no rule
  CFG-18 doesn't.

````markdown
**Reading the config before the server.** A server whose FastMCP options come from its config, such
as its `lifespan` or a cache's lifetime, loads the config first with `load_config()`, which takes the
config arguments `QuickMCP` takes, and builds the server from that load, so it loads once:

```python
loaded = load_config(sections=[Settings, Recording], argv=sys.argv[1:])
mcp = QuickMCP(
    "grid", loaded=loaded, instructions=f"Drives the grid at {loaded.config.grid_url}."
)
```

The config arguments then go to `load_config()` alone.
````

- [ ] **Step 3: The app, components and facade rows**
  - **APP-2:** the signature becomes `QuickMCP(name, *, loaded=None, sections=None,
    components=None, hooks=None, config=None, argv=None, environ=None, header_prefix=None,
    **fastmcp_options)`. The rest of the row stays.
  - **APP-3** gains: "`loaded` is a config `load_config()` loaded, and the server is built from it
    (CFG-18): passing it with `sections`, `components`, `hooks`, `config`, `argv` or `environ` is a
    `TypeError`."
  - **CMP-2:** "A server passes its components as `QuickMCP(components=[...])`" becomes "A server
    passes its components as `QuickMCP(components=[...])`, or as `load_config(components=[...])`
    for `QuickMCP(loaded=...)` (CFG-18)".
  - **FAC-11:**
    - the eager names add `LoadedConfig` and `load_config`;
    - "or writing `config_schema(...)`" becomes "writing `config_schema(...)` or calling
      `load_config(...)`";
    - the last sentence becomes "The config module imports only pydantic, PyYAML, the standard
      library and `kubed.mcp.components`."

- [ ] **Step 4: The History.** In this file's History, "to be built in #68" becomes "built in #68",
  and "Not built yet." becomes "Built in #68."

- [ ] **Step 5: The changelog, under `[Unreleased]`.** Add `### Added`, holding:

```markdown
- Load a server's config before building it with `load_config()`, and build the server from that load with `QuickMCP(loaded=...)`.
```

- [ ] **Step 6: Checks and commit**

Leave the wiki edits in `docs/`. The job commits them on the wiki branch `issue-64` and moves the
pointer.

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add CHANGELOG.md docs
git commit -m "docs: CFG-11 and CFG-18, APP-2/3, CMP-2, FAC-11, the config page and the changelog"
```
