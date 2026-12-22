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
  version: "1.1.0"
---

# mcpinstall

Use `github.com/phillarmonic/mcpinstall` to give a Go MCP server its own
`install`, `uninstall`, guidance, skills, and hooks commands. One
`mcpinstall.Spec` drives every agent host; your code keeps the server loop
and never grows a per-host configuration merger.

mcpinstall is a Go library and command wiring, not a standalone release. The
host binary is the CLI: host entries launch your binary's stdio or HTTP mode,
and the same binary handles install and uninstall.

## Workflow

This file has the code, field list, and test for a normal integration. Read
three things in the target project, then start editing:

1. `go.mod`: the module path, Go version (1.26.5 or newer), and whether
   mcpinstall is already required.
2. The binary's `main.go`: how it dispatches arguments, how it reports its
   version, and which arguments start the MCP server.
3. Any existing MCP registration, such as `.mcp.json` or `opencode.json`: the
   server key and launch arguments to reuse as `Name` and `Args`.

Then add the dependency, create `guidance/`, add the `Spec` and routing, add the
test, and update the project's CLI help and docs.

Do not look for examples elsewhere. Skip other repositories, the home directory,
the module cache, and any local mcpinstall checkout. If a symbol is unclear, run
`go doc github.com/phillarmonic/mcpinstall Spec` or
`go doc github.com/phillarmonic/mcpinstall/cli` after adding the dependency.
Open a file under `references/` only for a host path, alias, or flag that is not
covered here.

Unless the user asks for more, ship host registration and guidance only. Leave
`Skills` and `Hooks` unset, and do not route their commands.

```sh
go get github.com/phillarmonic/mcpinstall@latest
```

Run `go mod tidy` once the wiring below imports it.

Use a `replace` directive only when the user asks to build against a local
checkout. Keep the existing server loop, and do not add a second config merger.

## Wire the Spec and routing

Put this in a new file beside `main.go`. `go:embed` cannot reach parent
directories, so for `cmd/mytool/main.go` the tree is `cmd/mytool/guidance/`.

```go
package main

import (
	"embed"
	"io"

	"github.com/phillarmonic/mcpinstall"
	"github.com/phillarmonic/mcpinstall/cli"
)

//go:embed guidance/*.md
var guidanceFS embed.FS

func installSpec() mcpinstall.Spec {
	return mcpinstall.Spec{
		Name:     "mytool",
		Command:  "mytool",
		Args:     []string{"mcp"}, // hosts run "mytool mcp"; omit if no arguments start the server
		Program:  "mytool",
		Marker:   "mytool",
		Guidance: guidanceFS,
	}
}

// runInstaller handles mcpinstall's commands. It reports false for any other
// command, so the caller's own dispatch still runs.
func runInstaller(args []string, stdout, stderr io.Writer) (int, bool) {
	if len(args) == 0 {
		return 0, false
	}
	switch args[0] {
	case cli.CommandInstall, cli.CommandUninstall,
		cli.CommandInstallGuidance, cli.CommandUninstallGuidance,
		cli.CommandGlobalGuidance, cli.CommandHosts:
		return cli.Run(installSpec(), args, stdout, stderr), true
	}
	return 0, false
}
```

Call it before the existing dispatch:

```go
if code, ok := runInstaller(os.Args[1:], os.Stdout, os.Stderr); ok {
	os.Exit(code)
}
```

- Pass `args` with the command name still first; `cli.Run` reads it from
  `args[0]`. It returns an exit code and never calls `os.Exit`.
- If the binary already owns one of these names, stop and ask which should win.
- Keep the binary's own `version` and `help`, and list the new commands in its
  help. A binary without them can also route `cli.CommandVersion` and
  `cli.CommandHelp`, after setting `cli.Version` from its build.
- Add `cli.CommandInstallSkills`, `cli.CommandUninstallSkills`,
  `cli.CommandInstallHooks`, `cli.CommandUninstallHooks`, or
  `cli.CommandUninstallLegacy` only when the Spec sets the matching field.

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

Create one Markdown file for each harness you want to support. Keep each one
short: say what the server is for, when to prefer its tools, and any safety
rule. Use the same text in files that share a destination. Filenames are the
harness stems:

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

## Test the round trip

Never test against a real home directory or project root. Add this test beside
the wiring. It isolates `HOME`, clears every host relocation variable, installs
to all hosts, and checks that uninstall leaves no files:

```go
package main

import (
	"bytes"
	"io/fs"
	"os"
	"path/filepath"
	"testing"
)

func TestInstallRoundTrip(t *testing.T) {
	scratch := t.TempDir()
	project, home := filepath.Join(scratch, "project"), filepath.Join(scratch, "home")
	for _, dir := range []string{project, home} {
		if err := os.MkdirAll(dir, 0o750); err != nil {
			t.Fatal(err)
		}
	}
	for _, name := range []string{
		"XDG_CONFIG_HOME", "APPDATA", "LOCALAPPDATA", "CLAUDE_CONFIG_DIR",
		"CODEX_HOME", "GROK_HOME", "KIMI_CODE_HOME", "KIRO_HOME", "COPILOT_HOME",
		"PRIME_AGENT_CODING_AGENT_DIR", "PI_CODING_AGENT_DIR", "OMP_PROFILE",
		"PI_PROFILE", "PI_CONFIG_DIR",
	} {
		t.Setenv(name, "")
	}
	t.Setenv("HOME", home)
	t.Setenv("USERPROFILE", home)

	run := func(args ...string) {
		t.Helper()
		var stdout, stderr bytes.Buffer
		code, ok := runInstaller(args, &stdout, &stderr)
		if !ok || code != 0 {
			t.Fatalf("%v: handled=%v code=%d\n%s%s", args, ok, code, &stdout, &stderr)
		}
	}
	run("install", "--host", "all", "--scope", "project", "--root", project)
	run("install", "--host", "all", "--scope", "global", "--root", home)
	run("install-guidance", "--root", project)
	run("global-guidance", "install", "--root", home)

	entry, err := os.ReadFile(filepath.Join(project, ".mcp.json"))
	if err != nil {
		t.Fatal(err)
	}
	for _, want := range []string{`"mytool"`, `"mcp"`} { // server key and launch argument
		if !bytes.Contains(entry, []byte(want)) {
			t.Errorf(".mcp.json lacks %s:\n%s", want, entry)
		}
	}

	run("global-guidance", "uninstall", "--root", home)
	run("uninstall-guidance", "--root", project)
	run("uninstall", "--host", "all", "--scope", "global", "--root", home)
	run("uninstall", "--host", "all", "--scope", "project", "--root", project)

	err = filepath.WalkDir(scratch, func(path string, d fs.DirEntry, err error) error {
		if err == nil && !d.IsDir() {
			t.Errorf("left behind: %s", path)
		}
		return err
	})
	if err != nil {
		t.Fatal(err)
	}
}
```

If the project ships skills or hooks, add their install and uninstall commands
to the test. Also check that an existing subcommand still reaches the binary's
own dispatch. Then run the project's normal checks; installing never needs a
running server. For a manual run of the built binary, follow
[references/cli.md](references/cli.md#manual-round-trip).

A differing entry is kept unless `--force` is passed. Exit codes are `0`
success, `1` failed run, and `2` usage error.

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
