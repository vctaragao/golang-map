# Types and Interfaces

Related: [[Golang Expert Map]], [[Syntax and Core Semantics]], [[Architecture and Project Design]]

## Mastery Areas

- Structs, methods, embedding, composition
- Interfaces and implicit implementation
- Type assertions and type switches
- Generics: type parameters, constraints, tradeoffs
- API design with concrete types vs interfaces

## You Should Be Able To

- Design small, focused interfaces.
- Avoid unnecessary abstractions.
- Use generics where they improve clarity, not just reuse.
- Explain the difference between interface values, nil interfaces, and typed nils.

## To do

- [ ] Implement the same small feature once with concrete types and once with interfaces, then compare the tradeoffs.
- [ ] Build a package that uses struct embedding and composition instead of inheritance-style thinking.
- [ ] Write examples for type assertions, type switches, nil interfaces, and typed nil values.
- [ ] Refactor one piece of code to reduce an interface that is too broad.
- [ ] Implement one generic helper and document why generics improve that case.

## Real Life Project

Build a notification service that can send email, SMS, and webhook notifications through interchangeable providers, using small interfaces, composition, and one or two targeted generic helpers.

## References

- Effective Go, interfaces and methods: https://go.dev/doc/effective_go
- Go blog, laws of reflection: https://go.dev/blog/laws-of-reflection
- Go blog, generic interfaces: https://go.dev/blog/generic-interfaces
- Go FAQ, nil errors and interfaces: https://go.dev/doc/faq#nil_error
- Book: _Learning Go_ by Jon Bodner
