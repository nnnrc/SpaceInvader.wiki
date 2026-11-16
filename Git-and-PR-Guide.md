# Git & PR Guide

## Branches
- `main` is protected. Nobody pushes to it directly, and force pushes are blocked.
- Create one short-lived branch per Jira issue from the latest `main`:
  `<type>/SCRUM-<number>-<short-name>`, for example `feat/SCRUM-12-bgm-crossfade` or `fix/SCRUM-31-sfx-null-clip`.
- Types: `feat`, `fix`, `test`, `docs`, `refactor`, `ci`, `chore`.

## Commits
- Use the format `<type>(<scope>): <summary> [SCRUM-<number>]`, for example `fix(audio): stop BGM on game over [SCRUM-31]`.
- Each commit holds one coherent change. Don't commit build output or local settings.

## Pull requests
1. Open the PR early as a **Draft**, then mark it **Ready for review**.
2. Use the title format `<type>: <summary> (SCRUM-<number>)`.
3. Fill in the PR template: Jira link, priority, what changed, how you tested, and screenshots for screen changes.
4. Keep each PR to one issue and about 300 changed lines or fewer.
5. Add the label `P1` or `P2` when it applies, so reviewers handle it first.

## Review: 3-level process
See [Roles & Ownership](Roles-and-Ownership#3-level-process) for the full rules.

| Level | Who | Action |
| --- | --- | --- |
| 1. Push & PR | Author (teammate) | Open the PR, make sure CI is green, and request one Level 2 reviewer |
| 2. Peer review | One teammate (not the author, TL, or Collaborator) | Review the code, run the game, approve or request changes |
| 3. Last review | **One** of the TL or the Collaborator | Final check and merge |

- Request Level 3 only after the Level 2 approval. Shared files or code structure go to the Collaborator, and everything else goes to the TL.
- Give the first review within 24 h (within 2 h for P1).
- Never approve without at least one meaningful comment. Prefix optional style remarks with `nit:`.
- Resolve all conversations before merging. A "Changes requested" review blocks Level 3 until the reviewer approves.

## Merge
- **Only the TL or the Collaborator merges** into `main`, as part of Level 3.
- Use **squash merge** only, and delete the branch after merging.
- To resolve conflicts, the author merges `main` into their branch, builds, runs the game, and then pushes. The Collaborator coordinates conflicts between several PRs.

## Branch protection settings (Collaborator)
- Require a pull request with **2 approvals** (Level 2 + Level 3), and dismiss stale approvals on new commits.
- Require review from Code Owners. `.github/CODEOWNERS` contains `* @leechanyoung0710 @nnnrc`.
- Require the `Java 17 Gradle build` status checks to pass.
- Require conversation resolution.
- Block force pushes and deletions.

> GitHub can't enforce "the TL and the Collaborator must not both approve," and on a personal-account repository it can't restrict who presses Merge. Both are team rules.
