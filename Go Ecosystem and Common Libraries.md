# Go Ecosystem and Common Libraries

Related: [[Golang Expert Map]], [[Standard Library]], [[Networking and Distributed Systems]], [[Data and Persistence]], [[Production and Observability]]

## Mastery Areas

- Knowing when the standard library is enough and when a third-party library is justified
- Common HTTP routers and web frameworks: `chi`, `gin`, `echo`, `fiber`
- SQL and data tools: `pgx`, `sqlx`, `gorm`, `sqlc`, `ent`
- Configuration and CLI tools: `cobra`, `viper`, `koanf`, `envconfig`
- Logging, testing, and mocking tools: `zap`, `zerolog`, `testify`, `gomock`
- Migrations, RPC, and API tooling: `golang-migrate`, `grpc-go`, `connect-go`, `swaggo`

## You Should Be Able To

- Evaluate whether a library fits Go's style and your project's complexity.
- Choose libraries that solve real problems without over-abstracting simple code.
- Compare ecosystem options by ergonomics, performance, maintenance, and lock-in.
- Explain when the standard library is the better long-term choice.

## To do

- [ ] Build one small HTTP API with the standard library and a second version with `chi` or `gin`, then compare both.
- [ ] Create a comparison note for `pgx`, `sqlx`, `gorm`, `sqlc`, and `ent` with use cases and tradeoffs.
- [ ] Build a CLI tool using `cobra` and configure it with environment-based settings.
- [ ] Try one structured logger such as `zap` or `zerolog` and compare it with `log/slog`.
- [ ] Add migrations to a sample project with `golang-migrate`.
- [ ] Build or inspect one RPC or typed API example with `grpc-go` or `connect-go`.
- [ ] Create personal rules for introducing a third-party dependency into a Go project.

## Real Life Project

Build a small SaaS backend using `chi` or `gin`, `pgx` or `sqlc`, `cobra`, `zap` or `zerolog`, and `golang-migrate`, then document why each library earned its place.

## References

- Awesome Go directory: https://awesome-go.com/
- `chi`: https://github.com/go-chi/chi
- `gin`: https://github.com/gin-gonic/gin
- `pgx`: https://github.com/jackc/pgx
- `sqlc`: https://sqlc.dev/
- `ent`: https://entgo.io/
- `cobra`: https://github.com/spf13/cobra
- `golang-migrate`: https://github.com/golang-migrate/migrate
- `connect-go`: https://connectrpc.com/docs/go/getting-started/
- Book: _Let's Go Further_ by Alex Edwards
