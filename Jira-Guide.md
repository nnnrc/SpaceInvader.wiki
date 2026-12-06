# Jira Guide

## Project setup (TL)
| Setting | Value |
| --- | --- |
| Project type | Team-managed Scrum (site: chanyoung2.atlassian.net) |
| Project key | `SCRUM` |
| Sprint length | 1 week, aligned with class day |
| Integrations | GitHub for Jira, Jira Cloud for Slack |

## Issue types
| Type | Use for | Rule |
| --- | --- | --- |
| Epic | A large area. Current epics: SCRUM-7 UI/UX Improvements, SCRUM-8 GamePlay Experience Improvements, SCRUM-13 Development Environment & Workflow setup, SCRUM-21 Audio-Based Extensions | The TL creates epics |
| Story | User-visible value | `As a player, I want …, so that …` plus 2–4 acceptance criteria |
| Task | Technical or process work (docs, CI, refactoring) | Clear "done" sentence |
| Bug | Defect | Steps to reproduce, expected result, actual result, screenshot or log |
| Sub-task | A piece of a Story or Task | Optional |

## Required fields
Every issue needs these fields before it enters a sprint:
- **Priority** (P1–P5, see the [Priority Guide](Priority-Guide))
- **Assignee**: exactly one person
- **Estimate**: hours in 0.5 h steps. Split any issue estimated at more than 4 h.
- **Epic** link

## Assignment rules
- The TL assigns P1 and P2 issues at planning, or immediately for a new P1.
- Members may pick P3–P5 issues from the sprint backlog themselves, within the limit of two issues In Progress.
- If you can't finish an issue, unassign yourself and comment why. Don't leave it silently.

## Hotfix management

- Create hotfix issues as a Task (작업). Our project has no Bug type.
- Apply the `hotfix` label.
- Write the affected version in the description, and set **Fix versions** to the hotfix version.
- See [Hotfix releases](Release-and-Versioning#hotfix-releases) for the branch and release steps.
- The TL confirms the priority and assigns the issue immediately.
- Hotfixes may be handled outside the sprint.
- The usual workflow, estimation, time logging, and review requirements still apply.
- Any disruption to the current sprint must be communicated to the team.

## Workflow
`To Do (해야 할 일) → In Progress (진행 중) → In Review (검토) → Done (완료)`
- **In Progress**: you created the branch.
- **In Review**: the PR is open.
- **Done**: the PR is merged **and** the [Definition of Done](Definition-of-Done) is met.
- **Log actual time** on every Done issue, even if the estimate was wrong.

### Automatic status changes
Jira moves the issue for you when GitHub events happen (Space settings → Automation, set up in SCRUM-48). You don't need to drag the card.

| GitHub event | Only if the issue is in | Jira moves it to |
| --- | --- | --- |
| Branch created | 해야 할 일 | 진행 중 |
| Pull request opened | 해야 할 일 or 진행 중 | 검토 |
| Pull request merged | 해야 할 일, 진행 중, or 검토 | 완료 |
| Pull request closed without merge | 검토 | 해야 할 일 |

- The rules find the issue through its key, so **put `SCRUM-n` in the branch name and the PR title** (for example `feat/SCRUM-12-korean-name` and `feat: … (SCRUM-12)`). Without the key, nothing moves.
- The change can take up to a minute. It shows as "Automation for Jira" in the issue history.
- If an issue ends up in the wrong status, move it by hand and tell the TL.

## Useful filters
| Filter | JQL |
| --- | --- |
| My open work | `assignee = currentUser() AND statusCategory != Done ORDER BY priority` |
| Open P1/P2 | `project = SCRUM AND priority in (Highest, High) AND statusCategory != Done` |
| Needs triage | `project = SCRUM AND labels = needs-triage` |
| Stale in review | `project = SCRUM AND status = "In Review" AND updated <= -2d` |
