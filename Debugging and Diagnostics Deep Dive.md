# Debugging and Diagnostics Deep Dive

Related: [[Golang Expert Map]], [[Go Runtime Internals]], [[Memory and Performance]], [[Production and Observability]]

## Mastery Areas

- Interactive debugging with `delve`
- Goroutine dumps, heap profiles, CPU profiles, traces
- Diagnosing leaks, deadlocks, stalls, and contention
- Reading runtime and application signals together
- Production debugging workflows under pressure

## You Should Be Able To

- Diagnose Go failures beyond basic logging.
- Choose the right diagnostic tool for the symptom you see.
- Move from symptom to root cause using traces, profiles, and dumps.

## To do

- [ ] Debug a small Go program with `delve` and inspect stack frames, locals, and goroutines.
- [ ] Capture and read CPU, heap, and goroutine profiles from a running service.
- [ ] Use `go tool trace` or equivalent tracing output on one concurrent workload.
- [ ] Reproduce and diagnose one leak, one deadlock, and one slowdown in a sandbox.
- [ ] Create a personal debugging playbook for common Go production failures.

## Real Life Project

Build a deliberately failure-prone API or worker system, then diagnose memory leaks, blocked goroutines, and performance regressions using Go’s debugging and tracing tools.

## References

- Go diagnostics overview: https://go.dev/doc/diagnostics
- Delve docs: https://github.com/go-delve/delve/tree/master/Documentation
- Profiling Go Programs: https://go.dev/blog/pprof
- Execution tracer blog post: https://go.dev/blog/trace
- Book: _Cloud Native Go_ by Kevin Hoffman
