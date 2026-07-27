# Standard Library

Related: [[Golang Expert Map]], [[Networking and Distributed Systems]], [[Data and Persistence]]

## Mastery Areas

- `context`, `io`, `bufio`, `os`, `path/filepath`
- `net`, `net/http`, `http/httptrace`, `httptest`
- `encoding/json`, `xml`, `csv`
- `time`, `regexp`, `sort`, `strings`, `bytes`
- `database/sql`
- `log/slog`

## You Should Be Able To

- Reach for the standard library first.
- Build solid services without over-depending on frameworks.
- Know the behavior and limits of the core packages you use most.

## To do

- [ ] Build one HTTP service using only the standard library.
- [ ] Build one CLI or file-processing tool using `os`, `io`, `bufio`, and `path/filepath`.
- [ ] Parse and emit JSON using `encoding/json` in a real example.
- [ ] Use `database/sql` in a minimal program that queries and scans rows.
- [ ] Keep a personal list of the standard library packages you want to master and add notes as you use them.

## Real Life Project

Build a file upload and processing service using only the standard library, with HTTP endpoints, JSON responses, file storage, background-safe processing steps, and a small `database/sql` metadata layer.

## References

- Standard library index: https://pkg.go.dev/std
- Package-oriented design overview via official docs: https://go.dev/doc/
- `net/http` package docs: https://pkg.go.dev/net/http
- `database/sql` package docs: https://pkg.go.dev/database/sql
- Book: _Powerful Command-Line Applications in Go_ by Ricardo Gerardi
