# Review Checklist

Use the checklist for your level. Copy it into your review comment, or check it in the PR template. See [Roles & Ownership](Roles-and-Ownership#3-level-process) for who reviews at each level.

## Level 1: Author (before requesting review)
- [ ] The PR covers one Jira issue, and the title is `type: summary (SCRUM-n)`.
- [ ] The branch is `feature/SCRUM-n-…`, up to date with `main`.
- [ ] CI is green.
- [ ] I ran the game and checked the change. Screen and sound changes include a screenshot or a short description.
- [ ] Logic changes include JUnit tests.
- [ ] The PR is about 400 changed lines or fewer. If it's larger, the description explains why.

## Level 2: Peer reviewer (a teammate)
- [ ] Every acceptance criterion in the Jira issue is met.
- [ ] I ran the branch locally and tried the main flow plus at least one edge case.
- [ ] The code is readable: clear names, no dead code, and no copy-pasted logic.
- [ ] Nothing unrelated changed, such as formatting-only diffs or local files.
- [ ] Tests cover the new logic, or the PR explains why a test isn't possible.
- [ ] I left at least one meaningful comment, and optional remarks start with `nit:`.
- [ ] I submitted the review as **Comment** or **Request changes**. I did **not** click Approve.
- [ ] When everything is fine (after any fixes), my last review ends with `Level 2: OK`.

## Level 3: TL or Collaborator (last review)
- [ ] The Level 2 reviewer posted `Level 2: OK`, and all conversations are resolved.
- [ ] No other open PR conflicts with this one, or the merge order is agreed.
- [ ] Shared files (`engine/Core`, `screen/GameScreen`, build files, CI) are safe, if the PR changes them.
- [ ] The Jira issue has its priority, estimate, and logged hours (TL).
- [ ] **Approve**, then merge with **Create a merge commit**, and delete the branch.

## Review templates
Copy the template for your level into the review box, fill in each section, and delete the lines that don't apply. Write only what you actually checked. If you didn't run the game, delete the `Ran the game` line instead of checking it.

### Level 2 template (teammate)
How to submit: **Files changed → Review changes → Comment** (or **Request changes** if something must be fixed). Never click Approve.

```markdown
**Level 2 review**

**Summary**
<One or two sentences on what this PR does.>

**Checked**
- <Acceptance criterion or flow you checked, and the result>
- <Tests you ran, or why a test isn't possible>
- [ ] Ran the game: <what you tried, including at least one edge case>

**Requests**
- <A change that must be made before merge. Write "None" if there is nothing.>

**Nits**
- nit: <Optional remark. The author can skip it.>

Level 2: OK
```

- Keep `Level 2: OK` only when there are no open requests. If you have requests, submit **Request changes** without that line. After the author fixes them, check again and post a new review that ends with `Level 2: OK`.

### Level 3 template (TL or Collaborator)
How to submit: **Files changed → Review changes → Approve**. Don't post it as a plain PR comment, because then GitHub records no approval.

```markdown
**Level 3 review**

**Summary**
<One or two sentences on what this PR does.>

**Checked**
- <What you verified in the code>
- <Level 2 review result, for example "Level 2 by @name: OK">
- <Conflicts with main and with other open PRs>
- [ ] Ran the game: <what you tried>

**Requests**
- <A change that must be made before merge. Write "None" if there is nothing.>

**Nits**
- nit: <Optional remark, can be a follow-up issue.>

**Merge note:** <Merge order or conflicts other PRs must resolve after this one. Delete this line if there are none.>

Level 3: approved. Merging.
```

- If there are open requests, submit **Request changes** instead, and end the review with `Level 3: changes requested.`
- After approving, merge in this order:
  1. **Update branch** if the PR is behind `main`.
  2. Wait for CI to pass.
  3. Merge with **Create a merge commit**.
  4. Click **Delete branch**.
  5. Check that the Jira issue moved to Done.
