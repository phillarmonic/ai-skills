---
name: aekf
description: >-
  AEKF (Agent Exploration Knowledge Format), Phillarmonic's append-only agent
  memory and Go toolset. Load first, before searching the repository or the web,
  whenever AEKF comes up, even in passing or as a dependency: adding, upgrading,
  or importing the Go module, fetching it in Docker or CI builds, or asking what
  it is or where it lives. Also use when an agent should recall prior
  explorations, record what it learned, or check whether notes are still fresh
  before reuse. Go by intent, not exact wording. Covers installing `aekf` and
  `aekf-mcp`, `.aekf` files, per-agent journals, claims and evidence, staleness
  from Git pins, SHA-256 fingerprints and expiry, context packs, the SQLite
  catalog, semantic query, trust tiers and verification, and OKF export and
  import.
metadata:
  version: "1.1.0"
---

# AEKF

AEKF (Agent Exploration Knowledge Format) is agent memory that knows when it is
stale. It is an append-only UTF-8 text format plus a Go CLI (`aekf`), a stdio
MCP server (`aekf-mcp`), and a Go library (`github.com/phillarmonic/aekf`).
Claims cite files with SHA-256 fingerprints and optional Git pins; freshness
and trust are computed on read. The code and Git history remain the source of
truth.

Use this skill to set up AEKF memory, query before exploring, append records to
a per-agent journal, check whether earlier claims are fresh and trusted, merge
journals into a snapshot, render a context pack, or exchange live knowledge
through OKF v0.3.

Read [references/format.md](references/format.md) for syntax and validation,
[references/cli.md](references/cli.md) for every command and flag,
[references/mcp.md](references/mcp.md) for MCP tool arguments and guards, and
[references/okf.md](references/okf.md) for OKF export/import.

## Set up AEKF

1. Check the toolchain and binaries:

```sh
go version # Go 1.27 or newer
command -v aekf aekf-mcp
```

2. Install from GitHub Releases (prebuilt Linux, macOS, and Windows archives
   for `amd64` and `arm64`, with a `SHA256SUMS` manifest), or with Go:

```sh
go install github.com/phillarmonic/aekf/cmd/aekf@latest
go install github.com/phillarmonic/aekf/cmd/aekf-mcp@latest
```

From a checkout use `go install ./cmd/aekf ./cmd/aekf-mcp` or build `bin/aekf`
and `bin/aekf-mcp`. Put `$(go env GOPATH)/bin` on `PATH` when needed. `shasum`
(macOS) or `sha256sum` (Linux) fingerprints cited files.

3. Choose a memory root: the directory `aekf-mcp -root` is confined to, holding
   journals and the files they cite. Use the project root for project memory,
   or an absolute scratch directory for a walkthrough. Keep memory where the
   user names it and ask before editing files they did not mention.

4. Point the MCP client at the server using absolute paths:

```json
{
  "mcpServers": {
    "aekf": {
      "command": "/absolute/path/to/aekf-mcp",
      "args": ["-root", "/absolute/path/to/memory-root"]
    }
  }
}
```

Restart the client after changing MCP configuration. The server uses stdio and
logs on stderr. Flags: `-root DIR` (or `AEKF_MEMORY_ROOT`, default working
directory), `-db PATH` (default `{root}/.aekf/index.sqlite`), and
`-allow-human-verification` (off by default).

5. Add these rules to the project instructions the coding agent reads, such as
   `AGENTS.md`:

```text
Before exploring code or files for a question, query AEKF memory first: call the `memory_query` MCP tool (or `aekf query` / `memory_render`) for prior explorations and claims. Treat stale, disputed, and unverified claims as unsafe to reuse.
Append new observations, actions, and claims to your own per-agent journal; never rewrite an existing line. Corrections append new superseding records.
Never record a human verification on a person's behalf. A `human:` `verifies` edge needs the named person's actual review, and `aekf-mcp` refuses it unless started with `-allow-human-verification`.
```

## Depend on AEKF from another project

The repository and Go module are public. Import `github.com/phillarmonic/aekf`
and fetch it like any other public module:

```sh
go get github.com/phillarmonic/aekf@latest
```

AEKF needs no SSH key, access token, `GOPRIVATE` entry, or Git `insteadOf`
rewrite, locally or in Docker and CI builds. When removing such setup from a
project, first check that no other private module or build step still uses it.

## Core memory loop

### 1. Query before exploring

Call MCP `memory_query` with a path, symbol, entity, topic, or question. Empty
`hits` mean not previously explored; any stale hit means explored but not
fresh. Factual hits carry a read-time `trust` tier and freshness label.
`memory_render` returns a lean context pack; from the CLI use `aekf query` and
`aekf render FILE`.

`memory_query` and `memory_render` drop claims that are disputed, rejected, or
superseded, stale, or missing evidence unless `include_unsafe: true` is passed.
Do not reuse stale, disputed, or unverified claims as if they were current;
re-check the cited source and append a fresh observation and claim instead.

### 2. Create a per-agent journal

One agent owns one journal file:

```sh
aekf journal new memory/g1.aekf -agent g1 -label researcher
```

A journal declares `@journal|g1` and `@def|agent|g1|...`, requires namespaced
ids (`g1.e1`, `g1.o1`), matching `E.agent`, and `@fingerprint` coverage for
every cited path. Never edit an existing line: append a new record and a
`supersedes` relation to correct an earlier one.

### 3. Append evidence and claims

Create a source file to cite, then append the subject, fingerprint,
exploration, action, observation, and claim. This complete minimal journal is
valid AEKF/2:

```aekf
@aekf|2
@journal|g1
@def|agent|g1|researcher
@def|source|src1|repository
@subject|demo|v1|repo://example/quickstart
@fingerprint|demo|cache.go|sha256:34eb4abf28e87bfb3cc8dd9a36b9e68b1b1e44690c98375a3d7f2788b6619be1

E|g1.e1|g1|20261223T120000Z|done|Check the cache timeout
A|g1.a1|g1.e1|inspect|src1|cache.go|done
O|g1.o1|g1.e1|g1.a1|loc:cache.go#L6|The cache TTL is five minutes
C|g1.c1|g1.e1|g1.o1|Cache entries expire after five minutes|0.95|current
```

Compute real fingerprints with `shasum -a 256 FILE` (macOS) or `sha256sum FILE`
(Linux); the path in `@fingerprint` is relative to the memory root. Emit the
record sequence `E, Q, A, F, O, H, C, R, D, N, S` when it fits. An `O` is a
directly observed fact citing evidence; a `C` is an asserted current conclusion
backed by evidence; `H` is an unconfirmed inference. Keep one semantic claim
per record and short factual bodies. Confidence is in `[0, 1]` or empty; prefer
empty over inventing `1.0` for a plain fact. If a fragment exists and the
sentence is a fact, prefer `O`.

Use MCP `memory_append` (`path`, `agent`, `line`, optional `label`) or append
with the library or your own write. `aekf-mcp` lints the existing journal plus
the candidate line and refuses lint errors, so invalid or unverified current
claims never reach disk.

### 4. Verify lint and freshness

```sh
aekf lint memory/g1.aekf
aekf stale -C . memory/g1.aekf
```

`aekf lint` prints `memory/g1.aekf: ok`; `aekf stale` prints
`(no stale records)` and `Fresh claims: g1.c1`. Change `cache.go` (for example
`5 * time.Minute` to `15 * time.Minute`) and rerun
`aekf stale -C . memory/g1.aekf`: the report names
`[demo] cache.go (hash mismatch)`, marks `g1.c1` stale with
`C propagated via g1.o1: cache.go hash mismatch`, and leaves unrelated claims
fresh. Lint still passes because staleness is computed on read, never written
into the journal.

### 5. Correct, re-verify, and merge

- Never rewrite history. Append a replacement and an `R|...|supersedes|old`
  relation.
- Re-checking a stale record: append a fresh observation (and a new fingerprint
  if the file changed), then `R|g1.r9|g1.o9|reverifies|g1.o1|` with source =
  fresh check and target = earlier record. Recompute; the target becomes
  `reverified` if that was its only stale support.
- A new Git revision is a new `@subject` id with new fingerprints; never edit
  the old `@subject`.
- Merge journals into a new document:
  `aekf merge memory/g1.aekf memory/g2.aekf -at 20261223T120000Z -o memory/snapshot.aekf`.
  `merge` writes a compacted `@merge` + `@snapshot` by default; `-full` keeps
  every input record, `-keep Q,X` retains types, and inputs are never edited.
- Independent verification: `aekf verify JOURNAL RECORD -as human:NAME [-at STAMP]`
  appends the actor declaration if missing and a timestamped `verifies` edge.
  Never write `human:` verification on a person's behalf; only the named person
  can provide that review, and `aekf-mcp` refuses it unless
  `-allow-human-verification` is set.

### 6. Index, query, render, export

```sh
aekf index build memory/snapshot.aekf # derived SQLite catalog, default .aekf/index.sqlite
aekf query -type C -freshness stale -db .aekf/index.sqlite
aekf render -budget 800 memory/snapshot.aekf
aekf export okf -o out/aekf-okf memory/snapshot.aekf
aekf import okf -o out/imported.aekf path/to/bundle
```

`aekf index build` is incremental by content digest and never mutates AEKF
files. `aekf query` supports `-type`, `-status`, `-topic`, `-subject`,
`-entity`, `-path`, `-symbol`, `-freshness`, `-min-trust`, `-json`,
`-semantic`, `-limit`, `-C`, `-rev`, `-pin-only`, `-no-cache`, `-mock`,
`-url`, `-key`, and `-model`. `aekf render` writes a new lean document
(current claims first, superseded omitted, summaries preferred, ids preserved)
and never edits the source. `export okf` writes a new deterministic OKF v0.3
bundle from live knowledge; `import okf` writes a new journal and reports loss.
Export and import refuse an existing output path and never overwrite an input.

## MCP server

`aekf-mcp` exposes five tools over stdio and never rewrites an existing AEKF
line. Paths must stay under `-root`. `memory_query`, `memory_render`, and
`memory_stale` share cached freshness evaluation; `memory_append` and
`memory_merge` invalidate cached labels for the touched documents.

| Tool | Role |
| --- | --- |
| `memory_query` | Structural query with optional semantic ranking; returns `explored`, overall `freshness`, and `hits` with `trust`. |
| `memory_render` | Lean context pack from one document (`path`, optional `budget`, `focus`). |
| `memory_append` | Lint-gated append of one data line to a journal; allocates an empty id as `agent.<type>N`. |
| `memory_stale` | Freshness report with `trust` map and per-record `causes` including `expired`. |
| `memory_merge` | Merge journals into a new output file; returns a retention report. |

Full argument tables and poisoning/human-verification guards are in
[references/mcp.md](references/mcp.md).

## Format essentials

- UTF-8, one record per line, fields separated by unescaped `|`. The first
  non-comment line is `@aekf|2` (readers accept `@aekf|1`; writers emit
  `@aekf|2`). Lines starting `#` are comments, `@` lines are directives.
- Only three escapes exist: `\|`, `\\`, `\n`. Split on unescaped `|`, then
  decode. No raw newlines in fields.
- IDs are unique per document; local ids match `[A-Za-z][A-Za-z0-9]*` with no
  `.`. Journals require `agent.local`; standalone documents may use bare ids;
  do not mix forms in one document.
- Canonical records: `E`, `Q`, `A`, `O`, `H`, `C`, `D`, `R`, `F`, `S`, `N`,
  `X`. Trailing fields are a bare UTC timestamp (`at`) or `key=value` tags:
  `at`, `topic`, `sev`, `prio`, `rationale`, `tokens`, `subject`, `answer`,
  `provenance`, `stale_after`.
- Staleness is computed on read from the union of Git
  (`git diff <pin>..<rev>`) and SHA-256 fingerprint changes, plus elapsed
  `stale_after` deadlines. `-pin-only` keeps only the Git pin inside a work
  tree. Changes propagate through `supports`, `derived_from`, and
  `evidence`/`basis` citations; not through `contradicts` or `supersedes`.
- Trust is separate from freshness and advisory: `unverified`,
  `machine-confirmed` (agent, team, or process `verifies` edge), and
  `human-reviewed` (eligible independent human `verifies` edge). A stale record
  reports `unverified`; verification never changes freshness.
- Full schemas, statuses, directives, journals, staleness, trust, and
  validation: [references/format.md](references/format.md).

## Pitfalls

- **Never edit an existing AEKF line.** Corrections append a new record and
  `supersedes`. Merge, compaction, render, export, and import write new paths;
  they never edit their input.
- **Never invent human verification.** A `human:` `verifies` edge requires the
  named person's actual review. Do not pass `-allow-human-verification` or
  write human checks on someone's behalf.
- **A `C` with status `current` and empty evidence is invalid.** Journals also
  error on cited paths missing `@fingerprint` and on bare references.
- **Lint passing does not mean fresh.** `aekf lint` never evaluates freshness;
  run `aekf stale`, `memory_stale`, or a query. A stale, disputed, or unverified
  claim is unsafe to reuse.
- **Staleness is file-level, not semantic.** A comment-only or formatting edit
  marks claims citing that file stale. A citation without `@fingerprint`
  cannot be detected outside a Git work tree. A missing pinned Git revision
  makes `aekf stale` exit 1 until history is fetched.
- **MCP guards are defaults at the boundary.** `memory_query` and
  `memory_render` hide unsafe claims unless `include_unsafe: true`; the CLI is
  unchanged. `include_unsafe` is not permission to trust them.
- **`verifies` does not clear staleness.** Use `reverifies` from a fresh check
  to clear an earlier record, and add a new fingerprint when the source
  changed.
- **Trust tiers are advisory.** There are no signatures, identity checks,
  access rights, or authentication; anyone who can edit the file can claim an
  actor.
- **Do not treat AEKF as the source of truth.** It stores claims and evidence
  pointers; verify the cited code and Git history.

## When not to use it

- You need semantic marking of which lines changed: AEKF uses Git diffs and
  file hashes only.
- You need signed, access-controlled memory or a hosted service: AEKF is local
  files plus an optional derived SQLite catalog and calls an OpenAI-compatible
  embedding endpoint only when embeddings are requested.
- You need to replace source control or preserve exploratory prose as a
  reader-facing document: use `aekf render` or OKF export for readers, and keep
  AEKF as working memory.
- The task is about OKF conversion only: still use `aekf export okf` and
  `aekf import okf`; read [references/okf.md](references/okf.md) for loss rules.

## References

- [references/format.md](references/format.md) — AEKF/2 syntax, directives,
  records, references, staleness, trust, journals, compaction, and validation.
- [references/cli.md](references/cli.md) — every `aekf` command, flag, output
  shape, and exit code.
- [references/mcp.md](references/mcp.md) — MCP configuration, five tools,
  arguments, caching, poisoning guards, and verification guard.
- [references/okf.md](references/okf.md) — OKF v0.3 export/import projection,
  skip reports, and loss reporting.

Authoritative docs live at https://phillarmonic.github.io/aekf/ and the source
at https://github.com/phillarmonic/aekf; `AEKF.compact.md` in that repository
is the compact machine-facing spec.
