# Conformance rules and reports

A conformance rule checks one thing the LSP specification requires of a
server. lspdev watches every message of a session in both directions and
reports a violation when a message breaks its requirement. 3.17 and 3.18 are
separate specifications: a rule declared only for 3.18 never runs in a 3.17
session.

`lspdev rules` prints the current set. There are 37 rules today:

```bash
lspdev rules                # LSP 3.17
lspdev rules --spec 3.18
lspdev rules --spec all
```

## Rule families

| Prefix | Covers |
| --- | --- |
| `LSP-BASE-` | JSON-RPC framing, request/response pairing, cancellation, `$/` requests |
| `LSP-CAP-` | Advertised capabilities, client feature use, position encoding, semantic-token legend, code action commands |
| `LSP-LIFE-` | `initialize`, pre-init requests, `shutdown`, `exit` and its code |
| `LSP-SEM-` | Ranges, diagnostics versions, overlapping or versioned edits, completion, symbols, hover, tokens, folding |
| `LSP-SHAPE-` | metaModel-defined methods, direction, params, results, error data, undeclared members |

Severity follows the RFC 2119 keyword in the cited sentence:

| Keyword | Severity | Fails a run by default |
| --- | --- | --- |
| MUST, MUST NOT | `error` | Yes, exit `20` |
| SHOULD, SHOULD NOT | `warning` | No |
| MAY, informational | `info` | No |

`--fail-on error|warning|info` moves that line. `--strict` treats members the
metaModel does not declare as errors instead of info.

## What a violation records

```text
warning LSP-LIFE-003 #14 server textDocument/hover: textDocument/hover arrived after shutdown but did not fail with InvalidRequest (-32600)
  https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#shutdown
```

| Field | Meaning |
| --- | --- |
| `rule` / `title` | Stable rule ID and its one-line claim |
| `severity` | `error`, `warning`, or `info` |
| `method` | The method involved; for a response, the method it answers |
| `path` | JSON pointer into the message, such as `/result/capabilities/hoverProvider` |
| `uri` | The document the violation is about, when there is one |
| `citation` | The spec section for the version the session ran |
| `requirements` | Requirement IDs for that version, such as `3.17/shutdown/SHOULD-002` |
| `seq` | Position on the connection, counting from 1. `0` means the session as a whole |
| `from` | `client` or `server` |

## Three renderings

Text is the human default. JSON puts the report under `result`:

```json
{"spec":"3.17","rules":["LSP-LIFE-003"],"violations":[{"rule":"LSP-LIFE-003","title":"...","severity":"warning","message":"...","spec":"3.17","section":"shutdown","citation":"https://...#shutdown","method":"textDocument/hover","requirements":["3.17/shutdown/SHOULD-002"],"seq":14,"from":"server"}],"counts":{"error":0,"warning":1,"info":0},"suppressed":0}
```

`check --format sarif` writes SARIF 2.1.0 with one run per matrix cell. Each
run's properties carry `clientProfile` and `spec`, and its
`automationDetails.id` is `lspdev/<client>/<spec>`: code scanning keys a run
by that category, so it accepts a multi-cell log instead of rejecting every
run after the first as a duplicate. Every rule becomes a
`reportingDescriptor` whose `helpUri` is the citation; every violation becomes
a `result` with `level` `error`, `warning`, or `note`. A violation about a
document gets a location pointing at its URI, and `seq`, `from`, `method`, and
`path` go in the result's `properties`.

## Where rules run

`lspdev check` judges every frame of the probe battery. `lspdev test` judges
every frame of every case, so a suite fails with class `20` even when each
assertion passed. `lspdev proxy` judges a live editor session, optionally
recording it. `watch --check` reruns `check` after each good build.

Suite-level controls:

```yaml
conformance:
  fail_on: warning          # error (default), warning, info, or never
  allow: [LSP-SEM-002]      # count these as suppressed
```

Check-level controls are `--fail-on`, `--allow RULE` (repeatable), and
`--strict`. A suppression hides a known violation; it does not fix it. An
agent must never add `--allow` just to turn a run green.

## Coverage

`lspdev coverage` reports which spec requirements have a rule:

```bash
lspdev coverage --spec all --summary
lspdev coverage --write-baseline testdata/coverage.json
lspdev coverage --baseline testdata/coverage.json
```

`--level` filters `must`, `should`, or `may` (repeatable; default `must` and
`should`). With `--baseline`, a requirement the baseline covered that is no
longer covered exits `30`, so coverage cannot quietly regress.
