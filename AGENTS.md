# AGENTS.md

This is the working guide for contributors and coding agents in the `skills`
workspace.

Use it to decide where a change belongs, which skill metadata must stay in sync,
which Rust maintenance surfaces are affected, and which local validation command
is the narrowest proof for the edit.

Start here:

- `skills/*/SKILL.md` is the entry point for each skill bundle.
- When a task names a skill from this repository, use the checked-out
  `skills/*/SKILL.md` and referenced files in that same skill directory rather
  than a globally installed skill with the same name.
- `skills/*/agents/openai.yaml` carries the skill's OpenAI display metadata and
  default prompt text.
- `justfile` is the local command index; run `just --list` before adding or
  changing validation commands.
- `scripts/check_skills.py` validates every skill bundle against the Agent Skills
  contract and this repository's required OpenAI display metadata shape.
- `xtask/src/main.rs` starts the CLI; `xtask/src/cli.rs` parses and dispatches
  commands. Each command owns its implementation and resources under
  `xtask/src/commands/`.

## Quick Decision Flow

1. Find the owning surface in the workspace map before editing.
2. For skill behavior, activation, or routing changes, edit the owning
   `SKILL.md` and any referenced support files in the same skill directory.
3. For displayed skill names, short descriptions, or default prompts, keep the
   matching `agents/openai.yaml` aligned with the skill frontmatter and user
   instructions.
4. For skill contract or OpenAI metadata shape changes, keep
   `scripts/check_skills.py`, the `just check-skills` recipe, and the CI `skills`
   job aligned.
5. For Rust baseline guidance, update all affected `skills/` mentions together;
   the `xtask` sync command scans files under `skills/` for tracked Rust minor
   versions.
6. For Rust-stable sync tooling changes, keep `xtask/src/commands/check_rust_stable/` and
   `.github/workflows/check-rust-stable.yml` aligned when CLI flags,
   environment variables, issue text, or the workflow invocation changes.
7. Validate with the smallest evidenced command that proves the edited surface.

## Workspace Map

### Skill Bundles

- `skills/configure-git-github/`
  Role: GitHub merge and branch policy, Git attributes, Git LFS, and client configuration.
  Sync: keep `SKILL.md`, the configuration references, and `agents/openai.yaml`
  aligned when recommendations or supported configuration tasks change.

- `skills/mdbook-internals/`
  Role: maintainer-facing mdBook architecture, component, flow, operations, and
  design-decision documentation guidance.
  Sync: keep `SKILL.md`, `references/`, `assets/`, and `agents/openai.yaml`
  aligned when workflow, resource routing, or visible metadata changes.

- `skills/mdbook-user-docs/`
  Role: user-facing mdBook tutorial, how-to, concept, reference, migration, and
  troubleshooting guidance.
  Sync: keep `SKILL.md`, `references/`, `assets/`, and `agents/openai.yaml`
  aligned when workflow, resource routing, or visible metadata changes.

- `skills/pre-1-0-forward-only/`
  Role: durable guidance for forward-only pre-1.0 Rust workspace edits.
  Sync: keep `SKILL.md` and `agents/openai.yaml` aligned when activation text,
  display text, or default prompts change.

- `skills/rust-best-practices-extra/`
  Role: Bon/Statum preferences, dependency policy, focused Rust additions, and
  explicit overrides for BeautifulRust's external `rust-best-practices` core.
  Sync: keep `SKILL.md`, `references/`, and `agents/openai.yaml` aligned when
  the Rust baseline, referenced chapters, or visible skill description changes.
  Validation: the matching snippet dependency setup is
  `xtask/src/commands/check_skill_snippets/setups/rust-best-practices-extra.toml`.

- `skills/rust-readme/`
  Role: concise Rust README authoring and review for single-package repositories,
  workspace roots, and member crates, with verified ordered badges.
  Sync: keep `SKILL.md`, `references/`, and `agents/openai.yaml` aligned when
  badge policy, README layouts, source evidence, or visible metadata changes.

- `skills/rust-test/`
  Role: Rust test strategy and validation guidance.
  Sync: keep `SKILL.md`, `patterns/`, `checklists/`, and `agents/openai.yaml`
  aligned when test categories, Rust-version-specific guidance, or validation
  wording changes.

- `skills/manage-workspace-agents-md/`
  Role: evidence-based `AGENTS.md` creation, patching, audit, alignment, and
  checklist guidance.
  Sync: keep `SKILL.md`, `patterns/`, `templates/`, `checklists/`, and
  `agents/openai.yaml` aligned when modes, handoff wording, evidence rules, or
  validation wording change.

### Skill Contract Validation

- `scripts/check_skills.py`
  Role: validates every immediate directory under `skills/` with the pinned
  Agent Skills reference validator, then checks repository-required
  `agents/openai.yaml` metadata.
  Sync: keep the `just check-skills` recipe and the CI `skills` job aligned when
  the command, dependency pin, or validated metadata shape changes.

- `xtask/src/commands/check_skill_snippets/`
  Role: discover Rust code fences under `skills/`, generate one crate per skill
  and one cumulative integration-test target per Markdown document under
  `target/skill-snippets/`, apply workspace Clippy lints, run native tests, and
  preserve special rustdoc checks. Per-skill Rust versions and dependencies live
  under `xtask/src/commands/check_skill_snippets/setups/`.
  Sync: keep those setups, source examples, the `just check-skill-snippets`
  recipe, and the CI `skill-snippets` job aligned. See `xtask/README.md` for fence
  attributes, exclusions, and focused checks.

### Rust Maintenance Tooling

- `xtask/`
  Role: `cargo xtask check-rust-stable` checks the current
  Rust stable channel against Rust minor versions mentioned under `skills/`.
  Implementation: `xtask/src/commands/check_rust_stable/` separates command
  orchestration, channel manifests, version scanning, GitHub access, and reporting.
  Sync: if CLI flags, environment variables, issue text, or scan behavior
  change, update the colocated unit tests, `xtask/tests/check_rust_stable.rs`, and
  the GitHub workflow invocation when applicable.

- `.github/workflows/check-rust-stable.yml`
  Role: scheduled and manual workflow that runs the Rust-stable sync command with
  `--create-issue`.
  Sync: keep it aligned with `xtask` CLI and environment variable changes.

## Validation and Editing Rules

- Use `just --list` as the command index instead of inventing new validation
  commands.
- Use `just fmt` for repository formatting when Markdown, Rust, or TOML formatting
  is part of the change.
- Use `just check`, `just clippy`, or `just test` for focused Rust workspace
  validation when the edited surface affects typechecking, lints, or tests.
- Use `just check-skills` after changing a skill's `SKILL.md`,
  `agents/openai.yaml`, or skill-validation tooling. It runs contract validation.
- Use `just check-skill-snippets` after changing Rust examples or their runner.
  It resolves each skill's example dependencies in generated crates under
  `target/`, applies workspace Clippy lints, executes native and special rustdoc
  tests, rejects ignored Rust fences, and leaves the workspace lockfile and
  snapshots unchanged.
- Use `just ci` for the full local suite when a change spans skill text, Rust
  tooling, manifests, and CI wiring.
- For local Rust-stable sync checks, run
  `cargo xtask check-rust-stable` without `--create-issue`.
- Report successful checks separately from attempted checks that failed. Do not
  claim validation ran unless it was executed; if a command is skipped, state
  what remains unvalidated.
