# AEKF and OKF exchange reference

AEKF is the working memory an agent writes while it investigates. Open
Knowledge Format (OKF) v0.3 is a portable bundle for sharing selected knowledge
with other tools. Use `aekf export okf` to publish live observations and claims
and `aekf import okf` to turn a bundle into a new AEKF journal. Both commands
write new paths only and name skipped or dropped material instead of hiding
it. The full field mapping is in ADR 0001 in `phillarmonic/aekf`; the site
pages are `guides/publish-to-okf` and `guides/import-okf` at
https://phillarmonic.github.io/aekf/.

## Export to OKF

```sh
aekf export okf -o out/aekf-okf -C . -pin-only -rev 4d7648edd659 examples/memory-loop.aekf
aekf export okf -o out/aekf-metadata -C . -pin-only -rev 4d7648edd659 \
  -title "AEKF memory loop" -description "How this repository works" -license Apache-2.0 \
  examples/memory-loop.aekf
```

The first command prints `exported N concepts to out/aekf-okf`. `-o OUT` is
required and must name a new path; an existing file or directory is refused and
left untouched. `-title`, `-description`, and `-license` set root `index.md`
metadata; the title defaults to `AEKF knowledge export` and the description
reports the exported concept count. Output is deterministic: same input, clock,
and checkout produce byte-identical files.

Output tree:

```text
index.md                  root index with okf_version "0.3"
claims/index.md           concept links in record-id order
claims/g1.c1.md           one concept per exported C record
observations/index.md     concept links in record-id order
observations/g1.o1.md     one concept per exported O record
```

### Freshness and skipped records

Freshness is evaluated like `aekf stale`: `-C dir` picks the subject checkout
(default: input file directory), `-rev REV` picks the compare revision (default
`HEAD`), and `-pin-only` keeps the Git pin and skips fingerprint comparison
inside a Git work tree.

A record that is stale, disputed, rejected, or superseded is omitted by default
and named in the skipped report:

```text
exported 12 concepts to out/aekf-okf
skipped 2 records:
  g1.c2 C superseded superseded_by=g1.c3
  g1.c6 C stale
```

A claim with an elapsed `stale_after` deadline, malformed or repeated deadline,
changed cited path, or propagated staleness is skipped as stale.
`-include-skipped` exports omitted rows instead:

- superseded rows get `status: deprecated` and `superseded_by` pointing at the
  exported replacement concept
- disputed and rejected claims get `status: draft`
- stale rows keep a valid recorded `stale_after` deadline and always carry
  `x-aekf-freshness: stale`

The bundled memory-loop snapshot pins an old revision. To export its records as
fresh when the checkout has moved past that pin, keep only the Git pin and
compare it with itself:

```sh
aekf export okf -o out/memory-loop-okf -C . -pin-only -rev 4d7648edd659 examples/memory-loop.aekf
```

Without those flags the records correctly report stale against the current
checkout and are skipped.

### What is projected

One concept is written per selected live `O` observation or `C` claim:

| OKF key | Source |
| --- | --- |
| `type` | `Observation` for `O`, `Claim` for `C` |
| `title`, `description` | first nonempty line and one-line form of record text |
| `tags` | `topic` trailing tags |
| `generated.by`, `generated.at` | resolved author actor and the record's `at` when present |
| `verified[]` | eligible independent `verifies` checks and their times |
| `sources[]` | publishable evidence citations and links to exported evidence concepts |
| `status` | `stable` for selected live rows |
| `stale_after` | record deadline as an RFC 3339 UTC date-time |
| `x-aekf-id` | original AEKF record id |
| `x-aekf-freshness` | computed freshness at export (`fresh`, `stale`, or `reverified`) |
| `x-aekf-confidence` | record confidence when present |
| `x-aekf-relations` | typed incoming and outgoing relations between exported concepts |

The Markdown body carries the record text. Evidence citations render as
footnotes sharing source ids with `sources[].id`; relations render as prose
links naming the relation type. A `loc:` evidence path resolves through its
declared `@subject` revision and URI: `repo://owner/repo` becomes a public
GitHub blob URL at the pinned revision. External HTTP(S) or `repo://`
citations stay as references. Evidence citing another exported observation or
claim becomes a relative bundle link. Local filesystem paths, `file:` URIs, and
paths in non-public subjects are never published as URIs.

Dropped from the projection and left in the AEKF source: exploration and action
history, questions, standalone hypotheses and decisions, summaries, next
actions, custom record types, content digests, file bytes, snapshot provenance,
fingerprints, and per-agent journal history. Keep the original AEKF document
when that history must survive.

## Import from OKF

```sh
aekf import okf -o out/imported.aekf path/to/bundle
aekf import okf -o out/imported-g1.aekf -agent g1 path/to/bundle
```

`-o OUT` is required and must name a new file; an existing path is refused.
`-agent ID` sets the journal agent namespace; when omitted, a bundle whose
concepts share one `x-aekf-id` namespace keeps that agent, otherwise the agent
is `import`.

Imports are deterministic. The bundle is read in lexical concept-path order,
record and actor ids are allocated in that order, and the bundle's latest valid
timestamp provides the journal clock when no time is supplied. Every bundle
document is treated as a provenance artifact and fingerprinted. The command
prints record counts and a loss report naming dropped metadata, source
credibility fields, computation contracts, unsupported links, skipped statuses,
and repaired identity hints:

```text
imported 185 records as agent import to out/imported.aekf
  E=1
  X=9
  F=9
  A=58
  O=58
  C=5
  R=45
report 77 items:
  attesters/index.md: subdirectory index skipped; indexes carry no journal state
  computations/gross-margin-period.md attester: attester contract dropped; nothing executed or attested
```

### What is projected

Each imported concept becomes one `X` entity naming the concept and one `F`
artifact with its file path, media type, label, and SHA-256 digest. A
`@fingerprint` line records the same digest, and a `@subject` pointing at the
bundle directory lets `aekf stale` compare the live bundle with that snapshot.
Editing a bundle file marks the artifact and every derived record citing it
stale.

The journal creates one `E` exploration and one read `A` action per imported
observation. Body paragraphs split on blank lines:

- a paragraph with a resolved source footnote becomes a `C` claim citing those
  sources; an unresolvable footnote is imported as an observation and the
  dropped source is reported
- a concept description or unattributed paragraph becomes an `O` observation
  citing its bundle file and lines
- a concept with no body or description falls back to its display title

Sources resolving to another bundle concept cite that concept's `F` artifact;
sources resolving to a bundle asset cite its `loc:` path; external HTTP(S) and
`repo://` resources stay external evidence. External filesystem paths, path
escapes, and broken bundle references are left unread and reported. Markdown
links become untyped `references` relations; external HTTP(S) and `repo://`
links stay external references. Bundle text is data: nothing is executed, model
output is not consulted, and body text that looks like an AEKF directive or
record is escaped as record text.

### Metadata and lifecycle

| OKF field | Import behavior |
| --- | --- |
| `type` | `Observation` becomes an observation; other types become claims with the original label reported when it differs from `Claim`. |
| `tags` | Repeated as `topic=` tags. |
| `generated.by`, `generated.at` | Authorship reported separately, including on restored records; `at` becomes the factual record's time. |
| `verified` | Declares independent actors and appends `verifies` relations at recorded times. Self, prior, future, and incomplete checks are reported and dropped. |
| `stale_after` | Normalized to AEKF UTC form; a date means midnight UTC. Malformed deadlines are reported and not imported as fresh. |
| `status` | Default and `stable` import live. `deprecated` claims import as `superseded`, and `superseded_by` becomes a native `supersedes` relation when the replacement imports. `draft` and unknown statuses are skipped and reported. |
| `resource` | Retained as an external evidence source for HTTP(S) or `repo://`; other values are reported and dropped. |
| `sources[]` | Concept sources become provenance artifact references, `loc:` asset paths, or external evidence. Source title, author, usage, and modification metadata are reported as dropped, including on restored records. |
| `runtime`, `parameters`, `computation`, `executor`, `attester` | Dropped and reported. Nothing is executed or recorded as attested. |
| `superseded_by` | Replacement hint for a deprecated concept; mapped to `supersedes` when the replacement imports. |
| Root `index.md` metadata | Title, description, and license are reported; none becomes a factual row. |
| Subdirectory indexes, `log.md` | Skipped and reported; they carry no journal state. |

No confidence value is invented: a concept without an `x-aekf-confidence` key
produces claims with an empty confidence field. Exported `x-aekf-*` records
restore their id, text, confidence, status, verification, and expiry; metadata,
source credibility, computation contracts, broken references, and skipped
statuses are named in the loss report.

## When to use which

- Use AEKF while exploring and writing working memory; use OKF when exchanging
  selected stable knowledge with other tools.
- Keep the AEKF source when exploration history, questions, hypotheses,
  decisions, summaries, or per-agent journals matter; OKF export omits them.
- Use both: export live knowledge to OKF, import a bundle into a fresh AEKF
  journal, and treat imported artifacts as fingerprinted references.
