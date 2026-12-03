# Common failures and platform notes

Branch on the exit number, not on stderr text.

| Exit | Usual cause | Look at first |
| --- | --- | --- |
| `2` | Bad flag, conflicting target, unparsable `lspdev.toml`, or an invalid suite | The stderr line names the flag, file, line, or JSON pointer |
| `10` | Server not spawned, TCP dial failed, connect timed out | The argv, `PATH`, the server's stderr, and the port |
| `20` | Broken framing or lifecycle, or a conformance error | The rule ID, `seq`, `path`, then a recording |
| `30` | Scenario expectation or fuzz invariant failed | Expected vs actual in the report |
| `40` | `diff` saw an interface change | The diff, then decide whether it was intended |
| `50` | Bench budget or baseline regression | The bench report and its baseline |
| `60` | Indeterminate: request timed out, or snapshot never settled | Timeouts and whether the server finished indexing |
| `70` | lspdev bug | Report the command and its output |

## The server does not start (10)

- Everything after `--` is argv, not a shell line. `-- ./bin/server --stdio`
  is right; `-- "./bin/server --stdio"` is one odd binary name.
- A profile's `command` must be an array. `command = "go run ."` is a config
  error (exit `2`), not a spawn.
- `--tcp HOST:PORT` expects a server already listening. `--listen` starts the
  server with `{port}` replaced in its argv, for servers that dial back.
- A server that prints a banner or compile text on **stdout** breaks framing:
  the first protocol byte must be `{` or `[`. Move logs to stderr. The result
  is a protocol failure, not a connection failure.
- A `go run` server can spend the handshake window compiling. Raise
  `--timeout` or build a binary once and point at it.
- A relative argv entry resolves against the server's working directory, and
  the error names it: `process start: fork/exec ./bin/x: no such file or
  directory (working directory /abs/dir)`. A suite's target starts in the
  suite's directory unless `target.cwd` says otherwise.

## The run is indeterminate (60)

`--timeout` bounds the whole command, handshake and shutdown included. A server
that indexes on `initialize` can miss the default `30s`; raise it per command
or per profile and point the workspace at a small fixture rather than a whole
repository. A snapshot that never settles is also `60`, and it does not
replace an existing baseline.

Exit `60` means lspdev could not decide. Rerun with a longer timeout before
changing server code.

## A check or suite fails with 20

Read the rule ID and the JSON pointer in `result`, then the citation. Families
and the violation record are in [conformance.md](conformance.md).

Common server-side causes:

- A method is advertised but answers `MethodNotFound` (`LSP-CAP-001`).
- The server requests a client feature the profile never offered
  (`LSP-CAP-002`), such as `workspace/applyEdit` or dynamic registration.
- The hover is Markdown while the client did not offer Markdown
  (`LSP-CAP-005`); gopls does this against `--client minimal`.
- A response carries both `result` and `error`, or answers an unknown request
  (`LSP-BASE-003`, `LSP-BASE-004`, `LSP-BASE-005`).
- A range names a position past the end of the line, or a diagnostic names a
  document version the client never sent (`LSP-SEM-001`, `LSP-SEM-003`).

Do not add `--allow` to silence a rule unless a person decided it is accepted.

## A suite fails with 30

The loader checks shape before connecting; a bad suite is `2`. A runtime `30`
means the server answered something else:

- The marker or anchor resolves to a different position than you think. Open
  the file and count UTF-16 code units, or use `{line, character}` explicitly.
- A diagnostic item matches nothing because `code` is compared as text and a
  severity spelled differently. Use `severity: error`, not `Error`.
- A `change` step's markers replaced the earlier ones. Later steps must use the
  new markers.
- A golden file differs. Review the diff; `--update` rewrites under review, it
  is not a fix.
- A `range` assertion over a `{|name}` position marker compares a zero-width
  range. When the server returns a span, the failure names the marker as a
  position; write `{[name} ... {name]}` for the token instead.

## Stopping the server

Each phase waits a grace period (two seconds by default): close stdin, then
interrupt, then kill. On Linux and macOS the server runs in its own process
group, so helpers go with it. On Windows lspdev skips the interrupt phase and
terminates a kill-on-close job object. Ctrl-C starts the same sequence.

A server that moves helpers into a new session or process group escapes that.
Kill the leftover server yourself; lspdev is not a daemon and has nothing to
stop later.

## File URIs and line endings

Paths become `file://` URIs the same way on every platform. `C:\src\main.go`
becomes `file:///C:/src/main.go`; the drive letter is compared
case-insensitively and `%3A` is decoded, while the rest of the path is exact.
`\\server\share\x.go` becomes `file://server/share/x.go`, and a remote-host URI
is rejected on Linux and macOS. Spaces and non-ASCII names are percent-encoded
as UTF-8.

Positions are UTF-16 code units within a line by default. `\r\n` ends one line,
not two, and lspdev handles LF, CRLF, and a lone CR. Git can still rewrite
fixture bytes: when a suite passes on Linux and fails at the end of a line on
Windows, pin the fixture with a `.gitattributes` entry (`-text` for CRLF
fixtures) and check `core.autocrlf`.

## Watch, proxy, and replay

- `watch` splits `--build` on spaces and runs it without a shell. `{out}` is
  where the build writes; `--artifact` is the binary the server command runs,
  and it is replaced only after a successful build. A failed build keeps the
  last good binary and process.
- `proxy` sits between an editor and a server. `--record FILE` writes the
  session, `--redact` masks document text while keeping positions valid, and
  `--report FILE` writes violations as JSON lines. Without `--report` they go
  to stderr.
- `record convert FILE --out DIR` needs `--out` and writes the suite plus its
  workspace. `replay FILE` re-sends the recorded client messages and exits `20`
  when an answer changed; `--ignore` takes a JSON path such as
  `$.items[*].sortText` for values that legitimately move.
- `fuzz` prints its seed. Reproduce a failure by rerunning with that `--seed`
  and the written `--out` suite instead of guessing.

## Running the platform tests

`xdrun matrix` runs the process, transport, URI, and CLI tests on the current
system. CI runs it on Linux, macOS, and Windows before the full `xdrun ci`
gate.
