# Task 20 — Developer A vs. Developer B

## 1. Same result?

Rows returned by A: 419,597

Rows returned by B: 419,597

How I proved they are identical: I used EXCEPT in both directions. Both comparisons returned zero rows.

## 2. Actual execution plans

![Developer A plan](screenshots/01-dev-a-actual-plan.png)

![Developer B plan](screenshots/02-dev-b-actual-plan.png)

## 3. Operators

Both execution plans use similar physical operators.

- **Index Scan:** Reads rows from the nonclustered index on StudentProfiles.
- **Stream Aggregate:** Aggregates ordered rows and helps eliminate duplicate student IDs.
- **Hash Match (Aggregate):** Uses hashing to aggregate and eliminate duplicates.
- **Hash Match (Inner Join):** Matches student records with enrollment records.
- **Bitmap Create:** Creates a bitmap filter to reduce unnecessary row processing.
- **Parallelism (Repartition Streams):** Distributes rows between parallel workers.
- **Parallelism (Gather Streams):** Combines parallel worker results.
- **Sort:** Sorts the final output by StudentNumber and Id.

Logical operations:
- Developer A uses an INNER JOIN followed by DISTINCT.
- Developer B uses EXISTS, which has semi-join semantics.

Physical operations are selected by SQL Server's optimizer.

## 4. Duplicate enrollments

Developer A removes duplicate student rows using DISTINCT after joining students with enrollments.

Developer B uses EXISTS to check whether an enrollment exists for each student. It does not return one row per enrollment.

## 5. Seek / Scan / Sort / Aggregate

Both plans show a nonclustered Index Scan on StudentProfiles, aggregation operators, Hash Match, and Sort.

No Index Seek is visible in the submitted plan screenshots.

## 6. STATISTICS IO and TIME

![Developer A statistics](screenshots/03-dev-a-statistics-io-time.png)

![Developer B statistics](screenshots/04-dev-b-statistics-io-time.png)

Initial measurements:

| Metric | Developer A | Developer B |
|---|---:|---:|
| Enrollments logical reads | 18,541 | 18,541 |
| StudentProfiles logical reads | 2,343 | 2,343 |
| Workfile logical reads | 360 | 360 |
| Workfile physical reads | 15 | 15 |
| CPU time (ms) | 1,610 | 1,765 |
| Elapsed time (ms) | 1,396 | 1,290 |

## 7. Five runs after warm-up

| Run | Order | A elapsed (ms) | B elapsed (ms) |
|---|---|---:|---:|
| 1 | A → B | 1266 | 1266 |
| 2 | B → A | 1504 | 1312 |
| 3 | A → B | 1396 | 1505 |
| 4 | B → A | 1383 | 1351 |
| 5 | A → B | 1527 | 1373 |
| Average | | 1415.20 | 1361.40 |

![Five runs results](screenshots/05-five-runs-results.png)

## 8. Comparison

| Metric | Developer A | Developer B |
|---|---:|---:|
| Returned rows | 419,597 | 419,597 |
| Logical reads (Enrollments + StudentProfiles) | 20,884 | 20,884 |
| Physical reads (base tables) | 0 | 0 |
| Average CPU time (ms) | 1415.20 | 1361.40 |
| Average elapsed time (ms) | 1415.20 | 1361.40 |
| Main logical operators | Inner Join, Distinct | Semi Join |
| Main physical operators | Hash Match, Aggregate, Sort, Parallelism | Hash Match, Aggregate, Sort, Parallelism |
| Estimated subtree cost | To be verified | To be verified |
| Final conclusion | Slower in average elapsed time | Faster in average elapsed time |

## 9. Conclusion

Developer B was approximately 3.8% faster than Developer A in my five measured runs.

Both queries returned exactly the same 419,597 students and had identical logical reads for the two main tables.

Developer B uses EXISTS to check whether a student has at least one enrollment, while Developer A joins all matching enrollment records and then removes duplicates using DISTINCT.

The measured performance difference was relatively small. The result is not guaranteed to remain the same because data volume, indexes, caching, statistics, and execution plans can change as the database grows.
