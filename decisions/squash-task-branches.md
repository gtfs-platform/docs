# Task branches are squashed; long-lived branches are merged

Decided on 2026-12-05 (gtfs-platform/ai-workspace#12), expecting many pull requests from the backend rebuild (gtfs-platform/backend#14). Concerns every repository.

## Decision

- **A task branch reaches the branch it goes into as one squashed commit:** `develop` where the repository has one, otherwise `main`. One Task is one commit there and one revert.
- **The squashed commit is made from the pull request:**
  - Its title is the pull request's title, with ` (#n)` appended by GitHub, so pull request titles follow the commit message convention `<branch> | <scope>: <summary>`.
  - Its message is the pull request's description.
- **A pull request between two long-lived branches is merged with a merge commit and never squashed:** `develop` into `main` today, and any long-lived branch added later. Its history is kept.
- **Pull requests are merged on GitHub with `gh pr merge`, never with a local `git merge`.**
- **GitHub enforces it:**
  - `docs`, `ai-workspace` and `.github` allow squash only. The `protected-branches` ruleset on `main` allows `squash`.
  - `backend`, `mobile` and `infra` allow squash and merge commits in the repository settings. The `protected-branches` ruleset on `develop` allows `squash`. A second ruleset, `protected-branches-merge-commit`, on `main` has the same rules and allows `merge`.
  - Rebase merging is off everywhere.
  - Squash commit title: `PR_TITLE`; squash commit message: `PR_BODY`.

## Consequences

- **Signatures:** the commit on a long-lived branch is created and signed by GitHub, not with the author's SSH key. It shows as verified, but it is GitHub's signature. The author's signed commits stay in the pull request. With required signatures, an unsigned commit on the task branch still blocks the squash, even though GitHub signs the result.
- **Cleanup:** a squashed task branch is not an ancestor of its target, so git (`git branch -d`, "already merged") cannot tell it is merged. A branch counts as merged when its pull request is merged and the branch's local tip is that pull request's last commit (`headRefOid`). Then it is removed with `git branch -D`.
- **Commits still matter:** a task branch's commits are no longer on the long-lived branch, but they stay readable in the pull request and are still shaped for review.
- **New long-lived branches:** one that task branches go into joins `protected-branches`. One that only other long-lived branches go into joins `protected-branches-merge-commit`.

## Why

- With many small pull requests, a merge commit plus every branch commit makes the history of `develop` and `main` hard to read. Undoing one Task means finding and reverting several commits.
- The pull request already says what changed and why, and links its issue. As the commit message it puts that in the history. The list of commit messages would only repeat what the pull request keeps anyway.
- Squashing `develop` into `main` would make `main` diverge from `develop`. The next pull request between them would carry every change again.
- Each long-lived branch gets its merge method from exactly one ruleset. The GitHub documentation says layered rulesets apply "the most restrictive version of the rule", but not how two lists of merge methods combine.

## Rejected

- **Merge commits for everything:** the history and the revert problem above.
- **Rebase merging:** it re-creates the commits without the author's signature.
- **Squashing locally and pushing a signed commit:** that means pushing directly to a protected branch.
- **One ruleset per branch layered on top of `protected-branches`:** it relies on how layered merge-method lists combine, which the documentation doesn't state.
- **The list of commit messages as the squash message** (GitHub's default): see Why.

## Not verified

- A `develop` into `main` merge under `protected-branches-merge-commit`. It gets its first real check at the next such pull request in `backend`, `mobile` or `infra`.
