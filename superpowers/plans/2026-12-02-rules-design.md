# Rules over MCP: design

> **History.** Designed for Epic 7 (#105). Shipped in 0.9.0 (PR #136). Its requirements are built
> and live in [rules](../specs/rules.md) (RUL-1 to RUL-18), [plugins](../specs/plugins.md) (PLUG-77,
> PLUG-78), [delivery](../specs/delivery.md) (DLV-18, DLV-19), [gateway](../specs/gateway.md)
> (GW-12) and [telemetry](../specs/telemetry.md) (TEL-28). The plan is
> [2026-12-02-rules.md](2026-12-02-rules.md). Its bundle translation (BND-13, BND-14) was never
> built: see [bundles](../specs/bundles.md), proposed and not scheduled.
> Call 12 (a namespace's folder is its whole namespace) is overtaken 12-09 by the
> [namespace-folders design](2026-12-09-namespace-folders-design.md) (RUL-19).

## Why

kubed-mcp serves a plugin's skills, commands and agents to any client, with nothing installed. It
serves no rules. A rule is the guidance a harness loads by itself: always, or when the agent
touches a file it covers. Today the only way to get one into a session is a file in the workspace
(`.claude/rules/`, `.agents/rules/`, `AGENTS.md`) or a local plugin. mcp-kb's material is meant to
stay virtual: read over MCP, scoped per request, and updated in one place. Rules are the kind it
can't serve yet.

Two things don't work as a substitute:
- **Server `instructions`.** The protocol sets no size, but Claude Code cuts each server's at 4,096
  characters, and a subagent doesn't reliably see them. They can't be scoped to a file.
- **A skill.** Claude Code ignores `paths:` in a skill served over MCP, so a skill can't be scoped
  to a file either. It also loads only when the model decides to read it.

## What exists elsewhere (checked 2026-12-02)

- **There is no MCP proposal for rules.** No SEP, draft, extension repo or open issue in the
  modelcontextprotocol org defines rules, AGENTS.md or file-scoped instructions over MCP. The
  nearest:
  - Discussion #771, "Auto-Attached Prompts" (2025-06), asked for prompts with glob metadata. It
    noted that a server has no filesystem to glob, and it closed with no outcome.
  - The Progressive Disclosure WG's draft `groups/list` and `groups/get` (Oct–Nov 2026) scope
    instructions to a group of tools and prompts, not to files. It is not a SEP.
  - The Skills WG's position is that guidance an agent should always have belongs in AGENTS.md,
    and conditional guidance in skills.
- **Third-party rules servers serve rules through tools** (`get_active_rules`, `getRule`), not
  resources, and define no URI scheme.
- **Every harness uses the same four activation kinds** under different keys:

  | Harness | Where | Keys | Kinds |
  |---|---|---|---|
  | Claude Code | `.claude/rules/**/*.md`, project and user only | `paths` (list or comma string); every other key ignored | none = at launch; `paths` = when a matching file is read or edited |
  | Antigravity | a plugin's `rules/AGENTS.md` (always on) and `rules/*.md`, one level unless the plugin's `rules.json` lists a nested file; `.agents/rules/` | `trigger` (required, else the rule is discarded), `globs` or `glob` (a comma string only: a YAML list drops the rule), `description` | `always_on`, `glob`, `model_decision`, `manual`; no namespace; 24 KB per file |
  | Windsurf / Devin | `.devin/rules/*.md` | `trigger`, `globs`, `description` | the same four |
  | Cursor | `.cursor/rules/**/*.mdc` | `alwaysApply`, `globs`, `description` | always, by files, by description, manual |
  | Copilot | `.github/instructions/*.instructions.md` | `applyTo` (comma string) | repo-wide, by files |

  Antigravity, Cursor (now Grok Build) and Copilot's Agent Plugins have rules as a plugin
  component. **Claude Code does not.** Its plugin reference has no rules component and no `rules`
  field, and `claude plugin validate` says `Unknown field 'rules'. Claude Code ignores it at load
  time`. The feature request, anthropics/claude-code#14200, is open. Community Claude plugins ship a
  top-level `rules/` anyway, at any depth, with Claude Code's `paths:` frontmatter or none (for
  example SimpleClaude's `rules/effective-go.md` with `paths: ["**/*.go"]`). They load it with an
  installer that copies it into `.claude/rules/`, or with a hooks module. Anthropic's own
  `mods/agents-md` adds instruction files through the mod event `prompt.context`.
- **URI schemes.** The core spec requires only that a custom scheme conform to RFC 3986. The one
  normative precedent is SEP-2640 (Skills, Final): a singular `skill://`, with plural method names
  (`skills/list`, `skills/get`). The draft agents extension names agents and gives them no URI. No
  spec defines `prompts://` or `agents://`: those are this package's own, and plural against the
  precedent.

## Decisions

Dr K's calls:
1. **`rule://`, singular.** `skill://` is singular, so a rule's scheme is too (RUL-8).
2. **Prompts and agents follow:** `prompt://` and `agent://` (PLUG-77). The protocol defines
   neither, and the one precedent is singular. Nothing outside the kubed servers reads the plural
   forms, so this rename carries no compatibility path.
3. **Rules are a plugin kind.** Every registered plugin that ships rules has them served, with no
   code in the server (PLUG-78). selenium-flow ships none and needs none. It gets the extension
   with the release, and `rules/list` answers it with `[]`.
4. **A vendor extension, `io.kubed/rules`**, shaped like the skills and agents extensions: list and
   get methods for a client that applies rules, and the bodies as plain resources (RUL-15 to
   RUL-18).

My calls, for Dr K to check:
5. **A plugin's rules are its `rules/**/*.md`,** the layout the plugins that ship rules use, and
   the depth Claude Code reads `.claude/rules/` at. A rule in a subfolder is named by its folders, as
   a command is (RUL-2, RUL-6). `.claude/rules/` is a project's folder, not a plugin's, and the
   plugin layer reads no dot folder. No manifest field is read: Claude Code strips one, and no
   format agrees on its shape.
6. **Read any harness's keys.** One trigger is worked out from `trigger`, `alwaysApply`, a glob
   key, and the description. No header means always on, as Claude Code and AGENTS.md mean. The
   globs come from `globs`, `paths`, `glob` or `applyTo`, as a list or a comma string (RUL-4,
   RUL-5). The file reads as written, and the entry carries both the normalised fields and the
   verbatim `frontmatter`.
7. **A clash skips the rule, never the plugin.** An agent clash does the same; refusing a whole
   plugin over one rule is out of proportion (RUL-9).
8. **`rules/get` exists.** It mirrors `skills/get`: it answers for a rule that a listing leaves
   out, and it costs one handler (RUL-18).
9. **`rules/list` ignores `local`.** A Claude Code plugin can't carry rules, so a local install
   never brings them, and hiding them under `local` would leave a Claude Code client with no rules
   at all (DLV-19).
10. **Folders and indexes, as prompts and agents have.** `rule://<namespace>/_index.json` lets a
    reader behind a proxy that refuses unknown methods find the rules (RUL-10). agentgateway refuses
    them today ([#82](https://github.com/kubed-io/quick-mcp/issues/82)).
11. **A YAML null is an absent key, and an unquoted glob is a skip.** Cursor writes `description:`
    with nothing after it, and that rule still serves. `globs: **/*.ts` is not YAML, since `*`
    starts an alias, so its header does not parse and the rule is skipped with a warning.
    Antigravity's own docs say to quote a leading `*`, and kb's authors control their rules
    (RUL-3).
12. **A namespace's folder is its whole namespace,** as for prompts: `rule://grafana/loki` is a
    folder, and `rule://grafana` is one only when a plugin under exactly `grafana` serves a rule.
    Clients discover rules through `rules/list`; the index is for browsing (RUL-10).
13. **No size cap on the server.** A client budgets what it puts in front of a model (see *The
    client*).

## The client

Rules do nothing until a client applies them. Claude Code has no native support for rules over MCP,
so the first client is talent-show's **kb-agents** mod. It already reads mcp-kb's `agents/list`
through the same options (`url`, `library`, `categories`, `tags`) and auth, and it already scans
Bash commands for `skill://` addresses. Extending it adds no new mod, settings block or sign-in.

- **At `session.start`**, it calls `rules/list` once with the view's options and compiles each glob
  rule's patterns. It reloads the list when it reloads agents (`/kb-agents`, and before the token
  expires).
- **`classic.SessionStart` and `classic.SubagentStart`** return `additionalContext` (the harness
  reference: `prompt.compose` reaches no `--agent` session or subagent) with:
  - each `always_on` rule's body, without its frontmatter, read with `resources/read`, up to a
    budget of 16 KiB in name order. Past the budget, a rule goes in as one line: its address and
    description;
  - one list of the `model_decision` rules: `<address>: <description>`, under one heading that
    says to read a rule when its description fits the task.
- **`prompt.context`** may be the better carrier for always-on rules: Anthropic's own
  `mods/agents-md` adds AGENTS.md through it, as an instruction file beside CLAUDE.md. The build
  tests whether it reaches `--agent` sessions and subagents. If it doesn't, the two `classic` events
  stay.
- **`classic.PostToolUse`** for `Read`, `Write`, `Edit`, `MultiEdit`, `NotebookEdit`, `Glob`,
  `Grep` and `Bash`. It takes the paths the call touched:
  - `file_path`, `notebook_path` and `path` from a file tool;
  - `pattern` when it holds a `/` or an extension;
  - a Bash command's tokens that look like a path.

  It matches them against the glob rules not yet hinted in this session, or in this subagent, using
  `agent_id`. For each match it returns `additionalContext` of one line:
  ``<path> is covered by the rule <address>: <description>. Read it before you change the file.``
  The rule is then marked as hinted.
- **`manual` rules** are never injected. `/kb-agents rules` lists every rule the session took and
  prints a `manual` one's body on request.
- A path is matched relative to `$CLAUDE_PROJECT_DIR`, and one outside it by its absolute form. The
  matcher takes Claude Code's syntax: `**`, `*`, `?`, and brace expansion.
- The mod writes nothing to the workspace.

An Antigravity client can take rules the same way through its hooks, or install them with an
Antigravity bundle (BND-14). Which one is for the Antigravity bundle round to decide. Tested live in
the `agy` CLI 1.5.22 (2026-12-03):
- an installed plugin's `always_on` rules and `rules/AGENTS.md` are inlined;
- its `model_decision` rules are listed by path and description;
- plugin rules count toward the 20,000-token rules budget;
- **a `glob` rule never fires,** for a plugin or the workspace, on any read, edit, create or
  `@file` mention;
- **a `manual` rule can't be reached.**

So in the CLI, even native rules need a hook-based client for the `glob` and `manual` triggers, as
Claude Code does.

## The epic's parts, in order

| # | Repo | Part | Requirements |
|---|---|---|---|
| 1 | quick-mcp | Names: prompts and agents at `prompt://` and `agent://` | PLUG-77 |
| 2 | quick-mcp | Rules as a plugin kind: found, read, normalised, served as `rule://` with folders and indexes, rewritten, viewed, clashes | RUL-2 to RUL-14, PLUG-78, GW-12, TEL-28 |
| 3 | quick-mcp | The `io.kubed/rules` extension and the listings | RUL-15 to RUL-18, DLV-18, DLV-19 |
| 4 | talent-show | kb-agents applies rules in Claude Code | *The client* above |
| 5 | mcp-kb | The first rules in kb's libraries, and the kb docs that name `rule://` | kb's own spec |

- Parts 1 to 3 are the epic's sub-issues in quick-mcp, run in that order by the agent flow. Part 1
  goes first so that rules land in a family that is already singular.
- The epic cuts an rc after part 3. The upstream-release flow then opens the "Upgrade `kubed-mcp`"
  issue in mcp-kb and selenium-flow, and each adapts to the rename there.
- Part 4 is outside the agent flow, which runs only quick-mcp, mcp-kb and selenium-flow. It is
  built and tested against the rc.
- Part 5 is content: which rules kb ships first is Dr K's choice. The live check wants one rule of
  each trigger.
- BND-13 and BND-14 are built with the bundles rounds (#42, #104), not here.

## The live check

On the rc, through mcp-kb with part 5's rules and a Claude Code session running part 4:
- `rules/list` with no view lists every rule, and a library view lists only that library's.
- The session's first prompt carries the always-on rule's text, and so does a subagent's start.
- Opening a matching file gives the hint once, and a second file gives nothing more.
- A `cat` of a matching file in Bash gives the hint too.
- A `manual` rule is never in context until `/kb-agents rules` names it.
- `resources/read` of `rule://…` through agentgateway works with the prefix. `rules/list` through
  it fails until agentgateway 1.8, so the mod uses its in-cluster `url`, as for agents.
- The old `prompts://` and `agents://` addresses miss, and kb's instructions name only
  `prompt://` and `agent://`.

## Not now

- **A manifest `rules` field.** Claude Code strips it, and the formats disagree on its shape.
- **`notifications/rules/list_changed`.** No other kind sends one; a client reloads with its agents.
- **Rules from a server's own code** (`mcp.rule(...)`). Only plugins have rules, and no server has
  asked.
- **Matching on the server.** A server has no workspace to match against (the objection raised in
  #771), so matching stays with the client.
- **A proposal upstream.** Once this has run for a while, the extension is a candidate for an SEP.
  The Progressive Disclosure WG's groups are the nearest work to align with.
