# Format the code with ruff, and check it in CI Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#259, sub-issue of epic #261 (wave 1, alone), written
> 2026-12-26 on `issue-259`, cut from `issue-261` at f3a7a9b. Its pull request goes into `issue-261`.
> It changes no spec row: the [epic's plan](2026-12-26-sign-in.md) gives its scope (Wave 1, #259).
> Built in #265; not released yet.

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://ultrapowers/superpowers/executing-plans/SKILL.md to implement this plan task-by-task.
> Steps use checkbox (`- [ ]`) syntax for tracking. It's small enough to build without subagents.
> Each task is one build turn, and the flow commits the working tree after the turn, so a task has
> no commit step. Leave the tree holding that task's change and nothing else.

**Goal:** `ruff format --check .` passes on the whole repository, and the Lint workflow keeps it
that way on every pull request.

**Architecture:** No code changes. One run of `ruff format .` goes into its own commit, then
`.git-blame-ignore-revs` lists that commit so `git blame` skips it. ruff is pinned, and
CONTRIBUTING gives the format command. The workflow step that enforces the format is the
orchestrator's commit, given below as text.

**Tech Stack:** ruff 0.17.8, `pyproject.toml`, GitHub Actions, pytest.

**Spec:** #259's brief, approved on 2026-12-26 by the epic's agent for Dr K. This plan is the
record. There's no spec file: the change touches no requirement.

## The design this settles

- **One formatting commit, with nothing else in it.** It's Task 1's whole diff, and the next task
  puts its SHA in `.git-blame-ignore-revs`.
- **The SHA reaches `main` intact.** This pull request merges into `issue-261` with a merge
  commit, never a squash, and the epic's pull request merges into `main` the same way.
  *(`format-commit` = merge-commits, the epic's agent for Dr K, 2026-12-26.)*
- **ruff is pinned to `>=0.17.8,<0.18`**, in the `test` extra and in `lint.yml`. A new minor
  release can change ruff's style, and an unpinned ruff would then fail unrelated pull requests.
  *(`ruff-pin` = pin-minor, the epic's agent for Dr K, 2026-12-26.)*
- **The formatter config stays as it is.** `[tool.ruff.format]` already has
  `exclude = ["*.md", "docs/**"]`, which keeps ruff away from code blocks in Markdown and from the
  wiki.
- **No agent writes a file under `.github/`.** The `lint.yml` edit is the orchestrator's step
  (below), and it lands on this branch before review. No task's checks depend on it.
- **Release:** the `no changelog` label, with no `CHANGELOG.md` line. A reader of the release
  notes gains nothing from it.

## Global Constraints

- Format with ruff **0.17.8** exactly: the newest release on 2026-12-26, the floor of the pin, and
  the version the counts below were measured with. ruff changes its formatter's stable style only
  in a minor release, which is why the pin allows any 0.17.x.
- Task 1's commit holds the 27 files below and nothing else. Measured with ruff 0.17.8 on
  2026-12-26 (27 to reformat, 120 already formatted):
  `kubed/mcp/bus.py`, `kubed/mcp/generate.py`, `kubed/mcp/queue.py`, `tests/skill_server.py`,
  `tests/test_app.py`, `tests/test_bus.py`, `tests/test_client.py`, `tests/test_client_span.py`,
  `tests/test_components.py`, `tests/test_generate.py`, `tests/test_health.py`,
  `tests/test_listed.py`, `tests/test_load_config.py`, `tests/test_openapi.py`,
  `tests/test_openapi_builtin.py`, `tests/test_plugin_views.py`, `tests/test_queue.py`,
  `tests/test_ready.py`, `tests/test_rules.py`, `tests/test_sep_2640.py`, `tests/test_skills.py`,
  `tests/test_store.py`, `tests/test_store_builtin.py`, `tests/test_store_notify.py`,
  `tests/test_tasks.py`, `tests/test_telemetry.py`, `tests/test_via.py`.
- No hand edits to the formatted files. On a scratch copy, `ruff check .` passed after the format
  too. If a check fails after `ruff format .`, stop and say which: don't fix it in Task 1.
- No file under `.github/`, and no `docs/` change but this plan's own History and README line.
- The checks CI runs on this pull request (`pr.yml`): `ruff check .` (and `ruff format --check .`
  once the orchestrator's step lands) in `lint.yml`, then `pip install .[test,tasks]` and `pytest`
  on 3.11 and 3.15 in `test.yml`.

## Review Focus

1. **A test that reads its own source.** A test that asserts on a line number, or on the text of
   a reformatted file, would break. `tests/test_components.py:727` only puts a line number in a
   message. Task 1 runs the whole suite.
2. **A stray file in the formatting commit.** If the commit holds anything but the 27 files (a lock
   file, the `docs` pointer, a `pyproject.toml` edit), blame would skip a real change. Task 1,
   Step 3 checks the staged list.
3. **A short or wrong SHA in `.git-blame-ignore-revs`.** GitHub and `git blame` take only full
   40-character SHAs, and a wrong one is ignored without an error. Task 2 checks it against
   `git log`.
4. **A pin that doesn't resolve.** If `ruff>=0.17.8,<0.18` conflicts with something in the
   `test` extra, CI's install fails. Task 3 installs it.

---

### Task 1: Format the whole repository

**Files:**
- Modify: the 27 files under Global Constraints, by `ruff format .` alone.

**Interfaces:**
- Consumes: nothing.
- Produces: this task's commit, whose full SHA Task 2 reads with `git log`.

**Seams:** none. This task changes layout only: ruff's formatter keeps the code's meaning. The
whole existing suite covers it, and no test is added.

- [ ] **Step 1: Install ruff 0.17.8 exactly**

Run: `pip install 'ruff==0.17.8' && ruff --version`
Expected: `ruff 0.17.8`.

- [ ] **Step 2: Format**

Run: `ruff format .`
Expected: `27 files reformatted, 120 files left unchanged`. If the count differs, stop: the branch
moved since this plan. Say so in your answer.

- [ ] **Step 3: Nothing but the formatting**

Run: `git status --porcelain`
Expected: exactly the 27 paths under Global Constraints, each ` M`, and nothing else: no `docs`
line, no lock file, no `pyproject.toml`. Anything more would go into the formatting commit.

- [ ] **Step 4: The checks**

Run: `ruff format --check .`
Expected: `147 files already formatted`.

Run: `ruff check .`
Expected: `All checks passed!`

Run: `pip install -e .[test,tasks] && pytest`
Expected: nothing fails. The skipped tests are the Redis ones, skipped while
`STORE_TEST_REDIS_URL` is unset.

Then run Step 3's check again: it still lists the 27 files and nothing else.
The commit the flow makes after this turn holds those 27 files only. Its message is
`style: ruff format over the whole repository (#259)`. Task 2 finds the commit by that subject.

---

### Task 2: List the formatting commit in `.git-blame-ignore-revs`

**Files:**
- Create: `.git-blame-ignore-revs`

**Interfaces:**
- Consumes: Task 1's commit, found by `git log --format=%H -1 --grep='ruff format over the whole repository'`.
- Produces: nothing later tasks read.

**Seams:** none. The file is data for git and GitHub. A test would only repeat the SHA, so no
test is added.

- [ ] **Step 1: Write the file**

It holds two lines: a comment, then the SHA in full.

```text
# ruff format over the whole repository (#259)
<the 40-character SHA of Task 1's commit>
```

- [ ] **Step 2: The SHA is Task 1's, in full**

Run: `git cat-file -t "$(grep -v '^#' .git-blame-ignore-revs)" && git show --stat --format=%s "$(grep -v '^#' .git-blame-ignore-revs)" | head -1`
Expected: `commit`, then the subject `style: ruff format over the whole repository (#259)`. The SHA
line is 40 hex characters.

- [ ] **Step 3: blame takes it**

Run: `git blame --ignore-revs-file .git-blame-ignore-revs kubed/mcp/bus.py > /dev/null`
Expected: exit 0, with nothing on stderr.

---

### Task 3: Pin ruff and document the format command

**Files:**
- Modify: `pyproject.toml:88` (the `test` extra's `"ruff",`)
- Modify: `CONTRIBUTING.md:29-33` (the lint block)
- Modify: `docs/superpowers/plans/2026-12-26-ruff-format.md` (this plan's History header) and
  `docs/superpowers/plans/README.md` (its line), in the wiki submodule

**Interfaces:**
- Consumes: nothing.
- Produces: nothing code reads.

**Seams:** none. These are metadata and prose. CI's install and the ruff checks cover them, and no
test is added.

- [ ] **Step 1: The pin**

In the `test` extra, `"ruff",` becomes `"ruff>=0.17.8,<0.18",`, with this comment above it:

```toml
  # CI checks the formatting, and a new ruff minor can change its style: move this pin and
  # lint.yml's together, in a change that reformats.
```

- [ ] **Step 2: CONTRIBUTING**

The line "Lint with [ruff][], which the `test` extra installs:" becomes "Lint and format with
[ruff][], which the `test` extra installs. CI checks both:". The block becomes:

```sh
.venv/bin/ruff check .
.venv/bin/ruff format .
```

- [ ] **Step 3: The plan's record**

This plan's History header ends with "built in #<this PR>; not released yet." in place of
"*(proposed)*; not built." Under `### 2026-12-26` in the README, its line reads
`- [Format the code with ruff, and check it in CI Implementation Plan](2026-12-26-ruff-format.md): plan, built in #<this PR> (into issue-261); no spec rows; not released yet.`
Commit both in `docs/` on the wiki branch `issue-259` (create it from the submodule's current
commit), push it, and leave the moved `docs` pointer in the tree. Never push the wiki's `master`.

- [ ] **Step 4: The checks**

Run: `pip install -e .[test,tasks] && ruff --version`
Expected: the install resolves, and `ruff 0.17.8` (or a later 0.17.x).

Run: `ruff check . && ruff format --check .`
Expected: `All checks passed!`, then every file already formatted.

In your answer, say that the branch waits for the orchestrator's `lint.yml` commit, below, which
lands before review.

---

### The orchestrator's step: `lint.yml`

No agent can commit this file. The orchestrator commits it to `issue-259` after Task 3, before
review. In the `ruff` job, as `lint.yml` reads at f3a7a9b:

| Where | Now | Becomes |
| --- | --- | --- |
| header comment, `Ruff` line | `#   Ruff              ruff over the whole checkout, tests included` | `#   Ruff              ruff check and ruff format over the whole checkout, tests included` |
| step `Install Ruff` | `run: pip install ruff` | `run: pip install 'ruff>=0.17.8,<0.18'` |
| after step `Lint` | (nothing) | a new step, below |

```yaml
    - name: Format
      run: ruff format --check .
```

The `Format` step goes after `Lint`, with a blank line between them. Nothing else in `.github/`
changes.

**Done when:** on the pull request, the `Ruff` job runs `Lint` and `Format` and both pass.
`Test (3.11)` and `Test (3.15)` pass too. After the epic merges into `main`, GitHub's blame view of
`kubed/mcp/bus.py` skips the formatting commit.
