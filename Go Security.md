# Go Security

Related: [[Golang Expert Map]], [[Standard Library]], [[Networking and Distributed Systems]], [[Production and Observability]]

## Mastery Areas

- Secure defaults for HTTP, TLS, and input handling
- Secret management and configuration safety
- Dependency and supply-chain awareness
- Common Go web security pitfalls
- Vulnerability scanning and response workflow

## You Should Be Able To

- Build Go services with safer defaults.
- Recognize common security weaknesses in Go applications and dependencies.
- Treat security as an engineering discipline, not just a library choice.

## To do

- [ ] Review `crypto/tls`, HTTP security headers, and secure cookie/session basics.
- [ ] Run vulnerability scanning on a Go module and inspect the output.
- [ ] Review one service for input validation, secret handling, and unsafe defaults.
- [ ] Study at least one SSRF, injection, or deserialization-style risk in Go services.
- [ ] Write a Go service security checklist you would apply before deployment.

## Real Life Project

Build a small authenticated API with TLS-aware deployment assumptions, secure configuration handling, request validation, and a dependency-vulnerability review step.

## References

- Go security portal: https://go.dev/security/
- Govulncheck docs: https://go.dev/doc/tutorial/govulncheck
- `crypto/tls` package docs: https://pkg.go.dev/crypto/tls
- OWASP Go Secure Coding Practices: https://owasp.org/www-project-go-secure-coding-practices-guide/
- Book: _Black Hat Go_ by Tom Steele, Chris Patten, and Dan Kottmann
