# Testing and Quality

Related: [[Golang Expert Map]], [[Error Handling]], [[Toolchain and Modules]]

## Mastery Areas

- Table-driven tests
- Subtests and parallel tests
- Fuzzing
- Benchmarks
- Mocks, fakes, and interface seams
- Race detection and coverage interpretation

## You Should Be Able To

- Write fast tests with good signal.
- Test behavior instead of implementation details.
- Use benchmarks and fuzzing to catch edge cases early.

## To do

- [ ] Write table-driven tests for a non-trivial package.
- [ ] Add subtests that cover happy paths, edge cases, and failure cases.
- [ ] Add one fuzz test to a parser, validator, or transformation function.
- [ ] Write one benchmark and use it to compare two implementations.
- [ ] Replace at least one brittle mock-heavy test with a simpler fake or behavior-based test.

## Real Life Project

Build a validation and pricing engine for an order system and cover it with table-driven tests, subtests, fuzz tests, and benchmarks until the package feels safe to change.

## References

- Testing package docs: https://pkg.go.dev/testing
- Go fuzzing: https://go.dev/doc/security/fuzz/
- Subtests and sub-benchmarks: https://go.dev/blog/subtests
- Test coverage blog post: https://go.dev/blog/cover
- Book: _Learn Go with Tests_ by Chris James
