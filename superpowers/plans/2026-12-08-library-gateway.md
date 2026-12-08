# Library Gateway Prefix Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#179, written 2026-12-08, the third sub-issue of Epic 11
> (#176). It builds RES-11, RES-13 and RES-14 of [resources](../specs/resources.md), and the
> library clauses of GW-4, GW-5, GW-10 and GW-11 of [gateway](../specs/gateway.md), from the
> design [2026-12-08-resource-libraries-design](2026-12-08-resource-libraries-design.md) and the
> seams the earlier plans left
> ([2026-12-08-resource-libraries-interface](2026-12-08-resource-libraries-interface.md) and
> [2026-12-08-library-folders](2026-12-08-library-folders.md), *What is left for #179*).
>
> **Built in #179:** RES-11, RES-13 and RES-14, and the library clauses of GW-4, GW-5, GW-10 and
> GW-11, are no longer *(proposed)*. GW-6 gained the fourth key part, the served schemes, only
> for a server with library schemes beyond the plugins'; Decided 6 holds as built. `resource_link`
> lives in `kubed.mcp.resources`. The server's own `mcp.prompt` and `mcp.resource` text stays
> plain (see *What is left*).
>
> **Do not execute: this plan is history.**

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://superpowers/subagent-driven-development/SKILL.md (recommended) or
> skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** Behind a gateway prefix, a library's addresses work as a plugin's do: kubed-mcp takes
the prefix off a read of one, and writes it into every library address in what the server sends
as text (its indexes, its hooks' text, tool results, tool descriptions, `list_resources` rows and
the instructions), never into a structured field; and `resource_link` builds a tool-result link
with the request's prefix and the same address as text.

**Architecture:**
- **One rule, more schemes.** `gateway.prefixed`, `unprefixed` and `_plain` keep GW-13's rule
  and learn a scheme list. The list is the plugins' `SCHEMES` plus the server's library schemes,
  read from the weak registry `_libraries._LIBRARIES` #177 left for this. Each caller passes
  its server's list; the public helpers find the server from the request.
- **Incoming is the seam's work already.** `_ReadScopes` and `_TakeThePrefix` take a plain
  address for a library scheme by the same three GW-4 steps, so a hook sees the plain address
  and a miss names the address as sent, with no change to `_libraries.py`'s lookup.
- **Outgoing has three writers:** the library layer's own text (indexes, hooks' text), the
  plugin build (GW-5's last rewriter, now over library schemes too), and one new middleware for
  what the server's tools send (RES-14), installed with the first library.

**Tech Stack:** Python ≥ 3.11, FastMCP 4.2.7 (`Middleware.on_call_tool`, `on_list_tools`,
`ToolResult`), `mcp_types.ResourceLink` and `Annotations`, pytest, pytest-asyncio,
`gateway_server.over_http` for real headers (a prefix only arrives over HTTP), and
`skill_server.request` / `read_directory` for raw reads.

**Spec:** [resources](../specs/resources.md) RES-11, RES-13, RES-14; [gateway](../specs/gateway.md)
GW-4, GW-5, GW-6, GW-10, GW-11, GW-13; [delivery](../specs/delivery.md) DLV-6 (the prefix on its
rows) and DLV-11 (the instructions). Task 7 amends these rows.

## Found (probed on `issue-179` at 5a6584e)

A server `t` with a library `box` (`inbox` collection, `inbox/{message_id}` item whose text says
`next box://inbox/_next`, an unlisted `inbox/_next`), a plugin under `lib` whose `SKILL.md` says
`Read box://inbox/a and prompt://lib/x.md.`, a tool `hint` (docstring `Read
box://inbox/_index.md for the mail.`, returning `see box://inbox/a and skill://lib/guide/SKILL.md`)
and an instructions fn naming `box://inbox/_index.md`, over HTTP with `X-MCP-Resource-Prefix: kb+`:

- **The helpers know four schemes.** `prefixed("box://inbox/a skill://x prompt://y", "kb+")` is
  `box://inbox/a skill://kb/x kb+prompt://y`. `unprefixed("kb+box://inbox/a", "kb+")` and
  `_plain("kb+box://inbox/../inbox/a", "kb+")` return their input: no prefix taken, no dot segment
  resolved. `SCHEMES`, `_SCHEME_ALTS` and `_SERVED` are module constants (`gateway.py:28-29, 110`).
- **Incoming.** `resources/read` of `kb+box://inbox/a`, `kb+box://inbox/_index.md` and
  `kb+box://inbox` is each the plain miss `Resource not found: 'kb+box://…'` (the folder gets no
  index hint), and no hook runs. `resources/directory/read` of `kb+box://inbox` is `-32602
  Directory not found`. The `read_resource` tool with `kb+box://inbox/a` is the same miss.
  The plain `box://inbox/a` reads: the hook gets `message_id="a"` and `caller.prefix == "kb+"`.
  So the #177 plan's "the hook already gets the plain address" holds only for a plain address.
- **Outgoing.** The item's text is served as the hook wrote it (`next box://inbox/_next`).
  `_index.md` is `box://inbox/a: One message.\nbox://inbox/b: One message.\n
  box://inbox/{message_id}: One message.\n`, plain. Directory read rows of `box://inbox` are
  plain. The skill's text comes out `Read box://inbox/a and kb+prompt://lib/x.md.`: the build
  writes the plugin schemes only. The `hint` tool's text and its description are unchanged
  (GW-10). `list_resources` has the skill row as `skill://kb/lib/guide/SKILL.md` and no library
  row (#180's).
- **The seam has no FastMCP context.** Inside `_seam._taken`, `get_context()` raises
  `RuntimeError`, in memory and over HTTP; `gateway.prefix()` there is `kb+` from the open
  resolution. The pin (`_pinned_around`) is taken there, and a pin makes the request's build
  (`Plugins._pin_view`), so a build cannot count on a context to find its server. A hook runs
  with a context whose `fastmcp` is the server; so do the instructions fn and the build
  rewriters at a legacy `initialize`.
- **A tool's content blocks pass as they are.** A tool returning
  `[ResourceLink(uri="box://inbox/a", name="a", annotations=Annotations(priority=0.5)),
  TextContent(text="box://inbox/a")]` is served as those two blocks. `mcp_types.ResourceLink`'s
  fields are `name`, `title`, `uri` (a `str`), `description`, `mime_type`, `size`, `icons`,
  `annotations`, `meta`; `Annotations` has `audience`, `priority`, `last_modified`.
- **What tests construct by hand.** `tests/test_seam.py` builds `_ReadScopes(container, resolver,
  plugins)` with three arguments; `tests/test_cold_builds.py` builds build keys as 3-tuples
  `(generation, view_key, prefix)`.
- **Where a public helper can live.** `kubed.mcp.gateway` has no `__all__` and is not in FAC-2.
  `kubed.mcp.resources` is, and FAC-11 bars FastMCP and the MCP SDK from it *at module level*.
- **A `{+path}` value holding `%2F` reads today** (`box://alice/files/a%2Fb`); GW-4's first step,
  once it covers a library scheme, makes it a miss. `test_a_value_that_climbs_is_a_miss`
  (`notes://notes/..`, `%2e%2e`, `..%2f..`) stays a miss either way.

## Decided

1. **The served schemes of a server.** `gateway._schemes_of(server: FastMCP | None) ->
   tuple[str, ...]` is `SCHEMES` followed by that server's library schemes, sorted, read from
   `_libraries._LIBRARIES` at each call (imported inside the function: `_libraries` imports
   `plugins`, which imports `gateway`). None, or a server with no `Libraries`, is `SCHEMES`.
   `SCHEMES` itself is unchanged (`RESERVED_SCHEMES` pins it). A library added late counts from
   the next call on.
2. **A library scheme's form (GW-13).** It takes `<prefix><scheme>://`, the form of every scheme
   but `skill`. `<scheme>://<target>/` is `skill://`'s alone, so `box://kb/x` is a plain address
   under any prefix. The lookbehind stays: `xbox://`, `my-box://` and `n8n+box://` are untouched.
   Idempotent, as today.
3. **The helpers.** In `gateway.py`, with the scheme list explicit:
   - `_write(text: str, prefix: str | None, schemes: tuple[str, ...]) -> str` (today's
     `prefixed` body, `kept` being every scheme but `skill`);
   - `_take(uri: str, prefix: str | None, schemes: tuple[str, ...]) -> str` (today's
     `unprefixed` body);
   - `_plain(uri, prefix, schemes: tuple[str, ...] = SCHEMES)` and `_taken(sent, ask, schemes:
     tuple[str, ...] = SCHEMES)`, the served-address pattern built from `schemes`;
   - the compiled patterns cached by `(prefix, schemes)` with `functools.lru_cache(maxsize=128)`;
   - `_current_server() -> FastMCP | None`: `get_context().fastmcp`, else the HTTP request's
     `app.state.fastmcp_server`, else None, as `delivery._resolved` finds its resolver;
   - `prefixed(text, prefix)` and `unprefixed(uri, prefix=None)` keep their signatures and use
     `_schemes_of(_current_server())`: off a request, the plugins' schemes alone (GW-11).
4. **Incoming (GW-4, RES-13).** `_ReadScopes.__init__` gains `server: FastMCP | None = None`, last;
   `QuickMCP` passes its server, and `test_seam.py`'s three-argument form keeps the plugins'
   schemes. It calls `_taken(uri, ask, _schemes_of(server))`. `_TakeThePrefix` takes its server
   from `context.fastmcp_context.fastmcp`, as `NameTheIndex` does. All three GW-4 steps apply to a
   library address, with a prefix or without: `%2F` resolves to nothing, dot segments are
   resolved. A read answers with the URI sent; a folder's miss names `<folder as sent>/_index.md`
   (`FolderNotFound(sent)`, already in `_as_sent`). The hook gets the plain address's variables and
   `caller.prefix`.
5. **Text the library layer serves (RES-13, GW-5).** With a prefix, `Libraries.read` writes a
   hook's text content (a `str`, and the JSON FastMCP makes of a non-`str`, non-`bytes` value)
   with `_write(text, prefix, _schemes_of(server))`; `bytes` pass untouched. `_IndexResource`
   writes `_index.md` and `_index.json` the same way, as GW-5 writes a plugin folder's two
   indexes. Every served scheme is written, the plugins' too: a library is not the server's own
   material (GW-10). Directory read rows and a read's `uri` are structured and stay plain (GW-8).
   An address a hook already wrote in the request's form (from `caller.prefix`) is left alone.
6. **The plugin build (RES-13, RES-7).** `Plugins._key(state, view, prefix)` is
   `(generation, view.key, prefix, _schemes_of(server))` with a prefix and `(generation,
   view.key, None)` without, so a plain build never changes for a library. A new
   `Plugins._schemes_in(key) -> tuple[str, ...]` reads it back: `key[3]`, or `SCHEMES` for a
   3-tuple (the hand-made keys of `test_cold_builds.py`). `_chain(key)` writes with
   `_write(text, prefix, _schemes_in(key))`, and `_Prefixed` gains `schemes: tuple[str, ...]`
   from the same key for its rendered text (GW-7). A library added after a prefixed build makes
   a new prefixed build at the next request; GW-6's eviction order is unchanged.
7. **What the server's tools send (RES-14, DLV-6, DLV-11).** A middleware
   `_libraries._WriteThePrefix(libraries: Libraries)` is added with the first library, beside
   `_bind_folders`, after every check has passed; a server with no library never has one. With
   the request's prefix (`_resolved().prefix`) and the library schemes alone
   (`tuple(sorted(libraries.schemes))`):
   - `on_call_tool` returns the result with each `TextContent.text` and each `ResourceLink.uri`
     in `content` written by `_write`; `structured_content`, `meta` and other blocks are as they
     were;
   - `on_list_tools` returns copies (`model_copy`) of the tools whose `description` it wrote;
     the registered tool is never changed.

   Library schemes only: a plugin address in the server's own tool stays as GW-10 says
   (`test_the_servers_own_material_is_not_rewritten` holds). The `list_resources` rows already go
   through `prefixed` (`_tools.py:115`), which now covers a library scheme (Decided 3). The
   instructions fn's text already goes through `prefixed` (`_handshake.py:96`); the
   `instructions=` a server is built with stays unwritten, as for a plugin address (DLV-11).
8. **`resource_link` (RES-11).** In `kubed/mcp/resources.py`, exported in `__all__`:

   ```python
   def resource_link(
       uri: str,
       *,
       name: str | None = None,
       title: str | None = None,
       description: str | None = None,
       mime_type: str | None = None,
       annotations: Annotations | Mapping[str, Any] | None = None,
   ) -> list[ResourceLink | TextContent]: ...
   ```

   - It returns two blocks. The `ResourceLink`'s `uri` is `gateway.prefixed(uri,
     gateway.prefix())`, every served scheme of the current server (a link is for routing back).
     Off a request it is `uri`. An address already in the request's form is not written again.
   - `name` defaults to the plain address less its `<scheme>://` (`unprefixed` first, so
     `kb+mail://inbox/a` is `inbox/a`). A `Mapping` for `annotations` is validated into
     `Annotations`.
   - The `TextContent` is the written `uri`, then `: <description>` when there is one, with each
     run of whitespace in the description made one space.
   - `mcp_types` and `kubed.mcp.gateway` are imported inside the function, so the module still
     imports no FastMCP or MCP SDK module (FAC-11). The `Annotations`, `ResourceLink` and
     `TextContent` names in the signature are under `TYPE_CHECKING`.
9. **Not here.** `resources/list`, `resources/templates/list`, completion and the Resources page
   are #180's. No `Caller` field changes.

## Global Constraints

- **Python 3.11 floor:** no 3.12+ syntax. `kubed/` has no `__init__.py`.
- **Baseline, 2026-12-08, on `issue-179` at 5a6584e, Python 3.14.10, FastMCP 4.2.7, pytest
  9.2.0, ruff 0.17.6:**
  - With `STORE_TEST_REDIS_URL=redis://<redis-host>:6379/15`,
    `.venv/bin/python -m pytest -q -p no:cacheprovider`: **3568 passed, 8 skipped, 3 warnings**,
    3 min 34 s. `.venv/bin/ruff check .`: all checks passed.
  - The same with the variable unset: **3321 passed, 255 skipped, 3 warnings**, 2 min 40 s.
  - A task's count only goes up: with Redis set, passed is the baseline plus every test the plan
    has added so far, skipped stays 8, and no new warning appears.
- **Set-up (done for this worktree):** `uv venv --python 3.14 .venv && uv pip install --python
  .venv/bin/python -e ".[test,tasks]" && uv pip install --python .venv/bin/python pip`. Run
  through `.venv/bin/python -m pytest` and `.venv/bin/ruff`; never `uv run` or `uv sync`, which
  write an untracked `uv.lock` (delete one if it appears, never stage it).
- **The checks every task ends with:**
  - `.venv/bin/ruff check .` and `.venv/bin/ruff format --check` on the files the task touched;
  - with `STORE_TEST_REDIS_URL` set, `.venv/bin/python -m pytest -q -p no:cacheprovider`;
  - `.venv/bin/python -m pytest -q -p no:cacheprovider` with the variable unset.
- **Shared Redis** is persistent and shared with other worktrees: never `FLUSHDB` or `FLUSHALL`.
- **Import constraints (FAC-11):** `kubed.mcp.resources` imports only the standard library and
  `kubed.mcp.entrypoints` at module level (`test_importing_the_resources_loads_no_server_library`
  holds). `gateway.py` imports `_libraries` only inside `_schemes_of`.
- **Signatures kept:** `prefixed(text, prefix)`, `unprefixed(uri, prefix=None)`, `prefix()`,
  `_plain(uri, prefix)` and `_taken(sent, ask)` keep working as called today; every existing test
  passes unchanged.
- **Public repository hygiene:** invented names only (`mail://`, `box://`, `a2a://`, `kb+`,
  `n8n+`). No real name or hostname.
- Commits are signed (`git commit -S`) and stage exact paths, never `-a`, `git add -A` or `.`.
  A change under `docs/` is a commit in the wiki repository on its `issue-179` branch, then a
  commit of the `docs` pointer.

## File map

- `kubed/mcp/gateway.py`: `_schemes_of`, `_current_server`, `_write`, `_take`, the cached
  patterns, `_plain` and `_taken` with `schemes`, `_TakeThePrefix` reading its server (Tasks 1, 2).
- `kubed/mcp/_seam.py`: `_ReadScopes(..., server=None)` (Task 2).
- `kubed/mcp/app.py`: passes `self.server` to `_ReadScopes` (Task 2).
- `kubed/mcp/_libraries.py`: hook text and indexes written (Task 3); `_WriteThePrefix` and its
  installation (Task 5).
- `kubed/mcp/plugins.py`: `_key`, `_schemes_in`, `_chain`, `_Prefixed.schemes` (Task 4).
- `kubed/mcp/resources.py`: `resource_link`, `__all__` (Task 6).
- `tests/test_gateway_text.py`, `tests/test_gateway_addresses.py`: unit rows (Task 1).
- `tests/test_library_gateway.py`: **new**, Tasks 1 to 6.
- `tests/test_library_hotline.py`: the acceptance test (Task 6).
- `tests/test_facade.py`: `resource_link` in the resources set (Task 6).
- `CHANGELOG.md`, `docs/superpowers/specs/*.md`, this plan's History: Task 7.

## Review Focus

1. **A library added late is prefixed at once.** Added while a client is connected, its prefixed
   reads are taken off at the next request; added after a prefixed plugin build, the skill's text
   names it prefixed at the next read, and the plain build is the same object (Tasks 2, 4).
2. **Nothing is written twice.** A hook that writes `caller.prefix` itself, `resource_link` of an
   address already prefixed, and a `resource_link` result passing `_WriteThePrefix` each give the
   address once, never `kb+kb+mail://` (Tasks 3, 5, 6).
3. **Lookalikes and other targets are left alone.** `xmail://`, `n8n+mail://` and `mail://kb/x`
   are not rewritten; `n8n+mail://inbox/a` under `kb+`, and `kb+mail://inbox/a` under no prefix,
   are misses naming the address as sent (Tasks 1, 2).
4. **A server with no library, and plugin addresses in a server's own tools, are unchanged.** No
   `_WriteThePrefix` on such a server; a tool's `skill://` text is plain under `kb+` with a
   library added too (Task 5).
5. **Structured stays plain.** Directory read rows, a read's `uri` (the one sent), a tool's
   `structured_content`, and the registered tool's description after a prefixed `tools/list`
   (Tasks 3, 5).

---

### Task 1: The gateway's rule over a server's library schemes (GW-11, GW-13, RES-14)

**Files:**
- Modify: `kubed/mcp/gateway.py`, `tests/test_gateway_text.py`, `tests/test_gateway_addresses.py`
- Create: `tests/test_library_gateway.py`

**Interfaces:**
- Produces: `_schemes_of(server: FastMCP | None) -> tuple[str, ...]`, `_current_server() ->
  FastMCP | None`, `_write(text: str, prefix: str | None, schemes: tuple[str, ...]) -> str`,
  `_take(uri: str, prefix: str | None, schemes: tuple[str, ...]) -> str`, `_plain(uri: str,
  prefix: str | None, schemes: tuple[str, ...] = SCHEMES) -> str`, `_taken(sent, ask, schemes:
  tuple[str, ...] = SCHEMES)` (Decided 1 to 3).

- [ ] **Step 1: Write the failing tests.**
  - In `tests/test_gateway_text.py`, `test_a_library_scheme_takes_the_plus_form`
    (parametrized, with `LIB = (*SCHEMES, "mail")`), each asserting `_write(text, "kb+", LIB) ==
    expected` and `_write(expected, "kb+", LIB) == expected`:
    - `mail://inbox/a` → `kb+mail://inbox/a`;
    - `mail://inbox/a skill://x prompt://y` → `kb+mail://inbox/a skill://kb/x kb+prompt://y`;
    - `mail://kb/inbox` → `kb+mail://kb/inbox` (the segment form is `skill://`'s alone);
    - `xmail://a my-mail://a n8n+mail://a kb+mail://a`, unchanged;
    - `(mail://a) "mail://b"` → `(kb+mail://a) "kb+mail://b"`.
  - `test_without_the_library_its_scheme_is_text`: `_write("mail://a", "kb+", SCHEMES) ==
    "mail://a"`, and `_write("mail://a", None, LIB) is` the same string.
  - In `tests/test_gateway_addresses.py`, `test_the_plain_address_of_a_library_scheme`
    (parametrized), `_plain(uri, prefix, LIB) == expected`:
    - `kb+mail://inbox/a`, `kb+` → `mail://inbox/a`;
    - `kb+mail://inbox/../inbox/./a`, `kb+` → `mail://inbox/a`;
    - `mail://alice/files/a%2Fb`, None → `mail://%2F`;
    - `kb+mail://inbox/`, `kb+` → `mail://inbox/`;
    - `mail://kb/inbox/a`, `kb+` → `mail://kb/inbox/a`;
    - `n8n+mail://inbox/a`, `kb+` → as sent; `kb+mail://inbox/a`, None → as sent;
    - `kb+mail://inbox/a?x=../y#z`, `kb+` → `mail://inbox/a?x=../y#z`;
    - and `_plain("kb+mail://inbox/a", "kb+") == "kb+mail://inbox/a"` (the default is the
      plugins' schemes).
  - `test_taking_a_library_prefix_off_one_address`: `_take("kb+mail://inbox/a", "kb+", LIB) ==
    "mail://inbox/a"`; `_take("mail://kb/inbox", "kb+", LIB)` and `_take("kb+mail://x", None,
    LIB)` return their input; a bad prefix (`"kb"`) raises `ValueError`.
  - In the new `tests/test_library_gateway.py` (`pytestmark = pytest.mark.unit`), define for this
    and later tasks:

    ```python
    class Mail(Library):
        scheme = "mail"
        # Every hook appends (hook name, *values, caller.prefix) to self.calls.
        @collection("inbox", description="The mail.")
        def inbox(self, caller): ...        # [Entry("inbox/a", "a"), Entry("inbox/b")]
        @item("inbox/{message_id}", description="One message.")
        def message(self, caller, message_id): ...
        # "own" -> f"see {caller.prefix or ''}mail://inbox/_next"
        # "json" -> {"next": "mail://inbox/_next"}; "bytes" -> b"mail://inbox/_next"
        # "skill" -> "see skill://lib/guide/SKILL.md"
        # anything else -> f"message {message_id}; next mail://inbox/_next"
        @special("inbox/_next", description="Takes the next one.", listed=False)
        def cursor(self, caller): ...       # "next"
        @item("{owner}/files/{+path}", description="A file.")
        def file(self, caller, owner, path): ...   # path

    class Post(Library):                    # a second scheme, for the order
        scheme = "post"
        @item("box/{n}")
        def box(self, caller, n): ...       # n

    def mailed(*more: Library) -> tuple[Mail, QuickMCP]: ...  # QuickMCP("t") + Mail() + more
    ```

    - `test_the_schemes_of_a_server`: `_schemes_of(None) == SCHEMES`; for a bare
      `QuickMCP("t")` it is `SCHEMES`; after `mailed(Post())` it is `(*SCHEMES, "mail",
      "post")`; for a plain `FastMCP("x")` it is `SCHEMES`.
    - `test_the_public_helpers_know_the_requests_server`: a tool on `mailed()`'s server appends
      `prefixed("mail://inbox/a", "kb+")` and `unprefixed("kb+mail://inbox/a", "kb+")` to a list
      and returns `"ok"`; called over `over_http`, the list is `["kb+mail://inbox/a",
      "mail://inbox/a"]`. Called in the test, outside any request, they return their input.
- [ ] **Step 2: Run them, watch them fail:** `.venv/bin/python -m pytest -q -p no:cacheprovider
  tests/test_gateway_text.py tests/test_gateway_addresses.py tests/test_library_gateway.py -k
  "library or schemes or helpers"`: `ImportError` for `_write`, `_take`, `_schemes_of`.
- [ ] **Step 3: Implement** Decided 1 to 3 in `gateway.py`. `prefixed` and `unprefixed` become
  `_write`/`_take` over `_schemes_of(_current_server())`; `_plain` builds its served-address
  pattern from `schemes` (`(?:[A-Za-z][A-Za-z0-9+.-]*\+)?(<alts>)://`) and calls `_take`;
  `_taken` passes `schemes` to `_plain`. `_SERVED` and `_SCHEME_ALTS` go (no test imports
  them).
- [ ] **Step 4: Run the task's checks.** Commit: `feat(gateway): the prefix rule covers a server's
  library schemes (#179)`.

### Task 2: A prefixed library address reads plain (GW-4, RES-13)

**Files:**
- Modify: `kubed/mcp/gateway.py`, `kubed/mcp/_seam.py`, `kubed/mcp/app.py`,
  `tests/test_library_gateway.py`

**Interfaces:**
- Consumes: Task 1's `_schemes_of`, `_taken(sent, ask, schemes)`.
- Produces: `_ReadScopes(container, resolver, plugins, server: FastMCP | None = None)`.

- [ ] **Step 1: Write the failing tests** in `tests/test_library_gateway.py`, each over
  `over_http(mcp, header="kb+")` unless it says otherwise:
  - `test_every_library_address_reads_back_under_the_prefix` (parametrized like
    `test_every_link_reads_back_under_the_prefix`): `(method, sent, plain)` rows
    `("resources/read", "kb+mail://inbox/a", "mail://inbox/a")`, `kb+mail://inbox/_next`,
    `kb+mail://inbox/_index.md`, `kb+mail://inbox/_index.json`,
    `kb+mail://alice/files/x/y.md`, `kb+mail://inbox/./a` (plain `mail://inbox/a`), and
    `("resources/directory/read", "kb+mail://inbox", "mail://inbox")`. The prefixed and the plain
    request give the same result, but a read's contents name `sent` and `plain` respectively.
  - `test_a_hook_sees_the_plain_address`: reading `kb+mail://inbox/a` records
    `("message", "a", "kb+")`, and `kb+mail://alice/files/x/y.md` records
    `("file", "alice", "x/y.md", "kb+")`.
  - `test_a_prefixed_library_address_elsewhere_is_a_miss_as_sent` (parametrized `(header, sent)`):
    `("kb+", "n8n+mail://inbox/a")`, `(None, "kb+mail://inbox/a")`,
    `("kb+", "kb+mail://alice/files/a%2Fb")`, `("kb+", "kb+mail://inbox/../../x")`: code
    `-32602`, `data == {"uri": sent}`, message `Resource not found: '<sent>'`, and no hook ran
    (`mail.calls == []`).
  - `test_a_prefixed_folder_names_its_index_as_sent`: `resources/read` of `kb+mail://inbox` fails
    with `Resource not found: 'kb+mail://inbox'. kb+mail://inbox is a folder: read
    kb+mail://inbox/_index.md to list it.`, and the `read_resource` tool's error text is the same.
  - `test_the_read_resource_tool_takes_the_prefix`: `call_tool("read_resource", {"uri":
    "kb+mail://inbox/b"})`'s first text starts `message b`.
  - `test_a_library_added_while_connected_is_taken_at_once`: open the client on a bare
    `QuickMCP("t")`, then `mcp.add_library(Mail())` (it warns, Found of #178), then
    `kb+mail://inbox/a` reads.
  - `test_without_a_prefix_a_library_address_still_loses_its_dot_segments`: no header;
    `mail://inbox/x/../a` reads `message a…`, `mail://alice/files/a%2Fb` is a miss (Found).
- [ ] **Step 2: Run them, watch them fail:** the prefixed reads are `Resource not found:
  'kb+mail://…'` and directory read is `Directory not found` (Found).
- [ ] **Step 3: Implement** Decided 4: `_ReadScopes` keeps `server` and passes
  `_schemes_of(self._server)` to `_taken`; `QuickMCP.__init__` passes `self.server`;
  `_TakeThePrefix.on_read_resource` and `on_request` take `context.fastmcp_context.fastmcp` (None
  when there is no context) and pass `_schemes_of(server)` to `_taken`.
- [ ] **Step 4: Run the task's checks** (`tests/test_seam.py`, `tests/test_gateway_addresses.py`
  and `tests/test_library_serving.py` pass unchanged). Commit: `feat(gateway): a library
  address's prefix is taken off before its hook runs (#179)`.

### Task 3: The library layer writes the prefix into its text (RES-13, GW-5, GW-8)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `tests/test_library_gateway.py`

**Interfaces:**
- Consumes: Task 1's `_write`, `_schemes_of`; Task 2's plain reads.

- [ ] **Step 1: Write the failing tests:**
  - `test_an_index_names_prefixed_addresses`: under `kb+`, `_index.md` of `kb+mail://inbox` is
    exactly `"kb+mail://inbox/a: One message.\nkb+mail://inbox/b: One message.\n"
    "kb+mail://inbox/{message_id}: One message.\n"`; `[r["uri"] for r in
    json.loads(<_index.json>)] == ["kb+mail://inbox/a", "kb+mail://inbox/b"]`. With no header both
    are plain (`mail://inbox/a`, …).
  - `test_directory_read_rows_stay_plain`: under `kb+`, `read_directory(uri="kb+mail://inbox")`
    rows are `mail://inbox/a` and `mail://inbox/b` (GW-8).
  - `test_a_hooks_text_is_prefixed` (parametrized over the sent address `kb+mail://inbox/a` and
    `mail://inbox/a`): under `kb+` the text is `message a; next kb+mail://inbox/_next` and the
    content's `uri` is the one sent; with no header it is `message a; next mail://inbox/_next`.
  - `test_a_hook_that_wrote_its_own_prefix_is_not_written_again`: `kb+mail://inbox/own` reads
    `see kb+mail://inbox/_next`.
  - `test_a_hooks_json_is_written_and_its_bytes_are_not`: `inbox/json` reads JSON whose `next`
    is `kb+mail://inbox/_next` (`mimeType` `application/json`); `inbox/bytes` reads a blob that
    decodes to `mail://inbox/_next`.
  - `test_a_hooks_skill_address_takes_the_skills_form`: `inbox/skill` reads `see
    skill://kb/lib/guide/SKILL.md`.
- [ ] **Step 2: Run them, watch them fail:** the texts are plain (Found).
- [ ] **Step 3: Implement** Decided 5. In `Libraries.read`, build the `ResourceContent` as
  today, then, when the request has a prefix and its `content` is a `str`, replace it with
  `_write(content, prefix, _schemes_of(self._server()))`. In `_IndexResource._read`, write
  `index.text` the same way before building the result. The prefix is `_resolved().prefix`.
- [ ] **Step 4: Run the task's checks** (`tests/test_library_folders.py` and
  `tests/test_library_hotline.py` pass unchanged: they send no prefix). Commit:
  `feat(resources): a library's indexes and text carry the request's prefix (#179)`.

### Task 4: The plugin build writes a library's scheme (RES-13, RES-7, GW-6, GW-7)

**Files:**
- Modify: `kubed/mcp/plugins.py`, `tests/test_library_gateway.py`

**Interfaces:**
- Consumes: Task 1's `_write`, `_schemes_of`.
- Produces: `Plugins._key(state, view, prefix) -> _Key` (4-tuple with a prefix),
  `Plugins._schemes_in(key: _Key) -> tuple[str, ...]`, `_Prefixed.schemes: tuple[str, ...]`.

- [ ] **Step 1: Write the failing tests.** A plugin `kit` under the namespace `lib`, written with
  `plugin_server.write`: `skills/guide/SKILL.md` is `"---\nname: guide\ndescription: Start at
  mail://inbox/_index.md.\n---\n\nRead mail://inbox/a and skill://lib/guide/SKILL.md.\n"`, and
  `commands/ask.md` takes `topic` and renders `Ask about {{ topic }}.`.
  - `test_a_skill_names_a_library_address_in_the_gateways_form`: with `Mail` added, under `kb+`
    the read of `kb+skill://lib/guide/SKILL.md` is `"---\nname: guide\ndescription: Start at
    kb+mail://inbox/_index.md.\n---\n\nRead kb+mail://inbox/a and
    skill://kb/lib/guide/SKILL.md.\n"`; with no header it is the file as written.
  - `test_a_commands_argument_naming_a_library_address_is_prefixed` (GW-7): under `kb+`,
    `get_prompt("lib_ask", {"topic": "mail://inbox/a"})`'s text is `Ask about
    kb+mail://inbox/a.`, and with `kb+mail://inbox/a` given, the same.
  - `test_a_library_added_after_a_prefixed_build_is_written_into_the_next`: with the kit and no
    library, read the skill under `kb+` (it says `Read mail://inbox/a`), and the plain skill with
    no header; keep `mcp._plugins._memo.builds`' plain build object. `add_library(Mail())`, read
    both again: the prefixed text says `Read kb+mail://inbox/a`, and the plain build is the same
    object as before (Review Focus 1).
  - `test_a_prefixed_key_holds_the_library_schemes`: with `plugins = mcp._plugins`,
    `plugins._key(plugins._state, kubed.mcp.plugins._EVERY, "kb+")[3] == (*SCHEMES, "mail")`,
    the same with `None` has 3 parts, and `_schemes_in` of a hand-made `(0, None, "kb+")` is
    `SCHEMES`.
- [ ] **Step 2: Run them, watch them fail:** the skill says `Read mail://inbox/a` under `kb+`
  (Found).
- [ ] **Step 3: Implement** Decided 6. `_key` reads `_schemes_of(self._server)` only when
  `prefix` is not None. `_chain`'s writer calls `gateway._write(text, prefix,
  self._schemes_in(key))` and keeps its name `gateway prefix (GW-5)`. Where `_Prefixed` is built,
  it gets `schemes=self._schemes_in(key)`, and `_message` calls `gateway._write(content.text,
  self.prefix, self.schemes)`.
- [ ] **Step 4: Run the task's checks** (`tests/test_cold_builds.py` and
  `tests/test_gateway_text.py` pass unchanged). Commit: `feat(plugins): a prefixed build writes
  the server's library schemes too (#179)`.

### Task 5: What the server's tools send carries a library's prefix (RES-14, DLV-6, DLV-11)

**Files:**
- Modify: `kubed/mcp/_libraries.py`, `tests/test_library_gateway.py`

**Interfaces:**
- Consumes: Task 1's `_write`; `Libraries.schemes`.
- Produces: `class _WriteThePrefix(Middleware)` in `_libraries.py`, built as
  `_WriteThePrefix(libraries: Libraries)`.

- [ ] **Step 1: Write the failing tests.** On `mailed()`'s server, a tool `hint` whose docstring
  is `Read mail://inbox/_index.md for the mail.` and which returns `see mail://inbox/a and
  skill://lib/guide/SKILL.md`; a tool `link` returning `[ResourceLink(type="resource_link",
  uri="mail://inbox/a", name="a"), TextContent(type="text", text="mail://inbox/a")]`; a tool
  `shaped` returning `{"next": "mail://inbox/_next"}` (structured).
  - `test_a_tools_text_names_library_addresses_prefixed`: under `kb+`, `hint`'s text is `see
    kb+mail://inbox/a and skill://lib/guide/SKILL.md` (the plugin address stays, GW-10); with no
    header it is as returned.
  - `test_a_tools_resource_link_uri_is_prefixed`: under `kb+`, `link`'s blocks are a
    `ResourceLink` with `uri` `kb+mail://inbox/a`, `name` `a`, and the text
    `kb+mail://inbox/a`.
  - `test_a_tools_structured_content_is_untouched`: under `kb+`, `shaped`'s `structured_content`
    is `{"next": "mail://inbox/_next"}`.
  - `test_a_tools_description_is_prefixed_per_request`: `list_tools()` under `kb+` gives `hint`
    the description `Read kb+mail://inbox/_index.md for the mail.`; a second client with no
    header then gets `Read mail://inbox/_index.md for the mail.`, and `(await
    mcp.get_tool("hint")).description` is unchanged.
  - `test_list_resources_rows_name_a_library_address_prefixed`: add a FastMCP `Provider` whose
    `_list_resources` returns `[Resource(uri="mail://inbox/a", name="a")]` (a stand-in for #180's
    rows; `add_provider` is not checked against a library's scheme); under `kb+`, the
    `list_resources` tool's rows include `uri` `kb+mail://inbox/a`.
  - `test_instructions_name_library_addresses_prefixed` (parametrized over `test_handshake.py`'s
    `MODES`, `legacy` and `auto`): `mcp.instructions(lambda delivery: "Start at
    mail://inbox/_index.md.")`; under `kb+` the handshake's `instructions` is `Start at
    kb+mail://inbox/_index.md.`.
  - `test_a_server_with_no_library_has_no_writer`: `QuickMCP("t")` has no `_WriteThePrefix` in
    `server.middleware`; after `add_library(Mail())` it has exactly one; a second library adds
    none; a refused library (`scheme = "skill"`) adds none.
  - `test_a_link_already_prefixed_is_not_written_again`: a tool returning a `ResourceLink` with
    `uri` `kb+mail://inbox/a` and the text `kb+mail://inbox/a` gives both unchanged under `kb+`.
- [ ] **Step 2: Run them, watch them fail:** the texts, the link's `uri` and the description are
  plain (Found); the instructions test may already pass through `prefixed` (Task 1), which is
  fine: it pins DLV-11.
- [ ] **Step 3: Implement** Decided 7. `Libraries._register` adds
  `server.add_middleware(_WriteThePrefix(self))` in the `if not self._serving` branch, after
  `serve_tools()`. The middleware holds the `Libraries` weakly, as `Libraries` holds its server.
  Its `on_call_tool` and `on_list_tools` return `call_next`'s answer as is when the request has
  no prefix or the server no library.
- [ ] **Step 4: Run the task's checks** (`test_the_servers_own_material_is_not_rewritten` holds).
  Commit: `feat(resources): tool results and descriptions carry a library's prefix (#179)`.

### Task 6: `resource_link` (RES-11) and Hotline behind a gateway

**Files:**
- Modify: `kubed/mcp/resources.py`, `tests/test_library_gateway.py`,
  `tests/test_library_hotline.py`, `tests/test_facade.py`

**Interfaces:**
- Consumes: `gateway.prefixed`, `gateway.unprefixed`, `gateway.prefix` (Task 1).
- Produces: `kubed.mcp.resources.resource_link` (Decided 8).

- [ ] **Step 1: Write the failing tests.**
  - In `tests/test_library_gateway.py`, a tool `send` on `mailed()`'s server returns
    `resource_link("mail://inbox/a", description="The first\nmessage.", annotations={"priority":
    0.5, "audience": ["assistant"]})`.
    - `test_resource_link_carries_the_prefix`: under `kb+` the blocks are a `ResourceLink` with
      `uri` `kb+mail://inbox/a`, `name` `inbox/a`, `description` `The first\nmessage.`,
      `annotations.priority` `0.5` and `audience` `["assistant"]`, then the text
      `kb+mail://inbox/a: The first message.`; with no header, `mail://inbox/a` in both.
    - `test_resource_link_of_a_prefixed_address_writes_it_once`: `resource_link(
      "kb+mail://inbox/a")` in a tool under `kb+` gives `uri` and text `kb+mail://inbox/a` and
      `name` `inbox/a`.
    - `test_resource_link_off_a_request_is_plain`: called in the test,
      `resource_link("mail://inbox/a", name="first", title="First", mime_type="text/plain")` is
      `[ResourceLink(uri="mail://inbox/a", name="first", title="First", mimeType="text/plain"),
      TextContent(text="mail://inbox/a")]` (compare `model_dump(exclude_none=True)`).
    - `test_resource_link_writes_a_skill_address_in_the_skills_form`: in a tool under `kb+`,
      `resource_link("skill://lib/guide/SKILL.md")`'s `uri` is `skill://kb/lib/guide/SKILL.md`.
    - `test_resource_link_refuses_bad_annotations`: `annotations={"priority": "high"}` raises
      pydantic's `ValidationError`.
  - In `tests/test_facade.py`, the `kubed.mcp.resources` set gains `"resource_link"`;
    `test_importing_the_resources_loads_no_server_library` stays as it is.
  - In `tests/test_library_hotline.py`, `test_hotline_behind_a_gateway`: `served()`, plus a tool
    `send_message()` returning `resource_link("a2a://tasks/t1")`; over
    `over_http(mcp, header="kb+", headers=RED)`: `kb+a2a://inbox/_index.md` is the index of
    `test_the_inbox_is_a_folder_without_its_cursor` with each `a2a://` written `kb+a2a://`,
    `kb+a2a://inbox/_next` reads `hello`, and `send_message`'s link `uri` is
    `kb+a2a://tasks/t1`. `test_the_library_uses_only_the_interface` holds (the tool sits outside
    the `LIBRARY-BEGIN` block).
- [ ] **Step 2: Run them, watch them fail:** `ImportError: cannot import name 'resource_link'`.
- [ ] **Step 3: Implement** Decided 8 in `resources.py`.
- [ ] **Step 4: Run the task's checks.** Commit: `feat(resources): resource_link builds a
  prefixed tool-result link with its address as text (#179)`.

### Task 7: The spec, the changelog and the plan's history

**Files:**
- Modify (wiki, branch `issue-179`): `superpowers/specs/gateway.md`, `resources.md`,
  `delivery.md`, `facade.md`, and this plan's History
- Modify: `CHANGELOG.md`, and the `docs` pointer

- [ ] **Step 1: `gateway.md`.**
  - **GW-4:** drop *(proposed)*: "or of a resource library's scheme (RES-13)".
  - **GW-5:** drop *(proposed)*; a library's scheme is written in GW-13's `<prefix><scheme>://`
    form, and the library layer writes it into its own indexes and its hooks' text (RES-13).
  - **GW-6:** a prefixed build's key also holds the server's library schemes, so a library added
    later is written into the next prefixed build; a build with no prefix is keyed as before.
  - **GW-10:** drop *(proposed)*; say kubed-mcp writes a library's addresses, and only those,
    into a tool result's text, a `resource_link`'s `uri` and a tool's description, so a plugin
    address in the server's own tool stays as written.
  - **GW-11:** drop *(proposed)*; `prefixed` and `unprefixed` take the library schemes of the
    current request's server, and off a request the plugins' alone.
- [ ] **Step 2: `resources.md`.**
  - **RES-11:** drop *(proposed)*; name `kubed.mcp.resources.resource_link(uri, *, name, title,
    description, mime_type, annotations)`, its two blocks, the default `name`, the text line
    `<uri>[: <description>]`, and that it writes every served scheme.
  - **RES-13:** drop *(proposed)*; add that a hook's text (a `str` or JSON, never bytes) and both
    indexes are written, every served scheme, the plugins' included.
  - **RES-14:** drop *(proposed)*; library schemes only in what the tools send;
    `structured_content` is not written; directory read rows are structured (GW-8).
  - The intro and RES-1 unchanged; RES-9, RES-12 and RES-15 keep *(proposed)*.
- [ ] **Step 3: `delivery.md`.** DLV-6: drop the *(proposed)* before "A library's addresses in
  them are prefixed as RES-14 says." The RES-9 bullet stays *(proposed)*.
- [ ] **Step 4: `facade.md`.** FAC-2's `kubed.mcp.resources` row gains `resource_link`. FAC-11:
  `resource_link` imports the MCP SDK when it is called, never at import.
- [ ] **Step 5: `CHANGELOG.md`.** One `### Added` line under `[Unreleased]`: "Behind a gateway
  prefix, a library's addresses read with it and are written with it in its indexes, its text,
  tool results, tool descriptions and instructions; `resource_link` builds a tool-result link
  that carries it."
- [ ] **Step 6: This plan's History.** Replace "Proposed; not built." with "Built in #179:
  RES-11, RES-13 and RES-14, and the library clauses of GW-4, GW-5, GW-10 and GW-11, are no
  longer *(proposed)*", plus any change a task made to Decided, and "Do not execute: this plan is
  history."
- [ ] **Step 7: Commit and push the wiki** on `issue-179` (never `master`, never force), then
  commit the `docs` pointer: `docs: the library gateway rows are built (#179)`.

## Self-review

- **Spec coverage.** GW-4 for a library (Tasks 1, 2); GW-5 and RES-13's text (Tasks 3, 4); GW-6
  (Task 4); GW-7 (Task 4); GW-8 kept (Tasks 3, 5); GW-10 (Task 5); GW-11 (Task 1); GW-13's form
  (Task 1); RES-11 (Task 6); RES-13 incoming (Task 2); RES-14's five places: tool text, link
  `uri`, `list_resources` rows, tool description, instructions (Task 5), and its structured
  exclusion (Tasks 3, 5); DLV-6's prefix sentence (Task 5).
- **The #178 seams.** `_TakeThePrefix` and the seam take a library prefix (Task 2); `_index.md`
  and its template lines carry it (Task 3); `_index.json` is written as GW-5 writes a plugin's,
  and directory read rows stay structured (Task 3, Decided 5); `FolderNotFound` names the index
  as sent (Task 2).
- **Hotline's use.** `kb+a2a://inbox/_index.md`, `_next` and a tool's link to a task (Task 6).
- **Types.** `_write`, `_take`, `_schemes_of`, `_schemes_in`, `_plain(…, schemes)` and
  `_taken(…, schemes)` are named the same in every task; every scheme list is a
  `tuple[str, ...]`, so it hashes for the pattern cache and the build key.

## What is left for #180

- **Listing.** `resources/list` rows stay plain (GW-8); `list_resources` writes them through
  `prefixed` already (Task 5's stand-in provider pins it), so #180 adds the rows and a `kb+`
  assertion on them.
- **Completion.** `completion/complete` names a template by `ref.uri`, which no step of GW-4
  takes the prefix off today; #180 decides whether a prefixed `ref.uri` is taken
  (`_EXTENSION_METHODS` is where it would go).
- **The Resources page** names plain addresses: a page is not a request.
- **The library miss ERROR log** of #177's final review is still #180's.
- **The server's own prompt and resource text.** A library address in an `mcp.prompt`'s or an
  `mcp.resource`'s text stays plain under a prefix (R5): RES-14 lists neither, and GW-10 holds.
- **A background task's result text.** A `task=True` tool run as a task returns its result through
  the tasks extension (`tasks/result`), not the tool middleware, so a library address in it stays
  plain under a prefix (RES-14 says so). Writing it in the result path is a follow-up.

## Questions for the controller

1. **Where `resource_link` lives.** I put it in `kubed.mcp.resources`, a facade module a library
   author already imports, with its MCP SDK import inside the function (FAC-11 allows it). The
   alternative is `kubed.mcp.gateway`, which is not a facade module. Which?
2. **Which schemes a tool's text gets.** The library's alone, so GW-10 still leaves a plugin
   address in the server's own tool plain, while hook text, indexes and `resource_link` write
   every served scheme. Writing the plugins' schemes in tool results too would amend GW-10 and
   flip `test_the_servers_own_material_is_not_rewritten`. Keep the split?
3. **`structured_content`.** It is not written, so a tool with an output schema serves a prefixed
   JSON text beside a plain structured value. Walk its strings too?
4. **`resource_link`'s text line.** `<uri>: <description>`, or the address alone as RES-11's
   "the same address as text" reads literally?
5. **The server's own prompts and resources.** RES-14 does not list them, so a library address in
   an `mcp.prompt`'s text or an `mcp.resource`'s text stays plain under a prefix. Add them?
6. **The build key.** A prefixed key grows a fourth part, the library schemes (GW-6 amended in
   Task 7). The alternative, a new generation at `add_library`, also rebuilds every plain build.
