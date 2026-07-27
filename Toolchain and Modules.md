# Toolchain and Modules

Related: [[Golang Expert Map]], [[Testing and Quality]], [[Memory and Performance]]

## Mastery Areas

- `go build`, `go run`, `go test`, `go vet`, `go fmt`
- Modules, versioning, `go mod tidy`, replace directives
- Workspaces with `go work`
- Build tags, environment variables, cross compilation
- Race detector and coverage
- Linters and static analysis

## You Should Be Able To

- Keep builds reproducible and simple.
- Diagnose module resolution issues quickly.
- Use the toolchain to enforce consistency across projects.

## To do

- [ ] Create a module from scratch and publish at least one internal package inside it.
- [ ] Use `go test`, `go vet`, `go fmt`, and coverage on a real project until they feel routine.
- [ ] Break and then fix a dependency setup using `go mod tidy`, version changes, and replace directives.
- [ ] Create a small multi-module example with `go work`.
- [ ] Set up one linter or static analysis tool and decide which checks you actually want to enforce.

## Real Life Project

Build a small multi-module workspace containing a shared library, a CLI, and an HTTP service, then standardize formatting, linting, tests, coverage, and module workflows across all of them.

## References

- Go Modules Reference: https://go.dev/ref/mod
- Tutorial, create a Go module: https://go.dev/doc/tutorial/create-module
- Managing dependencies: https://go.dev/doc/modules/managing-dependencies
- Workspace mode (`go work`): https://go.dev/ref/mod#workspaces
- Book: _Learning Go_ by Jon Bodner
