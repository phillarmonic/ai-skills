# Scenario suites for `lspdev test`

YAML or JSON, one file. `schema_version` must be `1`, `name` is required, and
an unknown key is an error with the nearest known key suggested. There are no
loops, branches, includes, or shell steps. lspdev reads the whole document
before it starts anything. A directory of suites may keep a snapshot beside
them: lspdev skips a file with `capabilities` and no `cases`, and naming
that file reports what it is.

The published JSON Schema is
<https://phillarmonic.github.io/lspdev/schemas/suite.v1.json>. Start a suite
with the schema line so an editor validates it as it is typed:

```yaml
# yaml-language-server: $schema=https://phillarmonic.github.io/lspdev/schemas/suite.v1.json
```

## Top-level keys

| Key | Type | Meaning |
| --- | --- | --- |
| `schema_version` | integer | Required, always `1` |
| `name` | string | Required, names the suite in reports |
| `description` | string | Free text |
| `target` | object | Required: `command` (argv array), `tcp`, or `profile` |
| `spec` | version or list | LSP versions to run, default `3.17`; `all` expands |
| `client_profiles` | list | Client profiles to run as, default `vscode`; `all` expands |
| `workspace` | object | `dir`, `files`, or both; inline files layer over the directory |
| `markers` | object | `open` and `close`, or neither |
| `settings` | object | Answers to `workspace/configuration` |
| `init_options` | any | Sent as `initializationOptions` |
| `variables` | map | Literal strings, used as `${name}` |
| `secrets` | map | `{from_env: NAME}`, used as `${secrets.name}` |
| `defaults` | object | `timeout` per case, `settle` for pushed diagnostics |
| `conformance` | object | `fail_on` and `allow` for the conformance rules |
| `budgets` | map | For `lspdev bench`; `test` ignores them |
| `cases` | list | Required, at least one |

`target.cwd` and `target.env` apply to `command` only. The server starts
in the suite file's directory, so a relative path in `command` is relative to
the suite and a relative `cwd` resolves against the same place. `cwd` takes
`${...}` references, so `cwd: ${root_path}` starts the server in the
case's own workspace copy. A profile carries its own transport and settings.

## Matrices

```yaml
spec: [3.17, "3.18"]
client_profiles: [minimal, vscode, neovim]
```

Every case runs once per pair. `--client` and `--spec` on the CLI replace the
suite's matrix. A bare YAML `3.17` is read as the version, so quoting is
optional.

## Markers and positions

lspdev strips markers before the server sees the text, so the server never
knows they were there.

| Marker | Names |
| --- | --- |
| `{|name}` | A position |
| `{[name}` ... `{name]}` | A range |

If the language uses braces, set both delimiters:

```yaml
markers:
  open: "<<"
  close: ">>"
```

A position (`at`) takes a marker, a zero-based `{line, character}` pair (UTF-16
code units by default, or `encoding: utf-8`), or a text anchor
`{find: "x +", occurrence: 2, offset: 1}`. A range takes a marker, a
`{start, end}` pair, or a `find` anchor. A position marker used where a
range is expected is an empty range there, which is what a code action at the
cursor wants; a `range` assertion compares that empty range, and on a
mismatch it says the marker is a position. lspdev rejects a position past
the end of a line or inside a character instead of clamping it. A marker
problem is reported at load time, including a marker a `change` step removed.

## Cases and steps

```yaml
cases:
  - name: hover shows the definition
    timeout: 30s
    steps:
      - id: hover_x
        hover: {doc: main.lab, at: x_use}
        capture:
          - {name: hover_text, path: $.contents.value}
        assert:
          - text: {contains: "let x = 1"}
```

Each case opens its own session, runs its steps in order, then shuts down. A
step that fails stops the remaining steps in that case; other cases continue.
`skip: reason` reports a case as skipped instead of failing.

| Operation | Sends | Fields |
| --- | --- | --- |
| `open` | `didOpen` | `doc`, `language_id` |
| `change` | `didChange` | `doc`, `text` or `edits` (`range`, `text`) |
| `save`, `close` | `didSave`, `didClose` | `doc` |
| `hover`, `signature_help`, `definition`, `declaration`, `type_definition`, `implementation`, `document_highlight`, `prepare_rename` | the matching request | `doc`, `at` |
| `completion` | `textDocument/completion` | `doc`, `at`, `trigger_character`, `resolve` |
| `references` | `textDocument/references` | `doc`, `at`, `include_declaration` |
| `rename` | `textDocument/rename` | `doc`, `at`, `new_name`, `apply` |
| `document_symbol`, `folding_range`, `semantic_tokens`, `document_link`, `code_lens` | the matching request | `doc` |
| `inlay_hint` | `textDocument/inlayHint` | `doc`, `range` |
| `formatting` | `textDocument/formatting` or `rangeFormatting` | `doc`, `range`, `options` |
| `code_action` | `textDocument/codeAction` | `doc`, `range`, `only`, `select`, `resolve`, `apply` |
| `workspace_symbol` | `workspace/symbol` | `query` |
| `execute_command` | `workspace/executeCommand` | `command`, `arguments` |
| `diagnostics` | pushed or pulled diagnostics | `doc`, `mode` (`push`/`pull`), `settle` |
| `request`, `notify` | any method | `method`, `params` |

A request on a document that is not open yet opens it first, so `open` is only
needed to set a `language_id`. `code_action` sends the diagnostics that overlap
the range; `select` picks one by `title`, `kind`, `code`, and `preferred`;
`resolve` and `apply` need `select`. An applied edit and the command it carries
land in the workspace copy, and `files` / `after` assert on the result.

`request` and `notify` cannot send `initialize`, `initialized`, `shutdown`, or
`exit`; the runner sends those around every case.

## Expected errors

```yaml
- request: {method: lab/unknown}
  expect_error: {code: -32601, message: "not found"}
```

The step passes only when the server answers with a JSON-RPC error. `code`
must be equal and `message` is a substring.

## Captures and interpolation

`capture` binds a JSON path in the step's result to a name that later steps of
the same case use as `${name}`. A capture cannot reuse a variable, secret,
built-in, or earlier capture name, and a step cannot assert on its own
captures.

Strings in the target (argv, `cwd`, `env`, `tcp`), `settings`,
`init_options`, raw params, command arguments, and assertion values accept
`${greeting}`, `${secrets.token}`, `${root_uri}`, and `${root_path}`. Write
`$${` for a literal `${`. Variables are literal and cannot refer to
another variable or secret. A secret is read from the environment when the
suite runs and is redacted from reports.

`variables` is the only place to put a literal. Never put a token there; use
`secrets` with `from_env`.

## Assertions

Every assertion holds exactly one matcher. A generic matcher reads `path`,
which is a sibling of the matcher, not a member inside it:
`{path: "$.items[*].label", count: 2}`, never
`{count: {path: "$", value: 2}}`. A path starts with `$` (the whole
result) and supports `.name`, `['name']`, `[0]`, `.*`, and `[*]`. A path
that does not exist at run time fails; it is never a pass.

| Matcher | Passes when the value |
| --- | --- |
| `equals` | is the same JSON value, including `null` |
| `subset` | contains this object or array |
| `contains` | is a string containing this text, or an array holding this element |
| `matches` | is a string matching a Go RE2 regular expression |
| `exists` | is present (`true`) or absent (`false`) |
| `count` | is an array or object of this size, or a wildcard matched this many |
| `golden` | equals the JSON in this file, relative to the suite |
| `schema` | validates against an inline or file JSON Schema |
| `range` | is a range equal to this marker or anchor; `path` defaults to `$.range` |

`equals` and `golden` take `ignore`, a list of JSON paths removed from both
sides, for fields that change between builds.

Two matchers read the step, not the result:

| Matcher | Passes when |
| --- | --- |
| `latency` | the step finished within this duration, such as `200ms` |
| `no_violations` | the step's messages broke no conformance rule (`true`) |

The LSP-aware matchers read the result as the LSP type the operation returns,
so they work whatever optional shape the server chose:

| Matcher | Reads |
| --- | --- |
| `text` | hover text or the active signature, normalized to LF and trimmed |
| `diagnostics` | a diagnostic list, publish params, or pull report |
| `locations` | `null`, a Location, or a list of Locations or LocationLinks |
| `labels` | completions, symbols, code actions, commands, and lenses |
| `symbols` | document symbols as a tree |
| `files` | edited documents against golden files, byte for byte |
| `after` | the whole workspace against a golden directory |

A diagnostic item matches on every field it sets: `range` (exact), `at` (any
range covering the position), `severity`, `code` (as text), `source`,
`message` (substring), `message_matches` (regex), `tags`, and `related`.
`exact: true` fails on any diagnostic no item claimed, and
`diagnostics: {exact: true}` with no items asserts there are none.

## Golden files and reports

`golden` stores one value as sorted, two-space-indented JSON with a trailing
newline. `text`, `files`, and `after` use the same rules. `--update` writes a
missing or different file and passes, reporting `created` or `updated`; a file
that already matches is never rewritten. Review golden changes, because they
are the behaviour change.

Exit classes for a run:

| Outcome | Exit |
| --- | --- |
| Every required assertion passed | `0` |
| An assertion failed | `30` |
| An invalid suite or flag | `2` (no connection) |
| The server could not be started or reached | `10` |
| A conformance violation at `conformance.fail_on` | `20` |
| Indeterminate: timeout or an unevaluable result | `60` |
| Internal cleanup failure | `70` |

`--junit PATH` writes a JUnit XML report; `--format json` prints the full
report as one envelope.

## Copyable templates

- [../assets/suites/smoke.yaml](../assets/suites/smoke.yaml) — markers, a
  hover, an exact diagnostics list, navigation, and completion.
- [../assets/suites/hover.yaml](../assets/suites/hover.yaml) — the `text` and
  `range` matchers, a latency budget, and a null result.
- [../assets/suites/diagnostics.yaml](../assets/suites/diagnostics.yaml) — push
  and pull modes, an exact list, and a `change` that clears it.
- [../assets/suites/autofix.yaml](../assets/suites/autofix.yaml) —
  `code_action` with `select` and `apply`, asserted with `files`.
- [../assets/lspdev.toml](../assets/lspdev.toml) — stdio, TCP, drun, POG, and
  budget profiles.
- [../assets/workflows/check.yml](../assets/workflows/check.yml) — the CI gate.
