# Config sources: the file, env vars and arguments, with explicit names, provenance and safe errors: plan

> **History.** Written 2026-11-26 for Dr K. It is the plan of record for #50 (Epic 5, #47), built in
> #52 on `issue-50`, which merges into `issue-47`. It builds [config](../specs/config.md) CFG-7 to
> CFG-10 and CFG-12 to CFG-14 inside the one loading function that
> [the config core plan](2026-11-26-config-core.md) left. It closes that plan's three CFG-13
> carry-overs. It also edits CFG-12 (adding `code`, with the kinds an open set), APP-2, APP-3 and
> FAC-11. The epic's [design](2026-11-25-config-design.md) is the why, and this plan doesn't replace
> it. Built in #52.

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** an operator sets any config item from one YAML file, the env var or the flag its field
names. quick-mcp merges them over the defaults, records where each item came from, never shows a
secret, and reports every error of a load at once, each with its path and source.

**Architecture:** everything stays in the FastMCP-free `kubed/mcp/_config.py`. `_compose` learns
each field's item record (names, sensitivity, how a raw value decodes) and refuses bad names. `_load`
reads three layers (file, env, argv) into nested mappings and deep-merges them over the defaults. It
validates once, then attributes each error and each leaf item to the highest layer holding its path.
`QuickMCP` passes `argv=` and `environ=` through and exposes `mcp.config_sources`.

**Tech Stack:** Python 3.11–3.14, pydantic 2.12 (its secret types), PyYAML (`safe_load`), argparse,
pytest, ruff.

**Spec:** the issue's spec, in #50's notes, confirmed by the parent #47 at 04:00 UTC on 2026-11-26
and approved by Dr K. The design below is that spec, settled against the code on `issue-50`. There is
no separate spec file: this plan is the record, and Task 5 writes the rows.

## The design this settles

The parent's rulings are not to reopen:
- arguments are read only when a server passes them;
- sensitive means a pydantic secret type;
- provenance adds `code`, with the kinds an open set;
- containers and models take JSON, and `NoDecode` passes the raw string;
- one info line at load.

Where the spec left a detail open, the choice made here is marked **(settled here)**.

1. **Inputs.**
   - The signatures become `QuickMCP(name, *, sections=(), config=None, argv=None, environ=None,
     header_prefix=None, **fastmcp_options)` and `_load(sources, values, *, argv=None,
     environ=None) -> _Loaded`.
   - `argv=None` reads no flags, and quick-mcp never reads `sys.argv`. `environ=None` reads
     `os.environ`.
   - With `values` given (`config=`), nothing else is read. Passing `argv` or `environ` with it is
     the `TypeError` "config= reads no flags or env vars: pass config=, or argv= and environ=, not
     both".
   - `argv` must be a sequence of `str`. A `str`, `bytes` or a non-`str` element is the `TypeError`
     "argv= takes a list of strings, such as sys.argv[1:]". `environ` must be a `Mapping`, else the
     `TypeError` "environ= takes a mapping of env var names to values, such as os.environ"
     **(settled here)**.
2. **Items (CFG-7), recorded at composition.**
   - `_compose` walks the composed model from its top fields. A field whose annotation, with
     `Annotated` and a `None` member stripped, is one `BaseModel` subclass is *model-typed*, and the
     walk descends into it. Every other field is a *leaf*.
     - A model already on the walk's current path is treated as a leaf, so a self-referencing
       `next: Linked | None` ends.
     - A union of several models, a list, dict or tuple of models, and a secret are leaves.
   - Each field reached gives an `_Item`:
     - `loc`: the validation keys from the top, each the field's `validation_alias` when that is a
       `str`, else its name;
     - `attrs`: the field names, for reading the loaded value;
     - `path`: `".".join(loc)`;
     - `leaf`;
     - `env` and `arg`, read from `json_schema_extra` when it is a dict;
     - `sensitive`;
     - `takes`: `"string"`, `"array"` or `"object"`.
   - Items are ordered depth-first in declaration order: the root's fields, then each keyed section
     in registration order.
   - `env` and `arg` are used exactly as written and are case-sensitive. They may sit on a
     model-typed field, whose value is then a JSON object.
   - Refused at composition, each naming the field's dotted path:
     - `TypeError`:
       - an `arg` that doesn't match `^--[^-\s=][^\s=]*$`, saying a flag starts with `--`;
       - an `env` containing `=` or `\0`;
       - `env` or `arg` on a field of a model that the walk reaches only through a list, dict,
         tuple or union, saying such a field can't be set by name **(settled here)**;
       - an `env`, `arg` or `sensitive` given by a `FieldInfo` nested inside the field's
         annotation, such as `Optional[Annotated[SecretStr, Field(sensitive=True)]]` or
         `list[Annotated[str, Field(env="X")]]`, saying to put `Field(...)` on the field itself.
         The spec names `sensitive`, and `env` and `arg` are refused there too, because nested
         they would silently do nothing **(settled here)**.
     - `ValueError`:
       - two items declaring one env name or one flag, naming both paths (one model class at two
         paths counts);
       - an item declaring `CONFIG_FILE` or `--config-file`, saying quick-mcp reads it for the
         config file.
   - These checks run in `_compose`, so `config_schema` refuses what `QuickMCP` refuses.
   - The checks on nested item keywords and on `sensitive=True` (below) run over every model the
     strictness walk reaches, with that walk's path.
3. **Sensitive (CFG-13).**
   - A *secret type* is `SecretStr`, `SecretBytes`, a subclass of either, or `Secret[T]`, whose
     `typing.get_origin` is a subclass of `pydantic.Secret`, or a subclass of `Secret`.
   - A field is sensitive when a secret type appears anywhere in its annotation (`SecretStr | None`,
     `list[SecretStr]`, `dict[str, SecretStr]`), without descending into another model's fields,
     whether or not it is marked **(settled here: anywhere, not only at the top)**.
   - `Field(sensitive=True)` on a field with no secret type is the `TypeError` "<path>:
     sensitive=True needs a secret type: use SecretStr, SecretBytes or Secret[T]".
   - `Field` no longer sets `repr=False`: the secret types mask themselves. Its docstring drops "A
     dump still holds it" and says that a sensitive item is a secret type, that pydantic masks it
     in repr, str and every dump, and that `get_secret_value()` reads it.
   - **The schema:** `config_schema` generates with a private `GenerateJsonSchema` subclass whose
     `model_schema` writes `"sensitive": true` on the property of every sensitive field of
     `schema["cls"]`, keyed by its alias. `_scrub` then drops those properties' defaults and examples
     as it does today. pydantic marks only `SecretStr` and `SecretBytes` (`writeOnly`), and not
     `Secret[T]`, so the mark can't come from pydantic's own output.
   - **Error paths:** `_path(loc, model)` walks `loc` with a set of classes, which starts as the
     composed model.
     - A `str` part that is a key of a field of any class in the set is written. If that field is
       sensitive, the walk stops after it.
     - Otherwise the model classes the field's annotation reaches (through `Optional`,
       `Annotated`, unions, lists, tuples, sets and dict values) join the set. The set only
       grows, so a dict key that happens to name a field can't hide a later secret field
       **(settled in the build)**. A path may then stop early, never late.
     - Any other part (an index, a dict key, a union tag) is written as today and leaves the
       set as it is.
     - So no dict key or index below a sensitive field prints, at any depth. This fixes #48's
       Medium finding.
   - **Provenance** holds sources only.
   - **The boot line** shows a sensitive item as `***`.
4. **The file (CFG-9).**
   - Its path is `--config-file` from argv, else `CONFIG_FILE` from environ. A blank flag is unset,
     so `CONFIG_FILE` applies. A blank `CONFIG_FILE` names no file. A path is used as given,
     relative to the working directory, with no `~` expansion.
   - It is read with `Path.read_text(encoding="utf-8")` and `yaml.safe_load`. An empty file, or one
     holding only `null`, is `{}`.
   - The fixed texts, each one line under the header in item 9:
     - `config file <path> does not exist`;
     - `config file <path> is not a file`;
     - `config file <path> cannot be read: <ExcType>`, for any `OSError` or `UnicodeDecodeError`,
       with the exception's class name only;
     - `config file <path> is not valid YAML at line L, column C`, from the error's
       `problem_mark` (1-based), or `config file <path> is not valid YAML` without one. Never the
       parser's message, which quotes the text;
     - `config file <path> must be a mapping, not a <type(data).__name__>`.
   - A file error stops the load at once and is raised alone, as `ValueError("the config did not
     load:\n  config file …")`. It isn't mixed with argv errors **(settled here: the same header as
     every load error)**.
   - The file's path is not an item, and its layer's name is the path as given.
5. **Env vars and flags.**
   - An env var is read only when an item declares its name: `environ.get(name)`.
   - **argv** is parsed by a private `argparse.ArgumentParser` subclass, built with
     `add_help=False`, `allow_abbrev=False` and `argument_default=argparse.SUPPRESS`.
     - It has one `store` option per declared `arg`, with `dest=f"item{i}"` so `--a-b` and `--a_b`
       don't collide, plus `--config-file` (`dest="config_file"`).
     - Its `error()` raises a private exception carrying argparse's message, so it never exits on
       any Python from 3.11 on.
     - It is parsed with `parse_known_args`.
     - A repeated flag keeps its last value.
   - **argv errors**, collected:
     - a leftover token whose text up to any `=` has a flag's shape (`^--[^-\s=][^\s=]*$`) is an
       unknown flag, reported by that text. When it has no `=`, a following token without a
       flag's shape is its value, never reported, even when it starts with `-` (a token such as `-s3cret`)
       **(settled in the build: a value may start with `-`)**;
     - any other leftover, a short or malformed flag included, is a positional, counted and never
       quoted;
     - every token after a bare `--` is a positional, counted and never quoted. argv is cut at the
       first `--` before argparse sees it, so what an argparse version does with `--` doesn't
       matter **(settled in the build)**;
     - an argparse error (a flag without its value) leaves the arg layer empty and reads no file.
       The load still validates env and the defaults and reports their errors with it.
   - **Blank first:** a value that is blank (item 6) is dropped before any decoding, and records
     nothing.
   - **Decoding by `takes`:**
     - `"string"` passes the raw string to pydantic's lax validation;
     - `"array"` and `"object"` `json.loads` it.
     - A string that isn't JSON, or JSON of the other kind, is the fixed error `must be a JSON
       array` or `must be a JSON object`, and that item contributes nothing.
   - `takes` comes from the annotation with `Annotated`, a `None` member and a secret wrapper
     stripped (`Secret[T]` is `T`, and `SecretStr` is a string):
     - `"array"`: `list`, `set`, `frozenset`, `tuple`, or a `collections.abc` `Sequence` or `Set`
       other than `str`;
     - `"object"`: `dict`, `Mapping`, or a `BaseModel` subclass;
     - a union whose members are all one kind takes that kind;
     - anything else, or `NoDecode` in the field's metadata or anywhere in its annotation, is
       `"string"`.
   - `NoDecode` is a public marker class, used as `Annotated[list[str], NoDecode]`, exported from
     `kubed.mcp`.
6. **Blank means unset (CFG-10).**
   - Blank is `None`, or a `str` that is empty after `strip()`.
   - Env and argv: dropped before decoding.
   - File: a mapping entry whose value is blank is removed at every depth of nested mappings. Lists
     and their items are left to the validators.
7. **Layers and merge (CFG-8).**
   - A layer is `_Layer(kind, data, names)`:
     - `data` is a nested mapping keyed as the config;
     - `names` is a tuple of `(loc, name)` contributions;
     - the file layer is `_Layer("file", data, (((), path),))`;
     - values in code are `_Layer("code", given, (((), None),))`.
   - **Within the env layer and the arg layer,** contributions are merged in order of `len(loc)`,
     then declaration order. So a name on a nested field beats a name on the model field that holds
     it **(settled here)**.
   - **`_merge(low, high)`:**
     - two mappings merge key by key, at every depth;
     - otherwise `high` replaces `low` whole: lists, scalars, secrets, a scalar over a mapping and
       a mapping over a scalar;
     - a `BaseModel` instance on the low side under a high mapping counts as
       `{name: getattr(instance, name)}` over its class's fields.
   - **Over the defaults:** after `file`, then `env`, then `arg` are merged, the result goes over the
     defaults.
     - For each model-typed field present in the merged data as a mapping, when the field's
       `info.default` is a `BaseModel` instance, the data is merged over that instance, at every
       depth.
     - When the field has a `default_factory` that takes no argument instead, it is called once,
       and when its result is a `BaseModel` instance the data is merged over it exactly as over
       `info.default`. A factory that takes the validated data is never called. pydantic calls
       the factory itself when the field is absent, so it runs once per load either way
       **(settled in the build)**.
     - So a section's customised default instance keeps the values a layer doesn't set.
     - Values given in code go over the defaults the same way. Instances given in code are kept as
       given.
   - The merged mapping is validated once.
8. **Provenance (CFG-12).**
   - `Source(kind: str, name: str | None = None)` is a public `NamedTuple`, exported from
     `kubed.mcp`.
     - `kind` is an open set: `"default"`, `"file"`, `"env"`, `"arg"` and `"code"` today, and #49
       adds `"hook"`.
     - `name` is the file path, the env var or the flag, else `None`.
     - `str(source)` is the kind alone when the name is `None`, else `"<kind> <name>"`:
       `default`, `code`, `file /etc/kb.yaml`, `env PORT`, `arg --port`.
   - **`_source(loc, layers) -> Source`,** replacing `_source(loc, given)`:
     - **A layer holds `loc`** when walking its data by the `loc` parts reaches the end, or reaches
       a value that isn't a mapping (a `BaseModel` instance holds everything below it).
     - **The source** is the highest layer holding `loc`, else `Source("default")`. An env or arg
       layer with no contribution takes no part, so a load with nothing set says `default`
       **(settled in the build)**.
     - **Its name** is that of the deepest contribution whose `loc` is a prefix of `loc`. Failing
       that, when exactly one contribution lies below `loc`, its name. Otherwise `None`.
   - **The record:**
     - every leaf item's path maps to `_source(item.loc, layers)`;
     - `_Loaded` gains `sources: Mapping[str, Source]`, a `types.MappingProxyType` in item order;
     - `mcp.config_sources` returns it.
   - **The boot line:** one `INFO` record on `logging.getLogger("kubed.mcp.config")`, once per
     successful load.
     - It is `config: ` followed by `", ".join(f"{path}={value} ({source})")` over the leaf items
       whose source isn't `default`.
     - `value` is `***` for a sensitive item. Otherwise it is the loaded value read by `attrs`
       (`None` if an attribute is missing), as `TypeAdapter(Any).dump_json(value).decode()`.
     - With every item at its default, it is `config: all defaults`.
9. **Errors (CFG-14).**
   - One load collects, in this order:
     1. argv errors;
     2. decode errors;
     3. every validation error of the merged model.
   - It raises them as one `ValueError("the config did not load:\n" + lines)`, outside any
     `except`, so nothing is chained.
   - Each line is `  <path> (<source>): <text>`:
     - a validation error's path is `_path(loc, model)`, its source `_source(loc, layers)`, and its
       text `_message`, which is unchanged;
     - an unknown key is attributed to the layer holding it, and a mismatch to the highest layer
       holding its path.
   - The argv and decode lines **(settled here)**:
     - `  the arguments (arg --nope): no item takes this flag`
     - `  the arguments (arg): no item takes a positional argument, got N; a server passes argv=sys.argv[1:]`
     - `  the arguments (arg): <argparse's message>`, such as `argument --port: expected one argument`
     - `  recording.tags (env RECORDING_TAGS): must be a JSON object`
   - No line quotes a value. A flag's text is the flag, and a positional is counted, not quoted.
10. **Servers (downstream).** A server writes `QuickMCP(name, sections=[…], argv=sys.argv[1:])` in
    its entry point, and declares `Field(env=…, arg=…)` on its items. Its secret fields become
    `SecretStr` or `Secret[T]`, read with `get_secret_value()`. `--help`, subcommands and the exit
    on an error are the server's. A `config_parser()` helper is out of scope, and is in the
    family's open questions.

## Global Constraints

- `from __future__ import annotations` at the top of every module. `kubed/` gets no `__init__.py`.
- `kubed/mcp/_config.py` imports only pydantic, PyYAML (`yaml`, already a dependency) and the
  standard library at module level, and never FastMCP or `pydantic_core`.
- New public names: `Source` and `NoDecode` in `kubed.mcp` (eager, beside `Config`), `QuickMCP`'s
  `argv=` and `environ=`, and `mcp.config_sources`. The sensitive item becoming a secret type is
  the **BREAKING:** line. No other public name changes.
- No error, provenance record or dump holds a config value, a flag's value or a positional's text,
  and no log line holds a sensitive item's value. Every message names the path and the source in
  quick-mcp's words.
- **Tests:** no network, `tmp_path` for files, and test section classes at module level.
  - **Every test that loads a config passes `environ=` or `config=`, and never reads the
    process's env.** #49 inherits this rule, because its serving names `HOST`, `PORT` and
    `LOG_LEVEL` may be set on a CI runner. argv is always passed when flags are tested.
  - A test may set a process var with `monkeypatch.setenv` only to prove that it is read
    (`environ=None`) or that it isn't (`config=`, or `environ=` given).
- Checks, as CI and this repository's rules run them:
  - `ruff check .` (lint.yml);
  - `ruff format --check .`;
  - `pytest` (test.yml, after `pip install -e .[test,tasks]`).
- Wiki edits are left in the `docs/` checkout. The job commits them on the wiki branch `issue-50`
  and moves the pointer here. No git runs inside `docs/`, and the wiki's `master` is never pushed.
  Spec text is in the present tense, with no issue numbers and no names but Dr K's.
- `.github/` is not touched.

## Review Focus

1. **The argv a server actually passes.** `argv=sys.argv` (the program name as a positional) must
   give the collected line that says `argv=sys.argv[1:]`. `argv="--port 1"` must be a `TypeError`,
   never a character-by-character parse. No `SystemExit`, ever (Task 2,
   `test_a_positional_says_to_pass_argv_from_one` and `test_argv_must_be_a_list_of_strings`).
2. **An unknown flag followed by a secret.** `--tokn s3cret` and `--tokn=s3cret` (a typo for a
   real flag) must report `--tokn` and never `s3cret`, not even as a stray positional (Task 2,
   `test_an_unknown_or_abbreviated_flag_is_a_collected_error`).
3. **A customised default instance.** A field `limits: Limits = Limits(burst=5)` with only
   `TELEMETRY_RATE` set must keep `burst == 5`, not fall back to the class default (Task 2,
   `test_a_default_instance_keeps_its_values_under_a_layer`).
4. **One model class at two paths, and a model that refers to itself.** `primary: Db` and
   `replica: Db`, where `Db.host` has `env="DB_HOST"`, is a duplicate naming both paths.
   `next: Linked | None` composes without recursing forever (Task 1,
   `test_a_name_declared_twice_names_both_paths` and `test_a_self_referencing_model_ends_the_walk`).
5. **A name nobody can set.** `env=` on a field of a model held in `list[Server]` must be refused
   at composition, not silently never read (Task 1,
   `test_a_name_inside_a_list_of_models_is_refused`).

---

### Task 1: Items, names and secrets at composition

**Files:**
- Modify: `kubed/mcp/_config.py`: `Field` (lines 112–160), `_check_strict` (235–270), `_compose`
  (276–337), `_Composition` (163–168), `config_schema` (562–582); new `NoDecode`, `_Item`,
  `_is_secret`, `_items`, `_Schema`.
- Modify: `tests/test_config.py`: the sensitive fixtures become secret types:
  - `Secretive.token`: `SecretStr = Field(SecretStr("dflt"), sensitive=True)`;
  - `Serial.token`: `SecretStr = Field(SecretStr("dflt"), sensitive=True)`;
  - `Exampled.secret`: `SecretStr = Field(SecretStr("x"), sensitive=True, examples=["dflt"])`;
  - `Hushed`: only `token: SecretStr = SecretStr("hunter2")`, with no mark. Its `shown` field and
    the "caller's own `repr=` wins" assertion go, and the test is renamed
    `test_a_secret_is_kept_out_of_every_repr`;
  - `HoldsOpaque.thing` loses `sensitive=True`. Its test still checks that no warning prints the
    default.
- Test: `tests/test_config_sources.py` (new, `pytestmark = pytest.mark.unit`), section
  `# -- items`.

**Interfaces:**
- Consumes: #48's `_compose`, `_check_strict`, `_models_in`, `_scrub`.
- Produces, in `kubed/mcp/_config.py`:
  - `class NoDecode`: a marker, used as the class itself in `Annotated[..., NoDecode]`.
  - `class _Item(NamedTuple)`: `loc: tuple[str, ...]`, `attrs: tuple[str, ...]`, `path: str`,
    `leaf: bool`, `env: str | None`, `arg: str | None`, `sensitive: bool`,
    `takes: Literal["string", "array", "object"]`.
  - `_Composition` gains `items: tuple[_Item, ...]`.
  - `_is_secret(annotation: object) -> bool`.
  - `_sensitive_fields(cls: type[BaseModel]) -> frozenset[str]`: field names, cached per class.

- [ ] **Step 1: Write the failing tests**

Module-level fixtures for `tests/test_config_sources.py`, which Tasks 2 to 4 reuse:
- `Serve`: `@config()`, a `Config` with `port: int = Field(8000, env="PORT", arg="--port")` and
  `name: str = "flow"`.
- `Rec`: `@config("recording")`, a `Config` with:
  - `inbox: str | None = Field(None, env="RECORDING_INBOX", arg="--recording-inbox")`;
  - `tags: dict[str, str] = Field(default_factory=dict, env="RECORDING_TAGS", arg="--recording-tags")`;
  - `hosts: list[str] = Field(default_factory=list, env="RECORDING_HOSTS")`;
  - `raw: Annotated[list[str], NoDecode] = Field(default_factory=list, env="RECORDING_RAW")`, with
    a `mode="before"` validator that splits a `str` on `,`;
  - `token: SecretStr | None = Field(None, env="RECORDING_TOKEN", arg="--recording-token")`;
  - `keys: Secret[dict[str, int]] | None = Field(None, env="RECORDING_KEYS")`.
- `Limits(Config)`: `burst: int = 1`, `rate: int = Field(2, env="TELEMETRY_RATE")`.
- `Tel`: `@config("telemetry")`, a `Config` with
  `limits: Limits = Field(Limits(burst=5), env="TELEMETRY_LIMITS")`.
- `Linked(Config)`: `val: int = 0`, `next: Linked | None = None`. `@config("chain") Chain` holds
  `head: Linked = Linked()`.
- `Db(Config)`: `host: str = Field("", env="DB_HOST")`. `@config("dbs") Dbs` holds
  `primary: Db = Db()` and `replica: Db = Db()`.
- `Server(Config)`: `host: str = Field("", env="SERVER_HOST")`. `@config("fleet") Fleet` holds
  `servers: list[Server] = []`.

```python
def paths(*sections):
    return {i.path: i for i in _compose([sections]).items}


def test_items_follow_model_fields_and_stop_at_everything_else() -> None:
    items = paths(Serve, Rec, Tel)
    assert [p for p, i in items.items() if i.leaf] == [
        "port", "name", "recording.inbox", "recording.tags", "recording.hosts",
        "recording.raw", "recording.token", "recording.keys",
        "telemetry.limits.burst", "telemetry.limits.rate",
    ]
    assert not items["telemetry.limits"].leaf and items["telemetry.limits"].env == "TELEMETRY_LIMITS"
    assert items["port"].env == "PORT" and items["port"].arg == "--port"
    assert items["name"].env is None and items["name"].arg is None


@pytest.mark.parametrize(
    "path, takes",
    [
        ("port", "string"), ("recording.inbox", "string"), ("recording.tags", "object"),
        ("recording.hosts", "array"), ("recording.raw", "string"),
        ("recording.token", "string"), ("recording.keys", "object"),
        ("telemetry.limits", "object"),
    ],
)
def test_each_item_knows_how_its_raw_value_decodes(path, takes) -> None:
    assert paths(Serve, Rec, Tel)[path].takes == takes
    # also, in-test fixtures: `int | list[int]` is "string", `tuple[int, ...] | None` is "array"


def test_a_secret_typed_field_is_sensitive_marked_or_not() -> None:
    items = paths(Rec)
    assert items["recording.token"].sensitive and items["recording.keys"].sensitive
    assert not items["recording.inbox"].sensitive
    # Marked(Config) with `t: SecretStr = Field(SecretStr("x"), sensitive=True)` composes, sensitive
    # Listed(Config) with `ts: list[SecretStr] = []` is sensitive too


def test_sensitive_on_a_type_that_is_not_a_secret_is_refused() -> None:
    # @config("plain") class PlainMarked(Config): token: str = Field("x", sensitive=True)
    with pytest.raises(TypeError, match=r"plain\.token: sensitive=True needs a secret type: use SecretStr"):
        _compose([[PlainMarked]])


@pytest.mark.parametrize("section, path", [(NestedMark, "nested.t"), (NestedEnv, "nestedenv.xs")])
def test_an_item_keyword_inside_an_annotation_is_refused(section, path) -> None:
    # NestedMark: t: Optional[Annotated[SecretStr, Field(sensitive=True)]] = None
    # NestedEnv:  xs: list[Annotated[str, Field(env="X")]] = []
    with pytest.raises(TypeError, match=rf"{re.escape(path)}: .*Field\(\.\.\.\) on the field itself"):
        _compose([[section]])


@pytest.mark.parametrize("field, match", [(dict(arg="port"), "--"), (dict(arg="--"), "--"), (dict(env="A=B"), "=")])
def test_a_bad_flag_or_env_name_is_refused(field, match) -> None:
    section = config("bad")(create_model("Bad", __base__=Config, x=(int, Field(0, **field))))
    with pytest.raises(TypeError, match=rf"bad\.x: .*{re.escape(match)}"):
        _compose([[section]])


def test_a_name_declared_twice_names_both_paths() -> None:
    with pytest.raises(ValueError, match=r"DB_HOST.*dbs\.primary\.host.*dbs\.replica\.host"):
        _compose([[Dbs]])
    # and across sections: two sections whose fields declare env="DUP", and two declaring arg="--dup"


@pytest.mark.parametrize("field", [dict(env="CONFIG_FILE"), dict(arg="--config-file")])
def test_quick_mcps_own_names_are_reserved(field) -> None:
    section = config("own")(create_model("Own", __base__=Config, x=(str, Field("", **field))))
    with pytest.raises(ValueError, match=r"own\.x: .*config file"):
        _compose([[section]])


def test_a_name_inside_a_list_of_models_is_refused() -> None:
    with pytest.raises(TypeError, match=r"fleet\.servers.*SERVER_HOST|SERVER_HOST.*fleet\.servers"):
        _compose([[Fleet]])


def test_a_self_referencing_model_ends_the_walk() -> None:
    items = paths(Chain)
    assert "chain.head.val" in items and items["chain.head.next"].leaf


def test_the_schema_marks_every_secret_and_writes_no_default() -> None:
    props = config_schema(Rec, Marked)["$defs"]["Rec"]["properties"]
    for name in ("token", "keys"):
        assert props[name]["sensitive"] is True and "default" not in props[name]
    assert "sensitive" not in props["inbox"]
    assert "dflt" not in json.dumps(config_schema(Marked))  # Marked's default is SecretStr("dflt")


def test_a_secret_is_masked_in_every_repr_and_dump() -> None:
    loaded = _load([[Rec]], {"recording": {"token": "s3cret", "keys": {"k": 1}}}).config
    for text in (repr(loaded), str(loaded), repr(loaded.recording), loaded.model_dump_json(),
                 loaded.recording.model_dump_json()):
        assert "s3cret" not in text and '"k"' not in text
    assert loaded.recording.token.get_secret_value() == "s3cret"
```

`create_model`, `Secret` and `SecretStr` come from pydantic, and `NoDecode` from
`kubed.mcp._config` (its export is Task 4).

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_config_sources.py tests/test_config.py -v`
Expected: `tests/test_config_sources.py` fails to collect with `ImportError: cannot import name
'NoDecode'`. The rewritten fixtures in `tests/test_config.py` still pass or fail on `repr`.

- [ ] **Step 3: Implement in `kubed/mcp/_config.py`**

As design items 2 and 3 say:
- `NoDecode`, `_Item`, `_is_secret` and `_sensitive_fields`.
- The item walk, with the name checks, building `_Composition.items` in `_compose` after the
  strictness walk.
- The nested-keyword check and the `sensitive=True` type check, inside the strictness walk.
- `Field` without `repr=False`, and its docstring.
- `_Schema(GenerateJsonSchema)` overriding `model_schema`, passed to `model_json_schema` as
  `schema_generator=_Schema` in `config_schema`. Its docstring says why: pydantic doesn't mark
  `Secret[T]`.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_config_sources.py tests/test_config.py -v`
Expected: PASS.

- [ ] **Step 5: Checks and commit**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add kubed/mcp/_config.py tests/test_config.py tests/test_config_sources.py
git commit -m "feat(config)!: items with literal names, checked at composition; sensitive means a secret type"
```

### Task 2: The file, env vars and argv, merged over the defaults

**Files:**
- Modify: `kubed/mcp/_config.py`: `_load` (453–506), `_source` (409–415), `_Loaded`; new
  `Source`, `_Layer`, `_blank`, `_read_file`, `_read_env`, `_read_argv`, `_decode`, `_merge`,
  `_over_defaults`.
- Modify: `tests/test_config.py`: every `_load(sources, None)` gains `environ={}`, and every
  `QuickMCP(...)` built without `config=` gains `environ={}`.
- Test: `tests/test_config_sources.py`, sections `# -- sources`, `# -- the file`, `# -- argv`,
  `# -- values` and `# -- errors`.

**Interfaces:**
- Consumes: Task 1's `_Item`, `_Composition.items` and `NoDecode`.
- Produces:
  - `class Source(NamedTuple)`: `kind: str`, `name: str | None = None`, with `__str__` as design
    item 8 says.
  - `_Layer(NamedTuple)`: `kind: str`, `data: dict[str, Any]`,
    `names: tuple[tuple[tuple[str, ...], str | None], ...]`.
  - `_source(loc: tuple[int | str, ...], layers: Sequence[_Layer]) -> Source`.
  - `_merge(low: Any, high: Any) -> Any`.
  - `_load(sources, values, *, argv: Sequence[str] | None = None, environ: Mapping[str, str] | None
    = None) -> _Loaded`. `_Loaded` gains `sources: Mapping[str, Source]`: an empty mapping here,
    and filled in Task 3.

- [ ] **Step 1: Write the failing tests**

A helper in the file:

```python
def load(*sections, argv=None, environ=None):
    return _load([sections or (Serve, Rec, Tel)], None, argv=argv, environ={} if environ is None else environ)
```

```python
# -- sources

def test_each_source_beats_the_one_below(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("port: 8001\n")
    env = {"CONFIG_FILE": str(f)}
    assert load().config.port == 8000
    assert load(environ=env).config.port == 8001
    assert load(environ={**env, "PORT": "8002"}).config.port == 8002
    assert load(environ={**env, "PORT": "8002"}, argv=["--port", "8003"]).config.port == 8003


def test_a_field_without_env_ignores_a_same_named_var_and_names_are_case_sensitive() -> None:
    loaded = load(environ={"NAME": "x", "name": "x", "port": "1"})
    assert loaded.config.name == "flow" and loaded.config.port == 8000


def test_env_on_a_nested_key_keeps_the_files_siblings(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("telemetry:\n  limits:\n    burst: 7\n")
    limits = load(environ={"CONFIG_FILE": str(f), "TELEMETRY_RATE": "9"}).config.telemetry.limits
    assert (limits.burst, limits.rate) == (7, 9)


def test_a_default_instance_keeps_its_values_under_a_layer() -> None:
    limits = load(environ={"TELEMETRY_RATE": "9"}).config.telemetry.limits
    assert (limits.burst, limits.rate) == (5, 9)
    assert _load([[Tel]], {"telemetry": {"limits": {"rate": 9}}}).config.telemetry.limits.burst == 5


def test_a_nested_name_beats_the_model_field_that_holds_it() -> None:
    env = {"TELEMETRY_LIMITS": '{"burst": 3, "rate": 4}', "TELEMETRY_RATE": "9"}
    limits = load(environ=env).config.telemetry.limits
    assert (limits.burst, limits.rate) == (3, 9)


def test_a_list_replaces_whole(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("recording:\n  hosts: [a, b]\n")
    assert load(environ={"CONFIG_FILE": str(f), "RECORDING_HOSTS": '["c"]'}).config.recording.hosts == ["c"]


def test_values_in_code_read_no_env_and_no_file(monkeypatch) -> None:
    monkeypatch.setenv("PORT", "1")
    monkeypatch.setenv("CONFIG_FILE", "/does/not/exist.yaml")
    assert _load([[Serve]], {"port": 2}).config.port == 2


@pytest.mark.parametrize("extra", [dict(argv=[]), dict(environ={})])
def test_config_with_argv_or_environ_is_a_type_error(extra) -> None:
    with pytest.raises(TypeError, match=r"config= reads no flags or env vars"):
        _load([[Serve]], {"port": 2}, **extra)


# -- blanks

def test_blank_values_never_override_a_lower_source(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("port: 8001\nrecording:\n  inbox: /in\n  tags: {a: b}\n")
    loaded = load(environ={"CONFIG_FILE": str(f), "PORT": "  ", "RECORDING_TAGS": ""},
                  argv=["--port", "", "--recording-inbox", " "])
    assert loaded.config.port == 8001 and loaded.config.recording.inbox == "/in"
    assert loaded.config.recording.tags == {"a": "b"}


def test_blank_and_null_file_entries_are_unset_at_any_depth(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("port:\nname: ' '\ntelemetry:\n  limits:\n    burst: ~\n")
    loaded = load(environ={"CONFIG_FILE": str(f)})
    assert (loaded.config.port, loaded.config.name, loaded.config.telemetry.limits.burst) == (8000, "flow", 5)


def test_a_blank_json_env_var_is_unset_not_a_decode_error() -> None:
    assert load(environ={"RECORDING_TAGS": "  ", "RECORDING_HOSTS": ""}).config.recording.tags == {}


def test_a_blank_inside_a_list_is_left_to_validation(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("recording:\n  hosts: ['', a]\n")
    assert load(environ={"CONFIG_FILE": str(f)}).config.recording.hosts == ["", "a"]


# -- the file

def _file_error(path) -> str:
    """The load's message for a named file, with an env error beside it that must not show."""
    with pytest.raises(ValueError) as caught:
        load(environ={"CONFIG_FILE": str(path), "PORT": "not a number"})
    return str(caught.value)


def test_a_missing_file_is_the_only_error(tmp_path) -> None:
    p = tmp_path / "nope.yaml"
    assert _file_error(p) == f"the config did not load:\n  config file {p} does not exist"


@pytest.mark.parametrize(
    "content, tail",
    [
        (None, r"is not a file"),  # None: CONFIG_FILE names tmp_path itself
        (b"\xff\xfe", r"cannot be read: UnicodeDecodeError"),
        (b"port: [1\nname: s3cret\n", r"is not valid YAML at line \d+, column \d+"),
        (b"- 1\n", r"must be a mapping, not a list"),
    ],
)
def test_a_named_file_that_cannot_be_used_stops_the_load(tmp_path, content, tail) -> None:
    path = tmp_path
    if content is not None:
        path = tmp_path / "c.yaml"
        path.write_bytes(content)
    message = _file_error(path)
    assert re.fullmatch(rf"the config did not load:\n  config file {re.escape(str(path))} {tail}", message)
    assert "s3cret" not in message


@pytest.mark.skipif(os.geteuid() == 0, reason="root reads any file")
def test_an_unreadable_file_names_the_error_class(tmp_path) -> None:
    p = tmp_path / "c.yaml"
    p.write_text("port: 1\n")
    p.chmod(0)
    assert _file_error(p).endswith(f"config file {p} cannot be read: PermissionError")


def test_an_empty_file_is_no_values(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("")
    assert load(environ={"CONFIG_FILE": str(f)}).config.port == 8000


def test_the_flag_names_the_file_over_the_env_var_and_a_blank_flag_is_unset(tmp_path) -> None:
    a, b = tmp_path / "a.yaml", tmp_path / "b.yaml"
    a.write_text("port: 1\n")
    b.write_text("port: 2\n")
    env = {"CONFIG_FILE": str(a)}
    assert load(environ=env, argv=["--config-file", str(b)]).config.port == 2
    assert load(environ=env, argv=["--config-file", " "]).config.port == 1
    assert load(environ={"CONFIG_FILE": ""}).config.port == 8000


# -- argv

def test_argv_none_reads_no_flags(monkeypatch) -> None:
    monkeypatch.setattr(sys, "argv", ["-c", "x", "--config-file", "y", "--port", "1"])
    assert load().config.port == 8000


@pytest.mark.parametrize("argv, flag", [(["--tokn", "s3cret"], "--tokn"), (["--tokn=s3cret"], "--tokn"), (["--po", "1"], "--po")])
def test_an_unknown_or_abbreviated_flag_is_a_collected_error(argv, flag) -> None:
    with pytest.raises(ValueError) as caught:
        load(argv=argv)
    message = str(caught.value)
    assert f"  the arguments (arg {flag}): no item takes this flag" in message
    assert "s3cret" not in message and "positional" not in message


def test_a_positional_says_to_pass_argv_from_one() -> None:
    with pytest.raises(ValueError) as caught:
        load(argv=["/usr/bin/server", "--port", "1"])
    message = str(caught.value)
    assert "  the arguments (arg): no item takes a positional argument, got 1; a server passes argv=sys.argv[1:]" in message
    assert "/usr/bin/server" not in message


def test_a_flag_without_its_value_is_a_collected_error_not_an_exit() -> None:
    with pytest.raises(ValueError, match=r"  the arguments \(arg\): argument --port: expected one argument"):
        load(argv=["--port"])


@pytest.mark.parametrize("argv", ["--port 1", b"--port", ["--port", 1]])
def test_argv_must_be_a_list_of_strings(argv) -> None:
    with pytest.raises(TypeError, match=r"sys\.argv\[1:\]"):
        load(argv=argv)


def test_flags_that_differ_only_in_dashes_and_underscores_both_load() -> None:
    # @config("dashes") class Dashes(Config): a: int = Field(0, arg="--a-b"); b: int = Field(0, arg="--a_b")
    loaded = load(Dashes, argv=["--a-b", "1", "--a_b", "2"])
    assert (loaded.config.dashes.a, loaded.config.dashes.b) == (1, 2)


def test_a_repeated_flag_keeps_its_last_value() -> None:
    assert load(argv=["--port", "1", "--port", "2"]).config.port == 2


# -- values

def test_scalars_are_strings_validated_in_lax_mode() -> None:
    assert load(environ={"PORT": "9000"}).config.port == 9000


def test_lists_dicts_and_models_take_json_from_env_and_flags() -> None:
    loaded = load(environ={"RECORDING_HOSTS": '["a", "b"]', "TELEMETRY_LIMITS": '{"burst": 3}'},
                  argv=["--recording-tags", '{"k": "v"}'])
    assert loaded.config.recording.hosts == ["a", "b"] and loaded.config.recording.tags == {"k": "v"}
    assert loaded.config.telemetry.limits.burst == 3


@pytest.mark.parametrize(
    "environ, line",
    [
        ({"RECORDING_TAGS": '{"s3cret"'}, "  recording.tags (env RECORDING_TAGS): must be a JSON object"),
        ({"RECORDING_TAGS": '["s3cret"]'}, "  recording.tags (env RECORDING_TAGS): must be a JSON object"),
        ({"RECORDING_HOSTS": '{"s3cret": 1}'}, "  recording.hosts (env RECORDING_HOSTS): must be a JSON array"),
    ],
)
def test_bad_json_names_the_item_and_source_never_the_value(environ, line) -> None:
    with pytest.raises(ValueError) as caught:
        load(environ=environ)
    assert line in str(caught.value) and "s3cret" not in str(caught.value)


def test_no_decode_passes_the_raw_string() -> None:
    assert load(environ={"RECORDING_RAW": "a,b"}).config.recording.raw == ["a", "b"]


# -- errors

def test_errors_from_every_source_are_reported_together(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("recording:\n  nope: 1\n")
    with pytest.raises(ValueError) as caught:
        load(environ={"CONFIG_FILE": str(f), "PORT": "x"}, argv=["--recording-tags", "[1]"])
    message = str(caught.value)
    assert message.startswith("the config did not load:\n")
    assert "  recording.tags (arg --recording-tags): must be a JSON object" in message
    assert "  port (env PORT): Input should be a valid integer" in message
    assert f"  recording.nope (file {f}): Extra inputs are not permitted" in message
    assert caught.value.__cause__ is None and caught.value.__context__ is None


def test_a_mismatch_is_the_highest_layer_holding_it(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("port: 1\n")
    with pytest.raises(ValueError, match=r"  port \(env PORT\): "):
        load(environ={"CONFIG_FILE": str(f), "PORT": "x"})
```

`os`, `re` and `sys` are imported at the top of the file.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_config_sources.py -v`
Expected: the new tests FAIL with `TypeError: _load() got an unexpected keyword argument 'environ'`.

- [ ] **Step 3: Implement in `kubed/mcp/_config.py`**

As design items 1 and 4 to 7, and item 9's order and lines, say:
- `Source`, with `__str__`.
- `_Layer`, `_blank`, `_decode`, `_read_file`, `_read_env` and `_read_argv`, with its private
  parser and exception.
- `_merge` and `_over_defaults`.
- `_source(loc, layers)`, as item 8 says.
- `_load` reads argv, then the file path, the file, env, then merges, validates and raises once.
  A code layer goes over the defaults too.

`_load`'s docstring states:
- the sources' order;
- that `argv=None` reads no flags, and `environ=None` reads `os.environ`;
- that `config=` reads neither;
- the `TypeError`s.

In `tests/test_config.py`, add `environ={}` to each call the Files list names.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_config_sources.py tests/test_config.py -v`
Expected: PASS, the #48 tests included.

- [ ] **Step 5: Checks and commit**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add kubed/mcp/_config.py tests/test_config.py tests/test_config_sources.py
git commit -m "feat(config): load from one YAML file, env vars and flags, merged deep over the defaults"
```

### Task 3: Provenance, the boot line, and secrets kept out of errors

**Files:**
- Modify: `kubed/mcp/_config.py`: `_path` (394–406) becomes `_path(loc, model)`; `_load` fills
  `sources` and logs the boot line.
- Test: `tests/test_config_sources.py`, sections `# -- provenance` and `# -- secrets`.

**Interfaces:**
- Consumes: Task 2's `Source`, `_Layer`, `_source` and `_load`; Task 1's `_Item` and
  `_sensitive_fields`.
- Produces:
  - `_Loaded.sources: Mapping[str, Source]`, read-only, keyed by every leaf item's path, in item
    order;
  - `_path(loc: tuple[int | str, ...], model: type[BaseModel]) -> str`;
  - the logger `kubed.mcp.config`.

- [ ] **Step 1: Write the failing tests**

Fixtures: `Cred(Config)` with `keys: Secret[dict[str, int]]`, and `@config("vault") Vault` with
`creds: list[Cred] = []`.

```python
# -- provenance

def test_every_source_is_recorded(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("name: kb\ntelemetry:\n  limits:\n    burst: 7\n")
    loaded = load(environ={"CONFIG_FILE": str(f), "TELEMETRY_RATE": "9"}, argv=["--port", "1"])
    assert loaded.sources["port"] == Source("arg", "--port")
    assert loaded.sources["name"] == Source("file", str(f))
    assert loaded.sources["telemetry.limits.burst"] == Source("file", str(f))
    assert loaded.sources["telemetry.limits.rate"] == Source("env", "TELEMETRY_RATE")
    assert loaded.sources["recording.inbox"] == Source("default")


def test_a_blank_leaves_the_lower_source(tmp_path) -> None:
    f = tmp_path / "c.yaml"
    f.write_text("port: 8001\n")
    assert load(environ={"CONFIG_FILE": str(f), "PORT": ""}, argv=["--port", " "]).sources["port"] == Source("file", str(f))


def test_the_record_covers_every_leaf_and_is_read_only() -> None:
    sources = load().sources
    assert list(sources) == [i.path for i in _compose([[Serve, Rec, Tel]]).items if i.leaf]
    assert set(sources.values()) == {Source("default")}
    with pytest.raises(TypeError):
        sources["port"] = Source("code")


def test_values_in_code_are_code() -> None:
    sources = _load([[Serve, Rec]], {"port": 2, "recording": Rec(inbox="/in")}).sources
    assert sources["port"] == Source("code") and sources["recording.hosts"] == Source("code")
    assert sources["name"] == Source("default")


def test_a_model_field_set_from_json_names_its_env_var() -> None:
    sources = load(environ={"TELEMETRY_LIMITS": '{"burst": 3}'}).sources
    assert sources["telemetry.limits.burst"] == Source("env", "TELEMETRY_LIMITS")
    assert sources["telemetry.limits.rate"] == Source("default")


def test_a_source_prints_as_it_appears_in_an_error() -> None:
    assert [str(s) for s in (Source("default"), Source("code"), Source("env", "PORT"),
                             Source("arg", "--port"), Source("file", "/etc/c.yaml"), Source("hook"))] == [
        "default", "code", "env PORT", "arg --port", "file /etc/c.yaml", "hook"]


def test_the_boot_line_lists_only_what_is_not_default(caplog) -> None:
    with caplog.at_level(logging.INFO, logger="kubed.mcp.config"):
        load(environ={"PORT": "9000", "RECORDING_TOKEN": "s3cret"}, argv=["--recording-inbox", "/in"])
        load()
    lines = [r.getMessage() for r in caplog.records if r.name == "kubed.mcp.config"]
    assert lines == [
        'config: port=9000 (env PORT), recording.inbox="/in" (arg --recording-inbox), '
        "recording.token=*** (env RECORDING_TOKEN)",
        "config: all defaults",
    ]


# -- secrets

def test_a_secret_from_env_never_shows(caplog) -> None:
    environ = {"RECORDING_TOKEN": "s3cret"}
    with caplog.at_level(logging.DEBUG):
        loaded = load(environ=environ)
    for text in (caplog.text, repr(loaded.sources), repr(loaded.config), repr(loaded.config.recording),
                 loaded.config.model_dump_json(), loaded.config.recording.model_dump_json()):
        assert "s3cret" not in text
    with pytest.raises(ValueError) as caught:
        load(environ={**environ, "PORT": "x"})
    assert "s3cret" not in str(caught.value)


def test_a_bad_key_of_a_secret_dict_never_prints() -> None:
    with pytest.raises(ValueError) as caught:
        load(environ={"RECORDING_KEYS": '{"s3cretkey": "x"}'})
    message = str(caught.value)
    assert "  recording.keys (env RECORDING_KEYS): " in message and "s3cretkey" not in message


def test_the_path_stops_at_a_secret_in_a_list_of_models() -> None:
    with pytest.raises(ValueError) as caught:
        _load([[Vault]], {"vault": {"creds": [{"keys": {"s3cretkey": "x"}}]}})
    message = str(caught.value)
    assert "  vault.creds[0].keys (code): " in message and "s3cretkey" not in message


def test_a_section_error_with_several_names_below_it_names_the_kind_only() -> None:
    # @config("pair") class Pair(Config): a: int = Field(0, env="PAIR_A"); b: int = Field(0, env="PAIR_B")
    #   with a model_validator(mode="after") that raises ValueError("a and b differ") when a != b
    with pytest.raises(ValueError, match=r"  pair \(env\): .*a and b differ"):
        load(Pair, environ={"PAIR_A": "1", "PAIR_B": "2"})
```

`logging` is imported at the top of the file.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_config_sources.py -v`
Expected: the provenance tests FAIL on `KeyError` from the empty `sources`, the boot line test on
an empty `lines`, and the secret-dict tests on the key in the message.

- [ ] **Step 3: Implement in `kubed/mcp/_config.py`**

As design items 3 and 8 say:
- `_path(loc, model)` with the sensitive stop;
- `sources` as a `MappingProxyType`;
- the boot line, logged once after a load validates. The message is built first and passed as
  one `%s` argument.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `pytest tests/test_config_sources.py tests/test_config.py -v`
Expected: PASS, including #48's path tests (`test_a_list_index_is_written_in_brackets`,
`test_a_dict_key_error_has_no_stray_dot`, `test_an_error_with_no_path_names_the_root_section`).

- [ ] **Step 5: Checks and commit**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add kubed/mcp/_config.py tests/test_config_sources.py
git commit -m "feat(config): record each item's source, log one boot line, and keep secrets out of errors"
```

### Task 4: `QuickMCP(argv=, environ=)`, `mcp.config_sources` and the exports

**Files:**
- Modify: `kubed/mcp/app.py`: `QuickMCP.__init__` (lines 163–172), the class docstring
  (150–161), a new `config_sources` property after `config` (227–230).
- Modify: `kubed/mcp/__init__.py`: import and `__all__` gain `NoDecode` and `Source`, and the
  docstring's eager list names them.
- Modify: `tests/conftest.py`: a new autouse fixture.
- Modify: `tests/test_facade.py`:
  - `OWN["kubed.mcp"]` gains `"NoDecode"` and `"Source"`;
  - the import case becomes `from kubed.mcp import Config, Field, NoDecode, Source, config, config_schema`;
  - `test_the_config_modules_import_only_pydantic_and_the_standard_library` allows `yaml` for
    `kubed.mcp._config` only, through a second parameter with the allowed extra top-level names.
- Test: `tests/test_config_sources.py`, section `# -- a server's sources`.

**Interfaces:**
- Consumes: Task 2's `_load(…, argv=, environ=)` and Task 3's `_Loaded.sources`.
- Produces:
  - `QuickMCP.__init__(self, name: str, *, sections: Iterable[type[BaseModel]] = (), config:
    Mapping[str, Any] | BaseModel | Iterable[BaseModel] | None = None, argv: Sequence[str] | None =
    None, environ: Mapping[str, str] | None = None, header_prefix: str | None = None,
    **fastmcp_options: Any)`;
  - `QuickMCP.config_sources -> Mapping[str, Source]`, a read-only property.

- [ ] **Step 1: Write the failing tests**

```python
def test_a_server_reads_only_the_flags_and_env_it_is_given(monkeypatch) -> None:
    monkeypatch.setenv("PORT", "1")
    mcp = QuickMCP("t", sections=[Serve], argv=["--port", "2"], environ={})
    assert mcp.config.port == 2 and mcp.config_sources["port"] == Source("arg", "--port")
    assert QuickMCP("t", sections=[Serve], environ={"PORT": "3"}).config.port == 3


def test_environ_none_reads_the_process_env(monkeypatch) -> None:
    monkeypatch.setenv("PORT", "4")
    assert QuickMCP("t", sections=[Serve]).config_sources["port"] == Source("env", "PORT")


def test_config_with_argv_or_environ_is_a_type_error_through_the_server() -> None:
    with pytest.raises(TypeError, match="config= reads no flags or env vars"):
        QuickMCP("t", sections=[Serve], config={"port": 1}, argv=["--port", "2"])


def test_a_bad_flag_stops_construction_without_exiting() -> None:
    with pytest.raises(ValueError, match=r"the arguments \(arg --nope\)"):
        QuickMCP("t", sections=[Serve], argv=["--nope"], environ={})


def test_config_sources_is_read_only() -> None:
    mcp = QuickMCP("t", sections=[Serve], environ={})
    with pytest.raises(AttributeError):
        mcp.config_sources = {}
    with pytest.raises(TypeError):
        mcp.config_sources["port"] = Source("code")


def test_the_public_names_are_the_modules_own() -> None:
    import kubed.mcp
    assert kubed.mcp.Source is Source and kubed.mcp.NoDecode is NoDecode
```

The fixture in `tests/conftest.py`, `no_config_from_the_runner`:
- it runs `monkeypatch.delenv` on `CONFIG_FILE` and on every `env` among
  `_compose([]).items`, the built-ins' names, with `raising=False`;
- its docstring says a server built without `environ=` reads these from the process, which a CI
  runner may have set;
- `_compose([])` returns no items today, so #49's built-in names are covered when they land.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `pytest tests/test_config_sources.py tests/test_facade.py -v`
Expected: the new tests FAIL with `TypeError: ... unexpected keyword argument 'argv'`, and the
facade tests FAIL on `__all__` and on the `yaml` import.

- [ ] **Step 3: Implement**

- `QuickMCP.__init__` calls `_load([sections], config, argv=argv, environ=environ)`. Its
  docstring says:
  - that `argv` is the server's flags, `sys.argv[1:]` from its entry point, and `None` reads none;
  - that `environ` is `os.environ` when `None`;
  - that neither goes with `config`.
- `config_sources` returns the loaded `sources`.
- The exports and the conftest fixture.

- [ ] **Step 4: Confirm no test server reads the runner's env**

Run: `grep -rn "env=\|arg=" tests --include=*.py | grep -v "test_config"`
Expected: only the `Field(None, doc='Where', env='RECORDING_INBOX')` string in
`tests/test_facade.py`, which builds no server. So every other server in the suite declares no
name and reads only `CONFIG_FILE`, which the conftest fixture removes.

- [ ] **Step 5: Run the tests to verify they pass**

Run: `pip install -e .[test,tasks] && pytest -v`
Expected: PASS, the whole suite, the child-process tests included.

- [ ] **Step 6: Checks and commit**

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add kubed/mcp/app.py kubed/mcp/__init__.py tests
git commit -m "feat(app): QuickMCP(argv=, environ=) and mcp.config_sources; export Source and NoDecode"
```

### Task 5: The rows, the config page, the README and the changelog

**Files:**
- Modify (wiki, branch `issue-50`):
  - `docs/superpowers/specs/config.md`, `app.md` and `facade.md`;
  - `docs/superpowers/plans/2026-11-25-config-design.md`'s History, and this file's History.
- Modify: `README.md`, `CHANGELOG.md` (`[Unreleased]`), then the `docs` pointer.

**Interfaces:**
- Consumes: Tasks 1–4, built and green. Every row below must be true of the code as built: check
  each against it before writing, and correct the row, not the code, where a detail differs.
- Produces: nothing code reads.

- [ ] **Step 1: The config rows.** In `config.md`, CFG-7 to CFG-10 and CFG-12 to CFG-14 lose
  *(proposed)* and read:

```markdown
**CFG-7.** Each field may declare, beside its type and default:
- `doc`;
- `env`, the env var's full name, prefix included;
- `arg`, the flag's full name, `--` included;
- `sensitive`.

The spelling is `Field(default, *, doc=None, env=None, arg=None, sensitive=False, ...)`, pydantic's
`Field` with these four.

quick-mcp never derives an env name or a flag and never adds a prefix: a name is used exactly as
written, case included. A field with no `env` has no env var, and one with no `arg` has no flag.
`env` and `arg` may sit on any field reached through model fields, a model-typed one included.

A sensitive item is one whose type holds a pydantic secret type (`SecretStr`, `SecretBytes`,
`Secret[T]`), marked or not, and it is read with `get_secret_value()`. `sensitive=True` on any
other type is a `TypeError`.

Registration refuses, naming the field's path:
- with a `TypeError`:
  - a flag that doesn't start with `--`;
  - an env name holding `=`;
  - a name on a field inside a list, a dict, a tuple or a union of models;
  - `env`, `arg` or `sensitive` inside a type annotation;
- with a `ValueError`:
  - one env name or flag declared by two fields, naming both;
  - `CONFIG_FILE` or `--config-file`.

**CFG-8.** The sources, lowest priority to highest, are:
1. the field's default;
2. the config file;
3. env vars;
4. arguments.

Mappings merge at every depth, over the defaults, a model instance given as a default included.
A list, a scalar or a secret replaces the lower value whole. Among env vars, or among arguments, a
name on a nested field beats one on the model field that holds it. An env var or a flag is read
only when a field declares it.

The arguments are the ones the server passes, `QuickMCP(argv=sys.argv[1:])`, and with none passed
none are read. Env vars come from `os.environ`, or from the mapping passed as `environ=`.

A value from an env var or a flag is a string, validated as pydantic's lax mode does. A list, set,
tuple, dict or model field takes JSON, an array or an object. A field annotated with `NoDecode`
gets the raw string for its own validators.

**CFG-9.** The config file is one YAML file for the whole config, keyed as the composed config is.
It's named by `--config-file`, or else by `CONFIG_FILE`. A server with no file named loads from the
other sources alone. A named file that's missing, isn't a file, can't be read, isn't valid YAML
or doesn't hold a mapping stops the load with an error naming the file. The error never quotes
the file. An empty file holds no values.

**CFG-10.** A blank value, `null` or a string that's empty once trimmed, counts as unset in every
source: an env var, a flag, or a file entry at any depth of mappings. It never overrides a lower
source, and is never decoded.
```

```markdown
**CFG-12.** Each item of the loaded config records the source that set it, as `Source(kind, name)`.
An item is a field whose type isn't a model. The kinds are an open set:
- `default`;
- `file`, with its path;
- `env`, with the variable's name;
- `arg`, with the flag;
- `code`, for values given in `config=`;
- `hook` (CMP-6).

A server reads the record as `mcp.config_sources`, a read-only mapping from each item's dotted path
to its `Source`. At load, one info line on the `kubed.mcp.config` logger lists each item that isn't
at its default, with its value and its source, or says `config: all defaults`.

**CFG-13.** A sensitive item's value never appears in a log line, an error, the provenance record
or a dump of the config or of any section. The boot line shows it as `***`. An error on a sensitive
item names the item and its source, and nothing below the item: no value, key or index.

**CFG-14.** A load error names the item's path, its source and what was expected:
`  telemetry.tags (env TELEMETRY_TAGS): must be a JSON object`.
- The source is the highest one holding the path. An unknown key is attributed to the source that
  holds it.
- One load reports every error it finds, those from arguments and env vars included, in one
  `ValueError`.
- An unknown or abbreviated flag, or a positional argument, is one of those errors, and never ends
  the process.
- An error with the config file is reported alone.
- No error quotes a value.
```

- [ ] **Step 2: The config page's two sections.** After the rows of `config.md`, add
  `## Setting the config` and `## Writing a server's config`. They aren't numbered, and they
  state no rule the rows don't.
  - **Setting the config** is for an operator:
    - the file, and how `--config-file` beats `CONFIG_FILE`;
    - each item's env var and flag, found in `config_schema()`'s `env` and `arg`;
    - lists, dicts and sections as JSON;
    - blank means unset;
    - the precedence;
    - what the boot line looks like, with a two-item example.
  - **Writing a server's config** is for a server author:
    - `QuickMCP(name, sections=[…], argv=sys.argv[1:])` in the entry point, or what the server's
      own parser leaves;
    - `--help` and subcommands are the server's;
    - `environ=` in tests, and the rule that every test passes `environ=` or `config=`;
    - `Annotated[list[str], NoDecode]` with a splitting validator;
    - `SecretStr` and `Secret[T]`, with `get_secret_value()`;
    - `mcp.config_sources`.

- [ ] **Step 3: The app and facade rows**
  - **APP-2:** the signature becomes `QuickMCP(name, *, sections=(), config=None, argv=None,
    environ=None, header_prefix=None, **fastmcp_options)`, and the rest stays as it is.
  - **APP-3** gains: "`argv` is the server's flags and `environ` its env vars (CFG-8): with
    `argv=None` no flag is read, and with `environ=None` env vars come from `os.environ`. Passing
    either with `config` is a `TypeError`. `mcp.config_sources` is the record of where each item
    came from (CFG-12)."
  - **FAC-11:** the eager names add `NoDecode` and `Source`. The last sentence says
    `kubed.mcp.telemetry` imports only pydantic and the standard library at module level, and the
    config module only pydantic, PyYAML and the standard library.

- [ ] **Step 4: The history headers**
  - The design's History gains: "CFG-7 to CFG-10 and CFG-12 to CFG-14 are built, in [the config
    sources plan](2026-11-26-config-sources.md). A sensitive item is a pydantic secret type, and
    provenance adds `code`."
  - In this file's History, "Not built yet." becomes "Built in #52."

- [ ] **Step 5: The README.** The example adds `import sys`, and its server line becomes
  `mcp = QuickMCP("grid", sections=[Settings], argv=sys.argv[1:])`. Nothing else changes.

- [ ] **Step 6: The changelog, under `[Unreleased]`.** #48's lines stay. `### Added` gains:

```markdown
- **Config from a file, env vars and flags:** `QuickMCP(argv=sys.argv[1:])` loads one YAML file (`CONFIG_FILE` or `--config-file`) and the env var and flag each `Field(env=..., arg=...)` names; a test passes `environ=`.
- `mcp.config_sources` says which source set each config item, and secrets never show in errors, logs or dumps.
```

  `### Changed` gains:

```markdown
- **BREAKING:** a sensitive config item is a pydantic secret type (`SecretStr`, `SecretBytes`, `Secret[T]`), read with `get_secret_value()`; `Field(sensitive=True)` on any other type is refused.
```

- [ ] **Step 7: Checks and commit**

Leave the wiki edits in `docs/`. The job commits them on the wiki branch `issue-50` and moves the
pointer.

Run: `ruff check . && ruff format --check . && pytest`
Expected: all pass.

```bash
git add README.md CHANGELOG.md docs
git commit -m "docs: CFG-7 to 10 and 12 to 14, the config page's operator and author sections, APP-2/3, FAC-11, the README and the changelog"
```
