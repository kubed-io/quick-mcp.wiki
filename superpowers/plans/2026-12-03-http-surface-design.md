# The HTTP surface: OpenAPI, health and docs: design

> **History.** Designed for Epic 9 (#116). Shipped in 0.9.0 (PR #127). Its requirements are built
> and live in [openapi](../specs/openapi.md) (OAS-1 to OAS-18; OAS-10 withdrawn),
> [health](../specs/health.md) (HLT-1 to HLT-10; HLT-7 withdrawn), [docgen](../specs/docgen.md)
> (DOC-1 to DOC-5), [components](../specs/components.md) (CMP-8) and [facade](../specs/facade.md)
> (FAC-13).

## Why

Every kubed server describes its HTTP routes and its config by hand, and checks its probes its own
way:
- **selenium-flow:** `spec/builder.py` (828 lines) and `spec/schemas.py` (1,025 lines of dicts), a
  10,626-line golden file, `/health`, `/started`, `/ready` and `/info`, and a 572-line wiki
  generator.
- **mcp-kb:** `spec/` (525 lines), one detail-rich `/health` used for all three probes, and a
  666-line wiki generator.
- **hotline:** would write the same a third time (its spec's §4, rows 1–3).

## What exists to build on (checked 2026-12-03)

- **FastMCP:** `custom_route` appends a Starlette `Route` to a private list. Nothing exports OpenAPI:
  `from_openapi` only imports. There is no health or readiness support, and FastMCP's auth guards
  only `/mcp`.
- **Pydantic 2.14:** `models_json_schema([(Model, mode), …], ref_template=…)` returns exactly
  OpenAPI 3.1's `components.schemas`, nested models included. A two-model document built this way
  passed `openapi-spec-validator`. Validation and serialization modes split only when they differ.
  OpenAPI 3.1 is JSON Schema 2020-12, which pydantic emits.
- **Prior art:**
  - FastAPI's `get_openapi` describes only its own `APIRoute`, and FastAPI isn't installed.
  - spectree must register on the Starlette app, which FastMCP builds itself.
  - apispec is marshmallow-first.
  - starlette-apispec is stale.

  So quick-mcp builds it: Starlette routes, pydantic and a small decorator, about 300–400 lines,
  with no new dependency.
- **duploctl's registry:** module-level dicts filled by decorators. Borrowed: the decorator that
  records, and a model referred to by name. Not borrowed: a global registry, since selenium-flow's
  tests build many servers in one process. So the registry is per `QuickMCP`.

## Decisions

Dr K's calls (2026-12-03):
1. **OpenAPI is a config contribution and a generated endpoint.** Pydantic generates the
   component schemas, and they are never skipped.
2. **A generated `generated/` folder, committed:** `openapi.yaml` and `config.schema.json`, written
   by one command and checked in CI.
3. **The config's JSON Schema is served too** (`/config.schema.json`), and a config file names it
   by `$schema` from its raw GitHub URL for autocomplete.
4. **Releases attach `generated/`** as downloads.
5. **/health is each component's contribution,** and docs generation follows the OpenAPI document.

My calls, for Dr K to check:
6. **Describe auth, don't enforce it.** A non-public route carries the server's security scheme in
   the document. Enforcing it belongs to the security epic.
7. **Three probes.** `/started` is startup, `/health` is liveness (always 200, never touching a
   backend), and `/ready` is readiness (503 when a component fails, cached 2 s). selenium-flow's
   rule, that a Grid outage never restarts pods, becomes everyone's. kb's probes move from `/health`
   alone to all three. selenium-flow's `/info` folds into `/health`.
8. **A route served with plain `custom_route` is warned about,** not refused, so a server adopts
   `mcp.route` one route at a time.
9. **`info.version` is `0.0.0` in the written file,** so `generated/openapi.yaml` changes only
   when a route or a model does.

## The epic's parts, in order

| # | Part | Requirements |
|---|---|---|
| 1 | Routes and the OpenAPI document: `mcp.route`, `mcp.schema`, `tool()`, the build, the section, serving | OAS-1 to OAS-11, FAC-13's openapi names |
| 2 | Generated files: `generated/` with `openapi.yaml` and `config.schema.json`, `--write`/`--check`, `$schema`, release assets | OAS-12 to OAS-14 |
| 3 | Health: the members, the three probes, the section, the built-ins' reports | HLT-1 to HLT-8, CMP-8's health part |
| 4 | Docs generation: Tools, Configuration and Endpoints, notes, `--check` | DOC-1 to DOC-5 |

Each server adopts through the epic's "Upgrade `kubed-mcp`" issue. That means:
- selenium-flow converts its response dicts to pydantic models, which is most of its work;
- kb's `report()` becomes its `health()`;
- hotline declares its routes with `mcp.route` from the start.
