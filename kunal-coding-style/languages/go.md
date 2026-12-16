# Go

## Tooling
- gofmt and goimports, `go vet`.
- golangci-lint with errcheck, staticcheck, revive and gosec.
- Follow Effective Go.

## Layout
- `cmd/<bin>/main.go` and `internal/<domain>/`.
- Packages named by what they provide. No `util` or `common` packages.

## Naming
- MixedCaps, short receivers.
- Initialisms stay upper-case (`userID`, `HTTPClient`).
- Getters have no `Get` prefix.
- Interfaces are named by behaviour and defined where they're consumed.

## Docs
- Every exported identifier gets a doc comment that starts with its name: `// Charge captures payment for the order.`

## Errors
- `error` is the last return value.
- Wrap with `fmt.Errorf("charging order %s: %w", id, err)`.
- Use sentinel or typed errors and check them with `errors.Is` or `errors.As`.
- No panics for expected failures.

## Config
- Structs with tags, an `applyDefaults()` and a `Validate()` that joins errors with `errors.Join`.

## Concurrency
- `ctx` is the first parameter of anything that blocks.
- Timeouts on every client.
- `errgroup` with `SetLimit` for fan-out.
- Only the sender closes a channel.

## Tests
- Table-driven `_test.go` files with `t.Run`.
- Use small interfaces or function fields as test seams.
