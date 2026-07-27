# Production and Observability

Related: [[Golang Expert Map]], [[Error Handling]], [[Networking and Distributed Systems]]

## Mastery Areas

- Structured logging
- Metrics, tracing, and profiling in production
- Graceful shutdown
- Health checks and readiness
- Capacity planning and performance tuning
- Debugging live incidents

## You Should Be Able To

- Operate Go services confidently in production.
- Trace failures from symptom to root cause.
- Make reliability and performance visible with good telemetry.

## To do

- [ ] Add structured logs to one real service using stable field names.
- [ ] Add health checks, readiness, and graceful shutdown to one HTTP service.
- [ ] Export at least basic metrics for request count, latency, and errors.
- [ ] Capture a trace or profile from a running service and explain what it shows.
- [ ] Run a small incident review on one bug or outage and write the root cause, detection, and prevention steps.

## Real Life Project

Build a production-style URL shortener or task API with structured logging, metrics, health endpoints, graceful shutdown, and a small incident-response runbook.

## References

- `log/slog` package docs: https://pkg.go.dev/log/slog
- Profiling Go Programs: https://go.dev/blog/pprof
- Go diagnostics overview: https://go.dev/doc/diagnostics
- OpenTelemetry Go instrumentation: https://opentelemetry.io/docs/languages/go/
- Book: _Cloud Native Go_ by Kevin Hoffman
