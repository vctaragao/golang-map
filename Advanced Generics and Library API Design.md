# Advanced Generics and Library API Design

Related: [[Golang Expert Map]], [[Types and Interfaces]], [[Architecture and Project Design]], [[Go Ecosystem and Common Libraries]]

## Mastery Areas

- Constraint design and tradeoffs
- Type inference limits and generic API ergonomics
- Backwards compatibility for public packages
- Library API surface design
- Choosing between generics, interfaces, and concrete types in reusable packages

## You Should Be Able To

- Design generic APIs that stay readable and stable.
- Explain when generics improve a library and when they overcomplicate it.
- Think like a package maintainer, not just an application author.

## To do

- [ ] Build one small reusable package with generics and review the API for clarity.
- [ ] Compare three versions of a library abstraction: concrete, interface-based, and generic.
- [ ] Study one popular Go library API and note how it balances flexibility and simplicity.
- [ ] Write compatibility rules for what you would consider safe changes in a public Go package.
- [ ] Create a note on when to avoid generics even when they are technically possible.

## Real Life Project

Build a reusable in-memory collection, cache, or pipeline library with a public API, then refine its generic design for readability, stability, and maintainability.

## References

- An Introduction to Generics: https://go.dev/blog/intro-generics
- Generic interfaces: https://go.dev/blog/generic-interfaces
- Package names: https://go.dev/blog/package-names
- Go module compatibility guidance: https://go.dev/blog/v2-go-modules
- Book: _Learning Go_ by Jon Bodner
