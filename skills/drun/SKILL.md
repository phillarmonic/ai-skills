---
name: drun
description: >-
  Drun is the automation language (spec files end in `.drun`, usually
  `.drun/spec.drun`); `xdrun` is its CLI, so commands are `xdrun <task>`,
  never `drun <task>`. Use whenever the user mentions drun, xdrun,
  a drun spec, a drun file, a drun task, `.drun/spec.drun`, or anything under
  `.drun/`; asks to add, create, edit, rename, remove, run, list, or debug a
  task in drun or in the drun spec; types an `xdrun <task>` command; or asks
  to add, change, or run a project task in a repository that has a `.drun/`
  directory, whatever the command behind it. Covers writing tasks and steps
  (`run`, `run ... attached`, `exec`, helper scripts), parameters,
  `call task ... with`, interpolation, built-ins, control flow, platforms,
  environment detection, confirm/prompt input, tool provisioning, lifecycle
  hooks, CI mode, and setup-drun.
metadata:
  version: "1.0.4"
---

# drun

Use this skill the moment drun, xdrun, or a `.drun` path appears — the spec,
its scripts, a command line — and for any request to add, change, or run a
repository task, whatever the command behind it.

**Language vs. CLI.** Drun is a fluent automation language; its files end in
`.drun` (the main one is `.drun/spec.drun`). `xdrun` ("execute drun") is the
CLI that runs it. Write tasks in drun, run them with `xdrun`:

- Right: `xdrun build`, `xdrun --list`, `xdrun --init`
- Wrong: `drun build`, `drun --list`, "the xdrun file", "an xdrun spec"

Prefer readable specs that make intent obvious at a glance.

## What to know first

- Main spec location: `.drun/spec.drun`
- Initialize a repo: `xdrun --init`
- List tasks: `xdrun --list`
- Run a task: `xdrun <task>`
- Pass task parameters as `key=value`, for example
  `xdrun deploy environment=production`
- Keep CLI behavior flags separate, for example
  `xdrun deploy environment=production --dry-run`
- Upstream docs and examples: https://github.com/phillarmonic/drun

## CI environments

Run the same tasks on a runner with
[`phillarmonic/setup-drun`](https://github.com/phillarmonic/setup-drun):

```yaml
- uses: phillarmonic/setup-drun@v2
  with:
    version: v2   # default: latest; also accepts a full tag such as v2.32.0
- run: xdrun ci
```

The action downloads the prebuilt release binary for the runner's OS and
architecture, caches it, and puts `xdrun` on `PATH`. It exposes `version`,
`path`, and `cache-hit`. It fetches the release `SHA256SUMS` and fails on a
missing entry or a mismatch; releases older than v2.33.0 predate the asset and
install with a warning. Pair it with `mode "ci"` so the step's log carries the
per-step summary and nothing else.

## Recommended workflow

1. Read the existing drun file before making changes.
2. If there is no spec yet, initialize one with `xdrun --init`.
3. Use `xdrun --list` to inspect task names instead of guessing.
4. For platform-specific workflows, prefer separate declarations with
   `@platform(...)` instead of mixing OS branches into one task when behavior
   differs substantially.
5. Use canonical platform names in new specs: `linux`, `mac`, `windows`.
   Legacy `darwin` still parses, but prefer `mac` in new code and examples.
6. If a task family includes both platform-tagged variants and one unannotated
   task, drun resolves the exact platform variant first and uses the
   unannotated task as the fallback.
7. When adding hard dependencies, declare them with `requires tools:`.
8. Prefer small, readable tasks that explain intent with `means`, `info`, and
   `step`.
9. For AI-driven CI or noisy checks, prefer `mode "ci"` so successful shell
   stdout/stderr stays buffered and only failure output is emitted. The run then
   ends with a per-step verdict summary (`STEP=... STATUS=passed|failed`); see
   `references/ci-mode.md`.
10. After editing a spec, run the narrowest relevant `xdrun` command to verify.

## Adding or changing a task

The most common request is a one-liner — "add a task that runs X" — so work it
in this order:

1. Read `.drun/spec.drun` and run `xdrun --list` before writing anything. Match
   the naming, quoting, and narration style the spec already uses.
2. Copy the shape of a nearby task (its `run` step, `requires tools:`, or
   `call task`) instead of inventing a new structure.
3. Give the task a `means "..."` sentence; add `step`/`info` only where they
   tell the reader something they cannot see.
4. Pick the step form by how the command behaves:

   - Non-interactive command that exits on its own: `run "..."`.
   - Anything that keeps the terminal — a program driven by keystrokes, a
     long-running process, an interactive session: `run "..." attached`.
   - A program the shell would mangle (odd quoting, no shell features wanted):
     `exec "..."`.
   - Shell logic longer than a line or two: a script in `.drun/scripts/*.sh`
     called by a one-line `run`.

5. Verify with the narrowest command: `xdrun <task> --dry-run` first, then a
   real run when it is safe and terminates.
6. Keep terminal-driven tasks out of `default` and out of `ci`. A task that
   never hands the run back blocks it, so it belongs in its own task that the
   person invokes directly.

A task that needs the terminal typically looks like this:

```drun
task "dev" means "Run the project locally":
  requires tools:
    npm
  run "npm run dev" attached
```

## Calling tasks and passing arguments

Use `call task` to compose tasks instead of duplicating steps:

```drun
call task setup                                    # single word / snake_case, unquoted
call task "run-tests"                              # quote kebab-case, spaces, special chars
call task "run-tests" with test_type="unit"
call task fuzz with iterations=100                 # bare numbers are fine
call task "deploy" with environment="prod" replicas=3
```

Rules for `with` arguments (these are the ones that bite):

- All `key=value` pairs go on the same line as the call, space-separated.
- Values must be **double-quoted strings or bare numbers** — nothing else.
  `with env=prod`, `with env=$env`, `with env={$env}`, and `with env='prod'`
  are all parse errors.
- `with` values are **not** evaluated at the call site. They are stored raw
  and interpolated lazily, in the **callee's** context, when the called task
  uses `{$param}`.
- The callee inherits the caller's `set` variables, but **not** the caller's
  parameters. So `with env="{$environment}"` fails at runtime with
  `undefined variable: {$environment}` when `$environment` is a caller
  `given`/`requires` parameter. Forward parameters through a `set` variable
  first — this is the canonical pattern:

  ```drun
  task "caller":
    requires $environment
    set $env to "{$environment}"          # resolves in the caller's context
    call task "deploy" with environment="{$env}"
  ```

- The same applies to ternary, `if/then/else`, and `secret(...)` inside a
  `with` value: they resolve in the callee's context, so compute them with
  `set` in the caller first, then pass `with flag="{$flag}"`.
- Constraint validation on the callee's parameter (`from [...]`,
  `matching pattern`, ranges) sees the **raw, un-interpolated** value, so an
  interpolated `with` value like `with env="{$env}"` fails a constrained
  parameter even when the resolved value would be valid. Prefer validating in
  the caller, or pass literal values into constrained parameters.
- Bare numbers arrive as strings; declare `as number` on the callee's
  parameter when numeric validation matters.
- Passed values override `given $x defaults to ...`. A missing `requires $x`
  fails at runtime with `required parameter 'x' not provided`.
- Undeclared `with` keys are silently ignored. When a value "doesn't take",
  check the callee's `given`/`requires` parameter names for a mismatch.
- Variables set inside the called task propagate back into the caller.
- `depends on a, b` runs the listed tasks first; comma-separated dependencies
  may run in parallel, while `depends on build then publish` asks for sequential
  execution. It takes no arguments, so use `call task` when you need to pass
  values.

Ordering note: compute values with `set` **before** the call, not after —
this is also the required order for parameter forwarding:

```drun
set $tag to "v1"
call task deploy with environment="prod" tag="{$tag}"
```

(On drun ≤ 2.28.0 there is also a parser bug: a `set $x to ...` statement on
the line immediately after a `call task ... with ...` is consumed as another
parameter name and fails with `expected '=' after parameter name`. Fixed in
later releases; the `set`-before-`call` order avoids it on every version.)

CLI parity: `xdrun deploy environment=prod replicas=5` is the shell equivalent
of `with environment="prod" replicas=5`. Keep behavior flags after the
`key=value` args: `xdrun deploy environment=prod --dry-run`.

Useful examples in the upstream repo:

- `examples/46-task-calling.drun`
- `examples/53-code-reuse-demo.drun`

## Interpolation and variables

- Task and project variables commonly use `{$name}` inside strings.
- Environment variables use shell-style syntax such as `${USER}` or
  `${HOME:-/tmp}`.
- Conditional interpolation supports ternary and `if/then/else`, for example
  `{$debug ? '--debug' : ''}` or
  `{if $environment is 'production' then 'prod.yml' else 'dev.yml'}`.
- Secrets can be read with `secret(...)`, for example `{secret('api_key')}` or
  `{secret('webhook_url', 'https://default.example')}`; for managing secrets
  from tasks see `references/secrets.md`.
- Undefined drun variables are strict by default. Prefer
  `requires $name` or `given $name defaults to ...`.
- If an expression is hard to scan inline, compute it with
  `set $name to "..."` first.
- Multi-line `run "..."` strings support interpolation and are often cleaner
  than one huge shell line. For multi-command scripts there is also a block
  form, plus a capture variant that stores stdout in a variable:

  ```drun
  run:
    echo "first command"
    echo "second command"

  capture from shell "git rev-parse --short HEAD" as $commit
  info "commit: {$commit}"
  ```

Useful examples in the upstream repo:

- `examples/03-interpolation.drun`
- `examples/51-env-var-interpolation.drun`
- `examples/52-conditional-interpolation.drun`
- `examples/62-secrets-interpolation.drun`
- `examples/63-multiline-strings.drun`
- `examples/29-multiline-shell-commands.drun`

## Running commands and interactivity

`run "..."` executes detached from the terminal by default — no stdin, no TTY.
If the command expects any interaction — keystrokes, prompts, a screen it
paints, a session it holds open — it must run in attached mode:

```drun
run "a shell command that will require interacting with" attached
```

Without `attached`, an interactive command will hang or fail waiting for input
that can never arrive. Attached mode works only with single-line `run`.

`exec "program"` is the escape hatch when the shell itself is the problem: it
runs the program directly instead of through shell command parsing, so pipes,
globs and a leading `!` negation do not apply.

## Interactive prompts and confirmations

Native statements for asking the person running a task — no shell and no
`attached` mode needed:

```drun
confirm "Deploy to production?"                    # gate: a "no" stops the run (exit 0)
confirm "Run database migrations?" as $migrate     # stores "true" / "false"
confirm "Delete build cache?" defaults to "no"     # empty answer or no TTY -> "no"
confirm "Continue?" defaults to "yes" as $go
prompt "Which environment?" as $environment
prompt "Release notes?" defaults to "n/a" as $notes
```

Rules:

- Both statements need the quoted question first; the optional clauses come in
  order `defaults to <value>`, then `as $var`. Questions and defaults
  interpolate `{$var}` like any other string.
- `confirm` without `as $var` is a **gate**: answering no ends the run
  gracefully with exit code 0 and later statements don't execute. With
  `as $var` the answer is stored using drun's string-boolean convention —
  `"true"` or `"false"` — and never aborts, so branch on it with
  `if $migrate is "true":`.
- `prompt` stores the raw typed answer and requires `as $var`.
- A `confirm` declared default must be a yes/no answer (quoted or bare);
  `prompt` defaults are free text.
- On a real terminal drun renders `❓ <question> [y/N]` (`[Y/n]` when the
  default is yes) and accepts y/yes/n/no case-insensitively; an empty line
  takes the declared default.
- Off a terminal — CI, no TTY, piped stdin, agents — drun **never blocks**: it
  resolves the declared default, then the global `--yes`/`-y`/`--no`
  assumption, and otherwise fails with a clear error telling you to add
  `defaults to` or pass a flag. (Interactive shell programs still need
  `run "..." attached`; these statements handle the fallback themselves.)
- `--yes`/`-y`/`--no` answer every statement without prompting, even on a TTY.
  `--dry-run` prints `[DRY RUN] would ask: "<question>"` and resolves
  deterministically without asking.

Compose them with `if`/`when`, loops, and `call task` like any statement. See
`references/interactive-input.md` for the full resolution order and traps.
Example: `examples/77-confirmations.drun`.

## Tool checks

Prefer declarative requirements when a task depends on a binary or minimum
version:

```drun
project "example" version "1.0":
  requires tools:
    go >= "1.21"
    docker
```

Task-level checks are also valid:

```drun
task "test" means "Run the test suite":
  requires tools:
    go
  run "go test ./..."
```

To have drun auto-install missing tools instead of failing, add `provision` —
see `references/tool-provisioning.md`.

## House conventions

Patterns that repeat across Phillarmonic specs — follow them in our repos:

- A `default` task that prints `info "Available tasks: {available tasks(', ')}"`.
- A `ci` task in `mode "ci"` that narrates with `step` and orchestrates one
  `call task` per check (`vuln`, `lint`, `test`, `sec`, ...). Keep the
  individual checks as their own tasks so they can run standalone.
- Shell logic longer than a line or two lives in `.drun/scripts/*.sh` and the
  task does `run ".drun/scripts/ci-postgres.sh {$port}"`.
- Release tasks (`prepare-release`) chain: `requires $version matching
  semver_optional_v` → preflight checks → `call task ci` →
  `promote changelog` → `update project version to`.
- `xdrun ci --task-mode=normal` overrides buffering at runtime when you need
  to watch a ci-mode task stream; `--task-mode=ci` does the reverse.
- A ci run that used `step` ends with a per-step verdict: one
  `STEP=<slug> STATUS=passed|failed DURATION_MS=...` line per step plus a
  `CI_STATUS=` line aggregating the run. Tune it with `--ci-summary=json` for a
  single machine-readable line carrying `task`, `status`, `duration_ms` and a
  `steps` array (`step`, optional `label`, `status`, `duration_ms`), or
  `--ci-summary=off` to leave only the banners and the exit code. Details in
  `references/ci-mode.md`.

## Writing good specs

- Keep the file readable at a glance.
- Prefer task names that match user intent.
- For the same user-facing workflow across platforms, use duplicate task names
  with disjoint `@platform(...)` annotations so `xdrun <task>` resolves the
  correct variant.
- A task family may include one unannotated task as fallback when no
  platform-specific variant matches.
- Use `given $name defaults to ...` for optional parameters.
- Use `requires $name` for values that must be supplied at runtime.
- Prefer interpolation for task inputs and shell env expansion for true process
  environment values.
- For complex command assembly, compute intermediate values with `set` before
  the `run` step.
- Use `call task ... with key="value"` instead of duplicating steps; see
  "Calling tasks and passing arguments" for the strict value rules.
- Use `mode "ci"` for noisy validation when you want to save output tokens on
  success.
- Keep shell commands explicit inside `run "..."`.

## Lifecycle basics

- Bootstrap with `xdrun --init`.
- Treat `.drun/spec.drun` as the source of truth for project automation.
- Use `xdrun --list` to discover available workflows.
- `mode "ci"` buffers normal shell stdout/stderr and only prints that buffer
  when a command fails; the run then ends with a per-step summary unless
  `--ci-summary=off` is passed.
- Validate with targeted runs such as `xdrun test` or
  `xdrun build --dry-run`.

## Example starter spec

```drun
version: 2.0

project "example" version "1.0":
  requires tools:
    go

task "default" means "Show available automation":
  info "Run xdrun --list to inspect tasks"

task "test" means "Run tests":
  run "go test ./..."

@platform("linux", "mac")
task "shell" means "Open a Unix shell":
  run "bash" attached

@platform("windows")
task "shell" means "Open PowerShell":
  run "pwsh.exe" attached

task "ci" mode "ci" means "Run noisy checks with buffered output":
  step "Tests"
  run "go test ./..."
```

## Deep references

Load these only when the task touches their topic — each file starts with the
traps to know before writing code:

- `references/parameters.md` — typed parameters, pattern macros
  (`semver_optional_v`, `docker_tag`, ...), `defaults to empty` and boolean
  idioms, validation traps.
- `references/builtins-and-transforms.md` — built-in function table, pipe
  transforms, `let`/`set`/`transform`, and the two `capture` syntaxes
  (shell-capture vs. evaluated expression; `now` epoch seconds).
- `references/control-flow.md` — `for each` loops (comma/whitespace string
  splitting), filters, matrices, `in parallel`, the real range/line/
  pattern-match loop forms, and which operators `if`/`when` accept.
- `references/lifecycle-hooks.md` — `on drun setup/teardown`,
  `before/after any task`; their failure semantics and the timer recipe.
- `references/detection.md` — `if <tool> is available`, `detect project
  type`, `when in ci/local/production/staging environment`.
- `references/network-actions.md` — `ping`, `test connection`,
  `wait for service ... to be ready`, HTTP verbs.
- `references/semantic-actions.md` — file values (`property`, `json`, `yaml`,
  `toml`, `match`), `create temp dir`, `create symlink`/`readlink`, `with
  mode`, changelog and project-version statements, SCM aliases, `use workdir`,
  `attached`, `timeout`, `with sudo`, `!` negation.
- `references/tool-provisioning.md` — `provision`, version ranges,
  provisioning catalogs, `from tasks:` inheritance.
- `references/progress-timers.md` — progress indicators and named timers.
- `references/git-policy.md` — `git policy:` blocks and drun-managed git
  hooks (`xdrun cmd:hook install`).
- `references/code-reuse.md` — includes (local, `github:`, HTTPS, drunhub),
  namespaces, `use snippet`, project-level `parameter`, `$params.*`.
- `references/secrets.md` — `secret(...)` interpolation, `secret
  set/exists/list/delete`, namespaces.
- `references/error-handling.md` — `try`/`catch as $e`/`finally`, `throw`,
  typed catches, `rethrow`, and where `ignore` actually works.
- `references/orchestration.md` — `service` blocks with health checks,
  compose, repository cloning, and the generated start/stop/health tasks.
- `references/interactive-input.md` — `confirm` gates and `prompt` input:
  surface forms, non-interactive/CI resolution, `--yes`/`--no` and dry-run
  behavior, and traps (gate vs. `as $var`, `try`/`catch` interaction).
- `references/ci-mode.md` — `mode "ci"` buffering, the per-step summary
  (`STEP=`/`CI_STATUS=`), and `--ci-summary=text|json|off`.
