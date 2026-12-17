---
name: supabase-postgres-best-practices
description: Postgres and Supabase best practices, Supabase's guide plus our outage rules. Load before writing or changing SQL, schema, migrations, RLS, indexes or database query code in app code, and when diagnosing slow queries, locks or connection exhaustion.
---

# Supabase Postgres Best Practices

Comprehensive performance optimization guide for Postgres, maintained by Supabase. Contains rules across 8 categories, prioritized by impact to guide automated query optimization and schema design.

## When to Apply

Reference these guidelines when:
- Writing SQL queries or designing schemas
- Implementing indexes or query optimization
- Reviewing database performance issues
- Configuring connection pooling or scaling
- Optimizing for Postgres-specific features
- Working with Row-Level Security (RLS)

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Query Performance | CRITICAL | `query-` |
| 2 | Connection Management | CRITICAL | `conn-` |
| 3 | Security & RLS | CRITICAL | `security-` |
| 4 | Schema Design | HIGH | `schema-` |
| 5 | Concurrency & Locking | MEDIUM-HIGH | `lock-` |
| 6 | Data Access Patterns | MEDIUM | `data-` |
| 7 | Monitoring & Diagnostics | LOW-MEDIUM | `monitor-` |
| 8 | Advanced Features | LOW | `advanced-` |

## How to Use

Read individual rule files for detailed explanations and SQL examples:

```
references/query-missing-indexes.md
references/query-partial-indexes.md
references/_sections.md
```

Each rule file contains:
- Brief explanation of why it matters
- Incorrect SQL example with explanation
- Correct SQL example with explanation
- Optional EXPLAIN output or metrics
- Additional context and references
- Supabase-specific notes (when applicable)

## References

- https://www.postgresql.org/docs/current/
- https://supabase.com/docs
- https://wiki.postgresql.org/wiki/Performance_Optimization
- https://supabase.com/docs/guides/database/overview
- https://supabase.com/docs/guides/auth/row-level-security

## Our outage rules

From our own incidents. They bind app code that calls the database as much as SQL.

1. **No unbounded `Promise.all` fan-out over database calls.** One query per row of a list that can grow exhausts the pool and the connection limit at once. Batch into one query (`in`, `= any($1)`, one `upsert` of the array); when calls cannot be batched, run a small fixed pool (for example 5 at a time).

   ```ts
   // wrong
   await Promise.all(ids.map((id) => db.from('orders').update({ seen: true }).eq('id', id)))
   // right
   await db.from('orders').update({ seen: true }).in('id', ids)
   ```

2. **Look up one row by its primary key.** A paginated list plus `.find()` misses every row past the first page and reads a whole page to return one.

   ```ts
   // wrong
   const { data } = await db.from('orders').select('*').range(0, 999)
   const order = data?.find((o) => o.id === id)
   // right
   const { data: order } = await db.from('orders').select('*').eq('id', id).maybeSingle()
   ```

3. **Return early from a no-op write or sync before taking a row lock.** Retries and polling resend the same payload; each `for update` on an unchanged row queues behind real writers for nothing. Compare incoming with stored, or let the `where` do it.

   ```sql
   -- wrong
   select * from carts where id = $1 for update;
   update carts set items = $2 where id = $1;
   -- right
   update carts set items = $2, updated_at = now() where id = $1 and items is distinct from $2;
   ```

4. **Reconnect with capped, fully jittered backoff, and refresh only the affected scope.** After a blip every client reconnects together; a fixed delay plus a refetch of everything turns it into a stampede on the database.

   ```ts
   // wrong
   setTimeout(connect, 1000)
   onReconnect(() => refetchAll())
   // right
   setTimeout(connect, Math.random() * Math.min(30_000, 500 * 2 ** attempt))
   onReconnect(() => refetch(channel.table, channel.ids))
   ```
