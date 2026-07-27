# cgo and Foreign Function Interfaces

Priority: #nice-to-add

Related: [[Golang Expert Map]], [[Compiler and Build Internals]], [[Syscalls, OS Integration, and Low-Level I-O]], [[Release Engineering and Distribution]]

## Mastery Areas

- How Go calls into C and what cgo generates
- Memory ownership across Go and C boundaries
- Performance, portability, and deployment costs of cgo
- Callbacks, pointers, and safety restrictions
- When to avoid cgo entirely

## You Should Be Able To

- Explain why cgo changes performance and deployment characteristics.
- Avoid common ownership and boundary mistakes.
- Evaluate whether a C dependency is worth the operational cost.

## To do

- [ ] Build a tiny example that calls a small C function from Go.
- [ ] Study the cgo pointer-passing rules and summarize them in plain language.
- [ ] Compare pure Go and cgo-based implementations of one dependency if possible.
- [ ] Document the build, test, and deployment complications introduced by cgo.
- [ ] Write decision rules for when you would reject a cgo dependency.

## Real Life Project

Build a Go wrapper around a small C library or system API, then document the memory ownership, build pipeline, portability, and performance tradeoffs.

## References

- cgo docs: https://pkg.go.dev/cmd/cgo
- Go wiki on cgo: https://go.dev/wiki/cgo
- Go command docs: https://pkg.go.dev/cmd/go
- `unsafe` package docs: https://pkg.go.dev/unsafe
- Book: _The Go Programming Language_ by Donovan and Kernighan
