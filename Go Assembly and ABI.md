# Go Assembly and ABI

Priority: #niche

Related: [[Golang Expert Map]], [[Compiler and Build Internals]], [[Go Runtime Internals]], [[Advanced Memory Management and Allocation Patterns]]

## Mastery Areas

- Basic Go assembly model and calling conventions awareness
- ABI and register/stack interactions at a high level
- Reading compiler output for learning and diagnosis
- When assembly is used in performance-critical or runtime code
- Why most engineers should avoid handwritten assembly

## You Should Be Able To

- Read low-level output well enough to learn from it.
- Explain what the ABI is and why it matters.
- Recognize when assembly-level investigation is justified.

## To do

- [ ] Read a basic overview of Go assembly and ABI concepts.
- [ ] Inspect compiler output for one small function and connect it back to source code.
- [ ] Study one example from the runtime or standard library that uses assembly.
- [ ] Write down the practical reasons most Go teams do not need handwritten assembly.
- [ ] Keep a note on what assembly-level knowledge is useful for diagnostics versus optimization.

## Real Life Project

Build a tiny performance experiment, inspect compiler and assembly output, and explain how the generated code changes across a few implementation variants.

## References

- Quick guide to Go assembler: https://go.dev/doc/asm
- Go compiler docs: https://pkg.go.dev/cmd/compile
- Go linker docs: https://pkg.go.dev/cmd/link
- Runtime package docs: https://pkg.go.dev/runtime
- Book: _Computer Systems: A Programmer's Perspective_ by Bryant and O'Hallaron
