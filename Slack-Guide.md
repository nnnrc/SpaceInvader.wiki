# Slack Guide

## Channels
| Channel | Purpose | Who posts |
| --- | --- | --- |
| `#announcements` | Sprint goals, deadlines, decisions (read-only for most) | TL |
| `#team-general` | Questions, discussion, disagreements | Everyone |
| `#standup` | Daily async standup thread | Everyone |
| `#dev` | Technical discussion | Everyone |
| `#pr-review` | GitHub bot: new PRs, review requests, merges | Bot + reviewers |
| `#dev-alerts` | CI failures on `main`, new P1/P2 Jira issues | Bots |
| `#meeting-notes` | Links to the Meeting Notes wiki page after each meeting | Records |
| `#random` | Anything else | Everyone |

## Rules
- Reply in **threads** to keep channels readable.
- Use the standup format: *Yesterday / Today / Blocked*. Mention the Jira key, for example `SCRUM-12`.
- When a decision is made in Slack, copy it to the [Decision Log](Decision-Log).
- Avoid DMs for project work. Use a channel so others can see it.
- Use the 👀 reaction for "I'm looking at this" and ✅ for "done."

## Integrations (TL)
- **GitHub app** → `#pr-review`: `/github subscribe nnnrc/SpaceInvader pulls reviews comments`
- **GitHub app** → `#dev-alerts`: `/github subscribe nnnrc/SpaceInvader workflows:{branch:"main"}`
- **Jira Cloud app** → `#dev-alerts`: filter `priority in (Highest, High)` for created issues and status changes
- Export Slack history every week for the activity report.
