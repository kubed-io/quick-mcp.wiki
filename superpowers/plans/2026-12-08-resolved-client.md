# The Resolved Client Implementation Plan

> **History.** Plan for #175, written 2026-12-08 from the issue's cascade and the maintainer's
> captured client identities. **Built in #175; not released yet.** It built CLT-2 to CLT-9 and
> CLT-11 to CLT-16 of [client](../specs/client.md), TEL-29 of [telemetry](../specs/telemetry.md) and
> the amended DLV-15 of [delivery](../specs/delivery.md). The `client` config section (Part B,
> CLT-10, and its rows in [components](../specs/components.md)) was cut: `mcp.add_client` and
> `mcp.ignore_client` cover a server's own code. `Go-http-client` and `node` were given weak
> `User-Agent` rows, `antigravity` and `gemini`, which the plan had left out. An unknown
> `clientInfo` gives `name` None and keeps its `raw_name`. The release notes the version it
> shipped in.
>
> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development
> (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** Every request has one resolved `Client`: a short known name such as `claude`, and what the
request said. Every part of a server reads it the same way, and spans carry it.

**Architecture:**
- **A leaf module, `kubed/mcp/client.py`,** holds `Client`, the table of known clients and the
  cascade (`_Clients`). It imports only the standard library, so nothing that reads a request
  lives in it.
- **The delivery resolver walks it.** `_Resolver.resolve` in `kubed/mcp/delivery.py` already runs
  once per request, with the request's headers and `clientInfo`. It gains a `_Clients` and puts the
  answer on `Resolved.client`, so the client is cached with, and as, the delivery inputs (DLV-13).
  `current()` and `Inject[Client]` read that.
- **Delivery's table follows.** DLV-15's rows key by `Client.name`.

**Tech Stack:**
- Python ≥ 3.11 (the floor; `kubed/` has no `__init__.py`).
- FastMCP 4.2.7, `mcp_types.Implementation` for `clientInfo`.
- pytest and pytest-asyncio; `tests/gateway_server.py`'s `over_http`; the `traced` fixture of
  `tests/conftest.py` for spans.

**Spec:** [client](../specs/client.md) CLT-1 to CLT-16, [telemetry](../specs/telemetry.md) TEL-29,
[delivery](../specs/delivery.md) DLV-14 and DLV-15. Also DI-8 and DI-18 (the transient), FAC-2 and
FAC-11 (the module), and CMP-4 and CMP-9 (Task 5's section). Task 6 amends these rows, and every
row this plan builds loses *(proposed)*. What the plan adds is marked **Found** (read in the code or
in FastMCP 4.2.7, checked with a scratch script) or **Decided** (a choice the rows left open).

## Global Constraints

- **Python 3.11 floor:** no 3.12+ syntax.
- **`kubed.mcp.client` imports only the standard library at module level** (CLT-16, FAC-11).
  `current()` imports `kubed.mcp.delivery` inside the function.
- **Baseline on `origin/main` (v0.11.0 plus a docs cleanup), Python 3.14.10, FastMCP 4.2.7:**
  - `.venv/bin/ruff check .`: `All checks passed!`
  - `.venv/bin/python -m pytest -q -p no:cacheprovider` with the variable unset:
    **3079 passed, 238 skipped**, about 170 s.
  - The same with `STORE_TEST_REDIS_URL=redis://redis.data:6379/15`:
    **3309 passed, 8 skipped**, about 220 s.
- **The venv.** AGENTS.md gives no recipe. This worked:
  `uv venv --python <a 3.14 interpreter> .venv` then
  `uv pip install --python .venv/bin/python -e ".[test,store,tasks]" pip`. Never `uv run`: it
  writes an untracked `uv.lock`.
- **The Redis is shared and persistent.** Never `FLUSHDB` or `FLUSHALL`. Nothing in this plan
  writes to it, and its URL appears in no file.
- **Every task ends with these passing:**
  - `.venv/bin/ruff check .`
  - `STORE_TEST_REDIS_URL=redis://redis.data:6379/15 .venv/bin/python -m pytest -q -p no:cacheprovider`
  - `.venv/bin/python -m pytest -q -p no:cacheprovider` with the variable unset
  - and no count lower than the baseline's, apart from the one test Task 3 replaces.
- **Public repository hygiene.** Examples and tests use `example.com` and invented client names.
  No hostname, no personal name; the maintainer is Dr K.
- **Existing delivery tests pass unchanged,** with the one exception Task 3 names.
- Commits are signed (`git commit -S`), stage exact paths, never `-a` or `git add -A`, and end with
  `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. A change under `docs/` is first a
  commit in the wiki repository, on its `issue-175` branch, then a commit of the `docs` pointer.

## Design

### Scope

- **In:** CLT-2 to CLT-16, TEL-29, the DLV-15 re-keying, the `client` section (Task 5, Part B).
- **Out:**
  - Echoing the client in `_meta["io.kubed/delivery"]`: the client sent it (CLT-11).
  - A metric label (CLT-13).
  - Carrying `clientInfo` into a task's worker: a worker has no session (Found 5).
  - The downstream servers' own use. Hotline's default member name, selenium-flow's default
    workspace and mcp-kb's per-client listing are issues in those repos, after a release.

### Found

1. **The session's `clientInfo`** is `get_context().session.client_params.client_info`, set by
   `initialize` on a legacy session, and, on the 2026-07-28 protocol, from each request's envelope.
   Both eras give the same value, so only a request's own `_meta` tells step 2 from step 3 apart.
   This is `_session_client_info` (`kubed/mcp/delivery.py:436`).
2. **The request's `clientInfo`** is `request_context.meta["io.modelcontextprotocol/clientInfo"]` on
   the modern era, which a legacy request does not carry; on `initialize` it is
   `context.message.params.client_info`; an extension method's raw params carry `_meta`
   (`_meta_client_info`, `:442`; `_client_info`, `:453`; the seam's own reader,
   `_resolve_at_the_seam`, `:678`).
3. **The `User-Agent`** is `request_values()[1]["user-agent"][0]`, headers lowercased. Over
   FastMCP's HTTP client it reads `python-httpx2/<version>`, which no row names.
4. **The span.** FastMCP opens the SERVER span at its seam (`fastmcp/server/low_level.py`,
   `_seam_span`) before any middleware, and `server_span` enriches it in place later, so an
   attribute set from `_ResolveScope.on_request` or `_resolve_at_the_seam` lands on the request's
   span. `opentelemetry` is imported by FastMCP's own server module, so it is importable wherever a
   server runs.
5. **A worker** has the snapshotted headers, `User-Agent` included, and no context:
   `get_context()` raises there, so `_session_client_info()` is None. Checked with a scratch
   `task=True` tool. (`_resolved().resources` in a worker is `on` for a VS Code `clientInfo` today
   for the same reason.)
6. **The existing tests that name internals** are `tests/test_client_defaults.py`: it patches
   `delivery._session_client_info` and `delivery._KNOWN_CLIENTS`, calls `delivery._client_info`
   and `_resolver.resolve(None)`. Task 2 keeps the first, the third and the fourth working as
   they are.

### Decided

1. **Names.** The module is `kubed.mcp.client`. It exports `Client` and `current`. `Client` is not
   re-exported from `kubed.mcp`, which a server imports beside FastMCP's own `Client` (CLT-16).
2. **`Client`** is `@dataclass(frozen=True)` with the fields of CLT-2 in order `name`, `raw_name`,
   `version`, `user_agent`, `source`, each defaulting to None and `"none"`. `Client()` is the one
   with no name.
3. **`_Clients`** is the resolver for one server. `_Clients(header_prefix=None)`; `add(name, *,
   client_info=(), user_agent=(), layer="code")`; `ignore(*names, layer="code")`; and
   `resolve(values, request, session, *, warn=None) -> Client`. `values` is `request_values()`'s
   `(query, headers)` or None. `request` and `session` are `clientInfo` objects with `.name` and
   `.version`, or None, read by `getattr`, so a malformed one is no `clientInfo`. `warn(source,
   value)` is called for an explicit value that is not a token, and the caller logs. `layer` is
   `"config"` or `"code"`; the built-in rows are a third, lowest layer.
4. **Matching.** `clientInfo`: the longest prefix over every layer's rows, a tie going to the
   higher layer, case-sensitive. `User-Agent`: the product, the text before the first `/` or space,
   compared whole and lower-cased, a tie going to the higher layer. Ignored names: a
   case-insensitive prefix. The built-in ignored list is `("agentgateway",)`.
5. **The explicit token** is `[a-z0-9][a-z0-9._-]{0,31}` after trimming and lower-casing.
   Header names are `X-MCP-Client` and, with a prefix, `<Prefix>-Client`; the query parameter is
   `client`; the sources in warnings are `header X-MCP-Client`, `header Kb-Client` and
   `query parameter client`.
6. **`raw_name` and `version`** come from the first `clientInfo`, request then session, that is not
   a gateway's. `version` falls back to the version after the `/` of a matching `User-Agent`'s
   product, only when the `User-Agent` answered. `user_agent` is cut to 256 characters.
7. **Where the pair is read.** `_client_infos(context) -> tuple[request, session]` in `delivery.py`
   reads the two separately; `_client_info(context)` becomes the first of them that is not None,
   which is what it returned. `_resolve_at_the_seam` and `_resolved` pass the pair as well.
8. **`Resolved.client: Client = Client()`** is appended after `skills`, so every existing
   construction and positional use is unchanged.
9. **`Client` is a transient** registered in `QuickMCP.__init__` beside the resolver, with `current`
   as its factory: `self.transient(Client, current)`.
10. **Span attributes** are `mcp.client.name`, `mcp.client.raw_name`, `mcp.client.version` and
    `kubed.client.source`, each set only when it is not None, and `kubed.client.source` only when
    `name` is set. A helper `_tag_span(client)` in `delivery.py` does it, never raises, and does
    nothing for a span that is not recording.

## File Structure

| File | Change |
|---|---|
| `kubed/mcp/client.py` | **New.** `Client`, `current`, `_Clients`, the built-in rows and ignored names |
| `kubed/mcp/delivery.py` | `Resolved.client` (`:283`); `_Resolver` holds `_Clients` (`:521`) and `resolve` takes the pair (`:547`); `_client_infos` beside `_client_info` (`:453`); `_known_level` (`:412`) and `_KNOWN_CLIENTS` (`:119`) keyed by name; `_tag_span`; `_ResolveScope.on_request` (`:649`), `_resolve_at_the_seam` (`:678`) and `_resolved` (`:706`) pass the pair |
| `kubed/mcp/app.py` | register `Client` (near `:500`); `add_client` and `ignore_client` beside `delivery_default` (`:865`) |
| `kubed/mcp/_builtins.py` | Task 5, Part B: `ClientSettings` (after `DeliverySettings`), `BUILTINS` (`:162`), `_ClientComponent`, `_builtin_components` (`:451`) |
| `tests/test_client.py` | **New.** The cascade, the table, the rows (Tasks 1 and 5) |
| `tests/test_client_resolution.py` | **New.** One resolution per request, over HTTP (Task 2) |
| `tests/test_client_defaults.py` | Task 3: one test replaced, three added |
| `tests/test_client_span.py` | **New.** The span's attributes (Task 4) |
| `tests/test_client_config.py` | **New.** Part B's section |
| `tests/test_facade.py`, `tests/test_components.py`, `tests/test_config.py`, `tests/test_health.py` | the new module's imports (Task 6); the built-in lists (Part B) |
| `CHANGELOG.md`, the spec files | Task 6 |

## Review Focus

1. **A gateway's own `clientInfo` never names a client,** in `_meta`, in the session, or in
   `raw_name`: with a real `User-Agent` behind it, the client is still found (Task 1, Task 2).
2. **An unknown or malformed `clientInfo` costs nothing.** No name, its `raw_name` kept, no
   exception, and the `User-Agent` still gets its turn (Task 1).
3. **An explicit value wins and never hurts.** It beats every other step; a bad one falls through
   with one warning that cuts the value at 64 characters (Task 1, Task 2).
4. **Resolved once.** Three reads, an `Inject[Client]` and a nested read in one request run the
   cascade once, and a request made inside another shares its answer (Task 2).
5. **Off a request.** stdio has no `User-Agent`, a custom route and a worker have no session, and
   none of them raises: `current()` gives a `Client` (Task 2).

---

### Task 1: `Client`, the table and the cascade (CLT-2 to CLT-8)

**Files:**
- Create: `kubed/mcp/client.py`, `tests/test_client.py`

**Interfaces:**
- Produces: `Client`; `Source`; `_Clients` as in Decided 3, with the built-in rows of CLT-7 and
  the ignored name `agentgateway`. `current()` is Task 2's.

- [ ] **Step 1: Write the failing tests** in `tests/test_client.py` (`pytestmark = pytest.mark.unit`),
  all on `_Clients`, no server. `info(name, version="1")` is a `SimpleNamespace`.
  - `test_client_with_nothing_has_no_name`: `Client()` has every attribute None and `source ==
    "none"`; it is hashable, equal to another `Client()`, and assigning an attribute raises
    `FrozenInstanceError`.
  - `test_the_known_names` parametrized over the table of CLT-7 (`claude-code`, `antigravity-client`,
    `codex-mcp-client`, `gemini-cli-mcp-client`, `Visual Studio Code`, `Visual Studio Code -
    Insiders`, `cursor-vscode`): a request `clientInfo` gives that short name, `raw_name` as sent,
    `version`, and `source == "request"`; the same as the session gives `"session"`.
  - `test_names_match_case_sensitively`: `visual studio code` and `Claude-Code` give `name None`,
    `source "none"`, `raw_name` kept.
  - `test_the_user_agent_names_claude_and_codex`: with no `clientInfo`,
    `claude-code/2.1.337 (claude-vscode, agent-sdk/0.3.337)` gives `claude`, `source "user_agent"`,
    `version "2.1.337"`; `codex-mcp-client/0.172.0` gives `codex`; `CLAUDE-CODE/1` gives `claude`.
    `Go-http-client/1.1`, `node`, `python-httpx/1` and `""` give no name. `user_agent` holds the
    header as sent, and a 300-character one is cut to 256.
  - `test_the_cascade_order`: for each pair, the earlier step wins: explicit `x-mcp-client: acme`
    over a request `clientInfo` of `claude-code`; the request's over a session's
    `codex-mcp-client`; the session's over a user agent of `codex-mcp-client/1`.
  - `test_an_unknown_clientinfo_does_not_stop_the_walk`: request `info("my-sdk", "9")` with user agent
    `claude-code/2` gives `name claude`, `source "user_agent"`, `raw_name "my-sdk"`, `version "9"`.
  - `test_a_gateways_name_is_skipped`: a request `agentgateway` with a session `claude-code` gives
    `claude`, `source "session"`, `raw_name "claude-code"`; `AgentGateway/1.8` is skipped too; a
    request `agentgateway` with only a `claude-code/2` user agent gives `claude`, `"user_agent"`,
    `raw_name None`, `version "2"`.
  - `test_the_explicit_input`: `values = (query, headers)` with lowercased header names. With
    `_Clients("Kb")`, `kb-client` beats `x-mcp-client`, which beats `query["client"]`; the value is
    trimmed and lower-cased (`" Claude "` is `claude`); an unknown token is taken (`name "acme"`,
    `source "explicit"`); a repeated header gives its first value; an empty one is none.
  - `test_a_bad_explicit_value_falls_through_with_one_warning`: `"a b"`, `"-x"`, `"x" * 33` and `"é"`
    each call `warn` once with the source and the value cut to 64 characters, and the next source
    answers; `warn=None` is silent.
  - `test_the_longest_prefix_wins_and_a_higher_layer_breaks_a_tie`: after `add("short",
    client_info=("Visual",))`, `Visual Basic` is `short` and `Visual Studio Code` stays `vscode`;
    `add("mine", client_info=("claude-code",))` makes `claude-code` `mine` (code layer over the
    built-in); a `layer="config"` row is under a `code` row and over a built-in one.
  - `test_adding_rows`: `add("claude", user_agent=("my-wrapper",))` gains the product and keeps the
    built-in ones; `ignore("my-proxy")` skips a `my-proxy-1` `clientInfo`.
  - `test_a_row_that_is_not_valid_is_refused_and_adds_nothing` (`ValueError`): a blank or non-token
    `name`, `client_info=("",)`, `user_agent=(3,)`, a `str` where a tuple is meant, `ignore("")`.
    After each, the table answers as before.
  - `test_a_malformed_clientinfo_is_none`: `object()`, `info(None)`, `info(3)` as request and as
    session give `Client()`'s name and no exception; `raw_name` is None.
  - `test_nothing_to_read`: `resolve(None, None, None)` is `Client()`.
- [ ] **Step 2: Run them and watch them fail** (`ModuleNotFoundError: kubed.mcp.client`).
- [ ] **Step 3: Implement `kubed/mcp/client.py`** with Decided 2 to 6. The built-in rows are the
  table of CLT-7 as a tuple of frozen `_Row(name, client_info, user_agent)`. `__all__ =
  ["Client", "current"]`; `current` is Task 2's, so export it there.
- [ ] **Step 4: Run the task's checks** (Global Constraints) and commit:
  `feat(client): the resolved Client and its cascade (#175)`.

### Task 2: One resolution per request, `current()` and `Inject[Client]` (CLT-11, CLT-12)

**Files:**
- Modify: `kubed/mcp/client.py`, `kubed/mcp/delivery.py`, `kubed/mcp/app.py`
- Create: `tests/test_client_resolution.py`

**Interfaces:**
- Consumes: `_Clients` (Task 1).
- Produces: `Resolved.client: Client`; `kubed.mcp.client.current() -> Client`; `Inject[Client]`;
  `_Resolver.clients: _Clients`, which Task 5 adds rows to.

- [ ] **Step 1: Write the failing tests** in `tests/test_client_resolution.py`, over
  `over_http(server, mode=..., client_info=..., headers=..., params=...)` with a tool `who` that
  returns `dataclasses.asdict(current())`, as `tests/test_delivery_inputs.py`'s `seen` does:
  - `test_each_known_client_is_named_over_http`: parametrized over `mode` (`legacy`, `auto`) and the
    seven names of Task 1. `who` gives the short name; `source` is `"session"` for a legacy
    `tools/call` and `"request"` for `auto`; `raw_name` and `version` are what the client sent.
  - `test_initialize_sees_the_client`: `mcp.instructions(fn)` records the `Resolved` it is given on
    a legacy `initialize`; `resolved.client.source == "request"`.
  - `test_a_gateways_clientinfo_is_skipped_over_http`: `client_info` `agentgateway` plus the header
    `User-Agent: claude-code/2.1.337 (claude-vscode, agent-sdk/0.3.337)`: `name "claude"`,
    `source "user_agent"`, `raw_name None`, and `user_agent` holds the header. (`headers=` overrides
    httpx's own agent.)
  - `test_the_explicit_input_over_http`: header `X-MCP-Client`, the server's `Kb-Client` with
    `header_prefix="Kb"`, and `params={"client": ...}` each name the client, beating a
    `client_info` of `claude-code`, with `raw_name "claude-code"` kept; a bad `client` value falls
    to the `clientInfo` and logs one warning on `kubed.mcp.delivery` naming `query parameter client`.
  - `test_the_client_is_resolved_once_per_request`: patch `_Clients.resolve` to count. One tool that
    calls `current()` three times, takes `client: Inject[Client]`, and reads a resource through
    `ctx.read_resource` that calls `current()`, costs one call.
  - `test_inject_client_is_current_and_hidden`: in a tool, a prompt and a resource template,
    `Inject[Client]` equals `current()`; the tool's input schema has no `client` property; a client
    that sends `client` is refused as DI-14 says.
  - `test_off_a_request`: `current()` outside any server is `Client()`; in an in-memory
    `FastMCPTransport` call (no HTTP) it has no `user_agent` and is named by the `clientInfo`; a
    custom route's handler calling `current()` gets a `Client` with the request's `user_agent`.
  - `test_a_worker_has_the_explicit_header_and_the_user_agent`: modelled on
    `test_a_worker_reads_what_carry_resolved` (`tests/test_tasks.py:754`). A `task=True` tool
    returns `current()`: `X-MCP-Client: claude` gives `name "claude"`, `source "explicit"`; with
    `User-Agent: codex-mcp-client/1` instead it gives `codex`, `"user_agent"`, and `raw_name` is None
    either way (Found 5).
  - `test_resolve_client_outside_a_call_is_refused`: `await mcp.resolve(Client)` raises
    `LookupError` naming it a transient (DI-18).
  - `test_a_resolved_built_by_hand_has_a_default_client`: `Resolved(resources="on", listed=frozenset(),
    via="mcp", prefix=None).client == Client()`.
- [ ] **Step 2: Run them and watch them fail.**
- [ ] **Step 3: Wire it.**
  - `delivery.py`: add `_client_infos(context)` (Decided 7); `_Resolver.__init__` builds
    `self.clients = _Clients(header_prefix)`; `resolve(values, client=None, extensions=None, *,
    warn=True, heard=None)` computes the `Client` from `heard`, else `(client, None)`, passing a
    `warn` callback that does `_warn_once(source, value)` then `log.warning` as `_warning` does
    (DLV-5's wording, naming CLT-4's rule), and returns it as `Resolved(client=...)`; `_ResolveScope`,
    `_resolve_at_the_seam` and `_resolved` pass `heard`. `Resolved.client` per Decided 8.
  - `client.py`: `current()` is `return _resolved().client`, importing `_resolved` inside it.
  - `app.py`: `self.transient(Client, current)` beside `_RESOLVERS[self.server] = ...` (`:503`).
- [ ] **Step 4: Run the new tests, then `tests/test_client_defaults.py`,
  `tests/test_delivery_inputs.py`, `tests/test_handshake.py` and `tests/test_seam.py`** unchanged.
- [ ] **Step 5: Run the task's checks** (Global Constraints) and commit:
  `feat(client): one Client per request, current() and Inject[Client] (#175)`.

### Task 3: Delivery's known clients key by the resolved client (CLT-15, DLV-15)

**Files:**
- Modify: `kubed/mcp/delivery.py`, `tests/test_client_defaults.py`

**Interfaces:**
- Consumes: `Resolved.client` and `_Asked` (Task 2).
- Produces: `_KNOWN_CLIENTS: Mapping[str, _Partial]` keyed by short name, `{"vscode": _Partial(
  resources="off")}`; `_known_level` matching `asked.named.name` and sourcing `known client <name>`.

- [ ] **Step 1: Write the tests** in `tests/test_client_defaults.py`.
  - Replace `test_the_longest_prefix_wins`, which patches the old prefix-keyed table, with
    `test_the_table_is_keyed_by_the_short_name`: patch `delivery._KNOWN_CLIENTS` to
    `{"claude": _Partial(resources="off")}`; a `claude-code` `clientInfo` gets `resources "off"`; a
    `Visual Studio Code` one, no longer in the table, gets `on`. The longest-prefix rule is
    Task 1's `test_the_longest_prefix_wins_and_a_higher_layer_breaks_a_tie`.
  - `test_an_explicit_client_gets_its_row`: `params={"client": "vscode"}` and the header
    `X-MCP-Client: vscode`, with no `clientInfo`, each give `resources "off"`; a header
    `X-MCP-Resources: on` still beats it (level 2 over level 6).
  - `test_a_user_agent_named_client_gets_its_row`: with `_KNOWN_CLIENTS` patched to a `claude` row,
    a `claude-code/2` user agent gets it.
  - `test_delivery_default_still_gets_the_clientinfo_as_sent`: a `client_info` `agentgateway` is the
    `Implementation` `fn` receives (DLV-14 unchanged), while `Resolved.client.name` is None.
- [ ] **Step 2: Run them and watch the first three fail.**
- [ ] **Step 3: Change `_known_level`** (`kubed/mcp/delivery.py:412`) to look up
  `asked.named.name` in `_KNOWN_CLIENTS`, and the table (`:119`) to the one row. `_Asked` carries the
  `Client` as `named`, beside the `clientInfo` it carries for `delivery_default`.
- [ ] **Step 4: Run `tests/test_client_defaults.py` whole.** Every other test in it, and in
  `test_delivery_inputs.py`, `test_listed.py`, `test_skill_cap.py` and `test_resource_tools.py`, passes
  unchanged.
- [ ] **Step 5: Run the task's checks** and commit:
  `refactor(delivery): known clients key by the resolved client (#175)`.

### Task 4: The client on the request's span (CLT-13, TEL-29)

**Files:**
- Modify: `kubed/mcp/delivery.py`
- Create: `tests/test_client_span.py`

**Interfaces:**
- Consumes: `Resolved.client` (Task 2).
- Produces: `_tag_span(client: Client) -> None` in `delivery.py` (Decided 10).

- [ ] **Step 1: Write the failing tests** with the `traced` fixture (`tests/conftest.py:326`),
  clearing its exporter first as `spans` does (`tests/test_telemetry.py:1238`), over `over_http` with
  `QuickMCP("t")`, `otel` off:
  - `test_the_server_span_carries_the_client`: a `tools/call` SERVER span for a `claude-code` / `9`
    client has `mcp.client.name == "claude"`, `mcp.client.raw_name == "claude-code"`,
    `mcp.client.version == "9"`, and `kubed.client.source == "session"` (legacy) or `"request"`
    (`auto`).
  - `test_an_unnamed_client_has_only_what_it_sent`: a `my-sdk` client has `raw_name` and `version`,
    no `mcp.client.name` and no `kubed.client.source`.
  - `test_a_gateways_name_is_on_no_span`: no attribute holds `agentgateway`.
  - `test_the_initialize_and_a_resource_read_spans_carry_it_too`: the legacy `initialize` span, and a
    `resources/read` of a plugin skill (the seam path, `_resolve_at_the_seam`), each carry
    `mcp.client.name`.
  - `test_a_client_is_never_a_metric_label`: with `otel` on (the `metered` fixture), no point's
    attributes name `mcp.client.name`.
  - `test_a_span_that_is_not_recording_costs_nothing`: with the no-op tracer provider, `_tag_span`
    returns None without calling `set_attribute` (patch a recording stand-in that fails).
- [ ] **Step 2: Run them and watch them fail.**
- [ ] **Step 3: Implement `_tag_span`**: `opentelemetry.trace.get_current_span()` imported inside it;
  return when not `is_recording()`; set the four attributes of Decided 10; swallow any exception
  with a `log.debug`. Call it from `_ResolveScope.on_request` after it resolves (not when it shares
  an open resolution) and from `_resolve_at_the_seam`.
- [ ] **Step 4: Run the task's checks** and commit:
  `feat(telemetry): the client on the request span (#175)`.

### Task 5: A server adds rows: `add_client`, `ignore_client` and the `client` section (CLT-9, CLT-10)

Part A is the code API and is small. Part B, the config section, touches the built-ins' lists and is
the part to cut if the section is not wanted (Questions 2).

**Files:**
- Modify: `kubed/mcp/app.py`, `tests/test_client.py`; Part B: `kubed/mcp/_builtins.py`,
  `tests/test_components.py`, `tests/test_config.py`, `tests/test_health.py`
- Create: Part B: `tests/test_client_config.py`

**Interfaces:**
- Consumes: `_Clients.add` and `ignore` (Task 1) through `mcp._resolver.clients` (Task 2).
- Produces: `QuickMCP.add_client(name, *, client_info=(), user_agent=()) -> None`;
  `QuickMCP.ignore_client(*names) -> None`; Part B: `ClientSettings` at the key `client`, fields
  `known: dict[str, str]`, `user_agents: dict[str, str]`, `ignored: list[str]`, all empty by
  default, env `CLIENT_KNOWN`, `CLIENT_USER_AGENTS`, `CLIENT_IGNORED` and flags `--client-known`,
  `--client-user-agents`, `--client-ignored`.

- [ ] **Step 1: Write the failing tests** (Part A in `tests/test_client_resolution.py`):
  - `test_add_client_names_a_new_client_over_http`: `mcp.add_client("acme", client_info=("acme-",),
    user_agent=("acme-agent",))`; a `client_info` `acme-cli` gives `name "acme"`, a `User-Agent:
    acme-agent/3` gives `acme`, `version "3"`.
  - `test_ignore_client_skips_a_proxy`: `mcp.ignore_client("my-proxy")` skips a `my-proxy-1`
    `clientInfo` in front of a real session one.
  - `test_a_bad_row_is_a_valueerror_and_adds_nothing`: `add_client("Bad Name")` raises; the server
    still resolves as before.
  - Part B, in `tests/test_client_config.py`, each through `QuickMCP("t", environ={...})` or
    `config=`:
    - `CLIENT_KNOWN='{"Acme": "acme"}'`, `CLIENT_USER_AGENTS` and `CLIENT_IGNORED='["my-proxy"]'`
      each take effect over HTTP; the flags do the same.
    - the config's rows beat built-in ones, and code rows beat both: with `CLIENT_KNOWN` naming
      `acme-` as `cfg` and `claude-code` as `cfg-claude`, a `claude-code` `clientInfo` is
      `cfg-claude`, and after `add_client("code", client_info=("acme-",))` an `acme-cli` one is
      `code`.
    - an entry that is not a token, an empty prefix or a non-string is dropped with one warning on
      `kubed.mcp.delivery` naming `config client.known`, `config client.user_agents` or `config
      client.ignored`, once when the server is built, and the rest are kept.
    - `config_schema()` has a `client` section with the three fields, and `/config.schema.json`
      serves it.
    - `QuickMCP("t", environ={})`'s config model has the sections `transport`, `server`,
      `telemetry`, `delivery`, `client`, `logging`, `redis`, `store`. Update the three lists that
      say otherwise: `tests/test_components.py:60-84` (two), `tests/test_config.py:920`, and the
      health component names stay as they are, since the component has no `name`.
- [ ] **Step 2: Run them and watch them fail.**
- [ ] **Step 3: Part A.** `add_client` and `ignore_client` are methods on `QuickMCP` next to
  `delivery_default` (`kubed/mcp/app.py:865`), with docstrings in its style naming CLT-9; each calls
  `self._resolver.clients`.
- [ ] **Step 4: Part B.** `ClientSettings` in `kubed/mcp/_builtins.py` after `DeliverySettings`,
  `@config("client")`, the dict and list fields restated as `TelemetrySettings.tags` states its dict
  (`kubed/mcp/telemetry.py:73`), added to `BUILTINS` (`:162`) after `DeliverySettings`.
  `_ClientComponent(Component)` with `section = ClientSettings` and a `register` that, after
  validating each entry as `_Clients.add` does and warning once per bad one on `kubed.mcp.delivery`,
  adds the rest with `layer="config"`; put it in `_builtin_components` (`:451`) after the delivery
  one. Update the `hooks` and ordering rows that name the built-ins in `components.md` (Task 6).
- [ ] **Step 5: Run the task's checks** and commit: `feat(client): add_client, ignore_client and the
  client section (#175)`.

### Task 6: The spec, the facade and the changelog

**Files:**
- Modify: `docs/superpowers/specs/client.md`, `Specification.md`, `delivery.md`, `telemetry.md`,
  `facade.md`, `app.md`, `components.md` (Part B only), `docs/superpowers/plans/README.md`, this
  plan's History header (all in the wiki repository, on `issue-175`);
  `tests/test_facade.py`, `CHANGELOG.md`, and the `docs` pointer.

- [ ] **Step 1: Tests.** In `tests/test_facade.py`, add `kubed.mcp.client` to `FACADES` (`:17`) with
  its `__all__` `{"Client", "current"}` (the exports table, `:151`) and no re-exports (`:96`); add a
  fresh-interpreter test beside `test_importing_the_queue_loads_no_server_library` (`:408`):
  `import kubed.mcp.client` loads no `fastmcp`; and an entry in the standard-library-only list
  (`:353`) `("kubed.mcp.client", set(), set())`. Also assert `Client` is not in `kubed.mcp.__all__`.
- [ ] **Step 2: The spec rows.** Drop *(proposed)* from every row CLT-2 to CLT-16 that was built,
  from TEL-29, and fold DLV-15's note into DLV-15's own text. Then:
  - `Specification.md`: the Client row loses its tag; the Telemetry row's tag goes.
  - `delivery.md` DLV-11: seven attributes become eight, adding `client`, "the resolved `Client`
    (CLT-2)"; DLV-14 and DLV-15 as the plan built them.
  - `facade.md`: FAC-2 says thirteen modules and gains the row `kubed.mcp.client` | `Client`,
    `current`; FAC-11 names its imports.
  - `app.md`: after the `delivery_default` line (`:123`), `mcp.add_client` and `mcp.ignore_client`
    (CLT-9).
  - `components.md` (Part B only): CMP-4 nine built-in components and seven with a section, CMP-9
    seven sections with `client` at the key `client` (CLT-10), the hook order rows (`:166`), and the
    area's row in `Specification.md`.
  - If Part B is cut, remove CLT-10 from `client.md`, leaving its id a gap, and leave
    `components.md` alone.
  - Keep each file's 100-column lines, and no dates, issue numbers or names.
- [ ] **Step 3: The plans' README.** Its `### 2026-12-08` line, "plan, proposed; not built.", becomes
  "plan, shipped in <version>." The controller fills `<version>` after the release, and this plan's
  History header changes from "Proposed; not built" to "Shipped in <version> (PR #n)", with what was
  overtaken.
- [ ] **Step 4: The changelog.** Under `[Unreleased]`, `### Added`, one line each:
  - `` `kubed.mcp.client.current()` and `Inject[Client]` name the calling client (`claude`, `codex`,
    `gemini`, `antigravity`, `vscode`, `cursor`) from an explicit `X-MCP-Client`, its `clientInfo`
    or its `User-Agent`. ``
  - `` The request's span carries `mcp.client.name`. ``
  - `` `mcp.add_client` and `mcp.ignore_client` add to the table of known clients. ``
  - `### Changed`: `` A client named by `?client=vscode`, as well as by its `clientInfo`, now gets
    the VS Code resource tools. ``
- [ ] **Step 5: The checks** (Global Constraints), then the wiki commit
  `docs: the resolved client, built (#175)`, then one repo commit moving the `docs` pointer, and the
  code commits already made. The wiki's `master` is never pushed.

## Questions for the controller

1. **One delivery test changes.** `tests/test_client_defaults.py::test_the_longest_prefix_wins`
   monkeypatches the private `_KNOWN_CLIENTS` with prefix keys, which the re-keyed table (DLV-15)
   makes meaningless; every other delivery test passes unchanged. The alternative that changes
   none, keeping the table prefix-keyed on `Client.raw_name`, gives a client named by
   `?client=vscode` or a `User-Agent` no delivery row. The plan takes the first.
2. **Task 5, Part B, the `client` config section,** is the one part that touches the built-ins'
   lists (CMP-4, CMP-9 and four tests) and the served config schema. `add_client` and `ignore_client`
   already cover a server's own code. Cut Part B if config rows are not wanted yet.
3. **An unknown `clientInfo` gives `name` None** (CLT-3), its `raw_name` kept, rather than a slug of
   the raw name. A hook that wants a default member name for any client reads `raw_name`.
4. **`Client` shares a name with `fastmcp.Client`,** the test client. It lives in `kubed.mcp.client`
   and is not re-exported from `kubed.mcp` for that reason. A different class name (`Caller`,
   `ClientIdentity`) would let the facade export it.
5. **A worker has no `clientInfo`** (Found 5), so its `Client` is the explicit header's or the
   `User-Agent`'s. Carrying the resolved name for a tasked call is a `TasksComponent` `carry`
   function today (TSK-6); Hotline can do it. Not planned here.
6. **Epic 11's seam.** The `Caller` in `kubed/mcp/resources.py` on `issue-177` carries the whole
   `Resolved`, so `caller.delivery.client` works the moment this lands, and RES-3's *(proposed, with
   the resolved client)* is satisfied with no change there. A `Caller.client` property is one line
   in that epic, after this merges.
7. **The gateway's `agentgateway` rung is defensive:** the homelab's backends are all stateful, so
   the real `clientInfo` arrives. The plan builds it anyway (CLT-6): it costs one list entry.
8. **AGENTS.md has no venv recipe.** The one in Global Constraints is what worked; a line in
   AGENTS.md would save the next agent the search.

## Open questions for Dr K

- **Weak User-Agent guesses only without `clientInfo` (CLT-7).** Ruled overnight on your "when in
  doubt" rule, and built: the `Go-http-client` (antigravity) and `node` (gemini) rows answer only
  when the request carried no `clientInfo` at all, as behind a gateway that keeps no session. The
  final review found Claude Desktop through `mcp-remote` (`clientInfo` `claude-ai`, User-Agent
  `node`) resolving as `gemini` when the rows answered whatever `clientInfo` said. Antigravity and
  the Gemini CLI send their own known `clientInfo`, so nothing is lost. Reverse it, or keep it?
