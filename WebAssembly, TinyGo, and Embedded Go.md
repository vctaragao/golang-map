# WebAssembly, TinyGo, and Embedded Go

Priority: #niche

Related: [[Golang Expert Map]], [[Release Engineering and Distribution]], [[Syscalls, OS Integration, and Low-Level I-O]]

## Mastery Areas

- Go WebAssembly targets and limitations
- TinyGo tradeoffs and supported use cases
- Embedded and constrained-environment thinking
- Binary size, runtime limitations, and platform capabilities
- When Go is or is not a good fit for non-server environments

## You Should Be Able To

- Explain what changes when Go leaves the normal server/runtime environment.
- Evaluate whether TinyGo or WASM is suitable for a given use case.
- Understand the deployment and runtime constraints of embedded or browser targets.

## To do

- [ ] Compile a small Go program to WebAssembly and note the practical limits.
- [ ] Read about TinyGo's runtime and supported targets.
- [ ] Compare normal Go and TinyGo tradeoffs for one constrained use case.
- [ ] Document when embedded or browser-side Go is a good fit versus a poor one.
- [ ] Keep a note on the debugging and release challenges for these targets.

## Real Life Project

Build a tiny browser-side utility or embedded-style prototype in Go or TinyGo, then document the target constraints, binary size issues, and debugging workflow.

## References

- Go WebAssembly docs: https://go.dev/wiki/WebAssembly
- TinyGo docs: https://tinygo.org/docs/
- Go command docs: https://pkg.go.dev/cmd/go
- TinyGo GitHub: https://github.com/tinygo-org/tinygo
- Book: _WebAssembly in Action_ by Gerard Gallant
