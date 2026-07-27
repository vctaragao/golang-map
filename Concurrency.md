# Concurrency

Related: [[Golang Expert Map]], [[Memory and Performance]], [[Networking and Distributed Systems]]

## Mastery Areas

- Goroutines and scheduler basics
- Channels, buffered vs unbuffered
- `select`, cancellation, timeouts
- `context.Context`
- `sync.Mutex`, `RWMutex`, `WaitGroup`, `Cond`, `Once`, `atomic`
- Worker pools, fan-in, fan-out, pipelines

## You Should Be Able To

- Model ownership and communication clearly.
- Prevent leaks, deadlocks, races, and starvation.
- Choose between channels and locks intentionally.
- Design concurrency with cancellation from the start.

## To do

- [ ] Build a worker pool with goroutines, channels, and cancellation.
- [ ] Implement one fan-in or fan-out pipeline and test shutdown behavior.
- [ ] Write examples using `Mutex`, `RWMutex`, `WaitGroup`, and `atomic`.
- [ ] Run the race detector against intentionally broken code and fix the reported issues.
- [ ] Add `context.Context` timeouts and cancellation to one concurrent workflow.

## Real Life Project

Build a concurrent web crawler or job runner that fetches many URLs in parallel, rate-limits work, cancels cleanly, and reports aggregated results without leaks or races.

## References

- Go blog, concurrency is not parallelism: https://go.dev/blog/waza-talk
- Go blog, pipelines and cancellation: https://go.dev/blog/pipelines
- Go blog, context: https://go.dev/blog/context
- Data Race Detector: https://go.dev/doc/articles/race_detector
- Book: _Concurrency in Go_ by Katherine Cox-Buday
