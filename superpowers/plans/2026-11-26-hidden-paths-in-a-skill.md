# A skill's hidden paths are left out Implementation Plan

> **History.** Written 2026-11-26 for #72 (quick-mcp#74). What it changes is in the living spec:
> [skills](../specs/skills.md) SKL-5, SKL-6 and SKL-7 reworded, a new SKL-24, and
> [plugins](../specs/plugins.md) PLUG-20 points to it, all in Task 3.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A skill's hidden paths (any segment below the skill's root whose name starts with `.`) are
never served, and never cause the skill to be dropped. The rest of the skill is served as usual.

**Architecture:** `load_skill` stops calling `Skill.from_directory`. It walks the folder itself,
pruning hidden entries before they are entered or judged, and refuses everything else as FastMCP's
`scan_files` does, with its wording. It checks FastMCP's limits before reading, builds the skill with
the public `Skill.from_files`, then checks the folder name. Separately, `_unserved` counts a hidden
path as unserved. That covers a catalogue built in code (`without_reserved`) and one a
`load_skills()` override returns (`_without_unserved`). FastMCP's providers, resources and manifests
are untouched.

**Tech Stack:** Python 3.11+, FastMCP 4.2.x (`fastmcp>=4.2,<5`), pytest, ruff.

**Spec:** No separate design file. This plan is the record. #72's notes are the brief, and Dr K
approved them on #72 on 2026-11-26 (`spec approved`), choosing our own short walk. The contract is
SKL-24 and the reworded SKL-5 in [`../specs/skills.md`](../specs/skills.md), written in Task 3.

## The design this settles

1. **What is hidden.** A path inside a skill is hidden when any `/`-segment of it, relative to the
   skill's root, starts with `.`. That covers a file or a folder at any depth: `.env`,
   `.git/config`, `assets/recordings/har/.gitkeep`. The root folder's own name is out of scope,
   because the Agent Skills name rule cannot start with `.`. One predicate,
   `skills._is_hidden(path: str) -> bool`, decides it everywhere.
2. **Our own walk, FastMCP's rules (Dr K's choice).** `skills._scan(root)` replaces FastMCP's
   private `_snapshot.scan_files` (4.2.6) for `load_skill`:
   - **A hidden entry is left out without being judged.** It is recorded and skipped before any
     `lstat`, so a hidden folder is never entered. A symlink or a FIFO under `.venv/` or `.git/`
     does not refuse the skill, and nor does a hidden symlink such as `.envrc`. Its files are never
     counted against the limits.
   - **Everything else is refused exactly as FastMCP refuses it**, as `ValueError`, with its
     wording:
     - a root that is a symlink or not a directory: `skill root must be a directory, not a symlink`;
     - a symlink: `skill contains a symlink: <rel>`;
     - anything neither a regular file nor a directory: `skill contains a non-regular file: <rel>`.

     `<rel>` is `entry.relative_to(root)`, a `Path`, as FastMCP formats it.
3. **The rest is `Skill.from_directory`'s order, verbatim (FastMCP 4.2.6):**
   - `root = path.absolute()`, which does not resolve symlinks, so a symlinked root is refused;
   - scan;
   - FastMCP's own `_validate_limits(count, total_bytes)` on the `stat` sizes, before any file is
     read;
   - `{rel.as_posix(): read_bytes()}`;
   - `Skill.from_files(files)`, which runs every path, `SKILL.md`, limit and frontmatter check;
   - `Skill folder {root.name!r} must match its SKILL.md name {skill.name!r}`.

   The limits come from FastMCP's private `fastmcp.skills.skill._validate_limits`, imported in one
   place with a comment, as `_file_resource` already is. That keeps FastMCP's numbers and wording.
   The alternative is the private `_constants` module and our own copy of the messages. The INVALID
   cases and a parity test catch FastMCP moving it.
4. **Catalogues built in code and per request.** `_unserved(files)` adds hidden paths. So:
   - `without_reserved`, which runs on a catalogue given to `EntryOnlySkillProvider` (`_trimmed`),
     drops them;
   - `_without_unserved`, which runs on what a `load_skills()` override returns, drops them from
     every manifest, so they drop out of reads, folders, indexes, `_manifest` and `skills/list`;
   - folders come from the manifest's files (`_folders_of`), so a folder holding only hidden paths
     is no folder (SKL-11).

   No other change in the providers is needed.
5. **The plugin layer needs no code.** `Plugins._read` loads each skill with `_load_skill`, which now
   leaves hidden paths out. `_Rewrite.skill` rebuilds with `Skill.from_files(dict(skill.files))` from
   that skill, and `_Renderer` serves it, so neither ever holds a hidden path. Task 2 shows this
   with a plugin, rewritten and not.
6. **Quiet.** A hidden path is never named in a WARNING or ERROR. One DEBUG line per skill, when
   there are any, is logged by `kubed.mcp.skills`, exactly
   `skill <name>: hidden paths not served: <p1>, <p2>, …`:
   - from `load_skill`, it names the pruned entries in walk order (`.git`, not every file under it);
   - from `without_reserved`, it names the skill's hidden files, sorted.

   A catalogue loaded per request is trimmed silently (SKL-7). A reserved name inside a hidden path
   (`.git/_index.md`) is hidden, and gets no reserved-name warning.

## Global Constraints

- No public name is added, renamed or retyped. `_scan`, `_from_folder` and `_is_hidden` are private.
  `load_skill`, `without_reserved` and `EntryOnlySkillProvider` keep their signatures.
- Don't replace or subclass a FastMCP provider anew, and don't touch FastMCP's resources or
  manifests. If a step seems to need that, stop and raise it with Dr K on the PR.
- `kubed/` has no `__init__.py`. Do not add one.
- Tests are pytest with no network. A new test module has `pytestmark = pytest.mark.unit`.
- Checks, as CI runs them: `pytest` (test.yml runs it on 3.11 and 3.14 for a pull request) and
  `ruff check .` (lint.yml).
- The refusal messages are FastMCP 4.2.6's, character for character (design 2–3).
- The wiki (`docs/`) is its own repository. Commit there on the wiki branch `issue-72`, then commit
  the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: edit only `[Unreleased]`, with one short line and no version heading.

## Review Focus

1. **`.venv/bin/python`, a symlink inside a hidden folder.** The skill loads and serves its other
   files, and nothing is logged above DEBUG. Pinned in Task 1 by
   `test_a_symlink_in_a_hidden_folder_does_not_refuse_the_skill` (Dr K asked for exactly this case).
2. **A hidden folder larger than the limits**, such as a `.git` with 600 objects. The skill loads,
   because hidden files are not counted. Pinned by `test_hidden_files_do_not_count_against_the_limits`.
3. **A folder that holds only hidden files**, such as `assets/recordings/har/.gitkeep`. That folder,
   and `assets/recordings` above it, are no folder: a directory read is `Directory not found`, and a
   read is a plain miss with no index hint. Pinned in Task 2 by `NO_FOLDER` in
   `test_a_hidden_path_reads_as_a_missing_one`.
4. **A reserved name under a hidden folder**, `.git/_index.md`. It is not served, and it gets no
   reserved-name warning. Pinned by `test_hidden_paths_are_left_out_quietly`.
5. **A rewriter on a plugin whose skill holds hidden files.** It never sees a hidden path, and the
   rebuilt skill serves none. Pinned by `test_a_rewriter_never_sees_a_hidden_path` and the
   `rewritten` server in every Task 2 test.

---

### Task 1: `load_skill` walks the folder, leaving hidden paths out

**Files:**
- Modify: `kubed/mcp/skills.py`:
  - the imports (~L46–55): add `_validate_limits`;
  - "loading" (L91–125): `load_skill`'s docstring, new `_scan` and `_from_folder`, and `_load_skill`;
  - a new `_is_hidden` beside `_is_index` (L128).
- Test: `tests/test_skills.py`: `invalid_skill` and `INVALID` (L80–132), and new tests after
  `test_an_invalid_skill_is_an_error_naming_why` (~L145)

**Interfaces:**
- Consumes: FastMCP 4.2.6's `fastmcp.skills.skill._validate_limits(file_count: int, total_bytes:
  int) -> None`, which raises `ValueError("A skill may contain at most {MAX_SKILL_FILES} files")` or
  `ValueError("A skill may contain at most {MAX_SKILL_BYTES} bytes")`, and the public
  `Skill.from_files(files: Mapping[str, str | bytes]) -> Skill`.
- Produces:
  - `skills._is_hidden(path: str) -> bool`: whether any `/`-segment of `path` starts with `.`;
  - `skills._scan(root: Path) -> tuple[list[Path], list[str]]`: the regular files under `root`, and
    the hidden entries left out as root-relative POSIX strings, both in walk order (each folder's
    entries sorted, depth first). It raises `ValueError` as design 2 says;
  - `skills._from_folder(path: Path) -> tuple[Skill, list[str]]`: design 3, returning the skill
    (not yet trimmed of reserved files) and `_scan`'s hidden list;
  - `_load_skill(path: Path) -> Skill | str`, with an unchanged signature and error log. It logs the
    DEBUG line of design 6 when the hidden list is not empty, then returns `without_reserved(skill)`.

- [ ] **Step 1: Run the full suite first**

Run: `pytest`
Expected: all pass. Record any failure that exists before this change, and do not fix it here.

- [ ] **Step 2: Extend `INVALID`, which guards FastMCP's refusals**

In `invalid_skill`, add three cases:
- `"nested-symlink"`: `make_skill(tmp_path, {"assets/a.txt": "a\n"})`, then `assets/link.md` a
  symlink to `tmp_path / "outside.md"` (written as the `symlink` case writes it);
- `"root-symlink"`: `(tmp_path / "real").mkdir()`, `make_skill(tmp_path / "real", {})`, then
  `tmp_path / "tmp-skill"` a symlink to that folder, and return the link;
- `"too-many-files"`: `make_skill(tmp_path, {f"refs/{i}.txt": "x" for i in range(512)})`, which is
  513 files with `SKILL.md`.

Add to `INVALID`:

```python
    "nested-symlink": "skill contains a symlink: assets/link.md",
    "root-symlink": "skill root must be a directory, not a symlink",
    "too-many-files": "A skill may contain at most 512 files",
```

Also tighten `"folder-mismatch"` to
`"Skill folder 'tmp-skill' must match its SKILL.md name 'some-other-name'"`.

- [ ] **Step 3: Write the new loading tests**

Import `os`, `pathlib` and `sys`, and `fastmcp.skills.skill as fastmcp_skill`. `fifo` is
`pytest.mark.skipif(not hasattr(os, "mkfifo"), reason="needs a FIFO")`.

```python
HIDDEN_FILES = {
    ".gitignore": "*.log\n",
    ".env": "SECRET=1\n",
    ".git/config": "[core]\n",
    "assets/.gitkeep": "",
    "assets/a.txt": "a\n",
    "references/R.md": "# R\n",
}


def test_load_skill_leaves_out_hidden_paths(tmp_path, caplog):
    folder = make_skill(tmp_path, HIDDEN_FILES)
    with caplog.at_level(logging.DEBUG, logger="kubed.mcp.skills"):
        skill = load_skill(folder)
    assert set(skill.files) == {"SKILL.md", "assets/a.txt", "references/R.md"}
    ours = [r for r in caplog.records if r.name == "kubed.mcp.skills"]
    assert [(r.levelno, r.getMessage()) for r in ours] == [
        (
            logging.DEBUG,
            "skill tmp-skill: hidden paths not served: .env, .git, .gitignore, assets/.gitkeep",
        )
    ]


def test_load_skill_is_from_directory_on_an_ordinary_folder():
    ours, theirs = load_skill(DEMO), Skill.from_directory(DEMO)
    assert dict(ours.files) == dict(theirs.files)
    assert ours._manifest == theirs._manifest


def test_a_symlink_in_a_hidden_folder_does_not_refuse_the_skill(tmp_path, caplog):
    folder = make_skill(tmp_path, {"assets/a.txt": "a\n"}, folders=(".venv/bin",))
    (folder / ".venv/bin/python").symlink_to(sys.executable)
    with caplog.at_level(logging.INFO):
        skill = load_skill(folder)
    assert set(skill.files) == {"SKILL.md", "assets/a.txt"}
    assert not caplog.records


def test_a_hidden_symlink_is_left_out(tmp_path):
    folder = make_skill(tmp_path, {})
    (folder / ".envrc").symlink_to(tmp_path / "nowhere")
    assert set(load_skill(folder).files) == {"SKILL.md"}


@fifo
def test_a_special_file_in_a_hidden_folder_does_not_refuse_the_skill(tmp_path):
    folder = make_skill(tmp_path, {}, folders=(".git",))
    os.mkfifo(folder / ".git" / "fsmonitor")
    assert set(load_skill(folder).files) == {"SKILL.md"}


@fifo
def test_a_special_file_outside_a_hidden_folder_refuses_the_skill(tmp_path, caplog):
    folder = make_skill(tmp_path, {})
    os.mkfifo(folder / "pipe")
    with caplog.at_level(logging.ERROR):
        assert load_skill(folder) is None
    assert "skill contains a non-regular file: pipe" in caplog.text


def test_hidden_files_do_not_count_against_the_limits(tmp_path):
    folder = make_skill(tmp_path, {f".git/objects/{i}": "x" for i in range(600)})
    assert set(load_skill(folder).files) == {"SKILL.md"}


@pytest.mark.parametrize("over", ["files", "bytes"])
def test_the_limits_are_checked_before_any_file_is_read(tmp_path, monkeypatch, caplog, over):
    if over == "files":
        folder = make_skill(tmp_path, {f"refs/{i}.txt": "x" for i in range(512)})
        reason = "A skill may contain at most 512 files"
    else:
        monkeypatch.setattr(fastmcp_skill, "MAX_SKILL_BYTES", 1000)
        folder = make_skill(tmp_path, {"big.txt": "x" * 2000})
        reason = "A skill may contain at most 1000 bytes"
    read = []
    plain = pathlib.Path.read_bytes
    monkeypatch.setattr(pathlib.Path, "read_bytes", lambda p: read.append(p) or plain(p))
    with caplog.at_level(logging.ERROR):
        assert load_skill(folder) is None
    assert read == []
    assert reason in caplog.text
```

- [ ] **Step 4: Run them**

Run: `pytest tests/test_skills.py -v`
Expected:
- every `INVALID` case PASSES, the three new ones included, because `from_directory` refuses them
  today;
- both parametrizations of `test_the_limits_are_checked_before_any_file_is_read` PASS;
- `test_load_skill_is_from_directory_on_an_ordinary_folder` PASSES;
- `test_a_special_file_outside_a_hidden_folder_refuses_the_skill` PASSES;
- the five hidden-path tests FAIL. Hidden files are loaded, and the two symlinks, the FIFO and the
  600 files each refuse the skill.

- [ ] **Step 5: Implement**

In `skills.py`:
- Import `_validate_limits` from `fastmcp.skills.skill`. Its comment: "FastMCP 4.2's private limit
  check, run before any file is read, as `Skill.from_directory` runs it: its numbers and its
  wording."
- Add `_is_hidden`, `_scan` and `_from_folder` as the Interfaces block and design 2–3 say. The
  docstring of `_scan` says that it is FastMCP's `scan_files` with one difference: a hidden entry is
  left out unjudged, and a hidden folder is not entered (SKL-24).
- In `_load_skill`, the `try` holds `skill, hidden = _from_folder(path)` in place of
  `Skill.from_directory(path)`. The `(OSError, ValueError)` handler and its log stay as they are.
  After it, if `hidden`, log
  `log.debug("skill %s: hidden paths not served: %s", skill.name, ", ".join(hidden))`. Then
  `return without_reserved(skill)`.
- `load_skill`'s docstring: the skill is built with `Skill.from_files` from the folder's files less
  its hidden paths, with the checks `Skill.from_directory` makes.

- [ ] **Step 6: Run the tests and the checks**

Run: `pytest tests/test_skills.py tests/test_skill_folders.py tests/test_plugins.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 7: Commit**

```bash
git add kubed/mcp/skills.py tests/test_skills.py
git commit -m "feat(skills): load a skill without its hidden paths"
```

### Task 2: No provider serves a hidden path

**Files:**
- Modify: `kubed/mcp/skills.py`: `_unserved` (L133–135) and `without_reserved` (L162–197)
- Create: `tests/test_hidden_paths.py`

**Interfaces:**
- Consumes: `skills._is_hidden` (Task 1). From `tests/skill_server.py`: `GOOD`, `served`,
  `read_directory`, `read_json` and `request`. From `tests/plugin_server.py`: `copy`, and `served`,
  imported as `plugin_served`.
- Produces:
  - `skills._unserved(files: Iterable[str]) -> set[str]`, which now also holds every path for
    which `_is_hidden` is true;
  - `without_reserved(skill: Skill) -> Skill`, with design 6's logging.

- [ ] **Step 1: Write the tests**

`tests/test_hidden_paths.py`, with `pytestmark = pytest.mark.unit`. Its module docstring: "A skill's
hidden paths are never served, by any skill provider, and the rest of the skill is (SKL-24)." It
imports `Client` from `fastmcp`, `INVALID_PARAMS` from `mcp_types`, `QuickMCP` and `skills` from
`kubed.mcp`, `MCPError` from `kubed.mcp.protocol`, and `EntryOnlySkillProvider`, `Skill` and
`serve` from `kubed.mcp.skills`. Its module-level names:

```python
HIDDEN = {
    ".gitignore": "*.log\n",
    ".env": "SECRET=1\n",
    ".git/config": "[core]\n",
    ".git/_index.md": "reserved, and hidden\n",
    "assets/.gitkeep": "",
    "assets/recordings/har/.gitkeep": "",
}
ORDINARY = {"assets/a.txt": "a\n", "references/R.md": "# R\n"}
NO_FOLDER = [".git", "assets/recordings", "assets/recordings/har"]
SERVERS = ["folder", "catalogue", "per-request", "plugin", "rewritten"]
```

Its helpers:
- `class PerRequest(EntryOnlySkillProvider)`, holding one skill, whose `async load_skills()`
  returns `{"tmp-skill": self.skill}`;
- `def build(kind: str, tmp_path: Path) -> tuple[QuickMCP, str, set[str]]`, which returns the
  server, the skill's root URI and the files it serves:
  - `folder`: `served(tmp_path, {**HIDDEN, **ORDINARY})`, at `skill://tmp-skill`;
  - `catalogue`: `serve(mcp.server, [skill])`, where `skill` is
    `Skill.from_files({"SKILL.md": f"---\n{GOOD}\n---\n\n# Tmp\n", **HIDDEN, **ORDINARY})`;
  - `per-request`: `serve(mcp.server, PerRequest(skill))`, with the same skill;
  - `plugin`: `plugin_served((copy(tmp_path, files={f"skills/demo-guide/{p}": b for p, b in
    {**HIDDEN, **ORDINARY}.items()}), None))`, at `skill://t/demo-guide`. It serves
    `{"SKILL.md", "references/GUIDE.md", *ORDINARY}`;
  - `rewritten`: as `plugin`, then `mcp.add_rewriter(lambda site, text: text + "\n<!-- r -->\n")`.

  The first three serve `{"SKILL.md", *ORDINARY}`.
- `def hidden(uri: str, base: str) -> bool`:
  `skills._is_hidden(uri.removeprefix(base + "/"))`;
- `async def miss(client, uri: str) -> tuple[int, str]`: the `MCPError` that `read_resource(uri)`
  raises, as `(code, message.replace(uri, "<uri>"))`.

Every test below except the last takes `@pytest.mark.parametrize("kind", SERVERS)`.

```python
async def test_every_other_file_reads(tmp_path, kind):
    mcp, base, files = build(kind, tmp_path)
    async with Client(mcp.server) as client:
        for path in files:
            assert await client.read_resource(f"{base}/{path}")
        whole = await client.read_skill(f"{base}/SKILL.md")
    assert set(whole.files) == files


async def test_a_hidden_path_reads_as_a_missing_one(tmp_path, kind):
    mcp, base, _ = build(kind, tmp_path)
    folders = [*NO_FOLDER, *(f"{f}/{i}" for f in NO_FOLDER for i in ("_index.md", "_index.json"))]
    async with Client(mcp.server) as client:
        missing = await miss(client, f"{base}/NOPE.md")
        for path in [*HIDDEN, *folders]:
            assert await miss(client, f"{base}/{path}") == missing, path
        for folder in NO_FOLDER:
            with pytest.raises(MCPError) as caught:
                await read_directory(client, uri=f"{base}/{folder}")
            assert caught.value.error.message == "Directory not found"
    assert missing[0] == INVALID_PARAMS


async def test_no_listing_names_a_hidden_path(tmp_path, kind):
    mcp, base, files = build(kind, tmp_path)
    async with Client(mcp.server) as client:
        listed = [str(r.uri) for r in await client.list_resources()]
        folders = {
            f: (await read_directory(client, uri=f"{base}/{f}".rstrip("/")))["resources"]
            for f in ("", "assets", "references")
        }
        indexes = [
            await read_json(client, f"{base}/{f}_index.json")
            for f in ("", "assets/", "references/")
        ]
        index_md = (await client.read_resource(f"{base}/_index.md"))[0].text
        manifest = await read_json(client, f"{base}/_manifest")
        entries = (await request(client, "skills/list"))["skills"]
    named = [
        *listed,
        *(r["uri"] for rows in [*folders.values(), *indexes] for r in rows),
        *(line.split(": ", 1)[0] for line in index_md.splitlines()),
        *(f"{base}/{f['path']}" for f in manifest["files"]),
        *(r["uri"] for e in entries for r in e["resources"]),
    ]
    assert not [u for u in named if hidden(u, base)]
    assert f"{base}/SKILL.md" in [e["uri"] for e in entries]
    assert {f["path"] for f in manifest["files"]} == files
    assert [r["uri"] for r in folders["assets"]] == [f"{base}/assets/a.txt"]


async def test_hidden_paths_are_left_out_quietly(tmp_path, caplog, kind):
    with caplog.at_level(logging.DEBUG, logger="kubed.mcp"):
        mcp, base, _ = build(kind, tmp_path)
        async with Client(mcp.server) as client:
            await client.list_resources()
            await read_directory(client, uri=base)
            await request(client, "skills/list")
    assert not [r for r in caplog.records if r.levelno >= logging.WARNING]
    lines = [
        r.getMessage()
        for r in caplog.records
        if r.name == "kubed.mcp.skills" and "hidden paths not served" in r.getMessage()
    ]
    assert len(lines) == (0 if kind == "per-request" else 1)
    assert all(".env" in line for line in lines)
```

```python
async def test_a_rewriter_never_sees_a_hidden_path(tmp_path):
    files = {f"skills/demo-guide/{p}": b for p, b in {**HIDDEN, **ORDINARY}.items()}
    mcp = plugin_served((copy(tmp_path, files=files), None))
    seen = []

    def rewriter(site, text):
        seen.append(site.path)
        return text + "\n"

    mcp.add_rewriter(rewriter)
    async with Client(mcp.server) as client:
        await client.list_resources()
    skill_paths = [p for p in seen if p.startswith("skills/")]
    assert "skills/demo-guide/assets/a.txt" in skill_paths
    assert not [p for p in skill_paths if skills._is_hidden(p)]
```

- [ ] **Step 2: Run them**

Run: `pytest tests/test_hidden_paths.py -v`
Expected:
- the `folder`, `plugin` and `rewritten` cases PASS, because Task 1's loading already leaves the
  paths out;
- `test_a_rewriter_never_sees_a_hidden_path` PASSES;
- the `catalogue` and `per-request` cases of the first three tests FAIL. The hidden files read,
  and they are in `_manifest`;
- `test_hidden_paths_are_left_out_quietly[catalogue]` FAILS. It finds no DEBUG line, or it finds a
  reserved-name warning for `.git/_index.md`.

- [ ] **Step 3: Implement**

- `_unserved`: also hold every path for which `_is_hidden` is true. Its docstring: "The files never
  served: a hidden path (SKL-24), and a file whose URI the server answers otherwise: an index, the
  root manifest."
- `without_reserved`:
  - the folder-warning loop skips any `rel` for which `_is_hidden` is true;
  - the per-file warning names only the unserved paths that are not hidden;
  - when the skill has hidden files, log the DEBUG line of design 6 once, naming them sorted;
  - it still returns the same skill when `_unserved` is empty, and otherwise
    `Skill.from_files` without the unserved paths.

  Its docstring adds that a hidden path is dropped too, without a warning.
- `_without_unserved` needs no code change. It stays silent.
- `EntryOnlySkillProvider`'s docstring: "A file whose URI the server answers otherwise, or a hidden
  path, is never served."

- [ ] **Step 4: Run the tests and the checks**

Run: `pytest tests/test_hidden_paths.py tests/test_skills.py tests/test_skill_folders.py tests/test_plugins.py tests/test_rewriters.py tests/test_listing_once.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/skills.py tests/test_hidden_paths.py
git commit -m "feat(skills): no provider serves a skill's hidden paths"
```

### Task 3: SKL-24, SKL-5, PLUG-20 and the changelog

**Files:**
- Modify: `docs/superpowers/specs/skills.md`: Use cases (L9–19), SKL-5 (L49–53), SKL-6 (L57–61),
  SKL-7 (L63–65), and a new section after "Reserved names", in the wiki submodule
- Modify: `docs/superpowers/specs/plugins.md`: PLUG-20 (L233)
- Modify: `docs/superpowers/specs/Specification.md`: the Skills row (L21)
- Modify: `CHANGELOG.md`: `[Unreleased]`

**Interfaces:**
- Consumes: Tasks 1 and 2.
- Produces: no names.

- [ ] **Step 1: Write the spec text, exactly**

Add a use case after "A plugin's skill that FastMCP refuses …":
"- A skill folder that holds a `.gitignore`, a `.git/` or a `.venv/` is served without them."

Replace SKL-5 with:

"**SKL-5.** `load_skill(path)` builds a skill with FastMCP's `Skill.from_files` from the folder's
files, less its hidden paths (SKL-24). It makes the checks `Skill.from_directory` makes, with its
wording, and is strict. A folder FastMCP refuses returns None, with one error naming the folder and
the reason. FastMCP refuses a folder for its frontmatter, for a name that is not the folder's, for a
symlink or special file outside a hidden path, or for more than 512 files or 16 MiB. The limits are
counted before any file is read, and hidden paths are not counted. A folder with no `SKILL.md` is no
skill: None, with a warning. A loaded skill comes back without its reserved files (SKL-6)."

In SKL-6, after "the same skill when there are none.", add: "It drops a hidden path too (SKL-24),
without a warning."

In SKL-7, replace "served without its reserved files, silently" with "served without its reserved
files and its hidden paths, silently".

Add a section after "Reserved names":

```markdown
## Hidden paths

**SKL-24.** A hidden path is one with a segment, below the skill's root, whose name starts with `.`:
a file or a folder, at any depth (`.env`, `.git/config`, `assets/.gitkeep`). It is never served:
- it is in no `resources/list`, no folder's children or index, no `_manifest` and no `skills/list`
  entry;
- `resources/read` of its URI fails as a missing URI does;
- a folder that holds only hidden paths is no folder (SKL-11).

A hidden path never causes its skill to be dropped. `load_skill` does not enter a hidden folder, so
nothing under it is read, counted against the limits or judged, and a symlink in `.venv/` is
included in that. A hidden path is left out without a warning or an error, and a reserved name
inside one is not warned of either. `load_skill` and `without_reserved` each log one DEBUG line per
skill naming the hidden paths they left out.
```

In PLUG-20, replace "Each skill is loaded strictly with `load_skill` (SKL-5):" with "Each skill is
loaded strictly with `load_skill` (SKL-5), without its hidden paths (SKL-24):".

In `Specification.md`'s Skills row, replace "reserved names," with "reserved names, hidden paths,".

- [ ] **Step 2: Add the changelog line**

Under `## [Unreleased]`, add a `### Changed` heading with exactly:

```markdown
- A skill's hidden files and folders (names starting with `.`) are no longer served, and the rest of the skill is.
```

- [ ] **Step 3: Check**

Run: `git -C docs diff` and `git diff CHANGELOG.md`
Expected:
- the spec changes are exactly the six edits above;
- `[Unreleased]` holds one `### Changed` entry, and no version heading was added.

Run: `pytest`, then `ruff check .`
Expected: all pass.

- [ ] **Step 4: Commit the wiki, then the pointer and the changelog**

```bash
git -C docs switch issue-72 2>/dev/null || git -C docs switch -c issue-72
git -C docs add superpowers/specs/skills.md superpowers/specs/plugins.md superpowers/specs/Specification.md
git -C docs commit -m "SKL-24: a skill's hidden paths are never served"
git -C docs push -u origin issue-72
git add docs CHANGELOG.md
git commit -m "docs: SKL-24 and the changelog for hidden paths in a skill"
```
