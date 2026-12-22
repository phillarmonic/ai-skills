---
name: mcpinstall
description: >-
  Add install and uninstall commands, agent guidance, Agent Skills, and
  lifecycle hooks to a Go MCP server with the mcpinstall library. Use when
  wiring mcpinstall into a Go binary, writing an mcpinstall.Spec, calling
  cli.Run, embedding a guidance tree, registering host configuration for Claude
  Code, Codex, Cursor, Copilot, OpenCode, or other MCP hosts, installing skills
  or hooks, or verifying an install/uninstall round trip in a scratch root. Also
  use when the user asks to add install commands to a Go MCP server, ship one
  command per agent host, or stop hand-rolling per-host JSON, JSONC, and TOML
  config mergers. Do not use for non-Go servers or for changing mcpinstall
  itself.
metadata:
  version: "1.0.0"
---

# mcpinstall

Use `github.com/phillarmonic/mcpinstall` to give a Go MCP server its own
`install`, `uninstall`, guidance, skills, and hooks commands. One
`mcpinstall.Spec` drives every agent host; your code keeps the server loop
and never grows a per-host configuration merger.

mcpinstall is a Go library and command wiring, not a standalone release. The
host binary is the CLI: host entries launch your binary's stdio or HTTP mode,
and the same binary handles install and uninstall.

## Check and set up

Run `go version` first; the module needs Go 1.26.5 or newer. Check whether the
project already depends on mcpinstall, then add it if needed:

```sh
go list -m github.com/phillarmonic/mcpinstall
go get github.com/phillarmonic/mcpinstall@latest
```

For a local checkout, add a `replace` directive to `go.mod` instead and run
`go mod tidy`:

```text
replace github.com/phillarmonic/mcpinstall => ../mcpinstall
```

Keep the change small: add the host wiring and an embedded `guidance/` tree
beside the existing server loop. Do not replace the MCP implementation, add a
second config merger, or edit files outside the server project without asking.

## Wire the Spec and cli.Run

A host has three parts: the embedded guidance tree, a `Spec`, and
`cli.Run(spec, args, stdout, stderr)`. Route host commands before the server
loop, keep `cli.Run` returns as exit codes, and set `cli.Version` from your
build.

```go
package main

import (
	"embed"
	"io"
	"io/fs"
	"os"

	"github.com/phillarmonic/mcpinstall"
	"github.com/phillarmonic/mcpinstall/cli"
)

const version = "0.1.0"

//go:embed guidance/*
var guidanceFS embed.FS

func spec() mcpinstall.Spec {
	return mcpinstall.Spec{
		Name:     "mytool",
		Command:  "mytool",
		Program:  "mytool",
		Marker:   "mytool",
		Guidance: fs.FS(guidanceFS),
	}
}

func run(args []string, stdin io.Reader, stdout, stderr io.Writer) int {
	if len(args) == 0 {
		return serve(stdin, stdout, stderr) // your existing MCP stdio loop
	}
	cli.Version = version
	return cli.Run(spec(), args, stdout, stderr)
}

func main() {
	os.Exit(run(os.Args[1:], os.Stdin, os.Stdout, os.Stderr))
}
```

Use this routing when the server normally starts with no arguments. If the
binary already has flags or subcommands, hand only the mcpinstall subcommands
(`install`, `uninstall`, `install-guidance`, and the rest) to `cli.Run` so
existing behavior stays intact.

### Spec fields

`Name` and `Marker` are required. `Name` is the server key written into every
host file; `Marker` prefixes managed guidance sections and the Cursor rule file
`<marker>.mdc`, and is the default ownership token for skills and hooks.

| Field | Use |
| --- | --- |
| `Name`, `Marker` | Required server key and managed-file marker. |
| `Command`, `Args` | Stdio launch command and fixed arguments. |
| `URL`, `Transport` | HTTP endpoint; `Transport` is `stdio` or `http` and defaults to `http` when `URL` is set. |
| `Headers`, `TokenEnvVar` | HTTP headers such as `Authorization`, or an env variable for hosts with bearer indirection. |
| `Program` | CLI name shown in usage text; defaults to `mcpinstall`. |
| `ToolMode` | `code-mode` keeps host default; `native` exposes tools directly on OpenCode V2 and Copilot CLI. |
| `Guidance`, `GuidanceDir` | Embedded guidance tree and its inner directory (default `guidance`). May be nil if guidance is unused. |
| `Skills`, `SkillMarker` | Embedded Agent Skills and optional ownership token overriding `Marker`. |
| `Hooks`, `HookMarker` | Portable lifecycle hooks and optional ownership token overriding `Marker`. |
| `LegacyNames` | Former server keys and guidance markers removed by `uninstall-legacy`. |
| `CursorRuleDescription` | `alwaysApply` description for the Cursor rule; a default is derived from `Program`. |

An HTTP Spec uses `URL`; Claude Desktop still receives a stdio entry bridged
through `npx -y mcp-remote <url>`. ZCode accepts only HTTP entries and skips a
stdio run with a warning. Prefer `TokenEnvVar` where supported and avoid
committing static tokens in `Headers`.

## Guidance tree

Create at least one Markdown file per harness under `guidance/`. Filenames are
the harness stems:

| File | Project destination | Global destination |
| --- | --- | --- |
| `claude.md` | `.claude/CLAUDE.md` | `~/.claude/CLAUDE.md` |
| `cursor.md` | `.cursor/rules/<marker>.mdc` | `~/.cursor/rules/<marker>.mdc` |
| `copilot.md` | `.github/copilot-instructions.md` | `~/.copilot/copilot-instructions.md` |
| `copilot-jetbrains.md` | `.github/copilot-instructions.md` | `$XDG_CONFIG_HOME/github-copilot/global-copilot-instructions.md` or fallback under `github-copilot/intellij` |
| `codex.md` | `AGENTS.md` | `~/.codex/AGENTS.md` |
| `opencode.md` | `AGENTS.md` | `~/.config/opencode/AGENTS.md` |

A harness without a special case falls back to
`.<harness>/instructions.md`. Markdown files become managed sections delimited
by `<!-- <marker>-guidance:begin -->` and `<!-- <marker>-guidance:end -->`.
`cursor.md` is written as a whole rule file with `alwaysApply: true`
frontmatter.

Codex and OpenCode share project `AGENTS.md`; Copilot and Copilot for JetBrains
share project `.github/copilot-instructions.md`. When several selected harnesses
share a destination, mcpinstall writes each distinct body once in harness-name
order. Reinstalling identical guidance reports `guidance already current`, and
uninstalling one harness keeps a shared section used by another. Use
`install-guidance --harness claude,codex` to select a comma-separated list.

## Skills and hooks

`Skills` installs complete `SKILL.md` files. Each `Name` is one directory
segment; `Content` includes YAML frontmatter. The installer writes
`<skills-root>/<Name>/SKILL.md` with `<!-- <SkillMarker>-managed: skill -->`
after the frontmatter, and refuses an unmanaged same-named skill unless
`--force` is passed. Uninstall removes only marked files.

```go
Skills: []mcpinstall.Skill{{
	Name: "release-checklist",
	Content: `---
name: release-checklist
description: Validate a release before publishing.
---

# Release checklist

1. Run the tests.
2. Build the artifacts.
`,
}},
```

Skills hosts are `claude`, `agents`, `cursor`, `devin`, `grok`,
`copilot-cli`, and `hermes`; `both` means `claude` and `agents`. Paths and
aliases are in [references/hosts.md](references/hosts.md#agent-skills-roots).

`Hooks` writes portable lifecycle hooks into each host's native shape:

```go
Hooks: []mcpinstall.Hook{{
	Event:   mcpinstall.HookSessionStart,
	Command: "mytool hook --event session-start",
}},
```

Events are `HookSessionStart`, `HookUserPromptSubmit`, `HookPreToolUse`,
`HookPostToolUse`, `HookPostToolUseFailure`, `HookPreCompact`,
`HookPostCompact`, `HookStop`, `HookSessionEnd`, `HookSubagentStart`, and
`HookSubagentStop`. Optional fields are `Matcher`, `Args`, `ID`, and
`TimeoutSeconds`.

Shell-form hosts require every hook command to contain `HookMarker` (default
`Marker`). Zero, ZCode, and Kiro prefix a generated id/name with it instead.
Re-applying replaces only this tool's hooks and preserves other tools' entries.
A host or event it does not support is skipped with a warning; only Claude Code
has a project-level hook file, and `--scope project` skips global-only hook
hosts. See [references/hosts.md](references/hosts.md#lifecycle-hooks).

## Verify in a scratch root

Never test against a real home directory or project root, and never rely on a
relocation variable pointing at real config. Build first, then run the round
trip with a scratch `HOME` and `--root`, clearing every host relocation
variable:

```sh
scratch="$(mktemp -d)"
bin="$(mktemp -d)"
mkdir -p "$scratch/project" "$scratch/home"
go build -o "$bin/mytool" .
unset XDG_CONFIG_HOME APPDATA LOCALAPPDATA CLAUDE_CONFIG_DIR CODEX_HOME \
  GROK_HOME KIMI_CODE_HOME KIRO_HOME COPILOT_HOME \
  PRIME_AGENT_CODING_AGENT_DIR PI_CODING_AGENT_DIR OMP_PROFILE PI_PROFILE \
  PI_CONFIG_DIR
HOME="$scratch/home" "$bin/mytool" hosts
HOME="$scratch/home" "$bin/mytool" install --host all --scope project --root "$scratch/project"
HOME="$scratch/home" "$bin/mytool" install --host all --scope global --root "$scratch/home"
HOME="$scratch/home" "$bin/mytool" install-guidance --root "$scratch/project"
HOME="$scratch/home" "$bin/mytool" install-skills --agent all --scope project --root "$scratch/project"
HOME="$scratch/home" "$bin/mytool" install-hooks --agent claude --scope project --root "$scratch/project"
HOME="$scratch/home" "$bin/mytool" uninstall-hooks --agent claude --scope project --root "$scratch/project"
HOME="$scratch/home" "$bin/mytool" uninstall-skills --agent all --scope project --root "$scratch/project"
HOME="$scratch/home" "$bin/mytool" uninstall-guidance --root "$scratch/project"
HOME="$scratch/home" "$bin/mytool" uninstall --host all --scope global --root "$scratch/home"
HOME="$scratch/home" "$bin/mytool" uninstall --host all --scope project --root "$scratch/project"
find "$scratch" -type f
rm -rf "$bin" "$scratch"
```

`find` prints nothing after a clean round trip; empty directories may remain. Keep
the built binary outside both scratch trees so it does not count as leftover.
Use `--dry-run` to preview and `--format json` for a machine-readable
`summary` counting `changed`, `differing`, `unchanged`, `skipped`, and
`failed` hosts. Add `--force` only when you intend to overwrite a differing
managed entry or an unmanaged same-named skill. Exit codes are `0` success,
`1` failed run, and `2` usage error.

Add tests in the project that run the CLI against a `t.TempDir()` scratch root
with those relocation variables cleared, and assert the tree is empty after
uninstall. A live MCP smoke check with `mcpdev inspect` is useful when that
client is available, but installing must never start the server.

## Pitfalls

- **Do not hand-roll per-host config writes.** Let the host adapters own path
  resolution, JSONC/TOML merging, atomic writes, and cleanup.
- **Do not overwrite a differing entry silently.** A matching entry reports
  `already current`; a different existing entry is kept, exits 0, and names
  `--force` without printing header values or tokens.
- **Do not assume a host has a project or global file.** Unsupported scope or
  transport is reported as `skipped: <reason>` with no `paths`, not as
  `already current`. `swival` is project-only; most other hosts are global-only.
- **Do not target `opencode1` for new installs.** `opencode` is OpenCode V2
  and writes `mcp.servers`; `opencode1` is the explicit legacy V1 writer and
  is excluded from `--host all`. Uninstall removes the server from both shapes.
- **Do not expect JSONC comments to survive.** Rewriting a JSONC file emits
  strict JSON; an unparseable file is left untouched with a warning.
- **Do not assume static headers are hidden.** Hosts without bearer
  indirection store literal `Headers` values; use `TokenEnvVar` where
  supported.

## When not to use it

- The server is not written in Go, not an MCP server, or you are not adding an
  install surface to it.
- You only need a one-off manual entry in a single host and are not shipping an
  install command; copy the host's file format directly from its docs.
- You need to change mcpinstall itself; use that repository's contributing
  rules instead of this skill.
- The task needs something mcpinstall deliberately does not do: implement or
  start the server, install binaries or manage packages, act as a registry,
  preserve JSONC comments, or delete unmanaged entries and guidance outside
  its markers.

## References

- [references/hosts.md](references/hosts.md) — full MCP host table, aliases,
  paths, transport caveats, skills roots, and lifecycle hook matrix.
- [references/cli.md](references/cli.md) — every command, flag, JSON output
  shape, and exit code.
