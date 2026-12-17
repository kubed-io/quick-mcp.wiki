# Rules

How the plugin layer serves a plugin's rules. A rule is a short Markdown file of guidance that a
harness loads into an agent's context: always, or when the agent touches a file it covers. A rule
the agent reads when it judges it relevant is a skill, and one a person names is a command. Every
registered plugin that ships rules has them served, with no code in the server. They are served as
`rule://` resources, and listed through the `io.kubed/rules` extension for a client that applies
them. This area covers what a rule is, how it is read, its address, the extension's two methods,
and what a client does with what it lists.

## Use cases

- A library of plugins ships `rules/yaml-style.md`, scoped to `**/*.yaml`. Every server that adds
  the plugin serves it, and a hook in the client hints at it the first time the agent opens a YAML
  file.
- A plugin's `rules/AGENTS.md` is always on: a client puts its text in every session and subagent
  it starts, with nothing written to the workspace.
- A rule meant to load when relevant is written as a skill, and one a person names as a command. A
  rule file in either shape is skipped with a reason that says so.
- A rule written for Claude Code (`paths:`), Antigravity or Windsurf (`trigger:`, `globs:`), Cursor
  (`alwaysApply:`) or Copilot (`applyTo:`) is served from the same folder and listed with one
  normalised trigger and glob list, while its file reads as written. A `trigger` other than
  `always_on` or `glob` skips the rule.
- A request's view (PLUG-53) scopes rules as it scopes skills: a library, a category or a tag lists
  and reads only the rules of the plugins it admits.
- A server whose plugins ship no rule still declares the extension, and `rules/list` answers with
  an empty list.

## Neighbours

**RUL-1.** The rules are `kubed.mcp.rules`: a rule's model, its reading and its
entry. Loading a plugin, its namespace, the view, the build and the rewriters are
the [plugin layer](plugins.md)'s (PLUG-2 to PLUG-76). Rules follow them as the other kinds do, and
this area says only what is particular to a rule. What `resources/list` shows, and what each
`X-MCP-Via` lists, is [delivery](delivery.md)'s (DLV-18, DLV-19). A gateway prefix is the
[gateway](gateway.md)'s (GW-12). Matching a
path against a glob, and putting a rule in front of a model, are the client's (see *For a client*).

## Finding rules

**RUL-2.** A plugin's rules are the `*.md` files at any depth in its `rules/` folder,
when that is a folder inside the plugin's root, in path order, as Claude Code reads `.claude/rules/`
and as plugins that ship rules lay them out. A dot folder or dot file below `rules/`, and a file that
resolves outside the root, are silently not rules, with no note and no warning. A manifest has no `rules`
field, and one it sets is ignored (PLUG-11). A `rules/` folder that cannot be listed is noted as
PLUG-36 says, and the rest of the plugin serves.

**RUL-3.** A rule file is Markdown with an optional YAML frontmatter header, opened
and closed as a command's is (PLUG-23). A file with no header, or an empty one, is a rule with no
keys. A file that starts with a byte-order mark has no header, since its first line is not `---`:
the whole file is the body, and the rule is served always on. A command or an agent that starts
with one is skipped instead. A key whose value is null, as in `description:` with nothing after
it, counts as absent. A header that is not valid YAML, such as an
unquoted `globs: **/*.ts`, does not parse. A file is
skipped, with the warning `rule <path> is skipped: <reason>` and an entry in `Plugin.skipped`
(PLUG-44), when:
- it cannot be read as UTF-8;
- its header is not terminated, its YAML does not parse, or it is not a mapping;
- its header does not survive a trip through JSON;
- its trigger, globs or description break RUL-4 to RUL-7;
- its name is not usable (RUL-6);
- its address is its folder's index (SKL-11), as `rules/_index.md` would be.

The plugin's other rules are unaffected.

## What a rule says

**RUL-4.** Every rule has one trigger: `always_on` or `glob`. It is the first of these that
applies:

1. `trigger`, a string, lowercased, when it is `always_on` or `glob`.
2. Any other `trigger` skips the rule. `model_decision` is a skill:
   `trigger 'model_decision' is a skill: write it as one`. `manual` is a command:
   `trigger 'manual' is a command: write it as one`. The value in these two is the lowercased one.
   Any other value is shown as written: `trigger '<value>' is not always_on or glob`.
3. `alwaysApply: true` gives `always_on`.
4. A glob list that is not empty (RUL-5) gives `glob`.
5. `alwaysApply: false` with no globs skips the rule: it is a skill when the rule has a description
   (RUL-7), `alwaysApply false with no globs is a skill: write it as one`, and a command when it has
   none, `alwaysApply false with no globs is a command: write it as one`.
6. Otherwise `always_on`. A file with no header, `rules/AGENTS.md` among them, is always on, as
   Claude Code loads a rule with no `paths` at launch.

A `glob` rule with no glob is skipped: `trigger glob needs globs`. Writing a rule for a harness
with other triggers is the bundle's (BND-14).

**RUL-5.** A rule's globs come from the first key present of `globs`, `paths`, `glob`
and `applyTo`. A string is split on `,`, and a list must hold only strings. Each pattern is trimmed,
an empty one is dropped, a repeat is dropped, and the order is kept. A value of any other type skips
the rule: `<key> is not a string or a list of strings`. The patterns are passed on as written, with
no expansion and no check of their syntax. A pattern is relative to the root of the client's
workspace. A rule whose trigger is not `glob` keeps its globs in its frontmatter, and its listed
globs are `[]`.

**RUL-6.** A rule's name is the folders between `rules/` and its file, then its
file's stem, joined with `_`, as a command's is (PLUG-37): `yaml-style` for `rules/yaml-style.md`,
`AGENTS` for `rules/AGENTS.md` and `go_style` for `rules/go/style.md`. It sits under the namespace
as a prompt's does (PLUG-17, PLUG-63): alone under the server's own name, and `<first segment>_`
before it under another namespace. A frontmatter `name` is not read. Every segment must be a usable
name (PLUG-15), else the rule is skipped: `rule name '<name>' is not a usable name`.

**RUL-7.** A rule's description is its frontmatter `description` when that is a
string that is not blank, its whitespace collapsed. Otherwise it is the first `# ` heading of the
body, below the header, outside a code fence. Otherwise the rule has none. A `description` that is not a string skips
the rule: `description is not a string`.

## Serving

**RUL-8.** Each rule is the resource `rule://<namespace>/<path>`, `<path>` its file's
path below `rules/`: `rule://grafana/yaml-style.md`, `rule://grafana/go/style.md`. The address is percent-quoted as a skill's URI is (PLUG-66),
with `/` kept. It reads as the file as served (PLUG-56), `text/markdown`, with its frontmatter kept.
A rule's file is a text file of its plugin, so the rewriters see it (RUL-13).

**RUL-9.** An address and a name are claims, as an agent's are (PLUG-64, PLUG-66).
Within one plugin the first rule in path order keeps a name, and a later one is skipped as PLUG-18
skips a command, naming both files: `rules/go/style.md` (`go_style`) wins over `rules/go_style.md`.
Across plugins, the first plugin in a set to serve a rule's address or name keeps it. A later plugin's rule that takes
either is skipped, with the warning `rule <name> is already served by plugin <owner>` and an entry
in `skipped`. The plugin is never refused for it. So `grafana/loki` and `grafana/k6`, both shipping
`rules/yaml.md`, have different addresses, `grafana_yaml` is one name, and the second plugin in the
set does not serve its `yaml`.

**RUL-10.** Every folder a rule sits in is a directory resource with its children and its two index
files, as a folder of prompts is (PLUG-68): `rule://<namespace>` and each leading part of it are
folders when a plugin under that namespace serves a rule (RUL-19). A folder's row is described as
`A folder of rules in <namespace>`, a leading part's as PLUG-80 says. A rule's row has the rule's name,
its description, and `text/markdown`. In its folder's `_index.json` and in
`resources/directory/read`, the row's `_meta["io.kubed/rule"]` holds the rule's `name`, `trigger`,
`globs`, and `description` when it has one. A reader that cannot call `rules/list` finds a
namespace's rules by reading `rule://<first segment>/_index.json` and descending (RUL-19).

**RUL-19.** Rule folders follow PLUG-79 to PLUG-81: every leading part of a namespace is a folder,
so `rule://grafana` is one when a plugin under `grafana` or below it serves a rule. A reader finds a
first segment's rules from `rule://<first segment>/_index.json`, descending. `rules/list` stays how
a client finds rules (RUL-17, DLV-19). A rule's address takes no query (PLUG-82).

**RUL-11.** A rule's file reads by its exact address in every mode, under the request's
view (PLUG-54). It is in `resources/list` only as DLV-18 says.

**RUL-12.** `Plugin` has two more fields:
- `rules`, the `rule://` address of each rule served in its set, in name order;
- `components.rules`, `rules` when the plugin has a `rules/` folder, else none.

`read_plugin` reads no rule file, as it reads no file of any kind (PLUG-44).

**RUL-13.** The rewriters see each rule's file, with `Site.kind` `rule` and `Site.uri`
its address (PLUG-57). A rewrite after which the file no longer reads as a rule, or reads under
another name or trigger, fails that rule for that view, as PLUG-59 fails a skill. `to_mcp_form`
(PLUG-60) writes `${CLAUDE_PLUGIN_ROOT}/<path>` and a qualified skill name in a rule as it does in a
command, so a rule names a skill by its `skill://` address.

**RUL-14.** `rule://` is reserved as PLUG-72 reserves the plugins' other schemes. Once
the server has a plugin, `mcp.resource` refuses it, and a server that has its own resource under it
cannot serve its first plugin.

## The rules extension

**RUL-15.** Once a server has a plugin, whatever its plugins hold, it declares
`io.kubed/rules` with `{}` and binds `rules/list` and `rules/get`. FastMCP declares it on
`server/discover`, and `AdvertiseLegacyExtensions` (SKL-22) adds it to a legacy `initialize`. The
methods answer any caller. A server with no plugin binds neither, and both fail with
`Method not found`. No `notifications/rules/list_changed` is sent.

**RUL-16.** A rule's entry is:

| Field | Value |
|---|---|
| `uri` | its address (RUL-8) |
| `name` | its name (RUL-6) |
| `description` | its description (RUL-7); absent when it has none |
| `trigger` | its trigger (RUL-4) |
| `globs` | its globs (RUL-5) when its trigger is `glob`, else `[]` |
| `frontmatter` | the header as written, `{}` with none |
| `digest` | `sha256:` and 64 lowercase hex characters, over the bytes `resources/read` returns |
| `size` | the number of those bytes |

The trigger, the globs and the description are read from the file as served, after the rewriters.

**RUL-17.** `rules/list` returns `{"resultType": "complete", "ttlMs": 0,
"cacheScope": "private", "rules": [...]}`, an entry for each rule the request's view admits, sorted
by `uri`. It has one page: any `cursor` fails with `-32602` and `Invalid rules cursor`. Which rules
it lists in each mode is DLV-19's.

**RUL-18.** `rules/get` takes a required, non-empty `uri` and returns the same
envelope with `rule`, the entry. It answers for every rule the view admits, listed or not. A `uri`
that is no rule's, as GW-4 leaves it, a folder's or an index's included, fails with `-32602`,
`Unknown rule URI: <uri>`, and `data: {"uri": <uri>}`. Each result is a deep copy.

## For a client

This section states no rule that the rows above don't. It describes what a client of the extension
does with an entry, so that every kubed client applies a rule the same way:

| Trigger | When it reaches the model | What it gets |
|---|---|---|
| `always_on` | at the start of every session and every subagent | the body, without its frontmatter |
| `glob` | the first time in a session that a tool touches a path one of its globs matches | one line: the path, the address, and the description when there is one |

- A path is matched relative to the workspace root. A path outside the root is matched by its
  absolute form, so only a pattern that starts with `**/` can match it.
- A tool touches a path it reads, writes or edits, a path a search names, or a token of a shell
  command that names a file.
- Each rule is put in front of the model once per session, and once per subagent.
- A client reads the body by its address with `resources/read` when it needs it, and never writes a
  rule to the workspace.
