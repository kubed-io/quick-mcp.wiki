# Skill text files and the nesting guard Implementation Plan

> **History.** Written 2026-11-25 for #37 (quick-mcp#39), in the family of
> [material delivery](2026-11-24-material-delivery-design.md), after step 4 and before step 5. What
> it builds is in the living spec: [plugins](../specs/plugins.md) (PLUG-75, PLUG-76), written this
> round and *(proposed)* until the task that builds each row drops the tag. It also edits PLUG-3,
> PLUG-18, PLUG-50, PLUG-58 and PLUG-66, and [skills](../specs/skills.md) SKL-9, each in the task
> that changes the code under it.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A skill's JSON, YAML, TOML and script files read as text, and rewriters and the gateway
prefix reach them. A plugin whose namespace would sit inside another plugin's skill is refused when
it enters a set. Two follow-ups from #20 land too: a test that no served address has a dot
segment, and the changelog line for #20's refusals.

**Architecture:**
- One new module, `kubed/mcp/_media.py`, owns what a text file is (PLUG-75).
- `skills.EntryOnlySkillProvider` serves every non-entry file as a `SkillFileResource` subclass
  that reads by that rule.
- The build's rewriter loop (`_Rewrite.skill`) asks the same module, so reads and rewrites agree
  on what is text.
- The guard is one check in `PluginSet._carry`, the single door every plugin enters a set through
  (`add`, `keep`, and so `add_plugin`).

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pytest, ruff.

**Spec:** [`docs/superpowers/specs/plugins.md`](../specs/plugins.md): PLUG-75 under "Skills" and
PLUG-76 under "Namespaces". The rows are the contract. #37's notes are the brief, approved by Dr K,
and this plan records the calls they leave to the builder.

## The design this settles

This is a small change. The spec rows say what a client sees, and these are the calls below them.

1. **One definition, in `_media.py`.** `media_type(path)`, `text_like(path)` and
   `text_of(path, data)` replace `_rewrite.text_of`. The extension table is consulted first, so the
   listed extensions have one media type on every machine. `mimetypes` reads the host's
   `/etc/mime.types`, and Python guesses `.ts` as `video/mp2t`. The brief's "guessed type, plus a
   small table for what Python may not guess" is widened to a table for every listed extension.
   That is within the brief's "the exact list is the builder's call".
2. **Strict UTF-8, never replaced.** `text_of` decodes with `errors="strict"` and translates no
   newlines, so `text.encode() == data` and the digests stay those of the bytes. A text-like file
   that is not UTF-8 is a blob with its media type (`text/plain` for a Latin-1 `.txt`). This is
   the named change for kb's K3: a binary in a kb skill reads as a blob, not as text full of
   replacement characters.
3. **The rule lives in `EntryOnlySkillProvider`, so `skills.serve` gets it too.** Its
   `_get_resource` already rebuilds every non-entry `SkillFileResource` to set the description. It
   now builds a `_SkillFile` instead: same fields, the same `file`, `mime_type` from
   `media_type`, and a `read()` that applies `text_of`.
   - FastMCP offers a skill only while each of its files resolves to the `file` its manifest
     lists, so the `file` stays the same.
   - `SKILL.md` stays FastMCP's: it is `text/markdown` already.
   - `children()` builds its rows from `_get_resource`, so the `_index.json` and
     `resources/directory/read` rows follow the new type without further change.
   - `_Renderer` and `_Skills` are subclasses, so rewritten builds follow too. Their rebuilt skills
     come from `Skill.from_files`, whose `str` content reads back as UTF-8 bytes.
   - SKL-9 becomes a pointer to PLUG-75.
4. **PLUG-58 is PLUG-75's definition.** `_Rewrite.skill` calls `_media.text_of`. The chain already
   ends with the gateway prefix (`Plugins._chain`), so widening "text" widens what the prefix and
   `to_mcp_form` write. That matches kb, which prefixes every skill file. Commands and agents are
   `.md` files and do not change.
5. **The guard compares unquoted keys by whole segments.** A key is the catalogue key
   `<namespace>/<name>`, and a namespace is `Plugin.namespace`, already normalised by
   `_namespace` (no leading or trailing `/`). `_within(path, folder)` is
   `path == folder or path.startswith(folder + "/")`. The URI in the reason is `skills._root(key)`.
6. **The guard runs in `_carry`, after the owned-key loop and before `_enter`.** So a refused
   plugin records no owner and leaves the set unchanged. `keep` already wraps a `_carry`
   `PluginError` as `plugin <address> is not served: <reason>`. `add` now wraps one the same way,
   with `served.plugin.address`. `_load` wraps its own refusals, so no refusal is wrapped twice.
   `Plugins.add` re-carries the plugins served now. They were checked when they entered, so the
   check cannot fail there.
7. **The guard replaces FastMCP's late refusal.** Today a set like that is served, and FastMCP
   then refuses the catalogue on every request (SKL-2). The test
   `test_a_skill_nested_in_another_fails_a_rewritten_build_too` pins that failure. With the guard,
   a set never holds a skill inside another, and a view only takes plugins out of a set, so
   `_make`'s `SkillCatalogProvider(catalogue)` check can no longer fail. It is removed, with its
   comment. The test moves to the guard's file as a refusal.
8. **`..` never reaches an address. Reproduce it first, then pin it.** From reading the code:
   - every manifest and marketplace path goes through `_relative`, which drops a path whose
     `PurePosixPath` parts hold `..` (PLUG-12);
   - `PurePosixPath` and `Path` both drop `.` parts;
   - a folder walk yields only real names, and skips dot folders and dot files;
   - `_namespace` refuses `.` and `..`;
   - a renamed agent's address segment is a usable name.

   So the plan expects the test-only branch of the brief: Task 3 pins it. If the test finds a dot
   segment, the fix is the brief's other branch: normalise `place` in `_md_files` below its folder,
   and drop a file that leaves its folder or the root, with a note as PLUG-12 does.

## Global Constraints

- `fastmcp>=4.2,<5`. Python 3.11 is the floor, and it gates every PR.
- `kubed/` has no `__init__.py` (PEP 420).
- No public name is renamed or retyped. `kubed.mcp.skills.SkillFileResource` stays exported.
  `_media` and `_SkillFile` are private.
- `docs/` is the wiki. Commit there on its branch `issue-37`, push it, then commit the `docs`
  pointer here. Never push the wiki's `master`.
- Changelog: only `[Unreleased]`, one short line per entry, all under `### Changed`. Tasks 1, 2
  and 3 add one line each.
- Every task must pass two checks from the repository root, after `pip install -e .[test,tasks]`:
  `pytest` (what `test.yml` runs) and `ruff check .` (what `lint.yml` runs).
- Tests go through `add_plugin` (or `skills.serve`) and a `Client`, with no network, and
  `pytestmark = pytest.mark.unit`. They use `tests/plugin_server.py` (`write`, `copy`, `served`,
  `skill`, `command_md`, `agent_md`, `listed`), `tests/skill_server.py` (`request`,
  `read_bytes`, `read_json`, `read_directory`) and `tests/gateway_server.py` (`kit`,
  `over_http`).
- Parity: selenium-flow's dump stays byte-identical. It has no non-`.md` skill file and one
  namespace. Dr K checks it in QA, with kb's K3 dump showing JSON as text.

## Review Focus

1. **A CRLF or BOM-led `.yaml` / `.json`.** A person expects the read's text to be exactly the
   bytes decoded, CRLF and `﻿` kept, with the digest unchanged. Test in Task 1.
2. **An upper-case extension, `CONFIG.JSON` or `x.YML`.** A person expects the same type as
   lower case. Test in Task 1.
3. **A file with no extension, or one Python cannot guess (`Makefile`, `x.bin`).** A person
   expects a blob as today, `application/octet-stream` where nothing is guessed. Test in Task 1.
4. **A refused plugin's claims.** After the guard refuses a plugin, a person expects a later
   plugin with the same prompt names to enter the set. Test in Task 2.
5. **A namespace written `superpowers/tidy/`, and the server's own namespace.** A person expects
   the guard to see the normalised namespace, and a plugin added with none (the server's name) to
   be checked like any other. Test in Task 2.

---

### Task 1: A skill's text files read and rewrite as text (PLUG-75, PLUG-58, SKL-9)

**Files:**
- Create: `kubed/mcp/_media.py`
- Modify: `kubed/mcp/skills.py` (`_SkillFile`, `EntryOnlySkillProvider._get_resource`)
- Modify: `kubed/mcp/_rewrite.py` (remove `text_of`, and the `mimetypes` and
  `fastmcp.skills.provider` imports that only it used)
- Modify: `kubed/mcp/plugins.py` (import `text_of` from `._media`; `_Rewrite.skill` unchanged
  otherwise)
- Create: `tests/test_skill_text_files.py`
- Modify: `tests/test_rewriters.py` (`test_binary_and_non_utf8_files_pass_untouched`),
  `tests/test_skills.py` (`test_every_file_verifies_against_its_digest`'s "either" comment)
- Modify: `docs/superpowers/specs/plugins.md` (drop *(proposed)* from PLUG-75; PLUG-58 becomes
  "A text file is one PLUG-75 reads as text. Any other file is served as it is, and no rewriter
  sees it."), `docs/superpowers/specs/skills.md` (SKL-9: "as UTF-8 text when it is a text file
  (PLUG-75) and as a blob otherwise"), `CHANGELOG.md`

**Interfaces:**
- Produces, in `kubed/mcp/_media.py`:
  - `TEXT_TYPES: Mapping[str, str]`: PLUG-75's table, by lower-case extension with its dot
    (`".yml": "application/yaml"`), as a `MappingProxyType`.
  - `media_type(path: str) -> str`: `TEXT_TYPES` for `posixpath.splitext(path)[1].lower()`, else
    `mimetypes.guess_type(path)[0]`, else `"application/octet-stream"`.
  - `text_like(path: str) -> bool`: the extension is in `TEXT_TYPES`, or `media_type(path)` is
    `text/*`, one of PLUG-75's seven application types, or ends `+json`, `+xml` or `+yaml`.
  - `text_of(path: str, data: bytes) -> str | None`: `data.decode("utf-8")` when `text_like(path)`
    and it decodes, else None.
- Produces, in `kubed/mcp/skills.py`:
  - `class _SkillFile(SkillFileResource)`, overriding `read()` with the installed FastMCP's
    signature: the file's bytes, then `_media.text_of(self.file_path, data)`, or the bytes when
    that is None.
  - `EntryOnlySkillProvider._get_resource` returns, for a non-entry `SkillFileResource`, a
    `_SkillFile` built from every `SkillFileResource.model_fields` value of FastMCP's resource,
    with two replaced: `description`, worked out as it is today, and
    `mime_type=_media.media_type(resource.file_path)`. Build the field dict first and then
    replace those two keys, since passing them beside `**fields` raises a duplicate-keyword
    error.

- [ ] **Step 1: Read the installed FastMCP's `SkillFileResource`.** Find out how `read()` gets
  the bytes, and whether it decodes `text/*` strictly. If it decodes strictly, `_SkillFile.read`
  can re-encode a `str` result. Otherwise, read the bytes from the source FastMCP reads. Also find
  out how a `skills/list` entry checks that each file "reads as the file it lists" (by `file`, by
  type, or by equality). Note there whether an entry's rows carry a `mimeType`.

- [ ] **Step 2: Write the failing tests** in `tests/test_skill_text_files.py`.

```python
TEXT = {  # under skills/demo-guide/ of copy(tmp_path), written with write_bytes
    "data.json": (b'{"a": 1}\n', "application/json"),
    "conf.yaml": (b"a: 1\r\n", "application/yaml"),           # CRLF kept (Review Focus 1)
    "x.YML": (b"\xef\xbb\xbfa: 1\n", "application/yaml"),     # BOM, upper case (1, 2)
    "CONFIG.JSON": (b"{}", "application/json"),                # Review Focus 2
    "pyproject.toml": (b"[a]\n", "application/toml"),
    "run.sh": (b"echo hi\n", "application/x-sh"),
    "mod.ts": (b"export {}\n", "text/x-typescript"),
}

async def test_a_skills_text_files_read_as_text(tmp_path):
    # served((root, None)); for each name: content = read_resource(f"skill://t/demo-guide/{name}")[0]
    assert content.text == data.decode("utf-8") and content.mime_type == media
    # the skills/list entry's row for it: digest == f"sha256:{sha256(data)}", size == len(data)
    # _manifest's file row: hash and size the same

BLOBS = {
    "logo.png": (b"\x89PNG\r\n\x1a\n", "image/png"),
    "notes.txt": ("café".encode("latin-1"), "text/plain"),   # text-like, not UTF-8
    "bad.json": (b'{"a": "\xff"}', "application/json"),
    "x.bin": (b"\x00\x01", "application/octet-stream"),      # Review Focus 3
    "Makefile": (b"all:\n", "application/octet-stream"),     # Review Focus 3
}

async def test_other_files_read_as_blobs(tmp_path):
    assert getattr(content, "text", None) is None and read_bytes(content) == data
    assert content.mime_type == media
    # the skills/list entry still offers the skill, every digest matching

async def test_the_index_rows_carry_the_media_type(tmp_path):
    # row for data.json in read_json(client, "skill://t/demo-guide/_index.json")
    # and in read_directory(client, uri="skill://t/demo-guide")
    assert row["mimeType"] == "application/json"

async def test_a_catalogue_served_with_serve_reads_the_same(tmp_path):  # SKL-9
    mcp = skill_server.served(tmp_path, {"data.json": b"{}"})
    # read skill://tmp-skill/data.json: text "{}", application/json

def test_the_media_types():
    assert media_type("a/B.YML") == "application/yaml"
    assert media_type("x.ts") == "text/x-typescript"
    assert text_like("x.svg")                           # image/svg+xml
    assert not text_like("x.png") and not text_like("Makefile")
    assert text_of("x.json", b"\xff") is None and text_of("x.json", b"") == ""

async def test_a_rewriter_sees_a_skills_json_and_yaml(tmp_path):  # PLUG-58
    # data.json b'{"root": "${CLAUDE_SKILL_DIR}/x"}', conf.yaml "see: ${CLAUDE_SKILL_DIR}/x\n"
    # mcp.add_rewriter(to_mcp_form)
    assert read("skill://t/demo-guide/data.json") == '{"root": "skill://t/demo-guide/x"}'
    # conf.yaml likewise; the skills/list entry's digests equal sha256 of the text read, encoded

async def test_the_prefix_reaches_a_skills_json(tmp_path):  # GW-5
    # kit(tmp_path) with skills/guide/references/links.json '{"see": "skill://lib/guide/SKILL.md"}'
    # written into KIT_TREE's copy; over_http(mcp, header="kb+")
    assert '"kb+skill://lib/guide/SKILL.md"' in text
    # the skills/list entry's row for links.json: digest == sha256(text.encode())
```

  In `tests/test_rewriters.py`, `test_binary_and_non_utf8_files_pass_untouched` now expects
  `data.json` to be rewritten: `"skills/demo-guide/data.json" in seen` and `config.text ==
  '{"root": "X"}'`, while `logo.png` and `notes.txt` stay untouched and unseen. Rename it
  `test_binary_and_non_utf8_files_pass_untouched_and_json_is_text`. In `tests/test_skills.py`, the
  comment "run.sh is either" becomes "run.sh is text (PLUG-75)".

- [ ] **Step 3: Run them to see them fail**

  Run: `pytest tests/test_skill_text_files.py tests/test_rewriters.py -v`
  Expected: FAIL. `_media` cannot be imported, `.json` reads as a blob, and no rewriter sees it.

- [ ] **Step 4: Implement** the Interfaces above. Then run the Step 1 check: if an entry's rows
  carry a `mimeType` that no longer equals the read's, and the entry stops being offered, stop and
  report it on the PR. Do not override FastMCP's entry.

- [ ] **Step 5: Run** `pytest` and `ruff check .`. Expected: all pass, and
  `tests/test_skill_folders.py` passes unchanged (`run.sh`'s row still reads
  `File from demo-skill skill`).

- [ ] **Step 6: Spec and changelog** (the Files list above). Under `### Changed`: "A skill's JSON,
  YAML, TOML and script files read as text, and rewriters and the gateway prefix reach them."

- [ ] **Step 7: Commit** (wiki first, then here):
  `feat(skills): read a skill's JSON, YAML and script files as text`

---

### Task 2: The nesting guard (PLUG-76)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`_within`, `_nested`, `PluginSet._carry`, `PluginSet.add`;
  remove `_make`'s `SkillCatalogProvider(catalogue)` check and its comment, and the
  `SkillCatalogProvider` import if nothing else uses it)
- Create: `tests/test_nested_namespaces.py`
- Modify: `tests/test_rewriters.py` (delete `test_a_skill_nested_in_another_fails_a_rewritten_build_too`:
  it moves to the new file as a refusal)
- Modify: `docs/superpowers/specs/plugins.md` (drop *(proposed)* from PLUG-76. PLUG-3's list of
  refusals gains "or would sit inside another plugin's skill (PLUG-76)". PLUG-18's first sentence
  gains "and a namespace inside another plugin's skill refuses it as PLUG-76 says". PLUG-50's
  "A clash (PLUG-18, PLUG-64)" becomes "A clash (PLUG-18, PLUG-64, PLUG-76)"), `CHANGELOG.md`

**Interfaces:**
- Produces, in `kubed/mcp/plugins.py`:
  - `_within(path: str, folder: str) -> bool`: design call 5.
  - `_nested(served: _Served, earlier: Iterable[_Served]) -> str | None`: the first reason
    PLUG-76 gives, or None. For each `other` in `earlier`, in order, first each key of
    `other.catalogue` against `served.plugin.namespace`, then each key of `served.catalogue`
    against `other.plugin.namespace`. The reasons are exactly
    `f"namespace {ns} is inside skill {skills._root(key)} of plugin {other.plugin.name}"` and
    `f"skill {skills._root(key)} holds namespace {ns} of plugin {other.plugin.name}"`.
  - `PluginSet._carry` raises `PluginError(reason)` when `_nested(served, self._served)` gives
    one, after its owned-key loop and before `_enter`.
  - `PluginSet.add` wraps a `PluginError` from `_carry` as
    `f"plugin {served.plugin.address} is not served: {exc}"`, as `keep` does.

- [ ] **Step 1: Write the failing tests** in `tests/test_nested_namespaces.py`.

```python
def plugin(tmp_path, name, files):  # a folder with .claude-plugin/plugin.json {"name": name}

ALPHA = {"skills/tidy/SKILL.md": skill("tidy")}
BETA = {"skills/x/SKILL.md": skill("x"), "commands/go.md": command_md()}

@pytest.mark.parametrize("inner", ["superpowers/tidy", "superpowers/tidy/", "superpowers/tidy/more"])
def test_a_namespace_inside_a_skill_is_refused(tmp_path, inner):  # Review Focus 5
    mcp = served((alpha, "superpowers"))
    ns = inner.strip("/")
    with pytest.raises(PluginError, match=re.escape(
        f"plugin {beta} is not served: namespace {ns} is inside skill "
        "skill://superpowers/tidy of plugin alpha")):
        mcp.add_plugin(beta, namespace=inner)
    assert [p.name for p in mcp.plugins] == ["alpha"] and mcp.generation == 1

def test_a_skill_holding_a_namespace_is_refused(tmp_path):
    mcp = served((beta, "superpowers/tidy"))
    # add_plugin(alpha, namespace="superpowers") raises
    # f"plugin {alpha} is not served: skill skill://superpowers/tidy holds namespace "
    # "superpowers/tidy of plugin beta"

def test_a_plugin_with_no_skill_is_refused_too(tmp_path):
    # gamma with commands/go.md only, under superpowers/tidy after alpha: refused, "namespace ..."

def test_the_servers_own_namespace_is_checked(tmp_path):  # Review Focus 5
    mcp = served((alpha, None), name="t")   # skill://t/tidy
    # add_plugin(beta, namespace="t/tidy") raises "... inside skill skill://t/tidy of plugin alpha"

@pytest.mark.parametrize("other", ["superpowers/tidying", "superpowers/tid", "superpowers", "elsewhere/tidy"])
async def test_only_whole_segments_clash(tmp_path, other):
    mcp = served((alpha, "superpowers"), (beta, other))
    assert f"skill://{other}/x/SKILL.md" in (await listed(mcp))[2]

def test_keep_checks_again(tmp_path):
    mcp = served((beta, "superpowers/tidy"))
    staging = mcp.plugin_set()
    staging.add(alpha, namespace="superpowers")
    with pytest.raises(PluginError, match=re.escape(
        f"plugin {beta} is not served: namespace superpowers/tidy is inside skill "
        "skill://superpowers/tidy of plugin alpha")):
        staging.keep(mcp.plugins[0])
    assert [p.name for p in staging.plugins] == ["alpha"]

def test_a_refused_plugin_claims_nothing(tmp_path):  # Review Focus 4
    staging = mcp.plugin_set(); staging.add(alpha, namespace="superpowers")
    # staging.add(beta, namespace="superpowers/tidy") raises
    # gamma {"commands/go.md": command_md()} under "superpowers/other" enters: prompt
    # superpowers_go, which beta would have claimed
    assert [p.name for p in staging.plugins] == ["alpha", "gamma"]

async def test_a_set_without_the_outer_plugin_serves_the_inner(tmp_path):
    # mcp serves alpha under superpowers; staging = plugin_set(); staging.add(beta, namespace="superpowers/tidy")
    # mcp.serve(staging); listed(mcp)[2] == ["skill://superpowers/tidy/x/SKILL.md"]

def test_the_nested_skill_of_before_is_refused_now(tmp_path):  # replaces test_rewriters' test
    # outer {"skills/a/SKILL.md": skill("a")} under "lib"; inner {"skills/x/SKILL.md": ...} under "lib/a"
    # served(...) raises PluginError "namespace lib/a is inside skill skill://lib/a of plugin outer"
```

- [ ] **Step 2: Run them to see them fail**

  Run: `pytest tests/test_nested_namespaces.py -v`
  Expected: FAIL, because nothing is refused. `test_only_whole_segments_clash` and
  `test_a_set_without_the_outer_plugin_serves_the_inner` pass already.

- [ ] **Step 3: Implement** the Interfaces above and design calls 5 to 7.

- [ ] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass, with
  `tests/test_plugin_sets.py` and `tests/test_readers_and_names.py` unchanged.

- [ ] **Step 5: Spec and changelog** (the Files list above). Under `### Changed`: "A plugin whose
  namespace would sit inside another plugin's skill is refused."

- [ ] **Step 6: Commit:** `feat(plugins): refuse a namespace inside another plugin's skill`

---

### Task 3: No dot segment in an address, #20's changelog line, the design's History

**Files:**
- Test: `tests/test_prompt_and_agent_resources.py` (one new test)
- Modify: `kubed/mcp/plugins.py` only if the test finds a dot segment (design call 8)
- Modify: `docs/superpowers/specs/plugins.md` (PLUG-66: after "An address is percent-quoted as a
  skill's URI is, with `/` and `@` kept.", add "No address has a `.` or `..` segment: PLUG-12
  drops a path with `..`, and a `.` segment is no segment."), `CHANGELOG.md`,
  `docs/superpowers/plans/2026-11-24-material-delivery-design.md` (History)

**Interfaces:**
- Consumes: Task 1 and Task 2 as merged; nothing new is produced.

- [ ] **Step 1: Write the test**

```python
async def test_no_address_has_a_dot_segment(tmp_path):
    # plugin.json {"name": "p",
    #   "commands": ["./commands/../x.md", "commands/sub/../z.md", "./commands/./y.md", "./extra/./w.md"],
    #   "agents": ["./agents/../b.md", "./agents/./a.md"]}
    # files x.md, z.md, commands/y.md, extra/w.md (command_md()); b.md, agents/a.md (agent_md(...))
    # mcp = QuickMCP("t"); seen = a rewriter recording site.uri
    # plugin = mcp.add_plugin(root, namespace="kit",
    #                         manifest={"commands": ["./extra/../x.md"]})
    for path in ("./commands/../x.md", "commands/sub/../z.md", "./extra/../x.md"):
        assert f"commands path '{path}' leaves the plugin root" in plugin.components.notes
    assert "agents path './agents/../b.md' leaves the plugin root" in plugin.components.notes
    build = (await mcp._plugins.pinned()).build
    uris = [*build.files, *build.folders, *seen]
    assert all(s not in (".", "..") for u in uris for s in u.split("://", 1)[1].split("/"))
    assert {"prompts://kit/y.md", "prompts://kit/extra/w.md", "agents://kit/a.md"} <= set(build.files)
```

- [ ] **Step 2: Run it**

  Run: `pytest tests/test_prompt_and_agent_resources.py::test_no_address_has_a_dot_segment -v`
  Expected: PASS (design call 8). If it fails, it has reproduced #20's report. Make the fix design
  call 8 names, rerun until it passes, and say in the commit which path let the dot segment
  through.

- [ ] **Step 3: Run** `pytest` and `ruff check .`. Expected: all pass.

- [ ] **Step 4: Spec, changelog and History** (the Files list above).
  - Under `### Changed`, for #20's two refusals: "`prompts://` and `agents://` belong to the
    plugins: a server's own resource there, or a second plugin's prompt at one address, is
    refused."
  - In the design's History, after step 4: "#37 is built (quick-mcp#39): PLUG-75 and PLUG-76."
  - Check that `[Unreleased]` `### Changed` holds this task's line and Task 1's and Task 2's,
    each one line.

- [ ] **Step 5: Commit:** `test(plugins): pin that no served address has a dot segment`

---

## After the tasks

Dr K's QA, not CI: selenium-flow's dump stays byte-identical, and kb's K3 dump (mcp-kb#89) shows a
skill's JSON as text and `kb+`-prefixed, and a binary as a blob.
