# Sign-in: JWTs from an OIDC issuer, the plan of #264

> **History.** Written on 2026-12-26 on `issue-264`, from the brief the epic's agent approved
> on #264 and its three answers (the epic's decisions 13 to 15), checked against the code on
> `issue-261` at `f3a7a9b`, FastMCP 4.2.11 and selenium-flow's `main`. Built on `issue-264`; not
> released yet. It finishes no draft spec: the rows it builds are the epic's, already in the living
> spec. The build changed AUTH-10, as Dr K settled, to say FastMCP refuses a `sub` that isn't a
> string, and AUTH-11, with the epic's decision 16. [auth](../specs/auth.md) (AUTH-2, AUTH-4,
> AUTH-5, AUTH-7 to AUTH-12, AUTH-14, AUTH-15), [facade](../specs/facade.md) (FAC-2's `kubed.mcp.auth` row, FAC-16)
> and [openapi](../specs/openapi.md) (OAS-9). The order and the epic's decisions are in
> [the epic's plan](2026-12-26-sign-in.md).
>
> **For agentic workers:** one task is one build turn and one commit, made for you after the turn.
> Read each row before the task that builds it, and cite its ID rather than restate it. Write tests
> only at the seams each task names. The tasks are small enough to build without subagents.

**Goal:** a server that adds `OidcAuth()` and sets `oidc` lets in a JWT from its issuer and knows
the caller as an `oidc` `Principal`, alone or beside `TokenAuth`.

**Architecture:** `OidcSettings` and `OidcAuth` live in `kubed/mcp/auth.py`, beside #258's
`AuthSettings` and `TokenAuth`, and import no FastMCP (FAC-16). Everything that needs FastMCP is in
a new private module, `kubed/mcp/_oidc.py`, imported only by `OidcAuth.register` and by tests:
`OidcVerifier`, a subclass of FastMCP's `JWTVerifier` lifted from selenium-flow's
`http/auth.py`, and the pure functions that turn claims into a `Principal`. The verifier returns
#258's access token that carries the principal, so the route check (AUTH-13), `principal()`,
`Inject[Principal]` and the carry into a task's worker (AUTH-12) work for it without a second path.
`OidcAuth.register` sets `mcp.auth`, or joins `TokenAuth`'s verifier in one `MultiAuth` (AUTH-5).
`openapi._security` learns `OidcVerifier` (OAS-9).

**Tech stack:** Python 3.11 to 3.15; FastMCP `>=4.2.8,<5`, its `JWTVerifier`, `MultiAuth` and
`RSAKeyPair`; `joserfc`, which FastMCP brings; pydantic; pytest with pytest-asyncio; ruff.

**Spec:** the living spec under `docs/superpowers/specs/`: [auth](../specs/auth.md),
[facade](../specs/facade.md), [openapi](../specs/openapi.md).

**Prior art:** selenium-flow's `kubed/selenium_flow/http/auth.py` (`OidcVerifier`, `_fetch_jwks`,
`verify_jwt`, `verify_token`, `_reserved`, `_log_refusal`), `principal.py` (`roles_in`,
`Principal.from_claims`), `config.py` (`OidcSettings`, `oidc_problem`) and its tests
`tests/jwks.py`, `test_auth.py`, `test_principal.py`, `test_config_oidc.py`, `test_oidc_http.py`.
Read them with `gh api repos/kubed-io/selenium-flow/contents/<path> --jq .content | base64 -d`.
Leave out the admin door (`client_id`, `admin_roles`, `azp`), signed links, the rule that OIDC
needs the token (the epic's decision 2), and its workspace subjects.

## Decisions

1. **FastMCP's `JWTVerifier.load_access_token` runs first**, and its refusals and their lines are
   its own (the epic's decisions 13 and 14). `OidcVerifier.verify_token` calls it, then makes the
   rest of AUTH-7 in selenium-flow's order, each refusal with its AUTH-14 line. Checked on FastMCP
   4.2.11: it refuses an `exp` of `true` as expired, and a string `exp` or `nbf` through a caught
   `TypeError`, so of those only a missing `exp` and a boolean `nbf` reach our checks and log ours.
2. **AUTH-9 is selenium-flow's `_fetch_jwks` override**, with FastMCP's own
   `jwks_refresh_interval=0`, so our floor is the only one. FastMCP already turns an HTTP or JSON
   failure of the fetch into a `ValueError` and a refusal; the override raises a `ValueError`
   for its own refusals inside the floor.
3. **AUTH-4's half-set check is a `mode="after"` model validator on `OidcSettings`**, so a subclass
   inherits it and a load reports it as CFG-14 does.
4. **No new public name beyond AUTH-2's.** Whether `oidc` is set is a private helper,
   `kubed.mcp.auth._oidc_set(section) -> bool`. The claims-to-principal functions are private to
   `_oidc` (`roles_in`, `subject_of`, `reserved`), and their seam is the verifier: `Principal`
   gains no public constructor.
5. **Read as selenium-flow reads them** (the epic's decision 3): `oidc.roles` splits on commas,
   trims each item and drops an empty one, as its `CommaList`; a refusal line holds the `sub` as
   `%r`, so `None` when the JWT has no string one, as its `_log_refusal`.
6. **No workflow change.** No task touches `.github/`.

## Before task 1

#258 must have merged into `issue-261`, and `issue-261` into this branch. Check it:
`grep -n "class TokenAuth" kubed/mcp/auth.py`. With no match, stop and say so in the turn's answer:
nothing here builds without it. Then read #258's pull request and its notes for the names this plan
calls "#258's": the access token class that carries a `Principal`, the token's verifier class, how
`TokenAuth.register` sets `mcp.auth`, the start line, the carry into a task's worker, how its HTTP
and task tests build a server, the guide's file name, and which marks it left on the rows below.
Use #258's names wherever this plan says "#258's"; never define a second of any.

## Global constraints

- Python 3.11 to 3.15; FastMCP `>=4.2.8,<5`. No new runtime dependency. A test dependency only if
  `joserfc` turns out not to come with FastMCP, in the `test` extra.
- selenium-flow's names, env vars and flags, exactly as AUTH-4's table gives them (the epic's
  decision 3).
- Neutral names in code, tests and spec: `example.com` hosts, subjects such as `6b0f`, usernames
  such as `alice`. No workspaces, members or tenants.
- `kubed/` gets no `__init__.py`. No file under `.github/`.
- Each task's checks, from the repository root, with a venv made as CONTRIBUTING says:
  - `.venv/bin/pytest` passes;
  - `.venv/bin/ruff check .` passes, and `.venv/bin/ruff format --check .` once the branch has
    #259's format step;
  - when it touches `docs/superpowers/`: `python3 <model-docs>/scripts/check.py docs/superpowers/specs
    --cite docs/superpowers/plans/2026-12-26-oidc-sign-in.md` prints `ok`, or nothing beyond the
    base's lines. On `issue-261` at `f3a7a9b` the base fails with 44 lines, all `PLUG-n is cited but
    defined nowhere` and none in `auth.md`, `facade.md`, `openapi.md` or this plan. `<model-docs>`
    is the [model-docs](skill://ultrapowers/model-docs/SKILL.md) skill's folder.

## Review focus

The inputs the rows imply that a person meets first and no row's own test would catch. Each has its
test in the task named.

1. **A JWT signed by a key the issuer added after the first fetch** gets in once the floor has
   passed, and not before: key rotation. Task 4.
2. **`aud` as a list that holds `oidc.audience`** gets in; one that doesn't is refused. Task 2.
3. **`OIDC_ROLES=" admin , ,mcp "`** loads as `["admin", "mcp"]`: items trimmed, empty ones
   dropped. Task 1.
4. **An issuer that puts its roles in a string** (`"roles": "mcp"`), with `oidc.roles` set:
   refused. Task 3.
5. **The JWT's text appears in no log record**, at DEBUG, on any logger, across an accepted and a
   refused request over HTTP. Task 6.

---

### Task 1: `OidcSettings`

Builds AUTH-4, and the `OidcSettings` part of AUTH-2 and FAC-16.

**Files:**
- Modify: `kubed/mcp/auth.py` (add `OidcSettings`, export it)
- Test: `tests/test_auth_oidc_config.py`

**Interfaces:**
- Produces: `OidcSettings`, a pydantic section under `@config("oidc")`, in `kubed.mcp.auth`'s
  `__all__`, with AUTH-4's five items; `_oidc_set(section: OidcSettings) -> bool` in
  `kubed/mcp/auth.py` (decision 4).

**Seams:**
- `load_config(sections=[OidcSettings], environ=..., argv=...)`: catches a wrong env var or flag
  name, a missed comma split, a half-set section loading, and a missing item left out of the error.
- `config_schema(OidcSettings)` and a subclass registered for `oidc` (CFG-3): catches a subclass
  losing the base's fields or validator.
- A subprocess `python -I -c` that imports `kubed.mcp.auth` and `OidcSettings` and writes the
  schema, then asserts no `fastmcp` or `mcp` module in `sys.modules`: catches FAC-16. Extend #258's
  test of this if it has one.

- [ ] **Step 1:** tests, each a failing one first:
  - `test_the_five_items_load_from_env_and_flags`: every env var and flag of AUTH-4's table lands
    on its item; `OIDC_ROLES=" admin , ,mcp "` gives `["admin", "mcp"]`; `roles_claim` defaults to
    `"roles"`, `roles` to `[]`.
  - `test_issuer_and_jwks_uri_must_be_http_urls`: `ftp://id.example.com` is a `ConfigError` naming
    `oidc.issuer`, and likewise `oidc.jwks_uri`.
  - `test_a_half_set_section_names_each_missing_item`, parametrised over the six ways to set one or
    two of the three: one `ConfigError` whose text names each missing item's path and no set one.
  - `test_roles_alone_stop_nothing`: `OIDC_ROLES` and `OIDC_ROLES_CLAIM` set, none of the three:
    it loads.
  - `test_a_subclass_adds_a_field`: `@config("oidc") class Extended(OidcSettings): extra: str = ""`
    loads `oidc.extra` from a file mapping and still raises the half-set error.
  - `test_auth_imports_no_fastmcp_with_oidc` (the subprocess seam above).
- [ ] **Step 2:** `OidcSettings` in `kubed/mcp/auth.py`, lifted from selenium-flow's: `roles` as
  `Annotated[list[str], NoDecode]` with a `mode="before"` validator (decision 5); the URL check on
  issuer and `jwks_uri`; the half-set validator (decision 3).
- [ ] **Step 3:** take *(proposed)* off AUTH-4. Run the checks.

### Task 2: the test issuer and the verifier

Builds AUTH-7's first two bullets and its `exp` that has passed, as FastMCP makes them.

**Files:**
- Create: `tests/jwks.py`, `kubed/mcp/_oidc.py`
- Test: `tests/test_auth_oidc_verifier.py`

**Interfaces:**
- Consumes: `OidcSettings` (task 1); #258's access token class carrying a `Principal`.
- Produces:
  - `tests/jwks.py`: `class Issuer` over loopback HTTP, lifted from selenium-flow's: attributes
    `issuer`, `jwks_uri`, `audience` (`"https://mcp.example.com"`), `fetches: int`, `down: bool`,
    `gate: threading.Event`; `mint(*, keys=None, kid=KID, subject="6b0f", claims=None, **overrides)
    -> str`; `mint_raw(claims: dict, *, alg="RS256") -> str`; `publish(keys: RSAKeyPair, kid: str)`,
    which adds a key to the served set; `oidc(**items) -> dict`, the `oidc` section's mapping;
    `close()`. A pytest fixture `issuer` yields one and closes it. No admin helpers.
  - `kubed/mcp/_oidc.py`: `class OidcVerifier(JWTVerifier)` with `__init__(self, oidc:
    OidcSettings)` and `async def verify_token(self, token: str) -> AccessToken | None`, returning
    #258's principal-carrying token. `RS256` and `jwks_refresh_interval=0` passed to FastMCP.

**Seams:**
- `OidcVerifier.verify_token`, FastMCP's `TokenVerifier` interface, the one FastMCP itself calls on
  `/mcp`: catches a check FastMCP should make and doesn't, against JWTs a real key signed and a real
  HTTP fetch served. No mock of the fetch.

- [ ] **Step 1:** tests, one at a time:
  - `test_a_valid_jwt_gets_in`: a minted JWT gives an access token whose principal has kind `oidc`
    and subject `6b0f`.
  - `test_fastmcp_refuses` parametrised: a JWT signed by another key with the same `kid`, an `iss`
    of `https://other.example.com`, an `aud` of `https://other.example.com`, an `exp` passed, an
    `nbf` 120 s ahead, and `mint_raw` with `alg` `RS384` and the issuer's own key: each gives
    None.
  - `test_aud_as_a_list` (review focus 2): `["https://other.example.com", audience]` gets in;
    `["https://other.example.com"]` doesn't.
- [ ] **Step 2:** `tests/jwks.py`, then `OidcVerifier` building the principal with only what this
  task needs: kind `oidc` and the `sub`. Task 3 adds the rest.
- [ ] **Step 3:** run the checks. No row loses its mark yet: AUTH-7 is whole after task 3.

### Task 3: the claims: roles, the subject and the refusals

Builds AUTH-7's remaining checks, AUTH-8, the `oidc` kind of AUTH-10, and AUTH-14's refusal lines.

**Files:**
- Modify: `kubed/mcp/_oidc.py`
- Test: `tests/test_auth_oidc_verifier.py`

**Interfaces:**
- Consumes: `Issuer`, `OidcVerifier` (task 2).
- Produces: in `_oidc.py`, `roles_in(claims: Mapping[str, Any], roles_claim: str) -> tuple[str,
  ...]`, `subject_of(claims: Mapping[str, Any]) -> str | None` and `reserved(sub: object) -> bool`,
  private (decision 4). The refusal reasons are AUTH-14's five strings, word for word.

**Seams:**
- `OidcVerifier.verify_token`, as in task 2: catches a claim read wrong into the principal, and a
  refusal that should happen and doesn't.
- `caplog` on the `kubed.mcp.auth` logger: catches a refusal with no line, a line with another
  claim in it, and a line holding the JWT.

- [ ] **Step 1:** tests, one at a time, each through `verify_token` with JWTs from `mint_raw` or
  `mint(claims=...)`:
  - `test_exp_must_be_a_number`: no `exp` is refused and logs `no numeric exp`; `exp` of
    `"9999999999"` and of `true` are refused (by FastMCP, decision 1, so with no line of ours).
  - `test_nbf_must_be_a_number`: `nbf` of `true` and of `false` are refused and log
    `nbf not numeric or in the future`; `nbf` of `"0"` is refused; `nbf` 10 s ahead gets in
    (inside FastMCP's 30 s).
  - `test_the_subject` parametrised: `sub` `6b0f` gives subject `6b0f`; no `sub` and
    `preferred_username` `alice` gives `preferred_username:alice` and username `alice`; `sub` of
    `""` or `7` counts as none; a non-string `preferred_username` gives username None, and
    `preferred_username` `""` beside `sub` `6b0f` gives username `""`.
  - `test_no_subject_is_refused`: neither claim, refused with `no sub or preferred_username`.
  - `test_a_reserved_sub_is_refused` over `anonymous`, `admin` and `preferred_username:alice`,
    with `sub is reserved`.
  - `test_roles_by_a_dotted_path`: `roles_claim` `realm_access.roles` with
    `{"realm_access": {"roles": ["mcp", 3]}}` gives roles `("mcp",)`; a path ending nowhere, or at
    a string (review focus 4) or a dict, gives `()`.
  - `test_a_missing_role_is_refused`: `oidc.roles` `["mcp"]`, a JWT holding only `["viewer"]`:
    refused with `no allowed role`; one holding `mcp` gets in. With `oidc.roles` empty, a JWT with
    no roles gets in.
  - `test_a_refusal_line_names_only_the_sub`: each refusal of ours gives exactly one record on
    `kubed.mcp.auth`, at INFO, holding its reason and the `sub` as decision 5 has it, and no other
    claim's value and not the JWT.
  - `test_the_jwt_is_in_no_repr`: `repr()` and `str()` of the returned access token, its principal
    and the verifier hold neither the JWT nor its signature. If #258's access token class shows
    its `token`, hide it there.
- [ ] **Step 2:** the checks in `OidcVerifier.verify_token`, after FastMCP's (decision 1), in
  selenium-flow's order: `exp`, `nbf`, subject, reserved, then roles. The principal takes kind,
  subject, username and roles as AUTH-10 has them.
- [ ] **Step 3:** take *(proposed)* off AUTH-7 and AUTH-8, and off AUTH-10's `oidc` kind and
  AUTH-14's refusal lines, in whatever form #258 left those marks. Run the checks.

### Task 4: the key set's floor

Builds AUTH-9.

**Files:**
- Modify: `kubed/mcp/_oidc.py`
- Test: `tests/test_auth_oidc_jwks.py`

**Interfaces:**
- Consumes: `Issuer` (its `fetches`, `down`, `gate`, `publish`), `OidcVerifier`.
- Produces: `_oidc.JWKS_REFETCH_FLOOR = 60`, read once in `OidcVerifier.__init__`, so a test
  lowers it with `monkeypatch` before building a verifier; `OidcVerifier._fetch_jwks()` overridden
  (decision 2).

**Seams:**
- `OidcVerifier.verify_token` against the loopback issuer, counting `Issuer.fetches`: catches a
  burst that floods the issuer, a cancelled caller that cancels the shared fetch, and a fetch error
  that escapes as an exception.

- [ ] **Step 1:** tests, one at a time:
  - `test_the_first_jwt_fetches_once`: two valid JWTs in turn, `fetches == 1`.
  - `test_a_burst_of_unknown_keys_fetches_once`: on a new verifier, 20 JWTs with unknown `kid`s
    at once under `asyncio.gather`: all refused, `fetches == 1`; 20 more inside the floor leave it
    at 1.
  - `test_concurrent_misses_share_a_cancelled_fetch`: `gate` cleared; two callers start, the first
    is cancelled; `gate` set; the second gets in, and `fetches == 1`.
  - `test_an_unreachable_issuer_refuses`: `down = True` from the start: a valid JWT gives None
    and raises nothing; the same with the issuer closed before the first JWT.
  - `test_the_last_good_set_answers_inside_the_floor`: floor lowered to 1 s; a good fetch, then
    `down = True`. A JWT with an unknown `kid` inside the floor is refused with `fetches == 1`;
    after the floor it fetches again (`fetches == 2`), is refused and raises nothing, and a valid
    JWT still gets in.
  - `test_a_rotated_key_gets_in_after_the_floor` (review focus 1): floor lowered to 1 s; a key
    `publish`ed after the first fetch; its JWT is refused inside the floor and gets in after it.
- [ ] **Step 2:** `_fetch_jwks` lifted from selenium-flow's, every failure of the fetch raised as a
  `ValueError`.
- [ ] **Step 3:** take *(proposed)* off AUTH-9. Run the checks.

### Task 5: `OidcAuth`

Builds AUTH-2's `OidcAuth` half, AUTH-5's `mcp.auth` sentences for `oidc` and both, AUTH-15's
`oidc` lines, and FAC-2's and FAC-16's names.

**Files:**
- Modify: `kubed/mcp/auth.py`, and #258's `TokenAuth.register` and start line where they don't yet
  know `OidcAuth`
- Test: `tests/test_auth_oidc_component.py`

**Interfaces:**
- Consumes: `OidcSettings`, `OidcVerifier`; #258's `TokenAuth`, its verifier class and its start
  line.
- Produces: `OidcAuth(Component)` in `kubed.mcp.auth`'s `__all__`, with `section = OidcSettings`,
  constructed with no arguments; `register(mcp, section)` importing `kubed.mcp._oidc` only when the
  section is set (`_oidc_set`).

**Seams:**
- `QuickMCP("t", components=[...], environ={...})` and its `mcp.auth`: catches the wrong order
  inside `MultiAuth`, a foreign `mcp.auth` overwritten, and `oidc` alone refused.
- `caplog` on `kubed.mcp.auth` across the server's start: catches a missing, doubled or wrong
  start line.
- `/health` and `/ready` bodies: catch a component that reports on them.

- [ ] **Step 1:** tests, one at a time:
  - `test_oidc_alone_sets_its_verifier`: `components=[OidcAuth()]`, `oidc` set: `mcp.auth` is an
    `OidcVerifier`. With `oidc` unset, `mcp.auth` is None.
  - `test_a_subclassed_section_reaches_the_component`: `sections=[Extended]` (task 1's subclass)
    beside `OidcAuth()`, `oidc` set: `mcp.config.oidc` is an `Extended` and `mcp.auth` an
    `OidcVerifier`.
  - `test_both_make_one_multiauth_token_first`, parametrised over both orders of the two
    components: `mcp.auth` is a `MultiAuth` whose first verifier is the token's and second the
    `OidcVerifier`.
  - `test_both_added_but_only_one_set`: each of the two cases gives that one verifier alone.
  - `test_a_foreign_auth_is_a_value_error`: a server whose `mcp.auth` is set before the component
    registers, `oidc` set: a `ValueError` naming both; with `oidc` unset, no error and `mcp.auth`
    untouched. Set it as #258's own test of this does.
  - `test_oidc_auth_twice_is_a_value_error`: `components=[OidcAuth(), OidcAuth()]`, naming
    `OidcAuth`.
  - `test_the_start_line`, parametrised: `OidcAuth` alone with `oidc` set gives `auth: oidc`, and
    with nothing set `auth: none, every caller is admin`; both components with both set give
    `auth: token, oidc`, and with only the token `auth: token`, whichever is added first; on stdio,
    `auth: none on stdio`. Each is one record, after the config's boot line.
  - `test_no_report_on_health_or_ready`: neither body has an `oidc` key.
  - `test_importing_the_names_loads_no_fastmcp`: task 1's subprocess test, now importing every
    name FAC-16 lists and constructing `OidcAuth()`.
- [ ] **Step 2:** `OidcAuth`, and whatever #258's `TokenAuth.register` and start line need to join
  it (AUTH-5, AUTH-15).
- [ ] **Step 3:** take *(proposed)* off AUTH-2 and AUTH-15, and off FAC-2's row and FAC-16 when
  every name in them is exported. Remove FAC-16's "Mismatch:" line if #258 left it. Run the checks.

### Task 6: over HTTP

Builds AUTH-5's `oidc` and "Both" rows, and AUTH-13 for a JWT.

**Files:**
- Test: `tests/test_auth_oidc_http.py`, built as #258's HTTP tests build a server and send a
  bearer

**Interfaces:**
- Consumes: `OidcAuth` (task 5), `Issuer`; #258's HTTP test helpers.

**Seams:**
- HTTP requests to the server's ASGI app: `/mcp`, a checked `mcp.route` route, a `public=True`
  route, `/health`, `/ready` and the OpenAPI routes (OAS-11). Catches a check missing on one door,
  a `500` where a `401` belongs, and the refusal saying why.
- `caplog` at DEBUG on the root logger: review focus 5.

- [ ] **Step 1:** tests:
  - `test_oidc_alone_over_http`: a valid JWT gets `200` on `/mcp` (an `initialize`) and on the
    checked route; no bearer, a bad JWT and a JWT with no allowed role each get `401` there, with
    AUTH-13's header and body on the route. The public route, the probes and the OpenAPI routes
    answer with no bearer.
  - `test_both_over_http`: the token and a valid JWT each get in on both doors, and anything else
    gets `401`.
  - `test_an_unreachable_issuer_is_a_401`: `down = True`: `401` on both doors, never `500`.
  - `test_no_jwt_in_any_log_record` (review focus 5): across the requests above, no record's
    message or args contain the JWT or the token.
- [ ] **Step 2:** a failing test here is a fix in tasks 2 to 5's code or #258's route check; don't
  rebuild the check.
- [ ] **Step 3:** take *(proposed)* off AUTH-5 and AUTH-13 where the marks left are the OIDC ones.
  Run the checks.

### Task 7: the caller from a JWT

Builds AUTH-11 and AUTH-12 for the `oidc` kind.

**Files:**
- Test: `tests/test_auth_oidc_caller.py`
- Modify: #258's carry of the principal, only if it loses `username` or `roles`

**Interfaces:**
- Consumes: `OidcAuth`, `Issuer`; `Inject[Principal]`, `principal()` and #258's task tests' way of
  holding a worker.

**Seams:**
- A tool with `who: Inject[Principal]`, called over HTTP with a JWT: catches the `oidc` principal
  not reaching DI.
- `principal()` in a `mcp.route` handler: the same for routes.
- A `task=True` tool's worker, run after the JWT's `exp` has passed: catches the carry dropping the
  kind, username or roles, or riding on the expired token.

- [ ] **Step 1:** tests:
  - `test_stdio_is_anonymous_with_oidc_set`: over stdio, or FastMCP's in-memory client as #258's
    stdio test does, a tool's `Inject[Principal]` is the anonymous principal with `oidc` set.
  - `test_a_public_route_gets_the_bearers_principal`: `principal()` in a `public=True` route is
    the JWT's principal with a valid JWT, and None with a bad one or none.
  - `test_a_tool_gets_the_oidc_principal`: kind `oidc`, subject `6b0f`, username `alice`, roles
    `("mcp",)`, `admin` false.
  - `test_a_route_gets_it_from_principal`: the same values from `principal()`.
  - `test_a_task_worker_gets_it_after_expiry`: a JWT minted with `expires_in_seconds=2`, a
    `task=True` tool whose worker waits on an event released after `exp`; the worker's
    `Inject[Principal]` gives the same four values. A `preferred_username:` subject with a non-ASCII
    username survives too.
- [ ] **Step 2:** fix #258's carry only if a test fails.
- [ ] **Step 3:** take *(proposed)* off AUTH-11 and AUTH-12 where the marks left are the OIDC ones.
  Run the checks.

### Task 8: `openIdConnect` in the document

Builds OAS-9's OIDC scheme for `OidcAuth`.

**Files:**
- Modify: `kubed/mcp/openapi.py` (`_security`)
- Test: `tests/test_openapi.py`

**Interfaces:**
- Consumes: `OidcVerifier` (its `issuer` as FastMCP keeps it).

**Seams:**
- The built OpenAPI document, as `test_security_is_derived_from_the_auth` builds it: catches the
  wrong scheme, a doubled slash in the URL, and a `MultiAuth` missing one alternative.

- [ ] **Step 1:** tests:
  - `test_oidc_auth_is_open_id_connect`: `mcp.auth` an `OidcVerifier` with issuer
    `https://id.example.com/realms/x/`: the one scheme `oidc`, `openIdConnectUrl`
    `https://id.example.com/realms/x/.well-known/openid-configuration`, and a closed route's
    `security` `[{"oidc": []}]`.
  - `test_both_are_alternatives`: a `MultiAuth` of #258's token verifier and an `OidcVerifier`:
    schemes `bearer` and `oidc`, a closed route's `security` holding `{"bearer": []}` and
    `{"oidc": []}`, a public route `[]`.
  - The existing parametrised case of a plain `JWTVerifier` stays `bearer`.
- [ ] **Step 2:** in `_security`, an `OidcVerifier` gives the `oidc` scheme as an `OIDCProxy`
  does, its import kept inside the function.
- [ ] **Step 3:** OAS-9's one *(proposed)* marks the enforcement, #258's: leave it. Run the
  checks.

### Task 9: the guide, the changelog and the last marks

**Files:**
- Modify: #258's *Signing in* guide in `docs/` (the wiki), `CHANGELOG.md`, and
  `docs/superpowers/specs/auth.md` (its status line)

**Seams:** none: no code changes. The checks cover it.

- [ ] **Step 1:** the guide gains `OidcAuth`: the three items to set, `roles` and `roles_claim`, a
  server with both components, and that the gateway in front must pass the bearer on. It links the
  rows and repeats none.
- [ ] **Step 2:** one line under `[Unreleased]`, such as "Sign callers in with JWTs from an OIDC
  issuer: add `OidcAuth()` and set `oidc.issuer`, `oidc.audience` and `oidc.jwks_uri`."
- [ ] **Step 3:** `grep -n "proposed" docs/superpowers/specs/auth.md`: every mark this plan's rows
  had is gone. Remove the status line at the top when nothing in the area is proposed. Run the
  checks.
