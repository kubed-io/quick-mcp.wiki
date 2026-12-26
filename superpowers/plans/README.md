# Plans

**Every file here is history.** One dated file per round: `YYYY-MM-DD-<topic>-design.md` for a design,
`YYYY-MM-DD-<topic>.md` for its plan. The living spec in [specs](../specs/Specification.md) holds
what is true now; a file here holds why, and what it replaced. Do not execute a plan, and do not
copy an API from one: bodies keep the names of their day (`prompts://`, `serving`, `STORE_URL`),
and their checkboxes are not kept. Every plan below is built and shipped unless its line says
otherwise.

Each file opens with a History header naming the version it shipped in, the requirement ids that
hold it now, and what of it was overtaken:

```markdown
> **History.** Shipped in 0.9.0 (PR #n). What it built lives in the living spec:
> [package](../specs/package.md) (PKG-2 to PKG-6).
> **Overtaken:** what changed since, with the id that holds it now.
>
> **Do not execute: this plan is history.**
```

## By date

A line is the file's title, the version it shipped in, and how it was overtaken, if it was.


### 2026-11-20

- [Plugins and loaders: design](2026-11-20-plugins-and-loaders-design.md): design, shipped in 0.1.0.
- [QuickMCP, the container and the facade: design](2026-11-20-quickmcp-app-design.md): design, shipped in 0.1.0.

### 2026-11-24

- [The gateway prefix Implementation Plan](2026-11-24-gateway-prefix.md): plan, shipped in 0.2.0.
- [Material delivery: the plugin layer serves every client](2026-11-24-material-delivery-design.md): design, shipped in 0.2.0.
- [Plugin sets, views and rewriters Implementation Plan](2026-11-24-plugin-sets-views-rewriters.md): plan, shipped in 0.2.0.
- [Prompt and agent names Implementation Plan](2026-11-24-prompt-and-agent-names.md): plan, shipped in 0.2.0.
- [Prompts and agents as unlisted resources Implementation Plan](2026-11-24-prompts-and-agents-as-resources.md): plan, shipped in 0.2.0; its `prompts://` and `agents://` are `prompt://` and `agent://` since 0.9.0.
- [Telemetry: design](2026-11-24-telemetry-design.md): design, shipped in 0.3.0.
- [Telemetry: import `kubed.mcp` without FastMCP: plan](2026-11-24-telemetry-lazy-import.md): plan, shipped in 0.3.0.
- [Telemetry: call metrics Implementation Plan](2026-11-24-telemetry-metrics.md): plan, shipped in 0.3.0.
- [Telemetry: OpenTelemetry, traces and log correlation: plan](2026-11-24-telemetry-otel.md): plan, shipped in 0.3.0.
- [Telemetry, piece 1: profiles to Pyroscope — Implementation Plan](2026-11-24-telemetry-profiles.md): plan, shipped in 0.3.0.

### 2026-11-25

- [Config as components: one composed config that quick-mcp owns](2026-11-25-config-design.md): design, shipped in 0.4.0; its `serving`, `store`, `tasks`, `openapi` and `health` sections reshaped by 0.10.0.
- [The delivery inputs Implementation Plan](2026-11-25-delivery-inputs.md): plan, shipped in 0.2.0.
- [Skill text files and the nesting guard Implementation Plan](2026-11-25-skill-text-files-and-nesting-guard.md): plan, shipped in 0.2.0.
- [Via, instructions per request, and a client's default Implementation Plan](2026-11-25-via-instructions-client-defaults.md): plan, shipped in 0.2.0.

### 2026-11-26

- [A set a view serves lands in its own request Implementation Plan](2026-11-26-a-view-serve-lands-now.md): plan, shipped in 0.4.2.
- [Components: an interface that contributes config and joins the lifecycle; serving, telemetry and delivery become built-ins: plan](2026-11-26-components.md): plan, shipped in 0.4.0; its `serving` section is `server` since 0.10.0.
- [Config core: sections registered by key, one composed config and schema, injected by section: plan](2026-11-26-config-core.md): plan, shipped in 0.4.0.
- [Config loader: `load_config()`, and `QuickMCP(loaded=)` built from what it loaded: plan](2026-11-26-config-loader.md): plan, shipped in 0.5.0.
- [Config sources: the file, env vars and arguments, with explicit names, provenance and safe errors: plan](2026-11-26-config-sources.md): plan, shipped in 0.4.0.
- [Dot segments on every address method, and `gateway.unprefixed` Implementation Plan](2026-11-26-gateway-dots-and-unprefixed.md): plan, shipped in 0.4.1.
- [A skill's hidden paths are left out Implementation Plan](2026-11-26-hidden-paths-in-a-skill.md): plan, shipped in 0.5.2.
- [A build lists its skills once Implementation Plan](2026-11-26-listing-once-per-build.md): plan, shipped in 0.5.1.
- [What profiling costs, measured and documented: plan](2026-11-26-profiling-cost.md): plan, shipped in 0.5.1.
- [What a real server pays, from one build: plan](2026-11-26-real-server-cost.md): plan, shipped in 0.5.2.
- [The start line names each OTLP exporter's endpoint: plan](2026-11-26-start-line-otlp-endpoints.md): plan, shipped in 0.4.4.
- [Telemetry reports itself: trace ids in log lines, an unreachable Pyroscope logged, resource reads in the call metrics: plan](2026-11-26-telemetry-reports-itself.md): plan, shipped in 0.4.0.

### 2026-11-27

- [A cap on listed skills, 100 by default, set per request Implementation Plan](2026-11-27-a-cap-on-listed-skills.md): plan, shipped in 0.6.0.
- [A plugin view may be async Implementation Plan](2026-11-27-an-async-plugin-view.md): plan, shipped in 0.6.0.
- [Dependencies: hold Python at 3.14 in Renovate: plan](2026-11-27-hold-python-at-3-14.md): plan, shipped in 0.6.1.
- [Each delivery mode lists a kind one way, and a cap too long to parse is ignored Implementation Plan](2026-11-27-one-listing-per-mode.md): plan, shipped in 0.7.0.
- [The Skills extension conforms to SEP-2640 final Implementation Plan](2026-11-27-sep-2640-conformance.md): plan, shipped in 0.6.0.
- [A plugin read's metrics are labelled by pattern, library and plugin: plan](2026-11-27-skill-read-labels.md): plan, shipped in 0.6.0.
- [Skills found as Claude Code finds them, and nothing said of the rest Implementation Plan](2026-11-27-skills-found-as-claude-code-finds-them.md): plan, shipped in 0.6.0.

### 2026-11-28

- [Profiles link to their source: the build's labels and `python -m kubed.mcp.pyroscope`: plan](2026-11-28-pyroscope-source-links.md): plan, shipped in 0.8.0.

### 2026-12-02

- [Rules over MCP: design](2026-12-02-rules-design.md): design, shipped in 0.9.0.
- [Rules over MCP Implementation Plan](2026-12-02-rules.md): plan, shipped in 0.9.0.
- [The store, the bus and the queue: design](2026-12-02-store-design.md): design, shipped in 0.9.0; reshaped by 0.10.0 (engine by name, `redis` section).
- [The store and the tasks component Implementation Plan](2026-12-02-store.md): plan, shipped in 0.9.0; reshaped by 0.10.0 (engine by name, `redis` section).

### 2026-12-03

- [The bus follows the store Implementation Plan](2026-12-03-config-surface-bus.md): plan, shipped in 0.10.0.
- [The config surface — design](2026-12-03-config-surface-design.md): design, shipped in 0.10.0.
- [Transport at the top, `serving` becomes `server` Implementation Plan](2026-12-03-config-surface-server.md): plan, shipped in 0.10.0.
- [The store by name, with the prefix as the base Implementation Plan](2026-12-03-config-surface-store.md): plan, shipped in 0.10.0.
- [Tasks without config Implementation Plan](2026-12-03-config-surface-tasks.md): plan, shipped in 0.10.0.
- [The config surface Implementation Plan](2026-12-03-config-surface.md): plan, shipped in 0.10.0.
- [Entry points and the container: design](2026-12-03-entry-points-design.md): design, shipped in 0.9.0.
- [Entry points and the container's edges Implementation Plan](2026-12-03-entry-points.md): plan, shipped in 0.9.0.
- [Foundations: the CLI and logging: design](2026-12-03-foundations-design.md): design, shipped in 0.9.0.
- [Foundations: logging and the CLI Implementation Plan](2026-12-03-foundations.md): plan, shipped in 0.9.0.
- [Gateway skill form (#82) — plan](2026-12-03-gateway-skill-form.md): plan, shipped in 0.9.0.
- [The HTTP surface: OpenAPI, health and docs: design](2026-12-03-http-surface-design.md): design, shipped in 0.9.0.
- [The HTTP surface Implementation Plan](2026-12-03-http-surface.md): plan, shipped in 0.9.0.

### 2026-12-04

- [The facade, the CHANGELOG and the docs pointers Implementation Plan](2026-12-04-config-surface-facade.md): plan, shipped in 0.10.0.
- [Health in code Implementation Plan](2026-12-04-config-surface-health.md): plan, shipped in 0.10.0.
- [`server.openapi` and the document in code Implementation Plan](2026-12-04-config-surface-openapi.md): plan, shipped in 0.10.0.

### 2026-12-06

- [Adopt FastMCP 4.2.7: a read's scopes open before FastMCP looks it up: plan](2026-12-06-adopt-fastmcp-4-2-7.md): plan, shipped in 0.10.2.

### 2026-12-07

- [The Inbox Implementation Plan](2026-12-07-inbox.md): plan, shipped in 0.11.0.

### 2026-12-08

- [The Resolved Client Implementation Plan](2026-12-08-resolved-client.md): plan, built on `issue-175`; not released yet.

### 2026-12-09

- [Caller boundary audit](2026-12-09-caller-boundary-audit.md): design note, built in #190 (into `issue-176`); not released yet.
- [Task resources: design](2026-12-09-task-resources-design.md): design, considered; Dr K picked B, no `task://` in kubed-mcp; its `?wait=` moved to the next line.
- [Resource wait: `?wait=` on a library read](2026-12-09-resource-wait-design.md): design, built in #192 (into `issue-176`); RES-16 to RES-21 and DLV-20; not released yet.
- [Resource Wait Implementation Plan](2026-12-09-resource-wait-plan.md): plan, built in #192 (into `issue-176`); not released yet.
- [Namespace folders and rendered prompt reads](2026-12-09-namespace-folders-design.md): design, *(proposed)*; PLUG-79 to PLUG-85, RUL-19, GW-14 and DLV-21; Dr K's answers 12-09; not built.

### 2026-12-10

- [Library Hardening Implementation Plan](2026-12-10-library-hardening.md): plan, built in #202, #203 and #205 (into issue-105); LOG-8, RES-26, GW-15, GW-16; not released yet.

### 2026-12-17

- [Python 3.15: lift the 3.14 hold Implementation Plan](2026-12-17-python-3-15.md): plan, built in #225; PKG-8; not released yet.
- [Rules: two kinds, always on or by paths Implementation Plan](2026-12-17-rule-triggers.md): plan, built in #227; RUL-4; not released yet.

### 2026-12-26

- [Sign-in for every server, and a cleanup round](2026-12-26-sign-in.md): the plan of epic #261; AUTH-1 to AUTH-16, FAC-16, OAS-1, OAS-9 and APP-13's `public`; waves 1 and 2 built in #265, #268 and #267, the rest *(proposed)*; not released yet.
- [Sign-in, the server token: Implementation Plan](2026-12-26-server-token.md): plan, built in #267 (into issue-261); AUTH-1 to AUTH-3, AUTH-5, AUTH-6, AUTH-10 to AUTH-15, FAC-2, FAC-16, OAS-9, TSK-6; not released yet.
- [Format the code with ruff, and check it in CI Implementation Plan](2026-12-26-ruff-format.md): plan, built in #265 (into issue-261); no spec rows; not released yet.
- [Run the tests in parallel in CI Implementation Plan](2026-12-26-parallel-tests.md): plan, built in #268 (into issue-261); no spec rows; not released yet.
- [Sign-in checks `mcp.websocket_route`, the plan of #269](2026-12-26-websocket-sign-in.md): plan, built in #270 (into issue-261); AUTH-16, APP-13's `public`; not released yet.
