# Risk Register

Owner: Chanyoung (TL). We review this page at each sprint review. Likelihood and impact use H (high), M (medium), and L (low).

| # | Risk | Likelihood | Impact | Response | Owner | Happened? |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Merge conflicts in shared files (`GameScreen`, `Core`) because 10 PRs are open at once | H | M | Merge small PRs first. The Collaborator sets the merge order. | Sihoon | Not yet (2026-11-16) |
| R2 | PRs wait too long for review | H | M | Assign a Level 2 reviewer to every PR (SCRUM-38). First review within 24 h. | Chanyoung | Yes: 8 of 10 PRs had no review on 2026-11-16 |
| R3 | Large PRs are hard to review | M | M | Keep PRs to about 400 lines. Split work into sub-tasks, as SCRUM-12 did. | Chanyoung | Yes: PR #2 and PR #11 |
| R4 | No hours are logged, so workload can't be judged | H | M | Make estimates required before an item enters a sprint. | Chanyoung | Yes: Sprint 1 |
| R5 | Someone merges into `main` without review | M | H | Branch protection and CODEOWNERS (SCRUM-39). | Sihoon | Not yet |
| R6 | Misunderstandings between Korean- and French-speaking members | M | M | Write shared records in English, and record decisions in writing. | Chanyoung | Not yet |
| R7 | SCRUM-31 (timer freeze) touches about 50 places in files that other PRs also edit | H | H | Start it only after the related PRs are merged. | Sihoon | Not yet |

## Changes
- 2026-11-16: v1 with seven risks.
