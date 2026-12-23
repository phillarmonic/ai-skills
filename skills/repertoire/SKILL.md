---
name: repertoire
description: >-
  Install, declare, update, remove, create, and troubleshoot portable AI agent
  skills with the Repertoire CLI. Use whenever Repertoire comes up, even in
  passing, and whenever the work touches the skills an agent loads: finding,
  adding, writing, editing, refreshing, sharing, or removing them; setting them
  up on a new machine, project, CI job, or agent; keeping a team on the same
  set; checking where one came from or whether it was edited; or working out
  why one is missing, outdated, broken, or not loading. Also use it before
  changing a skill catalog or files in an installed skills folder. Go by
  intent, not exact wording. A user's "repertoire" is normally their catalogs
  and installed skills, not the CLI. Covers repertoire.yaml, repertoire.lock.json,
  .repertoire.yaml, private catalogs, project/global installs, agent targets,
  bootstrap, sync, doctor, show, variants, hooks, overrides, loose catalogs,
  trust and signatures, manifest validation, and URL/path installs.
metadata:
  version: "1.4.0"
---

# Repertoire

Repertoire is a package manager for agent skills: named catalogs, a lock with
content digests, and a manifest you commit so every laptop and CI job gets the
same skills. It never overwrites edits you made by hand and never phones home.

Use it to manage portable `SKILL.md` packages across Codex, Claude Code,
Cursor, Gemini CLI, Windsurf, Cline, Roo Code, Kiro, Junie, Kimi Code,
OpenCode, GitHub Copilot, OpenClaw, and shared `.agents` setups.

## Establish context

Confirm the executable and inspect existing state before making changes:

```bash
repertoire --version
repertoire list
repertoire catalog list
```

Commands default to user-global scope and install into home-directory skill
roots. Use `--project` when a skill should live in the current Git worktree.
`--global` makes the default explicit. Never combine `--project` and
`--global`.

Shell completion suggests catalogs Repertoire already knows (built-in, global
and project registrations, bootstrap catalogs, lock sources, and cached
remotes), including source URLs for `catalog add`. Prefer tab-completing those
known catalogs instead of inventing catalog names. Where a command accepts a
comma-separated list, completion continues after the comma.

Use Repertoire commands instead of manually editing generated
`repertoire.lock.json` files or managed skill copies.

## Discover and select skills

List visible definitions:

```bash
repertoire list --available
repertoire list --available --catalog phillarmonic
```

`list --available` refreshes visible catalog caches before reading manifests, so
newly published tracking-branch skills should appear without a separate catalog
update.

The official `phillarmonic` catalog is built in and does not need registration.
An unqualified skill name works when exactly one visible catalog defines it:

```bash
repertoire add zensical
```

If multiple catalogs define the name, Repertoire lists every matching catalog
and source. Do not choose silently; repeat the command with the catalog the user
intends:

```bash
repertoire add zensical --catalog phillarmonic
```

## Install skills

Use `add` to install a skill and declare it as a requirement:

```bash
repertoire add zensical --target codex
repertoire add github.com/phillarmonic/ai-skills/zensical --target codex
repertoire add zensical --target codex --target claude
repertoire add zensical --target all
repertoire --project add graphify --target codex --with-hooks
```

`add` accepts several skills at once: comma-separated names, multiple
arguments, or quoted glob patterns matched against the skills offered by the
visible catalogs. A pattern that matches nothing is an error. Always quote
globs (unquoted, zsh aborts with `no matches found` before Repertoire runs):

```bash
repertoire add zensical,zensical-glossary --target all
repertoire add "product-*" --target all
```

Prefer source-qualified IDs (`github.com/phillarmonic/ai-skills/zensical`) when
a short name could be ambiguous. For catalog skill keys that intentionally
qualify a generic name, use owner-prefixed kebab-case names such as
`phillarmonkey-code`.
This is especially useful for broad action skills such as `code`, `review`,
`docs`, or `test`, where the owner-prefixed key tells agents which behavior
definition they should apply.

Use `install <skill>` for a one-off tracked installation when the skill is not
declared. With no skill name, `install` installs or repairs every declared
requirement:

```bash
repertoire install zensical --target agents
repertoire install zensical,graphify --target agents
repertoire install github.com/phillarmonic/ai-skills/zensical --target agents
repertoire install
repertoire install --target all
```

The same comma-list rule applies to `update`, `remove`, `show`, `stub list`,
`stub get`, `catalog update`, and `catalog remove`.

Without `--target`, Repertoire detects existing agent configuration or skill
directories. Use `--target all` only when copies should be created for every
supported target even if its directory does not yet exist. Pass `--project` to
install into the Git worktree instead of the home directory.

Catalogs may provide always-on project instructions plus optional managed hooks
and integrations. Repertoire installs `instructions:` artifacts unconditionally.
For the optional `artifacts:` channel, interactive `add` prompts before
installing, and noninteractive commands skip it unless `--with-hooks` is
present. Use `--no-hooks` to suppress or remove the optional artifacts.
Repertoire copies hook data but does not execute hooks during installation.

## Install from a repository without a manifest

A Git URL, `owner/repo` GitHub shorthand, or local path is a catalog source.
`add` registers it in the selected scope (name from the repo basename, or
`--name`) and installs every skill it offers. Repeat `--skill` or append
`/<skill>` (or a GitHub `/tree/<ref>/<path>` tail) to install a subset:

```bash
repertoire add /path/to/agent-skills --target agents
repertoire add https://github.com/example/agent-skills.git --name company --skill code-reviewer
repertoire add github.com/example/agent-skills/code-reviewer --target all
```

Short names and source-qualified IDs still resolve first. `add zensical` and
`add github.com/phillarmonic/ai-skills/zensical` are unchanged. If the derived
catalog name is already used by a different source, pass `--name`.

A source with no `repertoire.yaml` (or with a file that has no `catalog:`
section) is a loose catalog. Repertoire walks up to four directory levels for
valid `SKILL.md` packages, synthesizes the catalog in memory, and marks the
source `(loose)` in `catalog list` and `list --available`. Duplicate frontmatter
names across discovered directories are an error. Pass `--name` when the
directory basename is not a valid catalog name.

Loose catalogs install and lock like any other source. They cannot declare
variants, instructions, hooks, or stubs. Write a real `repertoire.yaml`
(`repertoire catalog init` is the starting point) when those features are
needed.

## Start a project (init)

From a Git worktree, write a starter project manifest without installing:

```bash
repertoire init
```

The file lists every built-in `phillarmonic` skill with source-qualified IDs
and `scope: global`. Edit it, then run `repertoire bootstrap`. If `skills`
already exist, `init` refuses unless you pass `--force`. `--force` replaces the
`skills` section and leaves `catalogs` and `requirements` in place.
`--global` is rejected; this command is project-only.

## Scaffold a catalog (catalog init)

Write a catalog `repertoire.yaml` and placeholder `SKILL.md` files into the
current directory. It does not run Git:

```bash
repertoire catalog init company --skill code-reviewer --skill shared-helpers
```

Omit `[name]` to derive the catalog name from the directory basename
(lower-case kebab). Omit `--skill` to create one example skill named
`<name>-example`. An existing `repertoire.yaml` is refused unless you pass
`--force`. Then fill in each `SKILL.md` and test with a local override (see
below).

## Inspect provenance (show)

Print where an installed skill came from and whether each target copy is
intact, instead of reading the lock file by hand:

```bash
repertoire show zensical
repertoire show zensical,graphify
repertoire show zensical --format json
```

Output includes catalog, redacted source, ref, resolved commit, content digest,
declared versus ad hoc, hooks choice, and one row per target (`intact`,
`modified`, or `missing`). A loose catalog is marked as such. If the catalog
cache is absent, lock data still prints and `catalog_cache` is `absent`. Several
names print one block each; with more than one, `--format json` emits an array
instead of the single object a one-name call prints.

## Preview with --dry-run

`--dry-run` prints the writes and refusals a mutating command would perform
and leaves the filesystem, lock, and manifest unchanged. Prefer it before any
`--force`:

```bash
repertoire --dry-run add zensical --target agents
repertoire --dry-run update zensical
repertoire --dry-run bootstrap
```

`list`, `show`, `doctor`, `stub`, and `completion` ignore the flag and print a
note on stderr.

## Configure catalogs

Register non-built-in catalogs explicitly:

```bash
repertoire catalog add git@github.com:example/company-skills.git --name company --ref main
repertoire catalog add /path/to/skills --name local
repertoire catalog update
repertoire catalog update company,local
```

Private catalog authentication belongs in normal Git credential helpers or SSH
agents, never in manifests. An explicit registration named `phillarmonic`
overrides the built-in source and is useful for local catalog development.

From Repertoire 1.14.0, each cached remote clone is keyed by catalog name plus
a short hash of the normalized source, so two projects that register different
repositories under the same catalog name get separate clones. A name-only clone
from an earlier release is reused only when its Git origin matches the
registered source.

Before removing a catalog, check whether installed or declared skills still
reference it:

```bash
repertoire list
repertoire catalog remove company
repertoire catalog remove company,local
```

`catalog update` and `catalog remove` take several names. `catalog remove`
checks every name before changing the manifest, so a bad name aborts the call.

## Test a catalog locally without pushing

While developing a skill catalog, redirect any catalog to a local checkout so
you can test changes before pushing them. Use the `REPERTOIRE_OVERRIDES`
environment variable with comma-separated `name=path` or `source=path` pairs, or
a repeatable `--override name=path` flag; flags win over environment values:

```bash
REPERTOIRE_OVERRIDES="phillarmonic=/path/to/ai-skills" repertoire add zensical --target codex
repertoire --override company=/path/to/company-skills add code-reviewer --catalog company
repertoire catalog list   # marks overridden sources
```

An override matches a catalog by its registered name or by its normalized
source URL, so either spelling works. The local path is read directly instead
of the remote, so `add`, `install`, `update`, `bootstrap`, `sync`, `list
--available`, and shell completion all resolve from the local checkout. This
also works for the built-in `phillarmonic` catalog — no `catalog add --force`
registration is needed:

```bash
REPERTOIRE_OVERRIDES="phillarmonic=/path/to/ai-skills" repertoire list --available
REPERTOIRE_OVERRIDES="phillarmonic=/path/to/ai-skills" repertoire bootstrap
```

The override path must be an existing directory; a missing path fails with a
clear error, and a malformed `--override` pair (no `=`, empty name, or empty
path) is rejected even by commands that do not materialize a catalog. Remove
the override to return to the registered remote source.

An override only redirects where a catalog is read from. `add`, `install`,
`bootstrap`, and `sync` still install real managed copies (and `add` records
a requirement) in the selected scope, global by default. A trust block on
that catalog still applies to the local checkout. Undo a global test with
`repertoire remove <skill>`, or test in a disposable `--project` worktree.

## Author a private catalog

A private catalog is an ordinary Git repository with a `repertoire.yaml` at
its root. Prefer `repertoire catalog init` over writing the tree by hand.
Keep each skill in its own directory and list that contained relative path in
the catalog manifest:

```text
company-skills/
├── repertoire.yaml
└── skills/
    └── code-reviewer/
        ├── SKILL.md
        └── references/
```

```yaml
schema: 1
catalog:
  name: company
  description: Private skills maintained by Example Company
  skills:
    code-reviewer:
      path: skills/code-reviewer
      variants:
        codex: platforms/codex
      instructions:
        codex:
          - id: guidance
            source: project-files/agents.md
            destination: AGENTS.md
            mode: markdown-section
      artifacts:
        codex:
          - id: hooks
            source: project-files/hooks.json
            destination: .codex/hooks.json
            mode: json-merge
```

A skill entry exposes two per-target managed-file channels that share one
schema and one artifact-`id` namespace:

- `instructions:` are always-on project files. Repertoire installs them on every
  `add`, `install`, `bootstrap`, or `update` regardless of the hooks flag. Use
  this channel for guidance pointers such as an `AGENTS.md` `markdown-section`.
- `artifacts:` are optional hooks and integrations. Repertoire installs them
  only when the user opts in (interactive `add` prompt, or `--with-hooks` on a
  noninteractive command), and `--no-hooks` suppresses or removes them. Use this
  channel for hook scripts and configs such as a `.codex/hooks.json`
  `json-merge`.

Catalog names must contain 1–64 lowercase letters, digits, or single hyphens.
Skill keys use the same kebab-case rule. Use owner-prefixed names such as
`phillarmonkey-code` for generic action-oriented skills such as `code`,
`review`, `docs`, or `test`; bare names are harder for agents to distinguish
when several personal or vendor catalogs are enabled.
Every path must be relative, remain inside the repository, and point to a
directory containing `SKILL.md`. Each `SKILL.md` needs YAML frontmatter whose
`name` exactly matches its catalog key and whose `description` is non-empty. The
skill directory name must also match the skill key. Keep supporting scripts,
references, and assets inside that skill directory so Repertoire installs the
complete package.

Variant directories may have different directory names, but their frontmatter
`name` must still match the logical catalog key. Managed artifact modes for both
the `instructions:` and `artifacts:` channels are `copy`, `markdown-section`,
and `json-merge`; copied hook scripts may set `executable: true`. Source and
destination paths must remain contained.

Validate locally before publishing from a disposable Git worktree. Project
scope keeps both the test registration and installed copy out of the user's
global Repertoire state:

```bash
scratch=$(mktemp -d)
git -C "$scratch" init
cd "$scratch"
repertoire --project catalog add /absolute/path/to/company-skills --name company-dev
repertoire --project list --available --catalog company-dev
repertoire --project install code-reviewer --catalog company-dev --target agents
```

Delete the scratch worktree when you are done (`cd` out, then `rm -rf "$scratch"`).
A global `add` or `install` during the test still needs `repertoire remove <skill>`.

For a lighter loop with no `catalogs:` entry, use an override instead
(see "Test a catalog locally without pushing").

Commit and push the repository to a private Git remote, grant users read access,
then register the remote using SSH or credential-helper-backed HTTPS:

```bash
git ls-remote git@github.com:example/company-skills.git
repertoire catalog add git@github.com:example/company-skills.git --name company --ref main
repertoire list --available --catalog company
```

Do not embed tokens, passwords, or other credentials in the catalog URL or any
manifest. Repertoire delegates authentication to Git. Omit `--ref` to track the
remote default branch; use a branch for updateable releases or a tag/full commit
for an immutable catalog snapshot.

## Add a skill to an existing catalog

The common request: "create a repertoire skill", "add this skill to my
skills repo". Work in the catalog checkout, not in an agent's skill folder.

1. Read the catalog first: its `repertoire.yaml`, the README skill list, two
   or three existing `SKILL.md` files, and `git log` for commit style. Match
   what is there.
2. Pick the key: kebab-case, owner-prefixed when the name is generic. Create
   `skills/<key>/SKILL.md` with `name: <key>`, a `description` that says what
   the skill does and when to trigger it (the Agent Skills limit is 1024
   characters), and `metadata.version: "1.0.0"`. Put detail in
   `references/` (see "Author an efficient skill").
3. Add the entry under `catalog.skills` in `repertoire.yaml` with
   `path: skills/<key>`, and add the skill to the README list if the catalog
   keeps one.
4. Validate the manifest (see "Validate and constrain a manifest") and test
   the install with an override from a scratch `--project` worktree (see
   "Test a catalog locally without pushing").
5. Commit in the catalog repository. Push only when the user asks; consumers
   pick the skill up with `repertoire update <catalog>` and
   `repertoire add <key> --catalog <catalog>`.

## Change a skill at its source

Edit a managed skill in its catalog repository, never in the copy a harness
loaded (`~/.claude/skills/<key>`, `.agents/skills/<key>`, `.codex/skills/…`
and the like). Those copies are install output. Repertoire records their
digest, so a hand edit marks the skill as locally modified: `update` and
`install` then refuse to replace it (see "Handle safety failures"), the change
never reaches other machines or targets, and the next forced update throws it
away. The same applies to managed instruction and artifact files.

To change a skill:

1. Find its source with `repertoire show <key>` (catalog, ref, commit).
2. Edit `SKILL.md` or its references in that catalog checkout, and bump
   `metadata.version` (patch for wording and trigger tweaks, minor for new
   guidance).
3. Test from the checkout with an override, then commit; push when asked.
4. Refresh installs with `repertoire update <key>`.

If someone already edited an installed copy, carry the edit back to the
source first, then let `update` replace the local copy. Don't `--force` over
it before the change is saved somewhere.

## Validate and constrain a manifest

Start a new manifest with the editor schema modeline so the file is checked as
you type:

```yaml
# yaml-language-server: $schema=https://phillarmonic.github.io/repertoire-ai/schema/repertoire.v1.json
schema: 1
```

`repertoire init`, `repertoire catalog init`, and the bootstrap starter write
the modeline. Repertoire never adds it to an existing file, and a save keeps the
leading comment lines it found, so add the line yourself when an older manifest
needs it.

Validate a manifest before committing it. This command prefers a schema
checked into the current checkout and falls back to the published one:

```bash
schema=docs/schema/repertoire.v1.json
[ -f "$schema" ] || schema=https://phillarmonic.github.io/repertoire-ai/schema/repertoire.v1.json
uvx check-jsonschema --schemafile "$schema" repertoire.yaml
```

The editor schema rejects misspelled keys and unknown sections; Repertoire
itself reads keys it does not define and writes them back on the next save. The
schema is the guard against typos, and the loader is the compatibility layer
that keeps a newer manifest working in an older release.

When a manifest depends on a feature from a specific Repertoire release, name
the oldest release allowed to read it:

```yaml
requires:
  repertoire: 1.13.0
```

A release older than the requirement refuses every command that reads the
manifest before changing state, and the error names the file, the required
version, the running version, and `repertoire self-update`. Development and
source builds skip the check, so working on Repertoire itself is never blocked.
The key is optional and the manifest schema stays at `1`. A release that
predates the key loads the file but ignores the requirement, so the key guards
only releases new enough to enforce it.

## Author and use file stubs

A skill may expose small file-backed stubs through `stubs.yaml`. For the schema,
`stub list` / `stub get` (including `--raw`), and the advisory-output warning,
read `references/stubs.md`. Loose catalogs cannot ship stubs until they have a
real `repertoire.yaml`. `stub list` takes skill names and `stub get` takes
`<skill>/<stub>` ids; both accept several names at once.

## Author an efficient skill

Keep the frontmatter description tight and explicit about when to trigger, keep
the body on the common path and under ~500 lines, and push edge cases into
`references/` and `scripts/`. For description writing, body style, resource
layout, variants, skill versioning, and a pre-publish checklist, read
`references/authoring-skills.md`.

## Bootstrap a project

Use `.repertoire.yaml` in a project root for repeatable onboarding. Prefer
source-qualified skill IDs and `scope: global` so the manifest stays in the repo while
skills install under home-directory agent roots:

```yaml
schema: 1

catalogs:
  company:
    source: git@github.com:example/company-skills.git
    ref: main

skills:
  github.com/phillarmonic/ai-skills/zensical:
    scope: global
    targets: [codex]
```

Then run:

```bash
repertoire bootstrap
```

If `.repertoire.yaml` is missing, `bootstrap` creates a starter that lists every
built-in `phillarmonic` skill with source-qualified IDs and `scope: global`, then
installs them. `sync` does not create a missing file. Omitted `scope` defaults
to `global`. Use `scope: project` only when the skill should be installed inside
the Git worktree.

From Repertoire 1.14.0, `bootstrap` and `install` install each existing
project-scope entry at the catalog commit recorded in `repertoire.lock.json`,
check the resolved content digest against the lock, and refuse a mismatch
naming both digests. An entry with no lock record, or one whose catalog
`source` or `ref` changed in the manifest, resolves the manifest ref and
records that commit; local paths and `--override` checkouts always read their
current content. Only `sync`, `update`, and `add` move a locked commit: run
`repertoire sync` to refresh tracking catalogs and accept current commits.
`bootstrap` does not refresh catalogs; it clones or fetches only when it needs
a catalog or locked commit it does not have locally. Because a `scope: global`
skill is recorded in the per-machine global lock, the committed project lock
cannot pin it on another machine; a fresh machine resolves the current ref for
it on first bootstrap. Removing a declaration does not uninstall an existing
skill; use `repertoire remove <skill>` explicitly.

A project lock works in a clone at another path: recorded locations and
artifact destinations are read relative to the current Git root, relative
paths are read relative to the checkout, and locks still write absolute paths
so older releases can read them.

Prefer `repertoire init` when you want the starter file without installing.

## Update, repair, and remove

When the user wants their skills brought up to date, however they phrase it,
run `update`. It refreshes the tracking catalogs itself. In a project whose
`repertoire.yaml` declares skills, run `sync` as well:

```bash
repertoire update   # everything installed globally
repertoire sync     # what this project declares
```

Use `repertoire catalog update` to refresh catalogs without touching installed
skills. Leave the CLI itself alone unless the user asks to upgrade the tool;
that is `repertoire --self-update`.

```bash
repertoire update zensical
repertoire update zensical,graphify
repertoire update company
repertoire update company,team
repertoire update
repertoire update graphify --with-hooks
repertoire update graphify --no-hooks
repertoire install
repertoire remove zensical
repertoire remove zensical,graphify
```

`catalog update` refreshes catalog caches. `update` refreshes tracking catalogs
and reinstalls selected managed skills. A visible catalog name refreshes that
catalog and stops; one list can mix both, and a name that is neither is an
error. `sync` refreshes catalogs, then installs what the project's
`repertoire.yaml` declares and records the current commits in the lock.
`install` without a name repairs declared requirements from the locked commit
(or the current ref for an entry with no lock record). Reinstalling a skill
with fewer targets than the lock records removes the dropped target's managed
copy and command file after checking its digest; an edited dropped copy is
refused unless `--force` is passed, and a directory shared with a kept target
is kept. `doctor` reports a leftover copy that matches the locked digest at a
target the lock no longer lists without deleting it. `remove` only removes
content that Repertoire can verify it manages.

## Trust a catalog

A `trust` block on a catalog registration names the public keys allowed to
sign that catalog. Registrations without one do not invoke `gpg`. When it is
present, `add`, `install`, `update`, and `bootstrap` require a signed commit
and a `REPERTOIRE.digest.asc` in every skill directory, including variants and
loose-catalog skills. Overrides and local paths do not skip the check, and
`--force` does not either. A failure leaves the lock unchanged. From Repertoire
1.14.0, `doctor --fix` also verifies the catalog commit and skill digest
signatures and refuses a skill whose signature fails, leaving its files and
lock entry unchanged; a repair resolves at the locked commit and records
commit, version, digest and fingerprints together. The shape, lock
fingerprints, and how to sign are in `references/trust.md`.

## Diagnose with doctor

When a skill is missing, stale, duplicated, or not loading and the cause is
unclear, start here. `doctor` audits the project and the global installation
and suggests a remedy for each problem:

```bash
repertoire doctor
repertoire doctor --fix
```

Plain `doctor` changes nothing. `--fix` reinstalls from the catalog cache at
the commit recorded in the lock and overwrites locally modified copies, so save
any hand edits first (see "Change a skill at its source"). From Repertoire
1.14.0, `--reset` removes every managed artifact for the project, including
command files and managed sections, and `--reset --global` removes every global
skill, command file, and recorded project pointer, wipes the global
configuration and clears the catalog cache without reinstalling anything. Both
keep text outside managed markers in files such as `AGENTS.md` and remove every
file recorded in the lock, so a fresh install succeeds without `--force`
immediately afterwards. Run either only when the user asks for it.

## Handle safety failures

Repertoire tracks catalog source, commit, digest, targets, and installed
locations. From Repertoire 1.14.0, the content digest normalizes permission
bits, so one commit has the same digest under any umask; a lock recording an
older raw-permission digest is still accepted when checking an installed copy,
and the next lock write records the canonical digest. If a target is unmanaged
or locally modified, inspect it
(`repertoire show <skill>`) and prefer `--dry-run` before using `--force`.
Never discard local changes merely to make a command pass.

When a global skill is already managed from another source or ref, confirm that
replacing the shared installation is intended before using `--force`.

For catalog clone failures, verify the same source with Git:

```bash
git ls-remote <source>
```

Repair Git authentication or connectivity, then retry the Repertoire command.

## Verify the result

After a mutating workflow, inspect state and confirm the intended target:

```bash
repertoire list
repertoire show <skill>
```

When working in a repository, review `repertoire.yaml`,
`repertoire.lock.json`, or `.repertoire.yaml` changes before reporting
completion. Report the selected scope, catalog, and targets.

## Reference files

- `references/authoring-skills.md` — how to write an efficient `SKILL.md`
  package: progressive disclosure, frontmatter and triggering descriptions, body
  style, organizing `references/`/`assets/`/`scripts/`, multi-variant layout,
  skill versioning, local-override testing, and a pre-publish checklist.
- `references/trust.md` — catalog trust blocks, GPG commit and skill-digest
  signatures, lock fingerprints, and how to produce `REPERTOIRE.digest.asc`.
- `references/stubs.md` — `stubs.yaml` schema and `repertoire stub` usage.
