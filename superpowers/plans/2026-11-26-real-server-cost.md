# What a real server pays, from one build: plan

> **History.** Written 2026-11-26 for Dr K. It is the plan of record for #70, built in #73 on
> `issue-70`. It changes no requirement. It corrects the
> [Telemetry Guide](https://github.com/kubed-io/quick-mcp/wiki/Telemetry-Guide)'s "What a real
> server pays", which [#67's plan](2026-11-26-profiling-cost.md) wrote from figures that crossed
> builds.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** the Telemetry Guide states only what a same-build A/B measured on a real server, and says
why a bare server understates the CPU sampler's cost.

**Architecture:** two edits to one wiki page, `docs/Telemetry-Guide.md`, and one clause in #67's
plan's History header. Nothing outside `docs/` changes.

**Tech Stack:** Markdown in the GitHub wiki (the `docs/` submodule).

**Spec:** #70's notes, and Dr K's approval on #70 (2026-11-26, 22:21 UTC). The change is small, so
it has no spec file of its own: the design below is that spec, checked against the page and
`kubed/mcp/telemetry.py` on `issue-70`.

## The design this settles

Dr K's rulings aren't to be reopened:
- **Only the same-build A/B.** The line states mcp-kb's figures from one build, `profile_cpu` on
  against off, and credits no difference between two builds to profiling. The 7–10 millicores from
  before telemetry crossed builds, so it goes.
- **The selenium-flow figure goes.** Its 55 to 80 millicores wasn't measured on one build, and most
  of that rise was an open admin page, not profiling.
- **The sampler's cost grows with the server,** with more threads and deeper stacks, so a bare
  server understates it. The line says so.
- **Like with like.** mcp-kb's off arm still sampled allocations, so its 13 millicores is set
  against the bare server's `both` → `memory` step (5 to 2, so 3), not against `off`, and one clause
  says why. That matches the code: `profile_cpu` and `profile_memory` both default to `True`
  (`kubed/mcp/telemetry.py:55–66`).

The figures, Dr K's, from mcp-kb build `498b3d0`, an hour each:

| arm | mean | median |
|---|---|---|
| `profile_cpu` on | 27m | 25.2m |
| `profile_cpu: false` | 14m | 11.7m |

So the page says 27 to 14, a median of 25 to 12, and about 13 millicores. It doesn't name the
build: "one mcp-kb build" is the claim.

Where the issue left a detail open, the choice made here is marked **(settled here)**.

1. **"What a real server pays"** (lines 51–55) becomes exactly, the heading kept:

   ```markdown
   These figures are a floor for a bare server with one tool, not an estimate for a real one. The
   CPU sampler's cost grows with the server, with more threads and deeper stacks to sample. On one
   mcp-kb build in production, measured over an hour each way, turning `profile_cpu` off took it
   from 27 millicores to 14, a median of 25 to 12. That is about 13 millicores, against 3 on the
   bare server from `both` to `memory`, since mcp-kb kept sampling allocations. Set a limit from
   your own server's figures.
   ```

2. **"Lowering it"**, the paragraph at lines 66–67: after "On the bare server it takes idle from 5
   millicores to 2, the `memory` row.", the same paragraph gains: "On mcp-kb in production it took
   27 millicores to 14."
3. **#67's plan keeps its item 8 as written (settled here),** since it records what #67 decided.
   Its History header's **Overtaken** line, by the plans README's convention, gains one sentence at
   its end: "Its item 8's "What a real server pays" was corrected in #73
   ([plan](2026-11-26-real-server-cost.md)): one mcp-kb build's A/B, and no selenium-flow figure."

## Global Constraints

- **Nothing outside `docs/` changes.** No requirement is added, reworded or renumbered, and
  `docs/superpowers/specs/` isn't touched.
- **This repository is public.** No cluster, host, node, pod or address name, and no personal name,
  in the page, the plan, a commit message or the pull request.
- **House style:** millicores spelled out on the page, one figure per claim, no issue numbers on the
  page.
- **The changelog gets no line:** this is docs. The pull request takes the `no changelog` label and
  no `release:*` label, so its merge releases nothing.
- **The wiki.** Edits are left in the `docs/` checkout. The job commits them on the wiki branch
  `issue-70`, cut from the commit this branch pins (`cc1ab21`), and moves the pointer here. No git
  runs inside `docs/` by hand, and the wiki's `master` is never pushed.
- **Checks,** as CI runs them on the pull request (`pr.yml`, which calls `lint.yml` and `test.yml`,
  and `wiki.yml`'s gate that the pinned wiki commit can be fetched): `ruff check .` and `pytest`
  pass unchanged, since no Python changes.
- `.github/` isn't touched.

## Review Focus

1. **A reader who sets 13 against the bare table's `cpu` 5 against `off` 1.** The clause "from `both`
   to `memory`, since mcp-kb kept sampling allocations" must be there, and the bare figure must be 3,
   not 4 (Task 1, Step 2).
2. **A figure from before telemetry left anywhere on the page.** No 7–10, 27–28, 55 or 80 survives
   (Task 1, Step 3).
3. **Means and medians mixed up.** 27 to 14 is the mean, 25 to 12 the median, and "about 13" is the
   mean's difference (Task 1, Step 2).
4. **"Lowering it" disagreeing with the section above it.** Both say 27 millicores to 14 (Task 1,
   Step 2).
5. **A name from the run leaking in,** the cluster's, a pod's or the build hash's (Task 1, Step 3).

---

### Task 1: Correct the page, and note it in #67's plan

**Files:**
- Modify: `docs/Telemetry-Guide.md` (the wiki): lines 53–55, and the paragraph at lines 66–67.
- Modify: `docs/superpowers/plans/2026-11-26-profiling-cost.md`: the History header's
  **Overtaken** line (lines 8–9) only.

**Interfaces:** none. Nothing else reads these lines.

- [ ] **Step 1: Write the page's two edits, and the History sentence**

Use the copy in design items 1 to 3, exactly. Wrap the page at 100 columns, as the rest of it is.

- [ ] **Step 2: Read the figures against the A/B**

Read `docs/Telemetry-Guide.md` lines 51–70 against the table in the design. Expected: 27 to 14
(mean), 25 to 12 (median), about 13, and 3 against `both` → `memory` in the section; 27 to 14 in
"Lowering it"; the bare table's `both` 5 and `memory` 2 unchanged above.

- [ ] **Step 3: Check that nothing old or private is left**

Run: `grep -nE '7–10|27–28|55m|80m|selenium-flow|498b3d0|svc|cluster\.local' docs/Telemetry-Guide.md`
Expected: no output.

Run: `git status --short` and `git -C docs status --short`.
Expected: the first lists only `docs` (the submodule, modified content), and the second only
`Telemetry-Guide.md` and `superpowers/plans/2026-11-26-profiling-cost.md`, besides this plan.

- [ ] **Step 4: Checks**

Run: `ruff check . && pytest`
Expected: all pass, as before: no Python changed. The wiki edits are left for the job to commit, as
Global Constraints says. Nothing is committed in this repository by hand, since the only change
here is the `docs` pointer the job moves.
