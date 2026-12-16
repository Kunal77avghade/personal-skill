---
name: kunal-pr-review
description: Kunal's PR review workflow. Pull diffs, split big PRs across reviewers, verify every finding, and post short natural inline comments as one COMMENT review per PR. Offers an HLD/LLD doc for big features. Use when asked to review PRs or comment on lines.
---

# PR review

Find the real problems, check each one yourself, and write comments like a teammate.
Also apply the repo's own review rules if it has any.

## 1. Gather
- For each PR, get the metadata (head sha, size, existing comments) and save `gh pr diff` output to the scratchpad. Skip anything someone already said.
- Fetch the head without checking out: `git -C repo fetch origin pull/N/head:refs/remotes/review/pr-N`.
- Read code with `git show "review/pr-N:path" | sed -n 'a,bp'`, only around the hunks. Open a whole file only when the logic needs it.
- Never check out, edit or push the author's branch.

## 2. Split, only when it pays
- Under about 1500 diff lines total: review it yourself, with no subagents.
- Bigger: give each parallel reviewer a narrow file list, up to about 5 of them. Write one brief file they all read. Don't paste the brief into each prompt.
- The brief covers:
  - the feature and the one claim to protect;
  - the read-only refs;
  - what counts: bugs, leaks, races, wrong filters, N+1 queries, swallowed errors, contract breaks, team rule breaks;
  - "verify before reporting, drop anything unsure";
  - the output: JSON `{repo, pr, path, line, severity, comment}` plus 10 lines of design notes only if a doc is wanted;
  - "line = new-file line inside a hunk";
  - a cap of about 12 findings per area;
  - the comment style below.

## 3. Verify
- Re-open the code for every bug-level or surprising claim. A reviewer's report is a lead, not proof.
- Drop anything wrong or unconfirmed, soften anything partial, and merge duplicates.
- Run a script to check each `(path, line)` is a `+` or context line in that PR's diff.

## 4. Comment style
- 1 to 3 short sentences: the concrete failing case, then the fix. Casual and plain, lowercase is fine.
- No headings, bold, lists, em dashes, praise, "Consider…", "It's worth noting".
- When unsure of the intent, ask: "if that's not intended, move X above Y?"

Good: "this only writes tuples, never removes them. a lost delete keeps the removed member's access. retry deletes or diff and delete extras."
Bad: "**Potential issue:** This could lead to unexpected behaviour. Consider refactoring."

## 5. Post
- Send one review per PR: `gh api -X POST repos/O/R/pulls/N/reviews --input -` with `{commit_id, event: "COMMENT", body, comments: [{path, line, side: "RIGHT", body}]}`.
- The body is one or two plain lines on the main theme.
- Never request changes, and add no AI attribution. Approve only as in re-review below.
- Report each review URL and comment count.

## Re-review
- Fetch with `+pull/N/head:refs/remotes/review/pr-N`, since branches get rebased. Review only the new commits.
- Check each earlier comment against the code, not the "fixed" reply or resolved state.
- Not fixed: reply on that thread in one line. New bugs: post as a fresh COMMENT review.
- Every comment fixed and nothing new: approve with `event: "APPROVE"` and a one-line body.

## 6. Design doc (big features, ask first)
- Big feature: spans more than one repo, adds a migration, a new flow or a shared format or event change, or about 1500+ diff lines in total. Small PRs get comments only.
- For a big feature, after posting, always ask a yes or no: "want a design doc for this?" Write it only on yes. Skip the question for small PRs. Write it anyway if the user already asked for one.
- Write a page with hand-drawn inline SVG diagrams, no Mermaid. Publish it if a tool is available.
- Open with the conclusion and the safe deploy order.
- HLD: context diagram with labelled arrows, a per-repo responsibilities table, access layers, data model, feature-off behaviour, rollout.
- LLD: one request traced through, async and permission flows, how context propagates, state flows, key files.
- End with an open-issues table built from the verified findings. Give every diagram a one-line caption.
