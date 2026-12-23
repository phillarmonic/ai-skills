# Phillarmonic AI Skills

A catalog of portable AI agent skills maintained by Phillarmonic.

## Available skills

| Skill                     | Description                                                                                                       |
|---------------------------|-------------------------------------------------------------------------------------------------------------------|
| `aekf`                    | Install, configure, and use AEKF append-only agent memory with staleness checks.                                  |
| `repertoire`              | Install, update, sync, and manage portable AI agent skills and catalogs with Repertoire.                          |
| `zensical`                | Create, configure, build, and troubleshoot Zensical sites.                                                        |
| `zensical-glossary`       | Create and maintain rich glossary pages for Zensical sites.                                                       |
| `common-stubs`            | Supply small, reusable starter files for common project conventions.                                              |
| `drun`                    | Add, change, run, or debug drun tasks and xdrun automation in `.drun/spec.drun`.                                  |
| `graphify-docker`         | Run graphify and its MCP server through the phillarmonic/graphify-docker image.                                   |
| `graphifyignore`          | Author and debug `.graphifyignore` files; scope a graphify corpus and manage LLM-free vs LLM phases.              |
| `lspdev`                  | Verify LSP servers: inspect, check, scenario-test, snapshot, diff, proxy, replay, fuzz, and bench.                |
| `mcpdev`                  | Inspect, lint tool schemas, call, snapshot, diff, and scenario-test MCP servers; watch a rebuild without restarting your agent. |
| `mcpinstall`              | Add install commands, host configuration, agent guidance, skills, and hooks to a Go MCP server with one Spec. |
| `openobserve-investigate` | Investigate logs, metrics, traces, incidents, and stream metadata through OpenObserve MCP or its HTTP API.        |
| `parlando`                | Build Go LSP 3.17/3.18 servers with Parlando: handlers, providers, documents and edits.                           |
| `slidev`                  | Build Slidev developer slide decks (vendored from upstream `slidevjs/slidev`, MIT).                               |

## Versioning skills

Every first-party skill declares `metadata.version` in its `SKILL.md`
frontmatter. Bump it when the skill's content or behavior changes, so an
installed copy can be compared with the catalog. The vendored `slidev` skill
keeps its upstream frontmatter and is not versioned here.

## Repertoire

The root `repertoire.yaml` makes this repository consumable by
[Repertoire](https://github.com/phillarmonic/repertoire-ai).

This is Repertoire's official vendored skill set. The hosted repository is available through the built-in `phillarmonic`
catalog and does not need to be declared separately. When a skill has a single visible definition, these commands are
equivalent:

```shell
repertoire add zensical
repertoire add zensical --catalog phillarmonic
```

If another visible catalog also defines `zensical`, Repertoire lists every matching definition and requires
`--catalog phillarmonic` to select this one.

For local development, override the built-in catalog with a checkout. Register
a local path as `phillarmonic` (changes your global state), or — lighter — use
an override that reads the checkout directly without touching any manifest:

```shell
repertoire catalog add /path/to/ai-skills --name phillarmonic --force
repertoire add zensical --catalog phillarmonic

# or, without registering anything:
REPERTOIRE_OVERRIDES="phillarmonic=/path/to/ai-skills" repertoire add zensical --target codex
repertoire --override phillarmonic=/path/to/ai-skills add zensical --target codex
```

`REPERTOIRE_OVERRIDES` accepts comma-separated `name=path` or `source=path`
pairs; repeatable `--override name=path` flags win over environment values.
`repertoire catalog list` marks overridden sources. Remove the override to
return to the hosted catalog.

Every listed path must be contained in this repository and contain an Agent Skills-compatible `SKILL.md`.

## AEKF

[AEKF](https://phillarmonic.github.io/aekf/) is an append-only format and Go
toolset for coding agents: record what was explored, link claims to source files
with SHA-256 fingerprints and optional Git pins, and flag stale notes before
reuse. Install the skill in a repository that gives coding agents persistent
memory:

```shell
repertoire add aekf --catalog phillarmonic
```

The skill covers CLI and MCP setup, per-agent journals, evidence and claims,
freshness and trust, merging and context packs, the derived SQLite catalog and
semantic querying, and OKF v0.3 export and import. It also installs an
`AGENTS.md` pointer so an agent queries AEKF memory before exploring and never
rewrites an existing journal line.

## lspdev

[lspdev](https://phillarmonic.github.io/lspdev/) is a command-line client for
Language Server Protocol servers: inspect capabilities, probe conformance,
run scenario suites, snapshot and diff the interface, proxy an editor session,
replay a recording, fuzz, and benchmark. Install the skill in a repository that
ships or tests an LSP server:

```shell
repertoire add lspdev --catalog phillarmonic
```

The skill carries the CLI contract — target selection, JSON and stderr rules,
the exit classes `2/10/20/30/40/50/60/70`, and the conformance rule families —
plus copyable `lspdev.toml` profiles, smoke and autofix suites with golden
files, a SARIF CI workflow backed by the `setup-lspdev` GitHub Action, and
scenario, conformance, and troubleshooting references. It also installs an `AGENTS.md` pointer so an agent reaches for
`lspdev` before hand-rolling a client.

## mcpdev

[mcpdev](https://phillarmonic.github.io/mcpdev/) is a command-line client for MCP servers: inspect, lint tool input
schemas for strict clients, call, snapshot, diff, scenario-test, and watch a rebuild without restarting an AI harness.
Install the skill in a repository that ships or tests an MCP server:

```shell
repertoire add mcpdev --catalog phillarmonic
```

The skill carries the CLI contract — target selection, stdout/stderr rules, the exit classes `2/10/20/30/40/60/70`,
and the `setup-mcpdev` GitHub Action — plus copyable `mcpdev.toml` profiles, smoke and error suites, and
protocol/failure references. It also installs an `AGENTS.md` pointer so an agent reaches for `mcpdev` before
hand-rolling a client.

## mcpinstall

[mcpinstall](https://phillarmonic.github.io/mcpinstall/) is a Go library and CLI that
gives a stdio or HTTP MCP server install and uninstall commands for agent
hosts. One `mcpinstall.Spec` writes host configuration, agent guidance, Agent
Skills, and lifecycle hooks. Install the skill in a Go repository that ships an
MCP server:

```shell
repertoire add mcpinstall --catalog phillarmonic
```

The skill covers the `Spec`, `cli.Run` wiring, embedded guidance filenames,
skills and hooks, scratch-root verification with host relocation variables
cleared, and the host and CLI references. It also installs an `AGENTS.md`
pointer so an agent reaches for `mcpinstall` before hand-rolling per-host config
mergers.

## Parlando

[Parlando](https://phillarmonic.github.io/parlando-lsp/) is a Go toolkit for
building LSP 3.17 and 3.18 servers. Install the skill in a Go repository that
implements a language server:

```shell
repertoire add parlando --catalog phillarmonic
```

The skill covers the server runtime, typed and raw handlers, commands, the
eight feature provider packages, immutable document snapshots and position
encodings, workspace configuration and atomic edits, protocol profiles, and
verification with Go tests and lspdev. It also installs an `AGENTS.md` pointer
so an agent uses Parlando before hand-rolling JSON-RPC or LSP plumbing.

## OpenObserve investigation

Install the skill with Repertoire:

```shell
repertoire add openobserve-investigate --catalog phillarmonic
```

The skill guides schema-first, read-only incident investigation through an OpenObserve MCP server. It also exposes
verified MCP configuration templates for Claude Code, Claude Desktop, Cursor, VS Code, and OpenCode:

```shell
repertoire stub list openobserve-investigate
repertoire stub get openobserve-investigate/claude-code-mcp
repertoire stub get openobserve-investigate/claude-desktop-mcp
repertoire stub get openobserve-investigate/cursor-mcp
repertoire stub get openobserve-investigate/vscode-mcp
repertoire stub get openobserve-investigate/opencode-mcp
```

`stub get` returns the installed template path and client-specific merge instructions. Templates contain placeholders
only; keep real authorization values out of version control.