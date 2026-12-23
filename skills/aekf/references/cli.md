# AEKF CLI reference

Module path `github.com/phillarmonic/aekf`; CLI binary `cmd/aekf`, MCP server
`cmd/aekf-mcp`. Build with `go build -o bin/aekf ./cmd/aekf` or
`go install github.com/phillarmonic/aekf/cmd/aekf@latest`. Requires Go 1.27 or
newer. Exit codes: `0` ok, `1` lint errors or failure, `2` usage error. No file
means stdin (`-` is also stdin) for `lint` and `tokens`; other commands take a
single optional file.

## Commands at a glance

| Command | What it does |
| --- | --- |
| `aekf lint` | Validate documents and report issues |
| `aekf tokens` (alias `stats`) | Token usage by record type |
| `aekf parse` | Emit parsed records as JSON |
| `aekf risks` | Extract the risk register |
| `aekf subjects` | Per-subject record counts |
| `aekf hints` | Suggest `loc:`, `sym:`, and root promotions |
| `aekf stale` | Compute freshness from Git pins, fingerprints, and deadlines |
| `aekf journal new` | Create an empty per-agent journal |
| `aekf merge` | Merge journals into a new document |
| `aekf export okf` | Write an OKF v0.3 bundle from live knowledge |
| `aekf import okf` | Write a new AEKF journal from an OKF bundle |
| `aekf verify` | Append an independent verification |
| `aekf index build` | Rebuild the derived SQLite catalog |
| `aekf query` | Structural query with optional semantic ranking |
| `aekf render` | Emit a lean context pack |
| `aekf embed` | Populate catalog embeddings |

## Inspection

### `lint`

Validate one or more files. `-json` emits per-file issue lists. `-with FILE`
(repeatable) adds that file's record ids to the resolvable set so a journal's
cross-agent cites resolve without merging.

```sh
aekf lint examples/caphsule.aekf
aekf lint -json path/to/log.aekf
aekf lint -with examples/memory-loop-g1.aekf examples/memory-loop-g2.aekf
```

Text output is `file:line: severity [code] message`, then a counts line. Errors
fail the process; warnings and info do not.

### `tokens` / `stats`

Token usage by record type. `-enc NAME` selects a tiktoken encoding (default
`cl100k_base`); `-top N` lists the heaviest records (id, line, tokens). Reports
bytes, total tokens, directive/record counts, tokens per record, tokens per
byte, and a per-type table. If the tokenizer cannot load, it falls back to
bytes/4 and prints a warning.

```sh
aekf tokens -top 10 examples/drun.aekf
```

### `parse`, `risks`, `subjects`, `hints`

```sh
aekf parse examples/caphsule.aekf
aekf risks [-json] examples/drun.aekf
aekf subjects [-json] examples/memory-loop.aekf
aekf hints [-min N] [-json] examples/drun.aekf
```

- `parse` emits the parsed `Document` as indented JSON; terse actions and
  inherited locations are expanded in `records`, `raw` holds the source line.
- `risks` prints `H` risks (`sev`, confidence, status, topic), `N` follow-ups
  (`prio`), and open `Q`; sorted by severity/priority then line.
- `subjects` counts per declared `@subject`, unattributed records, and
  undeclared `subject=` tags.
- `hints` suggests promotions (default minimum citation count 3): `loc` paths
  to `X`, `sym` symbols to `X` with `canonical_key`, and shared `loc:` prefixes
  worth `@def|root`. Inherited bare fragments are not counted.

## Freshness

### `stale`

Compute freshness for a document without rewriting it. Inside `-C checkout`
both Git and fingerprint detectors run (union); outside a checkout only
fingerprints apply. `-C dir` sets the subject working tree (default: input
file's directory). `-rev REV` sets the Git compare revision (default `HEAD`).
`-json` emits changed paths, per-record labels (`direct`, `propagated`,
`reverified`), causes (`git`, `fingerprint`, `both`, `expired`), expired ids,
and stale claim/summary ids. `-pin-only` reproduces pure Git-pin semantics
inside a Git work tree, skipping fingerprints.

```sh
aekf stale -C /path/to/checkout examples/caphsule.aekf
aekf stale -json -C /path/to/checkout -rev HEAD path/to/log.aekf
aekf stale -pin-only -C /path/to/checkout examples/caphsule.aekf
```

The human report lists changed paths, stale records with `via` dependencies,
affected claims (`C`), fresh claims (`C`), affected summaries (`S`), and the
active mode (`git+fingerprint`, `git pin only`, or `fingerprint only`). Each
cause names the changed path and reason, such as `session.go hash mismatch`.
If the pinned revision is absent from the checkout, the command exits 1 with no
labels; fetch history or use a fingerprint-only copy outside Git.

## Journals and merge

### `journal new`

Create an empty per-agent journal with `@aekf`, `@journal`, and
`@def|agent`. Fails if the path already exists. `-label` defaults to the agent
id.

```sh
aekf journal new memory/g1.aekf -agent g1 -label researcher
```

### `merge`

Read one or more journals (or previous merge files) and write a **new**
document. `-o` is required. Default output is a compacted merged snapshot;
`-full` keeps every input record without `@snapshot`.

```sh
aekf merge g1.aekf g2.aekf -at 20260715T110000Z -o snapshot.aekf
aekf merge -full -at 20260715T110000Z -o merged.aekf g1.aekf g2.aekf
aekf merge -keep Q,X -explain -at 20260715T110000Z -o snapshot.aekf g1.aekf g2.aekf
```

Flags: `-at` sets `@merge`/`@snapshot` `created_at` (default now, basic UTC);
`-source ID` sets snapshot `source_id`; `-keep Q,X` retains types even when
unreferenced; `-explain` lists each dropped and kept id with a reason; `-json`
writes the retention report as JSON to stdout after the file is written.
Fingerprint headers collapse to one `@fingerprints` line per subject unless
`-no-batch`; unreferenced fingerprint entries are dropped unless
`-keep-fingerprints`. Compaction prints a retention summary to stderr.

### `verify`

Append an independent verification to a journal for one whole `O`, `H`, `C`, or
`D` record. Earlier lines stay byte-for-byte unchanged. `-as VALUE` is the actor
declaration value; `human:NAME`, `team:NAME`, and `process:NAME` classify the
actor, anything else is an agent. The command reuses an existing `@def|agent`
with the same value or appends one, then appends a namespaced `R` record of
type `verifies` with `at=STAMP`. `-at STAMP` sets the time (default now, UTC).
A bare target id resolves in the journal's own namespace; a missing or
non-factual target and an empty reserved identity are refused before writing.
A self-check is appended as history, warns, and gives no trust tier.

```sh
aekf verify memory/g1.aekf g1.c1 -as human:maya
aekf verify memory/g1.aekf g1.c1 -as human:maya -at 20261222T110000Z
```

Trust tiers are advisory and computed at read time. Never write a `human:`
verification on a person's behalf.

## OKF exchange

### `export okf`

Write a deterministic OKF v0.3 bundle from an AEKF document to a new path. An
existing file or directory at `-o` is refused and left untouched. Records are
sorted; same input, clock, and checkout produce byte-identical files. Stale,
disputed, rejected, and superseded observations/claims are omitted by default
and named in the skipped report; `-include-skipped` exports them instead.
`-C dir`, `-rev REV`, and `-pin-only` configure freshness like `aekf stale`.
`-title`, `-description`, and `-license` set root bundle metadata.

```sh
aekf export okf -o out/aekf-okf examples/memory-loop.aekf
aekf export okf -o out/aekf-okf -title "AEKF memory loop" -license Apache-2.0 examples/memory-loop.aekf
aekf export okf -o out/included -include-skipped examples/memory-loop.aekf
aekf export okf -o out/pinned -C . -pin-only -rev 4d7648edd659 examples/memory-loop.aekf
```

See [okf.md](okf.md) for the projection and skip rules.

### `import okf`

Write a new AEKF journal from an OKF v0.3 bundle. `-o OUT` is required and must
be new; an existing path is refused. `-agent ID` sets the journal agent
namespace; empty infers one from a single shared `x-aekf-id` namespace,
otherwise `import`. The import is deterministic, treats bundle values as data
(nothing is executed), and prints record counts plus a loss report. Each
concept becomes an `X` entity, an `F` artifact with its SHA-256, and a
`@fingerprint`, so editing the bundle makes derived records stale.

```sh
aekf import okf -o out/imported.aekf path/to/bundle
aekf import okf -o out/imported.aekf -agent g1 path/to/exported-bundle
```

See [okf.md](okf.md) for the mapping and loss report.

## Catalog, query, render, embed

### `index build`

Rebuild a derived SQLite catalog from one or more AEKF files without mutating
them. Default catalog is `.aekf/index.sqlite`. `-db PATH` selects another
path; `-json` emits a report.

```sh
aekf index build examples/caphsule.aekf
aekf index build -json -db /tmp/aekf.sqlite examples/*.aekf
```

Build is incremental by content digest: unlisted documents are removed,
unchanged files are skipped, changed/new files are parsed and upserted.

### `query`

Structural lookup over the catalog. Reports `explored` (matching records
exist) and overall freshness from `aekf/stale`. Pass files to ingest them and
limit the query to them; omit files to query the catalog. Flags: `-db`,
`-json`, `-type`, `-status`, `-topic`, `-subject`, `-entity`, `-path`,
`-symbol`, `-freshness`, `-min-trust`, `-C`, `-rev`, `-pin-only`, `-no-cache`,
`-semantic TEXT`, `-limit N`, `-mock`, `-url`, `-key`, `-model`.

```sh
aekf query -type C -path auth/session.go examples/caphsule.aekf
aekf query -json -freshness stale -type C,O -db .aekf/index.sqlite
aekf query -no-cache -type C -C . examples/memory-loop.aekf
```

Every factual hit carries a computed `trust` field (`unverified`,
`machine-confirmed`, `human-reviewed`); text output shows it with freshness.
`-min-trust TIER` keeps records at or above the tier and excludes non-factual
records. Stale records report `unverified`; verification never changes
freshness. Freshness labels are cached in the `freshness` table and invalidated
by edits, `HEAD` movement, re-pinning, document changes, or deadline reach;
`-no-cache` bypasses it. `-semantic TEXT` cosine-ranks stored vectors among
structural hits via `aekf/embed`.

### `render`

Emit a new lean AEKF context pack (spec Section 14) without editing the source.
Current claims come first; superseded records are omitted; completed
explorations prefer a final/handoff summary. `-budget N` trims with the same
tokenizer as `tokens` and `-enc NAME`; `-json` includes pack text and token
count.

```sh
aekf render examples/caphsule.aekf
aekf render -budget 800 -json examples/caphsule.aekf
```

### `embed`

Fill the catalog `embeddings` table for prose records (`Q`, `O`, `H`, `C`,
`D`, `S`). Uses OpenAI-compatible HTTP by default; never edits AEKF files.
Flags: `-db`, `-url`, `-key`, `-model`, `-force`, `-mock`, `-batch N`, `-json`.
Environment: `AEKF_EMBED_URL`, `AEKF_EMBED_API_KEY`, `OPENAI_API_KEY`.
Embedding is incremental: rows with a vector for the same text hash and model
are skipped unless `-force`. Requests are batched (default 64). Human output
reports embedded/skipped/total; `-json` includes the same counts.

```sh
aekf embed examples/caphsule.aekf
aekf embed -url http://127.0.0.1:11434 -model nomic-embed-text examples/caphsule.aekf
aekf embed -mock -json -db /tmp/aekf.sqlite examples/caphsule.aekf
```

### Help

`aekf help`, `-h`, `--help`, or no arguments prints usage and exits 2 with no
arguments.
