# Serving plugins

To serve skills, commands, agents and rules from your server, put them in a plugin folder and call
`mcp.add_plugin`. This page shows the folder, what each kind becomes over [MCP][], and how to serve
plugins that live somewhere other than your package. The exact rules are the
[plugins](plugins), [skills](skills) and [rules](rules) spec areas.

## The folder

A plugin is laid out as [Claude Code][] reads one. Each kind has its own folder, and a plugin needs
only the ones it uses:

```text
plugin/
  .claude-plugin/plugin.json      optional: name, description, version
  skills/release-notes/SKILL.md
  commands/changelog.md
  agents/reviewer.md
  rules/markdown-style.md
```

```python
from pathlib import Path

mcp.add_plugin(Path(__file__).parent / "plugin")
```

`add_plugin` reads the whole folder before it serves anything. If something is wrong with the
plugin as a whole, it raises `PluginError` and nothing from it is served. A single file it can't
use is skipped with a warning in the log, and the returned `Plugin` lists it in `skipped` with the
reason.

## What each kind becomes

On a server named `docs`, the folder above serves:

| Kind | Served as | Listed by |
|---|---|---|
| `skills/release-notes/SKILL.md` | the resource `skill://docs/release-notes/SKILL.md` | `resources/list`, or `skills/list` for a client of the [Skills extension][] |
| `commands/changelog.md` | the prompt `changelog`, also readable at `prompt://docs/changelog.md` | `prompts/list` |
| `agents/reviewer.md` | `agent://docs/reviewer.md` | `agents/list` |
| `rules/markdown-style.md` | `rule://docs/markdown-style.md` | `rules/list` |

Every address reads for every client. What `resources/list` shows by default is the skills alone;
[Reaching every client](Reaching-Every-Client) says how a client or your config adds the other
kinds.

### Skills

A skill is a folder with a `SKILL.md` whose frontmatter has a `name` and a `description`, as in
[Agent Skills][]. The other files in the folder are served beside it: `template.md` next to the
skill above reads at `skill://docs/release-notes/template.md`.

### Commands

A command becomes a prompt a person picks in their client. Its frontmatter needs a `description`,
and it may declare `arguments`, which the body uses as `{{ name }}`:

```markdown
---
description: Draft a changelog line for a change.
arguments:
- name: change
  description: What changed, in a few words.
  required: true
- name: section
  default: Added
---
Write one changelog line under {{ section }} for this change: {{ change }}
```

`prompts/get` with `change` set to `export to CSV` returns "Write one changelog line under Added
for this change: export to CSV". Leaving out a required argument fails with
`Missing required arguments: change`. A command file with no frontmatter is skipped. A command in
`commands/db/migrate.md` is the prompt `db_migrate`.

### Shared sections

A section several commands or skills share lives in one file, included on a line of its own:

```markdown
---
description: Review a diagram.
---
@${CLAUDE_PLUGIN_ROOT}/prompts/review-brief.md

Review the diagram the person names.
```

Claude Code reads the brief in when it loads the command, and the server does the same when it
reads the plugin, so a client over MCP gets the brief's text in that line's place. In a `SKILL.md`,
`@${CLAUDE_SKILL_DIR}/<path>` names a file from the skill's folder. Only one level is read in, and
a line inside a code fence stays as written, so a skill can still show the syntax.

### Agents

An agent file is Markdown with a `description` in its frontmatter, as Claude Code writes a
subagent. Its `name` is the frontmatter's `name`, else the file name. A client that implements the agents extension lists them with `agents/list`
and reads each at its `agent://` address.

### Rules

A rule is guidance a client loads into an agent's context: always, or when the agent touches a file
it covers. The frontmatter of Claude Code (`paths:`), [Cursor][] (`alwaysApply:`, `globs:`),
[Copilot][] (`applyTo:`) and [Antigravity][] or [Windsurf][] (`trigger:`, `globs:`) all work:

```markdown
---
paths:
- "**/*.md"
---
Write one sentence per idea. Link a tool the first time you name it.
```

`rules/list` gives each rule one trigger, `always_on` or `glob`, and its globs, whatever format it
was written in. A rule that would load only when the agent judges it relevant is a skill, and one a
person names is a command: such a file is skipped with a reason saying which to write.

## Plugins from somewhere else

A path, or a `file://` URL, needs nothing more. For any other place, register a loader: an object
with the schemes it answers and a `materialise` method that returns a local folder. This one serves
`shelf://<name>` from a folder of plugins:

```python
SHELF = Path(__file__).parent.parent / "shelf"


class ShelfLoader:
    """Serves shelf://<name> from a folder of plugins."""

    schemes = ("shelf",)

    def materialise(self, address: str) -> Path:
        return SHELF / address.removeprefix("shelf://")


mcp.add_loader(ShelfLoader())
mcp.add_plugin("shelf://writing", namespace="writing")
```

A loader for git or [WebDAV][] clones or downloads into a folder and returns it. A distribution can
also register a loader in the `loaders.mcp.kubed.io` entry-point group, and the server builds it the
first time an address needs its scheme.

`namespace` puts the plugin's skills under its own name, `skill://writing/style-guide/SKILL.md`,
and prefixes its prompt and agent names with `writing_`. Two plugins added under one namespace are
served as one. A second one that would serve an address the first already serves is refused,
naming the plugin that has it.

---

See also: [Getting started](Getting-Started) · [Reaching every client](Reaching-Every-Client) ·
[plugins](plugins) · [rules](rules)

[Agent Skills]: https://agentskills.io/
[Antigravity]: https://antigravity.google/
[Claude Code]: https://code.claude.com/docs/en/overview
[Copilot]: https://github.com/features/copilot
[Cursor]: https://cursor.com/
[MCP]: https://modelcontextprotocol.io/
[Skills extension]: https://modelcontextprotocol.io/extensions/skills/overview
[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
[Windsurf]: https://windsurf.com/
