# Gateway skill form (#82) — plan

> **History.** Written for #82, shipped in 0.9.0 (PR #145). GW-4, GW-5, GW-8, GW-11 and GW-13 in
> [gateway](../specs/gateway.md) hold it now. The text below says quick-mcp "still writes"
> `kb+skill://`: that was true before this plan, and no longer is.
>
> **Do not execute: this plan is history.** Its checkboxes are not kept; the code is the record.

Spec: [gateway](../specs/gateway.md), GW-4, GW-5, GW-8, GW-11 and the new GW-13.

agentgateway 1.8 (running in the homelab since 2026-12-03) writes a `skill://` address on a
multiplexed route as `skill://<target>/<path>`, and every other scheme as `<target>+<scheme>://`.
quick-mcp still writes `kb+skill://…` into served text, so a host sees two addresses for one skill
file. This plan makes the text match the gateway.

Everything lives in `kubed/mcp/gateway.py`. Every other module writes and reads the prefix through
`prefixed` and `unprefixed`, so no other production file changes.

## Task 1: `prefixed` and `unprefixed` write and take GW-13's form

- The target is the prefix without its trailing `+`: `kb+` is `kb`. `_valid` stays as it is.
- `prefixed(text, prefix)`:
  - `skill://x` becomes `skill://<target>/x`;
  - `prompt://`, `agent://` and `rule://` become `<prefix><scheme>://` as today;
  - leave an address alone when it is already `skill://<target>/…` or `<prefix>prompt://…` (and
    the same for agent and rule);
  - rewrite `<prefix>skill://x` (the pre-1.8 form) to `skill://<target>/x`;
  - another target's form (`n8n+skill://`, `skill://` after a word character, `myskill://`) is
    left alone, as GW-5's lookbehind already does;
  - the result must be idempotent: `prefixed(prefixed(t, p), p) == prefixed(t, p)`.
- `unprefixed(uri, prefix)`: `<prefix><scheme>://x` and `skill://<target>/x` are both
  `<scheme>://x`. With no prefix, `uri` is returned as it is: `skill://kb/x` is then a plain address.
- `_plain` (GW-4) goes through `unprefixed`, so it takes both forms off. Check this with tests on
  `resources/read`, `skills/get`, `rules/get` and `resources/directory/read`, with the miss naming
  the address as sent. `tests/test_gateway_addresses.py` has the pattern to follow.
- Update the module docstring and the docstrings of both functions.
- Unit tests go in `tests/test_gateway_text.py` and `tests/test_gateway_addresses.py`: both forms
  in, the idempotency, the old form upgraded, another target's form untouched, `None` prefix
  untouched, and `skill://kb/x` with no prefix staying plain.

## Task 2: the suite expects the new form; CHANGELOG

- Every test that expects `<prefix>skill://` in served text (skill files, `_index.md`,
  `_index.json`, prompt and agent text, rules' frontmatter, instructions, resource tools'
  results, handshake) now expects `skill://<target>/`. `prompt://`, `agent://` and `rule://`
  expectations keep `kb+`. Change the expectation, never the behaviour, and never weaken an
  assertion to make it pass: each one keeps checking the exact text.
- Tests that send `kb+skill://…` as an incoming address keep working, since the old form still
  reads (GW-4). Add the `skill://kb/…` form beside them where a test lists incoming forms.
- CHANGELOG, Unreleased, `### Changed`: one line saying that behind a gateway prefix a `skill://`
  address in served text is written `skill://<target>/…`, as agentgateway 1.8 lists it, that
  `kb+skill://` still reads, and that `prompt://`, `agent://` and `rule://` keep `<target>+`.

## Done when

- The full suite and `ruff check .` pass.
- `grep -rn 'kb+skill' kubed/` finds nothing in production code.
