# Reflection, unsafe, and Code Generation

Related: [[Golang Expert Map]], [[Types and Interfaces]], [[Memory and Performance]], [[Compiler and Build Internals]]

## Mastery Areas

- Reflection basics and cost model
- Dynamic inspection and invocation with `reflect`
- When `unsafe` is justified and what it risks
- Struct layout and zero-copy style tricks awareness
- Code generation as an alternative to reflection-heavy designs

## You Should Be Able To

- Recognize when reflection is appropriate and when it is a liability.
- Explain why `unsafe` can improve performance but increase fragility.
- Prefer code generation or explicit code when it improves clarity and speed.

## To do

- [ ] Build one small reflection-based utility and measure its complexity and cost.
- [ ] Read the `unsafe` package docs and summarize what guarantees you lose when using it.
- [ ] Inspect how a library you use relies on reflection or generated code.
- [ ] Create a simple code generator for repetitive boilerplate such as enum helpers or serializers.
- [ ] Write a short decision guide for reflection vs generation vs explicit code.

## Real Life Project

Build a mini serialization or validation toolkit twice, once with reflection and once with code generation, then compare performance, complexity, and maintainability.

## References

- Laws of Reflection: https://go.dev/blog/laws-of-reflection
- `reflect` package docs: https://pkg.go.dev/reflect
- `unsafe` package docs: https://pkg.go.dev/unsafe
- `go generate` blog post: https://go.dev/blog/generate
- Book: _100 Go Mistakes and How to Avoid Them_ by Teiva Harsanyi
