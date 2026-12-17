# Getting started

This page builds a small [MCP][] server from an empty folder: one tool, one skill, one prompt and a
setting of its own. Each step runs on its own, so you can stop at any of them. You need Python 3.11
or later and a POSIX shell.

## 1. Install

Make a folder and a virtual environment in it, then install the library from [PyPI][]:

```sh
mkdir notes && cd notes
python3 -m venv .venv
.venv/bin/pip install kubed-mcp
```

The rest of this page runs `.venv/bin/python`, so nothing needs activating.

## 2. A server with one tool

Save this as `server.py`:

```python
import sys

from kubed.mcp import QuickMCP

mcp = QuickMCP("notes", argv=sys.argv[1:])


@mcp.tool
def word_count(text: str) -> int:
    """Count the words in a piece of text."""
    return len(text.split())


if __name__ == "__main__":
    mcp.run()
```

`QuickMCP` is a [FastMCP][] server, so `@mcp.tool` works as it does in FastMCP. Passing
`argv=sys.argv[1:]` lets the command line set the transport, host and port. Start it over HTTP:

```sh
.venv/bin/python server.py --transport http --port 8000
```

In a second terminal, ask it how it is:

```sh
curl http://127.0.0.1:8000/health
```

```json
{"status":"ok","name":"notes","version":"0.0.0","components":{"telemetry":{"signals":[]},"store":{"engine":"memory","prefix":"notes"}}}
```

Stop the server with Ctrl+C. Without `--transport` it speaks stdio, which is what a client that
starts the server itself expects.

## 3. Add a skill and a command

A plugin is a folder laid out as [Claude Code][] lays one out. Make one beside `server.py` with a
skill and a command:

```sh
mkdir -p plugin/skills/release-notes plugin/commands
cat > plugin/skills/release-notes/SKILL.md <<'EOF'
---
name: release-notes
description: Write release notes from a list of merged pull requests.
---
Group the changes under Added, Changed and Fixed, one line each.
EOF
cat > plugin/commands/summarise.md <<'EOF'
---
description: Summarise a document in three bullet points.
---
Summarise the document I paste next in three bullet points.
EOF
```

Then serve the folder. In `server.py`, add the import and the `add_plugin` line:

```python
import sys
from pathlib import Path

from kubed.mcp import QuickMCP

mcp = QuickMCP("notes", argv=sys.argv[1:])
mcp.add_plugin(Path(__file__).parent / "plugin")
```

The path is built from the file's own folder, so the server finds its plugin from wherever you
start it. Restart the server: the skill is now the resource `skill://notes/release-notes/SKILL.md`,
and the command is the prompt `summarise`.

## 4. Connect Claude Code

With [Claude Code][] installed, this adds the server to the project in the current folder. Claude
Code starts it over stdio when a session opens:

```sh
claude mcp add --scope project notes -- .venv/bin/python server.py
```

It writes `.mcp.json` in the folder, and Claude Code asks you to approve the server the next time
it starts there. Any other client that starts a server over stdio takes the same command and
argument.

## 5. A setting of your own

Settings are a [Pydantic][] class registered with `@config`. Each field names the env var and the
flag that set it. Replace `server.py` with this:

```python
from pathlib import Path

from pydantic import BaseModel, ConfigDict

from kubed.mcp import Cli, Field, Inject, QuickMCP, config


@config("notes")
class NotesSettings(BaseModel):
    model_config = ConfigDict(extra="forbid")

    greeting: str = Field("Hello", env="GREETING", arg="--greeting")


def build(loaded) -> QuickMCP:
    mcp = QuickMCP("notes", loaded=loaded)
    mcp.add_plugin(Path(__file__).parent / "plugin")

    @mcp.tool
    def word_count(text: str) -> int:
        """Count the words in a piece of text."""
        return len(text.split())

    @mcp.tool
    def greet(name: str, settings: Inject[NotesSettings]) -> str:
        """Greet someone by name."""
        return f"{settings.greeting}, {name}!"

    return mcp


cli = Cli("notes", build=build, sections=[NotesSettings])

if __name__ == "__main__":
    raise SystemExit(cli())
```

`Cli` loads the config, then calls `build` with it. A tool that names `Inject[NotesSettings]` gets
the loaded section, and the client never sees that parameter. The section needs
`extra="forbid"`, so a typo in a config file is an error and not a silent default.

`check` loads the config and prints where each value came from:

```sh
GREETING=Hi .venv/bin/python server.py check
```

```text
config: notes.greeting="Hi" (env GREETING)
```

`--help` lists every setting with its env var and flag, the built-in ones included, and
`schema` prints the config's JSON Schema. `serve` is the default command, so
`.venv/bin/python server.py --greeting Hey` serves with that greeting. Flags go after the command
word: `server.py check --greeting Hey`.

## Where to go from here

- [Serving plugins](Serving-Plugins): agents, rules, plugins from git, and what each kind becomes.
- [Reaching every client](Reaching-Every-Client): tools-only clients and the Skills extension.
- [Configuring a server](Configuring-a-Server): config files, secrets, the built-in settings.
- [Keeping state](Keeping-State): the store, the bus, the inbox and tasks.
- [HTTP surface guide](HTTP-Surface-Guide): routes, [OpenAPI][], probes and generated pages.

---

See also: [Home](Home) · [Serving plugins](Serving-Plugins) · [Configuring a server](Configuring-a-Server)

[Claude Code]: https://code.claude.com/docs/en/overview
[FastMCP]: https://gofastmcp.com/
[MCP]: https://modelcontextprotocol.io/
[OpenAPI]: https://www.openapis.org/
[Pydantic]: https://docs.pydantic.dev/
[PyPI]: https://pypi.org/project/kubed-mcp/
