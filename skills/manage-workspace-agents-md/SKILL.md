---
name: manage-workspace-agents-md
description: Create, patch, audit, or align repository AGENTS.md guidance with local evidence and maintainer requirements. Use only when the user explicitly selects this skill or asks to use manage-workspace-agents-md by name. Never infer invocation from task relevance.
---

# Manage workspace AGENTS.md

## Explicit invocation gate

Apply this workflow only when the user selects this skill or asks to use `manage-workspace-agents-md` for the current task. Users can [select the skill](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills) with `$manage-workspace-agents-md` or through the `/skills` picker in Codex CLI and the IDE, or through the `@` picker in ChatGPT.

- A general request about `AGENTS.md`, quoted name, skill listing, request to inspect this skill, repository rule, tool call, or suggestion from another skill does not authorize invocation. Reading applicable repository instructions during ordinary work is independent of this workflow.
- Enforce this gate before every mode and supporting file, even if the host loads the skill automatically. Without explicit selection, continue the user's task without applying this workflow. Never add a rule that invokes this skill automatically.
- If explicitly invoked but the action or target is unclear, ask one focused question before inspecting the repository for this workflow. Selection alone grants no edit permission or repository-wide scope. Authorization ends with the task.

## Scope and modes

Work only on the requested root or nested `AGENTS.md` files. Other documents, override files, runtime configuration, `.agents/` directories, skills, custom agents, personas, implementation and tests are outside the edit scope. Inspect relevant evidence without changing those surfaces.

Name the selected mode and scope in one sentence before the main output. Choose the smallest mode that satisfies the request.

| Request after explicit invocation | Mode | Deliverable |
| --- | --- | --- |
| Create a missing guide | Draft | A complete guide for the requested scope. |
| Improve, edit, update, or apply proposed fixes | Patch | Targeted edits to the existing guide. |
| Refactor or reorganize | Patch | Structural edits preserving useful facts, local style, and working agreements. |
| Check, review, or ask “Could this be improved?” | Audit | Findings by severity with evidence, risk, and fixes. |
| Check for drift against the repository, CI, or docs | Alignment | Supported differences between guidance, intended policy, and implementation. |
| Apply the checklist | Checklist | Pass, Fail, Not applicable, and Not checked results. |

**Audit, Alignment, and Checklist are read-only.** Report fixes without modifying files. Use only checks known to leave files unchanged, including when using dry runs. This boundary applies to every supporting file. “Improve this AGENTS.md” requests a Patch. A question about possible improvements requests an Audit. If edit intent is uncertain, prefer Audit.

For Draft and Patch, apply authorized changes directly when possible. If the user requests proposed text only or writes are unavailable, provide the complete draft, a unified diff, or exact replacement sections. A follow-up asking to apply audit findings authorizes a Patch for the same scope.

## Workflow

1. **Establish evidence.** Follow the [minimum evidence for the mode](patterns/evidence-and-scope.md#minimum-evidence-by-mode), including the large-repository coverage rule. With incomplete access, preserve explicit agreements and state which claims could not be checked. Never invent paths, commands, or tools.
2. **Check applicability.** For a named or evidenced runtime, verify [which instructions load](patterns/evidence-and-scope.md#agent-platform-compatibility) for the intended workflow. Preserve inherited requirements and local exceptions. Report shadowed files or unreachable rules before suggesting a split.
3. **Classify claims.** Use the [evidence classes](patterns/evidence-and-scope.md#claim-classes) and [standards inference rules](patterns/standards-inference.md). Include **Observed** facts or requirements and narrowly justified **Inferred** practices. Keep **Recommended** changes separate unless adopted by the maintainer. Verify implementation and enforcement separately from policy.
4. **Produce the selected result.** Use [layout patterns](patterns/agent-guide-layout.md) when choosing structure or placement. Keep useful setup commands, local conventions, constraints, pitfalls, and completion requirements easy to find. Explain removals using concrete evidence of drift, duplication, or irrelevance.
5. **Review the result.** Check [placeholder hygiene](patterns/evidence-and-scope.md#placeholder-hygiene) and applicable items in the [audit checklist](checklists/agent-guide-audit.md). Keep this workflow, examples, and templates out of repository instructions.
6. **Validate and report.** Use [validation guidance](patterns/validation-guidance.md) for focused checks and required completion checks within the mode's write boundary. Follow the [mode handoff](templates/mode-handoffs.md) and the wording below. Name any skipped required checks and the remaining uncertainty.

## Writing useful instructions

- Put repository-wide agreements at the root. Keep it easy to scan. The [size budget](patterns/agent-guide-layout.md#size-budget) is a writing aid. Actual runtime limits and essential requirements take priority.
- Preserve useful local coding, lockfile, dependency, CI, and review agreements even if they appear only in `AGENTS.md`. Mention ignored outputs only when their paths affect a real editing or validation step. Use [edit boundaries](patterns/evidence-and-scope.md#high-risk-edit-surfaces) only where evidence warrants them.
- Add a map or a synchronization rule when it resolves an actual ambiguity. Point to the source, tests, schemas, fixtures, examples, generator inputs, or existing maintainer docs that explain the behavior. Avoid requiring new narrative documents for every implementation change.

## Validation wording

Use the applicable wording in the final handoff.

- `Validated with: <command>` only when the command or check ran successfully. State only the scope it actually covered.
- `Attempted validation with: <command>` when the command ran but failed. Include the failure summary and whether it appears related to the change.
- `Reviewed only; not executed because: <reason>` for static review without execution.
- `Not validated; missing repo access / command unavailable / outside requested scope: <reason>` when validation was not possible or not attempted.

Do not say `validated`, `tested`, `passes`, or `works` for changes that were only inspected. Execution alone is not successful validation.
