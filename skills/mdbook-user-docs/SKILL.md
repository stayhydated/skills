---
name: mdbook-user-docs
description: Write, revise, or review en-US mdBook documentation for users of products, CLIs, libraries, and APIs. Covers tutorials, how-to guides, concepts, reference, migration, and troubleshooting. Use mdbook-internals for maintainer-facing architecture and implementation docs.
---

# User-facing mdBook documentation

## Goal

Create accurate en-US documentation that helps users complete a task or understand public behavior with minimal cognitive load. Lead with the outcome, verify claims against authoritative sources, and include implementation detail only when it changes a user decision or observable result.

Maintain one canonical user book per workspace product. Cover every public
member there and avoid duplicating book navigation in member READMEs. A distinct
product, audience, or deployment boundary can warrant a separate book.

## Request mode and write boundary

Choose the mode before following the workflow:

- **Edit:** create, revise, or apply changes only to the user-authorized chapters
  and supporting surfaces.
- **Review:** reviews, audits, checks, and checklist requests report findings and
  proposed corrections without editing files. Choose Review when edit permission
  is ambiguous; applying a checklist does not authorize applying its fixes.

Review mode governs every workflow step, template, and supporting checklist.
Do not create missing chapters, change navigation or configuration, accept
expectations, or run formatters, generators, builds, or tests that write into the
checkout. Use non-mutating checks or an isolated temporary copy containing the
required book, includes, configuration, and validation inputs. Check wrappers and
preprocessors for absolute paths or external side effects before running them;
a temporary build destination alone does not make a build read-only. When safe
isolation is unavailable, report static review rather than run the command.
Preserve tracked, untracked, and ignored files, including pre-existing user edits.

In Edit mode, make only the requested changes and report required follow-ups
outside that scope. A prior review is not standing permission to edit.

## Workflow

### 1. Locate the correct book and protect existing work

- Find the `book.toml` for the requested documentation. In a multi-package workspace, use the canonical workspace user book for public member documentation and confirm that its navigation accounts for the relevant member. If the repository contains multiple books, distinguish separate products or audiences from redundant member books; do not edit every book by default.
- Match the repository's mdBook version and its preprocessor and renderer versions. For unpinned books, use the [latest stable mdBook release](https://github.com/rust-lang/mdBook/releases/latest) compatible with those tools. Verify direct CLI invocations with `mdbook --version`.
- Resolve `[book].src` relative to the book root, accounting for wrapper or environment overrides. It defaults to `src/`. Read `<book-src>/SUMMARY.md`.
- Read the target chapter, adjacent chapters, and relevant repository or directory-level instructions.
- Inspect the current working tree or diff when available. Preserve unrelated edits and avoid broad formatting changes outside the requested scope.
- Work only on en-US content. Leave translated locale trees and translation catalogs unchanged.

### 2. Define the reader task and evidence

Before drafting, identify:

- **Reader:** who performs the task and what they already know.
- **Goal:** the observable result they need.
- **Starting state:** prerequisites, permissions, supported versions, and required context.
- **Success signal:** how they know the task worked.
- **Likely failure:** the one or two problems most worth preventing or diagnosing.

For workspace documentation, also inventory the public members relevant to the
request and their user-facing responsibilities. Put shared concepts and
cross-member workflows in common chapters, and add focused member chapters only
where users need package-specific tasks, behavior, or reference. If a public
member lacks needed coverage, treat it as a gap in the canonical workspace book
rather than routing users to a separate member book or relying on its README.

Verify behavior from the strongest available public sources: CLI help, API or configuration schemas, generated reference material, current tests, release notes, and working examples. Treat implementation details as evidence, not automatically as a supported public contract. When authoritative sources conflict, do not silently invent a resolution; document the supported behavior and flag the conflict in the completion report.

### 3. Choose one dominant page pattern

| Page type | Reader question | Default structure |
|---|---|---|
| How-to | How do I accomplish this? | Outcome, prerequisites, steps, verification, troubleshooting |
| Tutorial | Can you teach me through a working path? | Goal, progressive steps, checkpoints, result, next step |
| Concept | How should I understand this behavior? | Summary, mental model, boundaries, implications, related tasks |
| Reference | What exactly is supported? | Definition, syntax, fields or options, examples, errors, compatibility |
| Troubleshooting | Why did this fail, and what should I do? | Symptom, distinguishable cause, action, verification |
| Migration | What changed, and how do I adapt? | Impact, before and after, required actions, compatibility, rollback |

Split or link a focused page when a chapter serves unrelated reader jobs.

### 4. Apply the implementation-detail gate

Include an internal mechanism only when it:

1. Changes what the user must do or choose.
2. Explains observable behavior, ordering, timing, limits, or compatibility.
3. Is needed to diagnose or recover from a failure.
4. Has a security, privacy, reliability, or performance consequence.
5. Is part of a documented public contract or extension point.

State the user impact first, then include only the mechanism needed to explain that impact. Otherwise, omit the detail or link to maintainer documentation.

### 5. Write for action, scanning, and en-US consistency

- Put the answer, outcome, or required action in the opening paragraph.
- Use sentence-case headings, active voice, concrete verbs, and one main idea per paragraph.
- Use American spelling and punctuation in original prose, including `behavior`, `modeling`, and `acknowledgment`.
- Preserve commands, flags, API identifiers, source symbols, configuration keys, UI strings, product names, protocol terms, and quoted text exactly as they appear in authoritative sources; do not “correct” a public literal for house style.
- Reuse the book's established terminology. Do not rename a public concept solely to enforce stylistic consistency.
- Put prerequisites before steps. Use ordered lists only for required sequence and bullets for unordered facts.
- Make examples minimal, safe, and copyable. Use documented public service URLs, including production API base URLs, when they are part of the supported workflow. Use obvious placeholders such as `<PROJECT_ID>` for user-specific values; never include live credentials, tokens, personal data, or sensitive deployment URLs.
- Format literal flags and values as code to protect `--` and straight quotes from smart punctuation. Label every code fence, including `text` for plain output. Rustdoc treats unlabeled fences as Rust.
- Show expected output only when it is a useful verification signal.
- Remove throat-clearing, repetition, marketing language, and minimizing words such as “easy,” “simple,” “just,” or “obvious.”

### 6. Use mdBook features safely

- Inspect `book.toml`, repository build wrappers, and dependency or CI configuration before using preprocessors or version-sensitive syntax.
- Confirm that `links` runs for the target renderer before using [source-backed examples](references/writing-toolkit.md#source-backed-examples). If `[build].use-default-preprocessors = false`, the book can still enable `links` explicitly with `[preprocessor.links]`.
- Use [native admonitions](references/writing-toolkit.md#portable-callouts) when the book's renderer supports them. Use Mermaid, math, link-checking syntax, raw HTML, or an additional build dependency only when the project supports it or the user requests the configuration change.
- Use a diagram only when it explains branching, interaction, state, or relationships more clearly than prose. Add a textual conclusion, and give images meaningful alt text.
- Preserve the valid structure of `SUMMARY.md`. Use relative `.md` links for chapters when practical, one level-one heading per chapter unless the book deliberately differs, and no skipped heading levels.
- When adding, moving, or renaming a chapter, update `SUMMARY.md` and affected inbound links intentionally. Avoid URL-changing renames unless they are required.

### 7. Review structure without mechanical limits

Use length and visual density as diagnostics, not quality scores. Review long paragraphs for mixed claims, long lists for a real grouping, long procedures for natural phases and checkpoints, and wide tables or large diagrams for multiple purposes. Read [references/writing-toolkit.md](references/writing-toolkit.md) when a structural choice is not obvious.

### 8. Validate and inspect the final diff

Apply the request mode above to every check. Report a check as successful only
when it ran successfully; distinguish failed attempts, static review, and checks
not run. In Review mode, inspect the original checkout for accidental changes.

1. Check `[build].create-missing` before builds or `mdbook test`. It defaults to
   `true`, so loading the book can create missing chapters from `SUMMARY.md`.
   In Edit mode, create or rename authorized files explicitly, then set
   `MDBOOK_BUILD__CREATE_MISSING=false` for each validation process. Confirm that
   wrappers preserve this override. Report remaining missing chapters as
   follow-ups; validation must not create files outside the requested scope.
   If the override cannot be honored, validate in a safely isolated copy or
   report static review. In Review mode, report missing chapters and build only
   in a safely isolated copy as required above.
2. Build with the repository wrapper or `mdbook build <book-root>`. Inspect warnings and verify that included examples appear in the output.
3. Run the repository's Markdown, link, spelling, and style checks. Verify changed links and heading fragments in the rendered book even if the build succeeds.
4. For testable Rust snippets, run [`mdbook test <book-root>`](https://rust-lang.github.io/mdBook/cli/test.html). Use `--chapter <relative-path>` for a focused check and report its scope. Validate other languages with project-native tooling.
5. Confirm navigation, local links, code fences, tables, images, and configured diagrams render correctly. Inspect normal content width for overflow and copyability.
6. Re-read from the user's perspective and remove detail that does not affect action or understanding.
7. Inspect the final diff for unrelated edits, accidental files, stale links, and unresolved placeholders.

Report the selected mode, changed or reviewed chapters, evidence consulted,
validation performed (including any isolated copy), and checks that failed or
could not run. Do not describe static review as a successful build or test.

## Resources

- For a new procedure, adapt [assets/chapter-template.md](assets/chapter-template.md) and remove unused sections and placeholders. For other chapters, follow the matching page pattern.
- For page patterns, tables, diagrams, callouts, includes, and structural review, read [references/writing-toolkit.md](references/writing-toolkit.md).
- Before finalizing, apply [references/review-checklist.md](references/review-checklist.md).
