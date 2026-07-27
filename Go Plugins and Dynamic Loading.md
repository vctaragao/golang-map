# Go Plugins and Dynamic Loading

Priority: #niche

Related: [[Golang Expert Map]], [[Reflection, unsafe, and Code Generation]], [[Architecture and Project Design]], [[Release Engineering and Distribution]]

## Mastery Areas

- Plugin architecture concepts
- Go `plugin` package limitations and portability concerns
- Dynamic loading versus compile-time composition
- Versioning, compatibility, and operational risks
- Safer alternatives to plugin systems in Go

## You Should Be Able To

- Explain why plugin-based systems are attractive and why they are risky.
- Evaluate whether dynamic loading is worth the complexity.
- Prefer simpler extensibility models when they solve the real problem.

## To do

- [ ] Read the `plugin` package docs and summarize its platform and compatibility limits.
- [ ] Compare plugin loading against config-driven composition or RPC-based extensibility.
- [ ] Design one extension system and justify whether plugins are needed.
- [ ] Document the deployment and versioning risks of dynamic loading in Go.
- [ ] Create a rule of thumb for when to avoid plugin architectures entirely.

## Real Life Project

Build a small extensible CLI or processing system, then compare a plugin-based design against a simpler compile-time or RPC-based extension model.

## References

- `plugin` package docs: https://pkg.go.dev/plugin
- Go issues and discussions around plugins: https://github.com/golang/go/issues?q=is%3Aissue+plugin
- Go blog and design discussions: https://go.dev/blog/
- HashiCorp plugin system docs: https://github.com/hashicorp/go-plugin
- Book: _Designing Data-Intensive Applications_ by Martin Kleppmann
