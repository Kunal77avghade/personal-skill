---
name: kunal-best-practices
description: Kunal's rules for making a change safely. Covers root cause first, failure classes and bounded retries, timeouts and cleanup, idempotency, security at shell/SQL/path boundaries, wire-format compatibility, durable workflows, tests and small PRs, plus the pre-handover checklist. Use with kunal-coding-style when writing, fixing or reviewing code for Kunal.
---

# Best practices

The goal is code that survives network blips, retries, restarts and dead dependencies, and that says clearly what happened when it fails. `kunal-coding-style` covers shape. This skill covers behaviour.

## Before coding
1. Read the repo's rules and lint config, plus 2 or 3 neighbouring files, and match them. Write to the strict standard even if the repo is lax.
2. Search for an existing helper before adding one.
3. State the root cause in one sentence, then fix it where it starts. "Stuck in RUNNING" usually means a status or heartbeat is lying.
4. Make the smallest change that fixes the cause, with no drive-by refactors.
5. Check who consumes what you touch: event names, schemas, workflow signatures, DB columns, env vars, routes. Renaming any of these breaks every consumer.

## Design
- Separate pure decision logic from thin IO orchestration.
- Make it idempotent. Any step may run twice, so check the state first and use deterministic ids, upserts and "create if missing".
- Bound everything: loops over external data, queues, recursion depth, batch sizes.
- Read timeouts, intervals, pool sizes, concurrency and retry counts from config once, with safe defaults.
- Handle each OS through a per-platform map, not scattered `if platform` checks.
- Grow through registries or strategy maps, not `if` chains.

## Failures
Classify every failure by type, never by message text:

| Class | Example | Action |
|---|---|---|
| Recoverable | network blip, lock | retry with backoff |
| Exhausted | hit max attempts | raise a distinct non-retryable type and record it |
| Item-level | one bad row | add it to `errors[]` and continue |
| Fatal | bad config, auth | fail fast, non-retryable, clear message |

- Every retry policy has a max attempt count and a list of non-retryable types.
- Catch only at boundaries (route, job or activity entry, worker loop, plugin loop). Log once with context, then re-throw a typed error. Never `catch {}`, and never log-and-rethrow at every layer.
- Keep the cause: `{ cause }`, `%w`, `raise … from exc`.
- Pre-flight before expensive work: input exists, connection is alive, disk has space.
- Fail loudly at startup on missing required config. Degrade with a `warn` on optional dependencies.

## Async and resources
- Everything that can hang has a timeout, and its timer is cleared.
- A promise rejects or resolves once, even with several event sources (use a `settled` flag).
- Everything started is stopped in `finally` or a shutdown hook: timers, streams, processes, handles, locks. Initialise handles to null before `try`.
- No floating promises. Callbacks inside intervals and event handlers wrap their body in try/catch.
- Use `allSettled` (or per-item try) for fan-out, chunked or limited. Never an unbounded `map(async)`.
- Worker processes log uncaught exceptions and exit on them.

## Durable workflows (Temporal-style)
- Workflow code is deterministic: no clock, random, IO or env reads. Use SDK helpers, and do IO in activities.
- Activities are idempotent and heartbeat only while making real progress. Heartbeat timeout is at least 3× the interval.
- Use deterministic child workflow ids. Use continue-as-new for long loops.
- Changing a signature while runs are in flight is a migration: use patching, or keep accepting the old shape.
- Raise application failures with a `type` the workflow can branch on.

## Security
- No secrets in code, logs, commits or fixtures. Templates hold placeholders only. Mask tokens and personal data, and log ids rather than payloads.
- Shell: pass an argument array with no shell. If a shell is unavoidable, escape each value for that shell, and keep credentials off the command line.
- SQL: parameterised queries only. Validate at the edge and reject unknown fields.
- Resolve outside paths and confirm they stay under the base directory (no `..` or symlink escape).
- Least privilege. Commit the lockfile, put CVE bumps in their own PR, and don't add a dependency for a 30-line helper.

## Data and compatibility
- Wire formats are contracts. Adding an optional field is safe. Renaming, removing or retyping means updating every consumer, or keeping the old field during a transition.
- DB changes go through migrations: expand, then migrate, then contract. Never edit a migration that has already run.
- Keep event and queue names as constants in one module. Compare times and sizes exactly, never as formatted strings.

## Observability
- Every log line in a request or job carries a correlation id. Use the structured logger, never print.
- Log each failure once, at the boundary that handles it, with the stack and ids.
- Add metrics (counts, durations, queue depth) for long-running work.

## Testing
- Every fix gets a regression test that fails before it and passes after. Error branches get tests too.
- Tests sit next to the source and are named for behaviour. Mock at module boundaries, with typed mocks and per-test fixtures.
- Make tests deterministic: fake timers, no network, no sleeps. Assert on outcomes and the calls that matter, not on log text.
- Run the repo's lint and test commands, and report failures honestly.

## PRs
- One concern per PR. The description covers the root cause, the fix, how it was verified, and impact (new env vars with their defaults, migrations).
- New env vars go into the template, the deploy config and the config loader in the same PR.
- If main breaks, revert first. Never commit generated output, env files or debug logs.

## Pre-handover checklist
1. Root cause stated, and the fix is the smallest one.
2. Consumers of every touched contract checked.
3. Failures typed and classified. Every call has a timeout and every retry is bounded.
4. Everything cleaned up in `finally` or on shutdown. Safe to re-run, and all loops bounded.
5. No secrets. Shell, SQL and path inputs are safe.
6. Correlation id on every log line, and each failure logged once.
7. Regression and error-path tests added, and lint and tests pass.
8. Nothing left behind: commented-out code, TODO without a ticket, debug prints, magic numbers, unused imports.
