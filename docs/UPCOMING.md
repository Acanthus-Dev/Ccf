# Upcoming features

Ideas under consideration, with what is known so far. **Nothing here is scheduled or promised.** An item becomes work in `PLAN.md` when the project owner approves it; do not add it to a package before that.

| Feature | Status |
| --- | --- |
| [Direct queries](#direct-queries-database-rows-straight-to-ccf) | Direction agreed by the owner, 2026-12-31. Next step: a CCF prototype on SQL Server, then go or no-go |

Other future work (mobile clients, feature `n`, request bodies) is listed in `ARCHITECTURE.md` §11.

---

## Direct queries: database rows straight to CCF

### In short

Today an EF Core list endpoint does this:

```
database → C# objects → list → columns → CCF bytes
```

A direct query skips the two middle steps:

```
database → columns → CCF bytes
```

The goal is a faster response for **large, read-only lists**, on top of the smaller payload CCF already gives. No response is cached: every request runs its query.

### Why it fits CCF

The encoder already works in two steps (`ARCHITECTURE.md` §4): it extracts rows into `ColumnData` arrays, then a writer that knows nothing about CLR types turns those into bytes. A direct query only replaces the first step and fills `ColumnData` from a `DbDataReader`. The wire format, the writer, the clients and `SPEC.md` stay as they are.

### What a developer would write

A sketch; names are open.

```csharp
app.MapGet("/orders", (AppDbContext db) =>
    CcfResults.Query(
        db.Orders.Where(o => o.IsPaid)
                 .Select(o => new OrderDto(o.Id, o.Customer, o.Total))));
```

- The client accepts CCF: rows go from the reader into columns.
- The client does not accept CCF, or the query is not supported: the normal path runs, and the response is what it would be today.

### What was measured

A prototype outside this repository, on 2026-12-31. **It wrote JSON, not CCF.** It shows what skipping the C# objects is worth, not what this feature will reach.

Requests per second, 8 at a time, median of three 3-second rounds. All variants returned identical JSON.

| Rows | Tracked entities | `AsNoTracking` + DTO, `ToListAsync` | `AsNoTracking` + DTO, streamed | Rows straight to JSON |
| --- | --- | --- | --- | --- |
| 1 | 8,340 | 7,872 | 7,198 | 7,575 |
| 100 | 3,311 | 3,950 | 3,923 | 4,552 |
| 1,000 | 564 | 800 | 798 | 876 |
| 10,000 | 36 | 64 | 84 | 101 |

Median response time at 10,000 rows: 216 ms, 125 ms, 90 ms and 75 ms, in the same order.

What this says:

- **10,000 rows:** 2.8 times the throughput of tracked entities, 1.6 times that of a DTO list and 1.2 times that of a streamed DTO.
- **100 to 1,000 rows:** 10 to 15 % more than a DTO list. Useful, not dramatic.
- **One row:** no gain.

Setup: .NET 10, EF Core 10 with Npgsql, PostgreSQL 16, one table with 9 scalar columns and 20,000 rows. The API, the database and the load generator shared one virtual machine with 2 cores, so treat the figures as a direction only. They are not in `BENCHMARKS.md`, because the code that produced them is not in this repository.

### Limits to expect

Supported at first: a query that EF Core translates completely to SQL and that returns one flat row per item, with the types of `ARCHITECTURE.md` §5.1.

Not supported at first, so the normal path runs:

- nested objects and lists, `Include`, split queries;
- values calculated in C# after the query;
- columns with an EF Core value converter;
- tracked entities, or any endpoint that changes data;
- MVC controllers (minimal APIs first).

### Problems to solve first

1. **Matching columns to fields.** EF Core may name a result column after the entity property and not after the DTO property (`o.Customer` read into `CustomerName`). Matching by column name is therefore not safe. A wrong match would send wrong data without an error, so this comes first.
2. **Detecting unsupported queries.** The check must be certain, for the same reason. When in doubt, use the normal path.
3. **JSON fallback after an encode failure.** Today the fallback reuses the list of objects (`ARCHITECTURE.md` §3.2). A direct query has no list. Either write the JSON from `ColumnData`, or run the query again, which may return different rows.
4. **EF Core features that sit around a query.** Running the command ourselves may bypass retries (`EnableRetryOnFailure`), interceptors and logging. Check each one, then support it or document it.
5. **Unknown row count.** The arrays in `ColumnData` are sized up front today. Here they must grow, within `CcfLimits.MaxRows`.
6. **Memory.** CCF still builds the whole payload before sending (DECISIONS #11), so this does not stream and does not give an earlier first byte.

### Packaging

A separate package, `Acanthus.Ccf.EntityFrameworkCore`, because it needs EF Core. The owner approved that dependency for this package only; `Acanthus.Ccf.Core` keeps depending on the BCL only.

### Go or no-go

Build a CCF prototype in `dotnet/benchmarks` first, and compare it with **today's CCF path** on the same query (`AsNoTracking` + DTO list), at 100, 1,000 and 10,000 rows, on **SQL Server**. PostgreSQL follows if the result is a go; the measurements above are from PostgreSQL, so they do not predict the SQL Server result.

Criteria, confirmed by the owner:

- at least 1.3 times the throughput at 10,000 rows, and no slower at 100 rows;
- less memory allocated per request;
- for the same rows, bytes identical to today's encoder (SPEC §10.1 already requires this);
- every unsupported query in the tests takes the normal path.

If the first two are not met, drop the feature and record the numbers here.

### Decisions by the owner (2026-12-31)

| Question | Decision |
| --- | --- |
| Go criteria | As listed above |
| First database | SQL Server |
| Who gets the direct path | CCF clients only at first. JSON clients keep the normal path |
| Package | `Acanthus.Ccf.EntityFrameworkCore`, which may depend on EF Core |
| Version | Decided after the prototype |
