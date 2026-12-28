# Mode handoffs

Start with one sentence naming the mode and the requested paths. Use the matching structure below, then report checks using the exact applicable lines in [Validation wording](../SKILL.md#validation-wording). Include assumptions, unresolved conflicts, missing evidence, and actionable next steps when relevant. Omit empty sections. Keep these handoffs out of generated `AGENTS.md` files.

## Draft mode handoff

Identify the guide created or presented for review. Explain which requirements and repository evidence informed its main rules. If the file was not written, supply the full draft.

## Patch mode handoff

Identify changed paths and summarize the edits. Explain the evidence behind changed commands, removed rules, or new conventions. For proposed or unapplied edits, provide a unified diff or exact replacement sections.

## Audit mode handoff

Lead with findings in descending severity. Give the location, evidence, risk, and concrete fix for each. If none surfaced, say so and state the reviewed scope.

- **Critical** findings can cause incorrect edits, broken commands, inaccurate validation claims, stale public contracts, weakened checks, or unsafe assumptions about the entire repository.
- **Important** findings obscure ownership, drop useful agreements, miss required synchronization, duplicate substantial guidance, or mistake a recommendation for policy.
- **Nice to have** findings improve readability, navigation, or examples without materially affecting correctness.

## Alignment mode handoff

For each discrepancy, give the guide's claim, the conflicting evidence, and a proposed correction. Identify whether the guide is stale or implementation falls short of intended policy. Distinguish areas that matched from those left unchecked.

## Checklist mode handoff

Group [checklist items](../checklists/agent-guide-audit.md) by **Pass**, **Fail**, **Not applicable**, and **Not checked**. Cite evidence and a proposed fix for each failure. Give a reason for each unchecked item. A missing source of evidence alone cannot establish failure.
