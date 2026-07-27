# Go Memory Model

Related: [[Golang Expert Map]], [[Concurrency]], [[Go Runtime Internals]], [[Memory and Performance]]

## Mastery Areas

- Happens-before relationships
- Synchronization guarantees from channels, locks, and atomics
- Visibility and reordering concerns
- Data races vs logical concurrency bugs
- Correct use of `sync/atomic`

## You Should Be Able To

- Explain when writes become visible across goroutines.
- Distinguish race-free code from truly correct concurrent code.
- Use atomics only when you understand the guarantees you need.

## To do

- [ ] Read the Go memory model and rewrite the key guarantees in simpler language.
- [ ] Create examples showing happens-before through channels, mutexes, and atomics.
- [ ] Compare a mutex-based and atomic-based implementation of one shared counter or state machine.
- [ ] Study one example of race-free but logically broken concurrent code.
- [ ] Write a checklist for when to prefer channels, locks, or atomics.

## Real Life Project

Build a rate limiter or in-memory cache with concurrent access, then justify its correctness using happens-before rules and synchronization guarantees.

## References

- The Go memory model: https://go.dev/ref/mem
- `sync/atomic` docs: https://pkg.go.dev/sync/atomic
- Data Race Detector: https://go.dev/doc/articles/race_detector
- Go blog, share memory by communicating: https://go.dev/blog/codelab-share
- Book: _Concurrency in Go_ by Katherine Cox-Buday
