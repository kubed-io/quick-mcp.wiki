# Rules: two kinds, always on or by paths Implementation Plan

> **History.** Plan for kubed-io/quick-mcp#226, written 2026-12-17 for PR #227 on `issue-226`.
> It rewrites [rules](../specs/rules.md) RUL-4, its intro and use cases, and the client table after
> RUL-18, and shrinks `kubed.mcp.rules.TRIGGERS` to two values. Built in PR #227; not released yet.

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://superpowers/subagent-driven-development/SKILL.md (recommended) or
> skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** A rule is always on or scoped by paths, as Claude Code's are. A rule that would load by
description, or only when a person names it, is skipped with a reason that says to write it as a
skill or a command.

**Architecture:** One function changes: `parse_rule` in `kubed/mcp/rules.py`, which every rule
goes through (finding, the rewriters' re-read in `plugins.py`, `rules/list`, `rules/get` and the
`_meta` rows). `TRIGGERS` becomes `("always_on", "glob")`. Nothing downstream of `parse_rule`
changes. The spec, `rules.md`, changes with it.

**Tech Stack:** Python, PyYAML, pytest.

**Spec:** #226's brief, approved by Dr K on 2026-12-17 with his rulings of 12:38 UTC. This plan is
the record. There's no separate spec file: the change rewrites one requirement (RUL-4) and the
client table, in `docs/superpowers/specs/rules.md`, in Task 1.

## The design this settles

- **Two triggers.** `always_on` and `glob`, the kinds Claude Code has: a rule with no `paths` and a
  rule with them. A by-description rule is a skill, and a rule a person names is a command. The
  four triggers Antigravity, Windsurf and Cursor use are a converter's job (BND-13, BND-14), out of
  scope here.
- **`trigger` stays in the listing,** in `rules/list`, `rules/get` and the `_meta["io.kubed/rule"]`
  rows, with those two values. kb-agents (talent-show#23) reads it. *(Dr K, ruling 2.)*
- **RUL-4, in order** *(Dr K, ruling 1)*:
  1. `trigger`, a string, lowercased, of `always_on` or `glob` is taken as written.
  2. `trigger` of `model_decision` skips the rule: `trigger 'model_decision' is a skill: write it as one`.
     `manual` skips it: `trigger 'manual' is a command: write it as one`. The value in these two is
     the lowercased one, so `trigger: Manual` gives `'manual'`. Any other value skips it with the raw
     value, as now: `trigger '<value>' is not always_on or glob`.
  3. `alwaysApply: true` gives `always_on`.
  4. A non-empty glob list (RUL-5, unchanged) gives `glob`.
  5. `alwaysApply: false` with no globs skips the rule. The reason splits on the description, as the
     old trigger did: `alwaysApply false with no globs is a skill: write it as one` when the rule has
     a description (RUL-7: frontmatter or first `# ` heading), and
     `alwaysApply false with no globs is a command: write it as one` when it has none. *(The brief's
     call, approved with it. If Dr K wants one reason with no split, it's the one string in Task 1,
     Step 3, and two rows of its table.)*
  6. Otherwise `always_on`.
- **`trigger glob needs globs` stays.** `trigger model_decision needs a description` goes, since no
  rule can be `model_decision`.
- **The rewriters' check (RUL-13, `plugins.py:1907`) is unchanged.** A rewrite to `trigger: manual`
  now fails at the re-read with the command reason, not as a changed trigger. The test of the
  changed-trigger path rewrites to `trigger: always_on` instead, so it still reaches that check.
- **Release:** `release:minor`, with one **BREAKING:** line under `### Removed`. At 0.x a breaking
  change goes in a minor, and no client in use breaks. *(Dr K, ruling 3.)*
- **Downstream:** `TRIGGERS` is a public name and it shrinks. Task 2 checks hotline, selenium-flow and
  mcp-kb for an import of it, and for a rule they ship that is now skipped. kb's rules already use
  Claude Code frontmatter (talent-show#22).

## Global Constraints

- `TRIGGERS = ("always_on", "glob")`, in that order, still in `__all__`.
- The skip reasons are exactly the strings in *The design this settles*, copied verbatim into the
  code, the tests and RUL-4.
- `docs/` is the wiki submodule: commit there on the wiki branch `issue-226`, push it, then commit
  the `docs` pointer here (CONTRIBUTING.md). Never push the wiki's `master`.
- The changelog edit goes only under `## [Unreleased]`, with no version heading.
- No caller concept (tenants, members, A2A) in code, tests or spec; neutral examples only.
- CI on this pull request (`pr.yml`): `ruff check .` (`lint.yml`, Python 3.15), the Dependency Audit's
  `pip install --editable '.[telemetry]'`, and `pip install .[test,tasks]` then `pytest` on 3.11 and
  3.15 (`test.yml`).

## Review Focus

1. **Cursor's auto-attached rule** (`alwaysApply: false` with `globs:`) must still be served, as
   `glob`. RUL-4's item 5 comes after item 4, and Task 1's trigger table pins it.
2. **Cursor's agent-requested rule** (`description:`, an empty `globs:`, `alwaysApply: false`) is
   skipped as a skill, not served always on. A null `globs:` counts as absent (RUL-3). Task 1's skip
   table pins it.
3. **An Antigravity `model_decision` rule that also lists globs** is skipped as a skill: `trigger`
   is read first, so the globs don't make it `glob`. Task 1's skip table pins it.
4. **`alwaysApply: false` whose only description is a `# ` heading** is a skill, not a command.
   Task 1's `test_alwaysapply_false_with_a_heading_is_a_skill` pins it.
5. **An explicit `trigger: always_on` beside `paths:`** stays `always_on` with `[]` globs. A rule
   file that keeps an old `trigger:` beside its `paths:` is read by `trigger` first, as the issue
   says. Task 1's trigger table pins it.

---

### Task 1: RUL-4 reads two triggers

**Files:**
- Modify: `kubed/mcp/rules.py:1-5` (module docstring), `:39` (`TRIGGERS`), `:93-126` (`parse_rule`)
- Test: `tests/test_rules.py:27-58`, `:74-76`, `:115-117`, `:479-488`
- Test: `tests/test_rules_extension.py:238-240`
- Modify: `docs/superpowers/specs/rules.md:3-8` (intro), `:17-21` (use cases), `:66-79` (RUL-4),
  `:188-193` (client table), in the wiki submodule
- Modify: `CHANGELOG.md:26` (`## [Unreleased]`)
- Modify: `docs/superpowers/plans/README.md` (this plan's line)

**Interfaces:**
- Consumes: nothing new. `_globs`, `_heading` and `split_frontmatter` as they are.
- Produces: `TRIGGERS: tuple[str, ...] = ("always_on", "glob")`;
  `parse_rule(text: str, name: str) -> Rule | str`, same signature, a `Rule.trigger` only ever in
  `TRIGGERS`.

**Seams:**
- `parse_rule(text, name)`, the one public reader of a rule file. Its tests catch every trigger
  RUL-4 derives and every skip reason, word for word, from the frontmatter shapes Claude Code,
  Cursor, Antigravity and Windsurf write. They miss the plumbing from a reason to a warning and a
  `skipped` entry, which the existing RUL-3 tests in `tests/test_rules.py` cover unchanged.
- The rewriter path, through a served `QuickMCP` and `Client` (`two_rules`, existing). The existing
  `test_a_rewrite_that_changes_the_trigger_fails_the_rule` catches RUL-13's changed-trigger check;
  it changes only so that its rewrite still reaches that check.
- `rules/list` and `rules/get` (`tests/test_rules_extension.py`, existing) need no new test: they
  serve what `parse_rule` returns. Only the rewriter at line 239 moves to `always_on`.

- [ ] **Step 1: Write the failing tests in `tests/test_rules.py`**

The trigger table (`test_the_trigger_is_the_first_that_applies`) becomes:

```python
("trigger: Glob\nglobs: '**/*.py'", "glob", ("**/*.py",)),
("trigger: always_on\npaths: [a]", "always_on", ()),
("alwaysApply: true\nglobs: [a]", "always_on", ()),
("paths:\n- src/**/*.ts\n- lib/**", "glob", ("src/**/*.ts", "lib/**")),
("applyTo: '**/*.ts, **/*.tsx'", "glob", ("**/*.ts", "**/*.tsx")),
("alwaysApply: false\nglobs: '*.py'", "glob", ("*.py",)),
("description: Always.", "always_on", ()),
```

The skip table (`test_what_breaks_a_rule_skips_it`) becomes:

```python
("trigger: sometimes", "trigger 'sometimes' is not always_on or glob"),
("trigger: 3", "trigger '3' is not always_on or glob"),
("trigger: glob", "trigger glob needs globs"),
("trigger: model_decision\ndescription: When testing.", "trigger 'model_decision' is a skill: write it as one"),
("trigger: model_decision\nglobs: a", "trigger 'model_decision' is a skill: write it as one"),
("trigger: manual", "trigger 'manual' is a command: write it as one"),
("trigger: Manual", "trigger 'manual' is a command: write it as one"),
("alwaysApply: false\ndescription: When testing.", "alwaysApply false with no globs is a skill: write it as one"),
("description: When testing.\nglobs:\nalwaysApply: false", "alwaysApply false with no globs is a skill: write it as one"),
("alwaysApply: false", "alwaysApply false with no globs is a command: write it as one"),
("paths: 3", "paths is not a string or a list of strings"),
("globs: [a, 1]", "globs is not a string or a list of strings"),
("description: [a]", "description is not a string"),
```

Wrap the long rows as ruff's line length needs.

Replace `test_a_model_decision_rule_takes_its_heading` with:

```python
def test_a_glob_rule_takes_its_heading():
    rule = parse_rule("---\npaths: a\n---\n# Testing\n\nBody.\n", "r")
    assert (rule.trigger, rule.description) == ("glob", "Testing")


def test_alwaysapply_false_with_a_heading_is_a_skill():
    text = "---\nalwaysApply: false\n---\n# Testing\n\nBody.\n"
    assert parse_rule(text, "r") == "alwaysApply false with no globs is a skill: write it as one"
```

`test_a_yaml_comment_is_not_the_description` parses
`"---\n# owner: docs\npaths: a\n---\n# Docs style\n"` and asserts
`(rule.trigger, rule.description) == ("glob", "Docs style")`.

`test_a_rewrite_that_changes_the_trigger_fails_the_rule` rewrites `"trigger: glob"` to
`"trigger: always_on"` and asserts `"its trigger is now 'always_on', not 'glob'" in caplog.text`.

In `tests/test_rules_extension.py`, `test_a_rule_a_rewrite_fails_is_neither_listed_nor_got`'s
rewriter replaces `"trigger: glob"` with `"trigger: always_on"`. Its assertions stay.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_rules.py tests/test_rules_extension.py -q`
Expected: FAIL on the skip rows for `trigger: sometimes`, `trigger: 3`, every `model_decision`,
`manual` and `alwaysApply: false` row, and on `test_alwaysapply_false_with_a_heading_is_a_skill`.
The new trigger rows (`trigger: always_on` beside `paths:`, `alwaysApply: false` with globs), the
rewritten heading tests and the two rewriter tests pass already: they pin behaviour that stays.

- [ ] **Step 3: Change `kubed/mcp/rules.py`**

- `TRIGGERS = ("always_on", "glob")`.
- A private mapping from the old trigger to what it is now: `"model_decision"` to `"a skill"`,
  `"manual"` to `"a command"`. In `parse_rule`, after lowercasing, a `trigger` in it returns
  `f"trigger {trigger!r} is {what}: write it as one"`, and one not in `TRIGGERS` returns
  `f"trigger {str(header['trigger'])!r} is not always_on or glob"` (the raw value, as now).
- In the `trigger is None` branch, `always is False` (reached only with no globs) returns
  `f"alwaysApply false with no globs is {'a skill' if description else 'a command'}: write it as one"`.
- Remove the `model_decision needs a description` check. Keep `trigger glob needs globs`.
- The description is still read for every rule, before the trigger is settled: the skip reason and
  the `glob` client line both use it.
- The module docstring's second sentence reads: ``Its trigger is ``always_on`` or ``glob``, the
  first that applies (RUL-4): a rule read by description is a skill, and one a person names is a
  command.``

`plugins.py` doesn't change.

- [ ] **Step 4: Run them to see them pass**

Run: `pytest tests/test_rules.py tests/test_rules_extension.py -q`
Expected: all pass.

- [ ] **Step 5: The spec, the changelog and this plan's line**

In `docs/superpowers/specs/rules.md`, wrapped at 100 columns as the file is:

- **Intro, lines 3-6:** a rule loads "always, or when the agent touches a file it covers". Add a
  sentence: "A rule the agent reads when it judges it relevant is a skill, and one a person names is
  a command."
- **Use cases:** the one at lines 17-18 becomes "A rule meant to load when relevant is written as a
  skill, and one a person names as a command. A rule file in either shape is skipped with a reason
  that says so." The one at lines 19-21 keeps its harnesses and adds that a `trigger` other than
  `always_on` or `glob` skips the rule.
- **RUL-4** reads as *The design this settles* lists it, items 1 to 6, with the reasons verbatim.
  Item 6 keeps its sentence about `rules/AGENTS.md` and Claude Code loading a rule with no `paths`
  at launch. After the list: "A `glob` rule with no glob is skipped: `trigger glob needs globs`."
  The `model_decision` sentence goes. Close with: "Writing a rule for a harness with other triggers
  is the bundle's (BND-14)."
- **The client table** (*For a client*) loses its `model_decision` and `manual` rows.

`CHANGELOG.md`:

```markdown
## [Unreleased]

### Removed

- **BREAKING:** a rule is always on or scoped by paths. A rule with `trigger: model_decision` or `manual`, or `alwaysApply: false` and no globs, is skipped: write it as a skill or a command. `kubed.mcp.rules.TRIGGERS` is `("always_on", "glob")`.
```

In `docs/superpowers/plans/README.md`, this plan's line under `### 2026-12-17` ends
`plan, built in #227; RUL-4; not released yet.`, and this plan's History header says it's built.

- [ ] **Step 6: Run the CI checks**

Run: `ruff check .`
Expected: `All checks passed!`

Run: `pip install .[test,tasks] && pytest`
Expected: nothing failed. The skips are the Redis tests when `STORE_TEST_REDIS_URL` is unset.

Run: `grep -rn "model_decision\|manual" kubed tests docs/superpowers/specs`
Expected: only the private mapping and its reasons in `kubed/mcp/rules.py`, the skip rows in
`tests/test_rules.py`, and RUL-4's item 2 in `rules.md`. No `model_decision` or
`manual` row left in the client table.

- [ ] **Step 7: Commit**

In the wiki submodule, on its branch `issue-226`: commit `superpowers/specs/rules.md` and
`superpowers/plans/`, and push. Then, here:

```bash
git add kubed/mcp/rules.py tests/test_rules.py tests/test_rules_extension.py CHANGELOG.md docs
git commit -m "feat!: a rule is always on or by paths; model_decision and manual are a skill or a command (#226)"
```

---

### Task 2: Downstream check

**Files:** none here, unless a downstream repo needs a change (then a pull request there).

**Seams:** none. This reads other repositories.

- [ ] **Step 1: Search the three servers**

For each of `kubed-io/hotline`, `kubed-io/selenium-flow` and `kubed-io/mcp-kb`
(`.github/downstream.json`):

Run: `gh search code --repo <repo> TRIGGERS` and
`gh search code --repo <repo> "trigger: model_decision"`, `"trigger: manual"`, `"alwaysApply: false"`
Expected: no import of `kubed.mcp.rules.TRIGGERS`, and no rule under a `rules/` folder that is now
skipped.

- [ ] **Step 2: Say what was found**

In the PR: each repo and what the searches found. A hit is reported to Dr K, with the file, and not
fixed in this pull request. Then mark the PR ready.

**Done when:** CI is green on the PR (`Ruff`, `Dependency Audit`, `Test (3.11)`, `Test (3.15)`,
`Test results`), and the downstream searches are reported.
