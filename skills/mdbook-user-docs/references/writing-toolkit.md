# User documentation writing toolkit

Use this reference when the correct structure or Markdown element is not obvious.

## Select the right element

| Information shape | Prefer | Avoid |
|---|---|---|
| One claim or explanation | Short paragraph | A one-item list |
| Several independent facts | Bullets | A wide table with empty cells |
| Required sequence | Ordered list | Bullets that hide ordering |
| Repeated fields across items | Table | Repeating the same prose pattern |
| Exact syntax or input | Fenced code block | Inline code longer than one line |
| Branching decision | Small flowchart | A long nested list |
| Interaction over time | Sequence diagram | Paragraphs that repeatedly name actors |
| Lifecycle | State diagram | A vague list of status names |

## Page patterns

### How-to

1. State the outcome.
2. List only real prerequisites.
3. Give the shortest safe procedure.
4. Provide a success check.
5. Add focused troubleshooting.
6. Link to a related concept or reference page instead of expanding scope.

### Tutorial

A tutorial should produce a working result through a controlled path. Use checkpoints so a reader can detect drift early. Do not make the tutorial carry every option or edge case; link to reference material.

### Concept

Start with a one-paragraph mental model. Then explain boundaries, observable behavior, and implications. Examples should clarify the model, not become an unrelated procedure.

### Reference

Use stable headings and predictable field tables. Put normative statements close to the syntax or option they govern. Separate defaults, valid values, constraints, and version notes.

For a glossary, use [definition lists](https://rust-lang.github.io/mdBook/format/markdown.html#definition-lists) when the renderer supports them. The default mdBook 0.5 HTML renderer gives each term a linkable anchor unless `output.html.definition-lists` is disabled.

For options with comparable fields, use a table.

| Field | Required | Default | Meaning |
|---|---:|---|---|
| `endpoint` | Yes | - | Service URL used for requests |
| `timeout` | No | `30s` | Maximum time allowed per request |

### Migration

Name the affected versions and who needs to act. Show the same task before and after the change, then give a check for the new behavior. Explain rollback limits before any irreversible step.

### Troubleshooting

Start with the symptom the user can observe. Prefer a compact table when causes and actions are independent.

| Symptom | Likely cause | Action |
|---|---|---|
| Command exits with code 2 | Invalid argument | Run with `--help` and correct the named option |
| Request times out | Endpoint is unreachable or slow | Verify connectivity, then increase `timeout` only if the endpoint is healthy |

Do not list speculative causes without a way to distinguish them.

## The internal-detail relevance test

Apply the [implementation-detail gate](../SKILL.md#4-apply-the-implementation-detail-gate) when deciding whether to explain a mechanism. For example:

Instead of:

> The coordinator spawns a background Tokio task and sends work through an MPSC channel.

Write:

> The command returns before processing finishes. Run `status` to confirm completion. Processing continues asynchronously, so completion order can differ from submission order.

The mechanism is included only to explain timing and ordering.

## Tables

Use tables when readers will compare rows or scan by field. A good table has:

- A single comparison dimension per column.
- Short cells that can be understood without hidden context.
- Consistent units and value formats.
- Notes below the table for exceptions.

Convert a table back to prose when it has one row, mostly empty cells, or paragraphs inside cells.

## Diagrams

### Decision table

| Need | Diagram type | Typical user-facing use |
|---|---|---|
| Branching steps | `flowchart` | Setup choices, recovery paths |
| Requests and responses | `sequenceDiagram` | Authentication, webhook delivery |
| Status transitions | `stateDiagram-v2` | Job, deployment, or resource lifecycle |
| Data relationships | `erDiagram` | Only when users author or query the data model |

### Diagram rules

- Verify Mermaid or the relevant renderer is configured and available through `book.toml`, the build wrapper, dependency files, or CI.
- Match the syntax to the installed renderer version.
- Use a left-to-right direction for short processes and top-to-bottom for deeper branching.
- Keep labels reader-facing. Do not leak class or module names without a user need.
- Keep edge labels short and meaningful.
- Explain the key path in text. Keep labels legible at normal width. For large screenshots, check the theme's [built-in image zoom](https://rust-lang.github.io/mdBook/format/markdown.html#zoom-in) before proposing a plugin. The default HTML theme supports it from mdBook 0.5.4.
- Split a diagram that needs a legend, tiny text, or more than one visual purpose.

Sequence example:

````markdown
```mermaid
sequenceDiagram
    participant U as User
    participant C as CLI
    participant S as Service
    U->>C: Run command
    C->>S: Submit request
    S-->>C: Return job ID
    C-->>U: Print job ID
```
````

Text after the diagram should state the consequence, for example: "The command confirms submission, not completion; use the job ID to check status."

## Portable callouts

The default HTML renderer in mdBook 0.5 enables native admonitions. Check the
book's version, renderer, and `output.html.admonitions` setting. Use the book's
configured syntax if a preprocessor supplies its callouts. [mdBook admonitions](https://rust-lang.github.io/mdBook/format/markdown.html#admonitions)

```markdown
> [!NOTE]
> This setting affects new jobs only.
```

When the target renderer lacks admonition support, use ordinary Markdown
blockquotes:

```markdown
> **Note:** This setting affects new jobs only.

> **Warning:** Rotating the key immediately invalidates existing sessions.
```

Reserve warnings for credible harm, data loss, security exposure, or difficult rollback. Do not turn routine information into callouts.

## Source-backed examples

Check the [mdBook feature rules](../SKILL.md#6-use-mdbook-features-safely) first.
Resolve paths relative to the including file. Prefer a named region delimited
by matching `ANCHOR: basic` and `ANCHOR_END: basic` comments over line numbers.
Use `{{#include ../../examples/client.rs:basic}}` for a self-contained excerpt.
When a Rust excerpt depends on setup elsewhere in the file, use
[`rustdoc_include`](https://rust-lang.github.io/mdBook/format/mdbook.html#including-a-file-but-initially-hiding-all-except-specified-lines)
to test the full example while displaying the selected region. Readers can
expand hidden lines, so review the entire file for publication.

````markdown
```rust
{{#rustdoc_include ../../examples/client.rs:basic}}
```
````

Check `[rust].edition` in `book.toml` when examples depend on a particular Rust
edition. Use [`rust,no_run`](https://rust-lang.github.io/mdBook/format/mdbook.html#rust-code-block-attributes)
for examples that should compile without running. Use `rust,noplayground` to
keep local tests while hiding the online Run button. Follow the
[validation workflow](../SKILL.md#8-validate-and-inspect-the-final-diff) for each language.

## Link and navigation language

Use descriptive links:

- Good: `See [configure retries](retries.md#configure-retries).`
- Weak: `Click [here](retries.md).`

A `SUMMARY.md` label should tell readers what they will learn or do. Prefer "Configure authentication" over "Authentication details" when the chapter is procedural.

When link-checking setup is in scope, [mdbook-linkcheck2](https://github.com/marxin/mdbook-linkcheck2) can run alongside the HTML renderer. Check the deployment path when adding a second renderer. By default the HTML output moves from `book/` to `book/html/`.

## Structural-density review

Length is a diagnostic signal, not a quality score. Keep a long block when it expresses one coherent idea clearly; restructure it when length reveals mixed purposes or weak navigation.

| Signal to review | Question to ask | Typical correction |
|---|---|---|
| Paragraph longer than five sentences | Does it contain more than one claim, action, condition, or decision? | Split at the change in purpose; use a list only when the items are genuinely parallel |
| List longer than seven to ten items | Can readers recognize meaningful categories or repeated fields? | Group under labels, use a compact table, or move exhaustive items to reference material |
| Procedure longer than ten steps | Does it cross setup, execution, verification, or recovery boundaries? | Divide it into named phases and add checkpoints without changing the required order |
| Section with its own prerequisites, workflow, model, or troubleshooting path | Can it be understood and linked independently? | Promote it to a focused chapter or page |
| Table wider than four columns or containing prose-heavy cells | Is it comparing one consistent dimension? | Split or transpose it, shorten cells, or return nuanced material to prose |
| Code block teaching several independent concepts | What single lesson should the reader retain? | Use separate examples with explicit purposes |
| Diagram answering more than one question | Are multiple abstraction levels or flows competing? | Create smaller diagrams, each with one stated conclusion |
| Heading followed by one ordinary sentence | Does the heading provide navigation, a stable anchor, or reference value? | Merge it into the surrounding section when it does not |

Also review a section that visually dominates its chapter. Size alone does not require a split, but dominance often indicates a hidden second task, an exhaustive option catalog, or edge cases that belong on a follow-up page.

Do not fragment cohesive definitions, warnings, or short reference entries solely to satisfy these thresholds. Avoid a sequence of tiny paragraphs or headings that makes readers reconstruct one idea across many blocks.

## Concision pass

After drafting:

1. Run the structural-density review and resolve only the signals that reveal mixed purposes or poor scanning.
2. Delete introductory sentences that repeat the heading.
3. Remove facts that do not change user understanding or action.
4. Replace repeated caveats with one scoped note.
5. Turn repeated field descriptions into a table.
6. Replace vague references such as "this" or "it" with the actual subject.
7. Shorten examples to the lines needed for the lesson.
8. Move advanced variants to a linked page.
9. Ensure every section earns its heading.
