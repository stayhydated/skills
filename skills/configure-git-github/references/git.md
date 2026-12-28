# Git repository and client settings

## Attributes and line endings

Start with `git ls-files --eol` to inspect the index, working tree, and
applicable text policy. Check nested `.gitattributes`, existing Git LFS filters,
byte-exact fixtures, and editor rules before changing a pattern. Later matching
lines override earlier ones per attribute, and rules closer to a file can
override root rules. [Git attributes](https://git-scm.com/docs/gitattributes)

For a mixed-platform project, start with automatic text detection. Add patterns
for file types the project actually ships. This example assumes shell scripts
need LF, Windows command files need CRLF on checkout, and PNG images are ordinary
tracked assets.

```gitattributes
*       text=auto
*.sh    text eol=lf
*.cmd   text eol=crlf
*.png   binary
```

Normalized text uses LF in the index. The `eol` setting controls checkout.
If the project requires LF in every text checkout, use `* text=auto eol=lf`
and keep specific exceptions below it. Mark byte-exact fixtures `-text` even
when their contents look textual. Preserve any existing LFS filter, merge,
diff, and `-text` attributes on managed paths. [Git attributes](https://git-scm.com/docs/gitattributes)

For an existing repository, review the migration in a clean worktree so that
renormalization cannot stage unrelated tracked edits. From the repository
root, stage the attributes file explicitly, then reapply filters to tracked
files. Substitute representative project paths for the example paths below.

```sh
git add -- .gitattributes
git add --renormalize .
git check-attr --cached text eol diff merge filter -- scripts/build.sh tools/build.cmd assets/logo.png
git ls-files --eol -- scripts/build.sh tools/build.cmd assets/logo.png
git diff --cached --stat
git diff --cached
```

Check for unexpected binary, LFS, or fixture changes before committing. Keep
normalization separate from feature edits. The working-tree bytes may reflect
the prior checkout until Git writes the file again. Verify checkout behavior in
a fresh worktree or clone of the resulting commit.
[Inspect attributes](https://git-scm.com/docs/git-check-attr) ·
[Inspect line endings](https://git-scm.com/docs/git-ls-files)

## Ignore rules

Commit shared build and generated-output patterns to `.gitignore`. Use
`git rev-parse --git-path info/exclude` to locate the repository-local exclude
file, including in linked worktrees. Put personal cross-project patterns in
`core.excludesFile`. Verify a candidate with
`git check-ignore -v -- path/to/output` and check whether `git ls-files -- path/to/output`
already lists it. For a tracked path, add `--no-index` to `git check-ignore`
to test which pattern would apply if it were untracked. Removing a tracked file
from the index changes the next commit and needs its own justification.
[Git ignore rules](https://git-scm.com/docs/gitignore) ·
[Debug ignore rules](https://git-scm.com/docs/git-check-ignore) ·
[Git path resolution](https://git-scm.com/docs/git-rev-parse)

## Client settings

On Git 2.46 or newer, inspect `git config get --show-origin --show-scope --all KEY`.
For a single-valued key, the last value wins. Apply a requested per-clone
preference with `git config set --local KEY VALUE` and repeat the unscoped
read to catch overrides. On older clients use
`git config --show-origin --show-scope --get-all KEY` and `git config --local KEY VALUE`.

Linked worktrees share `--local` settings. For a change confined to one
worktree, verify that `extensions.worktreeConfig` is enabled before using
`--worktree`. Otherwise Git treats it like `--local`. Enabling the extension
can require migrating existing settings such as `core.worktree`.
[Git configuration](https://git-scm.com/docs/git-config) ·
[Worktree configuration](https://git-scm.com/docs/git-worktree#_configuration_file)

| Setting | When it fits | Effect |
| --- | --- | --- |
| `pull.ff=only` | Contributors want to choose how to reconcile divergence. | An ordinary pull stops on diverged history so the contributor can inspect it and choose a merge or rebase. |
| `fetch.prune=true` | Short-lived upstream branches are routinely deleted. | Fetch prunes stale remote-tracking refs. Inspect custom refspecs first, especially explicit tag mappings. |
| `push.default=simple` | Contributors push a same-named branch to its upstream in a central workflow. | Git's default guards against an unintended differently named upstream in that workflow. An explicit push refspec wins. |
| `init.defaultBranch` | The user wants a consistent name for newly initialized repositories. | Set the requested name at user scope for future `git init` runs. Existing local and hosted branch names are separate decisions. |

Use tracked attributes for shared checkout requirements. Settings such as
identity, signing keys, and a personal pull strategy belong to the contributor
unless the project supplies a specific requirement. [Git configuration](https://git-scm.com/docs/git-config) ·
[Fetch pruning](https://git-scm.com/docs/git-fetch#_pruning)
