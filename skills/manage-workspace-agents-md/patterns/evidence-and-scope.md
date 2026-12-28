# Evidence and scope patterns

These patterns govern repository claims and intended working agreements. Use them as source material; do not paste this file wholesale into a generated guide. Audit, Alignment, and Checklist remain read-only under the mode contract in `SKILL.md`; proposed removals and corrections are findings, not permission to edit.

## Contents

- [Claim classes](#claim-classes)
- [Minimum evidence by mode](#minimum-evidence-by-mode)
- [Repository inspection playbook](#repository-inspection-playbook)
- [Alignment drift checks](#alignment-drift-checks)
- [Conflict and guidance precedence](#conflict-precedence)
- [Agent platform compatibility](#agent-platform-compatibility)
- [High-risk and limited-evidence handling](#high-risk-edit-surfaces)
- [Output hygiene and recommendation boundaries](#placeholder-hygiene)

## Claim classes

Before adding project-specific instructions, classify each claim:

| Class | Meaning | Can become mandatory guide text? |
| --- | --- | --- |
| **Observed** | Directly found in repository files or explicit maintainer instructions, including working agreements established in the current request. | Yes; distinguish intended policy from implementation facts. |
| **Inferred** | Strongly implied by repeated local practice, workspace structure, public entry points, manifests, imports, layout, generated files, examples, tests, or CI. | Yes, when stated narrowly and consistent with explicit requirements. |
| **Recommended** | Plausible or useful, but neither current repository truth nor an adopted maintainer requirement. | No, unless the maintainer explicitly adopts it; asking for proposals is not adoption. |

An explicit maintainer instruction or existing `AGENTS.md` rule can establish intended policy without matching code, CI enforcement, or another document. It does not prove that a referenced path or command exists, that implementation follows the policy, or that a check succeeds. Verify factual details separately and report discrepancies without silently replacing the requirement with observed behavior.

Keep a brief evidence ledger while drafting or patching. It may stay internal unless the user asks for it.

## Minimum evidence by mode

### Draft

Inspect explicit maintainer requirements, the top-level tree, existing root or nested `AGENTS.md`, README or contributor docs, repository manifests, lockfiles, workspace configuration, package metadata, CI workflows, runner files when present, and the docs/examples/tests/generated outputs that may be named. Look for useful coding conventions, constraints, pitfalls, and completion requirements as well as routing information.

### Patch

Inspect the guide being patched, applicable maintainer requirements, evidence for every changed command/path/convention/constraint/sync rule/ownership claim, and local guidance that applies to the edited scope.

### Audit

Inspect the `AGENTS.md` guide and enough repository evidence and stated requirements to verify or challenge its commands, conventions, constraints, workspace map when present, synchronization rules, and validation guidance. If evidence is incomplete, mark findings as evidence-limited. Do not treat a policy as unsupported solely because it appears only in `AGENTS.md`.

### Alignment

Compare the guide against explicit requirements, the top-level tree, CI, runner files, manifests, lockfiles, workspace configuration, package metadata, README/contributor docs, relevant code conventions, generated-output sources, examples, tests, and scoped `AGENTS.md` guidance. Distinguish stale factual claims from implementation that does not yet satisfy intended policy. Report drift without applying corrections.

### Checklist

Inspect the `AGENTS.md` guide and every file or requirement needed for checked items. Mark unsupported items `Not checked` instead of guessing. Report failures without applying corrections.

For large repositories, inspect every named surface and representative evidence for each claimed workflow category. If full coverage is impractical, state what was inspected, mark remaining areas as not checked, and avoid repository-wide claims for uninspected categories.

## Repository inspection playbook

For repository-specific work:

1. Read the request and identify explicit maintainer requirements and applicable existing guidance.
2. List top-level files and directories.
3. Identify manifests, lockfiles, runner files, and CI workflows already used by the repository.
   When a command runner or command index exists, such as `justfile`, `Makefile`,
   `Taskfile.yml`, or package scripts, inspect it before proposing common
   commands and prefer pointing agents to that source when it is the canonical
   command list. Preserve instructions about when specific checks are required.
4. Identify workspace members and public entry points.
5. Read existing root and nested `AGENTS.md` guidance, README files, and contributor docs for local conventions, working agreements, supported workflows, and completion requirements.
6. Inspect relevant implementation, tests, examples, and configuration to verify local practices and known pitfalls without turning isolated patterns into policy.
7. Inspect docs, examples, tests, snapshots, generated files, and fixtures that may need sync rules.
8. Build a workspace map only when it resolves meaningful ownership or entry-point ambiguity.
9. Draft sync rules only for surfaces that exist and need coordinated changes.
10. Final-check every command and path used in the output; distinguish existence, intended usage, and successful execution.

Use manifests, lockfiles, dependency automation config, runner files, and CI as evidence for workspace shape, package manager, dependency tooling, commands, and validation. Do not list them merely to inventory the repository. Include instructions about them when they clarify a useful action, prevent a known mistake, or express a maintainer requirement, even when the procedure is routine. Preserve existing working agreements unless they are stale, misleading, irrelevant, redundant, or explicitly superseded. Do not delete lockfile, dependency, or CI guidance solely because of its file category or because it is documented only in `AGENTS.md`. In reporting modes, propose changes without applying them.

Use `.gitignore` as exclusion evidence, not as an inventory to repeat in `AGENTS.md`. Ignored build outputs, cache directories, dependency caches, and tool output directories are not source surfaces by default; name them when a repository-owned workflow or explicit working agreement makes the path relevant to editing, synchronization, cleanup, or validation.

## Alignment drift checks

When comparing guidance against repository truth and intended policy, check:

| Area | Compare against |
| --- | --- |
| Validation commands | CI, runner files, manifests, contributor docs, and explicit completion requirements. |
| Working agreements | Explicit maintainer requirements and applicable root or nested `AGENTS.md`; distinguish intended policy from current enforcement. |
| Coding conventions and constraints | Relevant implementation, tests, configuration, contributor docs, and explicit requirements. |
| Package manager | Manifests, lockfiles, install docs, package-manager config, and CI setup. |
| Workspace members | Workspace config, package metadata, manifests, and directory layout. |
| Public entry points | README files, package/crate metadata, examples, docs, exported APIs, and facade modules. |
| Documentation sync rules | User and maintainer docs, README, books, public site docs, API docs, examples, tutorials, generated outputs, fixtures, and `AGENTS.md`, classified by actual audience. |
| Generated outputs | Generators, schemas, registries, templates, checked-in generated files, snapshots, and fixtures. |
| Testing guidance | Test directories, snapshot files, UI-test harnesses, runner files, package scripts, CI jobs, and explicit requirements. |
| Scoped guidance | Nested `AGENTS.md` guidance. |
| Public contracts | CLI behavior, config, schemas, macro syntax, diagnostics, plugin interfaces, package exports, and API docs. |

## Conflict precedence

Separate instruction authority, factual evidence, and local command selection rather than using a single source ranking for all three:

1. Explicit maintainer requirements and applicable root or nested `AGENTS.md` guidance establish intended working agreements. Apply the target runtime's instruction precedence; do not replace an explicit requirement with an inferred code or CI convention.
2. CI workflows are evidence for automated merge checks, not a complete inventory of every local or maintainer-required completion check.
3. Runner files, manifests, and contributor docs establish supported local commands. Verify that a documented command exists and can run in the intended environment.
4. README and contributor docs describe intended workflows; source, tests, and configuration provide evidence of implemented behavior.
5. Manifest conventions define workspace shape and package metadata.
6. Ecosystem defaults are fallback context only, not enough to create a standard.

Only copy CI commands into a guide when directly runnable in a normal checkout or when no local equivalent exists; document any required setup. Do not silently weaken required checks because a focused test is cheaper. Report unresolved conflicts and distinguish a stale command from an intended requirement that lacks implementation or enforcement.

## Nested guidance precedence

Keep repository-wide rules at the root. Preserve non-conflicting inherited requirements when adding local exceptions. Before moving a procedure into a nested guide, establish how agents working on those files will discover it. If they commonly start at the root and the runtime skips descendant guides, keep a concise root pointer stating when to read the local guide. Propose any changes outside the authorized paths separately.

## Agent platform compatibility

Keep guidance portable unless the request or repository identifies a target runtime. In that case, check its current documentation and available settings. For each relevant launch directory or changed path, identify the project root, eligible filenames, precedence, merge behavior, and truncation limits. Distinguish predicted discovery from observed loading. Report any unknowns as `Not checked`. Leave runtime configuration and other instruction files unchanged.

### Codex CLI

Use [Codex instruction discovery](https://learn.chatgpt.com/docs/agent-configuration/agents-md#how-codex-discovers-guidance) for startup behavior.

1. Account for global guidance in `CODEX_HOME` (default `~/.codex`). A global override takes precedence over the regular guide. Keep personal defaults out of shared repository policy.
2. Trace project discovery from the detected root through the starting working directory. Without a detected root, check only that directory. Each directory contributes at most one file, in priority order `AGENTS.override.md`, `AGENTS.md`, then configured `project_doc_fallback_filenames`. Empty files are skipped. Flag any same-directory override that masks the requested guide.
3. Later, more local instructions take precedence on conflicts. A root launch does not automatically include a deeper guide just because the task names a file in that subtree. Trace what would load from each relevant starting directory.
4. Check cumulative project bytes along each applicable path against `project_doc_max_bytes` (default 32 KiB). A large parent can crowd out child instructions. Moving text from a parent to its child saves no bytes on that same path. Shorten repeated instructions or point to existing supporting documentation.

### Codex review on GitHub

For [GitHub review rules](https://learn.chatgpt.com/docs/third-party/github#customize-what-codex-reviews), trace the root and applicable nested guides for each changed file. Place durable repository-specific review checks in a `## Code Review Rules` section closest to the affected code. State the behavior to flag, why it matters, and any safe exception. Keep mechanical lint and formatting checks in the validation workflow. Editing guidance does not configure reviews or authorize posting to a pull request.

## High-risk edit surfaces

When repository evidence or explicit maintainer requirements identify restricted or sensitive edit surfaces, include a short, mechanical boundary in generated guidance. Common supported boundaries include:

- change generated outputs through the generator, schema, inventory, metadata, template, or registry when one exists;
- ask before changing release, deployment, migration, production configuration, or compatibility files when local guidance marks them sensitive;
- do not edit secrets, credentials, vendored dependencies, or checked-in third-party artifacts as ordinary source.

Do not invent high-risk areas. Keep boundary notes short enough to guide correct edits rather than turning the guide into a policy document.

Do not treat ignored build, cache, dependency, or tool-output paths as high-risk edit surfaces merely because `.gitignore` names them. Omit these paths unless a repository workflow or working agreement makes them relevant to editing, cleanup, or validation.

## Limited-evidence mode

If repository access is incomplete, keep the selected mode and narrow the conclusions to the available evidence. Separate visible facts and explicit requirements from assumptions and missing evidence. Mark unverified factual details and unchecked areas, especially when the user supplied only the guide. An Alignment report without comparison evidence cannot establish that the guide matches the repository.

## Placeholder hygiene

Before handoff, search the output for:

- placeholder names such as `my-workspace`, `foo`, `bar`, `baz`, or `example` when they are not real repository names;
- commands not found in repository evidence;
- copied template paths, package names, crate names, app names, fixture names, or generated-output names;
- unchecked Markdown links or local paths;
- copied pattern headings or fenced examples from `patterns/*` or `templates/*` without replacing placeholders and supporting claims with evidence or explicit requirements.

## Recommendation boundary

Apply the [standards adoption boundary](standards-inference.md#what-not-to-infer) when handling recommendations in audits, proposals, or patched guides.

## Other languages and tools

Use the [local-standards inference rules](standards-inference.md#inference-rules) for language and tool guidance.
