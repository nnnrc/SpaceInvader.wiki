# Roles & Ownership

We use three roles. Every change goes through the [3-level process](#3-level-process) below.

## Roles

### Team Leader (TL): Chanyoung Lee ([@leechanyoung0710](https://github.com/leechanyoung0710))
Owns **how we collaborate**.
- Designs and maintains the collaboration system: Jira, GitHub rules, Slack channels, the Wiki.
- Manages tasks: sets the sprint goal and sprint scope, confirms P1–P5 priority, assigns Jira issues, and tracks progress.
- Performs the **last review (Level 3)** and merges PRs.
- Keeps records: Sprint Log, Decision Log, Meeting Notes.
- Decides when the team can't agree, and records the decision.

### Collaborator: Sihoon Kim ([@nnnrc](https://github.com/nnnrc))
Owns **the code side of the project**.
- Manages the codebase: architecture, shared files (`engine/Core`, `screen/GameScreen`, build files, CI), and conflicts between PRs.
- Manages tasks with the TL: splits features into code tasks, checks estimates, and flags technical risks.
- Performs the **last review (Level 3)** with a focus on code quality and integration.
- Administers the repository: branch protection, CODEOWNERS, CI.

### Teammates: everyone except the TL and the Collaborator
Own **the work itself**.
- Carry out code tasks from Jira: implement, fix, test.
- Push a branch and open a PR (**Level 1**).
- Review each other's PRs (**Level 2**). Teammates never click **Approve**.
- Keep their Jira issues up to date and log actual hours.

| Teammate | GitHub |
| --- | --- |
| Hyeonmin Jeon | [@oihsie](https://github.com/oihsie) |
| Jaesung Yoo | [@jaesung-rtp](https://github.com/jaesung-rtp) |
| Jisuk Byeon | [@jisuk24](https://github.com/jisuk24) |
| Taesu Park | [@ptsoo0602-dev](https://github.com/ptsoo0602-dev) |
| Eunji Park | [@ej040320](https://github.com/ej040320) |
| Lana MANGIN | [@LanaMANGIN](https://github.com/LanaMANGIN) |
| Chloé DESCAMPS | [@DescampsC](https://github.com/DescampsC) |

The TL and the Collaborator don't take code tasks. All implementation is done by teammates.

## 3-level process

| Level | Who | What | Done when |
| --- | --- | --- | --- |
| 1. Push & PR | Teammate (author) | Branch `feature/SCRUM-n-…`, open a PR with the template filled in | CI is green and a Level 2 reviewer is requested |
| 2. Peer review | Any teammate except the author, TL, and Collaborator | Review the code and run the game, then submit **Comment** or **Request changes**. **Never Approve.** | The reviewer posted `Level 2: OK` and all comments are resolved |
| 3. Last review & file management | **One** of the TL or the Collaborator | Final check, then **Approve** and squash merge, delete the branch, resolve cross-PR conflicts | Approved and merged, and the Jira issue moves to Done |

### Who takes Level 3
| PR touches | Level 3 reviewer |
| --- | --- |
| Shared files (`engine/Core`, `screen/GameScreen`, `build.gradle`, `.github/`) or code structure | Collaborator (Sihoon) |
| Anything else | TL (Chanyoung) |

The Level 3 reviewer reacts with 👀 on the PR when they start, so the same PR isn't reviewed twice. If the assigned person is unavailable for more than 24 h, the other one takes over.

### Rules
- **Only the TL or the Collaborator clicks Approve**, at Level 3, right before merging. Teammates use Comment or Request changes.
- A Level 2 review ends with the line `Level 2: OK` once everything looks good. Level 3 starts only after that line.
- Level 3 needs only **one** approval: from the TL **or** the Collaborator, not both.
- Any teammate (not the author, TL, or Collaborator) can take a Level 2 review. Before you start, react with 👀 on the PR so that two people don't review the same PR.
- Try to spread reviews, so that every teammate reviews at least once each sprint.
- Only the TL or the Collaborator merges into `main`.

## Responsibility matrix
| Activity | TL | Collaborator | Teammates |
| --- | --- | --- | --- |
| Sprint goal, sprint scope, priority (P1–P5) | **Decides** | Advises | Proposes |
| Jira issue assignment | **Decides** | Advises on code tasks | Pick P3–P5 within the WIP limit |
| Splitting features into code tasks, estimates | Reviews | **Leads** | Propose |
| Implementation and tests | — | — | **Do** |
| Level 2 review | — | — | **Do** |
| Level 3 review and merge | **Does** (non-shared files) | **Does** (shared files, structure) | — |
| Collaboration rules and Wiki | **Owns** | Contributes | Follow |
| Repository settings and CI | Approves | **Owns** | — |
