# Plugins and loaders: design

> **History.** Approved by Dr K on 2026-11-20 as quick-mcp's public entry point for material: a server
> registers a plugin, and the core serves it. Nothing is built yet. `kubed.mcp.skills` (the
> [skills](../specs/skills.md) area, SKL-1 to SKL-23) is already on main and becomes this layer's skills
> part. Once built, the requirements here move into the living spec as a `plugins.md` area.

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

# selenium-flow: one packaged plugin, the built-in local loader, no namespace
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

## Namespaces (Dr K, 11-20)

- **The server is already the namespace.** A client reads a resource *from a server*
  (`ReadMcpResourceTool(server=…)`), and behind the gateway the `kb+` prefix plays that part. So the
  default namespace is the root, `/`, and adds nothing to the URI.
- **A plugin added with no namespace is the server's own.** Its skills sit at the root, so
  selenium-flow keeps `skill://selenium-flow/SKILL.md`, where `selenium-flow` is the skill's own name
  from `skills/selenium-flow/`, and nothing is duplicated.
- **A caller that serves many plugins chooses namespaces by its own logic.** kb uses a library, or
  perhaps a tag: `add_plugin(…, namespace="grafana")` gives
  `skill://grafana/<path under skills/>/<name>/SKILL.md`, which is kb's shape (MD-55).
- **Plugins added under one namespace merge,** the way a kb library does. Two skills at one address are
  refused, by the strict rule.
- **The grammar:** `[gateway prefix+]skill://[<namespace>/]<path under skills/>/<name>/SKILL.md`.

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
| Dialects (kb's Copilot and mcpkb prompt formats) | kb's |

## Done when (this round)

- `add_plugin`, `add_loader`, `PluginLoader`, `LocalLoader`, `Plugin` and the manifest reader are on
  quick-mcp main.
- The core serves skills, commands-as-prompts and agents by the rules above, tested through a real
  `Client` against a fixture plugin, including one plugin with a namespace and two merged under one.
- selenium-flow's switch (run locally, on its branch) serves its plugin with `mcp.add_plugin(PLUGIN_DIR)`,
  and drops its own skill, prompt and agent registration.
