# Networking and Distributed Systems

Related: [[Golang Expert Map]], [[Concurrency]], [[Production and Observability]]

## Mastery Areas

- HTTP servers and clients
- Middleware, request lifecycles, cancellation
- gRPC and protobuf basics
- Timeouts, retries, backoff, idempotency
- Queues, streams, and background workers
- Service-to-service communication patterns

## You Should Be Able To

- Build reliable networked services.
- Reason about latency, partial failure, and overload.
- Carry context, deadlines, and tracing through call chains.

## To do

- [ ] Build an HTTP API with middleware, request validation, and proper status codes.
- [ ] Add client-side timeouts, retries, and backoff to one outbound network call.
- [ ] Build one background worker or queue consumer in Go.
- [ ] Implement graceful cancellation across service boundaries with `context.Context`.
- [ ] Document the failure modes of one service you build, including latency, overload, and partial failure.

## Real Life Project

Build a webhook delivery platform with an HTTP API, retrying outbound calls, background workers, idempotent processing, and clear timeout and cancellation behavior.

## References

- `net/http` package docs: https://pkg.go.dev/net/http
- Go blog, context: https://go.dev/blog/context
- gRPC Go basics: https://grpc.io/docs/languages/go/basics/
- Advanced Go Concurrency Patterns: https://go.dev/blog/io2013-talk-concurrency
- Book: _Distributed Services with Go_ by Travis Jeffery
