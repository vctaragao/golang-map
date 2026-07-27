# Memory and Performance

Related: [[Golang Expert Map]], [[Concurrency]], [[Toolchain and Modules]]

## Mastery Areas

- Stack vs heap behavior
- Escape analysis
- Allocation patterns and garbage collection impact
- Slice growth, map internals, string/byte conversions
- CPU and memory profiling with `pprof`
- Benchmarks and microbenchmark pitfalls

## You Should Be Able To

- Read profiles and find real bottlenecks.
- Reduce allocations without making code worse.
- Explain when performance work is worth the complexity.

## To do

- [ ] Write benchmarks for a small package you control.
- [ ] Run `pprof` on CPU and memory profiles for that package or service.
- [ ] Identify one allocation hotspot and reduce it without hurting readability too much.
- [ ] Study escape analysis output for a few small examples and summarize what moved to the heap.
- [ ] Keep a short note of performance wins that were meaningful versus micro-optimizations that were not.

## Real Life Project

Build a large log-processing tool that parses files, aggregates metrics, and then tune it with benchmarks, profiling, and allocation analysis until you can explain the real bottlenecks.

## References

- Profiling Go Programs: https://go.dev/blog/pprof
- Go diagnostics overview: https://go.dev/doc/diagnostics
- Compiler optimizations and escape analysis: https://goperf.dev/01-common-patterns/stack-alloc/
- Benchmarking in Go docs: https://pkg.go.dev/testing#hdr-Benchmarks
- Book: _Efficient Go_ by Bartlomiej Plotka
