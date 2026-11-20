# Plugins

How a server serves material: it registers a plugin, and this layer reads it and serves it. A
loader turns an address into a local folder; the folder is read as a Claude plugin, its manifest
first; and each kind it ships is served by one set of rules: skills as `skill://` resources, commands
as MCP prompts, agents through the agents extension. This area covers `kubed/mcp/plugins.py`,
`prompts.py` and `agents.py`, and `QuickMCP.add_plugin`, `add_loader` and `plugins`.

## Use cases

- A server ships one plugin folder in its wheel and serves it with `mcp.add_plugin(PLUGIN_DIR)`: each
  skill at `skill://<server>/<name>/SKILL.md`, its commands as prompts, its agents on `agents/list`.
- A server that serves one embedded skill adds its plugin with no namespace, and the skill is
  `skill://<server>/<name>/SKILL.md`: there is no root.
- A server that serves many plugins registers a loader for its own scheme, a git or WebDAV one, and
  adds each plugin under a namespace it chooses, `add_plugin(address, namespace="grafana")`.
- Two plugins added under one namespace serve as one; a second skill at an address already served is
  refused, naming the plugin that holds it.
- A published manifest names a component path outside its plugin; the path is dropped with a
  warning, and the rest of the plugin serves.
- A person picks a command in a host's prompt picker, fills in its arguments and sends it.
- A host that implements the agents extension lists a server's agents and runs one as a subagent.

## Neighbours

**PLUG-1.** How a skill is loaded, listed, read and offered through the Skills extension is the
[skills](skills.md) area's (SKL-2 to SKL-23), and `AdvertiseLegacyExtensions` is SKL-22. `QuickMCP`
itself is the [app](app.md)'s. A loader for a scheme other than `file`, and which plugins a server
adds under which namespace, belong to that server.

## The API

**PLUG-2.** `mcp.add_plugin(address, *, namespace=None)` takes a string or a path, picks the loader
by the address's scheme (PLUG-7), reads the folder it materialises (PLUG-10 to PLUG-14), serves every
kind the plugin ships, and returns the registered `Plugin`.

**PLUG-3.** A plugin that does not load is refused with a `PluginError`, a `ValueError`, whose message
is `plugin <address> is not served: <reason>`. It is refused when no loader answers its scheme, its
loader fails, its folder is not a folder, its manifest is refused (PLUG-11) or it would serve
something already served (PLUG-18). Everything is read and checked before anything is served, so a
refused plugin serves nothing and is not in `mcp.plugins`.

**PLUG-4.** `mcp.plugins` is the registry: a tuple of the plugins the server serves, in the order they
were added.

**PLUG-5.** A `Plugin` is a frozen dataclass:

| Field | Value |
|---|---|
| `name`, `description`, `version` | from the manifest (PLUG-11) |
| `root` | the folder the loader materialised |
| `components` | a `Components`: the paths each kind is read from, `skills`, `commands` and `agents`, root-relative with `.` for the root, and the `notes` (PLUG-14) |
| `address` | the address as given, a path as its string |
| `namespace` | the namespace as served, the server's name unless the caller named one (PLUG-15) |
| `skills` | the `skill://` URI of the `SKILL.md` of each skill served |
| `prompts`, `agents` | the names served |

`read_plugin(root)` returns the first five fields from a folder, with no namespace and nothing served.

## Loaders

**PLUG-6.** `PluginLoader` is a `Protocol`: `schemes`, a tuple of the address schemes it answers, and
`materialise(address) -> Path`, a local folder holding the plugin. A loader fetches and does nothing
else: the folder is read by this layer, never by a loader. A loader that raises `PluginError`,
`OSError` or `ValueError` refuses the plugin with the exception's message as the reason; any other
exception propagates.

**PLUG-7.** An address's scheme is what precedes its `://`, compared in lowercase. An address with
none, a bare path included, is a `file` address.

**PLUG-8.** `LocalLoader` answers `file`. It takes a path, or a `file://` URL whose host is empty or
`localhost`, and serves the folder where it is, with no copy and no extra dependency. A URL naming
another host is refused, and so is a path that is not a folder: `<path> is not a folder`.

**PLUG-9.** `mcp.add_loader(loader)` registers a loader for each of its schemes. `LocalLoader` is
always registered. A loader naming no scheme, or a scheme that already has one, is refused with a
`ValueError`. An address whose scheme has no loader is refused with the reason
`no loader for <scheme>:// addresses: register one with mcp.add_loader()`.

## The manifest

**PLUG-10.** A plugin's manifest is the first of `.claude-plugin/plugin.json` and `plugin.json` that is
a regular file inside the plugin's root once resolved: one that is a symlink out of the root is not
read. A plugin with no manifest is read from the conventions alone (PLUG-13) and named by its folder.

**PLUG-11.** A manifest that is not readable JSON, or not a JSON object, refuses the plugin, and so does
a `skills`, `commands` or `agents` that is not a string or a list of strings, naming the field; a
`commands` object map is PLUG-13's. `name`, `description` and `version` are read when they are
strings; `name` falls back to the folder's name when it is not a usable name (PLUG-15). Every other
field is ignored.

**PLUG-12.** A component path is published content, never trusted as a path. It loses a leading `./`
and a trailing `/`, and `.` or `./` names the root. A path that is empty, absolute or holds a `..`
segment is dropped, noted `<field> path '<path>' leaves the plugin root`, and the field's other paths
are kept. A path that does not start with `./` is kept and noted
`<field> path '<path>' does not start with ./`. A path given twice is read once.

**PLUG-13.** A kind the manifest declares is read from the paths it declares and nothing else; a kind it
does not declare is read from its conventional folder, `skills/`, `commands/` or `agents/`, when that is
a folder inside the root. `skills` paths are folders; `commands` paths are folders or `.md` files;
`agents` paths are `.md` files, and any other is dropped, noted `agents entry '<path>' is not a .md
file`. A `commands` object map is noted `commands object map is not served` and serves no command.

**PLUG-14.** A note says what the manifest or the folder got wrong without failing the plugin. Each
note is logged once, as a warning `plugin <name>: <note>`, when the plugin is added, and kept in
`Plugin.components.notes`.

**PLUG-36.** A commands or agents folder that cannot be listed, a `PermissionError` on NFS for one, is
a note, `<kind> entry '<path>' cannot be listed: <error>`, logged once as PLUG-14's warning, and that
entry serves nothing. The rest of the plugin is served, the other kinds and the other entries of that
kind included: no folder that cannot be listed stops the plugin, or the server, from loading.

## Namespaces

**PLUG-15.** A namespace of None is the server's own name, the `name` its `QuickMCP` was built with:
a plugin added with none is the server's own, and its skills are named folders under
`skill://<server>`. There is no root: a skill is always a named folder under a namespace, and an
empty or blank namespace (`""`, `" "`, `/`) is refused with a `ValueError`. Any other namespace is
the caller's choice, such as a library, and loses its leading and trailing `/`. Each `/` segment of a
namespace must be a usable name, which is not `.` or `..`. A usable name is one non-empty token with
no whitespace, no control or other invisible character, no `/` and no `@`. A namespace that breaks
this, the server's name included when it is the default, is refused with a `ValueError`, before
anything is read.

**PLUG-16.** A skill is served at `skill://<namespace>/<path>/SKILL.md`, where `<path>` is the
folders from the skills folder it was found in down to its own, the skill's folder last (PLUG-19). So
on a server named `selenium-flow`, `skills/lint/` is `skill://selenium-flow/lint/SKILL.md` by default,
`skill://kit/lint/SKILL.md` under `kit`, and
`skills/tools/lint/` is `skill://selenium-flow/tools/lint/SKILL.md`. A declared skills folder that is
a skill itself is its own name. A skill's sections, resources and helpers are files in its own
folder, read through its `SKILL.md`.

**PLUG-17.** A prompt's and an agent's name is its own under the server's name: a
host already reads both from one server. Under any other explicit namespace it is prefixed with the
namespace, its `/` written `_`, and a `_`: `greet` under `kit` is `kit_greet`. Two plugins under the
server's name share prompt and agent names, and a name both serve clashes (PLUG-18).

**PLUG-18.** Plugins added under one namespace merge: their skills, prompts and agents are served side
by side. A skill URI, a prompt name or an agent name that an earlier plugin serves refuses the new
plugin (PLUG-3), with the reason `<what> is already served by plugin <name>`. Within one plugin the
first is served and a later one with the same URI or name is skipped, with a warning. For a prompt or
an agent the warning names both files: `agent <name> is already served by <first path>; <second path>
is skipped`, and likewise `prompt <name> ...`.

## Skills

**PLUG-19.** A plugin's skills are, in each of its skills folders, every folder holding a `SKILL.md`,
in path order. A skill owns everything under its folder, so no folder below one is searched, and a dot
folder is never searched. A declared skills path that is not a folder inside the root is noted
`skills entry '<path>' is not a folder in the plugin`.

**PLUG-20.** Each skill is loaded strictly with `load_skill` (SKL-5): one FastMCP refuses is not
served, with an error naming its folder and the reason, and the rest of the plugin is served. The
skills a plugin serves are one catalogue, keyed by their paths (PLUG-16), served with `serve()`
(SKL-4). A plugin that serves no skill adds no provider, so on its own it brings no Skills extension.

## Commands as prompts

**PLUG-21.** A plugin's command files are the `*.md` files directly in each of its commands folders,
in name order, and each `.md` file its manifest lists. Subfolders are not read. A listed file that is
not a regular file inside the root is noted `commands entry '<path>' is not in the plugin`, and a
listed folder that is not a folder inside it `commands entry '<path>' is not a folder in the plugin`.
A file in a folder that resolves outside the root is not read.

**PLUG-22.** A command is served as an MCP prompt named by its file name without `.md` (PLUG-17). A
file whose name is not a usable name is skipped, with a warning.

**PLUG-23.** A command file is YAML frontmatter and a body. The header opens only on a first line that
is exactly `---`, trailing whitespace allowed, and ends at the next such line, so a `---` inside a
value is no end. The keys read are `description`, its whitespace collapsed and none when empty, and
`arguments`: a list of mappings, each with a `name` and optionally `description`, `required`
(default false) and `default`. Every key is kept as authored on the prompt, `FilePrompt.frontmatter`,
the invocation keys Claude Code reads (`disable-model-invocation`, `user-invocable`,
`argument-hint`) included; the MCP prompt ignores them.

**PLUG-24.** A placeholder is `{{ name }}`, spaces optional, `name` being a letter or `_` and then
letters, digits or `_`. Single braces are text, so `${param}` and a JSON example render as written.

**PLUG-25.** A command file is skipped, with a warning `prompt <path> is skipped: <reason>`, when it
cannot be read as UTF-8; it has no frontmatter or an unterminated one; its YAML does not parse or is
not a mapping; `arguments` is not a list, or an item is not a mapping with a name; an argument is
both `required` and has a `default`; or its body has a placeholder no argument declares
(`placeholders with no argument: <names>`). The plugin's other commands are unaffected.

**PLUG-26.** A prompt renders as one user text. A value of None or `""` counts as not given. A
placeholder renders as the given value, else the argument's default, else the empty string. A
required argument not given fails with `Missing required arguments: <names>`.

## Agents

**PLUG-27.** Once a server has a plugin, whatever its plugins hold, it declares
`io.modelcontextprotocol/agents` with `{"listChanged": false}` and binds `agents/list` and
`agents/get`. FastMCP declares it on `server/discover`, and `AdvertiseLegacyExtensions` (SKL-22) adds
it to a legacy `initialize`. The methods answer any caller. A server with no plugin binds neither:
they fail with `Method not found`. No `notifications/agents/list_changed` is sent.

**PLUG-28.** A plugin's agent files are the `*.md` files directly in its `agents/` folder, in name
order, or the `.md` files its manifest lists, noted as commands' are (PLUG-21). An agent is never a
resource, a prompt or a tool: the server serves definitions, and the host runs them.

**PLUG-29.** An agent file is skipped, with a warning `agent file <path> is skipped: <reason>`, when it
cannot be read as UTF-8; it has no frontmatter, one whose YAML does not parse, or one that is not a
non-empty mapping; its frontmatter does not survive a trip through JSON; its `name` is not a usable
name (PLUG-15); or it has no non-empty string `description`.

**PLUG-30.** `agents/list` returns `{"resultType": "complete", "ttlMs": 0, "cacheScope": "private",
"agents": [...]}`, a card for every agent of every plugin, in name order: `name` (PLUG-17);
`description`, its whitespace collapsed; and `capabilities`, the frontmatter's when it is a list of
strings, else `[]`. It has one page: any `cursor` fails with `-32602` and `Invalid agents cursor`.

**PLUG-31.** `agents/get` takes a required, non-empty `name` and returns the same envelope with:

| Field | Value |
|---|---|
| `agent` | the name |
| `instructions` | the body, its line endings `\n`, stripped; absent when blank |
| `modelRoutingHint` | from `model` (PLUG-32); absent when none applies |
| `tools` | always `[]`: the extension allows only the answering server's tools, and an agent's are the host's to grant |
| `_meta` | `{"io.kubed/agent": {"frontmatter": …, "skills": {…}}}` (PLUG-33) |

An unknown name fails with `-32602`, `Agent not found` and `data: {"reason": "agent_not_found"}`.
Each result is a deep copy.

**PLUG-32.** `model` is lowercased and split into runs of letters and digits. The first run that is
`opus`, `sonnet` or `haiku` gives `{"role": "large"}`, `"medium"` or `"small"`, with
`"vision": false`. `inherit`, a model naming none of them, and one that is not a string give none.

**PLUG-33.** `_meta["io.kubed/agent"]` is the shape every kubed server shares. `frontmatter` is the
header as written. `skills` maps each name in the frontmatter's `skills` list that names a skill its
plugin serves to that skill's `SKILL.md` URI (PLUG-16); other names are left out, a `skills` that is
not a list of strings counts as none, and the value is `{}` when none resolve.

**PLUG-34.** An agent's instructions are its body as written. Nothing in them is rewritten.

## What is not served

**PLUG-35.** A plugin's hooks, its `.mcp.json` and `mcpServers`, its output styles, a marketplace
beside it, and any file outside its skills, commands and agents are not served.
