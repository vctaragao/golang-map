# Error Handling

Related: [[Golang Expert Map]], [[Testing and Quality]], [[Production and Observability]]

## Mastery Areas

- Idiomatic `error` handling
- Wrapping with `fmt.Errorf` and `%w`
- `errors.Is`, `errors.As`, sentinel errors, typed errors
- Context-rich error messages
- Boundaries between returned errors, retries, and panics

## You Should Be Able To

- Build error chains that are easy to debug.
- Decide when an error should be retried, handled, or surfaced.
- Avoid hiding root causes with vague messages.

## To do

- [ ] Refactor one small project so every returned error includes useful context.
- [ ] Create examples using `errors.Is`, `errors.As`, wrapped errors, and sentinel errors.
- [ ] Document when your codebase should return an error versus panic.
- [ ] Add retry logic to one I/O operation and define which errors are retryable.
- [ ] Review a real code path and rewrite vague error messages into actionable ones.

## Real Life Project

Build a CSV import tool that validates rows, writes valid records to storage, retries transient failures, and produces a detailed error report with wrapped errors and clear failure categories.

## References

- Working with Errors in Go 1.13: https://go.dev/blog/go1.13-errors
- Error handling and Go: https://go.dev/blog/error-handling-and-go
- Go FAQ, panic and recover: https://go.dev/doc/faq#panic
- Standard library docs for `errors`: https://pkg.go.dev/errors
- Book: _100 Go Mistakes and How to Avoid Them_ by Teiva Harsanyi
