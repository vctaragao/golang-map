# Compiler and Build Internals

Related: [[Golang Expert Map]], [[Toolchain and Modules]], [[Memory and Performance]], [[Reflection, unsafe, and Code Generation]]

## Mastery Areas

- Escape analysis and inlining
- SSA and optimization awareness
- Linker behavior and binary composition
- Build flags, reproducibility, and binary size tradeoffs
- Cross-compilation and release artifact concerns

## You Should Be Able To

- Explain why the compiler placed values on the heap or inlined a function.
- Use build settings intentionally instead of as cargo-cult flags.
- Connect compiler output to performance, debugging, and release engineering choices.

## To do

- [ ] Inspect compiler escape analysis output for a few small examples.
- [ ] Experiment with inlining-sensitive code and benchmark the result carefully.
- [ ] Build binaries with different linker and debug flags and compare size and debuggability.
- [ ] Cross-compile one CLI or service for at least two targets.
- [ ] Write a note on which compiler and linker flags matter for your common workflows.

## Real Life Project

Build and release a cross-platform CLI, then study how compiler decisions, linker flags, and build settings affect binary size, startup, and debuggability.

## References

- Compiler optimizations and escape analysis: https://goperf.dev/01-common-patterns/stack-alloc/
- Go command docs: https://pkg.go.dev/cmd/go
- Compiler docs package: https://pkg.go.dev/cmd/compile
- Linker docs package: https://pkg.go.dev/cmd/link
- Book: _Efficient Go_ by Bartlomiej Plotka
