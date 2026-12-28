# Cargo test semantics

Use this pattern before selecting validation commands or explaining what a Rust test command proves. Cargo's test model and configuration affect which contracts are exercised, which targets are compiled, which lockfile is used, and which arguments are interpreted by Cargo versus the test harness.

## Default behavior to account for

- `cargo test` builds and runs selected test targets for selected packages. In common library crates this includes unit tests, integration tests, and doctests unless target selection changes that behavior.
- Package selection matters in workspaces. Prefer `-p <crate>` for focused validation, and expand to dependents only when a public API, shared fixture, feature, or workspace dependency change can affect them.
- Feature selection changes the tested contract. `--features`, `--all-features`, and `--no-default-features` can compile different APIs, dependencies, `cfg` branches, doctests, and examples.
- MSRV and package `rust-version` affect which test idioms are allowed. `assert_matches!` is available on the Rust 1.101 baseline, but a test-only cleanup must still compile on any explicitly declared lower-MSRV lane.
- Target selection changes both compilation and executability. Ordinary doctests also execute target binaries and need a working runner when they cannot run locally. Cross-target validation may be limited to `cargo check` when the target cannot run in the current environment; that check does not validate doctests.
- Arguments before `--` are Cargo arguments. Arguments after `--` are test harness arguments, such as a libtest filter option or `--test-threads=1`.
- `-j <n>` controls Cargo build parallelism. `-- --test-threads=<n>` controls libtest runtime test parallelism.
- `build.warnings = "deny"` can turn adjustable lint warnings in local packages into command failures. Report this as warning-policy evidence, not automatically as a behavioral regression.
- `resolver.lockfile-path` can select a non-default `Cargo.lock`; `--locked` applies to that configured lockfile. These two settings were stabilized in Cargo 1.97.
- Since Cargo 1.99, edition-2024 members can override inherited dependency `default-features`, including disabling defaults enabled in the workspace declaration. Inspect both workspace and member declarations, then test the affected member in isolation and relevant workspace combinations: disabling defaults on one edge does not turn off features enabled by another edge.
- On Cargo 1.101, `cargo test` defaults to `test` unless [`build.profile`](https://doc.rust-lang.org/cargo/reference/config.html#buildprofile) or `CARGO_BUILD_PROFILE` selects another profile. Explicit `--profile` or `--release` wins. Check the effective profile before comparing optimization, overflow checks, or debug assertions. `install.profile` applies to `cargo install`.
- Standard Cargo tests [ignore the profile's `panic` setting](https://doc.rust-lang.org/cargo/reference/profiles.html#panic). Even `cargo test --release` can unwind while the shipped application aborts.
- Cargo 1.101 [`trim-paths`](https://doc.rust-lang.org/cargo/reference/profiles.html#trim-paths) defaults to `"none"`. The `"object"` setting remaps paths in compiled artifacts, including panic locations. The `"all"` setting also affects compiler diagnostics and JSON messages. Check source mapping when comparing UI tests, backtraces, or coverage reports.
- Since Cargo 1.99, incremental compilation is disabled by default when the `CI` environment variable indicates CI. Inspect explicit configuration and `CARGO_INCREMENTAL` when interpreting build-time or cache differences; this does not change libtest runtime parallelism.
- Cargo 1.100 reports `cargo::unused_dependencies` for `[dependencies]` and `[build-dependencies]` only, and only for the selected packages and target-selection flags. `[dev-dependencies]` are unchecked, so test-only crates belong there. A clean lint run is not evidence that every member or dev-dependency is used.
- Cargo 1.100 changed the intermediate build-directory layout. Read test harness artifact paths from Cargo's JSON build messages. In CLI integration tests, use `CARGO_BIN_EXE_<name>` to locate the package executable under test.
- A configured `registry.global-min-publish-age` or per-registry `min-publish-age` makes the resolver skip recently published versions unless they are already locked. Record it when a fresh resolution, `cargo update`, or a lockfile-free lane picks different versions than another environment.
- On Rust 1.100, libtest accepts repeated `--test-threads` and `--color` arguments and the last one wins. Report the effective value when a runner script appends harness arguments.

See [Cargo lints](https://doc.rust-lang.org/cargo/reference/lints.html),
[workspace dependency inheritance](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#inheriting-a-dependency-from-a-workspace),
[Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html), and the
[Rust 1.100 release notes](https://doc.rust-lang.org/releases.html#version-11000-2026-11-12).
Validate lower-Cargo lanes separately; do not assume earlier editions or older
Cargo interpret the edition-2024 override, Cargo lints, or publish-age settings
identically. Distinguish stable
behavior from nightly-only Cargo changelog items.

## Test target selection

Common focused target selections:

- `cargo test -p <crate> <filter>` runs matching unit and integration tests for one package and may also build other relevant test targets.
- `cargo test -p <crate> --lib <filter>` narrows to the library test target.
- `cargo test -p <crate> --test <integration_test> <filter>` narrows to one integration test target.
- `cargo test --doc -p <crate>` runs the package's library doctests only.
- `cargo test -p <crate> --example <example_name>` runs tests for a selected example target when applicable.
- `cargo test -p <crate> --bins` or `--bin <name>` is relevant when binary targets contain unit tests or when binary-specific compilation matters.
- `cargo test --all-targets` does not include library doctests; run a separate `cargo test --doc` when those examples are affected.
- `cargo test --no-run` establishes compilation of selected non-doctest test targets, not successful execution.

Check reported test counts and ignored tests. A successful command with a filter
that matched zero tests does not prove the intended behavior.

Do not claim that a selected command proves doctests, examples, benches, target-specific builds, all feature combinations, warning-free policy, or a particular lockfile unless the command and applicable configuration actually select those contracts.

## Integration tests and binaries

For binary crates or crates with CLI targets, first consider Cargo's built-in binary path support before adding CLI test helper crates:

- Integration tests can use `CARGO_BIN_EXE_<name>` to locate the compiled binary for a package binary target.
- This is often enough for small CLI e2e tests that assert exit status, stdout, stderr, and filesystem effects.
- Add helper crates such as `assert_cmd`, `predicates`, or snapshot tools only when the repository already uses them, the user asks for standardization, or the addition is clearly labeled as **Recommended**.

## Working directories, configuration, and environment

- Test executables normally run with the package root as the working directory, but doctest compilation and execution have distinct rustdoc behavior.
- Avoid relying on incidental current-directory behavior when a test can use explicit fixture paths or `CARGO_MANIFEST_DIR`.
- Keep test environment assumptions visible: environment variables, locale, path separators, target OS, feature flags, and current time can all affect assertions and snapshots.
- Inspect `.cargo/config.toml`, parent-directory Cargo config, and relevant Cargo-home config when command semantics are material.
- cfg-specific `rustdocflags`, rustdoc `--emit` or `--remap-path-prefix`, warning policy, and lockfile-path configuration can make an apparently ordinary command cover a different contract than a plain host run.
- Since Rust 1.99, `doc(cfg(...))` is not a doctest filter. Inspect actual `cfg` gates and the selected features/target before claiming an example was skipped or exercised.

## Handoff discipline

When reporting validation, state exactly what the command covered. Examples:

- `Validated with: cargo test -p parser parse_round_trip` covers matching normal tests for that package under the active Cargo configuration, not all feature combinations.
- `Validated with: cargo test --doc -p parser` covers doctests under the selected package, target, feature, and rustdoc configuration, not integration tests.
- `Validated with: cargo check -p parser --target wasm32-unknown-unknown` covers target compilation, not runtime behavior on that target.
- `Validated with: cargo test --locked -p parser` covers the lockfile selected by the active Cargo configuration; identify it when `resolver.lockfile-path` is set.
