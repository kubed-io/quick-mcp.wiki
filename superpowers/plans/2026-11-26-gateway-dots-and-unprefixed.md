# Dot segments on every address method, and `gateway.unprefixed` Implementation Plan

> **History.** Shipped in 0.4.1. Written 2026-11-26 for #46 (quick-mcp#56). What it builds is in the living spec:
> [gateway](../specs/gateway.md) (GW-4, GW-11) and [skills](../specs/skills.md) (SKL-14, SKL-16,
> SKL-23), each row edited in the task that changes the code under it. It overturns one call of
> [the gateway prefix plan](2026-11-24-gateway-prefix.md), that dot segments resolve in
> `resources/read` only, and Task 1 records that in that plan's History. Approved by Dr K on #56,
> with `release:patch`.
> Since then: the plural `prompts://` and `agents://` are `prompt://` and `agent://` (0.9.0,
> PLUG-77); a `skill://` address behind a gateway prefix is `skill://<target>/...`, not
> `kb+skill://` (0.9.0, GW-13). Read the body as history; the spec has the present.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

**Goal:** `skills/get` and `resources/directory/read` resolve `.` and `..` as `resources/read`
does, and `kubed.mcp.gateway.unprefixed(uri, prefix=None)` is public, the inverse of
`prefixed()`.

**Architecture:** One module changes, `kubed/mcp/gateway.py`. `_plain` loses its `dots` flag,
so both `_TakeThePrefix` handlers run every GW-4 step. Step 2 of `_plain` (taking the request's
own prefix off) becomes the public `unprefixed`, which mcp-kb's hint middleware then calls in
place of its own stripping.

**Tech Stack:** Python 3.11+, FastMCP `>=4.2,<5`, pytest, ruff.

**Spec:** #46's notes are the brief, approved by Dr K, and its thread settles the one open call:
`skills/get` resolves dots too, one rule for all three methods, and
`…/references/../SKILL.md` returns the plain entry. The rows below are the contract. Their new
text is given in each task. No separate design file: the change is five row edits.

## The design this settles

1. **One rule on all three methods.** `_plain(uri, prefix)` has no `dots` parameter. GW-4's
   other rules stay as they are and now apply to all three methods:
   - `%2F` resolves to nothing;
   - a `..` past the root resolves to nothing;
   - a trailing `/` is kept, so it misses as SKL-14 says;
   - a `?` or `#` tail is kept as sent.

   `_as_sent` already renames every miss back to the address as sent, so a dotted miss on
   `skills/get` or `resources/directory/read` needs no new code.
2. **The reply is the plain one.** `skills/get` of a dotted entry returns the entry whose `uri`
   is the plain address, and a dotted folder lists the plain folder's children with their own
   URIs. Both are structured addresses (GW-8). Only `resources/read` answers with the URI as sent,
   as today.
3. **It reaches direct connections.** `QuickMCP.__init__` inserts `_TakeThePrefix` on every server
   (`app.py:204`), so a dotted folder that was `Directory not found` with no gateway now lists.
   This is the behaviour change the changelog names. A bare FastMCP server that calls
   `skills.serve` itself has no `_TakeThePrefix`. It is out of scope, and no test or consumer uses
   one.
4. **`_AS_SENT` is renamed `_EXTENSION_METHODS`**, since nothing is matched as sent any more.
   Its value stays `("skills/get", "resources/directory/read")`.
5. **`unprefixed(uri: str, prefix: str | None = None) -> str`** takes one address, not text:
   - When `prefix` is None, the result is `uri` unchanged, mirroring `prefixed(text, None)`.
     Callers pass `prefix()`.
   - A `prefix` GW-3 refuses (`""` included) raises `ValueError` with exactly `prefixed`'s
     message. Both functions call one private check.
   - When `uri` starts with `f"{prefix}{scheme}://"` for a scheme in `SCHEMES`, the result is
     `uri[len(prefix):]`. Anything else comes back as sent: another prefix, a doubled prefix
     (`kb+kb+skill://`), another case (`KB+`), or another scheme.
   - It resolves no dot segment and refuses no `%2F`. Those are GW-4's other steps and stay in
     `_plain`. So `unprefixed(prefixed(a, p), p) == a` for a plain served address `a`.
   - `_plain` calls it for step 2. The `None` default stays, as the issue wrote it.

## Global Constraints

- `fastmcp>=4.2,<5`. Python 3.11 is the floor, and it gates every PR.
- `kubed/` gets no `__init__.py` (PEP 420).
- One public name is added, `kubed.mcp.gateway.unprefixed`. Nothing public is renamed or
  retyped. `_plain`, `_as_sent`, `_EXTENSION_METHODS` and `_TakeThePrefix` stay private.
- `docs/` is the wiki. Commit there on its branch `issue-46`, push it, then commit the `docs`
  pointer here. Never push the wiki's `master`.
- Changelog: only `[Unreleased]`, one short line per entry, never a version heading. Task 1 adds
  the `### Changed` line and Task 2 the `### Added` line. `### Added` goes above `### Changed`.
- The release is `release:patch` (Dr K on #56), never minor: 0.4.0 is Epic 5's line.
- Every task must pass two checks from the repository root, after `pip install -e .[test,tasks]`:
  `pytest` (what `test.yml` runs) and `ruff check .` (what `lint.yml` runs).
- Tests use `pytestmark = pytest.mark.unit` and no network. Raw requests go through
  `skill_server.request` / `read_directory`, never `Client.read_resource`, because it
  normalises a URI before sending it. Use `gateway_server.kit` / `over_http` for a prefix, and
  `skill_server.demo` for a direct connection.
- Parity: selenium-flow's dump stays byte-identical. Its `workspace://` addresses pass untouched,
  and no served text changes.

## Review Focus

1. **A doubled prefix, `kb+kb+skill://lib/guide/SKILL.md`, under `kb+`.** A person expects one
   `kb+` to come off at most, so the result is still prefixed, goes on as sent and misses. Test
   in Task 2.
2. **A dotted folder that ends in a slash, `skill://lib/guide/references/../`.** A person expects
   the trailing slash to miss as it does undotted (SKL-14), with the miss naming the address as
   sent. Test in Task 1.
3. **A dotted `skills/get` that resolves to a file other than `SKILL.md`, such as
   `skill://lib/guide/SKILL.md/../references/a.md`.** A person expects `Unknown skill URI` naming
   what they sent. Test in Task 1.
4. **A dotted folder with a `cursor`.** A person expects the page the plain folder gives for the
   same cursor, since only `uri` is rewritten. Test in Task 1.
5. **A prefix in another case (`KB+skill://`) or before another scheme (`kb+workspace://`).** A
   person expects either to come back as sent: the prefix match is exact, and only the plugin
   schemes are touched. Test in Task 2.

---

### Task 1: Dot segments resolve on `skills/get` and `resources/directory/read` (GW-4, SKL-14, SKL-16, SKL-23)

**Files:**
- Modify: `kubed/mcp/gateway.py`:
  - `_plain` drops `dots`, and its docstring drops the `dots` sentence;
  - `_AS_SENT` becomes `_EXTENSION_METHODS`, with the comment "The methods besides
    resources/read that name a plugin address";
  - both handlers call `_plain(sent, prefix())`.
- Test: `tests/test_gateway_addresses.py` (`test_the_plain_address`, `READS_BACK`, `SEEN`,
  `MISSES`)
- Test: `tests/test_skill_folders.py`:
  - rename and flip `test_the_method_matches_the_uri_as_sent_while_a_read_normalises`;
  - add one paging test.
- Modify: `docs/superpowers/specs/gateway.md` (GW-4)
- Modify: `docs/superpowers/specs/skills.md` (SKL-14, SKL-16, SKL-23)
- Modify: `docs/superpowers/plans/2026-11-24-gateway-prefix.md` (History)
- Modify: `CHANGELOG.md`

**Interfaces:**
- Produces: `_plain(uri: str, prefix: str | None) -> str`, which Task 2 changes inside only.

- [x] **Step 1: Write the failing tests**

  In `tests/test_gateway_addresses.py`:

```python
# test_the_plain_address: drop the "dots" column and pass _plain(uri, prefix).
# The one row that was unresolved now resolves:
("skill://lib/guide/references/../SKILL.md", None, "skill://lib/guide/SKILL.md"),

READS_BACK += [
    ("skills/get", "kb+skill://lib/guide/references/../SKILL.md", "skill://lib/guide/SKILL.md"),
    ("resources/directory/read", "kb+skill://lib/guide/references/..", "skill://lib/guide"),
]

SEEN += [
    ("kb+", "skills/get", "kb+skill://lib/guide/references/../SKILL.md", "skill://lib/guide/SKILL.md"),
    ("kb+", "resources/directory/read", "kb+skill://lib/guide/./references", "skill://lib/guide/references"),
    (None, "skills/get", "skill://lib/guide/./SKILL.md", "skill://lib/guide/SKILL.md"),
    (None, "resources/directory/read", "skill://lib/guide/references/..", "skill://lib/guide"),
]

MISSES += [  # for h in (None, "kb+"), each sent as f"{h or ''}skill://..."
    ("skills/get", h, "skill://lib/../.."),
    ("resources/directory/read", h, "skill://lib/../.."),
    ("resources/directory/read", h, "skill://lib/guide/references/../"),       # Review Focus 2
    ("skills/get", h, "skill://lib/guide/SKILL.md/../references/a.md"),        # Review Focus 3
]
```

  In `tests/test_skill_folders.py`, `test_the_method_matches_the_uri_as_sent_while_a_read_normalises`
  becomes `test_a_dotted_folder_lists_as_its_index_reads`:

```python
async def test_a_dotted_folder_lists_as_its_index_reads():  # SKL-16
    dotted = f"{ROOT}/x/../references"
    # read_directory(client, uri=dotted) and read_json(client, f"{dotted}/_index.json") on demo()
    assert [r["uri"] for r in listed["resources"]] == REFERENCE_URIS
    assert [r["uri"] for r in index] == REFERENCE_URIS

async def test_a_dotted_folder_pages_as_the_plain_one():  # Review Focus 4
    # on demo(): the root has more than one child, so cursor "1" is valid
    assert await read_directory(client, uri=f"{REFERENCES}/..", cursor="1") == \
        await read_directory(client, uri=ROOT, cursor="1")
```

- [x] **Step 2: Run them to see them fail**

  Run: `pytest tests/test_gateway_addresses.py tests/test_skill_folders.py -v`
  Expected: FAIL. `_plain` still requires `dots`, so `test_the_plain_address` fails with a
  `TypeError`. The new `READS_BACK` and `SEEN` rows and both folder tests miss with
  `Directory not found` or `Unknown skill URI`. The new `MISSES` rows already pass.

- [x] **Step 3: Implement** the Files list above (design calls 1 and 4).

- [x] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass, including
  `test_a_trailing_slash_is_a_plain_miss` and `test_every_address_in_the_served_text_reads`
  unchanged.

- [x] **Step 5: Spec, History and changelog**
  - GW-4: step 3 becomes "The address's dot segments are resolved, in its path alone: an
    empty or `.` segment goes, a `..` takes the segment before it, and a `..` with none before it
    resolves to nothing. A trailing `/` is kept, so it names no folder (SKL-11) and misses as it
    does without a gateway. A query or fragment is kept as sent." Its last sentence, "`skills/get`
    and `resources/directory/read` match the address as sent (SKL-14), less the prefix.", is
    deleted. After the paragraph "An address with any other prefix…", add: "`skills/get` and
    `resources/directory/read` answer with the plain address's entry or children, whose URIs
    are structured (GW-8)."
  - SKL-14: "It matches `uri` exactly as sent." becomes "It matches `uri` as GW-4 leaves it: less
    the request's prefix, its dot segments resolved."
  - SKL-16: "while `resources/directory/read` refuses `skill://demo/x/../references` (SKL-14)."
    becomes "and `resources/directory/read` of `skill://demo/x/../references` lists that folder
    (GW-4)."
  - SKL-23: "any URI but an entry's `SKILL.md` fails" becomes "any URI that is not, as GW-4
    leaves it, an entry's `SKILL.md` fails".
  - In `2026-11-24-gateway-prefix.md`'s History, add the line: "> **Overtaken:** dot segments
    resolve on `skills/get` and `resources/directory/read` too (GW-4, SKL-14, #46)."
  - `CHANGELOG.md` `[Unreleased]`, `### Changed`: "`skills/get` and `resources/directory/read`
    resolve `.` and `..` segments as `resources/read` does, on a direct connection as well as
    behind a gateway."

- [x] **Step 6: Commit** (wiki first, then here):
  `feat(gateway): resolve dot segments on skills/get and resources/directory/read`

---

### Task 2: `kubed.mcp.gateway.unprefixed` (GW-11)

**Files:**
- Modify: `kubed/mcp/gateway.py`:
  - add `unprefixed` beside `prefixed`;
  - add a private check that both call;
  - `_plain`'s step 2 calls `unprefixed`;
  - the module docstring names `unprefixed`.
- Test: `tests/test_gateway_addresses.py` (three new tests, one new `test_the_plain_address` row)
- Modify: `docs/superpowers/specs/gateway.md` (GW-11), `CHANGELOG.md`

**Interfaces:**
- Consumes: `_plain(uri: str, prefix: str | None) -> str` from Task 1.
- Produces:
  - `unprefixed(uri: str, prefix: str | None = None) -> str`, public, by design call 5.
  - `_valid(prefix: str) -> str`, private: it returns `prefix`, or raises
    `ValueError(f"{prefix[:64]!r} is not a valid prefix: {_INPUTS['Resource-Prefix'].rule}")`
    when `_PREFIX.fullmatch` fails. `prefixed` calls it in place of its inline check.
  - `_plain`'s step 2 becomes `uri = unprefixed(uri, prefix)`, then
    `if not uri.startswith(scheme): return uri`. A foreign or doubled prefix goes on as sent.

- [x] **Step 1: Write the failing tests** in `tests/test_gateway_addresses.py`, importing
  `prefixed` and `unprefixed` from `kubed.mcp.gateway`.

```python
@pytest.mark.parametrize(("uri", "prefix", "expected"), [
    ("kb+skill://lib/guide/SKILL.md", "kb+", "skill://lib/guide/SKILL.md"),
    ("kb+prompts://lib/ask.md", "kb+", "prompts://lib/ask.md"),
    ("kb+agents://lib/scout.md", "kb+", "agents://lib/scout.md"),
    ("a.b-c+skill://x", "a.b-c+", "skill://x"),
    ("xx+skill://lib/guide/SKILL.md", "kb+", "xx+skill://lib/guide/SKILL.md"),
    ("kb+skill://lib/guide/SKILL.md", None, "kb+skill://lib/guide/SKILL.md"),
    ("skill://lib/guide/SKILL.md", "kb+", "skill://lib/guide/SKILL.md"),
    ("kb+kb+skill://lib/guide/SKILL.md", "kb+", "kb+kb+skill://lib/guide/SKILL.md"),  # RF 1
    ("KB+skill://lib/guide/SKILL.md", "kb+", "KB+skill://lib/guide/SKILL.md"),        # RF 5
    ("kb+workspace://a", "kb+", "kb+workspace://a"),                                  # RF 5
    ("kb+skill://lib/a/../b%2Fc", "kb+", "skill://lib/a/../b%2Fc"),  # no dots, no %2F here
    ("", "kb+", ""),
])
def test_unprefixed(uri, prefix, expected):
    assert unprefixed(uri, prefix) == expected

def test_unprefixed_defaults_to_no_prefix():
    assert unprefixed("kb+skill://x") == "kb+skill://x"

@pytest.mark.parametrize("bad", ["", "kb", "1b+", "k" * 64 + "+", "kb +"])
def test_unprefixed_refuses_an_invalid_prefix(bad):
    with pytest.raises(ValueError) as refused:
        unprefixed("skill://x", bad)
    with pytest.raises(ValueError) as by_prefixed:
        prefixed("skill://x", bad)
    assert str(refused.value) == str(by_prefixed.value)

@pytest.mark.parametrize("address", ["skill://lib/guide/SKILL.md", "prompts://lib/ask.md", "agents://lib/scout.md"])
@pytest.mark.parametrize("prefix", ["kb+", "a.b-c+"])
def test_unprefixed_inverts_prefixed(address, prefix):
    assert unprefixed(prefixed(address, prefix), prefix) == address

# test_the_plain_address gains (Review Focus 1, through the middleware's path):
("kb+kb+skill://lib/guide/SKILL.md", "kb+", "kb+kb+skill://lib/guide/SKILL.md"),
```

- [x] **Step 2: Run them to see them fail**

  Run: `pytest tests/test_gateway_addresses.py -v`
  Expected: FAIL at collection with `ImportError: cannot import name 'unprefixed'`.

- [x] **Step 3: Implement** the Interfaces above. `unprefixed`'s docstring follows `prefixed`'s:
  what it returns, that None returns `uri` itself, that it is one address and not text, and that
  it resolves no dot segment.

- [x] **Step 4: Run** `pytest` and `ruff check .`. Expected: all pass, with
  `test_the_plain_address` and the `MISSES` rows unchanged from Task 1.

- [x] **Step 5: Spec and changelog**
  - GW-11 gains, after its `prefixed` sentence: "`kubed.mcp.gateway.unprefixed(uri, prefix=None)`
    is its inverse for one address: `uri` less `prefix` when it starts with `prefix` and a scheme
    the plugins serve, and `uri` unchanged otherwise or when `prefix` is None. It resolves no dot
    segment and refuses no `%2F`, which are GW-4's other steps, and GW-4 takes the request's
    prefix off with it." The last sentence becomes "A `prefix` GW-3 refuses raises `ValueError`
    in either."
  - `CHANGELOG.md` `[Unreleased]`, `### Added`: "`kubed.mcp.gateway.unprefixed(uri, prefix)`
    takes a gateway prefix off an address."

- [x] **Step 6: Commit** (wiki first, then here):
  `feat(gateway): add unprefixed, the inverse of prefixed`

---

## After the tasks

- The pull request takes `release:patch`, not minor (Dr K on #56). A minor from main would
  release 0.4.0, and 0.4.0 is Epic 5's line (`0.4.0-rc.1` is out from `issue-47`). In effect it
  is a fix: a dotted address now resolves as GW-4 says. The `### Changed` line still names the
  change on direct connections.
- mcp-kb#81 (PR #93) drops its G1, and its hint middleware (`NameTheFileToRead`) calls
  `unprefixed(uri, prefix())`. SKL-49 changes on the kb side when kb adopts this.
- selenium-flow needs nothing.
