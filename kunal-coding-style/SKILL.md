---
name: kunal-coding-style
description: Kunal's coding style for how code is shaped. Covers names, flat guard-first functions, SOLID, reuse, patterns only where they pay, performance, types, comments. Per-language files (TS/NestJS, Python, Go, Java) load on demand. Use when writing, refactoring or reviewing code for Kunal. Match the repo where it clearly differs. Pair with kunal-best-practices.
---

# Coding style

Write code a senior engineer would want to inherit. That means clear names, small units, a flat guard-first flow, one home for each responsibility, patterns only where they remove real duplication, and no wasted work. `kunal-best-practices` covers behaviour (errors, retries, security, tests, PRs). This skill covers shape only.

**Language file:** before writing code, read the file for the language you're writing:
`languages/typescript.md`, `languages/python.md`, `languages/go.md` or `languages/java.md`. For any other language, use its mainstream style guide and the repo's existing style.

## Names
- Variables are nouns (`pendingInvoices`). Functions are verb + object (`fetchUserProfile`).
- Booleans start with `is`, `has`, `can` or `should`. Maps say what they map (`usersById`).
- Put units in the name when the type doesn't carry them: `timeoutMs`, `maxSizeBytes`, `ttlSeconds`.
- Name the entity: `invoiceId`, not `id`.
- No `data`, `info`, `obj`, `tmp`, `process()`, `handle()`, or `Manager`/`Helper` classes without a clear job.
- No cryptic abbreviations. Short names only in tiny scopes.
- Use one word per concept across the codebase. A `getX` never mutates.

## Shape
- Guards first, happy path last, no `else` after `return`. More than 2 levels of nesting means extract a function.
- One job and one level of abstraction per function, about 40 lines at most. A block that needs a label should be a named function.
- More than 3 parameters, or any boolean flag: use an options object or keyword-only args, or split the function.
- Three or more cases: use a lookup map or `switch`, not an `if/else` ladder.
- Name complex conditions (`const canRetry = attempt < max && isTransient(err)`). Prefer positive checks.
- Declare variables near first use, immutable by default. Use single blank lines between steps.
- Small pure helpers can be expression-bodied. Ternaries only for a two-way value, never nested.
- Compact is fine, cryptic is not: no `.map` for side effects, no chained tricks.
- Build the result object up front with defaults, then fill it in. Keep blocking `errors` apart from `warnings`.
- Normalise at the edge: `(input ?? '').trim()`, `(items ?? []).slice(0, limit)`.
- Return a Result (or value plus error) for expected outcomes like not-found. Throw for unexpected ones. Be consistent within a module.

## Structure (SOLID, pragmatic)
- One reason to change per unit. Split fetch, decide, persist and notify into separate units.
- Grow by adding a handler or strategy, not by editing a central `switch`. Subtypes keep the base contract. Keep interfaces small.
- Keep the core pure and the shell imperative. Business rules are pure functions, IO is injected at the edges.
- Layers go transport → service → domain → infrastructure, and dependencies point inward.
- Group modules by feature, with tests next to the source. Prefer composition to inheritance.

## Reuse
- Search for an existing helper first. Extract on the second copy of non-trivial logic. Parameterise instead of near-copying.
- Wrap repeated sequences, for example one `request<T>()` for auth → call → log → map errors.
- Keep helpers next to their only consumer, and promote them to shared when a second consumer appears.
- Keep the public surface minimal.
- Write a small focused helper rather than adding a heavy dependency. Use a maintained library for crypto, dates and parsing.

## Patterns
Use a pattern only to remove real duplication or coupling, and start with a function and a map. There is no interface with a single implementation unless it's an IO boundary or test seam. Name the pattern in the type (`TaxStrategy`, `OrderRepository`). To choose one, read `reference/patterns.md`.

## Performance
- Use a Map or Set for lookups, never `find` or `includes` inside a loop. Index once, then look up.
- Hoist invariants and compile regexes once. Cache expensive pure results with a bound.
- Batch IO (no N+1), stream large data, paginate.
- Bound concurrency with a config value, never unbounded fan-out.
- Measure before tuning, and keep the readable version elsewhere.

## Types and data
- Make illegal states unrepresentable: enums or unions for closed sets, value objects for validated concepts.
- Use strict types: no `any` or unchecked casts. External input stays `unknown` until validated.
- Use immutable data and return new objects. No magic values: use named constants, and put tunables in config.
- Use DTOs at boundaries and domain types inside. Never leak ORM rows or raw payloads.
- Use domain error types with a stable `code`. Messages say what failed, for which id, and what to do.

## Comments
- The default is no comment. First rename, extract a function, or add a named constant.
- If the *why* is still unclear, write one short line on the reason, a trap, or a ticket link. Never describe what the code does.
- Doc comments go on the public API only, one sentence, with no `@param` that restates the signature.
- Never write commented-out code, change logs, banners, essays, stale comments, or a TODO without a ticket.

## Before handing over
Every name is clear without opening it. Functions are flat and small. IO is injected and rules are pure. No duplicated logic and no ladders. No speculative abstractions. No N+1 queries and concurrency is bounded. Types are strict with no magic values. Comments are rare and only say why. Formatter and linter pass.
