# Priority Guide (P1–P5)

Every Jira issue has exactly one priority. Priority decides **which issue you work on first**, **how fast the team must react**, and **where alerts go**.

## Levels
| Level | Jira priority | Name | Meaning | Examples | Response target | Sprint rule |
| --- | --- | --- | --- | --- | --- | --- |
| **P1** | Highest | Blocker | The team can't work, the build fails, or a graded deadline is at risk | `main` build is red, crash on game start, submission due tomorrow | Start **within 24 h**. Pause other work. | Pulled into the current sprint immediately |
| **P2** | High | Critical | Required for the sprint goal or a grading requirement | Core requirement for this sprint, major gameplay bug | Assign at planning. Finish within the sprint. | Must be done this sprint |
| **P3** | Medium | Major | Normal planned work | Regular feature slice, test addition, documentation | Within the sprint | Planned work |
| **P4** | Low | Minor | Improves things, but nothing breaks if it waits | Refactoring, small UX polish, cleaning warnings | When P1–P3 are finished | Fills spare capacity |
| **P5** | Lowest | Trivial / Idea | Cosmetic issues or ideas for later | Typos, "it would be nice if…" | No target | Stays in the backlog |

## How to choose a level
Answer these questions in order. Stop at the first "yes."
1. Is the team blocked, is `main` broken, or is a graded deadline at risk? → **P1**
2. Is the issue needed for this sprint's goal or a grading requirement? → **P2**
3. Is it planned work that the team should do soon? → **P3**
4. Does it improve quality, with no harm if it waits? → **P4**
5. Otherwise → **P5**

## Rules
- The **reporter proposes** a level and the **TL confirms** it within 24 hours. A label `needs-triage` marks an issue that isn't confirmed yet.
- **Limit P1 issues to two at once.** If everything is urgent, nothing is. More P1s trigger a quick re-plan.
- Only the TL can **raise an issue to P1**, but anyone may report a suspected P1 in `#dev-alerts`.
- Work on P4 or P5 issues only after your P1–P3 issues are done or blocked.
- Review **all open P4/P5 issues** at each planning. Close stale ones or promote them.
- Every PR states its priority in the PR template, and the Jira key links it to the issue. When a PR fixes a P1 issue, post it in `#pr-review` so reviewers handle it first. GitHub labels are not used for priority.

## Bug severity mapping
| Bug symptom | Default priority |
| --- | --- |
| Crash, data loss, game unplayable | P1 |
| Feature doesn't work as specified | P2 |
| Works, but with a visible defect | P3 |
| Minor visual or sound glitch | P4 |
| Cosmetic, very rare | P5 |
