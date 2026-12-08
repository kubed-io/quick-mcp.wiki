# Caller boundary audit (2026-12-09)

> **History.** An audit on 2026-12-09, after Dr K's boundary rule, of what Epic 11 (#176) had let
> into kubed-mcp from its callers. The cleanup was merged as #190 into `issue-176`; it is built
> and not released yet. It changed tests, fixtures, docstrings and spec examples, and no behaviour.
> What it left is under *Open questions for Dr K*.
>
> **Do not execute: this plan is history.**

## The rule

A feature enters kubed-mcp only when at least two of its callers (Hotline, selenium-flow,
mcp-kb) use it. Caller words (tenant, member, inbox as mail, mail, A2A, workspace, flow) appear in
no kubed-mcp code, spec or fixture. The three callers are named only as consumers, in the README,
AGENTS.md, the wiki's Home and sidebar, the CHANGELOG and the Telemetry Guide.

## Found and fixed

- `tests/test_library_hotline.py` held a caller's own library (`a2a`, `Hotline-Tenant`,
  `Hotline-Member`, `Hotline-Agents`, an inbox). It is deleted, and
  `tests/test_library_acceptance.py` proves the same properties on a neutral library:
  `notes://`, `X-Owner` and `X-Shelves`, with the real `Inbox` (an ack and a take, asserting
  `pending` and `size`). It also asserts that a folder listing and completion take nothing.
- `test_library_delivery.py`, `test_library_serving.py`, `test_library_entrypoints.py`,
  `test_library_interface.py` and `test_library_registry.py` named a tenant, `A2A`, Hotline,
  Selenium Flow and `mcp_kb` as fixtures. They use `X-Owner`, `notes`, `other` and `my_server`.
- `kubed/mcp/resources.py` (a docstring), `test_profile_cost.py` (`tenant_id` is `team_id`),
  `test_store_builtin.py` and `test_store_notify.py` (comments) are neutral.
- The specs `resources.md`, `client.md`, `queue.md`, `bus.md` and `container.md`: their `a2a://`,
  `flow://` and mail examples are `notes://`, and "tenant" and "workspace" are "the caller's own
  header", "an owner" and "a record". `queue.md` no longer calls Hotline's boxes the first caller.
- AGENTS.md gained the scope bullet under House rules.

The suite passed after it, on both engines. The new acceptance file runs each test on both.

## Kept

- The `Inbox` (QUE) and every "inbox" in the queue, store, redis, facade, components and
  entry-point specs: kubed-mcp's own feature.
- The gateway's `kb+` prefix and the `Kb-*` header-prefix tests (GW, DLV): documented forms of
  kubed-mcp's own features.
- The callers named as consumers (above), and the callers' own packaging in `entrypoints.md`,
  `package.md` and `cli.md` examples (`mcp-kb`).
- "member" in config, health, components, cli and `_libraries.py`: ordinary English (a class's
  members).
- The `mail://inbox` fixtures in `test_library_delivery.py`, `test_library_folders.py` and
  `test_library_gateway.py`, and the comment at `_libraries.py:102`: a generic collection, not a
  caller's concept (see *Open questions for Dr K*).

## Open questions for Dr K

- **Rename the `mail://inbox` fixtures?** About 200 lines in `test_library_delivery.py`,
  `test_library_folders.py` and `test_library_gateway.py`. They are a generic mail-shaped
  collection, left as they are. Move them to `notes://queue`? "inbox" is also kubed-mcp's own
  `Inbox`, which argues for the move.
- **Sweep the older caller words?** The rule was applied to Epic 11's files only. Left alone as
  other features' fixtures and prose:
  - tests: `Sf-Workspace` and `workspace` fixtures (`test_request.py`, `test_app.py`,
    `test_gateway_addresses.py`, `test_skill_folders.py`), selenium-flow names in
    `test_plugins.py`, `test_prompt_and_agent_resources.py`, `test_telemetry.py`,
    `test_logging.py` and `test_openapi.py` (`flow://`), and comments in
    `test_readers_and_names.py` and `test_rewriters.py`;
  - specs: `plugins.md`, `delivery.md`, `rules.md`, `tasks.md`, `store.md`, `facade.md`,
    `telemetry.md` and `gateway.md` mention selenium-flow, mcp-kb, workspace and kb-agents.

  Sweep them to neutral names (`X-Owner`, `notes://`), or keep what only names a consumer?
