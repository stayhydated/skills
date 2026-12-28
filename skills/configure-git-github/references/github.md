# GitHub merge and branch settings

## Inspect the target

Read **Settings → General → Pull Requests**, the branch's applicable rulesets,
and classic branch protection. Set `repo` to the intended owner and repository.
The examples target GitHub.com. For GitHub Enterprise Server, substitute its
hostname and a [REST API version](https://docs.github.com/en/rest/about-the-rest-api/api-versions)
supported by that server.

```sh
repo='OWNER/REPO'
read_repository_policy() {
  gh api --hostname github.com --method GET -H 'X-GitHub-Api-Version: 2026-03-10' "$@"
}
read_repository_policy "repos/$repo" --jq '{full_name, default_branch, visibility,
  allow_squash_merge, allow_merge_commit, allow_rebase_merge, squash_merge_commit_title,
  squash_merge_commit_message, delete_branch_on_merge}'
branch_path=$(read_repository_policy "repos/$repo" --jq '.default_branch | @uri')
read_repository_policy --paginate "repos/$repo/rulesets?includes_parents=true"
read_repository_policy --paginate "repos/$repo/rules/branches/$branch_path"
read_repository_policy "repos/$repo/branches/$branch_path/protection"
```

The ruleset list identifies owners and enforcement states. The branch rules
endpoint shows active rules from all applicable rulesets. Classic protection
has a separate endpoint that requires administration read access. Check
authentication, permissions, and feature availability when a field is missing
or a request returns HTTP 401, 403, or 404.
For each applicable ruleset, inspect `repos/$repo/rulesets/$id`. GitHub
omits `bypass_actors` unless the caller has write access to that ruleset.
Treat missing bypass data as unknown and preserve it during updates.
[Rules API](https://docs.github.com/en/rest/repos/rules) ·
[Branch protection API](https://docs.github.com/en/rest/branches/branch-protection) ·
[Repository settings API](https://docs.github.com/en/rest/repos/repos#update-a-repository)

## Choose the history the project needs

| Contribution pattern | Recommended configuration | Reason |
| --- | --- | --- |
| One logical change per short-lived PR | Enable squash merging and use the PR title as the commit subject. Select PR body if descriptions contain durable rationale, or an empty body if they mostly contain checklist boilerplate. Enable automatic head-branch deletion when those branches are disposable. | Each merged change has one commit to review, revert, or use for release notes. |
| Contributors prepare a series of independently meaningful commits | Allow rebase merging if a linear history matters and new commit IDs are acceptable. | Individual changes remain available for bisecting and cherry-picking. |
| A release or integration branch repeatedly merges into another branch | Allow merge commits on that path and retain the head branch. | Ancestry records the previous integration point. Repeated squashes can bring old commits and conflicts into later PRs. |

Choose squash as the sole method only when it suits every PR target. For mixed
workflows, enable the needed methods repository-wide and use a branch ruleset's
allowed merge methods to narrow the choices on specific targets. A linear
history rule requires squash or rebase. Protect persistent head branches from
deletion before enabling automatic cleanup. For a PR from a fork, GitHub uses
the fork's deletion setting and the person merging needs write access to the fork.
[Merge methods](https://docs.github.com/en/pull-requests/reference/pull-request-merges) ·
[Squash messages](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/configuring-commit-squashing-for-pull-requests) ·
[Automatic deletion](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)

## Protect the default branch

Prefer an active branch ruleset targeting **the default branch**. This covers an
existing `master`, `main`, or custom name and follows a future default-branch
change. For classic protection, target the observed branch name. Check plan,
visibility, and inherited policy. Matching rulesets and classic protection
accumulate. Reuse the policy that already owns the setting.
[About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)

- **Baseline.** Require a PR, restrict deletions, and block force pushes. Use a
  narrow bypass list for demonstrated operational needs. Prefer PR-only bypass
  when an exception can still go through a PR. Check administrator enforcement
  when using classic protection. [Creating rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)
- **Review capacity.** Use zero required approvals for a sole maintainer who
  must merge their own PRs. For a team with an available independent reviewer,
  start with one approval and require conversation resolution. Consider stale
  review dismissal when changed diffs need fresh approval. Require code owner
  review only for paths with available owners who have write access.
  [Ruleset options](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) ·
  [Code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- **Required checks.** Take exact check names and their producing app from a
  successful PR run. GitHub requires a check to have passed in that repository
  within the preceding seven days. Use unique job names and select the expected
  app where available. Verify the result on the latest PR revision. A manual
  `workflow_dispatch` run on the same commit cannot satisfy a PR ruleset.
  If CI is new, land it and observe a `pull_request` run first.
- **Skipped checks.** A workflow skipped by a path filter can leave a check
  pending. A skipped job can count as success, even after a dependency fails.
  For conditional CI, require a final job that runs with `if: always()` and
  explicitly checks each required `needs.<job_id>.result`. Verify that a failed
  prerequisite blocks merging.
  [Troubleshooting required checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)
- **Concurrent merges.** Require an up-to-date branch when the team needs CI
  against the latest base and can afford reruns. For a busy branch, consider
  a merge queue if available. First make required Actions workflows also run
  on `merge_group` and confirm external CI can report on queue commits. Align
  the queue's merge method with branch and repository settings.
  [Available branch rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
- **Actions permissions.** When configuring Actions, use a read-only default
  token. Inspect publishing and release jobs for specific permissions they
  need before changing the default, and grant those permissions at job scope.
  [Secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use)

## Apply and verify

Change merge options in **Settings → General → Pull Requests** and branch rules
in the applicable ruleset or classic protection editor. With the API, patch
only the requested repository fields. For rule updates, read the existing
definition first and preserve unrelated rules, conditions, and bypass entries.
If part of an update fails, re-read the target before retrying.

Repeat the inspection on the intended branch. Verify the allowed merge methods,
active rules, and check results on a normal PR when one is available. A saved
ruleset in Disabled or Evaluate mode still needs activation to enforce policy.
Record which checks were observed and which await the next PR.
