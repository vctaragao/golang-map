# Architecture and Project Design

Related: [[Golang Expert Map]], [[Types and Interfaces]], [[Data and Persistence]]

## Mastery Areas

- Package boundaries and dependency direction
- Internal vs public packages
- Service layout and application entrypoints
- Configuration management
- API design and backwards compatibility
- When to keep things simple vs introduce layers

## You Should Be Able To

- Organize projects for change, not for theory.
- Keep domain logic isolated from transport and storage details.
- Design packages that stay readable as the codebase grows.

## To do

- [ ] Organize one Go project into clear package boundaries and explain the dependency direction.
- [ ] Refactor one feature so transport, business logic, and persistence are less coupled.
- [ ] Create an `internal` package where it improves encapsulation.
- [ ] Review one public API and simplify names, responsibilities, or package placement.
- [ ] Write a short architecture note explaining why the current structure is simple enough for the project size.

## Real Life Project

Build a modular billing or subscription service with separate packages for domain logic, transport, persistence, and configuration, and keep the dependency direction explicit.

## References

- Organizing a Go module: https://go.dev/doc/modules/layout
- Package names: https://go.dev/blog/package-names
- Style decisions and idioms: https://google.github.io/styleguide/go/
- Project layout discussion: https://github.com/golang-standards/project-layout
- Book: _Architecture Patterns with Python_ for architecture ideas, adapted pragmatically to Go
