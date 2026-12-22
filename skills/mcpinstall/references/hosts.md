# mcpinstall host reference

Use this file for paths, shapes, scope rules, and host coverage. The skill body
covers the normal wiring; this reference is for choosing hosts and explaining
what each one writes.

## MCP hosts

`--host` accepts a comma-separated list or `all`. Values are
case-insensitive, spaces and underscores fold to hyphens, and aliases resolve
to the catalog name. `--host all` expands to every row below except the
legacy `opencode1` writer.

| Catalog name | Host | Scopes | Configuration file | Server key | Format |
| --- | --- | --- | --- | --- | --- |
| `claude` | Claude Code | project, global | `.mcp.json` (project), `~/.claude.json` or `$CLAUDE_CONFIG_DIR/.claude.json` (global) | `mcpServers` | JSON |
| `cursor` | Grok Build desktop (formerly Cursor) | project, global | `.cursor/mcp.json` (project and global) | `mcpServers` | JSON |
| `copilot` | Copilot in VS Code | project, global | `.vscode/mcp.json` (project), VS Code profile `mcp.json` (global) | `servers` | JSON |
| `copilot-jetbrains` | Copilot for JetBrains | project, global | `.github/mcp.json` (project); `$XDG_CONFIG_HOME/github-copilot/mcp.json` when `XDG_CONFIG_HOME` is absolute, otherwise `~/.config/github-copilot/intellij/mcp.json` (macOS/Linux) or `%LOCALAPPDATA%\github-copilot\intellij\mcp.json` (Windows) | `servers` | JSON |
| `codex` | Codex (ChatGPT) | project, global | `.codex/config.toml` or `$CODEX_HOME/config.toml` | `mcp_servers` | TOML |
| `opencode` | OpenCode V2 | project, global | `.opencode/opencode.json(c)` or `opencode.json(c)`; `$XDG_CONFIG_HOME/opencode/opencode.json(c)` globally | `mcp.servers` | JSON |
| `opencode1` | OpenCode V1 (legacy) | project, global | same file as OpenCode V2 | `mcp` | JSON |
| `claude-desktop` | Claude Desktop | global | `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS), `%APPDATA%\Claude\...` (Windows), `$XDG_CONFIG_HOME/Claude/...` (Linux) | `mcpServers` | JSON |
| `gemini` | Gemini CLI | global | `~/.gemini/settings.json` | `mcpServers` | JSON |
| `openclaw` | OpenClaw | global | `~/.openclaw/config.json` | `mcp.servers` | JSON |
| `omp` | Oh My Pi / OMP | global | `~/.omp/agent/mcp.json`, a profile's `agent/mcp.json`, or `$PI_CODING_AGENT_DIR/mcp.json` | `mcpServers` | JSON |
| `antigravity` | Antigravity CLI | global | `~/.gemini/config/mcp_config.json` | `mcpServers` | JSON |
| `zero` | Zero | global | `$XDG_CONFIG_HOME/zero/config.json` (default `~/.config/zero/config.json`) | `mcp.servers` | JSON |
| `zcode` | ZCode | global | `~/.zcode/cli/config.json` | `mcp.servers` | JSON |
| `devin` | Devin CLI | global | `~/.devin/config.json` | `mcpServers` | JSON |
| `grok` | Grok Build terminal UI | project, global | `.grok/config.toml` (project), `$GROK_HOME/config.toml` (global, default `~/.grok/config.toml`) | `mcp_servers` | TOML |
| `kimi` | Kimi Code | global | `$KIMI_CODE_HOME/mcp.json` (default `~/.kimi-code/mcp.json`) | `mcpServers` | JSON |
| `kiro` | Kiro CLI | global | `$KIRO_HOME/settings/mcp.json` (default `~/.kiro/settings/mcp.json`) | `mcpServers` | JSON |
| `command-code` | Command Code | global | `~/.commandcode/mcp.json` | `mcpServers` | JSON |
| `ibm-bob` | IBM Bob | global | `~/.bob/settings/mcp.json` | `mcpServers` | JSON |
| `copilot-cli` | GitHub Copilot CLI | global | `$COPILOT_HOME/mcp-config.json` (default `~/.copilot/mcp-config.json`) | `mcpServers` | JSON |
| `droid` | Factory Droid | global | `~/.factory/mcp.json` | `mcpServers` | JSON |
| `swival` | Swival CLI | project | `.swival/mcp.json` at the nearest project root | `mcpServers` | JSON |
| `zed` | Zed | global | `~/.config/zed/settings.json` (macOS/Linux), `%APPDATA%\Zed\settings.json` (Windows) | `context_servers` | JSON |
| `muse` | Meta Muse Code | global | `$XDG_CONFIG_HOME/muse/settings.json` (default `~/.config/muse/settings.json`) | `mcpServers` or `mcp_servers` | JSON |
| `prime-agent` | Prime Agent | global | `$PRIME_AGENT_CODING_AGENT_DIR/settings.json` (default `~/.prime/agent/settings.json`) | `mcpServers` | JSON |

Two guidance-only catalog names are selectable but not swept into `all`:

| Catalog name | Host | Why it has no writer |
| --- | --- | --- |
| `dsh` | DeepSeek Harness | No fixed MCP file; the entry is a Cordis patch fragment. |
| `pi` | Pi | No native `mcp.json`; Pi uses a generated bridge extension. |

Common aliases include `claude-code`, `vscode-copilot`, `opencode2` and
`opencode-v2` for OpenCode V2, `opencode-v1` for OpenCode V1, `gemini-cli`,
`agy`, `kimi-code`, `kiro-cli`, `cmdc`, `bob`, `factory-droid`,
`oh-my-pi`, `muse-code`, `primeagent`, `z-code`, `open-claw`, and
`deepseek-harness`. The Grok Build rename adds `grok-build`, `grok-cli`,
and `grok-tui` for `grok`, and `grok-desktop` and `grok-build-desktop`
for `cursor`. The same aliases resolve for Agent Skills and hooks.

### Scopes and relocation

- `--scope project` resolves against the project directory, or `--root`.
- `--scope global` resolves against the home directory, or `--root`.
- A host with no configuration for the requested scope or transport is
  `skipped: <reason>` and omitted from changed paths. `swival` is project-only;
  most hosts other than the project-capable ones are global-only.
- A host's relocation variable takes precedence over `--root` because that is
  what the host reads: `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `GROK_HOME`,
  `KIMI_CODE_HOME`, `KIRO_HOME`, `COPILOT_HOME`,
  `PRIME_AGENT_CODING_AGENT_DIR`, `PI_CODING_AGENT_DIR`, `PI_CONFIG_DIR`,
  `OMP_PROFILE` (fallback `PI_PROFILE`), and `XDG_CONFIG_HOME`. Clear them
  during scratch tests. `GROK_HOME` affects only global Grok scope.

### Transport and per-host caveats

- **OpenCode V2** nests servers under `mcp.servers` and picks the
  highest-precedence existing config file. Project defaults to
  `opencode.json`; global defaults to `opencode.jsonc`. Remote entries set
  `oauth: false` only when a header or token authenticates the server.
  `--tool-mode native` adds `"codemode": false`.
- **OpenCode V1** stays explicit as `opencode1` or `opencode-v1` and writes
  directly under `mcp` with `enabled: true`. V2 install migrates an equal
  managed V1 entry; a differing V1 entry is kept unless `--force`. Uninstall
  removes the server from both shapes.
- **Copilot in VS Code** writes under `servers` and migrates an older
  `mcpServers` key as it writes.
- **Copilot for JetBrains** uses `.github/mcp.json` at project scope and
  warns if `.mcp.json` defines the same server, because that entry wins.
  Global scope ignores a relative `XDG_CONFIG_HOME`; with an absolute one it
  drops the `intellij` segment and also cleans the old managed entry from
  `intellij/mcp.json`.
- **Codex** uses TOML under `[mcp_servers]` and sets
  `default_tools_approval_mode = "approve"`. HTTP uses `http_headers` or
  `bearer_token_env_var` when `--token-env-var` is set.
- **Grok Build terminal UI** uses TOML under `[mcp_servers]` with
  `[mcp_servers.<name>.headers]`; Codex uses `http_headers`, so do not
  interchange the keys. Grok also reads `.cursor/mcp.json` for compatibility,
  with `config.toml` winning.
- **Claude Desktop** starts only stdio entries; an HTTP Spec is bridged as
  `npx -y mcp-remote <url>` with each header as an `--header` argument.
- **ZCode** is HTTP-only and silently drops `command`/`args`; a stdio run is
  skipped with a warning.
- **Kiro** requires HTTPS for remote servers and accepts plain HTTP only on
  loopback. Kimi and Kiro schema flavors such as `flavor=moonshot` or
  `flavor=bedrock` belong in the full URL.
- **IBM Bob** pins `protocolNegotiation: legacy`.
- **Copilot CLI** writes `tools: ["*"]`, and `--tool-mode native` adds
  `deferTools: "never"`.
- **Factory Droid** expands `${VAR}` only in headers, so `--token-env-var`
  becomes a variable reference.
- **Prime Agent** only lists a server with an OAuth grant or a
  `bearerTokenEnvVar` whose variable is set; the key is camelCase.
- **Muse** always writes `schema_version: 1` and refuses a file holding both
  `mcpServers` and `mcp_servers`.
- **Swival** walks up to the nearest directory holding `.git` or
  `swival.toml` and writes `.swival/mcp.json`.
- **Zed** uses top-level `context_servers`.

## Merge and safety rules

- A file that is not valid JSON, JSONC, or TOML is preserved untouched and
  reported as a warning.
- An existing entry is left alone unless `--force` is passed or it matches a
  known legacy template. A differing entry exits 0 and reports
  `kept a different existing entry ... pass --force to overwrite`, naming only
  the config label and path so header values and tokens never appear.
- Equality compares decoded values regardless of key order or numeric type, so
  an equal JSON or TOML entry reports `already current`.
- Removing the managed server prunes empty tables and nested maps and drops the
  config file when nothing remains; directories stay.
- Writes use a `.mcpinstall-*.tmp` temporary file and rename, so a crash
  cannot leave half-written config.
- JSONC comments and trailing commas do not survive a rewrite; output is strict
  JSON.
- `--dry-run` computes the same paths and warnings without writing.

## Guidance destinations

See the table in `SKILL.md` or the harness files:

| Harness file | Project | Global |
| --- | --- | --- |
| `claude.md` | `.claude/CLAUDE.md` | `~/.claude/CLAUDE.md` |
| `cursor.md` | `.cursor/rules/<marker>.mdc` | `~/.cursor/rules/<marker>.mdc` |
| `copilot.md` | `.github/copilot-instructions.md` | `~/.copilot/copilot-instructions.md` |
| `copilot-jetbrains.md` | `.github/copilot-instructions.md` | `$XDG_CONFIG_HOME/github-copilot/global-copilot-instructions.md` (fallback `~/.config/github-copilot/intellij/global-copilot-instructions.md` or `%LOCALAPPDATA%\github-copilot\intellij\global-copilot-instructions.md`) |
| `codex.md` | `AGENTS.md` | `~/.codex/AGENTS.md` |
| `opencode.md` | `AGENTS.md` | `~/.config/opencode/AGENTS.md` |

Unknown harness stems fall back to `.<harness>/instructions.md`.

## Agent Skills roots

`--agent` takes a comma-separated list or `all`. `both` selects `claude`
and `agents`. Aliases include `claude-code`, `github-copilot`,
`grok-build`, `grok-cli`, `grok-tui`, `grok-desktop`,
`grok-build-desktop`, and `devin-cli`.

| Agent | Project root | Global root |
| --- | --- | --- |
| `claude` | `.claude/skills` | `$CLAUDE_CONFIG_DIR/skills`, else `~/.claude/skills` |
| `agents` | `.agents/skills` | `~/.agents/skills` |
| `cursor` | `.cursor/skills` | `~/.cursor/skills` |
| `devin` | `.devin/skills` | `%APPDATA%/devin/skills` on Windows, else `~/.devin/skills` |
| `grok` | `.grok/skills` | `$GROK_HOME/skills`, else `~/.grok/skills` |
| `copilot-cli` | `.github/skills` | `$COPILOT_HOME/skills`, else `~/.copilot/skills` |
| `hermes` | `.hermes/skills` | `~/.hermes/skills` |

`install-skills` writes only `<root>/<Name>/SKILL.md` with the ownership
marker after frontmatter; supporting skill files are not copied by this
module. A same-named unmarked skill is refused unless `--force` is passed.

## Lifecycle hooks

`--agent` takes an MCP host name, comma-separated list, or `all`. The hook
matrix is separate from MCP hosts.

| Agent | Scopes | Configuration | Shape |
| --- | --- | --- | --- |
| `claude` | project, global | `.claude/settings.local.json` at repo root; `$CLAUDE_CONFIG_DIR/settings.json` or `~/.claude/settings.json` | nested `hooks` map |
| `codex` | global | `$CODEX_HOME/hooks.json` or `~/.codex/hooks.json` | nested `hooks` map |
| `cursor` | global | `~/.cursor/hooks.json` | flat `hooks` map with `version: 1` |
| `gemini` | global | `~/.gemini/settings.json` | nested `hooks` map |
| `antigravity` | global | `~/.gemini/config/hooks.json` | named group; nested tool events, flat lifecycle events |
| `grok` | global | `$GROK_HOME/hooks/<marker>.json` or `~/.grok/hooks/<marker>.json` | nested `hooks` map |
| `devin` | global | `~/.devin/hooks.v1.json` | event map at root |
| `command-code` | global | `~/.commandcode/settings.json` | nested `hooks` map without matchers |
| `copilot-cli` | global | `$COPILOT_HOME/hooks/<marker>.json` or `~/.copilot/hooks/<marker>.json` | flat `hooks` map with `version: 1` |
| `droid` | global | `~/.factory/hooks.json` | event map at root |
| `muse` | global | `$XDG_CONFIG_HOME/muse/settings.json` or `~/.config/muse/settings.json` | nested `hooks` map plus `schema_version` |
| `codebuddy` | global | `~/.codebuddy/settings.json` | nested `hooks` map |
| `ibm-bob` | global | `~/.bob/settings/settings.json` | nested `hooks` map |
| `zero` | global | `$XDG_CONFIG_HOME/zero/hooks.json` or `~/.config/zero/hooks.json` | exec-form `hooks` array |
| `zcode` | global | `~/.zcode/cli/config.json` | `hooks.events` with `process` entries |
| `kimi` | global | `$KIMI_CODE_HOME/config.toml` or `~/.kimi-code/config.toml` | `[[hooks]]` tables |
| `kiro` | global | `$KIRO_HOME/hooks/<marker>.json` or `~/.kiro/hooks/<marker>.json` | versioned `v1` registration |

Only Claude Code has a project-level hook file; `--scope project` writes it
and reports global-only hosts as skipped.

Hosts that do not accept a plain hook config are not in the hooks matrix:
`opencode`/`opencode2` (generated TypeScript plugin), `omp`/`pi`
(generated TypeScript extension), `openclaw` (plugin package), `hermes`/
`pool` (print-only YAML), `kiro-v2` (per-agent configs; use `kiro`), and
`dsh` (no lifecycle hook configuration).

Compaction is split: `pre-compact` targets hosts that fire before compaction,
and `post-compact` targets Devin's `PostCompaction`. Set both when one Spec
serves both kinds of host; unsupported events are skipped with a warning.

Shell-form hosts require `HookMarker` (default `Marker`) somewhere in every
command. Zero, ZCode, and Kiro have no command marker field, so their generated
id/name/status message is prefixed with it. `Args` are appended to shell-form
commands and stored separately for Zero/ZCode. Dedicated hook files are removed
when their last managed entry is gone; shared settings keep unrelated keys.
