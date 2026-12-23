# AEKF format reference

AEKF (Agent Exploration Knowledge Format) is a UTF-8, line-oriented,
append-only knowledge log. This reference covers AEKF/2 syntax, directives,
records, journals, staleness, trust, validation, and compaction. The full
specification is `SPECIFICATION.md` in `phillarmonic/aekf`; `AEKF.compact.md` is
its compact machine-facing form.

## Contents

- [Syntax and encoding](#syntax-and-encoding)
- [Format version](#format-version)
- [Identifiers](#identifiers)
- [Directives](#directives)
- [Canonical records](#canonical-records)
- [Trailing metadata](#trailing-metadata)
- [References, terse actions, inherited locations](#references-terse-actions-inherited-locations)
- [Journals and merge](#journals-and-merge)
- [Staleness](#staleness)
- [Trust and verification](#trust-and-verification)
- [Validation and compaction](#validation-and-compaction)

## Syntax and encoding

- One record per line. Fields are separated by unescaped `|`; the first field
  is the record type, `#` lines are comments, `@` lines are directives, and
  blank lines are allowed.
- A data line whose first token starts with `¤` (U+00A4) is a terse action.
  That character must not otherwise begin a data line.
- Only three escapes exist: `\|` becomes a pipe, `\\` becomes a backslash, and
  `\n` becomes a logical newline. Split on unescaped `|` first, then decode;
  no raw newline may appear in a field.
- Empty optional fields are consecutive pipes. Trailing empty fields are
  significant.
- Field count must be at least the schema's required count, plus optional
  trailing metadata on any record.
- Append-only: never edit or delete a line. Correct an earlier record by
  appending a new record and `R|...|supersedes|old`. Merges, snapshots, and
  exports are new documents.

## Format version

```aekf
@aekf|2
```

The first non-comment line is required. Readers accept `@aekf|1` and
`@aekf|2`; writers emit `@aekf|2`. AEKF/2 adds `X` work-graph entities, the
`tokens=` production-cost tag, live-knowledge selection built on `supersedes`,
the self-contained `@retired` snapshot directive, and `low`/`medium` severity
spellings. Every AEKF/1 document remains valid.

## Identifiers

IDs must be unique in the document on the full string. A local id matches
`[A-Za-z][A-Za-z0-9]*` and contains no `.`; base36 is recommended. Prefix hints:

```text
e exploration   q question     a action
o observation   h hypothesis   c claim
d decision      r relation     f artifact
s summary       n next action  x entity
g agent
```

Two forms exist:

| Form | Example | Where |
| --- | --- | --- |
| Bare | `o7`, `e1`, `c2f` | Single-writer documents |
| Namespaced `agent.local` | `g1.o7` | Required in journals; allowed (merge-ready) in single-writer documents |

The agent prefix must be a declared `@def|agent` id. Do not mix bare and
namespaced ids in one document. References use the same form as the record id,
for example `g1.o7#L88-L121`. Journals reject bare references.

## Directives

| Directive | Purpose |
| --- | --- |
| `@aekf\|2` | Format version; first non-comment line. |
| `@def\|namespace\|id\|value` | Declare an agent, source, relation type, topic, root, or default source. `@def\|default\|source\|id` is inherited by terse actions. |
| `@def\|topic\|name\|desc` / `@def\|topics\|a,b,c` | Opt into a controlled topic vocabulary; undeclared `topic=` values then warn. |
| `@def\|root\|id\|path` | Expand `loc:id/rest` to `loc:path/rest`. |
| `@schema\|TYPE\|field1\|field2\|...` | Declare a non-canonical or modified record schema; required for custom types. |
| `@subject\|id\|version\|uri` | Pin the explored artifact version and location. Optional but recommended; unique ids; attribute rows with `subject=id` (optional when only one subject exists). |
| `@fingerprint\|subject_id\|path\|sha256` | Pin a cited file's content. `subject_id` must be declared earlier; `path` is POSIX relative; digest is 64 lowercase hex with optional `sha256:` prefix. Append when first citing a file; never edit an earlier fingerprint. |
| `@fingerprints\|subject_id\|path=sha256,...` | Batch form; each entry equals an individual `@fingerprint` line at the same line number. An invalid entry errors the whole line. |
| `@journal\|agent_id` | Marks a single-agent journal. Requires `agent.local` ids, matching `E.agent`, and fingerprint coverage. At most one per document; omitted on merges. |
| `@merge\|created_at\|agent_id,agent_id,...` | Marks a new merge document. Agents are sorted and unique; no `@journal` allowed. May also carry `@snapshot`. |
| `@snapshot\|source_id\|created_at\|through` | Marks a compacted document. Retained records need `provenance=`, except implicit provenance on merged snapshots where a kept `agent.local` id matches an agent on `@merge`. |
| `@retired\|id,id,...` | Names collapsed superseded ids so retained relations still resolve. Valid only with `@snapshot`, at most once, non-empty, and never a retained record. |

Agent actor values: a value beginning with `human:`, `team:`, or `process:` names
that actor kind when the identity after the colon is non-empty; any other value
is an agent. A declaration with an empty reserved identity stays valid legacy
syntax but cannot be a verification source.

Missing fingerprint for a cited filesystem path is a warning in a single-writer
document and an error in a journal. A new fingerprint for the same subject and
path is a later observation; the last matching line is current, and a later
line does not silently clear older stale rows.

## Canonical records

| Type | Fields | Statuses / notes |
| --- | --- | --- |
| `E` | `id\|agent\|started_at\|status\|goal` | `open`, `done`, `blocked`, `failed`, `cancelled` |
| `Q` | `id\|exploration\|text\|status` | `open`, `answered`, `discarded` |
| `A` | `id\|exploration\|verb\|source\|target\|status` | `open`, `done`; recommended verbs `search`, `inspect`, `read`, `query`, `execute`, `compare`, `test`, `measure`, `fetch`, `write` |
| `O` | `id\|exploration\|action\|evidence\|text` | Directly observed fact; cite evidence |
| `H` | `id\|exploration\|evidence\|text\|confidence\|status` | `open`, `supported`, `rejected`, `superseded` |
| `C` | `id\|exploration\|evidence\|text\|confidence\|status` | `current`, `disputed`, `rejected`, `superseded`; `current` requires non-empty evidence |
| `D` | `id\|exploration\|basis\|text\|status` | `proposed`, `accepted`, `implemented`, `rejected`, `superseded` |
| `R` | `id\|source\|type\|target\|confidence` | Types: `supports`, `contradicts`, `causes`, `depends_on`, `derived_from`, `implements`, `tested_by`, `supersedes`, `references`, `part_of`, `answers`, `reverifies`, `verifies` |
| `F` | `id\|hash\|media_type\|location\|label` | External blob; large content stays out of the log |
| `S` | `id\|exploration\|scope\|text` | Scope: `current`, `final`, `handoff`, `checkpoint` |
| `N` | `id\|exploration\|basis\|text\|status` | `open`, `done`, `cancelled` |
| `X` | `id\|type\|name\|canonical_key` | Stable identity. `X.type` is free (recognized: symbol, struct, interface, enum, file, path, package/pkg, module, service, component, tool, cmd, plan, wave, task). For symbols set `canonical_key` to a `sym:` ref. |

An `R` of type `verifies` checks one factual record (`O`, `H`, `C`, `D`): source
is one bare declared actor id, target is one whole record id, and exactly one
valid trailing `at` time is required. See [Trust and verification](#trust-and-verification).

Confidence on `H`, `C`, and `R` is a decimal in `[0, 1]` or empty. Empty means
asserted without a probability; prefer empty over inventing `1.0` for a plain
fact. Bands: `0.00-0.39` weak, `0.40-0.69` plausible, `0.70-0.89` strong,
`0.90-1.00` highly supported.

Semantics: `O` is a directly observed fact, `H` an unconfirmed inference, `C`
an asserted current conclusion backed by `O`/`H`. If a fragment exists and the
sentence is factual, prefer `O`. Keep one semantic claim per record, short
factual bodies, and let `R` relations connect rows instead of restating context.
Recommended emit order is `E, Q, A, F, O, H, C, R, D, N, S`; order is advisory
and forward references are allowed.

Risk register convention: risks are `H` records with `sev` and optional
`confidence`; follow-ups are `N` records with `prio`; open concerns are `Q`
records with status `open`. `aekf risks` extracts them.

## Trailing metadata

After required fields, any record may carry zero or more of:

- a bare ISO-8601 UTC timestamp, shorthand for `at`
- `at=STAMP` (on `E`, ended-at and should not precede `started_at`)
- `topic=LABEL` (may repeat; warns outside a declared vocabulary)
- `sev=VALUE` on `O`/`H`/`C`: `info`, `warn`, `low`, `medium`, `high`, `critical`
- `prio=N` on `D`/`N`: positive integer, `1` most urgent
- `rationale=TEXT` on `D` (also `H`/`C`); must be non-empty
- `tokens=N`: non-negative production cost, allowed on any record type
- `subject=ID`: declared `@subject` id
- `answer=REF` on `Q`
- `provenance=ID`: source-log record id; required on snapshot data records
  (implicit provenance excepted on merged snapshots), warns outside a snapshot
- `stale_after=STAMP` on `O`/`H`/`C`/`D`: absolute UTC deadline; at
  `now >= stale_after` the record is stale with cause `expired`. Malformed,
  repeated, or misplaced values warn, and a malformed or repeated deadline on a
  supported record is treated conservatively as stale.

Unknown keys warn for forward compatibility. All tags are advisory except
`provenance` on snapshots.

## References, terse actions, inherited locations

Reference forms include a record id, a comma list, a namespaced id, and:
`o1`, `o1,o4,o7`, `g1.o7`, `g1.o7#L88-L121`, `f1#L88-L121`, `f2#bytes=100-400`,
`x1#L24-L44`, `loc:auth/session.go#L88-L121`, `sym:pkg.Symbol`,
`repo://host/project@rev/path`, `https://example.com/doc`.

Canonical fragments: `#Lstart`, `#Lstart-Lend`, `#bytes=start-end`,
`#symbol=name`. A fragment starting with `L<digit>` or `bytes=` must match that
grammar. Scheme-qualified refs (`loc:`, `sym:`, `repo://`, `https://`) are
external and need not resolve to a document id. `sym:` cites a symbol without a
line range; an `X` whose `canonical_key` matches owns that symbol. `aekf hints`
suggests promoting frequently cited paths, symbols, and roots to `X` or
`@def|root`.

Terse action:

```aekf
¤a1|inspect|apps/server/src/bin.ts
```

Optional fourth field overrides the default `done` status. Expansion yields
`A|a1|<nearest preceding E>|inspect|<default source>|target|done`. Default
source is `@def|default|source`, else the sole declared source, else empty. The
result is a normal `A` with a real id; lint warns with no preceding `E` and
hints when no default source resolves.

Inherited observation location: evidence beginning with `#` inherits the cited
action's target as `loc:<target><fragment>`:

```aekf
A|a5|e1|inspect|src1|apps/server/src/bin.ts|done
O|o6|e1|a5|#L1-L15|The entry builds an Effect CLI
```

Use a full `loc:` ref for another file. A bare fragment warns if the action has
no resolvable target. `aekf hints` ignores inherited fragments.

## Journals and merge

A journal is one agent, one file:

- `@journal|g1` and `g1` declared via `@def|agent|g1|...`
- every record id is `g1.local`, including namespaced refs
- every `E.agent` is `g1`
- cited filesystem paths need `@fingerprint`/`@fingerprints` coverage (error
  when missing)
- other agents do not append to this file
- a namespaced cite of another declared agent's record is reported as `info`
  (`ref-cross-agent`) until merge; resolve at lint time with
  `aekf lint SIBLING -with OTHER` or `aekf lint -with OTHER SIBLING`
- only the `source` field of a `verifies` relation may use a bare declared
  actor id in a journal

Standalone explorations may omit `@journal` and use bare ids. Package
`aekf/journal` opens, allocates ids, appends (`O_APPEND`, never rewrites), and
merges. `Append` with an empty id allocates `agent.<type><n>`.

Merge always writes a **new** document and never edits inputs:

```aekf
@merge|20260715T110000Z|g1,g2
```

Agent ids are sorted lexicographically and `@journal` is absent. Input slice
order does not change the body. Data records sort by timestamp (`at`, else
`E.started_at`, else previous timestamp in that journal, else empty with a
warning), then agent id, then source line. Directives are the union of `@def`,
`@subject`, and `@fingerprint`; conflicting values for one id are an error.
Fingerprints collapse to one `@fingerprints` line per subject unless `-no-batch`.

A merged snapshot carries `@merge` plus `@snapshot`:

- `@snapshot|source_id|created_at|through` marks the compacted document.
- Every kept data record carries `provenance=` unless provenance is implicit:
  a merged snapshot record with id `agent.local` whose agent is on `@merge`
  defaults provenance to its own id. Explicit provenance is still required when
  the id was rewritten or when `@snapshot` appears without `@merge`.
- `@retired|id,...` names dropped superseded ids so retained relations resolve.
- Dropped ids may be listed in a trailing comment block
  `# dropped <reason>: <ids>` (reasons: `superseded`, `rejected`, `cancelled`,
  `unreferenced`); comments never affect validity.

## Staleness

Staleness is never written onto a line. A query or stale check computes
`fresh`, `stale`, or `reverified` labels; these are not `C.status` values.

Two detectors run per subject:

- **Git:** when the subject URI or configured subject dir is a local Git work
  tree, a path changed when it appears in `git diff <subject.version>..<compare>`
  (`compare` defaults to `HEAD`).
- **Fingerprint:** unless `-pin-only` is active inside a work tree, SHA-256 of
  the on-disk file is compared with the latest `@fingerprint` for that subject
  and path that **precedes** the record. A later fingerprint does not silently
  clear older rows. A missing file counts as changed.

A path changed when either detector fires; causes are `git`, `fingerprint`, or
`both`. `-pin-only` keeps only the Git pin inside a work tree; subjects outside
a work tree still use fingerprints. The report prints the active mode
(`git+fingerprint`, `git pin only`, or `fingerprint only`).

A **direct hit** is an `A` target, an `O` evidence citation (`loc:`, `F`/`X`
fragments, inherited bare fragments after parse), an `F`/`X` identity for the
changed path, or an expired `stale_after` deadline. Path roots expand as in
lint.

**Expiry:** `stale_after` is allowed on `O`, `H`, `C`, `D` in
`YYYYMMDDTHHMMSSZ` (preferred) or RFC3339 UTC. One evaluation samples the clock
once. At `now >= stale_after` the record is a direct hit with cause `expired`;
malformed or repeated deadlines on supported records are unresolved and treated
as stale. `aekf stale -json` lists `expired` ids. A tag on another record type
warns and is ignored for freshness.

**Propagation:** from each direct hit to a fixpoint:

- `supports`: stale source -> stale target
- `derived_from`: stale target -> stale source
- `evidence` / `basis` fields citing a stale id
- `contradicts` and `supersedes` do not propagate

**Re-verification:** a new observation plus a new fingerprint does not clear old
records by itself. Emit `R|r9|o9|reverifies|o1|` where source is a fresh check
and target is the earlier record; the target becomes `reverified` if that was
its only stale support. To re-pin a new Git revision, use a new `@subject` id
and new fingerprints; never edit the old `@subject`.

If the pinned Git revision is absent from a checkout, `aekf stale` exits 1 and
emits no freshness labels; fetch history or use a copy outside Git with
fingerprints. Library entry point: `github.com/phillarmonic/aekf/aekf/stale`
(`stale.Evaluate(doc, stale.Config{...})`).

## Trust and verification

Trust tiers are advisory labels computed at read time from declarations in the
document. They carry no authentication, identity checks, or access rights.

An actor is declared with `@def|agent|id|value`:

| Value | Actor kind | Eligible tier |
| --- | --- | --- |
| no reserved prefix | `agent` | `machine-confirmed` |
| `human:<identity>` | `human` | `human-reviewed` |
| `team:<identity>` | `team` | `machine-confirmed` |
| `process:<identity>` | `process` | `machine-confirmed` |

A `verifies` relation is an `R` record of type `verifies`:

```aekf
R|r1|g2|verifies|c1||at=20261222T110000Z
```

- Source: exactly one bare declared actor id (`@def|agent`), no namespace,
  comma list, fragment, or undeclared actor.
- Target: one whole existing `O`, `H`, `C`, or `D` record id. Inside a journal
  an unresolved cross-agent target waits for merge as `info`.
- Time: exactly one valid trailing `at` timestamp, bare or `at=`.
- In a journal, only the `source` of a `verifies` edge may be bare.

An eligible check is timestamped at or after the target's `at` when present, is
not in the future relative to the evaluation clock, is not applied across a
supersedes chain, and targets a non-stale record. The author is the target id's
namespace agent, or for a bare target the referenced exploration's `E.agent`.
Independence compares actor id or exact declared value, so aliases cannot turn a
self-check into independent review. A self-check may be recorded for history
but warns (`verification`) and gives no tier.

| Eligible checks | Tier |
| --- | --- |
| none | `unverified` |
| one or more from agent, team, or process | `machine-confirmed` |
| at least one from a human | `human-reviewed` |

Highest eligible tier wins. Stale freshness overrides the tier to `unverified`;
verification never changes freshness. Pure library call:
`aekf.TrustTiers(doc, staleIDs, now)`. `aekf verify JOURNAL RECORD -as VALUE [-at STAMP]`
appends an actor definition when missing and a timestamped `verifies` edge.
Never write a `human:` verification on a person's behalf; `aekf-mcp` refuses
it in `memory_append` unless started with `-allow-human-verification`.

## Validation and compaction

`aekf lint` parses then validates. Errors fail with exit 1; warnings and `info`
do not fail. A valid document satisfies:

- first non-comment line `@aekf|1` or `@aekf|2`
- each record matches its effective schema; field count is at least the
  required length with valid trailing metadata
- unique ids; journals require `agent.local`; no bare/namespaced local-part
  collision; `E.agent` matches the journal agent
- internal references resolve or are scheme-qualified external; canonical
  `L` and `bytes=` fragments are well formed; cross-agent journal cites are
  `info` until resolved
- confidence is in `[0, 1]` or empty; statuses match the record type
- `C` with status `current` has non-empty evidence
- `at` and `stale_after` are valid UTC timestamps with correct placement;
  `sev`, `prio`, `topic`, `rationale`, `tokens`, and `subject` values are valid
- `@schema` exists for non-canonical or modified types
- `@subject`/`@snapshot`/`@retired`/`@fingerprint`/`@fingerprints`/`@journal`/
  `@merge` argument counts and placement are correct; fingerprint subject is
  declared earlier and digest is SHA-256 hex; batch entries are valid
- missing citation fingerprint warns in single-writer documents and errors in
  journals
- `verifies` has one bare declared actor source, one existing whole factual
  target, and exactly one valid `at`; self-checks warn
- snapshot data records have valid `provenance=` or allowed implicit provenance
- terse actions expand to a valid `A`; bare-fragment evidence inherits an action
  target; only defined escapes are used

Severities: `error` invalidates the document, `warning` is non-fatal, `info` is
advisory only (for example the `terse` prose-density hint). Issue codes include
`header`, `version`, `directive`, `escape`, `dup-id`, `id`, `unknown-type`,
`field-count`, `status`, `confidence`, `evidence`, `timestamp`, `expiry`,
`verification`, `ref`, `ref-cross-agent`, `topic`, `tokens`, `subject`, `tag`,
`fingerprint`, `journal`, `provenance`, and `terse`.

Compaction writes a new document and never edits the source. `@snapshot` marks
it; retained records keep current claims, accepted or implemented decisions,
open next actions, the latest final or handoff summary per exploration, and the
entities, artifacts, verifies edges, fingerprints, and subjects still needed.
Unreferenced superseded records and supersedes relations, discarded questions,
rejected hypotheses, cancelled next actions, and unneeded observations/actions
drop. `@retired` preserves resolvability of dropped superseded ids. The
compacted document must pass validation with no dangling refs and no lost
evidence for a retained current claim.
