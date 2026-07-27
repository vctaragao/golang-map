# Release Engineering and Distribution

Priority: #must-add

Related: [[Golang Expert Map]], [[Toolchain and Modules]], [[Compiler and Build Internals]], [[Go Security]], [[Production and Observability]]

## Mastery Areas

- Cross-compilation and target-specific builds
- Static binaries, CGO tradeoffs, and container image strategy
- Version embedding and release metadata
- Reproducible builds and release automation
- SBOM, signing, and supply-chain considerations

## You Should Be Able To

- Produce reliable release artifacts for multiple environments.
- Explain why build and packaging choices affect security and operability.
- Automate releases without hiding critical details.

## To do

- [ ] Cross-compile a Go CLI or service for at least two platforms.
- [ ] Compare static and non-static build outputs and document the tradeoffs.
- [ ] Embed version information into a binary and expose it via CLI or HTTP.
- [ ] Build a small release pipeline that packages binaries or container images.
- [ ] Write a release checklist covering provenance, reproducibility, and rollback.

## Real Life Project

Build and ship a multi-platform Go CLI or service with automated releases, embedded version metadata, container packaging, and a documented rollback path.

## References

- Go command docs: https://pkg.go.dev/cmd/go
- Go release engineering blog posts: https://go.dev/blog/
- Docker image best practices: https://docs.docker.com/develop/dev-best-practices/
- SLSA overview: https://slsa.dev/
- Book: _Cloud Native Go_ by Kevin Hoffman
