# Database Query Plans and Slow-Query Evidence

> **Question it answers:** Is SQL execution the bottleneck, and why is this query doing so much work?

When an endpoint touches a database, the query text alone does not explain its cost.

Execution plans show how the database intends to find, join, sort, group, and filter the data. Tools such as EXPLAIN and EXPLAIN ANALYZE reveal whether an index is used, how many rows pass through each stage, which join strategy was selected, and whether the planner's estimates resemble reality.

<p align="center"><img width="911" height="560" alt="A query waiting 650 ms at a connection gate before 170 ms of execution, and a magnified query plan showing a sequential scan of 2,450,000 rows to return 20 instead of the indexed fast path" src="https://github.com/user-attachments/assets/b4ad8605-7dbb-4c93-9e74-bbf98dd38326" /></p>

This matters because harmless-looking SQL can produce enormous hidden work. A query may return twenty rows after scanning millions. Several one-to-many joins may multiply the intermediate result before aggregation reduces it again. A function applied to an indexed column may prevent the expected access path.

I compare estimated and actual row counts closely. Large differences can indicate outdated statistics, skewed data, correlated fields, or assumptions that hold for development data but not for the largest production tenants.

Slow-query logs and database performance views add another dimension. A query that is moderately slow but executed thousands of times may be more important than one very slow administrative query. Total database cost depends on frequency as well as individual duration.

I also measure connection-pool waiting separately from query execution. A thirty-millisecond query can still belong to a one-second request when the application spends most of that time waiting for an available connection.

The database tool should answer whether SQL execution is the bottleneck, not merely confirm that the request used a database.

## Example

In PostgreSQL:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders
WHERE user_id = 123
ORDER BY created_at
LIMIT 20;
-- Look for: Seq Scan vs. Index Scan, estimated vs. actual rows, and buffers read.
```

To find which queries cost the most in total (frequency × duration), PostgreSQL's `pg_stat_statements` extension ranks them.

## Watch For

- **`EXPLAIN ANALYZE` actually runs the query.** For `INSERT`, `UPDATE` or `DELETE`, wrap it in `BEGIN; … ROLLBACK;`, and avoid running heavy queries against a production primary.
- **Syntax differs by database.** PostgreSQL uses `EXPLAIN (ANALYZE)`, MySQL 8 uses `EXPLAIN ANALYZE`, SQL Server shows the actual execution plan, and SQLite uses `EXPLAIN QUERY PLAN`. The examples on this page use PostgreSQL.
- **Plans depend on data and statistics.** A plan from a small development database can differ completely from production's. Compare against realistic volumes and current statistics.

---

[← Previous: Network Inspection Tools](<../5. Network Inspection Tools>) · [Contents](../README.md#contents) · [Next: Metrics and Time-Series Dashboards →](<../7. Metrics and Time-Series Dashboards>)
