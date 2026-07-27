# Data and Persistence

Related: [[Golang Expert Map]], [[Standard Library]], [[Architecture and Project Design]]

## Mastery Areas

- `database/sql` fundamentals
- Transactions and connection pools
- SQL query design and scanning
- Migrations and schema evolution
- Redis, caches, queues, and storage tradeoffs
- Serialization formats and data validation

## You Should Be Able To

- Write data access code that is simple and observable.
- Avoid hidden N+1, transaction, and pooling issues.
- Make persistence choices based on workload and failure modes.

## To do

- [ ] Build a small repository or data-access layer using `database/sql`.
- [ ] Write one transaction flow and document where commit and rollback happen.
- [ ] Tune or at least inspect connection pool settings in a real service.
- [ ] Add logs or metrics around a query path so database behavior is visible.
- [ ] Compare when to use SQL, cache, queue, and blob/object storage for one real application design.

## Real Life Project

Build an inventory and reservations service backed by SQL, with repository code, transactions, connection-pool awareness, and observable slow-query or retry behavior.

## References

- `database/sql` package docs: https://pkg.go.dev/database/sql
- Executing transactions: https://go.dev/doc/database/execute-transactions
- Querying for data: https://go.dev/doc/database/querying
- Canceling in-progress operations: https://go.dev/doc/database/cancel-operations
- Book: _SQL Antipatterns_ by Bill Karwin
