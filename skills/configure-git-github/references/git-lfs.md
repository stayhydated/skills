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

Inspect existing patterns with `git lfs track` and current LFS files with
`git lfs ls-files`. Choose a pattern narrow enough to match the intended assets.
From the repository root, quote the pattern so Git LFS receives the wildcard.
For example, to track layered source artwork directly under `design/`:

```sh
git lfs version
git lfs install --local
git lfs track 'design/*.psd'
git add -- .gitattributes design/cover.psd
git check-attr filter diff merge text -- design/cover.psd
git show :design/cover.psd | git lfs pointer --check --stdin
```

Inspect `core.hooksPath` before installation if hooks are managed or shared.
Preserve existing pre-push behavior using the integration instructions from
`git lfs install --local --manual`. Stage the generated attributes with the
asset. Expect `filter`, `diff`, and `merge` to resolve to `lfs`, and `text` to
be unset. The final command succeeds when the staged blob is an LFS pointer.
For already tracked matches, run `git add --renormalize -- 'design/*.psd'`
in a clean worktree and inspect the staged changes before committing.
[GitHub tracking guide](https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage) ·
[Git LFS installation and hooks](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-install.adoc)

## Historical blobs and rejected pushes

Conversion in a new commit leaves the original bytes in earlier commits. If a
push is rejected for an oversized blob, identify the commits that introduced
it. An unpublished branch may need only its unpushed commits converted.
`git lfs migrate info` inventories candidate objects and defaults to the current
branch's unpushed history. For a requested historical migration, confirm the
affected refs before using `git lfs migrate import`. Rewriting published
commits changes their IDs and requires a coordinated update of remote refs and
collaborator clones. Obtain authorization for that scope and retain a recoverable
copy of the original refs. [Git LFS migration manual](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-migrate.adoc)

## Verify the download path

After an authorized push, check out the pushed revision in a fresh clone with
an independent LFS cache. Run `git lfs pull` and `git lfs fsck`, then compare the
working file's SHA-256 with the pointer's `oid sha256` in
`git show HEAD:design/cover.psd`. This checks both remote availability and the
bytes a consumer receives. For GitHub Actions jobs that need the assets, set
`lfs: true` on the existing `actions/checkout` step. If consumers download
GitHub-generated ZIP or tar archives, check the repository's separate LFS
archive setting. [Actions checkout inputs](https://github.com/actions/checkout#usage) ·
[GitHub LFS archive settings](https://docs.github.com/en/repositories/working-with-files/managing-large-files/managing-git-lfs-objects-in-archives-of-your-repository)
