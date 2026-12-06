# Release & Versioning

This page explains how we number releases and how we publish one. A release is a version of the game that anyone can download from the [Releases](https://github.com/nnnrc/SpaceInvader/releases) page and run with Java.

## Version format

Every release has a version in the format **`MAJOR.MINOR.PATCH`**, for example `1.2.0`. The format follows [Semantic Versioning](https://semver.org/).

| Part | Increase it when | Example |
| --- | --- | --- |
| **MAJOR** | A change breaks what players already have, such as saved scores, settings, or campaign progress that no longer load, or the team reaches a milestone like the final submission | `1.4.2` → `2.0.0` |
| **MINOR** | We add something new that doesn't break anything, such as a game mode, weapon, screen, or option | `1.4.2` → `1.5.0` |
| **PATCH** | We only fix bugs or adjust balance, with no new features | `1.4.2` → `1.4.3` |

- When you increase a number, reset the numbers to its right to `0`. For example, `1.4.2` → `1.5.0`, not `1.5.2`.
- Each number counts up on its own and can go past 9. For example, `1.9.0` → `1.10.0`.
- If one release contains several kinds of changes, the biggest one decides. A release with one new feature and three bug fixes increases MINOR.
- Changes that don't reach players (documentation, CI, tests, refactoring) don't need a release on their own. They go out with the next one.
- Our first release is **`1.0.0`**.

### Beta versions

Before a release, we can publish a **beta** so the team can test it first. A beta adds `-beta` to the version it leads to, for example `1.2.0-beta` before `1.2.0`.

- If the beta needs another round, add a number: `1.2.0-beta`, then `1.2.0-beta.2`, `1.2.0-beta.3`.
- A beta comes before its release. `1.2.0-beta` is older than `1.2.0`.
- A beta is published as a GitHub **pre-release**, so it never shows as the latest version.
- A release doesn't need a beta. Use one when a release has large or risky changes.

## Tags

- Each release has a Git tag named `v` plus the version, for example **`v1.2.0`** or **`v1.2.0-beta`**. The `v` is only in the tag. Everywhere else, write the version without it.
- Use only `vMAJOR.MINOR.PATCH` or `vMAJOR.MINOR.PATCH-beta[.N]`. Don't use other suffixes.
- Tag a commit on **`main`**, or for a hotfix on its `release/vX.Y.Z` branch (see [Hotfix releases](#hotfix-releases)), after its CI is green. Never tag a commit on a feature or hotfix branch.
- Only the **TL or the Maintainer** creates tags, the same people who merge into `main`.
- A published tag never moves and is never reused. If a published release has a problem, release the next PATCH version, as a [hotfix](#hotfix-releases) if it can't wait.

## What happens automatically

Pushing a `v*` tag starts the **CD - Release** workflow in GitHub Actions ([`.github/workflows/cd.yml`](https://github.com/nnnrc/SpaceInvader/blob/main/.github/workflows/cd.yml)). The workflow:

1. Runs `./gradlew clean build` with Java 17 on the tagged commit, including all tests and Spotless checks.
2. Renames the game JAR to `SpaceInvaders-v<version>.jar`.
3. Creates a **draft** GitHub Release with the JAR attached and notes generated from the merged PRs.

The draft is not public until the TL or the Maintainer publishes it. If the build fails, no release is created.

## How to release

The TL or the Maintainer follows these steps.

**1. Prepare**
- Create a Jira issue `Release vX.Y.Z`, and set the version on the issues it includes (Jira **Fix version**).
- Make sure every PR planned for the release is merged and the CI on `main` is green.
- Choose the version number with the [table above](#version-format).
- Open a PR that changes `version` in `build.gradle` to the new version, so that the game's build uses the same number. Merge it through the usual 3-level review.

**2. Tag**

```bash
git switch main
git pull
git tag -a v1.2.0 -m "Space Invaders v1.2.0"
git push origin v1.2.0
```

**3. Check the draft**
- Open the **Actions** tab and wait until **CD - Release** finishes.
- Open the draft on the **Releases** page. Download the JAR and start it with `java -jar SpaceInvaders-v1.2.0.jar` (Java 17 or later). Play one stage to check that the game starts, music plays, and scores are saved.
- Edit the notes with the [template below](#release-notes-template).

**4. Publish**
- Publish the release. For a beta, select **Set as a pre-release** before you publish.
- In Jira, mark the version as released. A beta doesn't need its own Jira version.
- Post the link in `#announcements`.

If something is wrong before you publish, delete the draft and the tag (`git push --delete origin v1.2.0`), fix the problem through a PR, and start again from step 2. After publishing, never delete or move the tag. Release the next PATCH version instead.

## Hotfix releases

A hotfix is an urgent bug fix for a published release that can't wait for the next planned release. Hotfixes may be handled outside the current sprint. A hotfix release increases only PATCH.

**Which way to go**
- If `main` has changes that aren't released yet, use a release branch, so the hotfix release contains only the fix.
- If `main` has nothing new since the last release, fix the bug through a normal `fix/` PR into `main` and tag `main`.

**Steps** (example: fixing `v1.0.0` with `v1.0.1`)
1. **Jira:** Create a Task (작업) with the `hotfix` label. Write the affected version (`1.0.0`) in the description, and set **Fix versions** to `1.0.1`. The TL confirms the priority (usually P1 or P2) and assigns the issue right away.
2. **Release branch:** The TL or the Maintainer creates `release/v1.0.1` from the `v1.0.0` tag. The branch is named after the **new** version.
   ```bash
   git fetch --tags
   git switch -c release/v1.0.1 v1.0.0
   git push -u origin release/v1.0.1
   ```
3. **Hotfix branch:** Create `hotfix/SCRUM-72-fix-exit` from `release/v1.0.1`. Commits and the PR title use the `fix` type, for example `fix: prevent the Exit option from being clipped (SCRUM-72)`.
4. **Hotfix PR:** Open the PR into `release/v1.0.1`, not `main`, and follow the usual 3-level review. Include only the fix, with no unrelated changes or new features.
5. **Tag and publish:** After the merge, the TL or the Maintainer tags the merge commit on `release/v1.0.1` as `v1.0.1`. Check and publish the draft with the usual [release steps](#how-to-release).
6. **Bring the fix to `main`:** Open a [release integration PR](Git-and-PR-Guide#release-integration-prs) from `release/v1.0.1` into `main`. If it conflicts, merge `main` into the release branch first. Merge it with **Create a merge commit**, so the `v1.0.1` tag stays in the history of `main`.
7. **Clean up:** Delete `release/v1.0.1`. The `v1.0.1` tag keeps that point in history.

- Jira moves the hotfix issue to Done when the hotfix PR merges into the release branch. The hotfix is finished only after step 6, so the TL checks that the integration PR is merged too.
- Published release tags must never be modified, deleted, or reused.

## Release notes template

```markdown
## Space Invaders v1.2.0

### Added
- New feature, as players see it (SCRUM-n)

### Changed
- Change to existing behavior (SCRUM-n)

### Fixed
- Bug fix (SCRUM-n)

### How to run
Install Java 17 or later, download `SpaceInvaders-v1.2.0.jar`, and run `java -jar SpaceInvaders-v1.2.0.jar`.
```

- Write each line for players, not developers. "Pause the game with Esc" is better than "Add PauseMenu class".
- Leave out sections with no entries.
