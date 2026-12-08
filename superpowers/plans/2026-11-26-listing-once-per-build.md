# A build lists its skills once Implementation Plan

> **History.** Shipped in 0.5.1. Written 2026-11-26 for #69 (quick-mcp#71). What it changes is in the living spec:
> [plugins](../specs/plugins.md) PLUG-55, which gains two sentences in Task 3. SKL-8 and DLV-8 keep
> their wording and still hold.
> Since then: a `skill://` address behind a gateway prefix is `skill://<target>/...`, not
> `kb+skill://` (0.9.0, GW-13). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

**Goal:** `resources/list` stops rebuilding every skill resource on every call. A build makes its
skills' `SKILL.md` rows once, and each listing hands them out. Whether they are shown is still
decided per request.

**Architecture:** `skills.py` gains one function that makes the `SKILL.md` rows alone, with
FastMCP's own `_file_resource`. `EntryOnlySkillProvider._list_resources` uses it in place of
building every file and every manifest and then filtering them. `_Build` gains `entries`, made by
`Plugins._make`. `_Skills._list_resources` keeps the `listed` gate and returns the build's
`entries`. It never calls `super()`. `_Files._list_resources` already works this way.

**Tech Stack:** Python 3.11+, FastMCP 4.2.x (`fastmcp>=4.2,<5`), pytest, ruff.

**Spec:** No separate design file. This plan is the record. #69's notes are the brief, and Dr K
approved it on #69 on 2026-11-26: "Build once per plugin generation, as you proposed, not off the
loop", with the scope limited to `resources/list`. The contract is PLUG-55 in
[`../specs/plugins.md`](../specs/plugins.md).

## The design this settles

1. **Once per build, on the loop.** Moving the work to a thread would spend the same CPU under the
   GIL, and `/health` would still wait. A build is already one per (generation, view key, prefix)
   (PLUG-55, GW-6). `serve`, `set_view` and `add_rewriter` already replace the memo. So the rows
   live on the build, and invalidation costs nothing new.
2. **What a build holds.** It holds `entries`: one `SkillFileResource` per skill in its catalogue,
   for `SKILL.md`, in catalogue order. Each is made by FastMCP's `_file_resource(provider, path,
   manifest, "SKILL.md", file)` from the build's own catalogue, so a rewritten or prefixed build
   lists its rewritten description (PLUG-56, GW-5). The provider is the server's one `_Skills`. The
   rows are made eagerly in `_make`, in both branches. That is one pydantic resource per skill per
   build (about 90 for mcp-kb), small beside what `_make` already does. It needs no guard, and the
   build stays frozen.
3. **What stays per request.** These stay per request:
   - the `listed` gate (DLV-8, SKL-8), read from `_resolved()` on every call;
   - every read of a skill's file, with its heading title (SKL-10);
   - a folder's children, and so `resources/directory/read`, and an index when the build is not
     rewritten;
   - `skills/list`, and its `_is_served` checks.

   Dr K ruled these out of scope. They were about 3 s of the 20.7 s profiled. If round 4 shows them
   mattering, they get their own issue.
4. **The plain provider.** `EntryOnlySkillProvider._list_resources`, used by `skills.serve`, builds
   only the `SKILL.md` rows, from `self._request_manifests()`. That is FastMCP's own once-per-request
   load, with its path checks, so SKL-2's refusals and SKL-19 hold as they do today. It no longer
   builds a resource for every file and a `SkillManifestResource` for every skill, only to drop
   them. That provider has no build, so it still lists per request.
5. **Two private FastMCP names, each read in one place in `skills.py`:**
   - `fastmcp.skills.provider._file_resource`, so a row is exactly FastMCP's (SKL-1, SKL-8);
   - `Skill._manifest`, which FastMCP 4.2.6's `SkillCatalogProvider.load_manifests` reads.

   `_Skills` cannot call its own `load_manifests` in `_make`, because that pins and would recurse.
   The parity tests catch FastMCP moving either name.
6. **A listing no longer path-checks the plugin layer's catalogue.** `_Skills` stops calling
   `_request_manifests` to list. A plugin's catalogue is checked when the plugin enters a set:
   - nesting by `_nested` (PLUG-20);
   - names by `load_skill` (SKL-5);
   - a rename by PLUG-59.

   Reads still go through `_request_manifests`.
7. **The rows come from the `Skill` objects, never from the folder.** Both paths make a row from
   `Skill` objects that already exist, and neither reads the disk:
   - a build makes its rows from its own catalogue's `Skill` objects (`_manifests(catalogue)`);
   - the plain provider makes its rows from the manifests of the catalogue it serves.

   So it does not matter how a `Skill` was made. #72, queued behind this PR, will make each one
   with `Skill.from_files` from its files minus hidden paths, where `_load_skill` calls
   `Skill.from_directory` today (`skills.py:110`). That changes how a skill is made and nothing
   here. A `Skill` from `from_files` carries `_manifest` as one from `from_directory` does:
   `without_reserved` and every rewritten build already serve such skills. This PR does not touch
   `load_skill` or `_load_skill`.

## Global Constraints

- No public name is added, renamed or retyped. `skills._entries`, `skills._manifests` and
  `_Build.entries` are private. This is a `release:patch` performance fix.
- `kubed/` has no `__init__.py`. Do not add one.
- Tests are pytest with no network. Every new test module has `pytestmark = pytest.mark.unit`.
- Checks, as CI runs them: `pytest` (test.yml runs it on 3.11 and 3.14 for a pull request) and
  `ruff check .` (lint.yml).
- A listed row is byte-for-byte what it is today: compare wire dicts, not just URIs (SKL-8).
- Do not change how a skill is loaded: `load_skill` and `_load_skill` (`kubed/mcp/skills.py`
  ~L94–119) stay as they are. That is #72's. Nothing added here reads a skill folder, and no
  `Path` reaches `_entries`, `_manifests` or `_rows`.
- The wiki (`docs/`) is its own repository. Commit there on the wiki branch `issue-69`, then
  commit the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: edit only `[Unreleased]`, with one short line and no version heading.

## Review Focus

1. **A row object shared across requests** is never changed by what FastMCP does with a listing,
   its transforms and its sort included. If it were, a second caller would see the first caller's
   edits. Pinned by Task 2's `test_the_rows_are_fastmcps`, which lists three times and checks the
   build's rows against FastMCP's afterwards. `_Files` already shares its rows this way.
2. **A set served with no skills, after one with some.** `_Skills` stays on the server, the
   catalogue is empty, `entries` is `()`, and no skill row is listed. Pinned in Task 2's
   `test_a_new_set_lists_its_own_descriptions`.
3. **Two callers on one build** with different `X-MCP-Listed` values: each gets its own list, and
   the memo holds one build. Pinned by `test_listed_kinds_are_per_caller_on_one_build`.
4. **A prefixed and an unprefixed caller** in one generation: each lists its own build's
   description. The prefixed one has `kb+skill://` written into it. Pinned by
   `test_each_prefix_lists_its_own_rows`.
5. **The plain `skills.serve` provider** still lists exactly FastMCP's rows, and builds one per
   skill, not one per file. Pinned by Task 1's two tests.

---

### Task 1: `EntryOnlySkillProvider` builds only the `SKILL.md` rows

**Files:**
- Modify: `kubed/mcp/skills.py`: imports (~L46–48), two new functions in "the provider" section
  (after `_without_unserved`, ~L459), `EntryOnlySkillProvider._list_resources` (L534–539)
- Test: `tests/test_skills.py`: two tests after `test_the_listing_names_the_skill_once` (~L172)

**Interfaces:**
- Consumes: FastMCP 4.2.6's `fastmcp.skills.provider._file_resource(provider:
  SkillManifestProvider, path: str, manifest: SkillManifest, file_path: str, file: SkillFile) ->
  SkillFileResource`, and `SkillManifestProvider._request_manifests(self) -> dict[str,
  SkillManifest]`.
- Produces:
  - `skills._entries(provider: SkillManifestProvider, manifests: Mapping[str, SkillManifest]) ->
    tuple[SkillFileResource, ...]`: one row per manifest that has `ENTRY`, in the mapping's order,
    each `_file_resource(provider, path, manifest, ENTRY, manifest.files[ENTRY])`;
  - `skills._manifests(catalogue: Mapping[str, Skill]) -> dict[str, SkillManifest]`: each skill's
    `_manifest`, as FastMCP 4.2.6's `SkillCatalogProvider.load_manifests` reads it. Its docstring
    says that this is the one place `_manifest` is read.

- [ ] **Step 1: Run the full suite first**

Run: `pytest`
Expected: all pass. Record any failure that exists before this change, and do not fix it here.

- [ ] **Step 2: Write the two tests**

Import `SkillManifestProvider` from `fastmcp.skills.provider`, and `SkillFileResource` from
`kubed.mcp.skills`, unless the module already has them.

```python
async def test_the_listing_builds_one_row_per_skill(monkeypatch):
    """Not a resource per file and a manifest per skill, only to drop them."""
    made = []
    plain = skills._file_resource

    def counted(provider, path, manifest, file_path, file):
        made.append(file_path)
        return plain(provider, path, manifest, file_path, file)

    monkeypatch.setattr(skills, "_file_resource", counted)
    async with Client(demo().server) as client:
        await client.list_resources()
    assert made == ["SKILL.md"]  # demo-skill has four files
```

```python
async def test_the_rows_are_fastmcps():
    mcp = demo()
    provider = next(
        p for p in mcp.server.providers if isinstance(p, skills.EntryOnlySkillProvider)
    )
    oracle = [
        skills._wire(r)
        for r in await SkillManifestProvider._list_resources(provider)
        if isinstance(r, SkillFileResource) and r.file_path == skills.ENTRY
    ]
    async with Client(mcp.server) as client:
        got = [
            r.model_dump(by_alias=True, exclude_none=True, mode="json")
            for r in await client.list_resources()
            if str(r.uri).startswith("skill://")
        ]
    assert oracle
    assert got == oracle
```

- [ ] **Step 3: Run them**

Run: `pytest tests/test_skills.py -k "one_row_per_skill or rows_are_fastmcps" -v`
Expected: `test_the_listing_builds_one_row_per_skill` FAILS, because `kubed.mcp.skills` has no
`_file_resource`, so `monkeypatch.setattr` raises `AttributeError`. `test_the_rows_are_fastmcps`
PASSES. It guards today's rows.

- [ ] **Step 4: Implement**

In `skills.py`, import `_file_resource` and `SkillManifestProvider` from
`fastmcp.skills.provider`, beside `SkillCatalogProvider` and `SkillFileResource`. The comment on
that import says `_file_resource` is FastMCP 4.2.6's private row builder, imported so that a row is
exactly FastMCP's.

Add `_entries` and `_manifests` as the Interfaces block says. `_entries` must look up
`_file_resource` as a module global at call time, because the test patches it there.

Replace the body of `EntryOnlySkillProvider._list_resources` with
`return list(_entries(self, await self._request_manifests()))`. Its docstring says that the
listing is each skill's `SKILL.md` row alone, made from the manifests FastMCP loads once per
request (SKL-8, SKL-19).

- [ ] **Step 5: Run the tests and the checks**

Run: `pytest tests/test_skills.py tests/test_listed.py tests/test_skill_folders.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 6: Commit**

```bash
git add kubed/mcp/skills.py tests/test_skills.py
git commit -m "perf(skills): list each skill's SKILL.md row alone"
```

### Task 2: The build holds its skills' rows

**Files:**
- Modify: `kubed/mcp/plugins.py`:
  - `_Build`: a new field after `folders` (~L1014), with a line in its docstring;
  - `_Skills._list_resources` (L631–635);
  - `Plugins._make`: both `_Build(...)` calls (L1899–1910, L1956–1966);
  - a new `Plugins._rows`, beside `_make`.
- Create: `tests/test_listing_once.py`

**Interfaces:**
- Consumes: `skills._entries`, `skills._manifests` and `skills._file_resource` (Task 1).
  `served`, `copy`, `write`, `skill`, `DEMO`, `ENTRY` and `listed` come from `tests/plugin_server.py`.
  `over_http(mcp, header=None, headers=None)` comes from `tests/gateway_server.py`, and `View`
  from `kubed.mcp.plugins`.
- Produces:
  - `_Build.entries: tuple[SkillFileResource, ...] = ()`;
  - `Plugins._rows(self, catalogue: Mapping[str, skills.Skill]) -> tuple[SkillFileResource,
    ...]`. It returns `()` when `self._skills is None`, and otherwise
    `skills._entries(self._skills, skills._manifests(catalogue))`.

- [ ] **Step 1: Write the tests**

`tests/test_listing_once.py`, with `pytestmark = pytest.mark.unit`. Its module docstring:
"A build makes its skills' `resources/list` rows once, and each caller still gets its own list
(PLUG-55, DLV-8)." Define two helpers:
- `async def skill_rows(client) -> list[dict]`: the client's `list_resources()` rows under
  `skill://`, each `model_dump(by_alias=True, exclude_none=True, mode="json")`;
- `async def build(mcp)`: `(await mcp._plugins.pinned()).build`.

```python
async def test_listing_builds_no_row(monkeypatch):
    made = []
    plain = skills._file_resource

    def counted(*args):
        made.append(args[3])
        return plain(*args)

    monkeypatch.setattr(skills, "_file_resource", counted)
    mcp = served((DEMO, None))
    for _ in range(3):
        assert (await listed(mcp))[2] == [ENTRY]
    assert made == ["SKILL.md"]  # once, with the build, not once per listing
```

```python
@pytest.mark.parametrize("rewritten", [False, True])
async def test_the_rows_are_fastmcps(rewritten):
    mcp = served((DEMO, None))
    if rewritten:
        mcp.add_rewriter(lambda site, text: text + "\n<!-- r -->\n")
    async with Client(mcp.server) as client:
        seen = [await skill_rows(client) for _ in range(3)]
    oracle = [
        skills._wire(r)
        for r in await SkillManifestProvider._list_resources(mcp._plugins._skills)
        if isinstance(r, SkillFileResource) and r.file_path == skills.ENTRY
    ]
    assert oracle
    assert seen == [oracle] * 3
    assert [skills._wire(r) for r in (await build(mcp)).entries] == oracle  # untouched
```

```python
async def test_a_new_set_lists_its_own_descriptions(tmp_path):
    root = copy(tmp_path)
    mcp = served((root, None))
    before = "How to use the demo plugin. Use when a test needs a skill."
    async with Client(mcp.server) as client:
        assert [r["description"] for r in await skill_rows(client)] == [before]
    write(root, {"skills/demo-guide/SKILL.md": "---\nname: demo-guide\ndescription: Changed.\n---\n"})
    staging = mcp.plugin_set()
    staging.add(root)
    mcp.serve(staging)
    async with Client(mcp.server) as client:
        assert [r["description"] for r in await skill_rows(client)] == ["Changed."]
    mcp.serve(mcp.plugin_set())  # a set with no skills
    async with Client(mcp.server) as client:
        assert await skill_rows(client) == []
```

```python
async def test_a_rewriter_added_later_changes_the_rows():
    mcp = served((DEMO, None))
    assert (await listed(mcp))[2] == [ENTRY]  # a build is made and kept
    mcp.add_rewriter(lambda site, text: text.replace("How to use", "How to run"))
    async with Client(mcp.server) as client:
        rows = await skill_rows(client)
    assert rows[0]["description"].startswith("How to run the demo plugin")
```

```python
async def test_listed_kinds_are_per_caller_on_one_build():
    mcp = served((DEMO, None))
    async with (
        over_http(mcp) as plain,
        over_http(mcp, headers={"X-MCP-Listed": ""}) as none,
    ):
        assert [r["uri"] for r in await skill_rows(plain)] == [ENTRY]
        assert await skill_rows(none) == []
        assert [r["uri"] for r in await skill_rows(plain)] == [ENTRY]
    assert len(mcp._plugins._memo.builds) == 1
```

```python
async def test_each_prefix_lists_its_own_rows(tmp_path):
    about = "Start at skill://t/demo-guide/references/GUIDE.md."
    root = copy(tmp_path, files={
        "skills/demo-guide/SKILL.md": f"---\nname: demo-guide\ndescription: {about}\n---\n"
    })
    mcp = served((root, None))
    async with over_http(mcp) as plain, over_http(mcp, header="kb+") as kb:
        assert [r["description"] for r in await skill_rows(plain)] == [about]
        assert [r["description"] for r in await skill_rows(kb)] == [
            about.replace("skill://", "kb+skill://")
        ]
    assert len(mcp._plugins._memo.builds) == 2
```

```python
async def test_each_view_lists_its_own_skills(tmp_path):
    roots = {
        name: write(tmp_path / name, {f"skills/{name}-guide/SKILL.md": skill(f"{name}-guide")})
        for name in ("a", "b")
    }
    mcp = served((roots["a"], "a"), (roots["b"], "b"))
    current = ["a"]
    mcp.plugin_view(lambda: View(current[0], lambda p: p.namespace == current[0]))
    assert (await listed(mcp))[2] == ["skill://a/a-guide/SKILL.md"]
    current[0] = "b"
    assert (await listed(mcp))[2] == ["skill://b/b-guide/SKILL.md"]
    assert len(mcp._plugins._memo.builds) == 2
```

- [ ] **Step 2: Run them**

Run: `pytest tests/test_listing_once.py -v`
Expected:
- `test_listing_builds_no_row` FAILS, with `made == ["SKILL.md"] * 3`, because today every
  listing builds its rows;
- the last assertion of `test_the_rows_are_fastmcps` FAILS, because `_Build` has no `entries`;
- the other five PASS. They guard behaviour that must hold before and after.

- [ ] **Step 3: Implement**

- `_Build`: add `entries: tuple[SkillFileResource, ...] = ()` after `folders`. Its docstring gains:
  "``entries`` is each skill's ``SKILL.md`` row, as ``resources/list`` shows it (SKL-8), made
  with the build."
- `Plugins._rows`, as the Interfaces block says. Its docstring says that the rows are made from
  the build's own catalogue, rewritten or not, with the server's one skills provider, and that
  without one there is no skill to list.
- `_make`: pass `entries=self._rows(catalogue)` to both `_Build(...)` calls, using the catalogue
  that the call passes as `catalogue=`. In the unrewritten branch, take that mapping into a local
  first, so it is built once.
- `_Skills._list_resources`: keep the `listed` gate and its comment. Then
  `return list((await self._plugins.pinned()).build.entries)`. Its comment says that the rows are
  the build's, made once with it (PLUG-55), and that the gate stays per request.

- [ ] **Step 4: Run the tests and the checks**

Run: `pytest tests/test_listing_once.py tests/test_listed.py tests/test_plugin_views.py tests/test_rewriters.py tests/test_gateway.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/plugins.py tests/test_listing_once.py
git commit -m "perf(plugins): a build makes its skills' listing rows once"
```

### Task 3: Measure, then PLUG-55 and the changelog

**Files:**
- Modify: `docs/superpowers/specs/plugins.md`: PLUG-55 (L417–419), in the wiki submodule
- Modify: `CHANGELOG.md`: `[Unreleased]`
- A throwaway script outside the checkout. It is not committed.

**Interfaces:**
- Consumes: Tasks 1 and 2.
- Produces: no names.

- [ ] **Step 1: Time `resources/list` before and after**

Write a script outside the repository, for example `/tmp/listing_bench.py`. It builds a plugin in
a temporary directory with 90 skills (`skills/s<i>/SKILL.md`, named `s<i>`, with a description).
Each skill has 19 more files (`references/r<j>.md`, each with a `# ` heading). The script serves
the plugin with `QuickMCP("t").add_plugin(root)`. Then, in one `Client(mcp.server)`, it times 200
`list_resources()` calls with `time.perf_counter`, and prints p50, p99 and max in ms.

Run it on `main`, through a `git worktree` with an editable install there, and then on this
branch. Expected: this branch's p99 is well under the `main` figure, and far under 1 s. Record
both sets of numbers in your final report, for the PR description. The live check on mcp-kb
(Pyroscope `process_cpu` for `EntryOnlySkillProvider._list_resources`, and `resources/list`
p50/p99) follows mcp-kb's adoption of the release. It is not part of this task.

- [ ] **Step 2: Add PLUG-55's sentences**

At the end of PLUG-55, after "A new generation never reuses an older one's build.", add exactly:

"A build also holds each skill's `resources/list` row (SKL-8), made with it, so a listing builds
none; whether the rows are shown is still each request's (DLV-8). A read of a skill's file, a
folder's children and `skills/list`'s entries are still made per request (SKL-19)."

Leave SKL-8 and DLV-8 as they are.

- [ ] **Step 3: Add the changelog line**

Under `## [Unreleased]`, add a `### Fixed` heading with exactly:
`- Listing resources on a server with many skills no longer stalls it.`

- [ ] **Step 4: Check**

Run: `git -C docs diff` and `git diff CHANGELOG.md`
Expected: PLUG-55 gains the two sentences and no other spec line changes. `[Unreleased]` holds one
`### Fixed` entry, and no version heading was added.

- [ ] **Step 5: Commit the wiki, then the pointer and the changelog**

```bash
git -C docs switch issue-69 2>/dev/null || git -C docs switch -c issue-69
git -C docs add superpowers/specs/plugins.md superpowers/plans/2026-11-26-listing-once-per-build.md
git -C docs commit -m "PLUG-55: a build holds its skills' listing rows"
git -C docs push -u origin issue-69
git add docs CHANGELOG.md
git commit -m "docs: PLUG-55 and the changelog for listing once per build"
```
