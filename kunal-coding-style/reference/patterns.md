# Patterns: when to use each

Start with a function and a map. Use a class hierarchy only when each variant has state or several methods.

| Pattern | Use when | Shape |
|---|---|---|
| Strategy | behaviour varies by type and the set of types grows | `Record<Kind, Handler>` |
| Factory | construction depends on input, or hides concrete classes | `createNotifier(channel)` |
| Registry / plugin | new variants should be added without touching the core loop | `register()` plus iterating the registry |
| Adapter | wrapping a third-party SDK behind your own interface | `PaymentGateway` ← `StripeAdapter` |
| Decorator / middleware | retry, timeout, cache, logging, metrics | `withRetry(withTimeout(fn))` |
| Repository | keeping persistence apart from business rules | `orders.findPendingOlderThan(date)` |
| Builder | many optional parts, or validation at build time | `.withRange(r).build()` |
| Pipeline | a fixed sequence of steps where steps are swappable | an ordered list of `Step`s and a runner |
| Observer / pub-sub | one producer, many consumers | domain events and handlers |
| Object pool | expensive resources | a bounded, health-checked pool |
| Circuit breaker | a dependency that keeps failing | open, half-open and closed states |
| Value object | a concept with rules (money, email, date range) | an immutable type validated on construction |
| Null object | repeated null checks | a no-op logger, safe defaults |
