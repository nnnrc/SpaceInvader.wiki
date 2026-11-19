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
- [ ] Shared files (`engine/Core`, `screen/GameScreen`, build files, CI) are safe (Collaborator).
- [ ] The Jira issue has its priority, estimate, and logged hours (TL).
- [ ] **Approve**, then merge with **Create a merge commit**, and delete the branch.
