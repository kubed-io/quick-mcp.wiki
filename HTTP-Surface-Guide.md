# HTTP surface guide

Besides its `/mcp` endpoint, a kubed-mcp server served over HTTP answers [Kubernetes][] probes and
serves an [OpenAPI][] document of its routes and a JSON Schema of its config. It can also write the
files and wiki pages that describe it. This page shows how to declare a route, generate and
check those files, and probe the server. The exact rules are the [openapi](openapi),
[health](health) and [docgen](docgen) spec areas.

## Declare a route

`mcp.route` serves an HTTP route and describes it in the OpenAPI document. The handler is a
[Starlette][] handler, so it returns a response:

```python
import sys

from pydantic import BaseModel
from starlette.responses import JSONResponse

from kubed.mcp import QuickMCP

mcp = QuickMCP("notes", argv=sys.argv[1:])


class Note(BaseModel):
    name: str
    words: int


@mcp.route("GET", "/notes/{name}", response=Note)
async def get_note(request) -> JSONResponse:
    """One note, by name."""
    note = Note(name=request.path_params["name"], words=0)
    return JSONResponse(note.model_dump())


if __name__ == "__main__":
    mcp.run()
```

Run it with `python server.py --transport http --port 8000`, and `/notes/todo` answers
`{"name":"todo","words":0}`. `response=Note` puts the model in the document, and the docstring
becomes the route's summary. The server serves the document at `/openapi.yaml` and
`/openapi.json`, and its config schema at `/config.schema.json`. `OPENAPI=false` turns all three off.

## Generate the files

To commit the document and the schema beside your code, write them from the server:

```sh
python -m kubed.mcp.generate server:mcp --write
```

`server:mcp` is `module:attribute`: a `QuickMCP`, or a function that returns one. Run it from the
folder that holds `server.py`. It writes `generated/openapi.yaml` and `generated/config.schema.json`.
The document's `info.version` is `0.0.0` in the file, so the file changes only when the routes or
models do. When the distribution's metadata has a GitHub `Repository` URL, the schema's `$id` is its
raw URL on the default branch.

- `--out DIR` writes somewhere other than `generated`.
- `--config FILE` loads the server with that config file, so the document can describe its auth.
  It also reaches a server that reads `os.environ`.
- A server built at module level with `argv=sys.argv[1:]` works: while it loads, the command's own
  flags are hidden from it.

Commit the folder. Nothing in it is written by hand.

## Check it in CI

Add a step to your test workflow, after the install:

```yaml
- name: Generated files are current
  run: python -m kubed.mcp.generate server:mcp --check
```

`--check` writes nothing. It exits 0 when every file matches, 1 with a diff when one is stale, and
2 when a file can't be read or the target isn't a server.

## Attach them to a release

Your own release workflow can attach the files to each release, after the version is tagged and
`--check` has passed on the tagged commit. In a [GitHub Actions][] job that has the tag as an
output of a `version` job:

```yaml
- name: Attach the generated files
  env:
    GH_TOKEN: ${{ github.token }}
    TAG: ${{ needs.version.outputs.tag }}
  run: gh release upload "$TAG" generated/*
```

A config file can then name a pinned version's schema by the release asset's URL.

## Name the schema in a config file

A config file can name its schema in a `$schema` line, so an editor that reads it validates the
file as you type. Replace `example-org/flows-server` with your repository:

```yaml
$schema: https://raw.githubusercontent.com/example-org/flows-server/HEAD/generated/config.schema.json
server:
  port: 9000
```

The server ignores `$schema`, and it is the only key it ignores.

## Keep the wiki's reference pages current

One command writes three wiki pages from the server: Tools, Configuration and Endpoints. `--wiki`
names your wiki's folder, such as a submodule at `wiki` or `docs`:

```sh
python -m kubed.mcp.docs server:mcp --write --wiki wiki
```

Each route on Endpoints has a curl line, and the page opens by setting the `URL` (and `TOKEN`) they
read. A line sends a JSON body only when every required field has a value: a default, a `Literal`,
or `examples`. An example on the body model itself, `json_schema_extra={"examples": [...]}` in its
`model_config`, chooses the whole body.

Text you write by hand goes in `notes/Tools.notes.md` (or `Configuration`, `Endpoints`) inside that
folder, and the command adds it to the page after a `---` line. The command leaves the wiki's other
pages alone.

To fail CI when a page is stale, check out the wiki submodule (`submodules: true`) and add:

```yaml
- name: Reference pages are current
  run: python -m kubed.mcp.docs server:mcp --check --wiki wiki
```

`--check` lists each stale page and exits 1. Run `--write` in the workflow that publishes the
wiki, before its push. A page of your own, such as one per action, comes from a function
`(server, document) -> {file: text}` named with `--pages module:attribute`, where `document` is
the OpenAPI document. A page named twice exits 2.

## Probe it from Kubernetes

Every server answers three probes without auth, from what its components report:

- `/started` is 200 once every component has started;
- `/health` is 200 for as long as the server serves, and lists what each component reports;
- `/ready` is 503 while a component the server needs has failed.

`/health` never asks a component whether it is ready, so a backend outage takes a pod out of
rotation and never restarts it. The probe paths are reserved: declaring a route on one raises
`route GET /health is declared twice`. In a pod spec, with the server on port 8000:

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

A component of your own adds to the reports with `health(section)` and `ready(section)`.

---

See also: [Configuring a server](Configuring-a-Server) · [Telemetry guide](Telemetry-Guide) ·
[openapi](openapi) · [health](health)

[GitHub Actions]: https://docs.github.com/en/actions
[Kubernetes]: https://kubernetes.io/
[OpenAPI]: https://www.openapis.org/
[Starlette]: https://starlette.dev/
