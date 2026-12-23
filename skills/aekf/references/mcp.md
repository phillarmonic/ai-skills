# AEKF MCP server reference

`cmd/aekf-mcp` exposes AEKF memory over the Model Context Protocol using the
official Go SDK (`github.com/modelcontextprotocol/go-sdk`). Transport is
stdio; JSON-RPC stays on stdin/stdout and logs go to stderr. The server never
mutates an existing AEKF line. Build with
`go build -o bin/aekf-mcp ./cmd/aekf-mcp` or install
`go install github.com/phillarmonic/aekf/cmd/aekf-mcp@latest`.

## Configuration

| Flag / env | Meaning |
| --- | --- |
| `-root DIR` / `AEKF_MEMORY_ROOT` | Memory root. Tool paths must stay inside this directory. Default: process working directory. |
| `-db PATH` | SQLite catalog. Default `{root}/.aekf/index.sqlite`. Relative paths are under the root. `:memory:` is allowed for tests. |
| `-allow-human-verification` | Allow `memory_append` to write a `verifies` edge whose source is a declared `human:` actor. Off by default. |

Client configuration for Claude Desktop, Claude Code, Cursor, and other
stdio MCP clients:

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

Use absolute paths: run `command -v aekf-mcp` for the command and pass the
memory root's absolute path to `-root`. Restart the client after changing its
configuration. If the server does not start, verify the command path.

## Tools at a glance

| Tool | Role |
| --- | --- |
| `memory_query` | Structural query with optional semantic ranking |
| `memory_render` | Lean context pack from one document under the memory root |
| `memory_append` | Lint-gated append to a journal |
| `memory_stale` | Freshness report with trust tiers and causes |
| `memory_merge` | Merge journals into a new file |

## Read tools

### `memory_query`

Returns the same structural answer as `aekf query`: `explored`, overall
`freshness`, and `hits`. Empty hits mean not previously explored; any stale hit
means explored but not fresh.

| Argument | Role |
| --- | --- |
| `types` | Record types (array) |
| `status`, `topic`, `subject`, `entity`, `path`, `symbol` | AND filters |
| `freshness` | `fresh`, `stale`, or `reverified` |
| `min_trust` | Keep factual hits at or above `unverified`, `machine-confirmed`, or `human-reviewed` |
| `documents` | AEKF files under the memory root. Ingested first; digest-skip keeps unchanged files' vectors. |
| `semantic` | Optional cosine rank (`aekf/embed`). Files are still ingested first; unchanged files keep their vectors. |
| `limit` | Top-N ranked hits when `semantic` is set |
| `mock` | Deterministic local vectors |
| `model` | Embedding model id |
| `pin_only` | Union off inside Git work trees: keep only the Git pin, skip fingerprints |
| `include_unsafe` | Include claims normally dropped by the poisoning guard |

Freshness labels come from `aekf/stale` with `WorkDir` = the memory root. Each
factual hit includes a computed `trust` field (`unverified`,
`machine-confirmed`, or `human-reviewed`) from `aekf.TrustTiers`, using the
same stale labels and evaluation clock. `min_trust` excludes hits below that
tier and excludes non-factual record types, which have no tier. A stale claim
reports `unverified`; verification never changes freshness. Tiers are advisory
read-time labels, not authentication or access rights.

### `memory_render`

Same as `aekf render`: a **new** lean AEKF document (spec Section 14); the
source file is not edited.

| Argument | Role |
| --- | --- |
| `path` | File under the memory root (required) |
| `budget` | Max tokens; `0` means no trim |
| `encoding` | Tiktoken name (heuristic fallback if unavailable) |
| `focus` | Optional record ids to keep |
| `include_unsafe` | Include claims normally dropped by the poisoning guard |

### Cached freshness

`memory_query`, `memory_render`, and `memory_stale` share one freshness
evaluation per document. A long-lived server keeps a small per-process memo (32
entries, LRU): a repeat question over an unchanged tree re-validates the cache
key (content digest, subject Git revisions, cited-file digests, evaluation
instant, and earliest future expiry deadline) and reuses stored labels without
re-parsing or running `git diff`. The catalog `freshness` row is refreshed on
each evaluation so separate processes and `aekf query` share labels.
`memory_append` and `memory_merge` invalidate cached freshness for touched
documents.

## Write tools

### `memory_append`

Append one data line to a journal. Existing lines are never rewritten.

| Argument | Role |
| --- | --- |
| `path` | Journal under the memory root |
| `agent` | Must match `@journal` |
| `line` | One AEKF data line. Empty id is allocated as `agent.<type>N`. |
| `label` | Used only when creating a new journal file |

The server lints the existing journal **plus** the candidate line. Any lint
**error** refuses the write, so invalid or unverified current claims never
reach disk. A `verifies` edge whose source actor is declared with a `human:`
value is refused by default with an error naming
`-allow-human-verification`; start `aekf-mcp` with that flag only to accept a
real human verification edge. Never record a human verification on a person's
behalf.

### `memory_stale`

Computed freshness (`aekf/stale`) for one file. Arguments: `path`, optional
`rev`, optional `pin_only` (union off inside Git work trees: keep only the Git
pin). Does not write. Returns the freshness report plus a `trust` map of
computed tiers and a `causes` map of per-record causes; an elapsed, malformed,
or repeated `stale_after` deadline appears as an `expired` cause.

### `memory_merge`

Merge journals into a **new** file. Arguments: `documents`, `output` (must not
exist and must not be an input), optional `created_at`, `source_id`, `full`
(keep every record; default is a merged snapshot), `keep` (comma-separated
types retained even when unreferenced), `explain` (include per-record keep
reasons), `keep_fingerprints` (retain fingerprint entries even when no kept
record cites that path). Batch `@fingerprints` is the default merge header.
The result includes a `retention` report (kept and dropped counts by type and
reason, plus dropped ids). Inputs are not edited.

## Poisoning guards

`memory_query` and `memory_render` drop **claims** (`C`) that are:

- `disputed`, `rejected`, or `superseded`
- labeled `stale` by `aekf/stale`
- missing `evidence` (unverified)

Pass `include_unsafe: true` to include them. The CLI is unchanged; this is an
MCP-boundary default. Inspect any returned unsafe claim before reuse and do not
treat `include_unsafe` as trust.

## Testing

The stdio server is exercised through the `mcpdev` CLI by
`cmd/aekf-mcp/mcpdev_test.go`. The test locks the five-tool surface with
`mcpdev inspect`, then runs the declarative suites in
`cmd/aekf-mcp/testdata/mcpdev/smoke.yaml` and
`cmd/aekf-mcp/testdata/mcpdev/smoke-allow-human.yaml` (the latter starts the
server with `-allow-human-verification`). It is skipped when `mcpdev` is not
installed, so a plain `go test ./...` still passes without the optional tool.

```sh
go install github.com/phillarmonic/mcpdev/cmd/mcpdev@latest
xdrun mcpdev
```

The tools call `aekf/index` and `aekf/embed` directly; see the SQLite index,
embeddings, and Go library docs at https://phillarmonic.github.io/aekf/.
