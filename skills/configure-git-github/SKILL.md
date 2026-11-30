---
name: configure-git-github
description: Audit, recommend, or configure Git and GitHub repository settings for pull request merges, default branch protection and rulesets, required CI checks, .gitattributes, Git LFS tracking and migration, ignore rules, and clone-local Git defaults.
---

# Configure Git and GitHub

Choose settings from the repository's actual contribution and release workflow.
An audit or recommendation is read-only. For an implementation request, apply
the requested changes at the layer that owns them.

- **GitHub repository or organization.** Identify the intended host, repository,
  and default branch. A fork's upstream and the current checkout can have
  different policies. Inspect existing rules, recent PRs, and how releases reach
  their target branches. If repository settings are managed as code, edit that
  source of truth. Use the [GitHub settings guide](references/github.md) for
  merge methods, rulesets, classic protection, and required checks.
- **Committed Git policy.** Read existing attributes, ignores, editor settings,
  and representative tracked files. Choose rules that travel with every clone.
  Use the [Git configuration guide](references/git.md) for path-specific rules,
  binary exceptions, and adopting normalization in an existing repository.
  For large versioned assets, use the [Git LFS guide](references/git-lfs.md)
  to choose tracking patterns, convert existing files, and verify downloads.
- **Clone or user preferences.** Inspect the effective setting and its origin.
  A repository request can justify a clone-local change. Change user-wide
  settings only when the request covers the user's other repositories. See the
  [client settings table](references/git.md#client-settings).

For an audit, pair each proposed change with the observed value, the reason it
fits this project, and how to verify it. Mark settings hidden by access limits
as unknown. After an edit, read back the effective values and report any step
that still requires an administrator, a CI run, or deployment of settings as code.
