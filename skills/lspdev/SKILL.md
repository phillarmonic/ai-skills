---
name: lspdev
description: >-
  Verify Language Server Protocol servers with the lspdev CLI: drive a server
  over stdio, TCP, or a listened port; inspect advertised capabilities; send one
  request; print hovers and diagnostics; list and apply code actions; run
  declarative YAML or JSON scenario suites; snapshot and diff the public
  interface; probe every advertised capability against the LSP conformance
  rules; convert recordings, replay, fuzz, benchmark, and watch a rebuilding
  server. Use when a repository ships or tests an LSP server, when a task
  mentions lspdev.toml profiles, scenario markers, `lspdev check --format
  sarif`, phillarmonic/setup-lspdev, or exit classes 2/10/20/30/40/50/60/70.
  Do not use this skill to change lspdev's own source tree or package layout.
metadata:
  version: "1.1.3"
---

# lspdev

Use **lspdev** as a client against **someone else's** language server. One
command is one connection: it starts or dials the server, negotiates, does its
work, and shuts the server down. There is no daemon and no editor integration.

## Establish the client

```bash
lspdev --format json version
```

Install if needed:
`go install github.com/phillarmonic/lspdev/cmd/lspdev@latest` (Go 1.27). What
this skill documents is lspdev 0.2.1 or later, so pin `@v0.2.1` when a
pipeline needs a fixed version. Release archives, checksums, and build
identity: <https://phillarmonic.github.io/lspdev/reference/installation/>

`version` reports `version`, `commit`, `build_time`, `build_time_policy`,
`goos`, `goarch`, and `snapshot_schema`. `build_time_policy` is
`source_date_epoch` when packing was handed a reproducible epoch,
`git_commit` for a release archive, `vcs_time` for `go install` of a module
version, and `unknown` for an unstamped local build.

## CI: install the released binary

In GitHub Actions, [`phillarmonic/setup-lspdev`](https://github.com/phillarmonic/setup-lspdev)
installs the published archive, verifies it against `SHA256SUMS`, caches it, and
adds it to `PATH`. The action tag and the CLI version are separate.

```yaml
- uses: phillarmonic/setup-lspdev@v1
  with:
    version: 'v0.2.1'   # default: latest; also accepts v0 or v0.2
- run: lspdev version
```

Outputs are `version` (binary string, no `v` prefix), `path`, and `cache-hit`.
`go install` above remains the local path; the action is for CI. A job that also
builds the server under test still needs `actions/setup-go` for that build.

## Choose the server

Give the server's argv after `--`, or name a profile from `lspdev.toml`:

```bash
lspdev inspect -- gopls serve
lspdev inspect -- ./bin/lab-server --stdio
lspdev inspect --profile gopls
lspdev inspect --tcp 127.0.0.1:9257
lspdev inspect --listen -- ./bin/server --port {port}
```

`--command` is not a flag here: everything after `--` is an argv array, never
`sh -c`. Giving both an argv and `--profile` is a usage error (exit `2`).
`--listen` replaces `{port}` in the argv with a free port for servers that
connect back.

Server flags accepted by every server command: `--config PATH`,
`--profile NAME`, `--spec 3.17|3.18`, `--client NAME`, `--root DIR`,
`--tcp HOST:PORT`, `--listen`, `--settings JSON`, `--timeout DURATION`.

Client profiles: `minimal`, `maximal`, `vscode` (default), `neovim`, `zed`,
`lsp4ij`, `helix`.

`lspdev.toml` (or `.lspdev.toml`) is found in the current directory or the
nearest parent; `--config` names a file instead. `--profile` picks a table,
falling back to `default_profile`, or the only profile.

```toml
version = 1
default_profile = "lab"

[profiles.lab]
command = ["./bin/lab-server", "--stdio"]   # argv array, never a shell string
cwd = "."
root = "testdata/project"
client_profile = "neovim"
spec = "3.18"
timeout = "45s"

[profiles.lab.env]
LAB_LOG = "debug"

[profiles.remote]
transport = "tcp"
address = "127.0.0.1:9257"
```

Relative `cwd`, `root`, `settings_file`, and `init_options_file` resolve
against the config file's directory. Copyable profiles live in
[assets/lspdev.toml](assets/lspdev.toml), including working `drun`
(`xdrun cmd:lsp`) and POG (`pog --lsp`) tables next to a stdio and a TCP
example. Marker delimiters belong to the suite, not the profile, so a drun or
POG suite still sets `markers: {open: "<<", close: ">>"}`.

## Read an answer

Human output is the default; `--format json` (or `-o json`) prints exactly one
deterministic envelope per command on stdout. Diagnostics and logs go to
stderr, so pipe stdout and never scrape stderr.

In a `test` report the suite header names the matrix (cases × cells = runs).
Cases that errored identically, as every case does under a server that never
started, print once followed by `... and N more cases with the same error`;
the JSON result still carries every case.

```json
{"ok":false,"command":"check","error":"3 conformance violation(s) at error or above","class":"protocol","exit_code":20,"result":{...}}
```

`ok`, `command`, `error`, `class`, and `exit_code` match
[mcpdev](https://github.com/phillarmonic/mcpdev), so an agent that already
drives mcpdev reads this without new instructions.

## The loop

Start with the cheap, zero-authoring commands, then add a suite:

```bash
lspdev --format json inspect -- ./bin/lab-server
lspdev --format json hover testdata/project/main.lab#x_use -- ./bin/lab-server
lspdev --format json diagnostics testdata/project/main.lab -- ./bin/lab-server
lspdev --format json check --workspace testdata/project -- ./bin/lab-server
lspdev --format json test suites/ -- ./bin/lab-server
```

`inspect` prints the capabilities the server advertises. `hover` takes
`FILE:LINE:COL` (1-based line and column) or `FILE#MARKER`, where the marker is
`{|name}` in the file. `diagnostics` opens each `FILE` and waits for pushed
diagnostics; `--pull` asks with `textDocument/diagnostic` instead.

`request METHOD` sends one LSP request, filling `textDocument` and the
position or range from `--at`:

```bash
lspdev request textDocument/hover --at main.lab#x_use --params '{}' -- ./bin/server
lspdev request textDocument/completion --open main.lab --at main.lab:2:4 -- ./bin/server
```

`actions LOCATION` lists code actions at a position or range and applies one:

```bash
lspdev actions main.lab#undef --kind quickfix -- ./bin/server
lspdev actions main.lab#undef --apply 1 --diff -- ./bin/server
```

`--apply` takes a 1-based index or an exact title. `--diff` prints a unified
diff of what the applied edit changed. `--quiet` waits for diagnostics to
settle first (default `250ms`).

## Declarative scenarios

```bash
lspdev test suites/ -- ./bin/server
lspdev --format json test suites/lab.yaml --client all --spec all -- ./bin/server
lspdev test suites/ --junit tmp/junit.xml -- ./bin/server
```

A suite is YAML or JSON with `schema_version: 1`. It names one target
(`command`, `tcp`, or `profile`), an inline or on-disk workspace, cases, and
steps. Each case gets a fresh server session. Markers name positions and
ranges without counting columns:

```yaml
schema_version: 1
name: lab basics
target:
  command: [./bin/lab-server]
workspace:
  files:
    main.lab: |
      let {|x_def}x = 1
      let y = {|x_use}x + {[undef}z{undef]}
cases:
  - name: hover shows the definition
    steps:
      - hover: {doc: main.lab, at: x_use}
        assert:
          - text: {contains: "let x = 1"}
  - name: z is undefined
    steps:
      - diagnostics: {doc: main.lab}
        assert:
          - diagnostics:
              exact: true
              items:
                - {range: undef, severity: error, code: undefined}
```

A server after `--`, or `--profile` / `--tcp`, replaces the file target. An
invalid suite never connects: every problem is reported at a JSON pointer and
exits `2`. `--run` filters cases by name regex; `--update` writes missing or
changed golden files instead of failing. A directory load skips a file that is
a snapshot rather than a suite (it has `capabilities` and no `cases`), so a
baseline may sit beside the suites; naming that file reports what it is.

Write suites as in [references/scenarios.md](references/scenarios.md).
Copyable start points: [assets/suites/smoke.yaml](assets/suites/smoke.yaml),
[assets/suites/hover.yaml](assets/suites/hover.yaml),
[assets/suites/diagnostics.yaml](assets/suites/diagnostics.yaml), and
[assets/suites/autofix.yaml](assets/suites/autofix.yaml). Each carries the
published schema line so an editor validates it as it is typed:

```yaml
# yaml-language-server: $schema=https://phillarmonic.github.io/lspdev/schemas/suite.v1.json
```

## Lock the public interface

```bash
lspdev snapshot --out testdata/baseline.json -- ./bin/server
lspdev diff testdata/baseline.json -- ./bin/server
lspdev diff testdata/before.json testdata/after.json
```

`diff` exits `40` when the interface changed at or above `--fail-on` (default
`additive`; other values `metadata` and `breaking`). `--ignore` takes a JSON
pointer such as `/capabilities/experimental`, and `--server-version` also
compares `serverInfo.version`, which is ignored by default. A snapshot the
server did not settle is incomplete and exits `60`; it never silently replaces
a baseline.

## The rest of the CLI

| Command | What it does |
| --- | --- |
| `proxy` | Sit between an editor and a server, judge traffic, and write a recording |
| `record convert` | Turn a recording into a scenario suite and its workspace |
| `replay` | Send a recording's client messages again and report changed answers |
| `fuzz` | Drive random sessions and shrink a failure to a reproducer suite |
| `bench` | Measure startup, latency, and memory against budgets and a baseline |
| `watch` | Rebuild a server on change and rerun suites or `check` after a good build |
| `rules` | List conformance rules for 3.17, 3.18, or all |
| `coverage` | Report which spec requirements a rule covers |

```bash
lspdev proxy --record session.lspdev --spec 3.18 -- ./bin/server
lspdev record convert session.lspdev --out suites/recorded --client vscode
lspdev replay session.lspdev --ignore '$.items[*].sortText' -- ./bin/server
lspdev fuzz --duration 30s --ops 200 --out fuzz.yaml -- ./bin/server
lspdev bench --budget startup=2s --budget peak_rss=1GiB -- ./bin/server
lspdev watch --build "go build -o {out} ./cmd/server" --artifact ./bin/server --check testdata/project -- ./bin/server
```

`record convert` requires `--out`. `replay` exits `20` when a recorded answer
changed. `fuzz` writes a scenario suite that reproduces the smallest failure.
`bench` exits `50` when a budget is exceeded or a run regresses against its
baseline; `--save-baseline` records one and `--baseline` compares with it.
`watch` splits the build command on spaces (no shell), writes to `{out}`, and
promotes onto `--artifact` only after a successful build.

## Conformance

`check` opens the workspace, probes only what the server's capabilities
advertise, applies offered code actions to a sandbox copy, and judges every
frame in both directions. You author nothing.

```bash
lspdev check --workspace . -- ./bin/server
lspdev check --workspace testdata --include '*.lab' --client all --spec all -- ./bin/server
lspdev check --format sarif -- ./bin/server > lsp.sarif
```

`--fail-on error|warning|info` sets the lowest severity that fails (default
`error`). `--allow RULE` suppresses a known rule, and an agent must never add
it just to make a run green. `--no-commands` skips
`workspace/executeCommand`, because commands run on the real server and may
write files. `--max-files` defaults to 50 and `--identifiers` to 3.

SARIF 2.1.0 output is accepted by GitHub code scanning; see
[assets/workflows/check.yml](assets/workflows/check.yml). A check over a
matrix writes one run per cell and gives each a category
(`automationDetails.id`, `lspdev/<client>/<spec>`), so code scanning accepts
the whole log instead of refusing every run after the first as a duplicate.
The copyable gate skips drafts and ignores only repository metadata, because
the workspace is the input the server is judged on. Rule families, severity
mapping, and the violation record are in
[references/conformance.md](references/conformance.md).

## Exit codes (script these)

| Code | Class | Meaning |
| --- | --- | --- |
| `0` | `ok` | Finished, nothing to report |
| `2` | `usage` | Bad flags, bad arguments, or an invalid config or suite |
| `10` | `connection` | The server could not be spawned, reached, or connected in time |
| `20` | `protocol` | Base protocol broken, or a conformance violation at `--fail-on` |
| `30` | `assertion` | A scenario expectation or fuzz invariant failed |
| `40` | `interface_change` | `diff` found a public-interface change |
| `50` | `budget` | A bench budget was exceeded or a run regressed |
| `60` | `incomplete` | Indeterminate: a timeout, or a snapshot that never settled |
| `70` | `internal` | A bug in lspdev |

A command that is missing its target, or names an unknown command or flag, prints
one `lspdev: <message>` line on stderr, nothing on stdout, and exits `2`.
`lspdev --help` prints usage and the command list on stdout and exits `0`, and
so does `--help` on a server command. `version` takes no arguments.

Exit `60` is the one agents get wrong: it means lspdev could not decide, so
rerun with a longer `--timeout` before changing code. Exit `20` names the rule
ID and JSON pointer in `result`; fix the server, not the rule.

Platform and framing causes are in
[references/troubleshooting.md](references/troubleshooting.md).

## Safety

- Server argv after `--` is never a shell line.
- A profile's `command` is an argv array; `command = "go run ."` is invalid.
- Secrets come from the environment (`from_env`), never from a suite literal.
- `check --no-commands` keeps `workspace/executeCommand` off a workspace you
  care about; applied edits stay in a sandbox.
- `--allow` is a human decision. Do not let an agent allow a rule away.
