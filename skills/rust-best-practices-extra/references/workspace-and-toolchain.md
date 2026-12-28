# Workspace and Toolchain Preferences

These are house-style additions to BeautifulRust. Preserve existing manifests,
profiles, and CI unless changing them is within the user's request.

## Shared Dependencies

Prefer declaring shared direct dependencies in the workspace root's
`[workspace.dependencies]` table. Inherit them in member manifests with the
explicit `{ workspace = true }` inline-table form when the members can share the
same version and source. Prefer this form to dotted
`dependency.workspace = true` syntax so member-specific settings such as
`features` can be added to the same declaration. Keep a declaration member-local,
or use explicitly renamed workspace dependencies, when members genuinely
require different direct versions, sources, or feature defaults that their
supported Cargo versions and editions cannot express through inheritance. A transitive
disagreement, such as two dependencies requiring semver-incompatible versions
of a third crate, is not by itself a reason to keep the direct dependencies
local: Cargo resolves transitive versions independently and may build multiple
semver-incompatible versions.
Account for resolver failures and crates whose native `links` declarations
prevent multiple versions from coexisting.

Since Cargo 1.99, edition-2024 members can override inherited `default-features`,
including `{ workspace = true, default-features = false }` when the workspace
enables defaults. This does not disable features enabled by other dependency
edges. Inspect feature unification and validate lower-Cargo lanes before using
this form; earlier editions and toolchains do not provide the same override.
See [inheriting workspace dependencies](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#inheriting-a-dependency-from-a-workspace).

## Cargo Lints

Prefer sharing Cargo lint levels through `[workspace.lints.cargo]` alongside the
`rust`, `rustdoc`, and `clippy` tables when the repository centralizes lints.
Every member that should inherit them needs `workspace = true` in its `[lints]`
table. Since Cargo 1.100, `cargo::missing_lints_inheritance` warns when a
member omits that table entirely.

Check inheritance before upgrading a workspace dependency or raising an MSRV.
[`unused_workspace_dependencies`](https://doc.rust-lang.org/cargo/reference/lints.html#unused_workspace_dependencies)
and [`unused_workspace_package_fields`](https://doc.rust-lang.org/cargo/reference/lints.html#unused_workspace_package_fields)
flag root entries inherited by **no** member. Even with no warning, an
individual package can still declare its own version. Inspect the affected
members and preserve deliberate exceptions.

Treat the warn-by-default `cargo::unused_dependencies` lint as manifest feedback.
Put test-, example-, and benchmark-only dependencies in `[dev-dependencies]`,
remove unused ones, and allow the lint only narrowly for a documented
feature-pinning false positive. The lint checks only the dependency tables for
the selected packages and targets, so a clean `cargo check -p <crate>` does not
prove that other members or `[dev-dependencies]` are clean. Even
`--all-targets` skips development dependencies. See the
[Cargo lint reference](https://doc.rust-lang.org/cargo/reference/lints.html#unused_dependencies).

## Warning Policy

When a repository intentionally requires every ordinary Cargo build, check, or
test of local packages to reject lint warnings, use Cargo's `build.warnings`
configuration instead of a global `RUSTFLAGS=-Dwarnings` override:

```toml
[build]
warnings = "deny"
```

Use this when the repository has adopted warning-free builds as policy. The
setting was stabilized in Cargo 1.97. Keep an explicit
`cargo clippy ... -- -D warnings` command for Clippy-specific review. When a
separate lower-MSRV lane exists, validate its behavior independently instead of
assuming it interprets the active Cargo configuration identically.

## CI Quality Jobs

Prefer explicit CI jobs for documentation and package validation instead of
burying those checks inside a broad test script:

```sh
cargo doc --workspace --all-features --no-deps --locked
cargo publish --workspace --dry-run --locked
```

Use the documentation example only when the features can coexist. For
workspaces with release-order tooling, use the repository's release
plan or package dry-run command instead of forcing a plain workspace publish. For
intentionally unpublished workspaces, use the narrow package assembly check that
matches the repository's packaging contract.

Do not add Linux mold linker setup as a default CI or `.cargo/config.toml`
requirement. Keep linker overrides opt-in and repository-evidenced; CI should
prefer the stock runner toolchain unless the repository documents a real linker
requirement.

## Workspace Profiles

Preserve existing profiles unless tuning is in scope. With Cargo 1.101, inspect
[`build.profile`](https://doc.rust-lang.org/cargo/reference/config.html#buildprofile)
and `install.profile` before assuming the default profile for a command.
Pass `--profile` explicitly when the choice affects a benchmark or CI artifact.

For distributed builds, consider
[`trim-paths = "object"`](https://doc.rust-lang.org/cargo/reference/profiles.html#trim-paths)
in `[profile.release]` to remap local paths in binaries. The `"all"` setting
also remaps diagnostics, which can break editor links. Check symbolication
and coverage before adopting either. Keep `*.trim-paths.json` debugger maps
private because they contain original paths.

Measure the following settings against Cargo's defaults before adopting them
in a runtime-heavy workspace targeting Rust 1.101.

```toml
[profile.dev]
codegen-units = 16
debug = "limited"
opt-level = 1
split-debuginfo = "unpacked"

[profile.dev.package."*"]
opt-level = 3

[profile.release]
codegen-units = 1
lto = "thin"
opt-level = 3
```

Cargo 1.99 added a built-in `debug` profile, which currently inherits `dev`.
The profile name is distinct from the `debug` debuginfo setting above. Do not
rename existing profiles mechanically. Incremental compilation is disabled by
default when Cargo detects CI through the `CI` environment variable; inspect
explicit configuration and `CARGO_INCREMENTAL` before comparing build timings.
See [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)
and the [Rust 1.99 Cargo changes](https://doc.rust-lang.org/releases.html#1.99.0-Cargo).

Use `debug = "limited"` when stack traces and module context are enough.
Prefer per-package overrides when only a few dependencies dominate runtime.
For one hot or size-sensitive function, Rust 1.101 offers
[`#[optimize(speed)]`, `#[optimize(size)]`, and `#[optimize(none)]`](https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/#per-function-configurable-optimizations).
These compiler hints also affect nested closures. Measure in an optimized
profile because they currently have no effect at `opt-level = 0`.

ThinLTO and fewer codegen units can improve optimized output at the cost of build
time; measure the trade-off instead of promising a universal speedup. Verify
`split-debuginfo` support on the repository's targets. Add `panic = "abort"` or
`strip = true` only for deliverable binaries that intentionally trade panic
unwinding or symbols for size.
