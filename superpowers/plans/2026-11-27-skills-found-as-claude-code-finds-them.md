# Skills found as Claude Code finds them, and nothing said of the rest Implementation Plan

> **History.** Written 2026-11-27 for #75 (quick-mcp#76). What it changes is in the living spec:
> [plugins](../specs/plugins.md) PLUG-19 reworded and PLUG-40 withdrawn, in Task 3. PLUG-13 (a
> declared `skills` adds to `skills/`) and PLUG-16 (one level) stand as written.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A plugin's skills are exactly the ones Claude Code finds: `skills/` searched one level,
plus each declared path, which is either a skill folder or a folder searched one level. Nothing
else is walked or reported, so a shared `skills/` folder (grafana's marketplace) logs nothing.

**Architecture:** `_skill_folders` in `kubed/mcp/plugins.py` stops walking below the first level
and stops returning nested `SKILL.md` files. `_PluginSet._read` drops the plumbing that turned them
into the PLUG-40 note. The skills that are found, their keys, their addresses and what each one
serves are unchanged, and two listing tests, written first and passing on today's code, prove it.

**Tech Stack:** Python 3.11+, FastMCP 4.2.x (`fastmcp>=4.2,<5`), pytest, ruff.

**Spec:** No separate design file: this plan is the record. #75's notes are the brief, and Dr K
approved them on #75 on 2026-11-27 (`spec approved`). He chose no deep walk and no log line at
all. The contract is PLUG-19 in [`../specs/plugins.md`](../specs/plugins.md), rewritten in Task 3.

## The design this settles

1. **The search is Claude Code's, checked with 2.1.325's `--plugin-dir` (#75, 2026-11-27):**

   | plugin | served |
   |---|---|
   | no `skills`: `skills/toplevel/SKILL.md`, `skills/toplevel/inner/SKILL.md`, `skills/category/deep/SKILL.md` | `toplevel`. `inner` is a file of `toplevel`, and `deep` is not reached |
   | `skills: ["./skills/category"]`, a folder of skills | `toplevel` and `deep` |
   | `skills: ["./skills/category/deep"]`, a skill folder | `toplevel` and `deep` |

   `read_plugin` already reads `skills/` first and then each declared path (PLUG-13), and
   `_skill_folders` already takes a declared folder holding `SKILL.md` as that skill, under its
   folder's name. Neither rule changes.
2. **One level, and no further look.** In any other skills folder, a skill is a folder directly in
   it that holds a `SKILL.md`. No folder below those is opened, so nothing deeper is found,
   counted or named. The walk keeps today's filters exactly: a dot folder is not searched, a
   symlinked folder is not entered (`os.walk` without `followlinks`), and a folder that cannot be
   listed is passed over. The order stays name order.
3. **Silent.** A folder that is no skill is silently not one: no note, no WARNING, no DEBUG line.
   Dr K ruled out the DEBUG count (#75, 2026-11-27), because it would mean walking every folder
   just to count what is not served. PLUG-40's note and its `nested` plumbing go. Every other
   note stays a note, `skills entry '<path>' is not a folder in the plugin` included.
4. **A `SKILL.md` inside a skill is one of its files** (PLUG-20, SKL-8): `skills/toplevel/inner/SKILL.md`
   reads at `skill://t/toplevel/inner/SKILL.md`, is in the skill's `_manifest`, and makes
   `skill://t/toplevel/inner` a folder of the skill. It is never a `resources/list` row and never a
   `skills/list` entry. This is today's behaviour, and the change keeps it.
5. **No regression, pinned in two listings** (Dr K, #75). Each has its own test, run on the
   grafana shape: one root with `source: ./`, a shared `skills/<plugin>/<skill>`, two plugins under
   `grafana/k6` and `grafana/cloud` each listing its own skills, and `skills/grafana-k6/k6`, a
   declared skill two folders deep with an `inner/SKILL.md` of its own:
   - **the skills listing:** each `Plugin.skills`, the `skills/list` URIs and the skill folder's
     `_index.md`;
   - **`resources/list`:** exactly one `SKILL.md` row per skill, and no `inner/SKILL.md` row.

   Both tests are written in Task 1 and pass before the code changes. The namespace-level
   `skill://grafana/_index.md` that lists skills by folder is mcp-kb's, built over this
   catalogue. It is checked on mcp-kb ("After merge" below), not here.

## Global Constraints

- No public name is added, renamed or retyped. `_skill_folders` and `_PluginSet._read` are private.
- Don't replace or subclass a FastMCP provider. If a step seems to need that, stop and raise it
  with Dr K on the PR.
- `kubed/` has no `__init__.py`. Do not add one.
- Tests are pytest with no network. The new test module has `pytestmark = pytest.mark.unit`.
- Checks, as CI runs them: `pytest` (test.yml, on 3.11 and 3.14 for a pull request) and
  `ruff check .` (lint.yml).
- The wiki (`docs/`) is its own repository. Commit there on the wiki branch `issue-75`, then commit
  the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: edit only `[Unreleased]`, with one short line and no version heading. The release is a
  patch (`release:patch`).

## Review Focus

1. **A symlinked folder or a dot folder directly in `skills/`.** Neither is a skill, today or
   after: rewriting the walk with `iterdir()` or `Path.is_dir()` would start following the
   symlink. Pinned in Task 1 by `test_a_symlinked_or_dot_folder_is_not_searched`.
2. **A declared `./` beside the default `skills/`.** The root is searched one level: a folder in it
   holding `SKILL.md` is a skill, `skills/` itself is not one, a deeper `tools/y/SKILL.md` is
   silently not one, and the default `skills/x` still adds. Pinned in Task 2 by
   `test_a_declared_root_is_searched_one_level`.
3. **A declared path that is no folder** still earns its note and its warning, now that the other
   skills note is gone. Pinned in Task 2 by `test_a_declared_skills_path_that_is_no_folder_is_still_noted`.
4. **A declared skill folder that holds an `inner/SKILL.md`** (`skills/grafana-k6/k6`). It is one
   skill whose file `inner/SKILL.md` reads, and `inner` is not a second skill. Pinned in Task 1 by
   both listing tests.

---

### Task 1: Pin what is served today

**Files:**
- Create: `tests/test_skill_discovery.py`

**Interfaces:**
- Consumes: from `tests/plugin_server.py`, `served`, `skill` and `write`. From
  `tests/skill_server.py`, `read_json` and `request`. `QuickMCP` from `kubed.mcp`.
- Produces: the module-level `PROBE`, `TOPLEVEL`, `DEEP`, `GRAFANA`, `ENTRIES`, `SERVED`, `EVERY`
  and `grafana(tmp_path) -> QuickMCP`, which Task 2 uses.

- [ ] **Step 1: Run the full suite first**

Run: `pytest`
Expected: all pass. Record any failure that exists before this change, and do not fix it here.

- [ ] **Step 2: Write the module and its fixtures**

Module docstring: "Which folders are a plugin's skills: Claude Code's search, and nothing said of
the rest (PLUG-19)." Imports: `logging`, `pytest`, `Client` from `fastmcp`, the helpers above.

```python
# Claude Code 2.1.325's --plugin-dir probes (#75, 2026-11-27).
PROBE = {
    "skills/toplevel/SKILL.md": skill("toplevel"),
    "skills/toplevel/inner/SKILL.md": skill("inner"),
    "skills/category/deep/SKILL.md": skill("deep"),
}
TOPLEVEL = "skill://t/toplevel/SKILL.md"
DEEP = "skill://t/deep/SKILL.md"

# grafana/skills' shape: one root, source ./, a shared skills/<plugin>/<skill>.
GRAFANA = {
    "skills/grafana-k6/k6/SKILL.md": skill("k6"),
    "skills/grafana-k6/k6/inner/SKILL.md": skill("inner"),
    "skills/grafana-k6/k6-perf-test-website/SKILL.md": skill("k6-perf-test-website"),
    "skills/grafana-k6/k6-unlisted/SKILL.md": skill("k6-unlisted"),
    "skills/grafana-cloud/cloud-alerts/SKILL.md": skill("cloud-alerts"),
    "skills/grafana-cloud/cloud-logs/SKILL.md": skill("cloud-logs"),
}
ENTRIES = {
    "grafana/k6": {
        "name": "grafana-k6",
        "source": "./",
        "skills": ["./skills/grafana-k6/k6", "./skills/grafana-k6/k6-perf-test-website"],
    },
    "grafana/cloud": {
        "name": "grafana-cloud",
        "source": "./",
        "skills": ["./skills/grafana-cloud/cloud-alerts", "./skills/grafana-cloud/cloud-logs"],
    },
}
SERVED = {
    "grafana-k6": (
        "skill://grafana/k6/k6/SKILL.md",
        "skill://grafana/k6/k6-perf-test-website/SKILL.md",
    ),
    "grafana-cloud": (
        "skill://grafana/cloud/cloud-alerts/SKILL.md",
        "skill://grafana/cloud/cloud-logs/SKILL.md",
    ),
}
EVERY = sorted(uri for uris in SERVED.values() for uri in uris)
```

`grafana(tmp_path)` writes `GRAFANA` under `tmp_path / "grafana-skills"`, builds `QuickMCP("kb")`
and adds that root once per `ENTRIES` item, as `add_plugin(root, namespace=..., manifest=entry)`.
There is no `plugin.json`, so each entry is its plugin's manifest (PLUG-42).

- [ ] **Step 3: Write the four tests that pin today**

```python
async def test_the_skills_listing_is_each_plugins_declared_skills(tmp_path):
    mcp = grafana(tmp_path)
    assert {p.name: p.skills for p in mcp.plugins} == SERVED
    async with Client(mcp.server) as client:
        listing = (await request(client, "skills/list"))["skills"]
        index = (await client.read_resource("skill://grafana/k6/k6/_index.md"))[0].text
    assert sorted(entry["uri"] for entry in listing) == EVERY
    assert [line.split(": ", 1)[0] for line in index.splitlines()] == [
        "skill://grafana/k6/k6/SKILL.md",
        "skill://grafana/k6/k6/inner",
    ]


async def test_resources_list_is_one_skill_md_row_per_skill(tmp_path):
    mcp = grafana(tmp_path)
    async with Client(mcp.server) as client:
        rows = sorted(
            str(r.uri) for r in await client.list_resources()
            if str(r.uri).startswith("skill://")
        )
        inner = (await client.read_resource("skill://grafana/k6/k6/inner/SKILL.md"))[0].text
    assert rows == EVERY
    assert inner == skill("inner")


async def test_a_skill_md_inside_a_skill_is_one_of_its_files(tmp_path):
    mcp = served((write(tmp_path / "probe", PROBE), None))
    base = "skill://t/toplevel"
    async with Client(mcp.server) as client:
        rows = [str(r.uri) for r in await client.list_resources()]
        listing = (await request(client, "skills/list"))["skills"]
        manifest = await read_json(client, f"{base}/_manifest")
        inner = (await client.read_resource(f"{base}/inner/SKILL.md"))[0].text
    assert [u for u in rows if u.startswith("skill://")] == [TOPLEVEL]
    assert [entry["uri"] for entry in listing] == [TOPLEVEL]
    assert {f["path"] for f in manifest["files"]} == {"SKILL.md", "inner/SKILL.md"}
    assert inner == skill("inner")


def test_a_symlinked_or_dot_folder_is_not_searched(tmp_path):
    root = write(
        tmp_path / "p",
        {
            "skills/top/SKILL.md": skill("top"),
            "skills/.drafts/SKILL.md": skill("drafts"),
            "elsewhere/linked/SKILL.md": skill("linked"),
        },
    )
    (root / "skills/linked").symlink_to(root / "elsewhere/linked", target_is_directory=True)
    assert served((root, None)).plugins[0].skills == ("skill://t/top/SKILL.md",)
```

- [ ] **Step 4: Run them on today's code**

Run: `pytest tests/test_skill_discovery.py -v`
Expected: all four PASS with no change to `kubed/`. That is the baseline the change must keep. If
one fails, the test is wrong about today: fix the test, not the code, and say so in the PR.

- [ ] **Step 5: Lint and commit**

Run: `ruff check .`
Expected: no errors.

```bash
git add tests/test_skill_discovery.py
git commit -m "test(plugins): pin the skills listing and resources/list for a shared skills folder"
```

### Task 2: One level, and nothing said of the rest

**Files:**
- Modify: `kubed/mcp/plugins.py`:
  - the module docstring (L21);
  - `_skill_folders` (L419–447);
  - `_PluginSet._read` (L2108–2138).
- Modify: `tests/test_plugins.py`: `test_the_probe_plugin_is_named_as_claude_code_names_it`
  (L672–691)
- Test: `tests/test_skill_discovery.py`

**Interfaces:**
- Consumes: Task 1's fixtures.
- Produces: `_skill_folders(base: Path, folder: str, notes: list[str]) -> list[tuple[str, Path]]`,
  each skill's name and folder in name order, a declared skill folder as `[(start.name, start)]`.
  It no longer returns a nested list. `_read` is the only caller.

- [ ] **Step 1: Write the failing tests**

In `tests/test_skill_discovery.py`:

```python
CLAUDE_CODE = [
    (None, (TOPLEVEL,)),
    (["./skills/category"], (TOPLEVEL, DEEP)),
    (["./skills/category/deep"], (TOPLEVEL, DEEP)),
]


@pytest.mark.parametrize(("declared", "found"), CLAUDE_CODE)
def test_skills_are_found_as_claude_code_finds_them(tmp_path, caplog, declared, found):
    root = write(tmp_path / "probe", PROBE)
    entry = {"name": "probe"} if declared is None else {"name": "probe", "skills": declared}
    with caplog.at_level(logging.DEBUG):
        plugin = QuickMCP("t").add_plugin(root, manifest=entry)
    assert plugin.skills == found
    assert plugin.components.notes == ()
    assert not [r for r in caplog.records if r.levelno >= logging.WARNING]
    if declared is None:
        assert "category" not in caplog.text


def test_a_shared_skills_folder_is_passed_over_silently(tmp_path, caplog):
    with caplog.at_level(logging.DEBUG):
        mcp = grafana(tmp_path)
    assert [p.components.notes for p in mcp.plugins] == [(), ()]
    assert not [r for r in caplog.records if r.levelno >= logging.WARNING]
    assert "k6-unlisted" not in caplog.text


def test_a_declared_root_is_searched_one_level(tmp_path, caplog):
    root = write(
        tmp_path / "p",
        {
            "skills/x/SKILL.md": skill("x"),
            "z/SKILL.md": skill("z"),
            "tools/y/SKILL.md": skill("y"),
        },
    )
    with caplog.at_level(logging.WARNING):
        plugin = QuickMCP("t").add_plugin(root, manifest={"name": "p", "skills": "./"})
    assert plugin.skills == ("skill://t/x/SKILL.md", "skill://t/z/SKILL.md")
    assert plugin.components.notes == ()
    assert not caplog.records


def test_a_declared_skills_path_that_is_no_folder_is_still_noted(tmp_path, caplog):
    root = write(tmp_path / "p", {"skills/top/SKILL.md": skill("top")})
    entry = {"name": "p", "skills": ["./missing", "./skills/top/SKILL.md"]}
    with caplog.at_level(logging.WARNING):
        plugin = QuickMCP("t").add_plugin(root, manifest=entry)
    notes = (
        "skills entry 'missing' is not a folder in the plugin",
        "skills entry 'skills/top/SKILL.md' is not a folder in the plugin",
    )
    assert plugin.components.notes == notes
    assert plugin.skills == ("skill://t/top/SKILL.md",)
    for note in notes:
        assert f"plugin p: {note}" in caplog.text
```

In `tests/test_plugins.py`, `test_the_probe_plugin_is_named_as_claude_code_names_it`: replace the
`notes` assertion with `assert plugin.components.notes == ()`, and add
`assert "skills/group/nested" not in warned` after `warned = caplog.text`.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_skill_discovery.py tests/test_plugins.py -v`
Expected:
- `test_skills_are_found_as_claude_code_finds_them[None-...]` FAILS: the note
  `skills/category/deep/SKILL.md is not served: …` is there, and logged as a warning;
- its other two cases PASS, because the declared folder serves `deep`;
- `test_a_shared_skills_folder_is_passed_over_silently` FAILS: each plugin notes the other's
  skills and `k6-unlisted`;
- `test_a_declared_root_is_searched_one_level` FAILS: `tools/y/SKILL.md` is noted;
- `test_a_declared_skills_path_that_is_no_folder_is_still_noted` PASSES;
- `test_the_probe_plugin_is_named_as_claude_code_names_it` FAILS on its notes;
- Task 1's four tests PASS.

- [ ] **Step 3: Implement**

- `_skill_folders`: keep `os.walk(start)` and its dot-folder filter, so the walk is the one
  design 2 describes. At `start`, keep its sorted, non-dot `dirnames`. At each child, take it as a
  skill when `skills.ENTRY` is in its `filenames`, then set `dirnames[:] = []` whether or not it is
  a skill. Drop `nested` and return `sorted(found)`. Both early returns become `[]` and
  `[(start.name, start)]`. Docstring:

  ```
  Each skill in ``folder``, as its name and its folder, as Claude Code finds them
  (PLUG-19). A declared folder that holds a ``SKILL.md`` is that skill, under its own
  name. Otherwise a skill is a folder directly in ``folder`` that holds one, in name
  order: one level only. A dot folder is not searched, a symlinked folder is not
  entered, and nothing below the first level is opened, so a folder that is no skill
  is silently not one.
  ```
- `_read`: loop `for path, location in _skill_folders(base, folder, notes):`. Delete the
  `folders` and `nested` locals, the `folders.add(location)` line, and the closing loop with its
  comment that wrote the PLUG-40 note.
- The module docstring's "a skill is one folder below ``skills/``" becomes "a skill is one folder
  below ``skills/`` or a declared skills folder, or a declared skill folder itself".

- [ ] **Step 4: Run the tests and the checks**

Run: `pytest tests/test_skill_discovery.py tests/test_plugins.py tests/test_hidden_paths.py tests/test_nested_namespaces.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors (`os` is still used by `_md_files`).

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/plugins.py tests/test_skill_discovery.py tests/test_plugins.py
git commit -m "fix(plugins): find skills one level down, and say nothing of the rest"
```

### Task 3: PLUG-19, PLUG-40 and the changelog

**Files:**
- Modify: `docs/superpowers/specs/plugins.md`: PLUG-19 (L223–226) and PLUG-40 (L228–231), in the
  wiki submodule
- Modify: `docs/superpowers/plans/2026-11-20-plugins-and-loaders-design.md`: its History header
  (L8–21)
- Modify: `CHANGELOG.md`: `[Unreleased]`

**Interfaces:**
- Consumes: Task 2.
- Produces: no names.

- [ ] **Step 1: Write the spec text, exactly**

Replace PLUG-19 with:

"**PLUG-19.** A plugin's skills are found as Claude Code finds them, in each of its skills folders
(PLUG-13). A declared skills path that holds a `SKILL.md` is that one skill. Any other skills
folder holds as skills each folder directly in it that holds a `SKILL.md`, in name order: one level
only, so no folder below one is searched, and a dot folder is never searched. Anything else is
silently not a skill, as Claude Code passes it over: a folder that holds no `SKILL.md` directly, and
a `SKILL.md` deeper than one level below a skills folder, earn no note, no warning and no log line.
A `SKILL.md` inside a skill's folder, `skills/x/inner/SKILL.md`, is one of that skill's files
(PLUG-20, SKL-8), never a skill of its own. A declared skills path that is not a folder inside the
root is noted `skills entry '<path>' is not a folder in the plugin`."

Replace PLUG-40 with:

"**PLUG-40.** *Withdrawn (quick-mcp#76).* A `SKILL.md` deeper than one level below a skills folder
was noted as not served. It is now silently not a skill (PLUG-19)."

In the design's History header, add a bullet at the end of **Overtaken:**

"> - a `SKILL.md` deeper than one level is no longer noted (PLUG-40 withdrawn, #76): it is silently
>   not a skill, as Claude Code passes it over (PLUG-19)."

- [ ] **Step 2: Add the changelog line**

Under `## [Unreleased]`, add a `### Fixed` heading with exactly:

```markdown
- A plugin no longer logs a warning for each `SKILL.md` that isn't one of its skills, such as a sibling plugin's in a shared `skills/` folder.
```

- [ ] **Step 3: Check**

Run: `git -C docs diff` and `git diff CHANGELOG.md`
Expected:
- the wiki changes are exactly the three edits above;
- `[Unreleased]` holds one `### Fixed` entry, and no version heading was added.

Run: `pytest`, then `ruff check .`
Expected: all pass.

- [ ] **Step 4: Commit the wiki, then the pointer and the changelog**

```bash
git -C docs switch issue-75 2>/dev/null || git -C docs switch -c issue-75
git -C docs add superpowers/specs/plugins.md superpowers/plans/2026-11-20-plugins-and-loaders-design.md
git -C docs commit -m "PLUG-19: skills are found as Claude Code finds them; PLUG-40 withdrawn"
git -C docs push -u origin issue-75
git add docs CHANGELOG.md
git commit -m "docs: PLUG-19, PLUG-40 and the changelog for finding skills one level down"
```

## After merge: the check on mcp-kb

This repository cannot run it. Once mcp-kb runs the release with this change, boot it with the
grafana marketplace (`grafana/skills` at `cc33318`), then check:
- the startup log has no `is not served: a skill is one folder below` line (there were 312);
- `skill://grafana/_index.md` and each folder's `_index.md` give the same counts as before, 52
  skills after #74, at the same addresses.
