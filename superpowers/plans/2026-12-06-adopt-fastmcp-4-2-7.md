# Adopt FastMCP 4.2.7: a read's scopes open before FastMCP looks it up: plan

> **History.** Written 2026-12-06 for Dr K. It is the plan of record for #168, built in #169 on
> `issue-168`, which merges into `main`. It adds [app](../specs/app.md) APP-19 and
> [logging](../specs/logging.md) LOG-8, and edits APP-6, [config](../specs/config.md) CFG-19,
> [telemetry](../specs/telemetry.md) TEL-19, TEL-20 and TEL-21, and [package](../specs/package.md)
> PKG-9. TEL-14 is unchanged. Approved on #169 (2026-12-06), with every choice marked
> **(settled here)** standing, and the mounted-server gap of design item 6 accepted for now.
> **Overtaken:** nothing yet.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** kubed-mcp runs on FastMCP 4.2.7 and later. A `resources/read` pins its plugins once,
resolves once and has its gateway prefix taken off before FastMCP's early lookup. No credential
reaches a log line however its `@` is spelt, and the cap is lifted.

**Architecture:** FastMCP 4.2.7 (PrefectHQ/fastmcp#7055) looks a read's URI up through every
provider inside `FastMCP.read_resource`, before it builds the middleware chain. kubed-mcp opens its
per-request scopes in that chain, so the lookup ran outside them. A new middleware on FastMCP's
low-level server opens the same scopes around the whole read, right after `FastMCPServerMiddleware`,
which is the seam `_listen.py` already uses. The component middlewares stay where they are and share
what the seam opened. Labels are re-checked on a real 4.2.7 run. The span test follows FastMCP's new
parenting. The two userinfo maskers learn `%40`, and a log filter masks FastMCP's
`Error reading resource` line.

**Tech Stack:** Python 3.11–3.14, FastMCP 4.2.7 (`fastmcp>=4.2.7,<5` once Task 5 lands), the MCP SDK
v2 low-level server (`ServerRequestContext`, server middleware), OpenTelemetry SDK, pytest, ruff.

**Spec:** #168's debug report and Dr K's rulings on #168 (2026-12-06, `spec approved`). There's no
separate design file: this plan is the record, and its tasks write the requirement text into
`docs/superpowers/specs/`.

## The design this settles

Dr K's rulings, not to be reopened:
- **Option A.** The request's scopes open at FastMCP's low-level hook (`mcp.server._mcp_server.middleware`),
  before the early lookup. A test fails if FastMCP moves the lookup or the seam. The private name and
  why it is used are recorded where the others are: the spec beside APP-5's `_state_store` and
  APP-13's route list, and the module docstring as in `_listen.py`.
- **`%40` counts as `@`.** Both maskers end userinfo at a literal `@` or at `%40`, as selenium-flow's
  ERR-19 does. FastMCP's `Error reading resource {uri!r}` line is masked on the logger it is written on.
- **The order:** the pin, then the labels on a real 4.2.7 run, then the cap.
- **Spans:** FastMCP's change. The test and its comment change; TEL-14 doesn't.

Where the report left a detail open, the choice made here is marked **(settled here)**.

1. **One middleware at the seam, for `resources/read` only (settled here).** `_ReadScopes` in a new
   `kubed/mcp/_seam.py` acts only on a request (`ctx.request_id is not None`) whose `ctx.method` is
   `"resources/read"` and whose `ctx.params["uri"]` is a `str`. Every other message goes straight
   through. Only `read_resource` looks up before its chain in 4.2.7, so every other method keeps its
   scopes where they are now.
   - Task 1 pins this with a one-view-call test for `prompts/get`. If a later FastMCP adds an early
     lookup there, that test fails.
2. **Right after `FastMCPServerMiddleware`, not ahead of it (settled here).** Ruling 1 asks for
   "before the early lookup". Ahead of the seam would also be before it, but `FastMCPServerMiddleware`
   binds the request context there (`bind_request_context(ctx)`), and `request_values()` needs that
   binding to read the HTTP headers the resolution walks (DLV-3). Its seam span is open there too, so
   a pin failure raised at our middleware is still traced. The handler, and so `read_resource` and its
   lookup, runs inside `call_next`.
   - `_ListenUntraced` keeps its place ahead of the seam, so the list reads
     `[_ListenUntraced, FastMCPServerMiddleware, _ReadScopes, RequestStateBoundary, …]`.
3. **What it opens, in this order, around `call_next`.** These are today's component order
   (app.py:463-492).
   1. **The call slot (APP-6, DI-8).** Ruling 1 names three scopes. The call slot is a fourth,
      **(settled here)**, because the early lookup runs the view, and a view or a `delivery_default`
      that asks for a transient outside a slot gets one torn down only with the singletons (DI-10):
      one leaked per read. Opening it at the seam puts a read's transient teardown outside the call
      metrics' timing. APP-6 says so.
   2. **The resolution (DLV-3).** It is resolved from the low-level context:
      - `request_values()`;
      - the clientInfo from the request's `_meta` (`ctx.params["_meta"]`), then from the session
        (`ctx.session.client_params.client_info`);
      - the extensions from `ctx.session.client_capabilities`.

      The answer is the one the component `_ResolveScope` gives for the same request, warnings
      included (`warn=True`: a read is never `initialize`).
   3. **The pin slot (PLUG-51).** It is opened as `_PinScope` opens it. The seam owns the slot, so it
      is the seam that logs a pin failure, once. The nested component `_PinScope` still raises the
      pin's error inside the chain, so the call metrics record the read as failed, as now.
   4. **The prefix (GW-4).** `ctx.params["uri"]` is taken as `_TakeThePrefix` takes it, and the read
      goes on with `dataclasses.replace(ctx, params={**ctx.params, "uri": passed})`. An error raised
      for `passed` is renamed to the address as sent by `gateway._as_sent`.
4. **The component middlewares share what the seam opened.**
   - `_ResolveScope` and `_PinScope` already share an open resolution or slot (delivery.py:660,
     plugins.py:1256).
   - `_CallScope` learns to share, but only the call the seam opened for this same request. A
     request made inside the read (a resource's own `ctx.read_resource`) still opens its own call,
     and so does one made inside a tool, as now. The seam sets `_SEAM_CALL` to its call. The
     component `_CallScope` shares when `_SEAM_CALL.get() is _CALL.get()` and that call's container
     is its own. While it runs `call_next`, it sets `_SEAM_CALL` back to None, so nothing nested
     shares it.
   - The component `_TakeThePrefix` stays for `skills/get`, `rules/get`, `resources/directory/read`,
     and for a nested read. For a wire read it finds nothing to take.
5. **Without the seam.** No `_mcp_server`, no `middleware` list, or no `FastMCPServerMiddleware` in
   it: one warning on `kubed.mcp._seam`, naming only the error's type when there is one, and nothing
   installed. The read is served with the component scopes alone, as on 4.2.6, and FastMCP's lookup
   pins and resolves on its own. Installing never raises.
6. **Not covered (settled here):** a `QuickMCP` mounted on another server. The parent's read reaches
   the child's `read_resource` through a provider, never through the child's low-level server. So the
   child's early lookup still pins outside the child's slot. Nothing kubed-io runs mounts a `QuickMCP`.
   APP-19 says so.
7. **Labels.** `_read_labels` reads `slot.pin` (plugins.py:2127). With the seam the pin is in the slot
   before the chain runs, so the label should resolve. Task 2 confirms it on a real 4.2.7 run, and
   fixes `_ReadObserver` or `_read_labels` from what the run shows if it doesn't. The URI the observer
   sees is FastMCP's canonical one (`context.message.uri`), and TEL-21 says so.
8. **`%40` (settled here).**
   - **Separators.** A separator is a literal `@` or `%40` (no letters, so case doesn't arise), and
     userinfo ends at the last separator, exactly where today's rules say "the last `@`".
     `test://user%3Ahunter2%40host` masks to `test://***@host`, the `***@` form CFG-19 already writes.
   - **Not decoded first,** as selenium-flow ruled: `p%2540ss` holds no `%40` separator, so a
     password holding an encoded `%40` is cut whole at the real separator after it.
   - **Over-masking is accepted.** A `%40` in a path makes everything before it masked. CFG-19 already
     accepts over-masking an `@` in a path.
   - **The probe.** `_split_userinfo` follows the same rule, an ambiguous `%40` after `?` or `#`
     included. `_ready` refuses a userinfo that ended at `%40` as `invalid address`, never probed,
     because its credentials could only be guessed.
9. **The log filter (settled here): on `fastmcp.server.server`, the logger FastMCP writes the line
   on.** A logger's filters see only records logged on that logger, never a child's propagated ones,
   so a filter on `fastmcp` would miss it. `_MaskUserinfo` is one module-level `logging.Filter`,
   added in `Logs.__init__`, so it is on from import whether or not the setup runs.
   - It rewrites only a record whose text held userinfo. The message becomes the masked
     `getMessage()` with `args = None`.
   - With `exc_info`, the traceback is rendered, masked, and kept in `exc_text`. `exc_info` is
     cleared only when masking changed the traceback, so no handler, the OTLP log exporter included,
     re-renders the unmasked exception.
   - It never drops a record. `logs.py` still imports no FastMCP.
   - A test pins the logger name, so it fails if FastMCP moves the line.
10. **The floor (settled here): `fastmcp>=4.2.7,<5`.** Task 3's span test asserts 4.2.7's parenting,
    and Task 1's one-view-call test pins 4.2.7's lookup, so 4.2.6 no longer passes the suite.

## Global Constraints

- `from __future__ import annotations` at the top of every module. `kubed/` gets no `__init__.py`.
- **No public name changes.** `_ReadScopes`, `_SEAM_CALL`, `_open_the_seam`, `_resolve_at_the_seam`,
  `_pinned_around`, `_taken`, `_MaskUserinfo` and `MASKED_LOGGERS` are private or module-level
  constants. `kubed.mcp.__all__` is unchanged.
- `logs.py` imports no FastMCP. `_seam.py` imports FastMCP's low-level names inside
  `_open_the_seam` only, as `_listen.py` does.
- Installing the seam never raises. A missing seam logs one warning naming only an error's type.
- **Tests:** no network beyond localhost. Every server is built with `config=`.
- **FastMCP for Tasks 1–4.** Install as CI does, then put 4.2.7 over the cap until Task 5 lifts it:
  `pip install -e '.[test,tasks]' && pip install 'fastmcp[tasks]==4.2.7'`. pip warns of the conflict.
  Every check in Tasks 1–4 runs on 4.2.7.
- **Checks, as CI runs them:**
  - `lint.yml`: `ruff check .` (CI adds `--output-format=github`).
  - `test.yml`: `pytest` (CI adds `--junit-xml=dist/test-results.xml`), on 3.11 and 3.14 for a pull
    request, with Redis at `STORE_TEST_REDIS_URL`. Its tests skip when the variable is unset.
- **The wiki.** Spec edits are left in the `docs/` checkout. The job commits them on the wiki branch
  `issue-168` and moves the pointer here. No git runs inside `docs/`, and the wiki's `master` is
  never pushed. Spec text is in the present tense, with no issue numbers.
- **Release:** a patch, but only by Dr K's own `release:patch` label on the pull request. No task
  adds it: without it, merging releases nothing.

## Review Focus

1. **A read through the `read_resource` tool (DLV-7).** It is one view call for the `tools/call` and
   its nested read, and the read is labelled by the layer: the tool's scopes are component-level and
   the nested lookup runs inside them (Task 1,
   `test_a_read_through_the_tool_calls_the_view_once`).
2. **A prefixed read whose prefix comes from the header,** over HTTP. FastMCP's lookup and every
   provider see the plain address, and a miss names the address as sent (GW-4) (Task 1,
   `test_a_prefixed_read_is_taken_before_fastmcp_looks_it_up`, `test_a_prefixed_miss_names_the_address_as_sent`).
3. **A client whose clientInfo is only in `_meta`** (the default era), and one whose clientInfo is only
   in its session (`mode="legacy"`). The seam resolves as the component scope does, and a
   `delivery_default` keyed on clientInfo picks the same prefix (Task 1,
   `test_the_seam_resolves_as_the_middleware_does`).
4. **A view that raises.** The read fails with the pin's error, its `-32603` logged once, at error, by
   the seam, and the call metrics' point is an error (Task 1,
   `test_a_failed_pin_fails_the_read_and_is_logged_once`).
5. **A password holding `%2540`, and a `%40` in a path.** The first is cut whole at the real
   separator. The second over-masks and shows no credential (Task 4,
   `test_userinfo_ends_at_either_spelling`).

---

### Task 1: A read's scopes open at FastMCP's seam

**Files:**
- Create: `kubed/mcp/_seam.py`. Its module docstring records:
  - why: 4.2.7 looks a read's URI up before the middleware chain;
  - the private name `_mcp_server` and FastMCP's `FastMCPServerMiddleware`;
  - why it stands right after that middleware (design item 2);
  - what happens without it (design item 5).
- Modify: `kubed/mcp/app.py`:
  - `_CallScope.on_request` (91-104) shares the seam's call;
  - `QuickMCP.__init__`, after line 492: `_open_the_seam(self.server, _ReadScopes(self._container, self._resolver, self._plugins))`.
- Modify: `kubed/mcp/delivery.py`: new `_resolve_at_the_seam` beside `_ResolveScope`.
- Modify: `kubed/mcp/plugins.py`: `_PinScope.on_request`'s body moves into `_pinned_around`, which
  both callers use.
- Modify: `kubed/mcp/gateway.py`: `_TakeThePrefix._ask` and the take become `_taken`, which both
  callers use.
- Create: `tests/test_seam.py`.
- Modify: `docs/superpowers/specs/app.md`: APP-6 and the new APP-19.

**Interfaces:**
- Consumes: `_Call`, `_CALL` (container.py); `_Resolver`, `_RESOLVED`, `_valid_client`,
  `_extension_ids`, `_CLIENT_INFO`, `request_values` (delivery.py); `_PINS`, `_Slot`,
  `_PinScope._fail` (plugins.py); `_plain`, `_as_sent`, `prefix` (gateway.py).
- Produces:
  - `_seam._SEAM_CALL: ContextVar[_Call | None]`, default None;
  - `class _seam._ReadScopes`, built as `_ReadScopes(container: Container, resolver: _Resolver, plugins: Plugins)`,
    with `async def __call__(self, ctx: Any, call_next: Any) -> Any`;
  - `_seam._open_the_seam(server: FastMCP, scopes: _ReadScopes) -> None`, which never raises;
  - `delivery._resolve_at_the_seam(resolver: _Resolver, ctx: Any) -> Resolved`;
  - `plugins._pinned_around(plugins: Plugins, call: Callable[[], Awaitable[T]]) -> T`;
  - `gateway._taken(sent: str, ask: Callable[[str], Awaitable[T]]) -> T`. It calls `ask(sent)` when
    `_plain(sent, prefix())` is `sent`, else `ask(passed)`, and renames what that raises by `_as_sent`.

- [ ] **Step 1: Run the suite on 4.2.7 and record the failures**

Run: `pytest -q 2>&1 | tail -40`
Expected: 8 failures, among them `test_a_set_the_view_serves_is_what_its_request_reads`,
`test_no_point_carries_a_served_uri` and `test_profiles_and_otel_link_each_root_span`. Name all 8 in
the task's report. Any of them this plan's tasks don't reach is a finding for Dr K, not for this run.

- [ ] **Step 2: Write the failing tests** in `tests/test_seam.py`

Servers come from `kit(tmp_path)` and clients from `over_http`, both in `tests/gateway_server.py`. A
view counts its calls: `mcp.plugin_view(lambda: View(None, lambda p: calls.append(1) or True))`, the
appends counted once per view call through a `seen` list in the outer lambda.

```python
async def test_a_read_calls_the_view_once(tmp_path):
    # Client(mcp.server): read skill://lib/guide/SKILL.md -> exactly 1 view call
    # (fails on 4.2.7 today with 2: the early lookup pinned outside the slot)

async def test_a_prompt_render_calls_the_view_once(tmp_path):
    # get_prompt of the kit's prompt -> exactly 1 view call (design item 1's guard)

async def test_a_read_through_the_tool_calls_the_view_once(tmp_path):
    # call_tool("read_resource", {"uri": "skill://lib/guide/SKILL.md"}) -> 1 view call

async def test_the_read_scopes_stand_right_after_fastmcps_seam(tmp_path):
    from fastmcp.server.low_level import FastMCPServerMiddleware
    kinds = [type(m) for m in kit(tmp_path).server._mcp_server.middleware]
    at = kinds.index(FastMCPServerMiddleware)
    assert kinds[at + 1] is _ReadScopes

async def test_a_prefixed_read_is_taken_before_fastmcp_looks_it_up(tmp_path, monkeypatch):
    # header "kb": read skill://kb/lib/guide/SKILL.md over_http succeeds, and a spy on
    # FastMCP._canonical_resource_uri records only "skill://lib/guide/SKILL.md"

async def test_a_prefixed_miss_names_the_address_as_sent(tmp_path):
    # header "kb": read kb+prompt://lib/none.md -> MCPError whose message holds
    # "kb+prompt://lib/none.md", and "'prompt://lib/none.md'" not in it

@pytest.mark.parametrize("mode", ["auto", "legacy"])
async def test_the_seam_resolves_as_the_middleware_does(tmp_path, mode):
    # mcp.delivery_default(fn): fn(info) answers via="local" when info.name == "probe", else None
    # over_http(mcp, header="kb", mode=mode, client_info=Implementation(name="probe", version="1"))
    # the view records delivery._RESOLVED.get(), and a template resource data://seen/{x} does too
    # reading data://seen/1: both the same (resolver, Resolved) pair, its via "local", its prefix "kb"

async def test_a_reads_view_and_handler_share_one_call(tmp_path):
    # the view records _CALL.get(); a template resource data://seen/{x} records _CALL.get()
    # reading data://seen/1: both the same object, not None

async def test_a_nested_read_opens_its_own_call(tmp_path):
    # a tool records _CALL.get(), then ctx.read_resource("data://seen/1"), which records its own:
    # the two differ, as before the seam

async def test_a_failed_pin_fails_the_read_and_is_logged_once(tmp_path, caplog):
    # mcp.plugin_view(a view raising RuntimeError("view"))
    # read skill://lib/guide/SKILL.md -> MCPError code -32603 "Internal server error"
    # exactly one record "plugin pin failed: RuntimeError: view" on kubed.mcp.plugins

def test_a_server_without_the_seam_warns_once_and_still_serves(tmp_path, caplog):
    # as test_a_changed_fastmcp_server_warns_once_and_still_serves (test_telemetry.py:2187):
    # strip FastMCPServerMiddleware, call _open_the_seam again: one WARNING on kubed.mcp._seam
    # naming "no FastMCPServerMiddleware"; a read still succeeds

def test_a_server_without_a_low_level_server_warns_once(caplog):
    # _open_the_seam(types.SimpleNamespace(), scopes): one WARNING naming "AttributeError"
```

A `delivery_default` function answers any object with `resources`, `listed`, `via` and `max`
(`delivery.Delivery`). Write it as `tests/test_delivery_inputs.py` writes one.

- [ ] **Step 3: Run them to verify they fail**

Run: `pytest tests/test_seam.py -v`
Expected: collection fails with `ModuleNotFoundError: No module named 'kubed.mcp._seam'`.

- [ ] **Step 4: Implement design items 1 to 5**

`_ReadScopes.__call__`:
- passes a message design item 1 excludes straight through;
- otherwise opens the call (`_Call(container)`, setting `_CALL` and `_SEAM_CALL`, `async with call.stack`);
- then the resolution: `_RESOLVED` is set to `(resolver, _resolve_at_the_seam(resolver, ctx))`
  unless one for this resolver is open;
- then `_pinned_around(plugins, lambda: _taken(uri, ask))`, where `ask(passed)` is `call_next(ctx)`
  when `passed == uri`, else `call_next(dataclasses.replace(ctx, params={**ctx.params, "uri": passed}))`;
- resets every ContextVar in `finally`, in reverse.

`_open_the_seam` inserts at the index after `FastMCPServerMiddleware`, with `_listen.py`'s shape and
warning text: `"reads may pin their plugins twice: FastMCP's server has changed (%s)"`.

`_CallScope.on_request` follows design item 4. `_PinScope.on_request` becomes
`return await _pinned_around(self._plugins, lambda: call_next(context))`, its behaviour unchanged.
`_TakeThePrefix`'s two hooks call `_taken`.

- [ ] **Step 5: Run the tests to verify they pass**

Run: `pytest tests/test_seam.py tests/test_plugin_views.py tests/test_gateway.py tests/test_gateway_addresses.py tests/test_gateway_text.py tests/test_delivery_inputs.py -v`
Expected: PASS, `test_a_set_the_view_serves_is_what_its_request_reads` included (2 calls).

- [ ] **Step 6: The spec**

APP-6's second sentence becomes: "Only the call metrics (TEL-16) come before it, when `otel` is on,
so they record what the client received. A `resources/read`'s slot opens earlier still, at FastMCP's
low-level server (APP-19), so its teardown is outside the metrics' timing."

APP-19, after APP-6:

> **APP-19.** FastMCP asks every provider for a `resources/read`'s address before its middleware
> runs. So, for a `resources/read` alone, `QuickMCP` opens the request's call slot (APP-6), resolves
> its inputs (DLV-3), opens its pin (PLUG-51) and takes its gateway prefix off (GW-4), in that order,
> before FastMCP looks the address up. The middleware that does this for every other request shares
> what is open. A request made inside the read opens its own call slot, as it does anywhere else, and
> shares the rest.
>
> The scopes open in a middleware of FastMCP's low-level server, reached through the private
> `mcp.server._mcp_server`, right after FastMCP's own `FastMCPServerMiddleware`, where the request's
> HTTP request and session are bound. Without that server, its `middleware` list, or FastMCP's
> middleware in it, one warning is logged on `kubed.mcp._seam`, naming only the error's type when
> there is one. The read is then served with the scopes the middleware opens, and FastMCP's lookup
> pins and resolves on its own. A `QuickMCP` mounted on another server is reached through a provider,
> never its low-level server, and its lookup pins on its own too.

- [ ] **Step 7: Checks and commit**

Run: `ruff check . && pytest`
Expected: ruff clean; every test passes but the ones Tasks 2 and 3 own:
`test_no_point_carries_a_served_uri`, its label neighbours, `test_profiles_and_otel_link_each_root_span`,
and any Step 1 named outside this plan.

```bash
git add kubed/mcp/_seam.py kubed/mcp/app.py kubed/mcp/delivery.py kubed/mcp/plugins.py kubed/mcp/gateway.py tests/test_seam.py
git commit -m "fix(plugins): a read's pin, resolution and prefix open before FastMCP looks it up"
```

### Task 2: Read labels on a real 4.2.7 run

**Files:**
- Modify, only if Step 1 still fails: `kubed/mcp/_metrics.py` (`_ReadObserver`) or
  `kubed/mcp/plugins.py` (`Plugins._read_labels`).
- Test: `tests/test_telemetry.py`, section `# -- resource reads (TEL-21)`.
- Modify: `docs/superpowers/specs/telemetry.md`: TEL-21.

**Interfaces:**
- Consumes: Task 1's seam; `Plugins._read_labels(uri) -> _ReadLabels | None`, which reads `slot.pin`.
- Produces: nothing new.

- [ ] **Step 1: Run the label tests**

Run: `pytest tests/test_telemetry.py -v -k "read or series or label or pins"`
Expected: PASS, `test_no_point_carries_a_served_uri` and `test_many_files_of_one_skill_are_one_series`
included. If either fails, print in `_ReadObserver._label`, temporarily:
- `uri`;
- `_PINS.get()`;
- whether the slot's `pin` is None;
- the point's attributes.

Then fix the cause the run shows in `_ReadObserver` or `_read_labels`, and name it in the task's
report. Neither test is weakened.

- [ ] **Step 2: Write the canonical-URI test**

```python
async def test_a_respelled_read_is_labelled_by_what_it_resolved_to(metered):
    # resourced-style server: static data://about and template data://{name}
    # read data://abou%74 (FastMCP 4.2.7 resolves it to data://about)
    assert labelled(duration_points(metered, ...)) == [(("data://{name}", None, None), 1)]
    # and no attribute of the point holds "abou%74"
```

If the run shows 4.2.7 doesn't respell `%74`, use PR #7055's own example, `%73` for `s`, on a URI
holding an `s`.

- [ ] **Step 3: Run it to verify it passes**

Run: `pytest tests/test_telemetry.py -v -k respelled`
Expected: PASS. It may pass at once: it pins TEL-21's new sentence, not a fix.

- [ ] **Step 4: TEL-21.** The bullet "The URI is the one the server's providers saw: never with a
gateway prefix (GW-4), and never a templated URI's values, so the series stay bounded." becomes:
"The URI is the one the server's providers saw: never with a gateway prefix (GW-4), the one FastMCP
resolved another spelling of it to (`%73` for `s`), and never a templated URI's values, so the series
stay bounded."

- [ ] **Step 5: Checks and commit**

Run: `ruff check . && pytest`
Expected: all pass but `test_profiles_and_otel_link_each_root_span` (Task 3).

```bash
git add tests/test_telemetry.py   # and _metrics.py / plugins.py if Step 1 changed them
git commit -m "test(telemetry): a read is labelled from the URI FastMCP resolved"
```

### Task 3: The span test follows FastMCP's parenting

**Files:**
- Modify: `tests/test_telemetry.py:1664-1694`, `test_profiles_and_otel_link_each_root_span`.

- [ ] **Step 1: Run it and read which assertion fails**

Run: `pytest tests/test_telemetry.py -v -k test_profiles_and_otel_link_each_root_span`
Expected: FAIL on 4.2.7.

- [ ] **Step 2: Rewrite the comment and the assertions**

The comment at 1684-1685 becomes:

```python
    # FastMCP takes a valid _meta trace context as the server span's parent and keeps an
    # ambient span only as a link, so in-process too the server's span has a remote
    # parent and is a root, as it is behind a real transport.
```

The test gains:

```python
    (server,) = [s for s in spans.get_finished_spans() if s.kind == SpanKind.SERVER]
    assert server.parent is not None and server.parent.is_remote
```

`("start", "tools/call ping") in EVENTS` and `("end", "tools/call ping") in EVENTS` stay. The
`("start", "tools/call") not in EVENTS` line follows the run. If the client's span is now also a
root to the processor, it becomes `in`, and the comment says the client's span is a root of its
own. The `profiles stopping` assertions and `server_spans(spans) == ["tools/call ping"]` stay.

- [ ] **Step 3: Run it to verify it passes**

Run: `pytest tests/test_telemetry.py -v -k "root_span or link"`
Expected: PASS.

- [ ] **Step 4: Checks and commit**

Run: `ruff check . && pytest`
Expected: all pass on 4.2.7.

```bash
git add tests/test_telemetry.py
git commit -m "test(telemetry): an in-process server span is a root under FastMCP 4.2.7"
```

### Task 4: No userinfo reaches a log line, however its `@` is spelt

**Files:**
- Modify: `kubed/mcp/_config.py:1542-1565`, `_userinfo_masked`.
- Modify: `kubed/mcp/telemetry.py:296-309`, `_split_userinfo`; `_ready` (388-417).
- Modify: `kubed/mcp/logs.py`: `MASKED_LOGGERS = ("fastmcp.server.server",)`, `_MaskUserinfo`,
  `Logs.__init__`.
- Test: `tests/test_config_sources.py` (beside line 1414), `tests/test_telemetry.py` (the `_where`
  and `_ready` tests), `tests/test_logging.py`.
- Modify: `docs/superpowers/specs/config.md` CFG-19; `telemetry.md` TEL-19, TEL-20;
  `logging.md` the new LOG-8.

**Interfaces:**
- Produces:
  - `_split_userinfo(rest: str) -> tuple[str | None, str] | None`, unchanged in shape. `_ready`
    refuses a split whose userinfo is followed in `rest` by `%40` rather than `@`.
  - `class _MaskUserinfo(logging.Filter)` with `filter(self, record) -> bool`, always True.

- [ ] **Step 1: Write the failing tests**

```python
@pytest.mark.parametrize(("text", "masked"), [
    ("test://user:hunter2@host", "test://***@host"),
    ("test://user%3Ahunter2%40host", "test://***@host"),
    ("'test://user%3Ahunter2%40host'", "'test://***@host'"),
    ("http://u:p%2540ss@host/x", "http://***@host/x"),       # an encoded %40 is cut whole
    ("http://host/a%40b", "http://***@b"),                   # over-masked, never leaked
    ("redis://h:6379/0", "redis://h:6379/0"),
])
def test_userinfo_ends_at_either_spelling(text, masked):
    assert _userinfo_masked(text) == masked

# test_telemetry.py
# _where("http://user%3Apw%40pyro:4040") == "pyro:4040"
# _where("http://pyro:4040/?a=b%40c") == "an address with no host"   # after ?, ambiguous
# _ready("http://user%3Apw%40pyro:4040") raises ValueError            # never probed

# the logs tests
def test_a_resource_error_line_is_masked():
    record = logging.LogRecord("fastmcp.server.server", logging.ERROR, __file__, 1,
                               "Error reading resource %r", ("test://user%3Ahunter2%40host",), None)
    assert _MaskUserinfo().filter(record)
    assert record.getMessage() == "Error reading resource 'test://***@host'"

def test_a_masked_traceback_is_rendered_and_its_exception_dropped(): ...
    # exc_info from raising ValueError("test://u:hunter2@h"): exc_text holds "***@h", not "hunter2";
    # exc_info is None. A record with no userinfo keeps its exc_info.

@pytest.mark.parametrize("uri", ["test://user:hunter2@host", "test://user%3Ahunter2%40host"])
async def test_no_record_of_a_failed_read_holds_the_password(caplog, uri):
    # QuickMCP("masked", config={}); @mcp.resource("test://{rest*}") raising ValueError("boom")
    # read uri through Client -> MCPError
    # every record: "hunter2" not in record.getMessage() + (record.exc_text or "")
    # at least one record named "fastmcp.server.server" starts "Error reading resource"
    #   (fails if FastMCP moves the line)
```

- [ ] **Step 2: Run them to verify they fail**

Run: `pytest tests/test_config_sources.py tests/test_telemetry.py tests/test_logging.py -v -k "userinfo or where or ready or masked or password"`
Expected: the `%40` cases and the log tests fail; `_MaskUserinfo` raises `ImportError`.

- [ ] **Step 3: Implement design items 8 and 9**

Both maskers find the last separator with one regex, `@|%40`.

- [ ] **Step 4: Run them to verify they pass**

Run: the Step 2 command.
Expected: PASS, the existing CFG-19 and TEL-19/20 tests included.

- [ ] **Step 5: The spec**

- **CFG-19:** "its userinfo is everything from `://` to its last `@`" becomes "its userinfo is
  everything from `://` to its last `@` or `%40`, however the `@` is spelt, with no escape decoded".
  The sentence on an `@` in a path adds "or a `%40`".
- **TEL-20:** "Userinfo ends at the address's last `@`" becomes "Userinfo ends at the address's last
  `@` or `%40`". "An `@` after a `?` or `#`" becomes "An `@` or `%40` after a `?` or `#`".
- **TEL-19:** the unsplittable cases add "or a userinfo ended by `%40`".
- **LOG-8,** after LOG-7:

  > **LOG-8.** No URL's userinfo reaches a record of FastMCP's resource errors. On
  > `fastmcp.server.server`, the logger FastMCP writes `Error reading resource '<uri>'` on, a
  > record's message and traceback are masked as CFG-19 masks the boot line: the userinfo, ended by
  > `@` or `%40`, is written `***`. A record whose traceback was masked carries it as text only, so no
  > handler renders the exception again. The filter is on from import, whether or not the setup ran,
  > and it drops no record.

- [ ] **Step 6: Checks and commit**

Run: `ruff check . && pytest`
Expected: all pass on 4.2.7.

```bash
git add kubed/mcp/_config.py kubed/mcp/telemetry.py kubed/mcp/logs.py tests/
git commit -m "fix(logs): a URL's userinfo is masked however its @ is spelt"
```

### Task 5: Lift the cap

**Files:**
- Modify: `pyproject.toml:26-30` and `:47`.
- Modify: `docs/superpowers/specs/package.md` PKG-9.
- Modify: `CHANGELOG.md`, `[Unreleased]`.

- [ ] **Step 1: The pin.** Both lines read `fastmcp>=4.2.7,<5` and `fastmcp[tasks]>=4.2.7,<5`. The
comment at 26-29 becomes:

```toml
  # quick-mcp owns the FastMCP pin, and its servers take FastMCP through it.
  # The floor is the first release that looks a read's URI up before its middleware,
  # which the plugin layer's read scopes (APP-19) are placed for.
```

- [ ] **Step 2: PKG-9** reads: "The runtime dependencies are `fastmcp>=4.2.7,<5` and `pyyaml>=6,<7`,
which the plugin layer reads frontmatter with. kubed-mcp owns the FastMCP pin: its servers take
FastMCP through it and the [facade](facade.md). The `tasks` extra adds `fastmcp[tasks]` in the same
range, and holds the `store` extra (PKG-23). The `build` and `test` extras are for the repository's
own pipeline and are never needed at runtime."

- [ ] **Step 3: The CHANGELOG,** under `[Unreleased]`:

```markdown
### Changed

- FastMCP 4.2.7 or later is required.

### Fixed

- A URL's credentials stay out of the boot line, the telemetry start line and FastMCP's resource error log when its `@` is written `%40`.
```

- [ ] **Step 4: The floor and the latest**

Run: `pip install -e '.[test,tasks]' && pip install 'fastmcp[tasks]==4.2.7' && ruff check . && pytest`
Expected: all pass.

Run: `pip install -U 'fastmcp[tasks]>=4.2.7,<5' && pip show fastmcp | head -2 && pytest`
Expected: all pass on the newest 4.x. Name its version in the task's report.

- [ ] **Step 5: Commit**

```bash
git add pyproject.toml CHANGELOG.md
git commit -m "build: require FastMCP 4.2.7"
```
