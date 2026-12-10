# Library Hardening Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#202, #203 and #205, the resource-library stragglers
> under Epic 7 (#105), written 2026-12-10 on `issue-202` (cut from `issue-105`, main 3384025).
> It amends LOG-8, RES-8, RES-13, RES-24 and GW-13 and adds RES-26, GW-15 and GW-16.
> **Built** 2026-12-10 in #202, #203 and #205, on `issue-202` into `issue-105`, as written, with
> the controller's rulings below. What changed from it:
> - The suite went from 4081 passed (Found 10) to 4107 with this plan's 26 tests, and to 4114,
>   11 skipped, with `issue-105`'s merged in.
> - The repo has no generator `--check`, and `ruff format --check .` was not clean at baseline
>   (31 files this plan never touched); every file it touched is formatted.
> - Task 5's second test, sketched here, reads `{header}agent://{namespace}/scout.md` and finds
>   no `gateway target` warning.
> - `issue-105` (#209, `kubed.mcp.docs`) was merged in before Task 6; the CHANGELOG keeps both.

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://superpowers/subagent-driven-development/SKILL.md (recommended) or
> skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** A library hook's failure never logs a URL's password, a server knows that folder rows
and completions don't pass `on_read_resource`, a library or plugin address reads with its scheme
in any case, and a gateway target named like a plugin namespace is reported, not silently broken.

**Architecture:**
- **#202, the mask:** `kubed.mcp.resources` joins `MASKED_LOGGERS` (LOG-8), whole. That one
  logger holds every record the library layer writes, so a hook's failure, a waits hook's, a
  folder's and a library that cannot be built are masked on every path.
- **#202, the middleware:** documented, not changed. RES-26 says a folder read and a completion
  are answered from the collection hook and never reach `on_read_resource`, and names the two
  places a server scrubs or refuses them (its collection hook, or `on_request`). A test pins it.
- **#203:** GW-4's `_plain` reads a served scheme in any case and lowers it before the other
  steps. That code is the gateway prefix's (`gateway._served`, `gateway._plain`), so the fix sits
  there and covers the seam, nested reads and the extension methods at once.
- **#205:** detected and reported. A target that names a plugin namespace can't be served by any
  rule on names (Found 9), so GW-13's reading stays, and the plugin layer warns once per target
  on its first build under such a prefix. Full support is Question 1.

**Tech Stack:** Python >= 3.11 (the worktree's `.venv` is 3.11.18), FastMCP 4.2.8, pytest +
pytest-asyncio, `gateway_server.over_http`, `skill_server.request` / `read_directory`.

**Spec:** [logging](../specs/logging.md) LOG-8; [resources](../specs/resources.md) RES-8,
RES-12, RES-13, RES-24, new RES-26; [gateway](../specs/gateway.md) GW-4, GW-13, new GW-15 and
GW-16. Issues: #202, #203, #205.

## Design

### Found (probed 2026-12-10 on `issue-202` at 3384025, wiki `ad15bfe`)

1. **Where the library layer logs.** `_libraries.py:82` is `logging.getLogger("kubed.mcp.resources")`.
   It writes a hook's failure with `exc_info=True` in `Libraries.read` (`:630`, items,
   specials and waits hooks) and `Libraries.folder` (`:709`, collections, so indexes, directory
   reads and completions). It also writes `library %s cannot be built: %s: %s` with the
   exception's text and no traceback (`:493`). `logs.MASKED_LOGGERS` (`logs.py:45`) has three
   loggers and not this one, and `tests/test_logging.py:490` pins that tuple.
2. **The leak, reproduced.** A hook raising `RuntimeError("GET http://grid:hunter2@grid.example/x
   failed")` leaves the password in two records on `kubed.mcp.resources`, one for an item read and
   one for a directory read, over HTTP. FastMCP's own line carries only `Internal server error`,
   since the library layer raises it `from None`.
3. **What middleware sees** (probed with an `on_request` + `on_read_resource` middleware added
   before the library). `on_request` sees `resources/directory/read` and `completion/complete`.
   `on_read_resource` sees only `notes://shelf/_index.md`, because an index is a read. Folder
   rows and completion values both come from `Libraries.folder`.
4. **Callers already cope with #202.** selenium-flow's `mcp/clients.py` `Refused.on_request`
   refuses `LISTING = ("resources/directory/read", "completion/complete")` and is added before
   the first library, and `FlowLibrary.flows` scrubs its rows in the hook
   (`mcp/libraries.py:88`). Hotline's `scoped()` (`kubed/hotline/mcp/library.py`) checks the
   caller's selection inside each hook, "a folder read and a completion run no
   `HotlineVisibility`". Both wrap every hook in an `_answered`/`answered` that logs a redacted
   traceback itself and raises a bare `HookFailed`.
5. **#203, reproduced.** Over HTTP, a raw `resources/read` of `NOTES://fixed` reads, but
   `NOTES://shelf/a` and `Notes://shelf/a` answer `-32603`. `LibraryProvider._get_resource_template`
   finds the node through `_node`, which lowers the scheme. FastMCP 4.2.8's `read_resource` then
   runs `params = template.matches(uri); assert params is not None` on the address as sent, and
   the assert fails. The `read_resource` tool fails the same way (`AssertionError`). Completion
   and `resources/directory/read` in upper case already work (`_Complete` uses `_lowered`, and
   `_node` and `queried` lower the scheme).
6. **#203's place.** `gateway._served` (`gateway.py:224`) matches the served schemes
   case-sensitively, so `kb+NOTES://shelf/a` keeps its prefix. `_plain` is GW-4's one function,
   called through `_taken` by the seam (`_seam.py:99`) and by `_TakeThePrefix` for nested reads
   and `skills/get`, `rules/get` and `resources/directory/read`. Lowering the scheme there reaches
   every entry point, and `_taken` already answers and misses with the address as sent.
7. **#205, reproduced.** With a plugin under the namespace `kb` and the header `kb+`, a read of
   `skill://kb/kb/guide/SKILL.md`, `skill://kb/guide/SKILL.md` or `kb+skill://kb/guide/SKILL.md`
   misses. There are three causes:
   - **The server takes the prefix off twice.** The seam takes it, then
     `_TakeThePrefix.on_read_resource` sees `skill://kb/guide/SKILL.md` and takes `skill://kb/`
     again. With that middleware passed through, `skill://kb/kb/guide/SKILL.md` reads (probed).
   - **The writer leaves the namespace plain.** Its `(?!kb/)` lookahead (`gateway.py:79`) takes
     a plain `skill://kb/…` for one already written.
   - **The gateway takes it off too (assumed).** agentgateway takes the target off a relayed read
     before forwarding it (memory: a bare URI is refused, a `<target>+` one routed). A relayed
     plain `skill://kb/x` would then be taken off a second time. This is not verified in the
     pod; see Question 1.
8. **Only `skill://` is affected.** `prompt://`, `agent://`, `rule://` and library schemes are
   written `kb+<scheme>://`, which never reads as plain text. Under the shadowed `kb+`,
   `kb+agent://kb/scout.md` reads.
9. **No rule on names decides #205.** Hotline's instructions say "Full guide:
   `skill://hotline/hotline/SKILL.md`" (`kubed/hotline/mcp/instructions.py:63`), and Hotline's
   target would be `hotline`. That text has two readings:
   - as the target's form: the namespace `hotline` and the file `SKILL.md`;
   - as a plain address: the namespace `hotline` and its skill `hotline`.

   Both readings name a namespace, so the issue's "kubed-mcp knows its own plugin library names"
   rule cannot choose. Only the served set can, and not always: `skill://kb/kb/_index.md` is
   both the namespace `kb`'s index, written for the target, and the plain index of a skill
   folder `kb`. The writer is also idempotent (GW-13), and several paths rely on that:
   `read_resource` results that `_WriteThePrefix` writes again, `resource_link`, and GW-7's
   arguments. A writer that always wrote `skill://kb/…` would break all of them.
10. **Baseline:** `STORE_TEST_REDIS_URL=redis://redis.data:6379/15 .venv/bin/python -m pytest -q
    -p no:cacheprovider` is **4081 passed, 11 skipped**, 3 warnings, in about 236 s.

### Decided

- **#202, the log.** Mask the whole of `kubed.mcp.resources`, with no `only` predicate. The
  traceback stays, at ERROR, as RES-8, RES-18 and RES-24 promise. None of its lines names a
  library address with an `@` of its own, unlike FastMCP's component keys. `_userinfo_masked`
  also masks `token`, `username` and `*password` query values. That covers the `cannot be built`
  line, a waits hook and a folder's hook through one filter. The issue's alternative, the type
  and a masked message with the traceback at DEBUG, is Question 3.
- **#202, the middleware.** RES-26 documents it, and so do `Library`'s docstring and the
  docstrings of `Libraries.folder` and `Libraries.complete`. There is no `rows_for` hook
  (Question 2). One test pins both halves: `on_request` added before the first library sees and
  can refuse both methods, and `on_read_resource` sees neither.
- **#203.** Every served scheme, the plugins' and the libraries', is read in any case at GW-4
  and lowered first (GW-15). The prefix and a `skill://` target are compared as sent
  (Question 5). The answer and a miss name the address as sent, as GW-4 already does.
- **#205.** GW-13's reading stands: under `kb+`, `skill://kb/…` is the target's. A server whose
  plugin namespace's first segment is the target logs one warning per target for its life, on
  `kubed.mcp.plugins`, at its first build under that prefix (GW-16). The fix stays in the plugin
  layer's build (`Plugins._make`), not the gateway's text code. Full support would cross into
  `gateway._write`, `_writer`, `_take`, `_taken`, the seam and `prefixed()`; see Question 1.

### Not in scope

- #204 (long polls outside libraries) is its own plan.
- Completion of a prefixed reference in upper case (`kb+NOTES://…/{id}`). `_Complete` lowers an
  unprefixed one already, and nothing writes the other.
- Any caller change. Callers to look at after release:
  - **selenium-flow, `mcp/libraries.py` `_answered` and `HookFailed`:** keep both. kubed-mcp now
    masks URL userinfo, but selenium-flow's `nameless` hides sub-session names and its
    status-to-`NotFound` mapping is its own. Only the comment "kubed-mcp logs a hook's exception
    with its traceback, chain included" loses its sting.
  - **Hotline, `kubed/hotline/mcp/library.py` `answered`, `HookFailed` and `redact`:** keep them.
    `redact` also takes out config secrets (`secrets_of`), which kubed-mcp never sees.
  - **Hotline, `visibility.py:118` (`scheme.lower() == A2A_SCHEME`):** once GW-15 ships, a
    client's read reaches component middleware with its scheme already lowered at the seam, so
    the `.lower()` may become redundant for client reads. Keep it, since nested reads depend on
    where the middleware sits relative to `_TakeThePrefix`.
  - **Hotline's route:** its target must not be `hotline` while Question 1 stands as
    recommended. `hl+` works (#205's own note), and GW-16 now says so in the log.
  - **selenium-flow's `Refused` (`LISTING`, `_of_skill`) and `FlowLibrary`'s row scrub:** these
    are RES-26's two documented patterns. No change.

## Global Constraints

- Neutral examples only: `notes://`, the namespace `kb`, the target `kb`. No caller concept
  (tenant, member, A2A, Grid) appears in code, tests or specs. No first names. Write
  "hunter2", never a real secret.
- No public name changes. `MASKED_LOGGERS` and `_served` are not exported (`logs.__all__` is
  `LoggingSettings` and `Logs`), and nothing is added to `kubed.mcp`'s public surface.
- The log line GW-16 writes, exactly:
  `gateway target '<target>' is also a plugin namespace: its skill://<target>/ addresses cannot
  be told from the gateway's form, so serve this server under another target`.
- Masked userinfo is written `***@`, as LOG-8 and CFG-19 write it. A record with nothing to mask
  is left as it was, its `exc_info` kept.
- Tests go through the real entry points: an MCP client over the HTTP app (`over_http`), raw
  requests through `skill_server.request` where FastMCP's `Client` would lowercase the scheme.
  The only exception is the `cannot be built` line, which needs an entry-point library to reach,
  so its test drives the installed filter.
- Redis: `STORE_TEST_REDIS_URL=redis://redis.data:6379/15` for the suite. Never flush it.
- Commits are signed (`git commit -S`) and staged by exact path: never `-a`, `-A`, `.` or a
  stash. Spec edits go to the wiki branch `issue-202` in `docs/` first, then the pointer here.
  Nothing is pushed: pushing is the controller's.
- `ruff check .` and `ruff format --check .` stay clean.

## Review Focus

- **A waits hook that fails, and a library that cannot be built,** log on the same masked
  logger as an item's hook. Task 2 pins the waits path over HTTP and the build line through
  the installed filter.
- **A miss under an upper-case scheme** names the address as sent, `'NOTES://shelf/missing'`,
  never the lowered one. It is `-32603` today. Pinned in Task 4.
- **A query on an upper-case library address** is still RES-25's miss, named as sent, and
  `?wait=` on one still waits. Pinned in Task 4.
- **The prefix compared as sent:** `kb+NOTES://shelf/a` reads under `kb+`, and
  `KB+notes://shelf/a` stays another prefix's miss. Pinned in Task 4.
- **A nested namespace whose first segment is the target** (`kb/inner` under `kb+`) is warned
  of. A namespace that only starts with the target's letters (`kbx`) is not, and neither is a
  target that only starts with the namespace's (`kbx+` over `kb`). Pinned in Task 5.

---

## File structure

| File | Change |
| --- | --- |
| `kubed/mcp/logs.py` | `MASKED_LOGGERS` gains `kubed.mcp.resources`; its comment names the library layer |
| `kubed/mcp/resources.py` | `Library`'s docstring: RES-26 |
| `kubed/mcp/_libraries.py` | `Libraries.folder` and `Libraries.complete` docstrings: RES-26 |
| `kubed/mcp/gateway.py` | `_served` matches a served scheme in any case; `_plain` lowers it first (GW-15) |
| `kubed/mcp/plugins.py` | `Plugins._shadowed`, `Plugins._warn_if_shadowed`, called from `_make` (GW-16) |
| `tests/test_library_hardening.py` | new: #202's and #203's tests over HTTP |
| `tests/test_logging.py` | the `MASKED_LOGGERS` tuple test; the library layer's whole-logger mask |
| `tests/test_gateway_addresses.py` | `SKILL://` in any case; the shadowed target's warning |
| `docs/superpowers/specs/logging.md`, `resources.md`, `gateway.md` | Task 1 *(proposed)*, Task 6 built |
| `docs/superpowers/plans/README.md`, this plan, `CHANGELOG.md` | Task 6 |

The test library `tests/test_library_hardening.py` shares (Task 2 writes `Leaky`, Task 3 writes
`Shelf`):

```python
SECRET = "hunter2"
LEAK = f"GET http://grid:{SECRET}@grid.example/x?token={SECRET} failed"


class Leaky(Library):
    """Every hook fails with a URL that carries a password."""

    scheme = "notes"

    @collection("shelf")
    def shelf(self, caller): ...                     # raise RuntimeError(LEAK)

    @item("shelf/{note_id}")
    def note(self, caller, note_id): ...             # raise RuntimeError(LEAK)

    @special("shelf/_next")
    def next(self, caller): ...                      # raise RuntimeError(LEAK)

    @item("slow/{note_id}", waits="settled")
    def slow(self, caller, note_id): ...             # "never read"

    async def settled(self, caller, note_id): ...    # raise RuntimeError(LEAK)


class Shelf(Library):
    """One shelf, counted: ``listed`` is how often the collection hook ran."""

    scheme = "notes"

    def __init__(self) -> None:
        self.listed = 0

    @collection("shelf")
    def shelf(self, caller): ...                     # listed += 1; [Entry("shelf/a", "a", "first")]

    @item("shelf/{note_id}")
    def note(self, caller, note_id): ...             # None for "missing", else f"note {note_id}"

    @item("waiting/{note_id}", waits="settled")
    def waiting(self, caller, note_id): ...          # f"waited {note_id}"

    def settled(self, caller, note_id): ...          # None: never in a waiting state

    @item("fixed")
    def fixed(self, caller): ...                     # "fixed"


def _text(record: logging.LogRecord) -> str:
    """Everything a handler could write for ``record``: its message and its traceback."""
    rendered = (
        logging.Formatter().formatException(record.exc_info) if record.exc_info else ""
    )
    return record.getMessage() + (record.exc_text or "") + rendered
```

---

### Task 1: The spec rows, *(proposed)*, on wiki `issue-202`

**Files:**
- Modify (in `docs/`, branch `issue-202`): `superpowers/specs/logging.md`,
  `superpowers/specs/resources.md`, `superpowers/specs/gateway.md`
- Modify: the `docs` pointer

- [ ] **Step 1: LOG-8.** After the sentence naming `kubed.mcp.plugins`, add:
  "*(proposed)* So is `kubed.mcp.resources`, every record on it: the library layer writes there a
  hook's failure with its traceback (RES-8, RES-18, RES-24) and a library that cannot be built
  with its exception's text, and either can quote a URL the hook reached." Change "On the last
  two" to "On `fastmcp.server.providers.aggregate` and `kubed.mcp.plugins`".
- [ ] **Step 2: RES-8 and RES-24.** In RES-8's last bullet and RES-24's last sentence, after "is
  logged at error" (with its traceback), add "*(proposed)* masked as LOG-8 says".
- [ ] **Step 3: RES-26,** a new row after RES-12, under *Delivery*:

  > **RES-26.** *(proposed)* A folder's rows (`resources/directory/read`) and a completion's values
  > (`completion/complete`, RES-12) are answered from the collection hook's listing for the
  > caller. Neither is a `resources/read`, so a server's `on_read_resource` middleware never sees
  > them. A folder's `_index.md` and `_index.json` are reads, and it does see them. A server that
  > scrubs or refuses what a read returns therefore does one of two things. It does the same in
  > `on_request` for those two methods, added before the first library so that it sees completion
  > (RES-12). Or the library scrubs its rows in its collection hook, which every one of the three
  > runs.

- [ ] **Step 4: GW-15,** a new row after GW-14, under *Incoming addresses*:

  > **GW-15.** *(proposed)* GW-4 reads the scheme of an address in any case, as RFC 3986 reads a
  > scheme. Before its steps, a served scheme spelled in any case (`NOTES://x`, `Skill://x`) is
  > written in lowercase, after the request's prefix when it has one (`kb+NOTES://x`). The prefix
  > and a `skill://` target are compared as sent: under `kb+`, `KB+notes://x` is another prefix's
  > address, and `skill://KB/x` is the namespace `KB`'s. So a fixed address, a templated one, an
  > index and a folder read alike in any case, through `resources/read`, the `read_resource` tool,
  > `skills/get`, `rules/get` and `resources/directory/read`. The answer, and a miss, name the
  > address as sent.

  RES-13's *incoming* bullet gains "*(proposed)* in any case of its scheme (GW-15)".
- [ ] **Step 5: GW-16,** a new row after GW-13, and GW-13's second bullet ends "*(proposed)* GW-16
  says what a server that does is told":

  > **GW-16.** *(proposed)* A target that is the first segment of one of the server's plugin
  > namespaces, such as `kb+` on a server with the namespace `kb` or `kb/inner`, cannot be served.
  > `skill://kb/kb/x` is both the namespace's `kb/x`, written for the target, and the plain address
  > of its `kb/kb/x`, and nothing in the text tells them apart. GW-13's reading holds: the address
  > is the target's. The first time the server builds its plugins for such a prefix (GW-6), it
  > logs one warning on `kubed.mcp.plugins`, once per target for the server's life:
  > `gateway target '<target>' is also a plugin namespace: its skill://<target>/ addresses cannot
  > be told from the gateway's form, so serve this server under another target`. The other schemes
  > are unaffected, since `kb+prompt://kb/x` has one reading.

- [ ] **Step 6: Commit** the wiki, then the pointer:

```bash
git -C docs add superpowers/specs/logging.md superpowers/specs/resources.md \
  superpowers/specs/gateway.md
git -C docs commit -S -m "spec: library hardening rows, proposed (#202, #203, #205)"
git add docs
git commit -S -m "spec: library hardening rows, proposed (#202, #203, #205)"
```

### Task 2: A hook's failure is logged masked (#202)

**Files:**
- Modify: `kubed/mcp/logs.py:40-49` (`MASKED_LOGGERS` and its comment)
- Test: `tests/test_library_hardening.py` (create), `tests/test_logging.py:490-505`

**Interfaces:**
- Produces: `MASKED_LOGGERS == ("fastmcp.server.server", "fastmcp.server.providers.aggregate",
  "kubed.mcp.plugins", "kubed.mcp.resources")`, with no `_MASKED_ONLY` entry for the last one.

- [ ] **Step 1: Write the failing tests**

```python
@pytest.mark.parametrize(
    "how", ["item", "special", "wait", "index", "directory", "completion", "tool"]
)
async def test_no_record_of_a_failed_hook_holds_the_password(caplog, how):
    caplog.set_level(logging.DEBUG)
    async with over_http(served(Leaky())) as client:
        await failed(client, how)   # each path fails: MCPError, or an is_error tool result
    ours = [
        r for r in caplog.records
        if r.name == "kubed.mcp.resources" and r.levelno == logging.ERROR
    ]
    assert ours, "the hook's failure is logged on the library layer's logger"
    assert "***@grid.example" in _text(ours[0])          # masked, not dropped
    for record in caplog.records:
        if record.name.startswith("fastmcp.client"):     # the test's own client
            continue
        assert SECRET not in _text(record), record.name
```

`failed(client, how)` reads `notes://shelf/a`, `notes://shelf/_next`,
`notes://slow/a?wait=1s` or `notes://shelf/_index.md` (`pytest.raises(MCPError)`), or it
sends `read_directory(client, uri="notes://shelf")` or
`complete(client, "notes://shelf/{note_id}", "note_id")` (copy `complete` from
`tests/test_library_delivery.py:277`), each under `pytest.raises(MCPError)`. For `"tool"` it
calls `read_resource` with `raise_on_error=False` and asserts `result.is_error`.

In `tests/test_logging.py`, the tuple in `test_the_mask_is_on_from_import_and_added_once` gains
`"kubed.mcp.resources"`, and a new test is added:

```python
def test_the_library_layer_masks_every_record() -> None:
    record = logging.LogRecord(
        "kubed.mcp.resources", logging.ERROR, __file__, 1,
        "library %s cannot be built: %s: %s",
        ("x.Notes", "RuntimeError", "redis://:hunter2@redis.example:6379/0"), None,
    )
    assert _installed_mask("kubed.mcp.resources").filter(record)
    assert "hunter2" not in record.getMessage()
    assert "redis://***@redis.example:6379/0" in record.getMessage()
    failed = _record_raising("test://u:hunter2@h")
    failed.name = "kubed.mcp.resources"
    assert _installed_mask("kubed.mcp.resources").filter(failed)
    assert "hunter2" not in failed.exc_text
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/test_library_hardening.py tests/test_logging.py -q -p no:cacheprovider`
Expected: FAIL. The HTTP test finds `hunter2` on `kubed.mcp.resources` (Found 2). The
`_installed_mask` unpack finds no filter, and the tuple test sees three loggers.

- [ ] **Step 3: Implement.** Append `"kubed.mcp.resources"` to `MASKED_LOGGERS`. Do not add it to
  `_MASKED_ONLY`, so every record on it is masked. Add one line to the comment above the tuple:
  the library layer writes a hook's failure there, whose traceback can quote a URL the hook
  reached.

- [ ] **Step 4: Run them to verify they pass**, then `tests/test_library_gaps.py`,
  `tests/test_resource_wait.py` and `tests/test_library_folders.py`. Their failing-hook tests
  read `exc_info` or traceback text and must still pass: masking clears `exc_info` only when it
  changed something.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/logs.py tests/test_library_hardening.py tests/test_logging.py
git commit -S -m "fix(logs): a library hook's failure is logged masked (#202)"
```

### Task 3: Folder rows and completions are the hook's, not `on_read_resource`'s (#202)

**Files:**
- Modify: `kubed/mcp/resources.py:348-352` (`Library` docstring),
  `kubed/mcp/_libraries.py` (`Libraries.folder` and `Libraries.complete` docstrings)
- Test: `tests/test_library_hardening.py`

**Interfaces:**
- Consumes: `Shelf` (above).
- Produces: no code, only docstrings that say RES-26.

- [ ] **Step 1: Write the test**

```python
class Gate(Middleware):
    """Refuses every folder read and completion, as a server that refuses reads must."""

    def __init__(self) -> None:
        self.reads: list[str] = []

    async def on_read_resource(self, context, call_next):
        self.reads.append(str(context.message.uri))
        return await call_next(context)

    async def on_request(self, context, call_next):
        if context.method in ("resources/directory/read", "completion/complete"):
            raise MCPError(code=INVALID_PARAMS, message="refused")
        return await call_next(context)


async def test_folders_and_completions_reach_on_request_and_never_on_read_resource():
    shelf, gate = Shelf(), Gate()
    mcp = QuickMCP("t")
    mcp.server.add_middleware(gate)          # before the first library (RES-12)
    mcp.add_library(shelf)
    async with over_http(mcp) as client:
        with pytest.raises(MCPError, match="refused"):
            await read_directory(client, uri="notes://shelf")
        with pytest.raises(MCPError, match="refused"):
            await complete(client, "notes://shelf/{note_id}", "note_id")
        await client.read_resource("notes://shelf/_index.md")
    assert shelf.listed == 1                 # the refusals ran no hook; the index did
    assert gate.reads == ["notes://shelf/_index.md"]
```

- [ ] **Step 2: Prove it bites.** It passes as written, because it pins what RES-26 now says.
  Move `mcp.server.add_middleware(gate)` below `mcp.add_library(shelf)` and run it. It must
  fail on the completion's `match="refused"`, because `_Complete` answers first. Then put the
  line back.

Run: `.venv/bin/python -m pytest tests/test_library_hardening.py -k on_request -q -p no:cacheprovider`

- [ ] **Step 3: Docstrings.** `Library` gains a paragraph. A collection hook's entries are a
  folder's rows (`resources/directory/read`) and its template's completions, and neither passes
  `on_read_resource`. A library that must scrub or refuse them does it in the hook, or the
  server does it in `on_request` (RES-26). `Libraries.folder` and `Libraries.complete` each get
  one sentence saying their answer never passes `on_read_resource` (RES-26).

- [ ] **Step 4: Run** the test and `ruff check kubed/mcp/resources.py kubed/mcp/_libraries.py`.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/resources.py kubed/mcp/_libraries.py tests/test_library_hardening.py
git commit -S -m "docs(resources): folder rows and completions never pass on_read_resource (#202)"
```

### Task 4: A served scheme reads in any case (#203)

**Files:**
- Modify: `kubed/mcp/gateway.py:223-266` (`_served`, `_plain`, and `_plain`'s docstring)
- Test: `tests/test_library_hardening.py`, `tests/test_gateway_addresses.py`

**Interfaces:**
- Consumes: `Shelf` (above); `kit(tmp_path)` from `tests/gateway_server.py` (namespace `lib`).
- Produces: `_served(schemes)` matches `(<prefix>+)?<scheme>://` with `<scheme>` in any case,
  group 1 being the scheme as sent. `_plain(uri, prefix, schemes) -> str` returns the address
  with that scheme lowered and then GW-4's steps applied. An address of any other scheme is
  returned as sent, as before.

- [ ] **Step 1: Write the failing tests** (`tests/test_library_hardening.py`)

```python
@pytest.mark.parametrize(
    "sent, text",
    [
        ("NOTES://shelf/a", "note a"),
        ("Notes://shelf/a", "note a"),
        ("NOTES://fixed", "fixed"),
        ("NOTES://shelf/_index.md", "notes://shelf/a: first"),
        ("NOTES://waiting/a?wait=1s", "waited a"),
    ],
)
async def test_a_raw_read_takes_a_library_scheme_in_any_case(sent, text):
    async with over_http(served(Shelf())) as client:
        got = await request(client, "resources/read", uri=sent)
    (content,) = got["contents"]
    assert text in content["text"]
    assert content["uri"] == sent


async def test_the_read_resource_tool_takes_a_scheme_in_any_case():
    async with over_http(served(Shelf())) as client:
        result = await client.call_tool("read_resource", {"uri": "NOTES://shelf/a"})
    assert result.content[0].text == "note a"


async def test_a_prefixed_address_reads_with_its_scheme_in_any_case():
    async with over_http(served(Shelf()), header="kb+") as client:
        got = await request(client, "resources/read", uri="kb+NOTES://shelf/a")
    assert got["contents"][0]["text"] == "note a"
    assert got["contents"][0]["uri"] == "kb+NOTES://shelf/a"


@pytest.mark.parametrize(
    "header, sent, message",
    [
        (None, "NOTES://shelf/missing", "Resource not found: 'NOTES://shelf/missing'"),
        (None, "NOTES://shelf/a?x=1",
         "Resource not found: 'NOTES://shelf/a?x=1': a library address takes no query"),
        ("kb+", "KB+notes://shelf/a", "KB+notes://shelf/a"),   # another prefix: as sent
    ],
)
async def test_a_miss_names_the_address_as_sent(header, sent, message):
    async with over_http(served(Shelf()), header=header) as client:
        with pytest.raises(MCPError) as caught:
            await request(client, "resources/read", uri=sent)
    assert message in str(caught.value)
    assert "Internal server error" not in str(caught.value)
```

`tests/test_gateway_addresses.py`:

```python
async def test_a_skill_address_reads_with_its_scheme_in_any_case(tmp_path):
    async with over_http(kit(tmp_path)) as client:
        got = await request(client, "resources/read", uri="SKILL://lib/guide/SKILL.md")
    assert got["contents"][0]["text"].startswith("---\nname: guide")
    assert got["contents"][0]["uri"] == "SKILL://lib/guide/SKILL.md"
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/test_library_hardening.py tests/test_gateway_addresses.py -k "any_case or as_sent" -q -p no:cacheprovider`
Expected: FAIL. Templated reads and the miss answer `Internal server error` (Found 5), the tool
answers `AssertionError`, `kb+NOTES://` and `SKILL://` miss, and `NOTES://fixed` and the index
may already pass.

- [ ] **Step 3: Implement.** In `_served`, make only the scheme alternation case-insensitive,
  `(?i:(<alts>))`, and leave the prefix part as it is. In `_plain`, after the match and before
  the `%2F` check, rebuild `uri` with `served[1].lower()` in place of the scheme as sent. Take
  `scheme` from the lowered name. The rest of `_plain` and `_taken` stay: `_taken` sees
  `passed != sent` and already names the answer and a miss as sent. The docstring gains GW-15's
  sentence.

- [ ] **Step 4: Run them to verify they pass**, then `tests/test_gateway_addresses.py`,
  `tests/test_library_gateway.py`, `tests/test_seam.py` and `tests/test_resource_tools.py`
  whole.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/gateway.py tests/test_library_hardening.py tests/test_gateway_addresses.py
git commit -S -m "fix(gateway): a served scheme reads in any case (#203)"
```

### Task 5: A target named like a plugin namespace is reported (#205)

**Files:**
- Modify: `kubed/mcp/plugins.py` (`Plugins.__init__`, new `Plugins._warn_if_shadowed`, a call at
  the top of `Plugins._make`)
- Test: `tests/test_gateway_addresses.py`

**Interfaces:**
- Produces: `Plugins._shadowed: set[str]`, the targets already warned of.
  `Plugins._warn_if_shadowed(self, prefix: str, state: _State) -> None` takes the target as
  `prefix[:-1]`. It compares that with `p.namespace.partition("/")[0]` for each plugin
  `s.plugin` in `state.current`, all of them, not only the view's. It warns once per target on
  the module's `log` (`kubed.mcp.plugins`). It is synchronous, so its check and add are atomic
  on the loop.

- [ ] **Step 1: Write the failing tests**

```python
WARNED = (
    "gateway target 'kb' is also a plugin namespace: its skill://kb/ addresses cannot be "
    "told from the gateway's form, so serve this server under another target"
)


@pytest.mark.parametrize("namespace", ["kb", "kb/inner"])
async def test_a_target_named_like_a_namespace_is_warned_of_once(tmp_path, caplog, namespace):
    mcp = QuickMCP("t", config={})
    mcp.add_plugin(write(tmp_path / "kit", KIT_TREE), namespace=namespace)
    caplog.set_level(logging.WARNING, logger="kubed.mcp.plugins")
    for _ in range(2):                                   # two connections, one warning
        async with over_http(mcp, header="kb+") as client:
            agent = await client.read_resource(f"kb+agent://{namespace}/scout.md")
            assert "scout" in agent[0].text              # other schemes still read
    warned = [
        r.getMessage() for r in caplog.records
        if r.name == "kubed.mcp.plugins" and r.levelno == logging.WARNING
    ]
    assert warned == [WARNED]


@pytest.mark.parametrize(
    "namespace, header", [("lib", "kb+"), ("kbx", "kb+"), ("kb", "kbx+"), ("kb", None)]
)
async def test_no_warning_when_no_namespace_is_the_target(tmp_path, caplog, namespace, header):
    # Same server shape; read f"{header or ''}agent://{namespace}/scout.md".
    # assert no WARNING on kubed.mcp.plugins contains "gateway target"
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/test_gateway_addresses.py -k "namespace_is" -q -p no:cacheprovider`
Expected: the first test FAILs (`warned == []`); the second passes, and stays green after.

- [ ] **Step 3: Implement** `_warn_if_shadowed` and call it first in `_make` when
  `self._prefix_of(key)` is not None. Initialise `_shadowed` in `__init__`. The message is the
  Global Constraints' line with `<target>` filled in, passed as `%s` arguments.

- [ ] **Step 4: Run them to verify they pass**, then `tests/test_gateway*.py` and
  `tests/test_plugins.py`.

- [ ] **Step 5: Commit**

```bash
git add kubed/mcp/plugins.py tests/test_gateway_addresses.py
git commit -S -m "feat(plugins): warn of a gateway target named like a plugin namespace (#205)"
```

### Task 6: The rows are built; the changelog

**Files:**
- Modify (in `docs/`, branch `issue-202`): `superpowers/specs/logging.md`, `resources.md`,
  `gateway.md`, `superpowers/plans/README.md`, this plan
- Modify: `CHANGELOG.md`, the `docs` pointer

- [ ] **Step 1: Spec.** Take every *(proposed)* marker this plan added off LOG-8, RES-8, RES-13,
  RES-24, RES-26, GW-13, GW-15 and GW-16. Write in any ruling the controller gave below that
  changes a row's words. In LOG-8, "On three loggers" becomes "On four loggers", and the
  library layer's sentence joins the list.
- [ ] **Step 2: History.** This plan's header says it was built in #202, #203 and #205 into
  `issue-105`, with what changed from it. `plans/README.md` gets a line under 2026-12-10:
  `[Library Hardening Implementation Plan](2026-12-10-library-hardening.md): plan, built in
  #202, #203 and #205 (into issue-105); LOG-8, RES-26, GW-15, GW-16; not released yet.`
- [ ] **Step 3: Changelog,** `[Unreleased]`, under `### Added` and `### Fixed` in that order:

```markdown
### Added

- A server warns when its gateway target names one of its plugin namespaces, whose `skill://` addresses can't be read behind it.

### Fixed

- A library hook's failure is logged with URL userinfo and secret query values masked.
- A library or plugin address reads with its scheme in any case (`NOTES://…`), where a templated one was an internal error.
```

- [ ] **Step 4: Verify.** Run the whole suite,
  `STORE_TEST_REDIS_URL=redis://redis.data:6379/15 .venv/bin/python -m pytest -q -p
  no:cacheprovider`. It must pass with the baseline plus this plan's tests. `.venv/bin/ruff
  check .` and `.venv/bin/ruff format --check .` must be clean.
  `grep -n "(proposed)" docs/superpowers/specs/{logging,resources,gateway}.md` must find none
  of this plan's rows.
- [ ] **Step 5: Commit**, the wiki first, then the pointer and the changelog:

```bash
git -C docs add superpowers/specs/logging.md superpowers/specs/resources.md \
  superpowers/specs/gateway.md superpowers/plans/README.md \
  superpowers/plans/2026-12-10-library-hardening.md
git -C docs commit -S -m "spec: library hardening, built (#202, #203, #205)"
git add docs CHANGELOG.md
git commit -S -m "spec: library hardening, built (#202, #203, #205)"
```

## Batches

One implementer at a time, one commit per task, in order:

1. **Tasks 1 to 3** (#202 and the proposed rows): the mask and the middleware pin. Task 1 comes
   first so every later task argues from a row.
2. **Tasks 4 to 6** (#203, #205, built): the gateway's scheme fold, the plugin layer's warning,
   then the rows built and the changelog. Task 6 runs the whole suite.

## Self-review

- **Coverage.**
  - #202 point 1: Task 2.
  - #202 point 2: Task 3. It is documented, and Question 2 covers the hook.
  - #203 through a raw request and the `read_resource` tool: Task 4.
  - #205: Task 5. The decision diverges from the issue's proposed fix (Question 1).
- **Every RED fails for the property.** Each test was checked against a probe:
  - Task 2: password in the record (Found 2).
  - Task 3: the sabotage run (Step 2).
  - Task 4: `-32603`, `AssertionError` and misses (Found 5).
  - Task 5: no warning today.
- **Names.** `_served`, `_plain`, `_taken`, `MASKED_LOGGERS`, `_MASKED_ONLY`, `_make`,
  `_prefix_of` and `_State` are the code's names at 3384025.

## Questions for the controller

1. **#205: report the shadowed target, or serve it?** The issue proposes telling
   `skill://<target>/<library>/…` from `skill://<library>/…` by the plugin library names.
   - **Why that fails:** for Hotline's own `skill://hotline/hotline/SKILL.md`, both readings
     name a namespace (Found 9), so a name rule cannot choose.
   - **What serving it would take:**
     - (a) The seam's read is taken once: `_TakeThePrefix` skips the address the seam already
       took. This alone makes `skill://kb/kb/x` read for a direct client and the
       `read_resource` tool.
     - (b) A relayed read arrives already taken off (if agentgateway does that, Found 7). So,
       under a shadowed target, a client's read is asked as sent first and taken off second,
       and a nested read the other way round.
     - (c) The writer decides by the request's served set, not names. That needs
       `_write`/`_writer` to take a lookup and to find each address's full extent in free
       text. It also needs the build (PLUG-56), `_WriteThePrefix`, DLV-6/DLV-11 and `prefixed()`
       (GW-11) to pass it on.
     - (d) Even then, `skill://kb/kb/_index.md` stays ambiguous.
   - That is most of `gateway.py` and part of `plugins.py`, for one caller that has a one-word
     workaround (`hl+`).
   - **Recommendation:** report it (Task 5, GW-16) and keep GW-13's rule. If Dr K wants it
     served, first confirm in the pod that agentgateway 1.8 forwards a multiplexed
     `resources/read` with the target taken off. Then re-plan (a) to (c) as their own issue.
2. **#202: a `Library.rows_for(caller, rows)` hook, or document it?**
   - **Recommendation:** document it (RES-26, Task 3).
   - Both callers already refuse in `on_request` or scrub in the hook (Found 4). A hook would
     move that code rather than remove it, and it would add a public name, which is a contract.
   - If a third pattern appears, a hook is easy to add then.
3. **#202: keep the traceback at ERROR, masked, or log the type and a masked message at ERROR
   with the traceback at DEBUG** (the issue's alternative)?
   - **Recommendation:** keep it, masked. RES-8, RES-18 and RES-24 promise the traceback at
     error, an operator needs it, and LOG-8's filter is the house mechanism for this.
4. **#203: every served scheme, or library schemes only?**
   - **Recommendation:** every served scheme. It is one rule in GW-4's one function, and RFC 3986
     makes no exception.
   - The visible difference is that `SKILL://lib/x/SKILL.md` reads, where today it is a plain
     miss. That gets a line in the changelog (Task 6).
5. **#203: fold the prefix and the target too?**
   - **Recommendation:** no; compare them as sent (GW-15).
   - The gateway writes them, a route matches its target as given, and a valid prefix may hold
     capitals (GW-3). Folding `KB+` would read an address meant for another target.

## Controller rulings (2026-12-10)

Ruled overnight by the controller under Dr K's approved night plan. All five questions are taken as recommended:
1. **#205: report, don't serve.** A shadowed target gets one warning per target (GW-16), and GW-13 stands. Hotline's route target is `hl`. This differs from #205's proposed fix, so it goes to Dr K in the morning.
2. **#202:** document RES-26. No `Library.rows_for` hook.
3. **#202:** the traceback stays at ERROR, masked.
4. **#203:** fold every served scheme to lowercase.
5. **#203:** don't fold the prefix or the target.

Execution: batch 1 is Tasks 1–3 and batch 2 is Tasks 4–6, one implementer at a time, one commit per task. Then an Opus final review, a fix wave, a PR into `issue-105`, and a merge when CI is green.
