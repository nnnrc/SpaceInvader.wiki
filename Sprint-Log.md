# Sprint Log

Owner: Chanyoung (TL). We add one entry per sprint, newest first. We never delete an entry: unmet goals are written as **Not met: reason** and carried over to the next sprint.

---

## Sprint 1 (2026-11-12 to 2026-11-16): Set up the team process

**Goal:** Apply P1–P5 to every issue, start the 3-level review on all open PRs, and publish the wiki.

**Decided**
- The team uses the P1–P5 priority scale, mapped to Jira Highest–Lowest. See [D-001](Decision-Log#d-001-priority-scale-p1p5).
- Every PR goes through the 3-level review. See [D-002](Decision-Log#d-002-3-level-review-process).
- Roles are TL, Collaborator, and Teammates. See [D-003](Decision-Log#d-003-three-roles).
- Team communication moved from KakaoTalk to Slack (SCRUM-14), and GitHub is connected to Slack (SCRUM-27).

**Sprint items**
| Jira | Work | Owner | Priority | Status (2026-11-16) |
| --- | --- | --- | --- | --- |
| SCRUM-14 | Move team communication to Slack | Chanyoung | P2 | Done |
| SCRUM-27 | Integrate GitHub with Slack | Sihoon | P3 | Done |
| SCRUM-12 | Korean score name input (sub-tasks 33, 34, 35, 37) | Hyeonmin | P2 | In review (PR #11) |
| SCRUM-16 | Pause menu | Taesu | P2 | In review (PR #2) |
| SCRUM-17 | How to Play guide | Taesu | P2 | In review (PR #1) |
| SCRUM-18 | Buff and debuff HUD gauge | Eunji | P2 | In review (PR #9) |
| SCRUM-19 | Contextual item and buff SFX | Lana | P2 | In review (PR #7) |
| SCRUM-23 | Voice announcements | Chloé | P2 | In review (PR #8) |
| SCRUM-25 | Reset option for control settings | Jisuk | P2 | In review (PR #3) |
| SCRUM-26 | Selected ship in Endless Mode | Jisuk | P2 | In review (PR #4) |
| SCRUM-29 | Boss health bar | Jaesung | P2 | In review (PR #5) |
| SCRUM-30 | Boss hit reaction effect | Jaesung | P2 | In review (PR #6) |
| SCRUM-38 | Assign Level 2 peer reviewers | Chanyoung | P1 | To do |
| SCRUM-39 | Branch protection and CODEOWNERS | Sihoon | P1 | To do |
| SCRUM-40 | Publish team wiki | Chanyoung | P2 | To do |
| SCRUM-41 | PR template with 3-level checklist | Chanyoung | P2 | To do |
| SCRUM-42 | P1–P5 labels on GitHub | Chanyoung | P3 | To do |

**Exit criteria**
- [x] Every open issue has a P1–P5 priority.
- [ ] Every open PR has a Level 2 reviewer.
- [ ] `main` is protected.
- [ ] The wiki is published and shared in Slack.
- [ ] Estimates are entered on all sprint items.

**Open questions**
- SCRUM-31 changes timers in about 50 places, in files that other open PRs also edit. When should it start?
- Should SCRUM-28 (Gradle structure) stay with the Collaborator, given that the TL and the Collaborator don't take code tasks?

**Review / Retrospective:** _to be filled at the end of the sprint._
