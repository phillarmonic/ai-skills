# mcpinstall CLI reference

`cli.Run(spec, args, stdout, stderr)` returns the process exit code and never
calls `os.Exit`. The command set is identical for every host.

## Commands

| Command | Purpose |
| --- | --- |
| `install` | Register the server with one or more hosts. |
| `uninstall` | Remove the server from one or more hosts. |
| `uninstall-legacy` | Remove entries and guidance left by former server names. |
| `install-guidance` | Install project agent guidance. |
| `uninstall-guidance` | Remove project agent guidance. |
| `global-guidance install` | Install user-level agent guidance. |
| `global-guidance uninstall` | Remove user-level agent guidance. |
| `install-skills` | Install the Spec's Agent Skills. |
| `uninstall-skills` | Remove the Spec's Agent Skills. |
| `install-hooks` | Install the Spec's lifecycle hooks. |
| `uninstall-hooks` | Remove the Spec's lifecycle hooks. |
| `hosts` | List supported MCP hosts and capabilities. |
| `version` | Print `cli.Version`. |

## install and uninstall

Both commands take the same flags and differ only in direction.

| Flag | Default | Meaning |
| --- | --- | --- |
| `--host` | required | Comma-separated hosts, or `all`. |
| `--scope` | `project` | `project` or `global`. |
| `--root` | cwd, or home for global | Directory the scope resolves against. |
| `--command` | Spec command | Executable hosts launch for a stdio entry. |
| `--transport` | inferred | `stdio` or `http`; a URL implies `http`. |
| `--url` | Spec URL | Remote MCP endpoint for an HTTP entry. |
| `--header` | Spec headers | HTTP header as `name=value`; repeatable. |
| `--token-env-var` | Spec value | Environment variable holding the bearer for hosts that support indirection. |
| `--tool-mode` | Spec value, else host default | `code-mode` groups tools behind the host's execution tool; `native` puts each tool on the provider's tool list. |
| `--force` | `false` | Overwrite an existing differing managed entry. |
| `--dry-run` | `false` | Report pending changes without writing. |
| `--format` | `text` | `text` or `json`. |

```sh
mytool install --host claude
mytool install --host claude,cursor --scope global
mytool install --host all --command /opt/mytool/mytool-mcp
mytool install --host gemini --scope global --url https://mytool.example.com/mcp \
  --header 'Authorization=Bearer token'
mytool install --host opencode --scope global --tool-mode native
mytool uninstall --host codex --dry-run
```

Text output names the scope and root, one line per host, and paths written or
removed. A dry run prefixes `dry run: no files were written` and uses `would
write` / `would remove`.

`--format json` emits an envelope with `action`, `scope`, `root`,
`dry_run`, `summary`, and `results`:

```json
{
  "action": "install",
  "scope": "project",
  "root": "/work/project",
  "dry_run": false,
  "summary": {
    "changed": 2,
    "differing": 0,
    "unchanged": 1,
    "skipped": 0,
    "failed": 0
  },
  "results": [
    {"host": "claude", "paths": [".mcp.json"]},
    {"host": "cursor"},
    {"host": "copilot-jetbrains", "paths": [".github/mcp.json"]}
  ]
}
```

Each result can carry `host`, `error`, `paths`, `warnings`,
`differing: true` (entry kept because it differs), and `skipped: true` with
the reason in `warnings`. Skipped hosts omit `paths` and never count as
`already current`. The summary counts each host once as `changed`,
`differing`, `unchanged`, `skipped`, or `failed`. Skills and hooks JSON
envelopes use the same summary shape.

## uninstall-legacy

Removes former server ids and matching `<name>-guidance` guidance while
keeping the current entry and guidance. It is a usage error when the Spec has
no `LegacyNames`.

| Flag | Default | Meaning |
| --- | --- | --- |
| `--host` | `all` | Comma-separated hosts, or `all`. |
| `--scope` | `both` | `project`, `global`, or `both`. |
| `--root` | cwd or home | Project directory, or home override for global scope. |
| `--format` | `text` | `text` or `json`. |
| `--dry-run` | `false` | Report pending changes without writing. |

```sh
mytool uninstall-legacy
mytool uninstall-legacy --scope project --dry-run
```

Whole-file cleanup removes an old rule or instructions file only when the body
names the legacy server as a whole word; a file with the current marker is
never deleted. Each changed path is reported once.

## install-guidance and uninstall-guidance

Write or remove project guidance without touching MCP configuration.

| Flag | Default | Meaning |
| --- | --- | --- |
| `--root` | `.` | Project root directory. |
| `--harness` | `all` | Comma-separated embedded harness stems, such as `claude,codex`, or `all`. |
| `--force` | `false` | Overwrite an existing whole-file guidance file. |
| `--dry-run` | `false` | Report pending changes without writing. |

```sh
mytool install-guidance
mytool install-guidance --harness cursor --force
mytool install-guidance --harness claude,codex
mytool uninstall-guidance
```

`--harness` accepts only stems embedded in the Spec. Entries are trimmed and
duplicates are dropped; an empty entry or unknown harness exits 2, lists the
available harnesses, and writes nothing. Output names each destination and all
harnesses sharing it, such as `codex, opencode: wrote AGENTS.md`. A
single-harness uninstall that keeps a shared section because another harness
still uses it reports `opencode: kept AGENTS.md (still used by codex)` and
exits 0. A Spec with no guidance tree exits 1 and reports that it embeds no
guidance. A no-op run reports `guidance already current` on install, or
`guidance not installed` on uninstall, and exits 0.

## global-guidance

Same flags as project guidance, except `--root` names the home directory:

```sh
mytool global-guidance install
mytool global-guidance uninstall --harness codex
```

Global guidance writes each selected harness to its own user-level file.

## install-skills and uninstall-skills

Write or remove the `SKILL.md` files declared by `Spec.Skills`. Each skill
lands under the host's skills root, marked with
`<!-- <SkillMarker>-managed: skill -->` (default `Marker`). An unmanaged
same-named skill is refused unless `--force` is passed.

| Flag | Default | Meaning |
| --- | --- | --- |
| `--agent` | required | `claude`, `agents`, `cursor`, `devin`, `grok`, `copilot-cli`, `hermes`, `both`, or `all`. |
| `--scope` | `project` | `project` or `global`. |
| `--root` | cwd, or home for global | Directory the scope resolves against. |
| `--force` | `false` | Replace a same-named skill that is not managed. |
| `--dry-run` | `false` | Report pending changes without writing. |
| `--format` | `text` | `text` or `json`. |

```sh
mytool install-skills --agent both
mytool install-skills --agent all --scope global
mytool uninstall-skills --agent claude
```

Skill roots are in [hosts.md](hosts.md#agent-skills-roots).

## install-hooks and uninstall-hooks

Write or remove lifecycle hooks in each host's native configuration. A
re-apply replaces only this tool's entries and preserves other tools' hooks.

| Flag | Default | Meaning |
| --- | --- | --- |
| `--agent` | required | Comma-separated hooks hosts, or `all`. |
| `--scope` | `global` | `global`, or `project` for Claude Code. |
| `--root` | cwd, or home for global | Directory the scope resolves against. |
| `--dry-run` | `false` | Report pending changes without writing. |
| `--format` | `text` | `text` or `json`. |

```sh
mytool install-hooks --agent claude
mytool install-hooks --agent all --scope global
mytool install-hooks --agent claude --scope project --root /work/project
mytool install-hooks --agent cursor --dry-run
mytool uninstall-hooks --agent claude
```

Only Claude Code has a project-level hook file. `--agent all --scope project`
configures Claude and reports global-only hosts as skipped with a reason. The
host and event matrix is in [hosts.md](hosts.md#lifecycle-hooks).

## hosts and version

```sh
mytool hosts
mytool version
```

`hosts` prints one line per MCP host with its format and server key, marks
guidance-only hosts, and explains `all`. `version` prints `cli.Version`,
which the host sets from its own build. Set it before calling `cli.Run` so
`version` reports your server rather than the module default `dev`.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success, including a run with nothing to change and a differing entry that was kept. |
| `1` | Run failed, such as a write error or a guidance command against a Spec with no embedded guidance tree. |
| `2` | Usage error: unknown command, invalid flag, unknown `--harness`, empty list entry, or missing required host/agent. |

## Manual round trip

Prefer the Go test in `SKILL.md`. To exercise a built binary by hand, use a
scratch `HOME` and `--root`, and clear every host relocation variable. Skip the
skills and hooks lines when the binary does not route those commands.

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
```

`find` prints nothing after a clean round trip; empty directories may remain.
Keep the binary outside the scratch tree. The temporary directories can then be
deleted.
