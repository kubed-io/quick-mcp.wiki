# Plugins and loaders: design

> **History.** Approved by Dr K on 2026-11-20 as quick-mcp's public entry point for material: a server
> registers a plugin, and the core serves it. Built on main: what it asked for now lives in the living
> spec, [plugins](../specs/plugins.md) (PLUG-1 to PLUG-40), [app](../specs/app.md) (APP-12) and
> [package](../specs/package.md) (PKG-9), with [skills](../specs/skills.md) (SKL-1 to SKL-23) as its
> skills part.
> **Overtaken:**
> - root namespace withdrawn (Dr K, 11-20): there is no root, an empty namespace is refused, and a skill
>   is always `skill://<namespace>/<path under skills/>/<name>/SKILL.md` (PLUG-15, PLUG-16, PLUG-17);
> - the default namespace is the server's own name, not the root (Dr K's correction, 11-20): a skill is
>   `skill://<server>/<path under skills/>/<name>/SKILL.md`, and an explicit `namespace=""` was the root, since
>   withdrawn (PLUG-15, PLUG-16). The Namespaces section below says so now;
> - a prompt's and an agent's name is prefixed `<namespace>_` under a namespace other than the server's
>   own, kb's library prefix; under the server's name it is unprefixed (PLUG-17);
> - a kind the manifest declares replaces its conventional folder, as this design says, for skills too,
>   where kb's own reader adds a declared `skills` to the conventions (PLUG-13);
> - commands and agents are read from a folder's direct `*.md` files, and a `commands` object map is
>   noted and not served: both stay with kb's switch (PLUG-13, PLUG-21, PLUG-28);
> - the agents extension is declared once a server has a plugin, whatever it holds (PLUG-27);
>   selenium-flow's "agents only with the skill" is its own `mcp.skill` switch, not a core rule;
> - a `SKILL.md` deeper than one level is no longer noted (PLUG-40 withdrawn, #76): it is silently
>   not a skill, as Claude Code passes it over (PLUG-19).
> **Built (11-23, for 0.1.1):** Layout and names, as approved by Dr K: commands and agents at any
> depth with `_`-joined names, skills one level only, usable names, the manifest's `skills` adding to
> the scan and the default-folder note (PLUG-13, PLUG-16, PLUG-19, PLUG-21, PLUG-22, PLUG-28,
> PLUG-29, PLUG-37 to PLUG-40). It overtakes the two bullets above that kept a declared `skills`
> replacing its folder and read commands and agents flat.

## Why

Both servers serve Claude-format plugins and keep the serving rules level by hand:
- listing only `SKILL.md`, with deeper files found through it;
- `_index`, `_manifest`, strict skills;
- `commands/` served as prompts;
- agents.

FastMCP doesn't do most of this for us, so it's what quick-mcp should own. A server should do one
thing: say which plugin to serve. Where the plugin comes from (a folder, git, WebDAV, HTTPS) is a
loader's job, and that is the only part a server ever has to write.

The Claude plugin layout is the standard:
- `.claude-plugin/plugin.json`;
- `skills/`, `commands/`, `agents/`;
- the component paths a manifest declares instead.

The rules are the ones already settled in the maintainer's material delivery design, its rulings and
MD-n requirements quoted here by number, and in the two servers' specs.

## The API

```python
from kubed.mcp import QuickMCP

# selenium-flow: one packaged plugin, the built-in local loader, the server's name as namespace
mcp = QuickMCP("selenium-flow", config=settings)
mcp.add_plugin(PLUGIN_DIR)

# mcp-kb (later): its own loaders, many plugins, a namespace it chooses
mcp.add_loader(GitLoader())
mcp.add_plugin("git+https://github.com/grafana/skills?ref=51d3…", namespace="grafana")
```

- **`mcp.add_plugin(address, *, namespace=None)`** returns the registered `Plugin`. It refuses one that
  doesn't load, naming the reason, and refuses a clash with what the namespace already serves.
- **`mcp.add_loader(loader)`** registers a `PluginLoader` for its schemes. `LocalLoader` is always there.
- **`mcp.plugins`** is the registry: the plugins this server serves, its marketplace (kubed-mcp design
  ruling 5).

## Loaders: transport only

```python
class PluginLoader(Protocol):
    schemes: tuple[str, ...]                     # e.g. ("file",), ("git+https", "git+ssh")
    def materialise(self, address: str) -> Path  # a local folder holding the plugin
```

- **A loader turns an address into a local folder, and that's all.** kb's `sources/` already work this
  way, and for a documented reason: "the catalogue, the URI grammar, the scoping and the traversal
  guard … only ever see a `Path`" whatever the backend.
- **`LocalLoader`** takes a path, or a `file://` address, and serves the folder in place. It's built in
  and needs no extra dependencies.
- **Loaders that live in another project** (kb's git and WebDAV) are registered with `add_loader` now.
  They become the `loaders.mcp.kubed.io` entry-point group once one is shared (ruling 7).
- **Later, only when kb's refresh needs it:** `changed()` and refresh. A refreshed plugin is swapped
  in whole and is never rewritten in place.

## Plugins: the Claude standard

A `Plugin` is read from its folder by the core, never by a loader:
- **Metadata:** `name`, `description` and `version` from `.claude-plugin/plugin.json`, falling back to the
  folder's name.
- **Components:** each kind from the paths the manifest declares, or else the conventional folder:
  `skills/`, `commands/`, `agents/`.
- **Paths outside the plugin root are dropped,** with a warning naming them. A published manifest is
  fetched content, never trusted as a path.

The manifest reader is lifted from kb's `plugins/manifest.py`, which already does all of this, under
kb's own spec.

## Layout and names (Dr K, 11-20; built 11-23)

The standard answers this, not us. There are three sources, in this order:
1. **The Claude Code plugin docs:** code.claude.com plugins, the manifest-reference and components pages.
2. **What Claude Code does locally,** proven with `--plugin-dir` on 2.1.325 (material delivery F63).
3. **The Agent Skills spec,** for skills.

On the MCP side, names follow kb's translation, which already maps local names to MCP names one for one:
- kb PLG-25 and PRM-41 to 44 for prompts;
- kb AGT-5 to 8 for agents.

| Kind | In the plugin | Claude Code, locally | MCP name | MCP address |
|---|---|---|---|---|
| skill | `skills/<name>/SKILL.md`, **one level only** (a nested `skills/g/<name>/` isn't loaded) | `<plugin>:<name>` | the skill's `name` | `skill://<namespace>/<name>/SKILL.md` |
| command | `commands/<a>/…/<stem>.md`, **any depth** | `/<plugin>:<a>:…:<stem>` | `<a>_…_<stem>` | a prompt (later also `prompts://`, #189) |
| agent | `agents/<a>/…/<file>.md`, **any depth** | `<plugin>:<a>:…:<name>` | `<a>_…_<name>` | `agents/list` and `agents/get` (later also `agents://`) |

- **The translation is `:` ↔ `_`.** Claude Code's `:` segment separator becomes `_` in MCP (kb PLG-25: `commands/db/migrate.md` is `db_migrate`). The plugin segment of the local name becomes the namespace:
  - under the server's own namespace, names carry no prefix (`build_flow`, `explorer`);
  - under another namespace they're prefixed `<namespace>_` (kb's `<library>_db_migrate`).

  A namespace has no `_`, so a name splits back unambiguously.
- **An agent's name** is its frontmatter `name`, else its file stem. The `name` replaces only the file's segment; the folder segments stay (probed: `agents/noname-file.md` is `probe2:noname-file`).
- **A command's name** is its file stem: commands take no `name` frontmatter.
- **No folder form for agents or commands.** `agents/x/AGENT.md` is just an agent in subfolder `x` (`<plugin>:x:<name>`). An agent that needs files preloads a skill through its `skills:` frontmatter.
- **A usable name** (kb PLG-21, AGT-6) has no whitespace, control or invisible character, `/`, `@` or `:`. A file whose built name isn't usable is skipped with a reason, and never claims the name.
- **The manifest's keys** (paths start with `./` and stay inside the root):
  - `skills` **adds to** the default `skills/` scan;
  - `agents` (`.md` files only, never a folder) and `commands` (files or folders) **replace** their default folder. A default folder a manifest makes ignored is noted.
- **Strictness:**
  - Skills are strict (the Agent Skills spec, ruling 22). A `name` that differs from its folder is refused, though Claude Code tolerates it by keeping the folder name.
  - Agents and commands follow kb: a file that can't be read, parsed, or named usably is skipped with its reason, and the rest of the plugin is served. Claude Code is laxer here, but a skipped file that says why is the point.
- **Clashes:**
  - Within a plugin, the first in path order wins and later ones are skipped with `… is already served by <path>`.
  - Across plugins in one namespace, the plugin is refused (PLUG-18). kb's `<name>@<plugin>` rename (AGT-8) is kb's own and comes with kb's switch.

## Namespaces (Dr K, 11-20)

- **The namespace defaults to the server's own name** (Dr K's correction, 11-20), the `name` its
  `QuickMCP` was built with. A plugin added with no namespace is the server's own, and its skills are
  named folders under it: `skill://<server>/<path under skills/>/<name>/SKILL.md`. For selenium-flow
  that is `skill://selenium-flow/<skill>/SKILL.md`. So `${CLAUDE_PLUGIN_ROOT}` always has an address,
  `skill://<namespace>`.
- **A skill's `SKILL.md` stays short and links straight to its references,** which hold the substance.
  A skill's sections, resources and helpers are its references inside its own folder.
- **There is no root** (Dr K, 11-20): skills are always a list of named folders under a namespace, and an
  empty or blank namespace is refused with a `ValueError`.
- **A caller that serves many plugins chooses namespaces by its own logic.** kb picks a library, or
  perhaps a tag: `add_plugin(…, namespace="grafana")` gives
  `skill://grafana/<path under skills/>/<name>/SKILL.md`, which is kb's shape (MD-55).
- **Plugins added under one namespace merge,** the way a kb library does. Two skills at one address are
  refused, by the strict rule.
- **The grammar:** `[gateway prefix+]skill://<namespace>/<name>/SKILL.md`. The namespace is the server's
  name unless the caller names one, and never empty. The standard gives one level under `skills/`, so a
  caller that groups deeper does it in the namespace (kb: `<library>/<folder>`), never under `skills/`.
  *(Mine; kb's grouping is checked with kb's switch.)*

## What the core serves, per kind

| Kind | Served as | Rules | From |
|---|---|---|---|
| skills | `skill://` resources, the Skills extension, directory reads | entry-only listing (`SKILL.md` only, the rest found through it), `_index.*`, `_manifest`, strict validation, reserved names | `kubed.mcp.skills` (on main) |
| commands | MCP prompts, named from the file | frontmatter `description` and `arguments`, strict `{{ name }}` placeholders, invocation frontmatter kept (material delivery ruling 31) | selenium-flow `mcp/prompts.py` |
| agents | `agents/list`, `agents/get` | frontmatter and body, the shared `io.kubed/agent` meta | selenium-flow and kb `mcp/agents.py` |

Later, each after selenium-flow ships it (ruling 9), and each enforced here so every server gets it:
- unlisted `prompts://` and `agents://` resources (selenium-flow #189);
- `X-MCP-Listed` choosing which kinds are listed (#190).

## Where the link translator goes

- **Skill text** is rewritten when the catalogue is built, never on read, because clients verify
  digests (material delivery MD-59). So translation belongs here, in the plugin layer, keyed on what
  only this layer knows: each plugin's root and the namespace it is served under.
  - `${CLAUDE_PLUGIN_ROOT}` and `${CLAUDE_SKILL_DIR}` → the plugin's address (kb SKL-25);
  - `plugin:skill` names → that skill's `SKILL.md` address (kb SKL-54, SKL-55);
  - the gateway prefix;
  - for a `local` bundle, the reverse, plus command placeholders into Claude Code's dialect (rulings 27
    and 33).
- **Prompts and agents** carry no digest, so their text can also be rewritten on read.
- **Built:** later (kubed-mcp ruling 25), with kb's code as the base case. This design only reserves the
  place: one per-plugin root↔address mapping that every rewriter reads.

## Not now

| Idea | Why not yet |
|---|---|
| The `loaders` entry-point group | no loader is shared between projects yet; `add_loader` covers kb's |
| Marketplaces (`marketplace.json`), libraries as query selectors | kb's own logic; it calls `add_plugin` per plugin |
| Refresh / `changed()` | only kb refreshes; it comes with kb's switch |
| `hooks/`, `.mcp.json` in a plugin | neither server serves them |
| Plugin-level files outside `skills/` (kb's `_files.md`) | kb only; it comes with kb's switch, under a namespace |
| `remove_plugin` / unload | a caller may want to unload a plugin by its own logic later; no caller yet |
| Dialects (kb's Copilot and mcpkb prompt formats) | kb's |

## Done when (this round)

- `add_plugin`, `add_loader`, `PluginLoader`, `LocalLoader`, `Plugin` and the manifest reader are on
  quick-mcp main.
- The core serves skills, commands-as-prompts and agents by the rules above, tested through a real
  `Client` against a fixture plugin, including one plugin with a namespace and two merged under one.
- selenium-flow's switch (run locally, on its branch) serves its plugin with `mcp.add_plugin(PLUGIN_DIR)`,
  and drops its own skill, prompt and agent registration.
