# The gateway prefix Implementation Plan

> **History.** Shipped in 0.2.0. Written 2026-11-24, for Dr K, for quick-mcp#28: step 2b of the
> [material delivery design](2026-11-24-material-delivery-design.md), after #18 (rewriters, the
> build key, the pin) and before #19. What it builds lives in the living spec:
> [gateway](../specs/gateway.md) (GW-1 to GW-8, GW-10, GW-11). GW-9, GW-4's `read_resource` clause and
> GW-7's instructions and tool results moved to [delivery](../specs/delivery.md) (DLV-6, DLV-11,
> DLV-12), built by #21 and #22.
>
> **Overtaken:** dot segments resolve on `skills/get` and `resources/directory/read` too (GW-4, SKL-14, #46).
> Since then: the plural `prompts://` and `agents://` are `prompt://` and `agent://` (0.9.0,
> PLUG-77); a `skill://` address behind a gateway prefix is `skill://<target>/...`, not
> `kb+skill://` (0.9.0, GW-13). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

**Goal:** A server behind a multiplexing gateway takes the route's prefix (`kb+`) off every
plugin address a client sends, and writes it into every plugin address in the text it serves,
inside the build its digests come from.

**Architecture:** One new public module, `kubed/mcp/gateway.py`, holds the input (`prefix()`),
the rule (`prefixed()`), and the incoming middleware. The plugin layer's build key gains the
prefix, and `Plugins._chain` appends a prefix writer after the server's rewriters, so indexes,
skill files, commands and agents are prefixed when a build is made, never on a read. With no
prefix the chain is what it is today, so a server with no rewriters serves the objects it read.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5` (middleware, providers, the Skills extension),
pytest with `asyncio_mode = "auto"`, `fastmcp.utilities.tests.asgi_server` for real HTTP headers.

**Spec:** [`docs/superpowers/specs/gateway.md`](../specs/gateway.md), finished this round from the
approved draft on the wiki's master. Rows settled with Dr K on #28: the split to #21 and #22, the
internal writer, `prefix()` / `prefixed()` (GW-11), `_index.json` as text, the hint naming the sent
URI, all three schemes in GW-4, and the `%2F` refusal. Read GW-1 to GW-11 before any task.

## The design this settles

- **Input (GW-2, GW-3).** `prefix()` reads `request_values()`: header `x-mcp-resource-prefix`
  (first value, stripped), else query `prefix` (first value, each space read as `+`); an empty
  value is none. It is valid by `^[A-Za-z][A-Za-z0-9+.-]*\+$`. An invalid value gives None and one
  warning per connection; it does **not** fall back to the query (GW-3 as written). It is read
  where it is needed, never cached: the warning is what must be once, and `_first_time` sees to it.
- **Warn once (GW-3, shared with DLV-5 at #21).** `kubed.mcp.request._first_time(name)` keeps a
  bounded map (1024 connections, the oldest forgotten first) from the connection's
  `get_context().session_id` to the names it has warned of. Off a request, it is always True.
  FastMCP 4.2 builds a new session object per HTTP request, so the object is no key; its
  `session_id` is stable for a handshake-era connection, and on the 2026-07-28 era every request
  is its own connection, so a bad prefix warns on each.
- **Outgoing (GW-5 to GW-8).** The build key is `(generation, view key, prefix)`. With a prefix,
  `_chain` is `(*rewriters, writer)`; the writer is `prefixed(text, prefix)` and runs on every
  `Site` the chain already sees: skill text files, commands, agents and both indexes (rendered from
  the request's build by `_Rewrite.indexes`, as today). Each prompt of a prefixed build is wrapped
  so its render is prefixed after the arguments are filled in (GW-7). Structured fields come from
  the providers, never from text, so they stay plain (GW-8) with no code for it.
- **Incoming (GW-4).** `_TakeThePrefix`, a middleware that `QuickMCP.__init__` inserts at index 2:
  right inside `_PinScope`, outside `NameTheIndex` and every provider. `on_read_resource` handles
  `resources/read`; `on_request` handles `skills/get` and `resources/directory/read`. It swaps the
  address only when it changes, and on a miss it re-raises the error naming the address the client
  sent, so `NameTheIndex`'s hint names it too (#28 item 5).
- **My calls on #28's brief, for Dr K to overturn:**
  - dot segments are resolved in `resources/read` only. `skills/get` matches as sent, as kb's does,
    and `resources/directory/read` matches as sent, as SKL-14 says and its tests pin. Resolving them
    there would be a change on a direct connection, which no one named;
  - the `%2F` refusal applies to the three plugin schemes only, so a server's own `workspace://`
    addresses (selenium-flow's) pass as sent, and its dump stays byte-identical.

## Global Constraints

- `fastmcp>=4.2,<5`, `requires-python = ">=3.11"`: nothing newer than 3.11 at runtime.
- `from __future__ import annotations` at the top of `kubed/mcp/gateway.py`.
- `kubed/` gets no `__init__.py`.
- Public names added: the module `kubed.mcp.gateway`, `prefix() -> str | None`,
  `prefixed(text: str, prefix: str | None) -> str`. Nothing public is renamed or retyped.
- The header is `X-MCP-Resource-Prefix` (read as `x-mcp-resource-prefix`); the query parameter is
  `prefix`. The plugin schemes are exactly `skill`, `prompts` and `agents`.
- With no prefix, a build's key is `(generation, view key, None)` and its chain is exactly the
  server's rewriters: the bytes are what they are today.
- A logged prefix value is `repr()` of its first 64 characters: client input is never logged whole.
- No first name, surname or hostname in code, tests or commits; examples use `example.com`.
- Checks for every task: `pytest` (the whole suite, as `.github/workflows/test.yml` runs it after
  `pip install .[test,tasks]`) and `ruff check .` (`.github/workflows/lint.yml`).

## Review Focus

1. **A tool reading its own server inside a prefixed request** (`ctx.read_resource("skill://…")`)
   shares the request's pin, so it gets the prefixed text a client would. Pinned in Task 2.
2. **A background task's worker** has only the snapshotted headers; `prefix()` still finds the
   header there. Pinned in Task 1.
3. **A fragment or query on an incoming address** (`kb+skill://lib/guide/SKILL.md#top`) survives
   the strip and the dot resolution as sent. Pinned in Task 3.
4. **A prompt argument that is already prefixed** (`kb+skill://…`) is not prefixed twice. Pinned in
   Task 2.
5. **A long or hostile invalid prefix** is logged as `repr()` of 64 characters, never whole.
   Pinned in Task 1.

---

## File structure

| File | Responsibility |
|---|---|
| `kubed/mcp/gateway.py` (new) | `prefix()`, `prefixed()`, the address rule for incoming addresses, `_TakeThePrefix` |
| `kubed/mcp/request.py` | `_first_time(name)`, the once-per-connection gate |
| `kubed/mcp/plugins.py` | the key and chain gain the prefix; `_Prefixed`, a prompt whose render is prefixed |
| `kubed/mcp/app.py` | inserts `_TakeThePrefix` at index 2 |
| `tests/gateway_server.py` (new) | the `kit` fixture plugin and `over_http(mcp, header=, query=)` |
| `tests/test_gateway.py` (new) | Task 1: the input and the rule |
| `tests/test_gateway_text.py` (new) | Task 2: outgoing text and builds |
| `tests/test_gateway_addresses.py` (new) | Task 3: incoming addresses |

---

### Task 1: The input and the rule (GW-2, GW-3, GW-5's rule, GW-11)

**Files:**
- Create: `kubed/mcp/gateway.py`
- Modify: `kubed/mcp/request.py` (add `_first_time`)
- Create: `tests/gateway_server.py`, `tests/test_gateway.py`

**Interfaces:**
- Produces:
  - `gateway.HEADER = "x-mcp-resource-prefix"`, `gateway.QUERY = "prefix"`,
    `gateway.SCHEMES = ("skill", "prompts", "agents")`
  - `gateway.prefix() -> str | None`
  - `gateway.prefixed(text: str, prefix: str | None) -> str`
  - `request._first_time(name: str) -> bool`
  - `tests/gateway_server.py`: `KIT_TREE: dict[str, str]`, `kit(tmp_path) -> QuickMCP` (plugin
    `kit` under namespace `lib`, server name `t`), and the async context manager
    `over_http(mcp: QuickMCP, header: str | None = None, query: str | None = None, mode: str =
    "auto")` yielding an open `Client`. `query` is appended raw to the URL as `?prefix=<query>`, as
    `test_request.py` does; `mode="legacy"` pins the handshake era, where a connection outlives a
    request.

`KIT_TREE` is, exactly:

```python
KIT_TREE = {
    "skills/guide/SKILL.md": (
        "---\nname: guide\ndescription: Start at skill://lib/guide/SKILL.md.\n---\n\n"
        "# Guide\n\nRead skill://lib/guide/references/a.md, then "
        "skill://lib/guide/references/../SKILL.md. Not myskill://x, and not "
        "kb+skill://lib/guide/SKILL.md again.\n"
    ),
    "skills/guide/references/a.md": "# A\n\nBack to skill://lib/guide/SKILL.md.\n",
    "commands/ask.md": (
        "---\ndescription: Ask.\narguments:\n- name: topic\n  required: true\n---\n"
        "Ask about {{ topic }}; see skill://lib/guide/SKILL.md and prompts://lib/ask.md.\n"
    ),
    "agents/scout.md": (
        "---\nname: scout\ndescription: Scouts agents://lib/scout.md.\nskills: [guide]\n---\n"
        "Read agents://lib/scout.md and skill://lib/guide/SKILL.md.\n"
    ),
}
```

Served under `lib`, the prompt is `lib_ask` and the agent `lib_scout` (as `test_plugin_views.py`
names `one_wave` and `one_scout`).

- [ ] **Step 1: Write the failing tests** in `tests/test_gateway.py`:

```python
@pytest.mark.parametrize(("text", "expected"), [
    ("see skill://a/SKILL.md", "see kb+skill://a/SKILL.md"),
    ("prompts://a/x.md agents://a/y.md", "kb+prompts://a/x.md kb+agents://a/y.md"),
    ("(skill://a) /skill://a", "(kb+skill://a) /kb+skill://a"),
    ("kb+skill://a xx+skill://a myskill://a my.skill://a my-skill://a 9skill://a",
     "kb+skill://a xx+skill://a myskill://a my.skill://a my-skill://a 9skill://a"),
    ("https://example.com/x", "https://example.com/x"),
])
def test_prefixed_follows_gw5(text, expected):
    assert prefixed(text, "kb+") == expected
    assert prefixed(expected, "kb+") == expected  # idempotent

def test_prefixed_without_a_prefix_is_the_text():
    text = "skill://a"
    assert prefixed(text, None) is text

@pytest.mark.parametrize("bad", ["kb", "+kb+", "9kb+", "k b+", "", "kb+/"])
def test_prefixed_refuses_an_invalid_prefix(bad):
    with pytest.raises(ValueError):
        prefixed("skill://a", bad)
```

  and, through a server with a tool `@mcp.tool def seen() -> str | None: return prefix()`:

```python
async def test_the_header_names_the_prefix(): ...        # header "kb+" -> "kb+"
async def test_a_header_is_stripped(): ...                # header " kb+ " -> "kb+"
async def test_the_query_reads_a_space_as_plus(): ...     # query "kb+" (arrives "kb ") -> "kb+"
async def test_the_header_wins_over_the_query(): ...      # header "kb+", query "xx+" -> "kb+"
async def test_an_empty_header_is_none(): ...             # header "", query "xx+" -> "xx+"
async def test_neither_is_none(): ...                     # -> None; and Client(mcp.server) -> None
def test_outside_a_request_it_is_none(): ...              # prefix() is None
def test_a_background_task_keeps_the_header():            # Review Focus 2
    # _background_task_headers.set({"X-MCP-Resource-Prefix": "kb+"}), as test_request.py does
    assert prefix() == "kb+"
async def test_an_invalid_prefix_is_none_and_warned_once_per_connection(caplog):
    # header "kb" on one connection: two calls of seen() -> None, None; one WARNING on
    # logger "kubed.mcp.gateway" naming "X-MCP-Resource-Prefix". A second connection warns again
    # (two in all). An invalid header with a valid query is still None (GW-3).
async def test_a_long_invalid_prefix_is_logged_cut(caplog):  # Review Focus 5
    # header "x" * 1000: the one record's message holds repr("x" * 64) and not "x" * 65
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_gateway.py -v`
Expected: FAIL, `ModuleNotFoundError: No module named 'kubed.mcp.gateway'`.

- [ ] **Step 3: Implement `kubed/mcp/request.py: _first_time(name: str) -> bool`.** True the first
  time the current connection asks for `name`, then False; True whenever `get_context()` raises
  `RuntimeError` or has no session. A module-level `OrderedDict[str, set[str]]` keyed by
  `get_context().session_id`, bounded at 1024 (the session object is new per request in
  FastMCP 4.2, so a weak map by it warns every time).

- [ ] **Step 4: Implement `kubed/mcp/gateway.py`.** Module docstring: why the module exists (a
  gateway rewrites structured fields, never text). `log = logging.getLogger(__name__)`.
  - `_VALID = re.compile(r"[A-Za-z][A-Za-z0-9+.-]*\+")`, matched with `fullmatch`.
  - `_ADDRESS = re.compile(r"(?<![A-Za-z0-9+.-])(?=(?:skill|prompts|agents)://)")`;
    `prefixed` returns `text` itself for None, raises `ValueError` naming GW-3's rule for an
    invalid prefix, else `_ADDRESS.sub(lambda _: prefix, text)`.
  - `prefix()`: `request_values()`; None → None. Header value: first of `headers[HEADER]`,
    `.strip()`. Else query: first of `params[QUERY]`, `.replace(" ", "+")`. Empty → the next
    source; none → None. Invalid → None, and when `_first_time("prefix")`, one
    `log.warning("X-MCP-Resource-Prefix %r is not a valid prefix, so this connection is served "
    "none: a prefix is a letter, then letters, digits, +, - or ., ending in +", value[:64])`.

- [ ] **Step 5: Run the tests to see them pass**

Run: `pytest tests/test_gateway.py -v`
Expected: PASS.

- [ ] **Step 6: The whole suite and the lint**

Run: `pytest && ruff check .`
Expected: every test passes; `All checks passed!`.

- [ ] **Step 7: Commit**

```bash
git add kubed/mcp/gateway.py kubed/mcp/request.py tests/gateway_server.py tests/test_gateway.py
git commit -S -m "feat(gateway): read the resource prefix and write it by GW-5's rule"
```

---

### Task 2: Outgoing text and the build key (GW-5 to GW-8, GW-10)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`Plugins._key`, `Plugins._chain`, `Plugins._pin`,
  `Plugins._make`; new private `_Prefixed`)
- Create: `tests/test_gateway_text.py`

**Interfaces:**
- Consumes: `gateway.prefix()`, `gateway.prefixed()`; `kit`, `over_http` from Task 1.
- Produces:
  - `Plugins._key(self, state: _State, view: View, prefix: str | None) -> _Key`, returning
    `(state.generation, view.key, prefix)`. `key[2]` is the prefix wherever a key is read.
  - `Plugins._chain(self, key: _Key) -> tuple[Rewriter, ...]`: `self._rewriters` when `key[2]` is
    None, else `(*self._rewriters, writer)` where `writer(site, text)` is
    `prefixed(text, key[2])`.
  - `_Prefixed(FilePrompt)`, private: a field `prefix: str`, and `render` returning
    `prefixed(await super().render(arguments), self.prefix)`.

- [ ] **Step 1: Write the failing tests** in `tests/test_gateway_text.py`, each over `kit(tmp_path)`:

```python
async def test_a_prefixed_request_reads_prefixed_text(tmp_path):
    # header "kb+"
    # SKILL.md text holds "kb+skill://lib/guide/references/a.md",
    #   "kb+skill://lib/guide/references/../SKILL.md", "myskill://x", and no "kb+kb+"
    # references/a.md holds "Back to kb+skill://lib/guide/SKILL.md."
    # _index.md of skill://lib/guide/references: every line starts "kb+skill://lib/guide/references/"
    # _index.json of skill://lib/guide: every row's "uri" starts "kb+skill://lib/guide"
    # get_prompt("lib_ask", {"topic": "skill://lib/guide/references/a.md"}): the text holds
    #   "Ask about kb+skill://lib/guide/references/a.md" and "kb+prompts://lib/ask.md"
    # agents/get lib_scout: instructions hold "kb+agents://lib/scout.md"; description is
    #   "Scouts kb+agents://lib/scout.md."
    # skills/list entry: frontmatter description is "Start at kb+skill://lib/guide/SKILL.md."

async def test_structured_fields_stay_plain(tmp_path):  # GW-8
    # header "kb+": no "kb+" in resources/list uris and names, skills/list entry uri and each
    # resource uri, resources/directory/read children uris of skill://lib/guide, or
    # agents/get _meta["io.kubed/agent"]["skills"], which == {"guide": "skill://lib/guide/SKILL.md"}

async def test_digests_agree_under_a_prefix(tmp_path):
    # header "kb+": for each skills/list resource, size == len(read bytes) and digest ==
    # "sha256:" + sha256(read bytes); the _manifest's hash and size agree with the same reads

async def test_with_no_prefix_the_build_is_the_objects_read(tmp_path):
    # a tool returns [list(pin.key), build.catalogue["lib/guide"] is
    # mcp._plugins.current[0].catalogue["lib/guide"]] for pin = await mcp._plugins.pinned():
    # with no header, and with header "kb", it is [[mcp.generation, None, None], True]

async def test_prefixed_and_plain_builds_stay_apart(tmp_path):  # GW-6
    # plain, then "kb+", then plain: the two plain reads of SKILL.md are equal and hold no
    # "kb+skill://lib/guide/references" (the fixture's own literal kb+ address aside);
    # mcp._plugins._memo.builds has keys {(1, None, None), (1, None, "kb+")}

async def test_the_writer_runs_after_the_servers_rewriters(tmp_path):
    # a server rewriter appends "Also skill://lib/guide/references/a.md.\n" to any text whose
    # site.path ends "SKILL.md", and records every text it is shown: the SKILL.md read under
    # "kb+" ends "Also kb+skill://lib/guide/references/a.md.\n", and no recorded text holds
    # "kb+skill://lib/guide/references" (it never sees the writer's output)

async def test_a_prefixed_argument_is_not_prefixed_again(tmp_path):  # Review Focus 4
    # header "kb+": get_prompt("lib_ask", {"topic": "kb+skill://lib/guide/SKILL.md"}) holds no
    # "kb+kb+"

async def test_a_tool_reading_inside_a_prefixed_request_gets_the_prefixed_text(tmp_path):
    # Review Focus 1: a tool reads skill://lib/guide/SKILL.md with ctx.read_resource and returns
    # its text; called under "kb+", it holds "kb+skill://lib/guide/references/a.md"

async def test_the_servers_own_material_is_not_rewritten(tmp_path):  # GW-10
    # @mcp.prompt "own" returning "see skill://lib/guide/SKILL.md", @mcp.resource("own://note")
    # returning the same, @mcp.tool returning the same: under "kb+" all three are as returned
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_gateway_text.py -v`
Expected: FAIL: the texts hold no `kb+`, and the key has two parts.

- [ ] **Step 3: Implement the key and the chain.** `_pin` calls `gateway.prefix()` after the view
  and passes it to `_key`. `_chain` as in Interfaces; `_make` is unchanged for skills, commands,
  agents and indexes, since the chain already runs over all four.

- [ ] **Step 4: Implement `_Prefixed`.** In `_make`, when `key[2]` is not None, each prompt that
  goes into the build is `_Prefixed(**{f: getattr(p, f) for f in FilePrompt.model_fields},
  prefix=key[2])`. The no-prefix path is untouched.

- [ ] **Step 5: Run the tests to see them pass**

Run: `pytest tests/test_gateway_text.py tests/test_rewriters.py tests/test_plugin_views.py -v`
Expected: PASS. `test_the_chain_has_an_end_that_runs_last` monkeypatches `_chain(self, key)` and
still passes; `test_no_rewriter_serves_the_objects_as_read` still passes.

- [ ] **Step 6: The whole suite and the lint**

Run: `pytest && ruff check .`
Expected: every test passes; `All checks passed!`.

- [ ] **Step 7: Commit**

```bash
git add kubed/mcp/plugins.py tests/test_gateway_text.py
git commit -S -m "feat(gateway): write the prefix into every build's text, keyed by it"
```

---

### Task 3: Incoming addresses (GW-4)

**Files:**
- Modify: `kubed/mcp/gateway.py` (add `_plain`, `_as_sent`, `_TakeThePrefix`)
- Modify: `kubed/mcp/app.py` (`QuickMCP.__init__`)
- Create: `tests/test_gateway_addresses.py`

**Interfaces:**
- Consumes: `gateway.prefix()`, `gateway.SCHEMES`; `skills.FolderNotFound`; `kit`, `over_http`.
- Produces:
  - `gateway._plain(uri: str, prefix: str | None, *, dots: bool) -> str`: the address providers are
    asked, by GW-4's steps.
  - `gateway._TakeThePrefix(Middleware)`, inserted by `QuickMCP.__init__` as
    `self.server.middleware.insert(2, _TakeThePrefix())`, right after `_PinScope`.

The algorithm `_plain` follows, because the tests leave choices in it:

```text
0. m = re.match(r"(?:[A-Za-z][A-Za-z0-9+.-]*\+)?(skill|prompts|agents)://", uri)
   no match                                   -> return uri as sent (any other scheme)
   scheme = m[1]; NOWHERE = f"{scheme}://%2F"  (as kb's SKL-13)
1. "%2f" in uri.lower()                       -> return NOWHERE
2. prefix and uri starts with prefix + scheme + "://"  -> uri = uri[len(prefix):]
   else uri does not start with scheme + "://"         -> return uri as sent (another prefix,
                                                          or a prefixed one with no prefix)
3. not dots                                   -> return uri
   split off the first "?" or "#" and what follows (kept as sent); split the path after "://"
   on "/"; drop "" and "."; ".." pops the last kept segment, or, with none kept, -> return
   NOWHERE; return f"{scheme}://" + "/".join(kept) + "/" when the path ended in "/" and kept
   is not empty (a trailing slash names no folder, SKL-11) + the kept query or fragment
```

- [ ] **Step 1: Write the failing tests** in `tests/test_gateway_addresses.py`:

```python
@pytest.mark.parametrize(("uri", "prefix", "dots", "expected"), [
    ("kb+skill://lib/guide/SKILL.md", "kb+", True, "skill://lib/guide/SKILL.md"),
    ("kb+prompts://lib/ask.md", "kb+", True, "prompts://lib/ask.md"),
    ("kb+agents://lib/scout.md", "kb+", False, "agents://lib/scout.md"),
    ("xx+skill://lib/guide/SKILL.md", "kb+", True, "xx+skill://lib/guide/SKILL.md"),
    ("kb+skill://lib/guide/SKILL.md", None, True, "kb+skill://lib/guide/SKILL.md"),
    ("kb+skill://lib/guide/references/../SKILL.md", "kb+", True, "skill://lib/guide/SKILL.md"),
    ("skill://lib/guide/references/..", None, True, "skill://lib/guide"),
    ("skill://lib/guide/references/../SKILL.md", None, False,
     "skill://lib/guide/references/../SKILL.md"),
    ("skill://lib/../..", None, True, "skill://%2F"),
    ("skill://lib/guide/references%2Fa.md", None, True, "skill://%2F"),
    ("kb+skill://lib/guide%2fSKILL.md", "kb+", False, "skill://%2F"),
    ("kb+skill://lib/guide/./SKILL.md#top", "kb+", True, "skill://lib/guide/SKILL.md#top"),
    ("kb+skill://lib/guide/SKILL.md?v=../x", "kb+", True, "skill://lib/guide/SKILL.md?v=../x"),
    ("workspace://a%2Fb/../c", "kb+", True, "workspace://a%2Fb/../c"),
])
def test_the_plain_address(uri, prefix, dots, expected):  # Review Focus 3 in the #/? rows
    assert _plain(uri, prefix, dots=dots) == expected
```

  and, over `kit(tmp_path)` with `over_http`:

```python
READS_BACK = [  # (method, sent under "kb+", the plain address read for comparison)
    ("resources/read", "kb+skill://lib/guide/SKILL.md", "skill://lib/guide/SKILL.md"),
    ("resources/read", "kb+skill://lib/guide/references/a.md", "skill://lib/guide/references/a.md"),
    ("resources/read", "kb+skill://lib/guide/references/../SKILL.md", "skill://lib/guide/SKILL.md"),
    ("resources/read", "kb+skill://lib/guide/_index.md", "skill://lib/guide/_index.md"),
    ("resources/read", "kb+skill://lib/guide/_manifest", "skill://lib/guide/_manifest"),
    ("skills/get", "kb+skill://lib/guide/SKILL.md", "skill://lib/guide/SKILL.md"),
    ("resources/directory/read", "kb+skill://lib/guide", "skill://lib/guide"),
]

@pytest.mark.parametrize(("method", "sent", "plain"), READS_BACK)
async def test_every_link_reads_back_under_the_prefix(tmp_path, method, sent, plain):
    # under "kb+", the result for `sent` == the result for `plain` on the same connection, except
    # that a resources/read's contents[0].uri == sent

async def test_every_address_in_the_served_text_reads(tmp_path):
    # under "kb+": every kb+skill:// address found (by regex) in SKILL.md, references/a.md and
    # both indexes of skill://lib/guide reads without error

async def test_prompts_and_agents_addresses_lose_the_prefix(tmp_path):
    # the server's own @mcp.resource("prompts://own/x.md") and ("agents://own/y.md"): under "kb+",
    # kb+prompts://own/x.md and kb+agents://own/y.md read their text

MISSES = [  # (method, header, sent)
    ("resources/read", "kb+", "xx+skill://lib/guide/SKILL.md"),
    ("resources/read", None, "kb+skill://lib/guide/SKILL.md"),
    ("skills/get", "kb+", "xx+skill://lib/guide/SKILL.md"),
    ("skills/get", None, "kb+skill://lib/guide/SKILL.md"),
    ("resources/directory/read", None, "kb+skill://lib/guide"),
    ("resources/read", None, "skill://lib/../.."),
    *[(m, h, u) for h in (None, "kb+") for (m, u) in [
        ("resources/read", f"{h or ''}skill://lib/guide/references%2Fa.md"),
        ("resources/read", f"{h or ''}skill://lib/guide/references%2fa.md"),
        ("skills/get", f"{h or ''}skill://lib%2Fguide/SKILL.md"),
        ("resources/directory/read", f"{h or ''}skill://lib/guide%2Freferences"),
    ]],
]

@pytest.mark.parametrize(("method", "header", "sent"), MISSES)
async def test_what_resolves_to_nothing_fails_as_a_missing_one_does(tmp_path, method, header, sent):
    # the MCPError for `sent` has the code, message and data of the one for a missing address of
    # the same method on the same connection (skill://lib/nope/SKILL.md, or skill://lib/nope for a
    # directory read), with that address replaced by `sent`

async def test_the_folder_hint_names_the_uri_as_sent(tmp_path):
    # under "kb+", resources/read of kb+skill://lib/guide/references fails with message
    # f"Resource not found: {sent!r}. {sent} is a folder: read {sent}/_index.md to list it." and
    # data {"uri": sent}
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_gateway_addresses.py -v`
Expected: FAIL: `_plain` cannot be imported, and the prefixed reads miss.

- [ ] **Step 3: Implement `_plain`** by the algorithm above.

- [ ] **Step 4: Implement `_as_sent(exc: Exception, passed: str, sent: str) -> Exception | None`.**
  A `FolderNotFound` is `FolderNotFound(sent)`; a FastMCP `NotFoundError` is
  `NotFoundError(str(exc).replace(passed, sent))`; any other `MCPError` is
  `MCPError(code=…, message=message.replace(passed, sent), data=…)` with a dict `data`'s `"uri"`
  set to `sent` when it was `passed`; anything else is None and is raised as it was.

- [ ] **Step 5: Implement `_TakeThePrefix`.**
  - `on_read_resource`: `sent = str(context.message.uri)`, `passed = _plain(sent, prefix(),
    dots=True)`; when they differ, `call_next(context.copy(message=context.message.model_copy(
    update={"uri": passed})))`, else `call_next(context)`. On an exception, raise `_as_sent(…)
    from None` when it gives one.
  - `on_request`: for `context.method` in `("skills/get", "resources/directory/read")` only, with
    `dots=False`. The message is a `Mapping` with a string `"uri"` (copied as `{**message, "uri":
    passed}`); anything else passes on. FastMCP 4.2.5 hands an extension method its raw params as
    a dict and folds back only a Mapping (`server/low_level.py:64-114`), so a model branch could
    never take effect.
  - A read's contents name the URI the request carried: the `READS_BACK` test checks it. If FastMCP
    names them by the address passed down, `on_read_resource` returns the result with each
    content's URI set to `sent`.
  - `QuickMCP.__init__` inserts it at index 2, after the `_PinScope` line, with a comment: inside
    the pin, outside `NameTheIndex` and every provider.

- [ ] **Step 6: Run the tests to see them pass**

Run: `pytest tests/test_gateway_addresses.py tests/test_skill_folders.py tests/test_skills.py -v`
Expected: PASS; SKL-14's refusal of `skill://demo/x/../references` in a directory read still holds.

- [ ] **Step 7: The whole suite and the lint**

Run: `pytest && ruff check .`
Expected: every test passes; `All checks passed!`.

- [ ] **Step 8: Commit**

```bash
git add kubed/mcp/gateway.py kubed/mcp/app.py tests/test_gateway_addresses.py
git commit -S -m "feat(gateway): take the request's prefix off incoming addresses"
```

---

### Task 4: The spec, the design and the changelog

**Files:**
- Modify (wiki, `docs/`): `superpowers/specs/gateway.md`,
  `superpowers/plans/2026-11-24-material-delivery-design.md`
- Modify: `CHANGELOG.md` (`[Unreleased]` only)

- [ ] **Step 1: Drop *(proposed)*** from GW-1 to GW-8, GW-10 and GW-11. GW-9 keeps it: it points
  at DLV-12. No other row changes.
- [ ] **Step 2: The design's History header** gains, after its step-1 sentence: "Step 2b is built
  (quick-mcp#28): GW-1 to GW-8, GW-10 and GW-11; GW-9 waits on DLV-12." Edit it on top of the
  History #18 wrote, in a wiki checkout that has #18's commits (see the notes on the docs pointer).
- [ ] **Step 3: The changelog**, under `[Unreleased]` → `### Added`, after the last line:

```markdown
- A server behind a multiplexing gateway takes its `X-MCP-Resource-Prefix` (or `?prefix=`) off the addresses clients send and writes it into the text it serves.
- `kubed.mcp.gateway.prefix()` and `prefixed(text, prefix)` prefix a server's own text the same way.
```

- [ ] **Step 4: Check**

Run: `pytest && ruff check .`
Expected: every test passes; `All checks passed!`. `grep -n "proposed" docs/superpowers/specs/gateway.md`
shows GW-9 alone.

- [ ] **Step 5: Commit**, the wiki first, on the wiki branch `issue-28`, then the pointer here:

```bash
git -C docs add superpowers/specs/gateway.md superpowers/plans/2026-11-24-material-delivery-design.md
git -C docs commit -S -m "gateway: GW-1 to GW-8, GW-10 and GW-11 are built"
git -C docs push origin HEAD:issue-28
git add docs CHANGELOG.md
git commit -S -m "docs: the gateway prefix is built"
```

## QA for Dr K (not CI)

- selenium-flow's dump through this branch is byte-identical.
- kb's live dump over its ten scopes, with and without `kb+`, keeps its prefixed rows unchanged;
  `_index.json`'s URIs, now prefixed, are the one named change if kb's differ today.
