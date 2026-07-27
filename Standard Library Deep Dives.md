# Standard Library Deep Dives

Priority: #must-add

Related: [[Golang Expert Map]], [[Standard Library]], [[Networking and Distributed Systems]], [[Data and Persistence]], [[Production and Observability]]

## Mastery Areas

- Deep understanding of `net/http`, `context`, `io`, and `time`
- Deep understanding of `database/sql` and connection behavior
- `encoding/json` behavior and pitfalls
- `sync` and coordination primitives in real libraries
- Reading standard library docs and source effectively

## You Should Be Able To

- Use the standard library with fewer surprises in production.
- Explain important package behaviors from experience, not just API memorization.
- Read standard library source when documentation is not enough.

## To do

- [ ] Deep-dive one standard library package at a time and keep dedicated notes.
- [ ] Read the docs and selected source for `net/http`, `context`, `io`, `time`, `database/sql`, and `encoding/json`.
- [ ] Write examples for the edge cases and surprising behaviors of those packages.
- [ ] Compare at least one third-party library against the standard library equivalent.
- [ ] Create a personal index of standard library packages you consider core to your work.

## Real Life Project

Build a production-style API using mostly the standard library, then document how `net/http`, `context`, `database/sql`, `time`, and `encoding/json` behave under real-world conditions.

## References

- Standard library index: https://pkg.go.dev/std
- `net/http` docs: https://pkg.go.dev/net/http
- `database/sql` docs: https://pkg.go.dev/database/sql
- `context` docs: https://pkg.go.dev/context
- Book: _Let's Go Further_ by Alex Edwards
