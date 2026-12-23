# Configuring a server

Every kubed-mcp server has one config. It is composed from the built-in sections and the ones you
write, and it loads from a YAML file, env vars and flags. This page shows how to add your own
settings, where values come from, and the commands `Cli` gives your server. The exact rules are
the [config](config) and [cli](cli) spec areas.

## A section of your own

A section is a [Pydantic][] model registered under a key with `@config`. `Field` takes the default,
then the env var and the flag that set the item:

```python
from pydantic import BaseModel, ConfigDict, SecretStr

from kubed.mcp import Cli, Field, Inject, QuickMCP, config


@config("weather")
class WeatherSettings(BaseModel):
    model_config = ConfigDict(extra="forbid")

    url: str = Field("https://api.example.com", env="WEATHER_URL", arg="--weather-url")
    api_key: SecretStr | None = Field(None, env="WEATHER_API_KEY", arg="--weather-api-key")
    cities: list[str] = Field(default_factory=list, env="WEATHER_CITIES", arg="--weather-cities")


def build(loaded) -> QuickMCP:
    mcp = QuickMCP("weather", loaded=loaded)

    @mcp.tool
    def cities(settings: Inject[WeatherSettings]) -> list[str]:
        """The cities this server reports on."""
        return settings.cities

    return mcp


cli = Cli("weather", build=build, sections=[WeatherSettings])

if __name__ == "__main__":
    raise SystemExit(cli())
```

- `extra="forbid"` is required, so an unknown key is an error and never a silent default.
- A tool that names `Inject[WeatherSettings]` gets the loaded section. The client never sees that
  parameter.
- A `SecretStr` item is sensitive: no log line, `--help` or error shows its value.
- An env var for a list or a mapping holds JSON: `WEATHER_CITIES='["Rome"]'`.

`Cli` loads the config, then calls `build` with it. Give it the same section classes your tools
inject. To package the server, point a console script at `cli`.

## Where values come from

Each item takes the highest of these that sets it:

1. the field's default;
2. the config file, named by `--config-file` or `CONFIG_FILE`;
3. env vars;
4. flags.

The file holds the whole config, keyed as the config is, built-in sections included:

```yaml
weather:
  cities:
  - Lisbon
  - Oslo
server:
  port: 9000
```

`check` loads the config and prints the boot line, which says where each value came from. With the
file above saved as `config.yaml`:

```sh
CONFIG_FILE=config.yaml WEATHER_API_KEY=not-a-real-key python server.py check --weather-url https://weather.example.com
```

```text
config: server.port=9000 (file config.yaml), weather.url="https://weather.example.com" (arg --weather-url), weather.api_key=*** (env WEATHER_API_KEY), weather.cities=["Lisbon","Oslo"] (file config.yaml)
```

The server logs the same line each time it starts. Items left at their default are not in it.

## When the config is wrong

A load error names the item, the source and what was expected, then exits 2:

```text
$ WEATHER_CITIES=Rome python server.py check
weather: the config did not load:
  weather.cities (env WEATHER_CITIES): must be a JSON array
```

One load reports every error it finds, so a pod's log lists them all at once. An unknown flag is
an error too, and the value after it is never shown. A command word after the flags, as in
`python server.py --port 9000 check`, gets `check is a command: put it first`.

A section the config refuses, such as one without `extra="forbid"`, is one line and exit 2 as
well, naming the class and what to change.

## The commands

`Cli` gives every server the same commands. The first argument is the command when it names one,
and otherwise the command is `serve`:

| Command | Does |
|---|---|
| `serve` | runs the server; `python server.py --port 9000` is `serve --port 9000` |
| `check` | loads the config, prints the boot line and exits 0 |
| `schema` | prints the config's JSON Schema |
| `--help` | lists every item with its flag, env var and default |
| `--version` | prints the distribution's version |

Flags go after the command word: `python server.py check --port 9000`. A component can add a
command of its own, and a server can replace a built-in one.

## The built-in sections

Every server has these, so their names are the same in every kubed-mcp server:

| Section | Holds | Env vars |
|---|---|---|
| (top level) | `transport`: `stdio`, `http`, `streamable-http` | `TRANSPORT` |
| `server` | the HTTP host, port and graceful timeout, and whether [OpenAPI][] is served | `HOST`, `PORT`, `GRACEFUL_TIMEOUT`, `OPENAPI` |
| `delivery` | what clients get by default ([Reaching every client](Reaching-Every-Client)) | `DELIVERY_*` |
| `logging` | the level, the line format, levels per logger | `LOG_LEVEL`, `LOG_FORMAT`, `LOG_LEVELS`, `LOG_CLIENT_LEVEL` |
| `telemetry` | profiles and [OpenTelemetry][] ([Telemetry guide](Telemetry-Guide)) | `TELEMETRY_*` |
| `store` | the engine, `memory` or `redis`, and the key prefix ([Keeping state](Keeping-State)) | `STORE_ENGINE`, `STORE_PREFIX` |
| `redis` | where [Redis][] is | `REDIS_HOST`, `REDIS_PORT`, `REDIS_DB`, `REDIS_USERNAME`, `REDIS_PASSWORD`, `REDIS_SSL` |

The HTTP host defaults to 127.0.0.1, so a server in a container needs `HOST=0.0.0.0`. To change a
built-in default in your server, subclass its class under the same key and restate the field with
its `env` and `arg`. The [config](config) spec area shows how.

## A server without `Cli`

`QuickMCP("name", argv=sys.argv[1:])` loads the config itself, from the same file, env vars and
flags, and has no commands: every argument is a flag. Pass your sections as
`QuickMCP(..., sections=[...])`. Move to `Cli` when you want `check`, `schema` and `--help`.

---

See also: [Getting started](Getting-Started) · [Keeping state](Keeping-State) · [config](config) ·
[cli](cli)

[OpenAPI]: https://www.openapis.org/
[OpenTelemetry]: https://opentelemetry.io/
[Pydantic]: https://docs.pydantic.dev/
[Redis]: https://redis.io/
