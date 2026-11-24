# Material delivery: the plugin layer serves every client

> **History.** Written 2026-11-24, for Dr K. It refines a cross-repo design (selenium-flow, mcp-kb,
> the hook plugins) into kubed-mcp's own requirements. Those are *(proposed)* in the living spec:
> [plugins](../specs/plugins.md) (PLUG-62 to PLUG-72), [delivery](../specs/delivery.md) (DLV-1 to
> DLV-14), [bundles](../specs/bundles.md) (BND-1 to BND-12) and [gateway](../specs/gateway.md)
> (GW-9). The first step is built (quick-mcp#17): PLUG-41 to PLUG-44, one provider set,
> `manifest=` and `skipped`. Step 2 is built (quick-mcp#27): PLUG-50 to PLUG-61. Step 2b is built
> (quick-mcp#28): GW-1 to GW-8, GW-10 and GW-11; GW-9 waits on DLV-12. Step 3 is built
> (quick-mcp#33): PLUG-62 to PLUG-65, PLUG-73 and PLUG-74.

## Why

A server registers a plugin, and every client gets the plugin's skills, prompts and agents in the
way that client can use them. Today `add_plugin` serves a fixed set of plugins one way:
- skills as `skill://` resources and through the Skills extension;
- commands as MCP prompts;
- agents through the agents extension.

Two things are still missing:
- **Material that depends on the request.** mcp-kb serves many plugins, scoped per request by
  library, category and tag, behind a gateway that adds a prefix to every address. It does all of
  this by hand beside `add_plugin`.
- **Clients that take material another way.** A client can't always read resources. A hook can
  install material. A client can have the plugin installed locally. Each case needs the server to
  list less, or to hand over a bundle.

Both servers built these by hand, and the two copies drifted. This round puts them in kubed-mcp, so
that `add_plugin` alone is enough, and selenium-flow and mcp-kb behave the same way for the same
reasons.

## Rulings this rests on (Dr K)

From the cross-repo design, restated for this package:

1. **Serving over MCP always stays.** Resources, prompts and the extensions are never taken away.
   A plugin installed on the client is an optional alternative.
2. **The client chooses, per request,** through headers or query parameters. The server's config
   holds the defaults.
3. **The default is today's behaviour:**
   - resources are read;
   - prompts are listed;
   - one row per skill is listed;
   - the resource tools are hidden.
4. **Hiding means unlisted, never unserved.** Anything withheld still reads by its exact address.
5. **A listing names entry points only:**
   - a skill's `SKILL.md`, never its other files;
   - a prompt's or an agent's own file, and nothing beside it.
6. **Prompts and agents are also raw markdown resources,** unlisted by default, like skills.
   - Who may start a prompt is set in its own frontmatter (`disable-model-invocation`,
     `user-invocable`), and is carried along with it.
7. **Three inputs, and no more:**
   - `X-MCP-Resources` is a capability: can the client read resources at all.
   - `X-MCP-Listed` says which kinds `resources/list` shows.
   - `X-MCP-Via` (`mcp | extension | local`) is a preset, which only sets defaults for the other
     levers.
8. **The MCP form is the baseline, and the server translates.**
   - Text is served with `skill://` addresses.
   - A local bundle is translated back to local paths as it is zipped.
   - A command's `{{ name }}` placeholders become Claude Code's arguments.
9. **Rewriting is a core mechanism.**
   - It happens when a catalogue is built, never on a read, so digests always match the bytes served.
   - mcp-kb is the base case.
10. **A server's local bundle is built by the server,** per request, from what it serves to that
    request.
11. **A feature lands only with code that uses it today** (kubed-mcp ruling 14). Every requirement
    here names the server that needs it.

## Decisions this design makes

Each one comes with what it costs if it turns out wrong.

- **Prompt and agent addresses mirror the plugin's paths.**
  - The addresses are `prompts://<namespace>/<path>` and `agents://<namespace>/<path>`, where the
    path is the file's path below its commands or agents folder.
  - So folders are real directory resources, and the same name can never be two files.
  - *If wrong:* a client has to read `_index.json` to map an MCP name to an address. The shim does
    that anyway.
- **Bundles are one per first namespace segment.**
  - mcp-kb's `grafana/loki` and `grafana/k6` go in one `grafana` bundle, the way its library is
    one plugin to a person.
  - *If wrong:* a finer bundle can be added later without breaking the coarser one.
- **A rewriter that raises fails the item, not the catalogue.**
  - That skill, prompt or agent isn't served for that view, and the log says why.
  - Serving text that a rewriter couldn't finish would give a model an address that doesn't resolve.
- **Instructions become a callable** taking the request's resolved delivery, because the
  instructions say where material is.
  - mcp-kb already renders instructions per request from scope.
  - *If wrong:* a static string still works; it's the case where the callable ignores its argument.
- **A server's own loader for `file` replaces the built-in one.**
  - mcp-kb's file source guards symlinks and reads `?ref=`.
  - The built-in `LocalLoader` is a default, not a reservation.
  - Two loaders the server registers for the same scheme are still refused.

## Order

Each step is one sub-issue and one pull request, and each can be merged on its own. "Parity" means
two things:
- selenium-flow's dump of everything a client sees stays byte-identical;
- mcp-kb's live dump, taken over its ten scopes with and without the `kb+` prefix, differs only by
  the step's named changes.

| # | Step | Requirements | Parity |
|---|---|---|---|
| 1 | One provider set, `manifest=`, `Plugin.skipped` (built) | PLUG-41 to PLUG-44 | none |
| 2 | Plugin sets served whole, per-request views, rewriters, a replaceable `file` loader; release 0.2.0 | PLUG-50 to PLUG-61 | none |
| 2b | The gateway prefix: taken off incoming addresses, written into every address in served text, part of the build key (Dr K: it belongs here, not in mcp-kb) | GW-1 to GW-11 | none for selenium-flow; kb's `kb+` text unchanged |
| 3 | Prompt and agent names: `command_reader`, the first-segment prefix, an agent clash renamed `name@plugin` | PLUG-62 to PLUG-65 | none for selenium-flow |
| 4 | Prompts and agents as unlisted resources, their folders and indexes | PLUG-66 to PLUG-72 | additions only |
| 5 | The delivery inputs: `X-MCP-Resources` and its tools, `X-MCP-Listed` | DLV-1 to DLV-8 | additions only; default listing unchanged |
| 6 | `X-MCP-Via`, instructions per mode, self-description, a client's default | DLV-9 to DLV-14 | additions only; `mcp` unchanged |
| 7 | Local bundles: marketplace, archives, link and placeholder translation | BND-1 to BND-12 | additions only |

Adoption is one issue per server, outside the epic:
- **mcp-kb** moves onto steps 2 to 4 in its own phases: skills, then prompts, agents and its index.
  It then drops `Kb-Listing` for `X-MCP-Listed` (step 5) and builds its archives (step 7).
- **selenium-flow** drops its own resource mirror tools at step 5, and its client sniffing becomes
  the server's default (DLV-14). Its command placeholders get fixed at step 7.

## Out of scope

- **The hook plugins' shim** registers agents and commands on the client from `agents://` and
  `prompts://`. It lives in the hook plugins' own repository and only reads what steps 4 and 6
  serve.
- **The gateway routes** that inject header defaults and forward the marketplace's host and prefix
  belong to the deployment.
- **Unloading a plugin** comes later; a plugin set without the plugin already removes it (PLUG-51).
- **Gating an agent on its skills being served** waits for a use case.

## Open for the builder

- Whether the per-request memo (PLUG-55) also covers prompts and agents, or only skills. Measure it
  with mcp-kb's 28 prompts and 2 agents.
- How `_index.json` for `prompts://` carries arguments: the `PromptArgument` shape, or the
  frontmatter's `arguments` mapping as written.
- Whether a bundle's `version` is the generation's digest or the plugins' versions joined. Either
  way it must change exactly when the bundle's bytes do.
