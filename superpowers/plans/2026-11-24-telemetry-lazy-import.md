# Telemetry: import `kubed.mcp` without FastMCP: plan

> **History.** Written 2026-11-24 for Dr K: the plan of record for #34, the last telemetry piece,
> built in #35. It adds FAC-11, gives TEL-3 a sentence, writes Dr K's row 11 ruling into TEL-15, and
> marks that ruling accepted in the [OpenTelemetry plan](2026-11-24-telemetry-otel.md). The rulings
> behind it are in the [design](2026-11-24-telemetry-design.md). Shipped in #35.
> **Overtaken:** FAC-11's first sentence excepts `Telemetry` and `TelemetrySettings`, which import
> eagerly (final review).

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `import kubed.mcp` and `from kubed.mcp import TelemetrySettings` load no FastMCP and no MCP
SDK module. A server's config layer can then embed `TelemetrySettings` (mcp-kb#78), and every name
in `__all__` is still there, as the same object.

**Architecture:** `kubed/mcp/__init__.py` keeps `__version__`, `Telemetry` and `TelemetrySettings`
as ordinary imports, because `telemetry.py` loads only pydantic and the standard library. Every other
name is resolved on first use by a PEP 562 module `__getattr__`, then cached in the module's globals.
The same imports are repeated under `TYPE_CHECKING`, so type checkers and ruff see the names as
before. Nothing else in the package changes.

**Tech Stack:** Python 3.11–3.14, FastMCP 4.2, pydantic 2, pytest, ruff.

**Spec:** the wiki's [facade](../specs/facade.md) (FAC-11, new) and [telemetry](../specs/telemetry.md)
(TEL-3, TEL-15). This plan is the record: there's no separate spec file, and Task 2 writes the
requirements' exact text. Dr K's rulings on #34, not to reopen:

- the fix lives in kubed-mcp, not in a copy of the field list in kb;
- TEL-15 takes the row 11 ruling;
- TEL-13 stays as it is: a server that sets up its own providers owns all of them.

## The design this settles

- **Eager:** `from .telemetry import Telemetry, TelemetrySettings`, and
  `__version__ = version("kubed-mcp")`. Nothing else is imported at module level apart from
  `importlib` and `typing.TYPE_CHECKING`.
- **Lazy:** the other 23 names in `__all__`, including `Serving`, because it comes from `.app`. The
  table is `_LAZY: dict[str, str]`, from each name to the module that defines it. The module is the
  one the current import names (`"fastmcp.exceptions"`, `"mcp_types"`, `".app"`, `".inject"`, …),
  and every attribute has the same name as the export, so the table needs no second column.
- **`__getattr__(name)`:** it looks the name up in `_LAZY` and imports the module with
  `importlib.import_module(module, __name__)`. It stores the value in `globals()`, so `__getattr__`
  never runs for that name again and the object stays the same (FAC-3), and returns it. An unknown
  name raises `AttributeError(f"module {__name__!r} has no attribute {name!r}")`, Python's own
  message, so `hasattr`, `from kubed.mcp import x` and the import system's search for submodules
  behave as before. An `ImportError` from FastMCP itself propagates unchanged: a broken install
  fails loudly at first use instead of at `import kubed.mcp`.
- **`__dir__()`** returns `sorted(set(globals()) | set(__all__))`, so `dir(kubed.mcp)` names every
  export before any of them has been used.
- **`__all__` is unchanged.** So `from kubed.mcp import *` still works: it resolves every name, and
  that imports FastMCP.
- **Submodules are reached by importing them.** Before, `import kubed.mcp` loaded `.app`, which
  loaded `container`, `plugins`, `skills`, `protocol`, `agents`, `prompts` and `inject`. Code that
  did `import kubed.mcp` and then read `kubed.mcp.skills` without importing it got that module by
  accident. It now gets an `AttributeError` until something imports the submodule. That's ordinary
  package behaviour, and FAC-11 states it. `from kubed.mcp import protocol` and
  `import kubed.mcp.protocol` work as before. `__getattr__` does not import submodules on demand:
  doing so would add a second lazy table for something no consumer is documented to do. *(Mine,
  accepted by Dr K on 2026-11-24.)*
- **What moves to first use.** FastMCP's import-time work: its Rich handler on the `fastmcp` logger,
  and reading its `FASTMCP_*` settings. Both used to run at `import kubed.mcp` and now run when the
  first FastMCP-backed name is resolved. A server that writes `from kubed.mcp import QuickMCP` at
  the top of a module, as both servers do, sees no change, because that line resolves the name
  straight away. `run()` still removes the Rich handler (APP-9). Nothing in `kubed/mcp/` sets a
  `FASTMCP_*` variable, so `QuickMCP` doesn't depend on when FastMCP reads them (Task 1, Step 6).

## Global Constraints

- `from __future__ import annotations` at the top of every module. `kubed/` gets no `__init__.py`.
- No public name is added, renamed or retyped. `__all__` keeps its 25 names in RUF022 order.
  `_LAZY` is private.
- The MCP SDK's top-level packages are `mcp` and `mcp_types`. FastMCP's are `fastmcp` and
  `fastmcp_tasks`. "No FastMCP or MCP SDK module" means no `sys.modules` key whose first dotted
  segment is one of those four.
- `tests/` reach no network. A child process runs `sys.executable -I`, as
  `test_importing_kubed_mcp_imports_no_pyroscope` does.
- Checks, as CI runs them, after `pip install -e .[test,tasks]`: `ruff check .`,
  `ruff format --check .`, and `pytest`. Install editable: the child processes run with `-I`, so
  they import the installed copy, not the checkout.
- Wiki edits are left in the `docs/` checkout. The job commits them on the wiki branch `issue-34`
  and moves the pointer here. No git runs inside `docs/`, and the wiki's `master` is never pushed.
  Spec text is present tense, with no issue numbers and no names but Dr K.
- `.github/` is not touched.

## Review Focus

1. **A submodule after a bare `import kubed.mcp`.** `from kubed.mcp import telemetry` and
   `from kubed.mcp import protocol` must still work. The first goes through `__getattr__`'s
   `AttributeError` to the import system's search for submodules, and it's pinned in Task 1's
   fresh-interpreter test and in `test_a_submodule_still_imports_from_the_package`. Reading
   `kubed.mcp.skills` without importing it is the one accepted change (design above). Task 1, Step 7
   greps the two servers for it.
2. **An unknown name** gives Python's own `AttributeError` message. `hasattr` is false, and
   `from kubed.mcp import Nope` is an `ImportError` (Task 1,
   `test_an_unknown_name_is_an_attribute_error_as_in_any_module`).
3. **Building a `TelemetrySettings`**, as kb's config does when it loads, imports nothing new either.
   This is a parametrized case of Task 1's fresh-interpreter test.
4. **`dir(kubed.mcp)` before any name is used** lists all of `__all__`. In-process the names are
   already cached, so only the fresh interpreter can show this (Task 1).
5. **FastMCP's import-time work at first use.** Nothing in `kubed/mcp/` relies on it running at
   `import kubed.mcp` (Task 1, Step 6). Dr K's selenium-flow client-facing dump at QA must be
   byte-identical, and it is the end-to-end check on this.

---

### Task 1: `kubed.mcp` resolves its names on first use (FAC-11)

**Files:**
- Modify: `kubed/mcp/__init__.py` (whole file)
- Test: `tests/test_facade.py` (a new `# -- importing` section after `test_types_is_the_sdks_wire_types`)

**Interfaces:**
- Consumes: nothing new. `kubed.mcp.telemetry` stays as it is.
- Produces: `kubed.mcp.__getattr__(name: str) -> object`, `kubed.mcp.__dir__() -> list[str]` and
  `kubed.mcp._LAZY: dict[str, str]`. Task 2 reads none of them.

- [ ] **Step 1: Write the failing tests**

```python
# The top-level packages FAC-11 says importing kubed.mcp never loads.
FASTMCP = ("fastmcp", "fastmcp_tasks", "mcp", "mcp_types")

# Printed last by every fresh interpreter: what it loaded, and what dir() misses of __all__.
REPORT = f"""
import json, sys
package = sys.modules["kubed.mcp"]
print(json.dumps({{
    "loaded": sorted(m for m in sys.modules if m.split(".")[0] in {FASTMCP!r} or m.startswith("kubed.mcp.")),
    "missing_from_dir": sorted(set(package.__all__) - set(dir(package))),
}}))
"""


def _fresh(code: str) -> dict:
    """``code`` then REPORT, in a new interpreter (``-I``: the installed package, no cwd)."""
    # subprocess.run([sys.executable, "-I", "-c", code + "\n" + REPORT],
    #     capture_output=True, text=True, check=True, timeout=60) → json.loads(last stdout line)


@pytest.mark.parametrize(
    "code",
    [
        "import kubed.mcp",
        "from kubed.mcp import TelemetrySettings",
        "import kubed.mcp.telemetry",
        "from kubed.mcp import telemetry",
        "from kubed.mcp import TelemetrySettings\nTelemetrySettings(otel=True, tags={'team': 'a'})",
    ],
)
def test_importing_kubed_mcp_imports_no_fastmcp(code: str) -> None:
    assert _fresh(code) == {"loaded": ["kubed.mcp.telemetry"], "missing_from_dir": []}


def test_the_first_fastmcp_name_used_imports_it() -> None:
    # The child prints, before the report, one JSON line; read it as out.stdout.splitlines()[-2]
    # (give _fresh a `line=-1` parameter, or a sibling helper, whichever reads cleaner):
    #   import json, sys, kubed.mcp
    #   before = "fastmcp" in sys.modules
    #   q = kubed.mcp.QuickMCP
    #   import kubed.mcp.app
    #   print(json.dumps({"before": before, "after": "fastmcp" in sys.modules,
    #       "same": q is kubed.mcp.app.QuickMCP, "cached": "QuickMCP" in vars(kubed.mcp)}))
    assert seen == {"before": False, "after": True, "same": True, "cached": True}


def test_an_unknown_name_is_an_attribute_error_as_in_any_module() -> None:
    import kubed.mcp

    name = "Nope"  # a variable, so ruff's B009 doesn't ask for plain attribute access
    with pytest.raises(AttributeError, match=r"^module 'kubed\.mcp' has no attribute 'Nope'$"):
        getattr(kubed.mcp, name)
    assert not hasattr(kubed.mcp, name)
    with pytest.raises(ImportError, match=r"^cannot import name 'Nope' from 'kubed\.mcp'"):
        exec("from kubed.mcp import Nope", {})


def test_a_submodule_still_imports_from_the_package() -> None:
    from kubed.mcp import protocol

    assert protocol is importlib.import_module("kubed.mcp.protocol")


def test_telemetry_imports_only_pydantic_and_the_standard_library() -> None:
    # ast.parse kubed/mcp/telemetry.py (via importlib.util.find_spec("kubed.mcp.telemetry").origin).
    # Walk tree.body only (module level), skipping the body of `if TYPE_CHECKING:`.
    # Collect the first dotted segment of every Import / ImportFrom (level 0).
    # Collect the relative ImportFroms (level > 0) separately.
    assert tops <= set(sys.stdlib_module_names) | {"__future__", "pydantic"}
    assert relative == []
```

`ast`, `json`, `subprocess` and `sys` join the test module's imports. The existing tests in the
file stay exactly as they are: `test_every_name_in_all_imports_without_a_deprecation` and
`test_every_re_export_is_the_same_object` are the FAC-3 and FAC-5 checks on the lazy names.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_facade.py -v`
Expected: the five `test_importing_kubed_mcp_imports_no_fastmcp` cases FAIL, because `loaded` lists
`fastmcp…`, `mcp…` and `kubed.mcp.app`. `test_the_first_fastmcp_name_used_imports_it` FAILS with
`before: True`. The unknown-name, submodule and telemetry-imports tests already PASS: they pin
behaviour that must survive the change.

- [ ] **Step 3: Rewrite `kubed/mcp/__init__.py`**

As the design says, in this order:

1. The docstring, with one paragraph added after the first: the names resolve on first use, so
   importing `kubed.mcp` loads no FastMCP until one of them is used, and a config module can import
   `TelemetrySettings` alone.
2. `from __future__ import annotations`, then `from importlib import import_module`,
   `from importlib.metadata import version` and `from typing import TYPE_CHECKING`.
3. `from .telemetry import Telemetry, TelemetrySettings`.
4. `if TYPE_CHECKING:`, holding today's FastMCP, `mcp_types`, `.app` and `.inject` imports exactly
   as they are written now.
5. `__version__`, then `__all__`, unchanged.
6. `_LAZY`, with one entry for each of the 23 lazy names, keyed and ordered as `__all__` is.
7. `__getattr__` and `__dir__`.

No `# noqa` should be needed. In an `__init__.py`, ruff counts a name listed in `__all__` as used,
so F401 stays quiet, and the `TYPE_CHECKING` bindings keep F822 quiet. If ruff disagrees, fix the
cause rather than suppress it, and say why in the PR.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pip install -e .[test,tasks] && pytest tests/test_facade.py tests/test_package.py -v`
Expected: PASS, the existing facade and package tests included.

- [ ] **Step 5: Full checks**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass. That includes `test_importing_kubed_mcp_imports_no_pyroscope` and
`test_otel_off_imports_no_sdk`, and `tests/otel_child.py`, which imports `QuickMCP` and
`TelemetrySettings` from `kubed.mcp`.

- [ ] **Step 6: Check that nothing relied on FastMCP loading at import**

Run: `grep -rnE "FASTMCP_|fastmcp\.settings" kubed/`
Expected: no match. QuickMCP sets none of FastMCP's settings, so reading them later changes nothing
here. Then read the module level of `app.py`, `container.py`, `inject.py`, `plugins.py` and
`skills.py`: nothing there runs at import that `import kubed.mcp` alone was relied on to trigger.
If either check finds something, stop and say so in the PR.

- [ ] **Step 7: Check the two servers for submodule attributes read off a bare import**

Where the servers' repositories are readable (`gh api` or a clone of kubed-io/mcp-kb and
kubed-io/selenium-flow), grep each for `kubed\.mcp\.[a-z_]+\.` and check that every module that
matches imports that submodule, or `from kubed.mcp import <name>`, itself. Name each module that
doesn't in the PR, and leave it to that server's adoption issue. If neither repository can be read,
say so in the PR: the selenium-flow dump at QA is then the check.

- [ ] **Step 8: Commit**

```bash
git add kubed/mcp/__init__.py tests/test_facade.py
git commit -m "feat(facade): resolve kubed.mcp's names on first use, so importing it loads no FastMCP"
```

### Task 2: The spec, the history and the changelog

**Files:**
- Modify (wiki, branch `issue-34`): `docs/superpowers/specs/facade.md`,
  `docs/superpowers/specs/telemetry.md`, `docs/superpowers/plans/2026-11-24-telemetry-design.md`,
  `docs/superpowers/plans/2026-11-24-telemetry-otel.md`,
  `docs/superpowers/plans/2026-11-24-telemetry-lazy-import.md` (this file's History)
- Modify: `CHANGELOG.md` (`[Unreleased]` › `### Added`), then the `docs` pointer

**Interfaces:**
- Consumes: Task 1, built and green.
- Produces: nothing code reads.

- [ ] **Step 1: FAC-11 in `facade.md`, under a new `## Importing` heading at the end, to read exactly:**

```markdown
## Importing

**FAC-11.** `kubed.mcp` resolves the names in its `__all__` on first use. Importing `kubed.mcp` or
`kubed.mcp.telemetry`, or `from kubed.mcp import TelemetrySettings`, imports no FastMCP or MCP SDK
module, so a server's config layer can embed `TelemetrySettings` without loading FastMCP. The first
FastMCP-backed name a caller uses imports it. `__all__` and `dir(kubed.mcp)` name every export as
before, each the same object (FAC-3), and an unknown name raises `AttributeError` as in any module.
A submodule such as `kubed.mcp.protocol` is reached by importing it. `kubed.mcp.telemetry` imports
only pydantic and the standard library at module level.
```

If Dr K vetoes the submodule call (design above), the sentence about submodules goes, and Task 1
gains what he asks for instead.

- [ ] **Step 2: TEL-3 and TEL-15 in `telemetry.md`**

TEL-3 gains a last sentence: "Importing it imports no FastMCP ([facade](facade.md), FAC-11)."

TEL-15 is replaced, to read exactly:

```markdown
**TEL-15.** Log records written inside a span carry `otelTraceID` and `otelSpanID`,
through OpenTelemetry's logging instrumentation. Records are exported over OTLP only when
`OTEL_LOGS_EXPORTER` says so. Turning `otel` on doesn't change a server's logging: `QuickMCP` records
root's handlers and level before it configures OpenTelemetry or instruments logging, and restores
both after, so root's handlers, their formats and its level stay as the server set them, and records
only gain the correlation fields. The one exception is an `OTEL_LOGS_EXPORTER` that exports records:
OpenTelemetry's handler then stays on root. On a root the server left bare it is the only handler,
so warnings reach only the collector, and Python's `lastResort` no longer prints them.
```

Check it against `kubed/mcp/_otel.py` `_logging_kept()` and its two callers before writing it. It
must be true of the code as it stands. This task changes no code.

TEL-13 is not touched.

- [ ] **Step 3: The design and the OpenTelemetry plan**

In `2026-11-24-telemetry-design.md`:

- Add to Delivery, after item 3:
  `4. **Importing without FastMCP.** `kubed.mcp` resolves its names on first use, so a server's config can embed `TelemetrySettings` in a layer that never loads FastMCP (FAC-11).`
- In the History header, "Shipped in #25, #30 and #32" becomes "Shipped in #25, #30, #32 and #35".
  Add `[facade](../specs/facade.md) (FAC-11)` to the "lives in" list. Add to **Overtaken:**
  "Row 11 of the OpenTelemetry plan is accepted by Dr K, and TEL-15 says so."

In `2026-11-24-telemetry-otel.md`:

- Row 11's `**Mine, open to veto:**` becomes `**Mine, accepted by Dr K on 2026-11-24:**`.
- Its **Overtaken:** line, "nothing yet.", becomes "Row 11's handler rule is accepted (Dr K,
  2026-11-24), and TEL-15 now states it."

In this file's History, "Not built yet." becomes "Shipped in #35."

- [ ] **Step 4: The wiki commit**

Leave the wiki edits in the `docs/` checkout. The job commits them on the wiki branch `issue-34` and
moves the pointer here. No git runs inside `docs/`.

- [ ] **Step 5: The changelog line, under `[Unreleased]` › `### Added`, after the call metrics line**

```markdown
- A server's config module can import `kubed.mcp.TelemetrySettings` without loading FastMCP.
```

- [ ] **Step 6: Checks and commit**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add CHANGELOG.md docs
git commit -m "docs: FAC-11, TEL-3 and TEL-15 in the spec, and the changelog"
```
