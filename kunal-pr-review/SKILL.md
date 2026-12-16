---
name: kunal-pr-review
description: Kunal Avghade's way of reviewing pull requests: pull every PR's diff, split big ones across parallel reviewers, verify each finding against the code at the PR head, then post short, natural inline comments on the exact lines as one COMMENT review per PR. Optionally write an HLD/LLD design doc with diagrams. Use when Kunal asks to review PRs, "analyse the PRs and comment on lines", or review a multi-repo change.
---

# Kunal's PR review

Find the real problems, check each one yourself, and leave comments a teammate would actually write.
Also load `kunal-coding-style` and `kunal-best-practices`, plus the repo's own review rules if it has any.

## 1. Gather

- For each PR, get the metadata (title, author, size, head sha, existing reviews and comments) and the diff:
  `gh pr view N -R owner/repo --json ...` and `gh pr diff N -R owner/repo > repo.diff` into the scratchpad.
- Read existing review comments so you don't repeat them.
- Fetch the head into the local clone without checking it out:
  `git -C repo fetch origin pull/N/head:refs/remotes/review/pr-N main:refs/remotes/review/main`.
  Read code with `git show review/pr-N:path`. Never check out, edit, commit or push the author's branch.
- In zsh, write `"review/pr-N:$path"` with quotes, because a bare `$R:s...` is read as a history modifier.

## 2. Split the work

- Review small PRs (under about 800 diff lines) yourself.
- For big ones, start parallel reviewers, each with a narrow file list. Keep it under about 6.
- Write one shared brief file and point every reviewer at it. The brief covers:
  - what the feature is and the one claim to protect (for example "with the flag off, nothing changes");
  - how to read code (the refs above, read-only);
  - what counts: correctness bugs, data leaks, races, missing awaits, wrong filters, N+1 queries, swallowed errors, contract breaks, and team rule breaks; style nits only when they break a rule;
  - the output: a JSON list of `{repo, pr, path, line, severity, comment}`, plus 10-20 lines of design notes;
  - the line rule: `line` is the new-file line number, and it must sit inside a diff hunk;
  - the comment style from section 4.

## 3. Verify before posting

- Open the code yourself for every bug-level finding and every surprising claim. A reviewer's report is a lead, not proof.
- Drop findings that are wrong or that you can't confirm. Soften any that hold only in some cases.
- If two findings describe the same problem, keep one.
- Run a script that checks each `(path, line)` is an added or context line in that PR's diff. GitHub rejects comments on lines outside a hunk.

## 4. Comment style

- 1 to 3 short sentences: the problem, then the fix. Plain English, casual and direct, lowercase is fine.
- Name the concrete case: what input or state goes wrong, and what happens.
- No headings, bold, bullet lists, em dashes, praise, "Consider...", "It's worth noting", or "Potential issue:".
- Ask a question when you're unsure of the intent: "if that's not intended, move X above Y?"

Good:
- "this only ever writes tuples, never removes them. if a delete gets lost the removed member keeps access. retry deletes or have the heal diff and delete extras."
- "import inside the function, move it to the top."

Bad:
- "**Potential issue:** This could lead to unexpected behaviour. Consider refactoring to improve robustness."

## 5. Post

- Post one review per PR with `event: "COMMENT"`. Never approve or request changes unless Kunal says so.
- Use `gh api -X POST repos/O/R/pulls/N/reviews --input -` with
  `{commit_id: <head sha>, event: "COMMENT", body: <one or two lines>, comments: [{path, line, side: "RIGHT", body}]}`.
- The review body is one or two plain lines on the main theme. Don't list every finding again.
- No AI or tool attribution anywhere.
- Report each review URL and comment count back to Kunal.

## 6. Design doc (when asked)

- Write it as a page, and publish it if a publishing tool is available. Hand-draw diagrams in inline SVG, with no Mermaid.
- Open with a conclusion: what it is, what the reader must know, and the safe deploy order.
- HLD covers:
  - a context diagram of who calls whom, with labelled arrows;
  - a responsibilities table per repo;
  - access or authz layers;
  - the data model;
  - the "feature off" behaviour;
  - the rollout timeline.
- LLD covers:
  - one request traced through the main service;
  - async and permission flows;
  - how IDs or context propagate across services;
  - state flows (approval, promotion, backfill);
  - key modules with their file paths.
- End with an open-issues table built from the verified review findings.
- Use simple words and short sections, and caption every diagram with the one thing it shows.

## Done when

- [ ] Every finding was checked against the head code, and every line sits inside the diff.
- [ ] Comments are short and natural, with no duplicates of existing comments.
- [ ] There is one COMMENT review per PR, and its URL is reported.
- [ ] Nothing in the author's branches was changed.
