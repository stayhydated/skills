---
name: rust-test
description: >
  Design, edit, or audit mock-free Rust tests and choose focused Cargo checks.
  Use for regressions, doctests, compiler diagnostics, fixtures and snapshots,
  async or unsafe code, fuzzing, benchmarks, flaky tests, coverage, and
  feature, target, or MSRV validation.
---

# Rust tests

Start with the behavior the user wants to prove and the evidence that would
distinguish a regression from a correct result. Follow the repository's
harnesses, fixture layout, naming, runners, and expectation workflow. Use
this skill for non-Rust testing only when the repository explicitly routes it
here.

## Mock-free testing

Decline mock-object tests that verify internal call arguments, counts, or
ordering. They can break during a refactor even when behavior is unchanged.
Explain the tradeoff briefly and offer a test of the observable outcome.

Exercise the smallest real boundary that proves the behavior. When that is
impractical, use a deterministic stub or lightweight fake to supply inputs.
Assert on state, output, artifacts, or public protocol effects. For example,
verify the bytes a client sends to a local HTTP server instead of counting
calls to its transport helper. If no such test fits the request, describe
the missing boundary. Leave unrelated mocks alone.

## Idiomatic Rust requirement

All test code, helpers, harness examples, and recommendations must use idiomatic
Rust for the repository's edition and MSRV, not merely compile.

- Prefer ordinary `#[test]` functions, focused test modules, and the established
  runtime or harness over unnecessary custom test infrastructure.
- Keep setup small and ownership clear. Use borrowing, moves, and RAII for
  fixtures and cleanup rather than needless clones, shared mutable state, or
  leaked resources.
- Use `assert_eq!`, `assert_ne!`, `assert!`, or suitable pattern assertions for
  observable behavior. Do not use `debug_assert*` for checks that must also run
  in release tests. `?`, `unwrap`, and `expect` are appropriate for expected-success
  test setup; assert expected failures explicitly instead of propagating them.
- Isolate per-test resources. Prefer child-specific `Command::env` and
  `Command::current_dir` over process-global environment or directory mutation.
- Review assertion strength, error handling, fixture lifetimes, and cleanup;
  passing tests or Clippy does not replace that review.

Mock-free testing is this skill's explicit policy, not a definition of Rust
idiomaticity. Keep the policy and the language-level guidance distinct.

## Boundary with the Rust core and extra skills

Use this skill to assess whether a test proves the behavior. For production
code, use BeautifulRust's `rust-best-practices` with `rust-best-practices-extra`
when available. Apply the mock-free policy here if the core recommends mock
objects. Address production design only when it affects the tested contract
or the user requests it.

## Rust 1.101 test-specific baseline

Assume **Rust 1.101 stable** and **edition 2024** unless the repository explicitly
declares a lower MSRV or the user gives a different target. Respect existing
`rust-toolchain.toml`, CI, `Cargo.toml`, workspace lints, target support, and
public API stability before introducing an API that exceeds the declared MSRV.
Read [the baseline pattern](patterns/rust-1-101-testing-baseline.md) for API edge
cases, compiler/expectation compatibility, and target-specific contracts. It
distinguishes the [Rust 1.101 release delta](https://doc.rust-lang.org/releases.html#version-11010-2026-12-24)
from carried-forward behavior; earlier stabilization dates are not reset by this
baseline update.

Use [assertion guidance](patterns/automated-testing.md#prefer-assert_matches-for-variant-checks),
[Cargo semantics](patterns/cargo-test-semantics.md#default-behavior-to-account-for),
and [doctest compatibility guidance](patterns/doctests-and-examples.md#rust-1101-compatibility)
when those surfaces change. Keep all version-specific guidance test-scoped.

## Choose the test and validation scope

- Match the smallest test to the failure. Use a unit test for local logic, an
  integration or end-to-end test for a public workflow, a doctest for an
  executable API example, and a compile-fail or UI case for a compiler contract.
- Prefer structural assertions for errors, variants, spans, exit codes, and
  machine-readable fields. Use `assert_matches!` for one pattern when the
  mismatched value should be printed. Compare exact wording only when the
  wording itself is part of the contract.
- Use snapshots or goldens for reviewable deterministic output. Normalize only
  incidental variation. Preserve required ordering and fields under test,
  and review each changed expectation before accepting it.
- Use property tests for invariants, fuzzing for broad input spaces, and the
  existing benchmark harness for performance. Preserve the input or workload
  that exposed a failure. Follow the [dependency policy](#dependency-boundary)
  before introducing any tool.
- For concurrent work, synchronize on observable progress, join tasks and
  control time when needed. Use retries and serial execution to investigate
  flakes. Fix the scheduling assumption or shared resource behind them.
- For unsafe code, FFI, atomics or custom allocators, pair public behavior tests
  with checks of the relevant invariants. Run applicable configured checks such
  as Miri, sanitizers or loom. A passing functional test cannot establish
  soundness.
- Start with the affected package. Include dependents when public APIs or
  shared fixtures changed. Check Cargo configuration, effective profiles,
  selected features, targets, MSRV and test counts before reporting coverage.
  Run doctests separately when the selected command excludes them.

## Evidence tiers

Use the narrowest evidence tier that can answer the request.

- **Tier 0 — Brief explanation or command recommendation:** inspect only directly relevant manifest, runner, or command-semantics facts when available. Do not perform full repository reconnaissance.
- **Tier 1 — Focused test patch:** inspect the affected crate manifest, nearby tests, relevant fixtures/snapshots/expectations, and the narrowest validation command.
- **Tier 2 — Cross-surface patch or audit:** inspect workspace manifests, CI/runner files, feature flags, affected packages, target/MSRV policy, expectation-file workflows, and dependent crates when public APIs or shared fixtures changed.
- **Tier 3 — Tool adoption or strategy:** inspect current tool usage, CI policy, MSRV, feature/target matrix, dev-dependency policy, maintenance burden, and whether the tool should be current policy or only **Recommended**.

If required evidence is missing, state the evidence limit and proceed with a conservative recommendation rather than inventing repository policy.

## Output modes

For substantive work, declare the mode before the main response:

- **Patch:** edit tests, fixtures, snapshots, benchmarks, fuzz targets, expectations, or validation guidance with minimal changes.
- **Audit:** review an existing Rust test suite or proposed test plan and return findings by severity.
- **Strategy:** propose a focused test approach for a specific Rust change.
- **Checklist:** apply `checklists/rust-test-checklist.md`.

For brief explanations or command recommendations that do not patch or audit files, keep the response concise while preserving evidence and validation boundaries.

When ambiguous, choose Audit for existing tests and Strategy for a planned change. Choose Patch only when the user authorizes edits. Audit, Strategy, and Checklist are read-only: an obvious correction is a finding, not permission to apply it.

In read-only modes, propose fixes without modifying tests, fixtures, snapshots, goldens, diagnostics, or other repository files. Do not run formatters, generators, or expectation-acceptance commands that mutate the checkout. Use non-mutating checks or an isolated temporary copy when validation would write outputs. This boundary governs every supporting pattern and checklist, including mock replacement and expectation updates. In Patch mode, change only the authorized surfaces and preserve unrelated user edits.

### Audit severities

- **Critical:** likely to hide regressions, accept wrong public behavior, make tests non-deterministic, update expectations without review, or measure performance in a misleading way.
- **Important:** likely to make tests brittle, mock implementation details, miss public seams, run too broadly or slowly, add noisy benchmark/fuzz gates, or poorly align with public contracts.
- **Nice to have:** improves naming, fixture organization, diagnostics, benchmark grouping, fuzz corpus hygiene, review ergonomics, or validation targeting.

## Pattern map

Read only the patterns that apply to the requested contract.

- `patterns/automated-testing.md`: core unit, integration, doctest, assertion, parameterized, and snapshot test shape.
- `patterns/rust-1-101-testing-baseline.md`: Rust 1.101 test-specific assertion, library-API, Cargo/rustdoc, compiler, target, and expectation-compatibility guidance without broad code-style overlap.
- `patterns/cargo-test-semantics.md`: Cargo package/target/feature/doctest/libtest command semantics and what a validation command proves.
- `patterns/boundary-and-e2e.md`: public seams, integration/e2e tests, CLI binary integration, refusing mock-object tests, and choosing contract-focused substitutes.
- `patterns/doctests-and-examples.md`: doctests, README examples, rustdoc mechanics, `no_run`, `compile_fail`, and public API samples.
- `patterns/insta-snapshots.md`: when and how to use `insta` snapshots.
- `patterns/compile-fail-and-diagnostics.md`: proc-macro, compiler diagnostic, doctest compile-fail, `trybuild` expectation workflows, and UI-test patterns.
- `patterns/fixtures-and-golden.md`: fixtures, golden files, generated output, structural assertions, and deterministic comparisons.
- `patterns/property-and-fuzz.md`: property tests, fuzz targets, corpus handling, and minimized regressions.
- `patterns/async-concurrency-and-time.md`: async runtimes, cancellation, channels, fake time, concurrency, and flake-resistant scheduling tests.
- `patterns/flaky-tests.md`: nondeterministic failure triage, retry policy, serial execution limits, and root-cause stabilization.
- `patterns/unsafe-and-memory.md`: unsafe code, FFI, atomics, custom allocators, Miri, sanitizer, loom, and memory-invariant validation.
- `patterns/benchmarks-and-performance.md`: Criterion, `cargo bench`, benchmark layout, and performance validation.
- `patterns/feature-msrv-matrix.md`: feature combinations, target triples, `no_std`/WASM/embedded support, MSRV, and `cargo hack` guidance.
- `patterns/coverage-and-mutation.md`: coverage and mutation-testing as supporting evidence for test strength.
- `patterns/validation.md`: focused Rust validation wording and command selection.
- `checklists/rust-test-checklist.md`: final review checklist.

## Dependency boundary

Do not add or recommend a mocking framework. Follow these rules for other
test dependencies, runners and validation tools:

- Adopt a tool in a patch only if the relevant workspace already uses it,
  repository policy calls for it, or the user requested its introduction.
- In an audit or strategy proposal, label a new tool **Recommended** and
  explain the tradeoff. Leave the repository unchanged.

When adding a dev-dependency or tool-specific dependency, follow the repository's existing dependency placement, feature, workspace-version, MSRV, CI, and target-platform conventions.

## Final response format

Include applicable items:

- selected mode;
- tests, fixtures, snapshots, benchmarks, fuzz targets, expectations, or files changed/audited;
- evidence used for the test strategy;
- validation performed with exact commands;
- snapshot/golden/diagnostic/corpus/benchmark expectations reviewed or not reviewed;
- validation not performed and why;
- attempted validation failures and whether they appear related to the change;
- remaining risks or missing evidence.

Use exact validation wording:

- `Validated with: <command>` only when the command ran successfully.
- `Attempted validation with: <command>` when the command ran but failed; include the relevant failure summary and whether the failure appears related to the change.
- `Reviewed only; not executed because: <reason>` for static review without execution.
- `Not validated; missing repo access / command unavailable / outside requested scope: <reason>` when validation was not possible or not attempted.
