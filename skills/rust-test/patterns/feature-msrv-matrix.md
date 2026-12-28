# Feature, target, and MSRV matrix patterns

Use this pattern when behavior, compilation, public API shape, dependencies, doctests, examples, unsafe paths, or platform support changes under feature flags, target triples, `cfg` gates, `no_std`, WASM, embedded builds, or MSRV policy.

## Evidence to inspect

Before recommending matrix validation, inspect the relevant subset of:

- workspace and package `Cargo.toml` feature definitions, optional dependencies, and mutually exclusive feature notes;
- README support claims, crate docs, package metadata, and release policy;
- `rust-toolchain.toml`, package `rust-version`, CI MSRV jobs, and documented minimum supported Rust version;
- `.cargo/config.toml`, Cargo lints, dependency cooldowns, inherited `default-features`, profile selection, CI incremental defaults, `build.warnings` and `resolver.lockfile-path`, target-specific linker/config settings, cfg-specific rustdoc flags, and platform-specific `cfg`s;
- existing CI matrices, `cargo hack` usage, target check jobs, `no_std` checks, WASM checks, and embedded recipes.

## Feature validation discipline

- Test default features when they are the normal user contract.
- Test `--no-default-features` when disabled-default support is claimed or changed.
- Test `--features <feature>` for each affected feature-gated contract.
- Test `--all-features` only when features are compatible.
- For mutually exclusive features, use documented combinations rather than forcing `--all-features`.
- Prefer targeted feature combinations over exhaustive powersets when features are numerous or expensive.
- Include doctests or examples separately when public docs or examples are feature-gated.
- `assert_matches!` is available on the Rust 1.101 baseline, but do not introduce it or another current API when an explicitly declared lower-MSRV lane cannot compile it.
- Consult the [baseline API contracts](rust-1-101-testing-baseline.md) only when
  the affected feature or target exposes those APIs.

## Target and MSRV validation discipline

- Use `cargo check --target <target>` when the target is compile-only in the current environment.
- Use `cargo test --target <target>`, including `--doc`, only when the target can execute locally or in a working configured runner. Follow [doctest validation](doctests-and-examples.md#validation) when only snippet compilation can be checked.
- For `no_std`, WASM, or embedded contracts, prefer the repository's documented check recipe over invented commands.
- For WASM contracts on the Rust 1.101 baseline, treat linker and ABI failures as target-validation evidence; do not assume a host test run proves the WASM boundary.
- For MSRV, use the repository's documented toolchain or CI job. Do not claim MSRV validation unless the command actually ran under the minimum supported toolchain.
- If `resolver.lockfile-path` is configured, identify the selected `Cargo.lock` for each toolchain lane and verify that every claimed toolchain lane supports the active configuration.
- If `build.warnings = "deny"` is configured, report warning-policy failures separately from behavioral test failures and verify whether older toolchain lanes honor the setting.

## Rust 1.101-specific matrix notes

Use the [baseline pattern](rust-1-101-testing-baseline.md) when a test change
depends on Rust 1.101. Keep matrix guidance narrow:

- Exercise allocator-generic code with `Global` and each supported allocator.
  For MSRVs before 1.100, verify any use of `!` outside function return types
  or APIs that depend on `Infallible` being an alias.
- A configured minimum publish age can make lockfile-free or minimal-version
  lanes resolve differently from local runs; record it per lane.
- `cargo::unused_dependencies` and `cargo::missing_lints_inheritance` are Cargo
  1.100 lints. Older Cargo lanes do not report them, and `build.warnings` policy
  can turn them into failures only on lanes that emit them.
- `wasm32-wasip3` is Tier 2 and `i686-pc-windows-gnu` is Tier 2 without host
  tools on 1.100; neither change adds the target to the repository's supported
  matrix. ARM ABI-altering target features are hard errors, so matrix flags that
  previously warned now fail.
- Since Cargo 1.99, edition-2024 members can override inherited
  `default-features`, including disabling workspace defaults. Test affected
  members in isolation and relevant workspace combinations: features enabled by
  other dependency edges are still unified. A root-package
  `--no-default-features` run does not by itself prove dependency defaults are off.
- Validate inherited overrides on lower-Cargo lanes separately; do not silently
  raise the repository's MSRV to match the skill baseline.
- Compare [effective profiles and path remapping](cargo-test-semantics.md#default-behavior-to-account-for)
  across lanes. Older Cargo may ignore `build.profile` or reject `trim-paths`.
  Record CI incremental settings when comparing build behavior.
- Cargo `build.warnings` and `resolver.lockfile-path` can make otherwise identical
  commands use different failure policy or dependency state. These settings
  stabilized in Cargo 1.97.
- `Atomic*` view APIs can depend on target atomic support and primitive alignment;
  include the relevant `cfg` and compile target.
- Algebraic floating-point tests must tolerate optimization-dependent results and
  may need release-mode or benchmark evidence where vectorization is the claim.
- C-variadic ABI behavior, filesystem timestamp resolution, symlink handling,
  Emscripten exception handling, Solaris file locking, Thumb support, and other
  target claims require the repository's target job rather than host inference.
- `riscv64gc-unknown-linux-musl` has been Tier 2 with host tools since 1.99 (the
  release notes spell it `riscv64-unknown-linux-musl`); this
  does not automatically add it to the repository's supported target matrix.
- Since 1.99, `doc(cfg(...))` does not filter doctests. Validate actual feature and target
  gates; cfg-specific `rustdocflags`, `--emit`, and `--remap-path-prefix` can also
  affect doctest compilation or generated documentation.
- v0 symbols, version-specific escaping, Unicode 18 data, `!` type names, and
  rustfmt module discovery can change
  expectations without changing runtime behavior; normalize or review them
  intentionally.

See the [Rust 1.101 release notes](https://doc.rust-lang.org/releases.html#version-11010-2026-12-24)
and [workspace dependency inheritance](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#inheriting-a-dependency-from-a-workspace).

## Focused matrix commands

Use only commands supported by repository evidence:

- `cargo test -p <crate> --no-default-features` for disabled-default support.
- `cargo test -p <crate> --all-features` when features are compatible.
- `cargo test -p <crate> --features <feature>` for one feature-gated contract.
- `cargo test -p <crate> --features <feature_a>,<feature_b>` for a specific
  compatible feature combination.
- `cargo check -p <crate> --target <target>` for compile-only target validation.
- `cargo test -p <crate> --target <target>` when the target can execute.
- `cargo test --doc -p <crate> --target <target>` for affected target-specific
  doctests when a working execution environment is available.
- The repository's documented MSRV toolchain command or CI job for its minimum
  supported version.

## cargo-hack guidance

Use `cargo hack` only when the repository already uses it or when clearly labeled as **Recommended** in a strategy or audit. It is useful for feature-combination and version-range validation, but it should not become implicit repository policy.

Common recommended shapes:

- `cargo hack --each-feature --no-dev-deps check`
- `cargo hack --feature-powerset --no-dev-deps check`
- `cargo hack --feature-powerset --depth 2 --no-dev-deps check`
- `cargo hack --version-range <min>..=<max> check`

Avoid exhaustive feature powersets when they are too slow or semantically invalid. Prefer `--depth`, documented groups, or CI-evidenced combinations.

## Handoff

State which axis was validated and which was not:

- `Validated with: cargo test -p my_crate --no-default-features`
- `Validated with: cargo check -p my_crate --target wasm32-unknown-unknown`
- `Reviewed only; not executed because: MSRV toolchain is not installed in this environment.`
- `Not validated; outside requested scope: full feature powerset requires adopting cargo-hack.`
