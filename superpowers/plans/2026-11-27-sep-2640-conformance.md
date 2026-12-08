# The Skills extension conforms to SEP-2640 final Implementation Plan

> **History.** Shipped in 0.6.0. Written 2026-11-27 for #79 (quick-mcp#84, part of epic #83). What it changes is in
> the living spec: [skills](../specs/skills.md) cites SEP-2640 rule by rule, SKL-14 gains
> `resultType`, and SKL-25 to SKL-29 are new (SKL-30 only if Task 2 finds it), with
> [gateway](../specs/gateway.md) GW-8 citing #82, all in Task 4. Revised the same day on Dr K's
> review: an over-limit skill served per request is logged once, not on every request.
> Since then: the plural `prompts://` and `agents://` are `prompt://` and `agent://` (0.9.0,
> PLUG-77). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

**Goal:** Pin, in tests against built servers in both protocol eras, that kubed-mcp's Skills
extension conforms to [SEP-2640 (Final)](https://modelcontextprotocol.io/seps/2640-skills-extension).
Fix the one known gap, `resultType` on `resources/directory/read`, and the limits if a path gets
past them. Have SKL cite the SEP section for each rule.

**Architecture:** This is mostly tests. A new `tests/test_sep_2640.py` runs the SEP's shapes against
four built servers: a skill folder, a plugin, a rewritten plugin, and a plugin behind a gateway
prefix over HTTP. There is one code line for sure, `"resultType": "complete"` in
`_DirectoryRead.read`, which covers both extensions that bind the method. The limits get code only
if Task 3's probe shows FastMCP's `Skill.from_files` lets a skill past them. No FastMCP provider or
handler is replaced.

**Tech Stack:** Python 3.11+, FastMCP 4.2.x (`fastmcp>=4.2,<5`, 4.2.6 today), pytest, ruff.

**Spec:** There is no separate design file: this plan is the record. #79's notes are the brief, and
the parent #83 approved them on 2026-11-27 (`spec approved`). Dr K's live probe of mcp-kb
(kubed-mcp 0.5.2) found no gap. The contract is the SKL text written in Task 4.

## The design this settles

The SEP, section by section, against the code. Each line says what this plan does about it.

1. **Capability Declaration.** `{"directoryRead": true}` in both eras, beside `resources`
   (SKL-20, SKL-22). This conforms, and `test_the_extension_is_declared_beside_resources` pins it.
   SKL cites the section.
2. **Enumeration via `skills/list`.** FastMCP's handler (SKL-23) is kept.
   - Its envelope conforms, pinned by `test_the_listing_is_the_one_skill`.
   - Pagination is pinned in Task 2 with FastMCP's `list_page_size`: the cursor round-trips, and
     each entry comes whole.
   - An invalid cursor is FastMCP's to answer. It is a recorded deviation (SKL-28), not a fix
     (parent's ruling (c)).
3. **Resources.** Every entry is an array, never `"dynamic"` (SKL-25). Each array is complete:
   a directory walk from the skill's root equals the entry's `resources`, which equals the
   `_manifest` files.
   - `<folder>/_index.md`, `<folder>/_index.json` and `skill://<path>/_manifest` are views, not
     files of the skill, and stay out of `resources`. SKL-26 says so and cites the SEP's
     unlisted-read rule. A `SKILL.md` must not link to them (ruling (a)).
4. **Nested skills.** A catalogue never nests (SKL-2). A `SKILL.md` in a subfolder is an ordinary
   file of its skill, listed in that skill's `resources`, and it gets no entry of its own (SKL-27).
5. **Integrity.** Each entry carries `sha256:<64 lowercase hex>` and `size` over the bytes
   `resources/read` returns. Task 2 pins this on all four servers in both eras, including CRLF
   and binary files, a rewritten build and a prefixed one.
6. **Frontmatter.** It is verbatim: `license`, `metadata`, `allowed-tools` and an unknown field,
   nested values included, are equal in `skills/list`, `skills/get` and the parsed `SKILL.md`.
   A value JSON cannot hold verbatim (a bare YAML date, `.nan`) refuses the skill. That is
   FastMCP's check, already pinned by `INVALID["date"]` and `INVALID["nan"]` in
   `tests/test_skills.py`, and SKL-23 records it.
7. **`skills/get`.** It answers for a skill no listing names. Task 2 pins that the get under
   `X-MCP-Via: local` equals the list entry under `mcp`. An unknown URI answers `-32602` (existing
   tests).
8. **Limits (512 / 16 MiB).** `load_skill` checks them (SKL-5). Every other way to a `Skill` is
   `Skill.from_files`: a catalogue built in code, one a `load_skills()` override returns, and
   `_Rewrite.skill`'s rebuild. Task 3 probes whether it refuses a skill over the limits, and its
   tests hold either way:
   - **(A) It refuses one.** Nothing gets past the limits. A rewrite that grows a skill past them
     already fails as PLUG-59 says. No code changes, and SKL-29 records why.
   - **(B) It does not.** Add `skills._over_limits` and check it in the three places:
     `_trimmed` (a catalogue), `EntryOnlySkillProvider.load_manifests` (per request) and
     `_Rewrite.skill`. A skill over a limit is not served, with an error giving FastMCP's wording.
     It also gets a changelog line.
     - The error comes once, never per request (Dr K, 2026-11-27, as #74 removed the per-view
       hidden-file error). A catalogue and a rewrite log it once already, at build. Per request,
       the skill is refused on every request but logged once per process for each skill path and
       size, through a small seen-set beside the check. The refusal is what keeps it from going
       quiet.

   Hidden paths are never counted. Reserved files are counted, then dropped.
9. **Directory Listing.** This conforms except for `resultType`. Task 1 adds
   `"resultType": "complete"` beside `resources` and `nextCursor`. The SEP's example carries
   `resultType` and `resources` only, unlike agents.py's `complete()`, so there is no shared
   helper and agents.py is untouched (ruling (b)). `_DirectoryRead` serves both the Skills
   extension and the plugin layer's agents extension (`_with_directory_read`), so one line fixes
   both.
10. **Resource Metadata.** The `SKILL.md` row is FastMCP's (SKL-8). Task 2 pins its `mimeType`,
    `description` and `name`. If FastMCP's `name` is not the frontmatter `name`, SKL-30 records it
    and the row stays FastMCP's (ruling (e)).
11. **Backward Compatibility.** `_manifest` is kept (SKL-9, SKL-17). SKL records that it is no SEP
    surface, and that it lists the same files as the entry, with the same digests and sizes.
12. **Gateway.** GW-8 relies on agentgateway prefixing `skills[].uri` and `skills[].resources[].uri`
    itself. GW-8 and SKL-23 cite #82, where that waits for agentgateway 1.8 (ruling (d)). It is
    not an open question here.

## Global Constraints

- Replace or subclass no FastMCP provider or handler. Leave FastMCP's `skills/list`, `skills/get`,
  resources and manifests untouched. If a step seems to need that, stop and raise it with Dr K on
  the PR.
- Add, rename or retype no public name. `_over_limits` (branch B only) is private.
- `kubed/` has no `__init__.py`. Do not add one.
- Tests are pytest with no network. The new module has `pytestmark = pytest.mark.unit`, and every
  server test runs in both eras, `MODES = ["auto", "legacy"]`, where the era matters.
- Checks, as CI runs them: `pytest` (test.yml runs it on 3.11 and 3.14 for a pull request) and
  `ruff check .` (lint.yml). Every task ends with both passing.
- SEP citations in SKL take the form `(SEP-2640: *<section title>*)`, using the SEP's own headings:
  *Capability Declaration*, *Enumeration via `skills/list`*, *Frontmatter*, *Resources*,
  *Integrity and verification*, *Limits*, *Retrieval via `skills/get`*, *Resource Metadata*,
  *Nested skills*, *Directory Listing*, *Backward Compatibility*.
- The wiki (`docs/`) is its own repository. Commit there on the wiki branch `issue-79`, then commit
  the `docs` pointer here. Never push the wiki's `master`.
- CHANGELOG: edit only `[Unreleased]`, with no version heading. It gets one line, or two in
  branch B. The epic sets the release (minor); this PR sets no release label.

## Review Focus

1. **A rewriter that grows a skill past 16 MiB.** The skill is not served for that view, and
   PLUG-59's one error names the file and FastMCP's reason. It is pinned in Task 3 by
   `test_a_rewrite_past_the_limits_fails_the_skill`.
2. **A `SKILL.md` in a skill's subfolder** (`examples/inner/SKILL.md`). It is a listed file of the
   enclosing skill, never an entry of its own, and `skills/get` of it is `-32602`. It is pinned in
   Task 2 by `test_a_nested_skill_md_is_a_file_of_its_skill`.
3. **CRLF and binary files after a rewrite and behind a prefix.** The digest and size are over the
   bytes a read returns. This is pinned in Task 2 by `test_every_file_verifies` on all four
   servers, with `FILES` carrying CRLF text (and a binary file in the folder server).
4. **A per-request catalogue (`load_skills()` override) holding a skill over the limits.** It is
   refused on every request and logged once, not once per request. It is pinned in Task 3 by
   `test_a_skill_over_the_limits_is_never_served[per-request-*]`, which makes two requests.
5. **A folder read on a plugin's `prompts://` tree**, which the agents extension binds. It carries
   `resultType` too. It is pinned in Task 1 by `test_a_prompts_folder_read_is_complete`.

---

### Task 1: `resources/directory/read` carries `resultType`

**Files:**
- Create: `tests/test_sep_2640.py`
- Modify: `kubed/mcp/skills.py`: `_DirectoryRead.read` (L399–408) and the class docstring (L384–389)

**Interfaces:**
- Consumes:
  - from `tests/skill_server.py`: `GOOD`, `make_skill`, `served`, `request`, `read_directory`,
    `read_bytes`, `read_json`;
  - from `tests/plugin_server.py`: `copy`, and `served` imported as `plugin_served`;
  - from `tests/gateway_server.py`: `kit`, `over_http`.
- Produces, in `tests/test_sep_2640.py`, for Tasks 2 and 3:
  - `MODES = ["auto", "legacy"]` and `SERVERS = ["folder", "plugin", "rewritten", "prefixed"]`;
  - `FILES: dict[str, str]`, the extra files of the folder, plugin and rewritten skills;
  - `connect(kind: str, tmp_path: Path, mode: str) -> AsyncContextManager[tuple[Client, str]]`,
    which yields an open client and the skill's root URI;
  - `async def walk(client: Client, uri: str) -> set[str]`: every file URI under folder `uri`,
    found by `resources/directory/read` alone, recursing into every `inode/directory` child and
    following `nextCursor`;
  - `async def entry_of(client: Client, root: str) -> dict`: the `skills/list` entry whose `uri` is
    `f"{root}/SKILL.md"`, following `nextCursor`.

- [ ] **Step 1: Run the full suite first**

Run: `pytest`
Expected: all pass. Record any failure that predates this change, and don't fix it here.

- [ ] **Step 2: Write the module, its helpers and the failing tests**

Module docstring: "The Skills extension against SEP-2640 (Final), against built servers in both
eras: what a host acting on a skill checks, it checks here." Its names:

```python
MODES = ["auto", "legacy"]
SERVERS = ["folder", "plugin", "rewritten", "prefixed"]
FILES = {
    "references/GUIDE.md": "# Guide\n\nRead references/deep/NOTE.md.\n",
    "references/deep/NOTE.md": "# Note\r\nline one\r\nline two\r\n",
    "scripts/run.sh": "#!/bin/sh\necho hi\n",
}
```

`connect` is an `asynccontextmanager`:
- `folder`: `served(tmp_path, {**FILES, "assets/logo.bin": b"\x00\xff\r\n"})`, root
  `skill://tmp-skill`, with `Client(mcp.server, mode=mode)`;
- `plugin`: `plugin_served((copy(tmp_path, files={f"skills/demo-guide/{p}": b for p, b in
  FILES.items()}), None))`, root `skill://t/demo-guide`;
- `rewritten`: as `plugin`, then `mcp.add_rewriter(lambda site, text: text + "\n<!-- r -->\n")`;
- `prefixed`: `over_http(kit(tmp_path), header="kb+", mode=mode)`, root `skill://lib/guide`.

The tests:

```python
@pytest.mark.parametrize("mode", MODES)
@pytest.mark.parametrize("kind", SERVERS)
async def test_a_directory_read_is_complete(tmp_path, kind, mode):
    async with connect(kind, tmp_path, mode) as (client, root):
        page = await read_directory(client, uri=root)
    assert page["resultType"] == "complete"
    assert page["resources"]


@pytest.mark.parametrize("mode", MODES)
async def test_a_prompts_folder_read_is_complete(tmp_path, mode):
    """The agents extension binds the method on a plugin server (PLUG-68)."""
    mcp = plugin_served((copy(tmp_path), None))
    async with Client(mcp.server, mode=mode) as client:
        page = await read_directory(client, uri="prompts://t")
    assert page["resultType"] == "complete"
```

- [ ] **Step 3: Run them**

Run: `pytest tests/test_sep_2640.py -v`
Expected:
- every `legacy` case FAILS with `KeyError: 'resultType'`;
- each `auto` case FAILS the same way, unless FastMCP fills `resultType` for extension results
  in the 2026 era. Record which in the PR's report: that is the brief's check before the fix.

- [ ] **Step 4: Implement**

In `_DirectoryRead.read`, the result starts as
`{"resultType": "complete", "resources": children[start:end]}`, with `nextCursor` added as today.
Add to the class docstring: "Its result is the SEP's: `resultType` `complete`, a page of
`resources`, and `nextCursor` while more remain."

- [ ] **Step 5: Run the tests and the checks**

Run: `pytest tests/test_sep_2640.py tests/test_skill_folders.py tests/test_prompt_and_agent_resources.py tests/test_gateway_addresses.py -v`
Expected: all PASS.

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 6: Commit**

```bash
git add kubed/mcp/skills.py tests/test_sep_2640.py
git commit -m "fix(skills): resources/directory/read carries resultType complete"
```

### Task 2: The SEP's shapes, pinned

**Files:**
- Modify: `tests/test_sep_2640.py`

**Interfaces:**
- Consumes: Task 1's `MODES`, `SERVERS`, `FILES`, `connect`, `walk` and `entry_of`.
  - From `tests/test_skills.py`: `header(text) -> object`, which is the YAML front matter.
  - From `tests/test_via.py`: `make(tmp_path) -> QuickMCP` and `PLUGIN_SKILLS`.
  - `QuickMCP(name, **fastmcp_options)` passes `list_page_size` through to `FastMCP`.
- Produces:
  - `three(**options) -> QuickMCP`: a server named `t` with three catalogue skills, `alpha`,
    `beta` and `gamma`, each `Skill.from_files({"SKILL.md": f"---\nname: {n}\ndescription: The {n}
    skill.\n---\n", "a.md": "# A\n"})`, passing `options` to `QuickMCP`. Task 3 does not use it.
  - The values Task 4 writes into SKL: `ROW_NAME` and `PAGED_CURSOR`.

- [ ] **Step 1: Write the tests**

```python
DIGEST = re.compile(r"sha256:[0-9a-f]{64}")
VIEWS = ("/_manifest", "/_index.md", "/_index.json")


@pytest.mark.parametrize("mode", MODES)
@pytest.mark.parametrize("kind", SERVERS)
async def test_every_file_verifies(tmp_path, kind, mode):
    async with connect(kind, tmp_path, mode) as (client, root):
        entry = await entry_of(client, root)
        reads = {
            r["uri"]: read_bytes((await client.read_resource(r["uri"]))[0])
            for r in entry["resources"]
        }
    for resource in entry["resources"]:
        data = reads[resource["uri"]]
        assert DIGEST.fullmatch(resource["digest"]), resource["uri"]
        assert resource["digest"] == f"sha256:{hashlib.sha256(data).hexdigest()}"
        assert resource["size"] == len(data), resource["uri"]


@pytest.mark.parametrize("mode", MODES)
@pytest.mark.parametrize("kind", SERVERS)
async def test_every_file_is_listed_once_and_nothing_else(tmp_path, kind, mode):
    """Complete (SKL-25): a walk, the entry and the manifest agree; no view is a file (SKL-26)."""
    async with connect(kind, tmp_path, mode) as (client, root):
        entry = await entry_of(client, root)
        walked = await walk(client, root)
        manifest = await read_json(client, f"{root}/_manifest")
        index = (await client.read_resource(f"{root}/_index.md"))[0].text
        got = await request(client, "skills/get", uri=entry["uri"])
    assert isinstance(entry["resources"], list)
    named = [r["uri"] for r in entry["resources"]]
    assert len(named) == len(set(named))
    assert entry["uri"] in named
    assert set(named) == walked == {f"{root}/{f['path']}" for f in manifest["files"]}
    assert {(f"{root}/{f['path']}", f["hash"], f["size"]) for f in manifest["files"]} == {
        (r["uri"], r["digest"], r["size"]) for r in entry["resources"]
    }
    assert not [u for u in named if u.endswith(VIEWS)]
    assert index  # the views still read by exact URI
    assert got["skill"] == entry


@pytest.mark.parametrize("mode", MODES)
async def test_the_listing_pages_whole_entries(mode):
    async with Client(three().server, mode=mode) as client:
        whole = (await request(client, "skills/list"))["skills"]
    pages, cursor = [], None
    async with Client(three(list_page_size=1).server, mode=mode) as client:
        while True:
            page = await request(
                client, "skills/list", **({} if cursor is None else {"cursor": cursor})
            )
            pages.append(page["skills"])
            if (cursor := page.get("nextCursor")) is None:
                break
        got = [
            (await request(client, "skills/get", uri=e["uri"]))["skill"]
            for p in pages
            for e in p
        ]
    assert [len(p) for p in pages] == [1, 1, 1]
    assert [e for p in pages for e in p] == whole == got
    assert [e["uri"] for e in whole] == [
        f"skill://{n}/SKILL.md" for n in ("alpha", "beta", "gamma")
    ]


PAGED_CURSOR = "ignored"  # Step 3 may set it to INVALID_PARAMS


@pytest.mark.parametrize("paged", [False, True], ids=["one-page", "paged"])
async def test_an_invalid_list_cursor(paged):
    """SKL-28: FastMCP's handler answers it; the base protocol SHOULD say -32602."""
    mcp = three(list_page_size=1) if paged else three()
    async with Client(mcp.server) as client:
        first = await request(client, "skills/list")
        try:
            got = await request(client, "skills/list", cursor="not-a-cursor")
            answer = "ignored" if got["skills"] == first["skills"] else got
        except MCPError as exc:
            answer = exc.error.code
    assert answer == (PAGED_CURSOR if paged else "ignored")


FRONT = (
    "name: tmp-skill\n"
    "description: A skill for tests.\n"
    "license: Apache-2.0\n"
    "allowed-tools: Read Grep\n"
    "metadata:\n  version: '2.1.0'\n  owner: team-a\n"
    "x-unknown:\n  deep: [1, two]\n  flag: true\n"
)
EXPECTED = {
    "name": "tmp-skill",
    "description": "A skill for tests.",
    "license": "Apache-2.0",
    "allowed-tools": "Read Grep",
    "metadata": {"version": "2.1.0", "owner": "team-a"},
    "x-unknown": {"deep": [1, "two"], "flag": True},
}


@pytest.mark.parametrize("mode", MODES)
async def test_the_frontmatter_is_verbatim(tmp_path, mode):
    mcp = served(tmp_path, {}, front=FRONT)
    async with Client(mcp.server, mode=mode) as client:
        entry = (await request(client, "skills/list"))["skills"][0]
        got = (await request(client, "skills/get", uri=entry["uri"]))["skill"]
        text = (await client.read_resource(entry["uri"]))[0].text
    assert entry["frontmatter"] == got["frontmatter"] == header(text) == EXPECTED
    assert entry["uri"].rsplit("/", 2)[-2] == entry["frontmatter"]["name"]


ROW_NAME = "demo-skill"  # Step 3 may set it to FastMCP's value


async def test_the_skill_md_row():
    """SEP-2640 Resource Metadata: mimeType, description and name (SKL-8, SKL-30)."""
    async with Client(demo().server) as client:
        row = next(r for r in await client.list_resources() if str(r.uri) == ENTRY_URI)
    assert row.mime_type == "text/markdown"
    assert row.description == description()
    assert row.name == ROW_NAME


async def test_a_nested_skill_md_is_a_file_of_its_skill(tmp_path):
    inner = "---\nname: inner\ndescription: An inner skill.\n---\n\n# Inner\n"
    mcp = served(tmp_path, {"examples/inner/SKILL.md": inner})
    async with Client(mcp.server) as client:
        entries = (await request(client, "skills/list"))["skills"]
        with pytest.raises(MCPError) as caught:
            await request(client, "skills/get", uri="skill://tmp-skill/examples/inner/SKILL.md")
    assert [e["uri"] for e in entries] == ["skill://tmp-skill/SKILL.md"]
    assert "skill://tmp-skill/examples/inner/SKILL.md" in [
        r["uri"] for r in entries[0]["resources"]
    ]
    assert caught.value.error.code == INVALID_PARAMS


async def test_an_unlisted_skill_is_still_got(tmp_path):
    """Under X-MCP-Via local the plugin's skills are unlisted, and skills/get answers each
    with the entry the listing gives under mcp (SKL-23, DLV-9, DLV-10)."""
    mcp = make(tmp_path)
    async with over_http(mcp) as client:
        listed = {e["uri"]: e for e in (await request(client, "skills/list"))["skills"]}
    async with over_http(mcp, headers={"X-MCP-Via": "local"}) as client:
        unlisted = [e["uri"] for e in (await request(client, "skills/list"))["skills"]]
        got = {u: (await request(client, "skills/get", uri=u))["skill"] for u in PLUGIN_SKILLS}
    assert not [u for u in unlisted if u in PLUGIN_SKILLS]
    assert got == {u: listed[u] for u in PLUGIN_SKILLS}
```

Import `re`, `hashlib`, `MCPError` from `kubed.mcp.protocol`, `INVALID_PARAMS` from `mcp_types`,
`Skill` and `serve` from `kubed.mcp.skills`, and `demo`, `ENTRY_URI` from `skill_server`.
Import `description` and `header` from `test_skills`.

- [ ] **Step 2: Run them**

Run: `pytest tests/test_sep_2640.py -v`
Expected: all PASS, apart from up to three results that Step 3 records rather than fixes:
- `test_the_skill_md_row` FAILS on `name` if FastMCP's row is named otherwise.
- `test_the_listing_pages_whole_entries` FAILS with `[3]` pages if FastMCP's `skills/list` does
  not page by `list_page_size`.
- `test_an_invalid_list_cursor[paged]` FAILS if a paged listing refuses the cursor.

Anything else that fails is a gap the probe did not see. Stop and report it on the PR; don't
fix it in this task.

- [ ] **Step 3: Record what FastMCP does**

Each of these changes a value or an assertion only, never code:
- **Row name.** If `test_the_skill_md_row` failed, set `ROW_NAME` to the `name` pytest printed,
  with the comment "FastMCP's row, kept (SKL-30)". Task 4 then writes SKL-30.
- **Paging.** If FastMCP did not page, change the assertion to `[len(p) for p in pages] == [3]`,
  with the comment "FastMCP's skills/list does not page by list_page_size (SKL-28)". Task 4
  writes SKL-28's paged sentence to match.
- **Paged cursor.** If the paged case raised, set `PAGED_CURSOR = INVALID_PARAMS`, with the
  comment "a paged listing refuses it (SKL-28)".

Run: `pytest tests/test_sep_2640.py -v`
Expected: all PASS. Write each recorded value into the PR's report.

- [ ] **Step 4: Run the checks**

Run: `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 5: Commit**

```bash
git add tests/test_sep_2640.py
git commit -m "test(skills): pin the Skills extension against SEP-2640 final"
```

### Task 3: No served skill exceeds the limits

**Files:**
- Modify: `tests/test_sep_2640.py`
- Modify, in branch B only:
  - `kubed/mcp/skills.py`: a new `_over_limits` after `_unserved` (~L202), plus `_trimmed`
    (L519–527) and `EntryOnlySkillProvider.load_manifests` (L599–602);
  - `kubed/mcp/plugins.py`: `_Rewrite.skill` (L1410–1420).

**Interfaces:**
- Consumes:
  - FastMCP 4.2.6's module `fastmcp.skills.skill`, imported as `fastmcp_skill`, whose
    `MAX_SKILL_BYTES` `_validate_limits` reads when it is called;
  - `plugin_server.DEMO`, the demo plugin's folder.
- Produces, in branch B only:
  - `skills._over_limits(files: Mapping[str, int]) -> str | None`, where `files` maps each served
    path to its size. It returns FastMCP's `_validate_limits` message when the skill is over a
    limit, and None otherwise.
  - `skills._OVER_LIMITS_LOGGED: set[tuple[str, int, int]]`, a module-level seen-set of
    `(catalogue path, file count, total bytes)`: the per-request skills already logged in this
    process.

- [ ] **Step 1: Write the tests**

```python
def over_the_limits(monkeypatch, over: str) -> tuple[dict[str, str], str]:
    """A skill's files over one limit, and FastMCP's reason."""
    if over == "files":
        return (
            {"SKILL.md": f"---\n{GOOD}\n---\n", **{f"r/{i}.txt": "x" for i in range(512)}},
            "A skill may contain at most 512 files",
        )
    monkeypatch.setattr(fastmcp_skill, "MAX_SKILL_BYTES", 1000)
    return (
        {"SKILL.md": f"---\n{GOOD}\n---\n", "big.txt": "x" * 2000},
        "A skill may contain at most 1000 bytes",
    )


class PerRequest(EntryOnlySkillProvider):
    def __init__(self, skill: Skill) -> None:
        super().__init__()
        self.skill = skill

    async def load_skills(self) -> dict[str, Skill]:
        return {"tmp-skill": self.skill}


@pytest.mark.parametrize("how", ["catalogue", "per-request"])
@pytest.mark.parametrize("over", ["files", "bytes"])
async def test_a_skill_over_the_limits_is_never_served(monkeypatch, caplog, over, how):
    """Refused on every request, and logged once: two requests here."""
    files, reason = over_the_limits(monkeypatch, over)
    try:
        skill = Skill.from_files(files)
    except ValueError as exc:
        assert reason in str(exc)  # FastMCP refuses it: there is no Skill to serve
        return
    monkeypatch.setattr(skills, "_OVER_LIMITS_LOGGED", set())  # no other test's skill
    mcp = QuickMCP("t")
    with caplog.at_level(logging.ERROR):
        serve(mcp.server, [skill] if how == "catalogue" else PerRequest(skill))
        async with Client(mcp.server) as client:
            for _ in range(2):
                assert (await request(client, "skills/list"))["skills"] == []
                with pytest.raises(MCPError):
                    await client.read_resource("skill://tmp-skill/SKILL.md")
    errors = [r.getMessage() for r in caplog.records if r.levelno == logging.ERROR]
    assert len(errors) == 1
    assert "tmp-skill" in errors[0] and reason in errors[0]


async def test_a_rewrite_past_the_limits_fails_the_skill(tmp_path, monkeypatch, caplog):
    folder = DEMO / "skills" / "demo-guide"
    size = sum(p.stat().st_size for p in folder.rglob("*") if p.is_file())
    monkeypatch.setattr(fastmcp_skill, "MAX_SKILL_BYTES", size + 100)
    mcp = plugin_served((copy(tmp_path), None))
    mcp.add_rewriter(
        lambda site, text: text + "x" * 200 if site.path.endswith("/SKILL.md") else text
    )
    with caplog.at_level(logging.ERROR):
        async with Client(mcp.server) as client:
            entries = [e["uri"] for e in (await request(client, "skills/list"))["skills"]]
    errors = [r.getMessage() for r in caplog.records if r.levelno == logging.ERROR]
    assert "skill://t/demo-guide/SKILL.md" not in entries
    assert len(errors) == 1
    assert "failed on skills/demo-guide/SKILL.md" in errors[0]
    assert "so skill://t/demo-guide/SKILL.md is not served" in errors[0]
    assert f"A skill may contain at most {size + 100} bytes" in errors[0]
```

Import `logging`, `fastmcp.skills.skill as fastmcp_skill`, `QuickMCP` and `skills` from
`kubed.mcp`, `EntryOnlySkillProvider` from `kubed.mcp.skills`, and `DEMO` from `plugin_server`.
The `monkeypatch.setattr` on `_OVER_LIMITS_LOGGED` is reached only in branch B, where the name
exists.

- [ ] **Step 2: Run them, which settles the branch**

Run: `pytest tests/test_sep_2640.py -k "limits" -v`
Expected:
- **Branch A:** `Skill.from_files` raises, so both `test_a_skill_over_the_limits_is_never_served`
  cases return early and PASS, and `test_a_rewrite_past_the_limits_fails_the_skill` PASSES
  through `_Rewrite.skill`'s existing `except ValueError`. There is no code to write: go to Step 5.
- **Branch B:** the catalogue and per-request cases FAIL with `AttributeError` on
  `_OVER_LIMITS_LOGGED`, and the rewrite case FAILS, because the skill is served with no error.
  Write which branch it was into the PR's report.

- [ ] **Step 3 (branch B only): Implement**

- `_over_limits(files)`: call `_validate_limits(len(files), sum(files.values()))`, return the
  `ValueError`'s message, or None. The same private import as `_from_folder`, with FastMCP's
  numbers and wording.
- `_trimmed`: after `without_reserved`, leave out an authored skill for which `_over_limits`,
  over its files' sizes, is not None. Log once
  `log.error("skill %s is over the Skills extension's limits, so it is not served: %s", skill.name, reason)`.
  A file's size is `len(data)`, with `str` data encoded as UTF-8.
- `EntryOnlySkillProvider.load_manifests`: after `_without_unserved`, leave out a manifest for
  which `_over_limits({p: f.size for p, f in m.files.items()})` is not None, on every request.
  Log the same error only when `(path, len(m.files), total bytes)` is not yet in
  `_OVER_LIMITS_LOGGED`, then add it. The key is the skill's path and size, so a skill that
  changes size is logged again. A skill `_trimmed` already left out never reaches this check.
- `_Rewrite.skill`: after the name check, if `skills._over_limits(...)` over `built`'s files is
  not None, call `self._failed(served, None, entry, what, reason)` and return None (PLUG-59).

- [ ] **Step 4 (branch B only): Run them**

Run: `pytest tests/test_sep_2640.py -k "limits" -v`
Expected: all PASS.

- [ ] **Step 5: Run the checks**

Run: `pytest tests/test_sep_2640.py tests/test_skills.py tests/test_plugins.py tests/test_rewriters.py tests/test_listing_once.py -v`, then `pytest`, then `ruff check .`
Expected: all pass, and ruff reports no errors.

- [ ] **Step 6: Commit**

Branch A:

```bash
git add tests/test_sep_2640.py
git commit -m "test(skills): no path serves a skill over the SEP-2640 limits"
```

Branch B:

```bash
git add kubed/mcp/skills.py kubed/mcp/plugins.py tests/test_sep_2640.py
git commit -m "fix(skills): a skill over the SEP-2640 limits is not served on any path"
```

### Task 4: SKL cites the SEP, GW-8 cites #82, and the changelog

**Files** (all in the wiki submodule except the changelog):
- Modify `docs/superpowers/specs/skills.md`:
  - the intro (L1–7);
  - SKL-5, SKL-8, SKL-9, SKL-14, SKL-17, SKL-20, SKL-22, SKL-23 and SKL-24;
  - a new section after "The Skills extension".
- Modify `docs/superpowers/specs/gateway.md`: GW-8 (L89–94).
- Modify `docs/superpowers/specs/Specification.md`: the Skills row (L21).
- Modify `CHANGELOG.md`: `[Unreleased]`.

**Interfaces:**
- Consumes: Task 1's fix, Task 2's `ROW_NAME` and `PAGED_CURSOR` and its paging result, and
  Task 3's branch.
- Produces: no names.

- [ ] **Step 1: Write the spec text, exactly**

At the end of the intro paragraph, add: "The Skills extension is
[SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension) (Final). A rule that
carries one of its sections cites it as (SEP-2640: *section*)."

Append these citations, each at the end of its requirement:
- SKL-5: " (SEP-2640: *Limits*; every other path: SKL-29)"
- SKL-8: " (SEP-2640: *Resource Metadata*)"
- SKL-14: " (SEP-2640: *Directory Listing*)"
- SKL-20 and SKL-22: " (SEP-2640: *Capability Declaration*)"
- SKL-24: " Being no file of the skill, a hidden path is in no entry's `resources` (SEP-2640: *Resources*)."

In SKL-14, replace "returns `{"resources": [...]}`" with
"returns `{"resultType": "complete", "resources": [...]}`".

At the end of SKL-9, add: "SEP-2640 names FastMCP's per-skill `_manifest` as diverging from its
design (SEP-2640: *Backward Compatibility*). It is no SEP surface: a host acting on a skill uses
the skill's entry. It lists the same files as the entry, with the same digests and sizes (SKL-23),
and is kept for `Client.read_skill` and for resource-mode clients."

At the end of SKL-17, add: "Neither is a file of the skill (SKL-26)."

At the end of SKL-23, add:
"Each rule carries the SEP section it comes from:
- Every entry names each file once, `SKILL.md` included (SEP-2640: *Resources*).
- A digest is `sha256:` and 64 lowercase hex characters, and both it and `size` are over the
  bytes `resources/read` returns (SEP-2640: *Integrity and verification*).
- `frontmatter` is the `SKILL.md` header verbatim, every field kept: `license`, `metadata`,
  `allowed-tools` and any other. A header that JSON cannot hold verbatim, such as a bare YAML
  date or `.nan`, refuses the skill (SKL-5), so no entry renders one otherwise
  (SEP-2640: *Frontmatter*).
- `skills/get` answers for a skill no listing names, as under `X-MCP-Via: local` (DLV-9, DLV-10)
  (SEP-2640: *Retrieval via `skills/get`*).
- The envelope is SEP-2640: *Enumeration via `skills/list`*'s, and its paging is SKL-28.
- Behind a gateway an entry's URIs are structured and never prefixed (GW-8, #82)."

Add a section after "The Skills extension":

```markdown
## SEP-2640 conformance

**SKL-25.** Every entry's `resources` is an array naming every file the skill serves. No entry is
`"dynamic"`: every skill served is a fixed set of files, built before it is served
(SEP-2640: *Resources*).

**SKL-26.** `<folder>/_index.md`, `<folder>/_index.json` and `skill://<path>/_manifest` are views
for resource-mode clients. They are found by exact URI and are not files of the skill, so they are
in no entry's `resources` (SKL-6, SKL-12). A host acting on a skill treats a read of an unlisted
file as a verification failure, equal to a digest mismatch (SEP-2640: *Integrity and
verification*), so it refuses these reads. A skill's `SKILL.md` must not link to them.
`NameTheIndex`'s hint (SKL-18) and a server's instructions that name a `_manifest` are for
resource-mode clients and for proxies that refuse unknown methods.

**SKL-27.** A catalogue never nests one skill inside another (SKL-2). A `SKILL.md` in a folder
below a skill's root is an ordinary file of that skill, listed in its entry's `resources`, and has
no entry of its own: `skills/get` of its URI fails as SKL-23 says (SEP-2640: *Nested skills*).

**SKL-28.** A known deviation. `skills/list` is FastMCP's handler, and with no list page size set
it is one page and ignores any cursor. The base protocol says an invalid cursor SHOULD fail with
`-32602`. <PAGED> It is FastMCP's to change, and this package does not replace the handler
(SEP-2640: *Enumeration via `skills/list`*).

**SKL-29.** No served skill exceeds 512 files or 16 MiB (SEP-2640: *Limits*). <LIMITS> Hidden paths
are never counted (SKL-24). Reserved files are counted, then dropped (SKL-6).
```

`<PAGED>` is one sentence, chosen by Task 2's results:
- If FastMCP paged and the paged cursor was ignored: "With `list_page_size` set it pages, a
  `nextCursor` round-trips and an entry is never split, and an invalid cursor is still ignored."
- If FastMCP paged and the paged cursor was refused: "With `list_page_size` set it pages, a
  `nextCursor` round-trips, an entry is never split, and an invalid cursor fails with `-32602`."
- If FastMCP did not page: "It does not page by `list_page_size` either: the listing is always
  one page."

`<LIMITS>` depends on Task 3's branch:
- **A:** "`load_skill` counts them before reading (SKL-5). FastMCP's `Skill.from_files`, which
  builds every other skill (a catalogue's, a per-request one's and a rewritten one's), refuses one
  over them with the same wording. A rewrite that takes a skill over a limit fails it as PLUG-59
  says."
- **B:** "`load_skill` counts them before reading (SKL-5). A skill given to
  `EntryOnlySkillProvider` over a limit is not served, with one error naming it and FastMCP's
  reason. One that `load_skills()` returns is refused on every request, and that error is logged
  once per process for each skill path and size.
  A rewrite that takes a skill over a limit fails it as PLUG-59 says."

Only if Task 2 recorded a `ROW_NAME` other than `demo-skill`, add:

```markdown
**SKL-30.** FastMCP's `SKILL.md` row (SKL-8) is named `<the form ROW_NAME shows, as a rule: for
example <path>/SKILL.md>`, not the frontmatter `name` that SEP-2640's *Resource Metadata* says it
SHOULD be. The row is FastMCP's and is kept.
```

and append " (SKL-30)" to SKL-8.

In GW-8, at the end, add: "Through agentgateway, that the gateway prefixes a Skills entry's `uri`
and each file's `uri` itself waits on its 1.8 release, tracked in #82."

In `Specification.md`'s Skills row, replace "the Skills extension" with
"the Skills extension and its SEP-2640 conformance".

- [ ] **Step 2: Add the changelog line**

Under `## [Unreleased]`, add a `### Fixed` heading with exactly:

```markdown
- `resources/directory/read` results carry `resultType: "complete"`, as SEP-2640 has them.
```

In branch B, add under it:

```markdown
- A skill over the Skills extension's limits (512 files, 16 MiB) is never served, whichever way it was built.
```

- [ ] **Step 3: Check**

Run: `git -C docs diff` and `git diff CHANGELOG.md`
Expected:
- the spec changes are exactly the edits above, with `<PAGED>` and `<LIMITS>` resolved and no
  `<…>` placeholder left;
- `[Unreleased]` holds one `### Fixed` heading with one entry (two in branch B), and no version
  heading was added.

Run: `pytest`, then `ruff check .`
Expected: all pass.

- [ ] **Step 4: Commit the wiki, then the pointer and the changelog**

```bash
git -C docs switch issue-79 2>/dev/null || git -C docs switch -c issue-79
git -C docs add superpowers/specs/skills.md superpowers/specs/gateway.md superpowers/specs/Specification.md superpowers/plans/2026-11-27-sep-2640-conformance.md
git -C docs commit -m "SKL: cite SEP-2640 rule by rule, SKL-25 to SKL-29, resultType on directory reads"
git -C docs push -u origin issue-79
git add docs CHANGELOG.md
git commit -m "docs: SEP-2640 conformance in SKL, and the changelog"
```
