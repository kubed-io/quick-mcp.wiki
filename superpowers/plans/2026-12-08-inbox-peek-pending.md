# Inbox.peek and Inbox.pending Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#181, written 2026-12-08, sub-issue 5 of Epic 11 (#176).
> It builds QUE-13 and QUE-14 of [queue](../specs/queue.md), the two *(proposed)* rows that
> [the resource-libraries design](2026-12-08-resource-libraries-design.md) §3.5 asks for: Hotline's
> `a2a://inbox` lists mail without consuming it (`peek`), and its `_next` acknowledges what a
> reader last got (`pending`). It adds two methods to the `Inbox` that
> [the inbox plan](2026-12-07-inbox.md) built, and waits on nothing in the epic.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task.
> Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `Inbox.peek(box, count)` lists the oldest messages of a box without taking them, and
`Inbox.pending(box, reader)` lists the ids a reader holds, taken and not yet acknowledged. Neither
changes a box, makes one, or waits. Both work the same on the `memory` and `redis` engines.

**Architecture:**
- **Both methods are added to `Inbox` in `kubed/mcp/queue.py`** and reuse its checks (`_name`,
  `_count`), its guard (`_guarded(engine, "inbox")`), `_decode` and `_text`.
- **`peek` is `XRANGE`.** It needs no group, so it can't make one.
- **`pending` is `XPENDING` with a consumer, in its extended form.** A box with no group answers
  `NOGROUP`, which is read as "none held".
- **Neither writes.** That is what separates them from `take` and `retake`.

**Tech Stack:**
- Python ≥ 3.11, `kubed-mcp[store]` (burner-redis 0.1.7 for `memory`, redis-py's asyncio client
  for `redis`).
- pytest and pytest-asyncio, with the `engine` and `inbox` fixtures of `tests/conftest.py`
  (`inbox` is at `tests/conftest.py:255`).

**Spec:** [queue](../specs/queue.md) QUE-13 and QUE-14, with QUE-4 (the method table), QUE-5 (a
read never makes a box) and QUE-6 (the key and the group). Task 3 amends these rows. What the plan
adds is marked **Found** (tried in a script on both engines, or read in the code) or **Decided**
(a choice the rows left open).

## Global Constraints

- **Setup and baseline (recorded 2026-12-08 on `issue-181` at 910fa9c):**
  - Create the venv: `uv venv .venv && uv pip install -e '.[test,tasks]' pip` (CI runs
    `pip install .[test,tasks]`, `.github/workflows/test.yml:83`; `pip` is for the packaging
    tests). Then `. .venv/bin/activate`.
  - `ruff check .`: **All checks passed.**
  - With `STORE_TEST_REDIS_URL=redis://redis.data:6379/15`:
    `pytest -q -p no:cacheprovider` is **3309 passed, 8 skipped** (231 s).
  - With the variable unset: `pytest -q -p no:cacheprovider` is **3079 passed, 238 skipped** (158 s).
  - The numbers after Task 1 and Task 2 are those plus the new tests; none passes less.
- **Python 3.11 floor:** no 3.12+ syntax. `kubed/` has no `__init__.py`.
- **`kubed.mcp.queue`'s imports** stay the standard library, `kubed.mcp.store` and
  `kubed.mcp.entrypoints` (FAC-11). `tests/test_facade.py`'s fresh-interpreter test must keep
  passing: no `fastmcp`, no `redis`, no `burner_redis` at import.
- **Every client call is guarded** by `_guarded(self._engine, "inbox")`, so a lost Redis is
  `StoreUnavailable` and never a raw redis-py error.
- **Engine-neutral calls only:** `xrange`, `xpending_range`, and the calls the module already
  makes. No Lua, no `pipeline(transaction=...)`, and no `(`-exclusive range bound (see Found 3).
- **Neither method writes.** A test proves it: after `peek` or `pending` the box's `xlen`, its
  group's pending list and its key's existence are as before.
- **Every test runs on both engines**, through the `inbox` and `engine` fixtures (STO-14).
  - The redis leg uses `STORE_TEST_REDIS_URL=redis://redis.data:6379/15`. That Redis is shared and
    persistent: each test writes under its own prefix `t<12 hex>`, deletes only its own keys, and
    never calls `FLUSHDB` or `FLUSHALL`.
  - Every bounded wait goes through `bounded(...)`. A test never sleeps longer than a second.
- **Public repository hygiene:** invented names only. The Redis URL above is an environment value
  and appears in no file.
- **Every task ends with these passing**, in the venv:
  - `ruff check .`
  - `STORE_TEST_REDIS_URL=redis://redis.data:6379/15 pytest -q -p no:cacheprovider`
  - `pytest -q -p no:cacheprovider` with the variable unset, so the redis legs skip
  - The repo has no generate step and no generated page for `Inbox`: `grep -rn "Inbox" docs/*.md`
    finds nothing, and `scripts/` holds only `profile_cost.py`.
- Commits are signed (`git commit -S`) and stage exact paths, never `-a` or `git add -A`. A change
  under `docs/` is first a commit in the wiki repository on its `issue-181` branch, then a commit
  of the `docs` pointer.

## Design

### Scope

- **In:** QUE-13 `peek`, QUE-14 `pending`, and the spec's method table.
- **Out:**
  - A cursor on `peek` (`after=`). Hotline's list is bounded by `count`; nothing in the rows asks
    for one.
  - A `count` on `pending`. QUE-14 gives the method two arguments.
  - Any change to `take`, `retake`, `ack`, `size` or `delete`.

### Found

All of 1 to 5 were tried in a scratch script on both engines (burner-redis 0.1.7, and the shared
Redis), against a box of four messages read by readers `a` and `b`.

1. **`xrange(key, "-", "+", count=n)` answers alike on both.** It returns `[(id, {b"m": data})]`
   oldest first, `[]` for a key that doesn't exist, and makes nothing. A deleted entry is absent.
   `count=0` is `DataError` on redis-py, so a `count` is always ≥ 1, as `_count` already ensures
   (`queue.py:51`).
2. **`xpending_range(key, "readers", min, max, count, consumername=who)` answers alike on both.**
   It lists one reader's pending entries, oldest first, as dicts with `message_id`, `consumer`,
   `time_since_delivered` and `times_delivered`. A reader that holds nothing, or never read, is
   `[]`.
   - **A missing group or key raises `ResponseError` starting with `NOGROUP`** on both
     (`xpending_range` and `xpending` alike). `_is(error, "NOGROUP")` (`queue.py:90`) already reads
     it. So `pending` never needs `_group`, and makes no group.
   - **The shapes differ in small ways.** Ids are `bytes` on both. burner-redis's dict keys are
     `bytes` (`b"message_id"`), redis-py's are `str`. Read both, as `_decode` reads `b"m"` and
     `"m"` (`queue.py:279`).
3. **burner-redis rejects the exclusive bound.** `xrange(key, "(<id>", "+")` is
   `ValueError: Invalid stream ID format` on memory and works on Redis. A cursor must therefore be
   an inclusive id one above the last seen: `ms-(seq+1)`, or `(ms+1)-0` when `seq` is
   `_MAX_ID` (`queue.py:27`).
4. **A retake moves the pending entry.** After `a` took two messages and `b` ran
   `retake(idle=0, count=1)`, the first moved: `xpending_range` for `a` lists only the second, and
   for `b` lists the first (with `times_delivered` 2) and `b`'s own. The same on both engines. The
   consumer's name is the only owner an entry has, so `pending` follows the retake.
5. **A message `max_len` pushed out (`xtrim`) or removed by `xdel` stays in the group's pending
   list on both engines** until it is acknowledged or a `retake` meets it
   (`queue.py:180` skips deleted ids). So `xpending_range` lists an id that `xrange` no longer
   has.
6. **`take` returns `(id, message)` with `id` a `str`** (`_text`, `queue.py:93`), and `send`
   returns the same `str` (`queue.py:152`). `_decode(box, entries)` (`queue.py:267`) turns
   `[(id, fields)]` into `(messages, bad_ids)` and logs "removes it" on the first bad entry of a
   box.

### Decided

1. **Signatures.**

   | Method | Returns |
   |---|---|
   | `peek(box, count)` | `list[tuple[str, Any]]`, oldest first, as `take`'s |
   | `pending(box, reader)` | `list[str]`, oldest first, as `send` and `take` return ids |

   `count` is positional or keyword, with no default (QUE-4's table gives none); `box` and
   `reader` follow `take`'s checks. All checks run before any client call, in the order of
   `take`'s (`queue.py:162`): box, then reader, then count.
2. **`count` is `take`'s check:** `_count("count", count)` (`queue.py:51`), an `int` ≥ 1, bools
   refused, `TypeError` for a wrong type, `ValueError` for a wrong value, messages saying "inbox
   count".
3. **`peek` reads on `client()`, never waits, writes nothing.** It is `xrange` from `"-"`, `count`
   at a time, and it never calls `_group`, `_read`, `_give` or `_remove`. A box that doesn't exist
   is `[]` and stays missing (QUE-5, QUE-13).
4. **`peek` skips an entry that holds no message and removes nothing.** An entry with no `m`, or
   one that isn't JSON or is `null`, is another writer's (`queue.py:279`). `take` removes it;
   `peek` changes nothing (QUE-13), so it leaves it and reads on, until it has `count` messages or
   the box ends (cursor per Found 3). So `peek(box, n)` returns `n` messages whenever the box
   holds `n`. It does not log: `_decode` gets a keyword `remove=True`; `peek` passes `False`, and
   the "removes it" error and the `_reported` set are untouched by it.
5. **`peek` gives messages to no reader.** After a `peek`, `take` gives the same messages, and
   `size` and the pending lists are unchanged.
6. **`pending` is the reader's list in the group `readers`.** It pages `xpending_range(key,
   _GROUP, start, "+", 1000, consumername=who)` from `"-"`, advancing the cursor by Found 3,
   until a page is short. It returns each `message_id` through `_text`. `NOGROUP`, at any page, is
   `[]`. It never calls `_group` and makes no group, no key and no consumer.
7. **After a retake by another reader, the message is that reader's.** `pending(box, "a")` no
   longer lists what `b` retook, and `pending(box, "b")` does (Found 4). A caller that wants
   "everything unacknowledged" uses `size`.
8. **A message `max_len` pushed out is still listed by `pending`** until acknowledged (Found 5).
   `pending` does not cross-check `xrange`. `ack` of such an id counts 0 and clears it from the
   group, which is what QUE-14's "acknowledges what it last gave" does anyway. (See Question 1.)
9. **A reader that has never read** is `[]`, not an error: the reader needs no registration.

## File Structure

| File | Change |
|---|---|
| `kubed/mcp/queue.py` | `Inbox.peek` and `Inbox.pending`; `_decode`'s `remove` keyword; the class docstring and the module docstring name them |
| `tests/test_queue.py` | The conformance tests, on both engines |
| `CHANGELOG.md` | One `[Unreleased]` line (Task 3) |
| `docs/superpowers/specs/queue.md` | QUE-4's table rows, QUE-13 and QUE-14 (Task 3) |

## Review Focus

1. **Read-only.** After either method the box, its group and its pending lists are as they were,
   and a missing box is still missing.
2. **Both engines answer the same:** the id strings, the order, a `NOGROUP` that is `[]`.
3. **The cursor.** A box of more than a page of pending entries, and a `max_len`-trimmed or bad
   entry in the middle of `peek`'s range, still return everything once, with no repeat at a page
   boundary.
4. **Checks.** No client call on a bad box, reader or count; the same exceptions as `take`'s.
5. **No raw `redis.exceptions` error escapes** for an unreachable server.

---

### Task 1: `Inbox.peek` (QUE-13)

**Files:**
- Modify: `kubed/mcp/queue.py`, `tests/test_queue.py`

Build Decided 1 to 5. Do `pending` in Task 2.

- [ ] **Step 1: Write the failing tests** in `tests/test_queue.py`, on both engines through the
  `inbox` fixture (put them after the `size` tests, `tests/test_queue.py:474`):
  - `peek` returns `[(id, message)]` with the ids `send` returned, oldest first, and `count` caps it.
  - A `peek` takes nothing: after it, `take` returns the same messages, `size` is unchanged, and
    `peek` again returns them again.
  - A message already taken is still peeked (QUE-13: "taken or not"), and `peek` gives it to no
    one: `retake(idle=0)` by another reader still finds it under the first reader.
  - A box that doesn't exist is `[]`, and `client.exists(inbox._key(box))` is still 0 afterward,
    as `test_a_take_on_a_box_never_sent_to_is_empty_and_makes_nothing` asserts for `take`
    (`tests/test_queue.py:113`). A peek of a box that has no group makes no group: after it,
    `xinfo_groups` is `[]` or the key is missing, and a later `take` still gives every message.
  - A deleted box is `[]` again. An acknowledged message is not peeked.
  - It never waits: on an empty box it returns within one `bounded(..., 1)`, and never calls
    `subscriber()`. Use a spy engine like `_Spy` (`tests/test_queue.py:314`) that counts
    `subscriber()` calls.
  - A raw entry with no `m`, written by `xadd` under the box's key, is skipped, is not removed
    (`xlen` still counts it), logs nothing on `kubed.mcp.queue` (`caplog`), and does not shorten
    the result: with `count=2` and entries `good, bad, good` it returns both good ones.
  - More than a page: `peek` with `count` larger than the box returns all of it, in order, with no
    repeat (send 7, then peek `count=100` and `count=3`).
  - Checks, each with `Inbox(_Never(), prefix="p")` (`tests/test_queue.py:168`) so a client call
    fails: an empty or whitespace box is `ValueError` matching "inbox box"; a non-str box is
    `TypeError`; `count` of 0, -1, `True`, 1.5 and `"2"` is refused matching "inbox count" (the
    params of `tests/test_queue.py:208`).
  - On `redis` only, in the existing lost-connection test's style
    (`tests/test_queue.py:579`): `peek` on an engine whose port refuses connections is
    `StoreUnavailable`.
- [ ] **Step 2: Run them and watch them fail** (`AttributeError: ... has no attribute 'peek'`).
- [ ] **Step 3: Implement** `Inbox.peek(self, box, count)` after `size`, with a docstring that
  says "without taking them, and makes nothing". Shape:

  ```python
  async def peek(self, box: str, count: int) -> list[tuple[str, Any]]:
      key = self._key(_name("box", box))
      limit = _count("count", count)
      messages = []
      async with _guarded(self._engine, "inbox"):
          client = await self._engine.client()
          start = "-"
          while len(messages) < limit:
              entries = await client.xrange(key, start, "+", count=limit - len(messages))
              if not entries: break
              found, _ = self._decode(box, entries, remove=False)
              messages += found
              start = _after(_text(entries[-1][0]))   # Found 3
      return messages
  ```

  Add a module-level `_after(id)` helper: split by `_ID`, return `ms-(seq+1)`, or `(ms+1)-0` when
  `seq == _MAX_ID`. Give `_decode` the `remove: bool = True` keyword; when False it neither
  collects for removal nor logs. Update the class docstring ("Send, take, peek, acknowledge...")
  and the module docstring.
- [ ] **Step 4: Run the task's checks** (Global Constraints) and commit:
  `feat(queue): Inbox.peek reads a box without taking its messages (#181)`.

### Task 2: `Inbox.pending` (QUE-14)

**Files:**
- Modify: `kubed/mcp/queue.py`, `tests/test_queue.py`

Build Decided 6 to 9.

- [ ] **Step 1: Write the failing tests**, on both engines:
  - Reader `a` takes two of three messages: `pending(box, "a")` is those two ids, `str`, oldest
    first, the ones `take` returned. `pending(box, "b")` is `[]`.
  - Nothing is taken or changed by it: `take` by `b` still gives the third message, and `size` is
    unchanged. A second `pending` returns the same.
  - After `ack` of one id, it is not listed; after both, `[]`. A message acknowledged before any
    take is never listed.
  - A box that doesn't exist, or one never taken from, is `[]`, and no key or group is made
    (`exists` is 0; for a box sent to but never taken from, `xinfo_groups` shows none).
  - A reader name never used is `[]`, and it doesn't appear among the group's consumers
    (`xinfo_consumers` has no such name; skip this assert on an engine that lacks the call).
  - After a retake: `a` takes two, `b` runs `retake(idle=0, count=1)`; `pending(box, "a")` lists
    one id and `pending(box, "b")` lists the other (Found 4). After `b` acks it, both are `[]`.
  - `take` by `a` then `delete` then `send`: `pending(box, "a")` is `[]` (the new box has no
    group).
  - A message `max_len` pushed out is still listed until acknowledged, and `ack` of it counts 0 and
    clears it (Found 5): send 3 with `max_len=3`, take all with `a`, send a fourth with
    `max_len=3`, and `pending(box, "a")` has 3 or 4 ids that include the pushed-out one; after
    `ack` of all of them it is `[]`.
  - More than a page: send and take 1,200 messages with one reader (an `inbox.send` loop of 1,200
    is cheap on both engines; assert the count and that the ids are unique and in `send`'s order).
    This is the one test above 100 messages, and it asserts the cursor of Decided 6.
  - Checks, with `_Never()`: box and reader follow `take`'s tests
    (`tests/test_queue.py:176`, "inbox (box|reader) ... whitespace"), and a non-str reader is
    `TypeError` matching `^inbox reader must be a str; got 3$`. No client call.
  - On `redis` only: an engine whose port refuses connections is `StoreUnavailable`.
- [ ] **Step 2: Run them and watch them fail.**
- [ ] **Step 3: Implement** `Inbox.pending(self, box, reader)`:

  ```python
  async def pending(self, box: str, reader: str) -> list[str]:
      key = self._key(_name("box", box))
      who = _name("reader", reader)
      ids: list[str] = []
      async with _guarded(self._engine, "inbox"):
          client = await self._engine.client()
          start = "-"
          while True:
              try:
                  rows = await client.xpending_range(key, _GROUP, start, "+", _PAGE, consumername=who)
              except Exception as error:
                  if _is(error, "NOGROUP"): return []
                  raise
              ids += [_text(row.get(b"message_id", row.get("message_id"))) for row in rows]
              if len(rows) < _PAGE: return ids
              start = _after(ids[-1])
  ```

  with `_PAGE = 1000` beside the other constants. Update the class docstring to name `pending`.
- [ ] **Step 4: Run the task's checks** and commit:
  `feat(queue): Inbox.pending lists the ids a reader holds (#181)`.

### Task 3: The spec and the changelog

**Files:**
- Modify (wiki, branch `issue-181`): `superpowers/specs/queue.md`, and this plan's History header
  if anything changed
- Modify: `CHANGELOG.md`, and the `docs` pointer

- [ ] **Step 1: `queue.md`.**
  - **QUE-4's table:** drop *(proposed)* from the `peek` and `pending` rows. Write the `peek` row
    as `peek(box, count)`, "up to `count` messages, oldest first, taken or not, each
    `(id, message)`, without taking them (QUE-13)"; keep the `pending` row's text.
  - **QUE-13:** drop *(proposed)*. Add that an entry that holds no message is skipped and left in
    place, and that `count` messages are returned whenever the box holds that many.
  - **QUE-14:** drop *(proposed)*. Add that a message another reader retook is listed under that
    reader and no longer under this one, and that one `max_len` pushed out stays listed until
    acknowledged (Decided 7 and 8, as the controller settles Question 1).
  - **The intro (`queue.md:5`)** says Hotline's boxes are the first caller; no change needed.
  - Check the section's own cross-references (RES-10 in `resources.md` names `peek`) still read.
- [ ] **Step 2: `CHANGELOG.md`.** Under `[Unreleased]` add `### Added` with one line:
  "`Inbox.peek` lists a box's messages without taking them, and `Inbox.pending` lists the ids a
  reader holds." No other file: there is no generated page and no README row for `Inbox`.
- [ ] **Step 3: Run the task's checks** (nothing under `kubed/` changes, so they should not move).
- [ ] **Step 4: Commit and push the wiki.** Commit in `docs/` on `issue-181` and push that branch,
  never `master`. Then commit the `docs` pointer: `docs: QUE-13 and QUE-14 are built (#181)`.

## Questions for the controller

1. **Should `pending` hide an id whose message `max_len` pushed out?** Both engines keep it in the
   pending list (Found 5), so the plan lists it until `ack` (Decided 8). The alternative is a
   cross-check with `xrange(key, id, id)` per id: exact, but one more call per pending message,
   which is slow for Hotline's `_next` on a long list. Hotline acks every id it gets, so the
   cost of listing a dead one is a `0` from `ack`. The plan assumes "list it".
2. **Does `peek` stay silent about a bad entry?** The plan says yes (Decided 4): it is read-only,
   so it neither removes nor logs, and the next `take` does both. The alternative is one log per
   box without removing, but `_decode`'s message says "removes it".
3. **Should `pending` take an optional `count`?** QUE-14 gives it two arguments and the plan pages
   internally, so Hotline always gets the whole list. Say if the list could be so long that a cap
   is wanted.
4. **Does a `peek` need a way to continue past `count`** (an `after` id)? Hotline's `a2a://inbox`
   is a listing of the next few; the rows say nothing about paging. The plan adds none.

## Decisions since

- `pending` takes no `count` and pages inside, and `peek` has no cursor past `count`; add either
  when a caller needs it (QUE-13, QUE-14).
- `peek` is silent about an entry that holds no message: it removes nothing and logs nothing
  (QUE-13).
