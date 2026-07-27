# Go Runtime Internals

Related: [[Golang Expert Map]], [[Concurrency]], [[Memory and Performance]], [[Go Memory Model]], [[Debugging and Diagnostics Deep Dive]]

## Mastery Areas

- Scheduler model: goroutines, OS threads, and processors
- Stack growth and shrinking
- Garbage collector phases and pacing
- Netpoller and blocking behavior
- How runtime behavior affects latency and throughput

## You Should Be Able To

- Explain how Go schedules work across goroutines and threads.
- Connect runtime behavior to performance symptoms in real services.
- Reason about why a program may stall, thrash, or leak work under load.

## To do

- [ ] Study the G/M/P scheduler model and summarize it in your own words.
- [ ] Read about stack growth, preemption, and GC pacing and connect them to application behavior.
- [ ] Inspect a goroutine profile or runtime trace from a concurrent program.
- [ ] Compare CPU-bound and I/O-bound workloads and note how the runtime behaves differently.
- [ ] Create a note on the runtime mechanisms most likely to affect tail latency.

## Real Life Project

Build a high-concurrency job processor, then use runtime traces, goroutine profiles, and GC observations to explain how the Go runtime behaves under load.

## References

- Go scheduler talk: https://go.dev/s/go11sched
- Go GC guide: https://go.dev/doc/gc-guide
- Go diagnostics overview: https://go.dev/doc/diagnostics
- Runtime package docs: https://pkg.go.dev/runtime
- Book: _Efficient Go_ by Bartlomiej Plotka
