---
name: pre-1-0-forward-only
description: >
  Edit or review Rust APIs and documentation for pre-1.0 packages, including
  workspace members. Keep examples and guidance focused on current behavior,
  avoid unnecessary compatibility shims, and flag breaking releases. Use for
  API changes, READMEs, AGENTS.md, workflow docs, and migration or release notes.
---

# Pre-1.0 Forward Only

Keep reviews and audits read-only. For edits, stay within the requested scope
and report any related work that falls outside it.

## Check Each Affected Package

Read `version` in the package's `[package]` table in `Cargo.toml`. Only members
with `version.workspace = true` [inherit the version](https://doc.rust-lang.org/cargo/reference/workspaces.html#the-package-table)
from `[workspace.package]`.
A virtual workspace root has no package version. An omitted package version
[defaults to `0.0.0`](https://doc.rust-lang.org/cargo/reference/manifest.html#the-version-field)
and says little about compatibility commitments.

Apply the forward-only preference to `0.x` packages individually. Check the
policies of any stable members that re-export their APIs. Honor project
compatibility promises and explicit requests to preserve an API, command,
document structure, or migration path. Explain any resulting tradeoff.

## Check Release Compatibility

For published or externally consumed interfaces, compare the change with the
last relevant release. Check release policy, known consumers, and their actual
[Cargo requirements](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#version-requirement-syntax).
A lockfile shows one resolution. The requirement determines which updates
consumers can accept.

- `"0.4.2"` accepts `0.4.3` and excludes `0.5.0`. Reserve breaking changes for
  the next incompatible release, here `0.5.0`.
- `"0.0.3"` excludes `0.0.4`, so the next patch is already an incompatible
  release. A broader requirement such as `"0.0"` accepts both.

Use [Cargo's SemVer guidance](https://doc.rust-lang.org/cargo/reference/semver.html)
to check less obvious breaks, such as removing a feature or upgrading a
dependency to an incompatible version when its types appear in public
signatures. Assess persisted data, protocols, and deployments separately. For
internal changes, focus on actual callers and local policy.

Flag the required release boundary if unresolved. Bump versions, publish, or
change release policy only when authorized.

## Update APIs and Documentation

- When an incompatible change is intended, prefer the new interface alone.
  Add aliases, deprecated exports, wrappers, old command paths, or migration
  layers only when required by the user or project policy. Keep any bridge
  narrow and explain why it is needed.
- Update affected callers, exports, tests, examples, crate docs, READMEs, and
  `AGENTS.md` together within scope. Regenerate outputs through their owning
  tools and remove obsolete expectations. Keep this editing preference out of
  project policy unless requested.
- Route readers directly to the owning module, file, or command. For example,
  write “Run `just --list` to see the tasks defined in `justfile`.” Remove
  stale paths and inventories of what the repository “currently lacks.”
- Keep warnings and limitations that change what readers should do. Preserve
  historical release notes and old names needed for migration. Inspect matches
  for terms such as `legacy`, `deprecated`, `migration`, and `not yet` in context.
  Put temporary uncertainty in the handoff.

## Verify and Report

For a review, give evidence, the proposed fix, and any release implications.
Use non-mutating checks or identify the review as static. For edits, run the
narrowest relevant checks, including affected consumers when appropriate.
Distinguish passing checks, failed attempts, and remaining gaps.
