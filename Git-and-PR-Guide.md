# Git & PR Guide

## Branches
- `main` is protected. Nobody pushes to it directly, and force pushes are blocked.
- Create one short-lived branch per Jira issue from the latest `main`:
  `<type>/SCRUM-<number>-<short-name>`, for example `feat/SCRUM-12-bgm-crossfade` or `fix/SCRUM-31-sfx-null-clip`.
- Types: `feat`, `fix`, `test`, `docs`, `refactor`, `ci`, `chore`, and `hotfix` for hotfix branches only.
- For a hotfix release, two more kinds of branches are used. See [Hotfix releases](Release-and-Versioning#hotfix-releases) for the full steps.
  - `release/vX.Y.Z`: a temporary branch named after the **new** version and created from the tag it fixes, for example `release/v1.0.1` from `v1.0.0`. Only the TL or the Maintainer creates it, and it has no Jira key.
  - `hotfix/SCRUM-<number>-<short-name>`: one branch per hotfix issue, created from the release branch. Its PR targets the release branch when `main` contains unreleased changes. Commits and PR titles still use the `fix` type.

## Commits
- Use the format `<type>(<scope>): <summary> [SCRUM-<number>]`, for example `fix(audio): stop BGM on game over [SCRUM-31]`.
- Each commit holds one coherent change. Don't commit build output or local settings.

## Pull requests
1. Open the PR early as a **Draft**, then mark it **Ready for review**.
2. Use the title format `<type>: <summary> (SCRUM-<number>)`.
3. Fill in the PR template: Jira link, priority, what changed, how you tested, and screenshots for screen changes.
4. Keep each PR to one issue and about 300 changed lines or fewer.
5. Write the priority (P1–P5) in the PR template. For a P1 PR, also post the link in `#pr-review` so reviewers handle it first. We don't use GitHub labels for priority.

## Review: 3-level process
See [Roles & Ownership](Roles-and-Ownership#3-level-process) for the full rules.

| Level | Who | Action |
| --- | --- | --- |
| 1. Push & PR | Author (teammate) | Open the PR and make sure CI is green. Any teammate can then take the Level 2 review |
| 2. Peer review | Any teammate except the author, TL, and Maintainer | Review the code and run the game, then submit **Approve** and end with `Level 2: OK`, or **Request changes** if something must be fixed |
| 3. Last review | **One** of the TL or the Maintainer | Final check, then **Approve** and merge |

- Level 3 starts only after the Level 2 reviewer approves with `Level 2: OK`. Either the TL or the Maintainer can take Level 3 for any PR.
- Give the first review within 24 h (within 2 h for P1).
- Every review includes at least one meaningful comment. Prefix optional style remarks with `nit:`.
- Write each review with the Level 2 or Level 3 template in [Review Checklist](Review-Checklist#review-templates).
- Every PR needs **two approvals** before merging: one from the Level 2 reviewer (a teammate) and one from the Level 3 reviewer (the TL or the Maintainer).
- Resolve all conversations before merging. A "Changes requested" review blocks Level 3 until the reviewer checks the fix and approves with `Level 2: OK`.

## Merge
- **Only the TL or the Maintainer merges** into `main`, as part of Level 3.
- Use **Create a merge commit** only. Do not squash or rebase, so every commit of the PR stays in the history. Delete the branch after merging.
- To resolve conflicts, the author merges `main` into their branch, builds, runs the game, and then pushes. The Maintainer coordinates conflicts between several PRs.

### Release integration PRs
A release integration PR brings a hotfix from `release/vX.Y.Z` back into `main`, for example `fix: merge release v1.0.1 into main (SCRUM-72)`.
- No separate Jira issue is required. Reference all related hotfix issues in the PR description.
- The standard PR title format and the one-issue rule do not apply.
- Follow the standard 3-level review, and merge with **Create a merge commit** so the release tag stays in the history of `main`.

## Branch protection settings (Maintainer)
- Require a pull request with **2 approvals** (Level 2 and Level 3), and dismiss stale approvals on new commits.
- Require review from Code Owners. `.github/CODEOWNERS` contains `* @leechanyoung0710 @nnnrc`.
- Require the `Java 17 Gradle build` status checks to pass.
- Require conversation resolution.
- Block force pushes and deletions.
- Apply the same rules to `release/*` branches, because hotfix PRs merge there.

> Code Owner review means one of the two approvals must come from the TL or the Maintainer. GitHub doesn't check the order (Level 2 first, then Level 3), and on a personal-account repository it can't restrict who presses Merge. Both are team rules.
>
> Because stale approvals are dismissed, a push after the Level 2 approval removes it. The Level 2 reviewer then checks the new commits and approves again.
