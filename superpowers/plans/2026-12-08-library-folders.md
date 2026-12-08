# Library Folders Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#178, written 2026-12-08, the second sub-issue of Epic 11
> (#176). It builds RES-8 and RES-10 of [resources](../specs/resources.md), beside SKL-11 to SKL-18
> of [skills](../specs/skills.md), from the design
> [2026-12-08-resource-libraries-design](2026-12-08-resource-libraries-design.md) and the seams the
> interface plan left
> ([2026-12-08-resource-libraries-interface](2026-12-08-resource-libraries-interface.md), *What is
> left for the next sub-issues*). Hotline's `a2a://` library is the acceptance test.
>
> Built in #178: RES-8 and RES-10 are no longer *(proposed)*; RES-9 stays for #180. A library-only
> server binds directory read with `io.kubed/resources`, not FastMCP's Skills extension; a library
> added after serving starts is served with one warning and directory read left as it was; a
> folder's rows keep the hook's order; `_index.md` spells templates `{path*}`; and only
> `_index.md`, `_index.json` and `_manifest` are barred as a template's value.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://superpowers/subagent-driven-development/SKILL.md (recommended) or
> skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** A library's collections read as folders, as a skill's do: each is a directory resource
with `_index.md` and `_index.json` beside it, rendered from the collection hook's listing for the
request, answered by `resources/directory/read` on a server with no plugin too, and a read of the
folder's own address names its index. A special may be declared unlisted: it reads by its address
and is in no index.

**Architecture:**
- **Reuse the skill folder machinery, add no renderer.** `skills.Folders` (`children(uri)`),
  `skills._index_of` and `_index_md`, `_DirectoryRead` through `skills._with_directory_read`,
  `skills._served_children` and `NameTheIndex` / `FolderNotFound` already serve plugin and skill
  folders. The library side meets `Folders` with `LibraryProvider.children`, and `_index_of` learns
  one optional argument, the template lines of a library's `_index.md`.
- **A folder is found by pattern, listed only at read.** As #177 does for items, a lookup matches
  the address against the declared nodes and calls no hook; the collection hook runs inside the
  read of an index, a directory read, or the not-found of a folder read.
- **A library-only server binds `resources/directory/read` with an extension of its own**,
  `io.kubed/resources`, added with the first library. Whichever of it and the plugin layer's
  extensions registers first binds the method; the others skip it, as SKL-20 and PLUG-68 already
  arrange between the Skills and agents extensions.

**Tech Stack:** Python ≥ 3.11, FastMCP 4.2.7 (`Provider`, `Resource`, `ServerExtension`,
`MethodBinding`), pytest, pytest-asyncio, `fastmcp.Client` over `mcp.server`,
`gateway_server.over_http` for real headers, and `skill_server.read_directory` for the method no
client sends.

**Spec:** [resources](../specs/resources.md) RES-8 and RES-10, with RES-2 (the order templates are
tried in), SKL-11 to SKL-18 (folders, indexes, directory read, the folder miss), SKL-20 (who binds
directory read) and PLUG-68. Task 7 amends these rows; RES-9 stays *(proposed)*, it is #180's.

## Found (probed on `issue-178` at d5c2ad1)

- **A plugin's folder today** (`demo` skill, `tests/skill_server.py`):
  - `resources/read` of `skill://demo-skill/references` is `-32602`, `data {"uri": ...}`, message
    `Resource not found: 'skill://demo-skill/references'. skill://demo-skill/references is a folder:
    read skill://demo-skill/references/_index.md to list it.` (`NameTheIndex`, `skills.py:489`).
  - `_index.md` is `<uri>: <description>\n` per child (`skills._index_md`, `skills.py:343`); a
    `TextResource` built by `skills._index_of(uri, children)` (`skills.py:367`).
  - `resources/directory/read` is `_DirectoryRead` (`skills.py:384`), bound by whichever extension
    registers first through `_with_directory_read` (`skills.py:446`), and it asks every provider's
    `children(uri)` through `_served_children` (`skills.py:799`).
- **A library's collection today** (`Notes`, `tests/library_server.py`):
  - `notes://notes` is the plain miss `Resource not found: 'notes://notes'`.
  - **`notes://notes/_index.md` reads the item** `notes/{note_id}` with `note_id="_index.md"` and
    returns `note _index.md`. The item template takes kubed-mcp's names. Task 2 fixes it.
  - `resources/directory/read` is `-32601 Method not found`: no extension binds it, and the server
    has no `NameTheIndex` (its middleware is the app's own six).
- **A prototype** (an extension `io.kubed/resources` whose `methods()` is
  `_with_directory_read(self, ())` and whose `children` is `_served_children`, plus a `children` on
  `LibraryProvider` and `_name_the_index`) gave, with no plugin: the folder miss naming
  `notes://notes/_index.md`, the same text through the `read_resource` tool, a directory read of
  the hook's rows, and `Directory not found` for `notes://notes/`. Registered before a plugin, it
  bound `resources/directory/read` alone (`_extension_methods`), and the plugin's `prompt://t`
  folder and the library's `notes://notes` both answered through it.
- **An extension cannot be added once serving has started.** `server.add_extension` inside a
  session, in memory or over HTTP, raises `RuntimeError: Cannot register extension ...: the
  server's lifespan has already started.` `add_library` itself still works then (a provider may be
  added late), and a plugin's first `add_plugin` in a session would raise the same.
- **A directory read whose `children` raises** is `-32603 Internal server error`, with no detail.
  But **`NameTheIndex` calls `children` outside FastMCP's read wrapper**: a prototype `children`
  raising `RuntimeError("secret detail")` on a folder read gave `-32603 Internal server error` on
  `resources/read`, and **`Error calling tool 'read_resource': secret detail`** through the tool.
  Decided 5 closes it.
- **`match_uri_template("notes://notes/", "notes://notes/{note_id}")` is None**, so a trailing slash
  is no folder and no item.
- **FastMCP looks a resource up twice per read** when the server has middleware (#177's Found), so
  an index built at lookup would run the collection hook twice. `TextResource.read()` returns the
  `ResourceResult` a provider's `_read` returns.

## Decided

1. **Unlisted specials (RES-10).** `special(path, *, name=None, description=None, mime_type=None,
   listed: bool = True)`. `Node` gains `listed: bool = True` as its last field; a collection and an
   item are always listed (they take no `listed`). An unlisted special reads by its exact address
   and is never a row or a template line of an index; #180's listings read `Node.listed` too.
2. **An entry is an address under the scheme.** `Entry.__post_init__` raises `ValueError` for a
   `path` that is empty, holds `://`, starts or ends with `/`, has an empty segment, or whose last
   segment is `_index.md`, `_index.json` or `_manifest`: `Entry path '<path>': <reason>`. A hook
   that returns one fails its read as any raising hook does.
3. **A collection's address is a folder (RES-2's order, all kinds).** `Libraries._node(uri)` ranks
   every node, collections included, by #177's rule (no variable first, then more literal
   characters, then declaration order). When the winner is a collection, `_get_resource` and
   `_get_resource_template` answer None, so the read is the folder miss; an item never shadows a
   folder that ranks above it. `_node` answers None for any URI whose last segment is `_index.md`,
   `_index.json` or `_manifest`: those are kubed-mcp's in every folder (RES-2, RES-8), never an
   item's value.
4. **How a node belongs to a folder.** A node belongs to the collection whose path is the longest
   proper prefix of its own, segment by segment as written (`{name}` equals `{name}` only).
   `inbox/{message_id}` and `inbox/_next` belong to `inbox`; `agents/{namespace}/{name}` to
   `agents`; with a collection `agents/{namespace}` declared too, to that one. A node under no
   collection (`flow://schema`) belongs to none. `Shape.members(collection: Node) -> tuple[Node,
   ...]` answers it, in declaration order, from `kubed.mcp.resources` (no FastMCP), for #180's page.
5. **A folder's contents.** `Libraries.folder(uri) -> Folder | None`, None when no collection wins
   the address or its hook returns None or raises `NotFound`:
   - **`rows`** (wire `Resource` dicts, what directory read pages and `_index.json` holds):
     1. the hook's entries, **in the hook's order** (an inbox is oldest first; a skill folder is
        sorted, a library's is not), a later entry at an address already listed dropped, and an
        entry at an unlisted special dropped;
     2. then each member with no variable left once the folder's own variables are filled in from
        its address, in declaration order, unless an entry listed its address; unlisted specials
        never.
   - **`templates`** (dicts `{"uriTemplate", "name", "description"}`): each listed member that
     keeps a variable, its folder's variables filled in, spelled as `_template` spells it for
     FastMCP (`{+path}` is `{path*}`), in declaration order. They go into `_index.md` only:
     `_index.json` and directory read are resources, and a template is not one.
   - **A row:** `uri` is `<scheme>://<path>`. For an entry: `name` is the entry's or its path,
     `description` the entry's or else the node's at that address, `mimeType` `inode/directory`
     when a collection is at that address, else the entry's or the node's; a member's row takes
     the node's `name`, `description` and `mime_type` the same way. A field that is None is left
     out, as `skills._wire` leaves it.
   - Nothing is cached: each index read, directory read and folder miss runs the hook once, inside
     that request (RES-3).
   - **A hook that raises** anything but `NotFound` is logged at ERROR on `kubed.mcp.resources`
     with its traceback (`the collection '<path>' of library <who> failed`), and `folder` raises
     `MCPError(code=INTERNAL_ERROR, message="Internal server error")` from None in its place. An
     `MCPError` passes FastMCP's read, `_DirectoryRead`, `NameTheIndex` and the `read_resource`
     tool unchanged, so every road says `Internal server error` and none says the hook's text.
6. **The indexes.** `LibraryProvider._get_resource(uri)` answers `<folder>/_index.md` and
   `<folder>/_index.json` when a collection wins `<folder>` by pattern, with an `_IndexResource`
   (a FastMCP `Resource`, `mime_type` `text/markdown` or `application/json`, named and described
   as `_index_of` names them) that calls `Libraries.folder` in `_read`, so the hook runs once per
   index read, never at a lookup. A folder the hook says is not there makes the index the standard
   miss for the index's URI. `_read` returns `await skills._index_of(uri, rows, templates).read()`.
   `skills._index_of(uri, children, templates=())` and `_index_md(children, templates=())` gain the
   one argument: after the children, one line per template, `<uriTemplate>: <description>`, its
   newlines collapsed as a child's are. `_index.json` is unchanged: the rows, indented 2.
7. **Directory read and the folder miss.** `LibraryProvider.children(uri)` is `folder(uri).rows`
   or None, so the provider meets `skills.Folders` and both `_served_children` and `NameTheIndex`
   find a library's folders with no new code. With the first library, `Libraries._register` adds:
   - `_LibraryFolders`, a `ServerExtension` with `identifier = "io.kubed/resources"`, `settings()`
     `{"directoryRead": True}`, `methods()` `skills._with_directory_read(self, ())`, `children`
     `skills._served_children(self.server, uri)`, and `clone()` `type(self)()`;
   - `AdvertiseLegacyExtensions({"io.kubed/resources": {"directoryRead": True}})`, as SKL-22 does
     for the Skills extension;
   - `skills._name_the_index(server)`.

   All three come after every check has passed, so a refused library leaves none of them. When
   FastMCP refuses the extension because serving has started, the library is still added and
   served (items, specials, indexes, the folder miss): one WARNING on `kubed.mcp.resources`,
   `resources/directory/read is not bound for library <who>: it was added after serving started`,
   and `resources/directory/read` stays whatever it was (bound by a plugin, or not at all).
8. **No gateway work.** A prefixed library address is #179's: GW-4 does not yet take the prefix off
   one, and an index's text names plain addresses. Tests here use no `X-MCP-Resource-Prefix`.

## Global Constraints

- **Python 3.11 floor:** no 3.12+ syntax. `kubed/` has no `__init__.py`.
- **Baseline, 2026-12-08, on `issue-178` at d5c2ad1, Python 3.14.10, FastMCP 4.2.7, pytest
  9.2.0, ruff 0.17.6:**
  - With `STORE_TEST_REDIS_URL=redis://redis.data:6379/15`,
    `.venv/bin/python -m pytest -q -p no:cacheprovider`: **3512 passed, 8 skipped**, 3 min 33 s.
    `ruff check .`: all checks passed.
  - The same with the variable unset: **3265 passed, 255 skipped**, 2 min 40 s.
  - A task's count only goes up: with Redis set, passed is the baseline plus every test the plan
    has added so far, and skipped stays the same.
- **Set-up (once, in the worktree):** `uv venv --python 3.14 .venv && uv pip install --python
  .venv/bin/python -e ".[test,tasks]" && uv pip install --python .venv/bin/python pip` (done for
  this worktree). Run through `.venv/bin/python -m pytest` and `.venv/bin/ruff`; never `uv run` or
  `uv sync`, which write an untracked `uv.lock` (delete one if it appears, never stage it).
- **The checks every task ends with:**
  - `.venv/bin/ruff check .` and `.venv/bin/ruff format --check` on the files the task touched
  - With `STORE_TEST_REDIS_URL=redis://redis.data:6379/15`,
    `.venv/bin/python -m pytest -q -p no:cacheprovider`
  - `.venv/bin/python -m pytest -q -p no:cacheprovider` with the variable unset
- **Shared Redis** is persistent and shared with other worktrees: never `FLUSHDB` or `FLUSHALL`.
- **Import constraints (FAC-11):** `kubed.mcp.resources` still imports only the standard library
  and `kubed.mcp.entrypoints` (`test_importing_the_resources_loads_no_server_library` holds).
- **No reflow of existing code.** `skills._index_of` and `_index_md` gain one keyword argument
  with a default; every existing caller and test is unchanged.
- **Public repository hygiene:** invented names only (`notes://`, `a2a://`, `session://`). No real
  name or hostname.
- Commits are signed (`git commit -S`) and stage exact paths, never `-a`, `git add -A` or `.`. A
  change under `docs/` is a commit in the wiki repository on its `issue-178` branch, then a commit
  of the `docs` pointer.

## File map

- `kubed/mcp/resources.py`: `special(..., listed=)`, `Node.listed`, `Entry.__post_init__`,
  `Shape.members` (Tasks 1, 3).
- `kubed/mcp/_libraries.py`: `_node` over every kind; `Folder`, `Libraries.folder`,
  `LibraryProvider.children`, `_IndexResource`, `_LibraryFolders`, the first library's wiring
  (Tasks 2 to 5).
- `kubed/mcp/skills.py`: `_index_of` and `_index_md` take `templates=()` (Task 4).
- `tests/test_library_interface.py`: Tasks 1, 3.
- `tests/test_library_folders.py`: **new**, Tasks 2 to 5.
- `tests/test_library_serving.py`: `test_a_collections_own_address_is_a_plain_miss` becomes the
  folder miss (Task 5).
- `tests/test_library_hotline.py`: `_next` is `listed=False`; the folder acceptance tests (Task 6).
- `tests/test_skill_folders.py`: `_index_of`'s template lines (Task 4).
- `CHANGELOG.md`, `docs/superpowers/specs/*.md`, this plan's History: Task 7.

## Review Focus

1. **A consuming special is never run by a folder.** Reading `a2a://inbox/_index.md`,
   `_index.json`, the folder `a2a://inbox` and its directory read never calls `_next`'s hook, and
   `_next` is in none of them (Task 6).
2. **An index read runs the collection hook once, and a lookup runs none,** with middleware on the
   server (Task 4).
3. **A hook's failure leaks nothing.** A collection hook that raises gives `Internal server error`
   on an index read, a directory read, a folder read and the `read_resource` tool, never the
   exception's text, which goes to the log (Tasks 3 to 5).
4. **Folders depend on no plugin, in either order.** A library-only server answers directory read;
   with a plugin added before or after the library, `resources/directory/read` is bound once and
   answers both a plugin folder and a library folder (Task 5).
5. **kubed-mcp's names are never an item's.** `<folder>/_index.md` beside a collection is the index;
   anywhere else `_index.md`, `_index.json` and `_manifest` are a miss, never a `{name}` value
   (Task 2).

---

### Task 1: Unlisted specials and checked entries (RES-10, RES-2)

**Files:**
- Modify: `kubed/mcp/resources.py`, `tests/test_library_interface.py`

**Interfaces:**
- Produces: `special(path, *, name=None, description=None, mime_type=None, listed: bool = True)`;
  `Node.listed: bool` (last field, default True; True for every collection and item);
  `Entry.__post_init__` raising `ValueError`.

- [ ] **Step 1: Write the failing tests** in `tests/test_library_interface.py`:
  - `test_a_special_is_listed_unless_it_says_not`: `describe` of a library with
    `@special("inbox/_next", listed=False)` and `@special("inbox/_last")` gives `listed` False and
    True; its collection and item nodes are `listed` True.
  - `test_only_a_special_takes_listed`: `item("x", listed=False)` and
    `collection("x", listed=False)` are a `TypeError` (no such keyword).
  - `test_an_entry_is_a_path_under_the_scheme` (parametrized): `""`, `"a2a://x"`, `"/x"`, `"x/"`,
    `"x//y"`, `"inbox/_index.md"`, `"inbox/_index.json"`, `"_manifest"` each raise `ValueError`
    matching `^Entry path '`; `"tasks/a"`, `"inbox/_next"` and `"a.b-c_d"` construct.
  - Extend `test_a_library_declares_its_tree_in_the_order_written`'s expected tuples only if it
    compares whole `Node`s; it compares five fields, so leave it.
- [ ] **Step 2: Run them, watch them fail:** `.venv/bin/python -m pytest -q
  tests/test_library_interface.py -k "listed or entry_is"`: `TypeError` on `listed=`, and no
  `ValueError` for the bad paths.
- [ ] **Step 3: Implement.** `_Spec` and `Node` gain `listed` (last, default True); `special`
  passes it through `_decorator`; `describe` copies it. `Entry.__post_init__` checks Decided 2's
  rules with `_KUBED_NAMES`; the reasons are `a path is not empty`, `a path is relative to the
  scheme: no scheme, no leading or trailing slash, no empty segment` and `'<last>' is kubed-mcp's
  own name (RES-8)`.
- [ ] **Step 4: Run the task's checks.** Commit: `feat(resources): a special may be unlisted, and
  an entry is a path under the scheme (#178)`.

### Task 2: A collection's address is a folder; kubed-mcp's names are no item's (RES-2, RES-8)

**Files:**
- Create: `tests/test_library_folders.py`
- Modify: `kubed/mcp/_libraries.py`

**Interfaces:**
- Consumes: `describe`, `Node` (Task 1).
- Produces: `Libraries._node(uri: str) -> tuple[type[Library], Node, dict[str, Any] | None] |
  None` over every kind (the `kinds` parameter goes); `Libraries.entries` and `LibraryProvider`
  check the winner's `kind` themselves.

- [ ] **Step 1: Write the failing tests** in `tests/test_library_folders.py`
  (`pytestmark = pytest.mark.unit`). It defines, for this and later tasks:

  ```python
  class Box(Library):
      scheme = "box"
      # Every hook appends (method name, *values) to self.calls, as Notes does.
      @collection("inbox", description="The mail.")
      def mail(self, caller): ...        # self.listing; raised when it is an exception
      # self.listing defaults to [Entry("inbox/a", "a", "first\nline"), Entry("inbox/b")];
      # a test sets it to another list, None, NotFound("x") or RuntimeError("secret detail").
      @item("inbox/{message_id}", description="One message.")
      def message(self, caller, message_id): ...   # f"message {message_id}"
      @special("inbox/_next", description="Takes the next one.", listed=False)
      def cursor(self, caller): ...      # "next"
      @special("inbox/_count", description="How many.")
      def count(self, caller): ...       # "2"
      @collection("{owner}/files", description="Their files.")
      def files(self, caller, owner): ...          # [Entry(f"{owner}/files/f1")]
      @item("{owner}/files/{+path}", description="A file.")
      def file(self, caller, owner, path): ...     # path
      @item("{owner}/{kind}", description="A thing of theirs.")
      def thing(self, caller, owner, kind): ...    # f"{owner} {kind}"
      @item("schema", description="The schema.")
      def schema(self, caller): ...      # "schema": under no collection
  ```

  - `test_a_collections_address_is_never_an_item`: `box://alice/files` matches both the
    collection `{owner}/files` and the item `{owner}/{kind}`; the collection has more literal
    characters, so the read is a miss (code `-32602`, `data == {"uri": "box://alice/files"}`; Task 5
    adds the hint) and `thing` is not called. `box://alice/other` reads `alice other`, and
    `box://alice/files/x/y` reads `x/y`.
  - `test_kubed_names_are_never_an_items_value` (parametrized over `_index.md`, `_index.json`,
    `_manifest`): `box://alice/files/x/<name>` (the `{+path}` item would take it),
    `box://alice/<name>` (the `{owner}/{kind}` item would) and `box://inbox/_manifest` are misses,
    and no hook ran. (`box://alice/files/_index.md` and `box://inbox/_index.md` are left out: they
    are the indexes of Task 4.)
  - `test_entries_still_finds_a_collection_and_only_one`: `entries("box://inbox")` is the hook's
    list; `entries("box://inbox/a")` and `entries("box://schema")` are None.
- [ ] **Step 2: Run them, watch them fail:** `box://alice/files` reads `alice files` through
  `thing`, and `box://alice/files/x/_index.md` reads `x/_index.md` through `file` (as
  `notes://notes/_index.md` read the item in Found).
- [ ] **Step 3: Implement** Decided 3 in `_libraries.py`: `_node(uri)` ranks every node; it
  returns None at once when the URI's last segment (before `?` or `#`) is in `_KUBED_NAMES`
  (import it from `.resources`). `_get_resource` and `_get_resource_template` return None unless
  the winner is an item or a special; `entries` returns None unless it is a collection.
- [ ] **Step 4: Run the task's checks** (`tests/test_library_serving.py` must still pass as is:
  `test_a_collections_own_address_is_a_plain_miss` holds until Task 5). Commit:
  `fix(resources): a collection's address is a folder, and _index names are no item's (#178)`.

### Task 3: What is in a folder: `Shape.members` and `Libraries.folder` (RES-8, RES-10)

**Files:**
- Modify: `kubed/mcp/resources.py`, `kubed/mcp/_libraries.py`, `tests/test_library_interface.py`,
  `tests/test_library_folders.py`

**Interfaces:**
- Consumes: Task 2's `_node`, Task 1's `Node.listed`.
- Produces:
  - `Shape.members(self, collection: Node) -> tuple[Node, ...]` (Decided 4).
  - In `_libraries.py`: `@dataclass(frozen=True) class Folder: rows: list[dict]; templates:
    list[dict]` and `async def Libraries.folder(self, uri: str) -> Folder | None` (Decided 5).

- [ ] **Step 1: Write the failing tests.**
  - In `tests/test_library_interface.py`, `test_a_node_belongs_to_the_nearest_collection`: for a
    copy of `Box` (the interface tests import no FastMCP, so define it there),
    `members(mail)` is the nodes `(message, cursor, count)`; `members(files)` is `(file,)`;
    `schema` and `thing` are members of none. In a subclass that adds a collection `inbox/{box}`
    and an item `inbox/{box}/{n}`, the item belongs to `inbox/{box}`, not to `inbox`; a collection
    `{name}/files` does not take `{owner}/files/{+path}` (variables compare by name).
  - In `tests/test_library_folders.py`, calling `_LIBRARIES[mcp.server].folder(...)` directly (no
    hook of `Box` reads the request):
    - `test_a_folders_rows_are_the_hooks_entries_then_its_own_nodes`: `(await
      folder("box://inbox")).rows` is exactly
      `[{"uri": "box://inbox/a", "name": "a", "description": "first\nline"},
        {"uri": "box://inbox/b", "name": "inbox/b", "description": "One message."},
        {"uri": "box://inbox/_count", "name": "count", "description": "How many."}]`.
    - `test_the_hooks_order_is_kept_and_a_repeat_dropped`: `listing` of `inbox/b`, `inbox/a`,
      `inbox/b` gives rows `inbox/b`, `inbox/a`, then `_count`.
    - `test_an_unlisted_special_is_in_no_folder`: `_next` is in neither `rows` nor `templates`, even
      when `listing` holds `Entry("inbox/_next")`, and `cursor` was not called.
    - `test_a_listed_entry_is_not_repeated_as_a_node`: `listing` of `Entry("inbox/_count",
      description="mine")` gives one `_count` row, with `description` `mine`.
    - `test_a_folders_templates_name_its_items`: `folder("box://inbox").templates ==
      [{"uriTemplate": "box://inbox/{message_id}", "name": "message", "description": "One
      message."}]`; `folder("box://alice/files").templates == [{"uriTemplate":
      "box://alice/files/{path*}", "name": "file", "description": "A file."}]`, the folder's
      `{owner}` filled in, and its rows are `box://alice/files/f1` alone.
    - `test_an_entry_at_a_folder_is_a_directory_row`: a library `Shelf` (scheme `shelf`) with a
      collection `shelf` listing `Entry("shelf/sub")` and a collection `shelf/sub` described `A
      sub-shelf.` gives exactly one row, `{"uri": "shelf://shelf/sub", "name": "shelf/sub",
      "description": "A sub-shelf.", "mimeType": "inode/directory"}`; with `shelf` listing nothing,
      the one row is the member's, named by its method.
    - `test_no_folder_is_none` (parametrized): `box://schema`, `box://inbox/a`, `box://inbox/`,
      `box://other`, `other://inbox`, and `box://inbox` with `listing` None and with
      `NotFound("x")`.
    - `test_folder_runs_the_hook_once_and_caches_nothing`: two calls, two `mail` calls.
    - `test_a_raising_hook_is_an_internal_error_and_logged`: with `listing`
      `RuntimeError("secret detail")`, `folder("box://inbox")` raises `MCPError` with code `-32603`
      and message `Internal server error`; one ERROR record names `inbox` and `Box`, and its
      `exc_info` is the `RuntimeError`.
- [ ] **Step 2: Run them, watch them fail** (`AttributeError: members` / `folder`).
- [ ] **Step 3: Implement.** `Shape.members` compares `path.split("/")` lists: a collection `c`
  takes a node `n` (`n is not c`) when `n`'s segments start with all of `c`'s and are longer, and
  no other collection that also takes `n` has more segments. `Libraries.folder`: `_node(uri)` must
  win as a collection; `entries` gives the hook's list (None stays None); fill the folder's
  variables into each member's path with `re.sub` over `_VARIABLE`; build rows with
  `skills._wire(mcp_types.Resource(...))` (no `_meta`), templates as plain dicts with `_template`'s
  spelling. The row for an entry looks its address up with `_node` (pattern only).
- [ ] **Step 4: Run the task's checks.** Commit: `feat(resources): a library's folder, from its
  hook and its declared nodes (#178)`.

### Task 4: The indexes, `_index.md` and `_index.json` (RES-8, SKL-15)

**Files:**
- Modify: `kubed/mcp/skills.py`, `kubed/mcp/_libraries.py`, `tests/test_skill_folders.py`,
  `tests/test_library_folders.py`

**Interfaces:**
- Consumes: `Libraries.folder`, `Folder` (Task 3).
- Produces: `skills._index_of(uri: str, children: list[dict], templates: Sequence[dict] = ()) ->
  TextResource`; `skills._index_md(children: list[dict], templates: Sequence[dict] = ()) -> str`;
  `_IndexResource` in `_libraries.py`.

- [ ] **Step 1: Write the failing tests.**
  - In `tests/test_skill_folders.py`, `test_an_index_names_templates_after_its_children`:
    `_index_of("x://f/_index.md", [{"uri": "x://f/a", "description": "A"}], [{"uriTemplate":
    "x://f/{id}", "description": "One\nthing"}])` reads `x://f/a: A\nx://f/{id}: One thing\n`;
    the same call for `_index.json` is the children alone, `indent=2`.
  - In `tests/test_library_folders.py`, through `Client(mcp.server)`:
    - `test_a_folders_index_md`: `box://inbox/_index.md` is `text/markdown`, exactly
      these four lines, each ending in `\n`:

      ```text
      box://inbox/a: first line
      box://inbox/b: One message.
      box://inbox/_count: How many.
      box://inbox/{message_id}: One message.
      ```

    - `test_a_folders_index_json`: `box://inbox/_index.json` is `application/json` and loads to
      Task 3's rows.
    - `test_a_templated_folders_index`: `box://alice/files/_index.md` names `box://alice/files/f1`
      and `box://alice/files/{path*}`.
    - `test_an_index_runs_the_hook_once_and_a_lookup_none`: with a no-op `Middleware` on the
      server, one read of `_index.md` runs the `inbox` hook once; `await
      mcp.server.get_resource("box://inbox/_index.md")` runs it zero times.
    - `test_an_index_beside_no_folder_is_a_miss` (parametrized): `box://schema/_index.md`,
      `box://inbox/a/_index.md`, and `box://inbox/_index.json` with `listing` None, each `-32602`
      with `Resource not found: '<index uri>'` and `data == {"uri": <index uri>}`.
    - `test_an_index_of_a_raising_hook_is_masked` (Review Focus 3): with `listing`
      `RuntimeError("secret detail")`, the read is `-32603 Internal server error`.
- [ ] **Step 2: Run them, watch them fail** (`_index_of` takes no `templates`; the index reads as
  a miss since Task 2).
- [ ] **Step 3: Implement.** `_index_md` appends the template lines; `_index_of` passes
  `templates` to the Markdown renderer only (`_INDEXES` entries take `(children, templates)`, the
  JSON one ignoring the second). `LibraryProvider._get_resource`: when the URI's last segment is
  `_index.md` or `_index.json` and `_node(<parent>)` wins as a collection, return an
  `_IndexResource(uri=uri, name=uri.split("://", 1)[-1], description=f"What is in {parent}",
  mime_type=...)` holding the registry; its `_read` calls `folder(parent)`, raises the standard
  miss `MCPError` (as `Libraries.read` does) on None, else returns
  `await skills._index_of(uri, folder.rows, folder.templates).read()`.
- [ ] **Step 4: Run the task's checks** (all of `tests/test_skill_folders.py`,
  `tests/test_plugin_views.py` and `tests/test_gateway_text.py` unchanged). Commit:
  `feat(resources): a library folder's _index.md and _index.json (#178)`.

### Task 5: Directory read and the folder's miss, with or without a plugin (RES-8, SKL-14, SKL-18)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `tests/test_library_folders.py`,
  `tests/test_library_serving.py`

**Interfaces:**
- Consumes: `Libraries.folder` (Task 3).
- Produces: `LibraryProvider.children(uri: str) -> list[dict] | None` (`skills.Folders`);
  `_LibraryFolders` with `identifier = "io.kubed/resources"`; `FOLDERS_ID = "io.kubed/resources"`
  in `_libraries.py`.

- [ ] **Step 1: Write the failing tests** in `tests/test_library_folders.py` (with
  `skill_server.read_directory` and `plugin_server.copy`):
  - `test_a_library_only_server_answers_directory_read`: `read_directory(uri="box://inbox")` is
    `{"resultType": "complete", "resources": <Task 3's rows>}` (ignore `_meta`); with `listing` of
    149 entries (150 rows with `_count`) it pages as 100 with `nextCursor` `"100"`, then 50 with
    none; `box://inbox/` and `box://schema` fail `-32602 Directory not found`; a cursor of `"0"`
    fails `Invalid directory cursor`.
  - `test_a_folders_own_address_names_its_index`: `box://inbox` fails with code `-32602`, `data`
    `{"uri": "box://inbox"}` and the message `Resource not found: 'box://inbox'. box://inbox is a
    folder: read box://inbox/_index.md to list it.`; the `read_resource` tool says the same text as
    a tool error. With `listing` None, or `NotFound("x")`, it is the plain miss.
  - `test_a_folder_of_a_raising_hook_is_masked` (Review Focus 3): with `listing`
    `RuntimeError("secret detail")`, directory read and a read of `box://inbox` are `-32603
    Internal server error`, and the `read_resource` tool's error is `Internal server error` with
    no `secret detail` (the leak in Found).
  - `test_the_extension_is_added_once_with_the_first_library`: after two libraries,
    `mcp.server._extensions` has `io.kubed/resources` once and `_extension_methods` binds
    `resources/directory/read` to it; there is one `NameTheIndex` and one
    `AdvertiseLegacyExtensions` declaring `{"io.kubed/resources": {"directoryRead": True}}`, and
    `client.session.server_capabilities.extensions` has it (as `tests/test_rules_extension.py`
    reads the rules extension's). A server with no library has none of the three.
  - `test_a_refused_library_adds_no_extension`: a library refused for its scheme leaves
    `_extensions`, `middleware` and `providers` as they were.
  - `test_folders_answer_with_a_plugin_in_either_order` (parametrized `"plugin first"`,
    `"library first"`, Review Focus 4): with `copy(tmp_path)` and `Box`, `resources/directory/read`
    is bound once (exactly one identifier in `_extension_methods` has it), and it lists both
    `prompt://t` and `box://inbox`; both folders' misses name their index; one `NameTheIndex`.
  - `test_a_library_added_while_serving_warns_that_directory_read_is_unbound`: inside
    `async with Client(mcp.server)`, `add_library(Box())` succeeds, one WARNING on
    `kubed.mcp.resources` says `resources/directory/read is not bound for library ... it was added
    after serving started`, `box://inbox/_index.md` reads, and directory read is `-32601`.
  - In `tests/test_library_serving.py`, replace `test_a_collections_own_address_is_a_plain_miss`
    with `test_a_collections_own_address_is_a_folder_miss` (the message above, for
    `tasks://tasks`).
- [ ] **Step 2: Run them, watch them fail** (`-32601 Method not found`; the plain miss).
- [ ] **Step 3: Implement** Decided 7. `LibraryProvider.children(uri)` returns `(await
  self._libraries.folder(uri))` rows or None. In `Libraries._register`'s first-library block, after
  `server.add_provider(LibraryProvider(self))` and `serve_tools()`: try
  `server.add_extension(_LibraryFolders())`, and on `RuntimeError` log the warning and go on; then
  `server.add_middleware(AdvertiseLegacyExtensions({FOLDERS_ID: {"directoryRead": True}}))` (only
  when the extension was added) and `skills._name_the_index(server)`.
- [ ] **Step 4: Run the task's checks** (`tests/test_sep_2640.py`, `tests/test_skill_folders.py`
  and `tests/test_prompt_and_agent_resources.py` unchanged). Commit: `feat(resources): library
  folders answer resources/directory/read and name their index (#178)`.

### Task 6: Hotline's `a2a://` folders as the acceptance test

**Files:**
- Modify: `tests/test_library_hotline.py`

**Interfaces:**
- Consumes: everything above, through the public interface only.

- [ ] **Step 1: Write the failing tests.** In the library body, `_next` becomes
  `@special("inbox/_next", description=..., listed=False)` (the `ast` check still passes). Then,
  over `over_http(mcp, headers=RED)`:
  - `test_the_agents_are_a_folder`: `a2a://agents/_index.md` is these three lines, each ending
    in `\n`:

    ```text
    a2a://agents/ns/alpha: first
    a2a://agents/ns/beta: second
    a2a://agents/{namespace}/{name}: An agent's A2A card.
    ```

    With `Hotline-Agents: beta` only `beta`'s line and the template; reading `a2a://agents` names
    `a2a://agents/_index.md`.
  - `test_the_inbox_is_a_folder_without_its_cursor` (Review Focus 1):
    `a2a://inbox/_index.json` rows are `a2a://inbox/a` and `a2a://inbox/b` (names `a`, `b`,
    descriptions `hello`, `again`); `_index.md` adds `a2a://inbox/{message_id}: One message.` and
    has no `_next`; a directory read of `a2a://inbox` is the same rows; after all three,
    `hub.calls == []` and `a2a://inbox/_next` still reads `hello`.
  - `test_a_non_member_has_no_inbox_folder` (MCP-34): with only `Hotline-Tenant`,
    `a2a://inbox/_index.md` is the plain miss and `a2a://inbox` reads as the plain miss, not the
    folder hint, because the hook raises `NotFound`.
  - `test_nothing_is_listed` stays: `resources/list` and `resources/templates/list` are empty in
    #178 (RES-9 is #180's), so `_next` is in neither.
- [ ] **Step 2: Run them, watch them fail** if any task above left a gap; with Tasks 1 to 5 built
  they should pass at once. That is acceptable for an acceptance task: record it in the commit.
- [ ] **Step 3: Run the task's checks.** Commit: `test(resources): Hotline's a2a library reads its
  agents and inbox as folders (#178)`.

### Task 7: The spec, the changelog and the plan's history

**Files:**
- Modify (wiki, branch `issue-178`): `superpowers/specs/resources.md`, `skills.md`, `plugins.md`,
  and this plan's History
- Modify: `CHANGELOG.md`, and the `docs` pointer

- [ ] **Step 1: `resources.md`.**
  - **RES-2:** drop "(its address reads as a folder by RES-8; until then it is a miss)" for "(its
    address is a folder, RES-8)"; say the order covers every node, a collection's included, and
    that `_index.md`, `_index.json` and `_manifest` are never a template's value.
  - **RES-8:** drop *(proposed)*. Add: the rows are the hook's entries in its order, then the
    collection's own nodes with no variable left (Decided 5); `_index.md` adds one line per
    template of the collection's nodes, `_index.json` does not; how a node belongs to a collection
    (Decided 4); an `Entry`'s path rules (Decided 2); `io.kubed/resources` with `directoryRead`,
    added with the first library, and that a library added after serving starts is served without
    binding the method; the hook runs at the read, never at a lookup.
  - **RES-10:** drop *(proposed)*; name `special(path, ..., listed=False)`; say a collection and an
    item are always listed. Its listing clause stands for #180 to keep.
- [ ] **Step 2: `skills.md`.** SKL-13: `LibraryProvider` meets `Folders` too (RES-8). SKL-20:
  "unless an extension registered on the server before it binds it already (the plugin layer's
  agents extension, PLUG-68, or the library layer's `io.kubed/resources`, RES-8)".
- [ ] **Step 3: `plugins.md`.** PLUG-68: one clause, the method may be bound by a library's
  extension registered first (RES-8).
- [ ] **Step 4: `CHANGELOG.md`.** One `### Added` line under `[Unreleased]`: "A library's
  collections read as folders, with `_index.md`, `_index.json` and `resources/directory/read`,
  and `special(..., listed=False)` keeps a special out of them."
- [ ] **Step 5: This plan's History.** "Built in #178: RES-8 and RES-10 are no longer
  *(proposed)*", plus any change a task made to Decided, and "Do not execute: this plan is
  history."
- [ ] **Step 6: Commit and push the wiki** on `issue-178` (never `master`), then commit the
  `docs` pointer: `docs: library folders' rows are built (#178)`.

## Self-review

- **Spec coverage.** RES-8: directory resource and folder miss (Tasks 2, 5), `_index.md` and
  `_index.json` from the hook (Tasks 3, 4), the item template in `_index.md` (Tasks 3, 4),
  directory read bound by the library layer (Task 5), kubed-mcp's names (Tasks 1, 2). RES-10:
  `listed=False`, reachable, in no index (Tasks 1, 3, 6); in no listing is vacuous until #180
  (Task 6 pins it empty). SKL-14's cursor and trailing slash, SKL-15's two files, SKL-18's message:
  Task 5 and Task 4 test them on a library.
- **Hotline's needs.** `a2a://agents` and `a2a://inbox` as folders with both indexes, and
  `a2a://inbox/_next` unlisted and never run by a folder: Task 6.
- **Types.** `Folder(rows, templates)`, `Libraries.folder(uri)`, `Shape.members(collection)`,
  `Node.listed`, `_index_of(uri, children, templates=())`, `FOLDERS_ID` are named once and used
  with those names in later tasks.
- **Proportion.** No function bodies but the one-line `_read` of Decided 6; tests carry the exact
  values.

## What is left for #179 and #180

- **#179, the gateway.**
  - GW-4 for a library scheme: `resources/read` of `<target>+box://inbox/_index.md` and a
    directory read of a prefixed folder must reach these handlers plain (`_TakeThePrefix`,
    `_seam.py`, and `_DirectoryRead` matching `uri` "as GW-4 leaves it", SKL-14).
  - GW-5 for an index's text: `_index.md` names `box://inbox/a` and `box://inbox/{message_id}`;
    behind a prefix both must carry it (RES-13), as a plugin's rewritten index does. The rows of
    `_index.json` and directory read are structured: decide whether they are prefixed as
    `list_resources` rows are (RES-14) or left to the gateway (GW-8).
  - `FolderNotFound`'s hint names `<uri>/_index.md`: prefixed when the request was.
- **#180, delivery.**
  - `resources/list` lists the collections (`inode/directory` rows) and the listed specials with no
    variable, and `resources/templates/list` the items and listed specials with one; `Node.listed`
    is the flag, and an unlisted special is in neither (RES-9, RES-10).
  - `Shape.members` gives the Resources page each collection's items and specials.
  - Completion of a folder's template values may reuse `Folder.templates`.
  - A library miss still logs FastMCP's ERROR with a traceback (#177's final review): #180 decides
    whether a folder miss and an index miss go quiet with it.

## Questions for the controller

1. **The extension identifier.** I add `io.kubed/resources` (settings `{"directoryRead": true}`)
   so a library-only server can bind `resources/directory/read`, following `io.kubed/rules`. A
   server with a library then declares it in `server/discover` and a legacy `initialize`. The
   alternative is registering FastMCP's Skills extension on a library-only server, which declares
   `directoryRead` where SEP-2640 puts it but also answers `skills/list` with nothing. Which?
2. **A library added after serving starts** cannot bind the method (FastMCP refuses extensions
   once the lifespan runs). I serve it anyway with a WARNING, and its folders read through the
   indexes and the miss hint. The alternative is refusing `add_library` then with a
   `RuntimeError`, which #177 said it allows. Keep the warning?
3. **A folder's order.** Rows keep the hook's order (an inbox is oldest first), not SKL-12's sort
   by URI, and a repeated address is dropped. Agreed?
4. **What a folder adds on its own.** Besides the hook's entries, a folder gets a row for each of
   its declared nodes with no variable left (a listed special such as `inbox/_count`, a fixed item,
   a sub-collection) and a template line for each that keeps one. Should fixed items be left to the
   hook, so only specials are added?
5. **`_`-names in general.** I keep only `_index.md`, `_index.json` and `_manifest` from ever being
   a template's value. The issue says "`_`-names are specials": should a `{name}` value that starts
   with `_` (`a2a://inbox/_nxt`, a typo) be a miss rather than an item read? It would also bar a
   `{+path}` file named `_x.md`.
6. **Template spelling in `_index.md`.** A `{+path}` item is written `{path*}`, FastMCP's spelling,
   so the index and #180's `resources/templates/list` agree. The design's examples only show
   `{name}`. Keep FastMCP's?
