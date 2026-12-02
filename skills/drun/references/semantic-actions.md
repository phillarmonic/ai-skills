# Semantic actions worth knowing

Read this when touching files, structured config values, changelogs, project
versions, or git remotes — drun has structured statements that beat shelling
out. These are the ones used most across our repos:

```drun
# Files and folders
copy "env.example" to ".env"
create folder "caddy_data"
create temp dir as $workspace
write "console.log('ok');" to file "app.js" with mode "0644"
create symlink "app.js" at "current.js"
readlink "current.js" as $target
if file ".env" not exists:
if folder "build" is empty:
if path "current.js" is a symlink:
if file "./a.json" not matches file "./b.json":

# Structured file values (property, json, yaml, toml, regex match)
get property "pluginVersion" from "gradle.properties" as $plugin_version
update property "pluginVersion" in "gradle.properties" to "{$version}" or fail
get json "/version" from "package.json" as $package_version
update json "/version" in "package.json" to "{$version}" or add as string
get yaml "chart.appVersion" from "Chart.yaml" as $chart_version
get toml "package.version" from "Cargo.toml" as $crate_version
update toml "project.version" in "pyproject.toml" to "{$version}" or fail
update match "(?m)^VERSION=(?P<value>[^\r\n]+)$" in "VERSION.txt" to "{$version}" or fail

# Project and changelog bookkeeping
check project version equals "{$plugin_version}"
update project version to "{$version}"
promote changelog "CHANGELOG.md" to version "{$version}"
# pin the date instead of today:
promote changelog "CHANGELOG.md" to version "{$version}" on "2026-09-01"
# re-running for a version that already has a section merges new entries into it

# Git/SCM: declare an alias in the project block, then reference it
#   scm:
#     git:
#       github:
#         my-repo:
#           default: https
#           https: "https://github.com/org/repo.git"
#           ssh: "git@github.com:org/repo.git"
git ensure $version is newer than latest version from my-repo

# Docker and git object operations (alternative to raw shell)
docker build image "myapp:latest" from "Dockerfile"
docker tag image "myapp:latest" as "myapp:dev"
docker push image "myapp:latest" to "ghcr.io/company"
docker compose up
git create branch "feat/x"
git checkout branch "feat/x"
git add files "."
git commit changes with message "wip"
git push to remote "origin" branch "feat/x"
git create tag "v1.0.0"
git show current branch

# Downloads with progress, permissions, and auth
download "https://example.com/install.sh" to ".downloads/install.sh" allow overwrite
download "https://api.github.com/zen" to "zen.txt" with auth bearer "{secret('gh_token')}" allow overwrite timeout "60s"

# Open a URL or file in the OS default handler (requires a trusted folder)
open url "https://example.com/docs"
open url "./coverage/index.html"
```

## Scratch files, symlinks, and modes

`create temp dir as $workspace` makes a unique directory for the run and assigns
its path to the variable. Drun deletes it when the run ends, after the
`on drun teardown` hooks, and a `call task` callee shares the same tracker, so
the task does not need its own cleanup.

`write` and `append` accept `with mode "<octal>"`; the default is `0600`. The
content literal may span several lines:

```drun
write "line one
line two" to file "notes.txt" with mode "0644"
```

`create symlink "<target>" at "<link>"` stores the target exactly as written
and replaces an existing symlink. It refuses to replace a regular file or
directory, so a typo cannot unlink real data. `readlink "<link>" as $target`
reads the stored target without following it, so a dangling link still reports
what it points at. Pair them with the condition:

```drun
if path "bin/app.jar" is a symlink:
  readlink "bin/app.jar" as $target
  info "already linked to {$target}"
else:
  create symlink "releases/current/app.jar" at "bin/app.jar"
```

`path "<link>" is a symlink` uses Lstat: a dangling link still counts, and a
regular file at the same path does not.

## Opening things and folder trust

`open url` refuses to launch anything from a folder that is not trusted on this
machine. Trust it once with `xdrun cmd:trust` (or `xdrun cmd:trust /path/to`) and
revoke with `xdrun cmd:untrust`; trust is stored in `~/.drun/trusted.yml` and a
trusted parent covers its children. On a headless host, over SSH, or in CI it
prints the target instead of failing, and a dry run skips the check entirely.

## Structured file values

Every format supports `get`, `check` and `update`:

```text
get <format> <selector> from <file> as <variable>
check <format> <selector> in <file> (equals <value> | differs from <value>)
update <format> <selector> in <file> to <value> (or fail | or add [as string|number|boolean])
```

| Format | Selector | Missing key |
| --- | --- | --- |
| `property` | exact key | `or add` adds a string |
| `json` | RFC 6901 pointer, object members | `or add as ...` |
| `yaml` | dot-separated mapping path | `or add as ...` |
| `toml` | TOML dotted key | `or add as ...` |
| `match` | Go regex with one `value` capture | `or fail` only |

`property`, `json` and `match` edit in place and keep the surrounding bytes.
`yaml` and `toml` decode the document and write it back through a serializer,
so comments and the original layout are lost: TOML comes back with tables and
keys sorted, single quotes, and arrays collapsed onto one line. Both are fine
for a version bump, but expect a formatting diff on the first write.

A `match` pattern has to match exactly once; the statement fails when it matches
zero or several times, so a table-blind pattern is brittle next to a structured
selector.

## Shell configuration

A project can pin the shell per OS (executable, args, extra environment) —
useful when tasks assume zsh/bash features:

```drun
project "example" version "1.0":
  shell config:
    linux:
      executable: "/bin/zsh"
      args:
        - "-l"
      environment:
        TERM: "xterm-256color"
```

Upstream examples: `examples/12-simple-file-ops.drun`,
`examples/23-docker-actions.drun`, `examples/24-git-actions.drun`,
`examples/30-shell-customization.drun`, `examples/47-download-complete.drun`,
`examples/74-file-values.drun`, `examples/75-changelog-promotion.drun`,
`examples/76-open-url.drun`.

Shell-related modifiers:

- `run "! go list -deps ./cmd/app | rg '^bad/import/'"` — because `run`
  executes through the shell, a leading `!` is POSIX negation: the step passes
  when the command fails. Handy for boundary and absence checks.
- `use workdir "docs"` scopes a task to a subdirectory instead of `cd`.
- `run "pnpm run test:watch" attached` gives the command the terminal (stdin,
  TTY) — use for watchers, shells, and anything interactive; only with
  single-line `run`.
- `run "npm run build" timeout "10m"` bounds one command. `run`, `exec`, and
  `shell` all accept it, and a multiline script declares it on the header line
  (`run timeout "30s":`). At the limit the child is killed and the task fails
  with `command timed out after 10m`; a command that finishes sooner is
  untouched.
- `run "apt-get install -y jq" with sudo` escalates exactly that command, never
  the task. It combines with `attached` and `timeout` in any order and is only
  valid on `run`. Without `attached`, drun runs `sudo -n`, so a password prompt
  fails immediately with a message naming both remedies: add `attached` to let
  sudo prompt, or grant a `NOPASSWD` rule for that command. A CI run has no
  terminal, so give it the rule instead of making the pipeline interactive.

Upstream examples: `examples/12-simple-file-ops.drun`,
`examples/74-file-values.drun`, `examples/75-changelog-promotion.drun`.
