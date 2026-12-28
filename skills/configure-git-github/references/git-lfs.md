# Git Large File Storage

Use Git LFS for large source assets that contributors need at specific project
revisions, such as layered artwork or audio recordings. Git records a small
pointer containing the object's SHA-256 and size. The LFS server stores the
bytes. Consider ordinary Git for small, diffable inputs and release assets or
CI artifacts for reproducible build outputs. Check the host's per-file limit
and the owner's storage and bandwidth allowance. Each changed version consumes
its full size, and CI downloads can be a significant share of bandwidth.
[GitHub LFS overview](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage) ·
[LFS billing](https://docs.github.com/en/billing/concepts/product-billing/git-lfs)

## Track a new or existing asset

For an audit, check `git lfs version`, inspect the existing `.gitattributes`
files, and list managed paths with `git lfs ls-files`. Avoid `git lfs track`
while auditing. Even listing patterns can [install hooks](https://github.com/git-lfs/git-lfs/blob/v3.8.1/commands/command_track.go#L35-L49).

Before installing LFS, inspect `core.hooksPath` and the existing hooks.
On Git 2.54 or newer, `git hook list --show-scope pre-push` also shows hooks
defined in configuration. Check for an existing LFS hook to avoid duplicate
uploads. For managed or shared hooks, use `git lfs install --local --manual`
and integrate the printed instructions with the existing hook manager. Set
the attributes directly for those clones, for example
`design/*.psd filter=lfs diff=lfs merge=lfs -text`.
[Git hooks](https://git-scm.com/docs/git-hook) ·
[Git LFS installation](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-install.adoc)

For a clone with unmanaged hooks, track layered artwork directly under
`design/` from the repository root. Quote the pattern to preserve the wildcard.

```sh
git lfs install --local
git lfs track 'design/*.psd'
git add -- .gitattributes design/cover.psd
git check-attr --cached filter diff merge text -- design/cover.psd
git show :design/cover.psd | git lfs pointer --check --strict --stdin
```

Expect `filter`, `diff`, and `merge` to resolve to `lfs`, and `text` to be unset.
The final command verifies a canonical pointer in the index. To convert
already tracked matches, run `git add --renormalize -- ':(glob)design/*.psd'`
in a clean worktree before verification. The `glob` pathspec keeps `*` from
matching nested directories. Inspect the staged changes before committing.
[GitHub tracking guide](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage) ·
[Git pathspecs](https://git-scm.com/docs/gitglossary#def_pathspec) ·
[Pointer validation](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-pointer.adoc)

## Historical blobs and rejected pushes

Conversion in a new commit leaves the original bytes in earlier commits. If a
push is rejected for an oversized blob, identify the commits that introduced
it. An unpublished branch may need only its unpushed commits converted.
For a local inventory, `git lfs migrate info --skip-fetch` uses known remote
refs to estimate the current branch's unpushed history. Flag stale refs.
By default `git lfs migrate` refreshes refs from all remotes. For a requested
migration, confirm the affected refs and limit `git lfs migrate import` to
the intended paths with `--include`. Rewriting published
commits changes their IDs and requires a coordinated update of remote refs and
collaborator clones. Obtain authorization for that scope and retain a recoverable
copy of the original refs. [Git LFS migration manual](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-migrate.adoc)

## Verify the download path

After an authorized push, check out the pushed revision in a fresh clone with
an independent LFS cache. Run `git lfs pull` and `git lfs fsck --dry-run`, then compare the
working file's SHA-256 with the pointer's `oid sha256` in
`git show HEAD:design/cover.psd`. This checks both remote availability and the
bytes a consumer receives. If sparse checkout omits nested attributes, use
`GIT_ATTR_SOURCE=HEAD git lfs pull` with Git 2.42 or newer to read the
committed rules. Check that the intended asset is in the index.
[LFS pull](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-pull.adoc)

For GitHub Actions jobs that need the assets, set
`lfs: true` on the existing `actions/checkout` step. If consumers download
GitHub-generated ZIP or tar archives, check **Settings → Archives**. Archives
contain pointers by default. Including hosted LFS objects uses bandwidth.
[Actions checkout inputs](https://github.com/actions/checkout#usage) ·
[GitHub LFS archive settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/managing-git-lfs-objects-in-archives-of-your-repository)
