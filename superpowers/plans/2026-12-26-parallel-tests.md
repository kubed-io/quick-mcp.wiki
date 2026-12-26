# Run the tests in parallel in CI Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#260, sub-issue of epic #261 (wave 2), written
> 2026-12-26 on `issue-260`, cut from `issue-261` at 20bf819. Its pull request goes into `issue-261`.
> It changes no spec row: the [epic's plan](2026-12-26-sign-in.md) gives its scope (Wave 2, #260).
> Built in #268; not released yet.

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://ultrapowers/superpowers/executing-plans/SKILL.md to implement this plan task-by-task.
> Steps use checkbox (`- [ ]`) syntax for tracking. It's small enough to build without subagents.
> Each task is one build turn, and the flow commits the working tree after the turn, so a task has
> no commit step. The one exception is the wiki commit in Task 3, Step 2, made inside `docs/`.
> Leave the tree holding that task's change and nothing else.

**Goal:** CI runs the suite on four workers in shuffled order, and the Test step takes clearly less
than its 319 s of today.

**Architecture:** No library code changes. The `test` extra gains `pytest-xdist` and
`pytest-randomly`, CONTRIBUTING gives the parallel command, and the `test.yml` edit that turns it on
in CI is the orchestrator's commit, given below as text.

**Tech Stack:** pytest 9, pytest-xdist 3.9, pytest-randomly 5.1, `pyproject.toml`, GitHub Actions.

**Spec:** #260's brief, approved on 2026-12-26 by the epic's agent for Dr K. This plan is the
record. There's no spec file: the change touches no requirement.

## The design this settles

- **Four workers, each test file on one worker: `-n 4 --dist loadfile`.** A public repository's
  runner has four cores, and `loadfile` keeps a file's module-level state in one process. Measured
  locally on Python 3.14 without Redis: 180 s in one process, 73 s on four. `worksteal` was faster
  (56 s) but splits files across workers. *(`workers` = four-loadfile, the epic's agent for Dr K,
  2026-12-26.)*
- **The order is shuffled on every run.** pytest-randomly, installed by the `test` extra, shuffles
  files and the tests in each, and prints its seed at the top of the run. A test that leans on
  another then fails in CI, not in a user's server.
- **The workers live on the command line, not in `addopts`.** `pytest tests/test_x.py::test_y`
  stays one process, which is what someone debugging one test wants. `addopts` stays
  `"--verbose"`.
- **The two plugins are unpinned,** like `pytest` and `pytest-asyncio` beside them. ruff is pinned
  because a new minor can restyle the code and fail an unrelated pull request. Neither plugin
  changes what the suite checks.
- **A test that fails in shuffled order is fixed, never skipped or loosened,** and the fix is a
  build turn of its own (Task 3, Step 3).
- **The Redis service image moves to `mirror.gcr.io/library/redis:8`** in the same hand edit:
  AWS's public mirror refused the pull with "Data limit exceeded" at least five times in three days.
  *(Dr K, 2026-12-26; `redis-image` = move-image, the epic's agent.)*
- **No agent writes a file under `.github/`.** The `test.yml` edit is the orchestrator's step
  (below), and it lands on this branch before review. No task's checks depend on it.
- **Release:** the `no changelog` label, with no `CHANGELOG.md` line.

## Global Constraints

- No test is removed, skipped, marked or loosened. No file under `tests/` changes unless Task 3,
  Step 3 calls for a fix.
- `[tool.pytest.ini_options]` stays as it is.
- No file under `.github/`, and no `docs/` change but this plan's History header and its README line.
- The checks CI runs on this pull request (`pr.yml`): `ruff check .` and `ruff format --check .` in
  `lint.yml`, then `pip install .[test,tasks]` and pytest on 3.11 and 3.15 in `test.yml`.
- Locally there's no Redis, so the 280 Redis legs skip. CI's first run after the orchestrator's
  step is the first time four workers share one Redis database.

## Review Focus

1. **A free port picked by binding port 0, then closing it** (`tests/test_cli.py:831`,
   `tests/test_telemetry.py:1039` and `:3273`, `tests/test_shutdown.py:74`). Another worker can
   take the port before the child process binds it. It hasn't happened in the local runs. If it
   shows in CI as "address already in use", it's a fix under Task 3, Step 3.
2. **Four workers on one Redis database.** The `store`, `bus` and `inbox` fixtures each take a
   `t{uuid}` prefix and scan only under it (`tests/conftest.py:236-264`), and nothing calls
   `flushdb`. Two tests in `tests/test_bus.py` (`:254`, `:422`) use the fixed prefix `p` on the live
   engine, so they listen on the channel `p:t`. They're safe because `loadfile` keeps that file on
   one worker and no other file uses `p` on a live Redis, not because of a uuid. Read, not run: CI
   is the proof.
3. **Process-wide state in a file.** `tests/test_telemetry.py` sets and restores `os.environ`. Each
   file runs in one process under `loadfile`, so that stays inside the file. The shuffle is what
   tests the restore.
4. **The `results` job counts one report per leg.** xdist merges its workers' results into the one
   `--junit-xml` file, so `LEGS` stays 2 on a pull request. The first CI run shows it.

---

### Task 1: Add the plugins to the `test` extra

**Files:**
- Modify: `pyproject.toml:85-95` (the `test` extra)

**Interfaces:**
- Consumes: nothing.
- Produces: the `-n`, `--dist`, `--randomly-seed` and `-p no:randomly` options, which Task 2
  documents and the orchestrator's step uses.

**Seams:** none. This is packaging. The whole existing suite, run in parallel and shuffled, covers
it, and no test is added.

- [ ] **Step 1: The extra**

After `"pytest-asyncio",` add, with this comment above them:

```toml
  # CI runs the suite on four workers, each test file on one (test.yml), in an order shuffled on
  # every run, so a test that leans on another one fails there.
  "pytest-randomly",
  "pytest-xdist",
```

- [ ] **Step 2: The checks**

Run: `pip install -e .[test,tasks]`
Expected: the install resolves.

Run: `pytest -n 4 --dist loadfile`, three times.
Expected: each passes, with nothing failed or errored, the Redis legs skipped, and a different
`Using --randomly-seed=<seed>` line at the top of each. Give the three seeds and wall times in your
answer. If a run fails, go to Task 3, Step 3 instead.

Run: `ruff check . && ruff format --check .`
Expected: `All checks passed!`, then every file already formatted.

---

### Task 2: CONTRIBUTING's test command

**Files:**
- Modify: `CONTRIBUTING.md:3-26` (*Run the tests*)

**Interfaces:**
- Consumes: Task 1's options.
- Produces: nothing code reads.

**Seams:** none. This is prose. No test is added.

- [ ] **Step 1: The command**

In both code blocks of *Run the tests*, `.venv/bin/pytest` becomes
`.venv/bin/pytest -n 4 --dist loadfile`.

- [ ] **Step 2: The timing and the seed**

"That runs the whole suite in three to four minutes." becomes:

> That runs the whole suite on four workers in a little over a minute without Redis, against three
> minutes in one process. Each test file stays on one worker. The order is shuffled on every run, and the seed is
> printed at the top: `--randomly-seed=<seed>` repeats that order, and `-p no:randomly` keeps the
> files' own. A single file or test runs in one process: leave out `-n 4 --dist loadfile`.

- [ ] **Step 3: The checks**

Run each command the section now gives, with the environment's pytest in place of `.venv/bin/pytest`
where there is no `.venv`: `pytest -n 4 --dist loadfile`, then
`pytest -n 4 --dist loadfile --randomly-seed=<the seed it printed>`, then
`pytest -n 4 --dist loadfile -p no:randomly`.
Expected: each passes. The second prints the seed it was given. The third prints no seed line.

---

### Task 3: A last shuffled run, the plan's record, and the hand edit

**Files:**
- Modify: `docs/superpowers/plans/2026-12-26-parallel-tests.md` (this plan's History header) and
  `docs/superpowers/plans/README.md` (its line), in the wiki submodule

**Interfaces:**
- Consumes: Tasks 1 and 2.
- Produces: the text of the orchestrator's step, in this turn's answer.

**Seams:** none. No test is added.

- [ ] **Step 1: The last runs**

Run: `pytest -n 4 --dist loadfile`, twice, each with a seed not used before.
If the pod has a `python3.11`, run it once more on that interpreter, in a venv of its own; if it
hasn't, say so.
Expected: each passes. Give the seeds and wall times in your answer.

- [ ] **Step 2: The plan's record**

This plan's History header ends with "Built in #<this PR>; not released yet." in place of
"*(proposed)*; not built." Its line under `### 2026-12-26` in the README becomes:
`- [Run the tests in parallel in CI Implementation Plan](2026-12-26-parallel-tests.md): plan, built in #<this PR> (into issue-261); no spec rows; not released yet.`
Commit both in `docs/` on the wiki branch `issue-260` (create it from the submodule's current
commit), push it, and leave the moved `docs` pointer in the tree. Never push the wiki's `master`.

- [ ] **Step 3: Only when a run failed (here or in Task 1)**

Stop, and change no test this turn. Your answer names the failing test, the seed and the command
that repeats it. The next build turn is the fix, on its own: it makes the test set up what it needs
and undo what it changes, without a skip, a mark or a looser assertion. Then this task runs again.

- [ ] **Step 4: The answer**

Say that the branch waits for the orchestrator's `test.yml` commit, below, and give that edit word
for word from the section that follows. Give the local times: 180 s in one process before, and this
task's runs after. Say that CI's first run is the first check of four workers on one Redis database.

---

### The orchestrator's step: `test.yml`

No agent can commit this file. The orchestrator commits it to `issue-260` after Task 3, before
review. Two edits in the `test` job, as `test.yml` reads at 20bf819; nothing else in `.github/`
changes.

**The Redis service.** The comment and `image:` line under `services.redis` become:

```yaml
        # Docker Hub's official image through Google's public mirror: GitHub-hosted runners'
        # anonymous Docker Hub pulls get rate-limited, Dependabot PRs get no secrets for a login,
        # and AWS's public mirror refuses pulls once its data limit is exceeded.
        image: mirror.gcr.io/library/redis:8
```

**The Test step.** The comment above it and the step become:

```yaml
    # --junit-xml feeds `Test results`, which turns a failing assertion into a named
    # test rather than a wall of pytest output. Four workers, one per core of a public
    # repository's runner; --dist loadfile keeps each test file on one worker, so a file's
    # module-level state is never split. pytest-randomly shuffles the order on every run and
    # prints the seed at the top of the log: `pytest --randomly-seed=<seed>` repeats it.
    - name: Test
      run: pytest -n 4 --dist loadfile --junit-xml=dist/test-results.xml
```

**Done when:** on the pull request, `Test (3.11)` and `Test (3.15)` pull Redis from `mirror.gcr.io`
and pass, `Test results` counts two reports, and the pull request gives the Test step's CI time
before (319 s) and after.
