# Decision Log

Owner: Chanyoung (TL). We record every decision that changes how we work or how the system is built, newest first. We never edit a past decision. A later decision **supersedes** it instead.

Status values: Proposed → Accepted / Rejected → Superseded by D-xxx.

---

## D-007: Anyone can take a Level 2 review
- **Date:** 2026-11-16 · **Status:** Accepted · **Owner:** Chanyoung (TL) · Supersedes the reviewer-assignment part of D-006

**Decision:** The TL no longer assigns Level 2 reviewers. Any teammate except the author, the TL, and the Collaborator can take a Level 2 review. The reviewer first reacts with 👀 on the PR to claim it.
**Why:** Reviewers can start as soon as a PR opens, without waiting for an assignment.
**Unchanged from D-006:** Level 2 reviewers never click Approve. They end the review with `Level 2: OK`. Only the TL or the Collaborator approves and merges.
**Note:** The one-time assignment for PRs #1–#11 (SCRUM-38) still applies to those PRs.

---

## D-006: Only the TL or the Collaborator approves PRs
- **Date:** 2026-11-16 · **Status:** Accepted · **Owner:** Chanyoung (TL) · Supersedes the approval part of D-002 and D-005 · Reviewer assignment superseded by D-007

**Context:** If anyone may approve any PR, it's unclear whether a teammate's approval means "reviewed" or "ready to merge," and members are unsure which PRs to review.
**Decision:**
- The TL assigns one Level 2 reviewer per PR.
- Level 2 reviewers submit **Comment** or **Request changes** only, and end with `Level 2: OK` when everything is fine.
- Only the TL or the Collaborator clicks **Approve**, at Level 3, and then merges.
- Branch protection requires 1 approval plus a Code Owner review.

**Why:** An Approve always means "ready to merge," and every PR has exactly one named peer reviewer.
**Note:** Teammate approvals on PR #2, #7, and #8 were given before this decision and count as Level 2 reviews.

---

## D-005: Squash merge only, one Jira issue per PR
- **Date:** 2026-11-16 · **Status:** Proposed; the approval count is superseded by D-006 · **Owner:** Sihoon (Collaborator) · **Jira:** SCRUM-39

**Context:** `main` has no protection, and 10 PRs are waiting at the same time.
**Decision:** Allow only squash merge, delete branches automatically, and require 2 approvals plus Code Owner review.
**Why:** Each Jira issue becomes one commit on `main`, which keeps history readable and makes reverts easy.
**Follow-up:** Confirm with the team, then enable the settings.

---

## D-004: Keep the Jira project key `SCRUM`
- **Date:** 2026-11-13 · **Status:** Accepted · **Owner:** Chanyoung (TL)

**Options:** Keep `SCRUM`, or rename it to a shorter key such as `SI`.
**Decision:** Keep `SCRUM`.
**Why:** Issues and branches already use it, and renaming would break existing links.

---

## D-003: Three roles
- **Date:** 2026-11-16 · **Status:** Accepted · **Owner:** Chanyoung (TL)

**Decision:** The team has three roles: TL (Chanyoung), Collaborator (Sihoon), and Teammates (the other seven). The TL and the Collaborator don't take code tasks.
**Why:** Splitting process ownership (TL) from code ownership (Collaborator) gives each reviewer a clear focus, and keeps all implementation with the teammates.
**Details:** [Roles & Ownership](Roles-and-Ownership)

---

## D-002: 3-level review process
- **Date:** 2026-11-16 · **Status:** Accepted · **Owner:** Chanyoung (TL)

**Status note:** The approval rule is superseded by [D-006](#d-006-only-the-tl-or-the-collaborator-approves-prs).

**Decision:** Level 1 is Push & PR (author). Level 2 is a peer review by a teammate who isn't the author, the TL, or the Collaborator. Level 3 is the last review and merge by **one** of the TL or the Collaborator.

| Option | Benefit | Cost |
| --- | --- | --- |
| One reviewer, anyone | Fast | No consistent final check |
| Peer + both TL and Collaborator | Strongest check | Bottleneck on two people |
| **Peer + one of TL/Collaborator** | Every teammate reviews, and one final check | Needs a rule for who takes Level 3 |

**Why:** Teammates learn from reviewing each other, while the final check stays consistent without blocking on two people.
**Limits:** GitHub can't prevent the TL and the Collaborator from both approving, and on a personal-account repository it can't restrict who merges. Both are team rules.

---

## D-001: Priority scale P1–P5
- **Date:** 2026-11-16 · **Status:** Accepted · **Owner:** Chanyoung (TL)

**Decision:** Use five levels, mapped to Jira priorities: P1 Highest, P2 High, P3 Medium, P4 Low, P5 Lowest.
**Why:** One scale across Jira, GitHub labels, and Slack alerts. Before this, almost every issue was Medium, which gave no ordering.
**Follow-up:** All open issues were re-triaged on 2026-11-16 (see [Metrics](Metrics)).
**Details:** [Priority Guide](Priority-Guide)
