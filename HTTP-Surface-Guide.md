# HTTP Surface Guide

This page shows how a server declares its routes, writes the files that describe it, checks them in
CI, attaches them to a release, and names its config schema in a config file.

## Declare a route

```python
from pydantic import BaseModel
from kubed.mcp import QuickMCP

mcp = QuickMCP("flows", distribution="flows-server")

class Flow(BaseModel):
    name: str

@mcp.route("GET", "/flows/{name}", response=Flow)
async def get_flow(request):
    """One flow."""
```

The server serves its OpenAPI document at `/openapi.yaml` and `/openapi.json`, and its config
schema at `/config.schema.json`. The exact rules are [OAS-1 to OAS-18 in the
spec](https://github.com/kubed-io/quick-mcp/wiki/Specification).

## Generate the files

```sh
python -m kubed.mcp.generate app:mcp --write
```

`app:mcp` is `module:attribute`: a `QuickMCP`, or a function that returns one. The command writes
`generated/openapi.yaml`, with `info.version` `0.0.0` so it changes only when the routes or models
do, and `generated/config.schema.json`. When the distribution's metadata has a GitHub `Repository`
URL, the schema's `$id` is its raw URL on the default branch.

- `--out DIR` writes somewhere other than `generated`.
- `--config FILE` loads the server with that config file, so it can describe its auth. It reaches a
  server that reads `os.environ`.
- A server built at module level with `argv=sys.argv[1:]` is fine: while it loads, the command's
  own flags are hidden from it.

Commit the folder. Nothing in it is written by hand.

## Check it in CI

Add a step to the server's test workflow, after the install:

```yaml
- name: Generated files are current
  run: python -m kubed.mcp.generate app:mcp --check
```

`--check` writes nothing. It exits 0 when every file matches, 1 with a diff when one is stale, and
2 when a file can't be read or `APP` isn't a server.

## Attach them to a release

This step is the server's own workflow's, not kubed-mcp's. In `publish.yml`, after the version is
tagged and `--check` has passed on the tagged commit:

```yaml
- name: Attach the generated files
  env:
    GH_TOKEN: ${{ github.token }}
    TAG: ${{ needs.version.outputs.tag }}
  run: gh release upload "$TAG" generated/*
```

A config file can then name a pinned version's schema by the release asset's URL.

## Name the schema in a config file

```yaml
$schema: https://raw.githubusercontent.com/example-org/flows-server/HEAD/generated/config.schema.json
server:
  port: 9000
```

An editor that reads `$schema` validates the file against it. The server ignores the line; it is
the only key it ignores.

## Keep the wiki's reference pages current

The Tools, Configuration and Endpoints pages are written from the server. Check them in the
server's test workflow, like the generated files, with the checkout using `submodules: true`.
`--wiki` is the folder of the server's own wiki submodule, `wiki` or `docs`:

```yaml
- name: Reference pages are current
  run: python -m kubed.mcp.docs app:mcp --check --wiki wiki
```

Write them with `--write` in the wiki workflow, before its push, so `main` publishes them.
Hand-written text goes in `notes/Tools.notes.md` (or `Configuration`, `Endpoints`), and follows the
page after a `---` line. `--check` lists each stale page and exits 1; other pages in the wiki are left alone. A server's
own page, such as one page per action, comes from a function `(server, document) -> {file: text}`
named with `--pages module:attribute`; the document is the OpenAPI document. A page named twice
exits 2.

## Probe it from Kubernetes

Every server answers three probes without auth, from what its components report: `/started` is 200
once every component has started, `/health` is 200 for as long as the server serves, and `/ready`
is 503 while a component it needs is failed. A server that serves a route of its own on one of the
three paths fails at start.

```yaml
startupProbe:
  httpGet:
    path: /started
    port: 8000
  periodSeconds: 2
  failureThreshold: 30
livenessProbe:
  httpGet:
    path: /health
    port: 8000
readinessProbe:
  httpGet:
    path: /ready
    port: 8000
  timeoutSeconds: 6  # above HealthComponent's ready_timeout, 5 by default
```

`/health` never calls a component's `ready()`, so a backend outage takes a pod out of rotation and
never restarts it. A component adds to the report with `health(section)` and `ready(section)`.
