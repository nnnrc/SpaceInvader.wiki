# Working Agreement

This page lists the rules every member agreed to follow. To change a rule, propose it at the retrospective. After the team agrees, the leader records the change in the [Decision Log](Decision-Log). Do not break a rule without first proposing a change.

## 1. Principles
1. **Every task starts as a Jira issue**, including documentation, reviews, and meetings.
2. **Priority comes before preference.** Choose work in P1 → P2 → P3 order. See the [Priority Guide](Priority-Guide).
3. **Make small changes often.** Keep each PR to one issue and roughly 300 changed lines or fewer.
4. **Use public channels.** Post questions and decisions in Slack channels, not DMs, so the team keeps a record.
5. **English for shared records.** Write Jira, GitHub, Slack channels, and the Wiki in English so every member can read them.

## 2. Decision authority
| Decision | Who decides | How fast |
| --- | --- | --- |
| Sprint goal, sprint scope, final priority | TL (Chanyoung Lee) | At planning |
| Issue priority (first assignment) | Reporter proposes, then the TL confirms | Within 24 h |
| Issue assignment | TL (Collaborator advises on code tasks) | At planning |
| Splitting features into code tasks, estimates | Collaborator (Sihoon Kim), reviewed by the TL | At planning |
| Technical design and shared files (`engine/Core`, `screen/GameScreen`, build files, CI) | Collaborator | Within the PR |
| Merging into `main` | TL or Collaborator (Level 3) | Within the PR |
| Rule changes | The team at the retrospective, then the TL records the decision | Weekly |

See [Roles & Ownership](Roles-and-Ownership) for each role and the 3-level review process.

Raise disagreements in `#team-general`. If the team doesn't reach agreement within 24 hours, the TL decides and records the decision.

## 3. Weekly cycle
> Edit the days below to match the class schedule.

| When | What | Where |
| --- | --- | --- |
| Class day | Sprint review (demo), retrospective (one improvement), planning (goal, scope, estimates) | In class + Jira |
| Class day + 1 | TL posts the sprint goal and assignments | `#announcements` |
| Daily (async) | Standup: *Yesterday / Today / Blocked* | `#standup` thread |
| Mid-sprint | P1/P2 check: the TL and the Collaborator review every open P1/P2 issue | `#dev` |
| 2 days before class, 22:00 | Last time to open PRs for this sprint | GitHub |
| 1 day before class, 22:00 | Reviews and merges done, actual hours logged | GitHub + Jira |
| 1 day before class, 23:00 | Sprint Log updated | Wiki |

If you miss class, post your standup in `#standup` and pick your issues by noon the next day.

## 4. Workload
- Target load is about **6 hours per member per week**. Role work (reviews, docs, tests) counts the same as code.
- Each member may have **at most two issues In Progress** at once.
- If a member's actual hours fall outside 4.5–7.5 h for two sprints in a row, the TL rebalances the work at planning and records the change.

## 5. Communication response times
| Situation | Expected response |
| --- | --- |
| P1 issue or a red `main` build | Acknowledge within **2 h** while awake |
| Review request | First review within **24 h** |
| Direct mention in Slack | Within **12 h** |
| You will miss a deadline | Tell the team in Slack **before** the deadline |
