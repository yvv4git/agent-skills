# Style: PostgreSQL DB Analysis

Rules for analysing PostgreSQL problems in task directories.
Follow [style_md.md](style_md.md) for markdown formatting.
Follow [style_tasks.md](style_tasks.md) for task workflow.

## Goal

Produce a fact-based analysis that explains load, memory, and query problems.
The result must be reproducible from the captured SQL queries and DB snapshots.

## Files

- `task.md` - cleaned problem statement and analysis scope.
- `problems.md` - confirmed problems with evidence and interpretation.
- `approachs.md` - possible fixes, trade-offs, and expected effect.
- `plan.md` - only after the user explicitly asks to fill it.
- `report.md` - only after the user explicitly asks for it.

## Workflow

1. Clean up `task.md` first.
2. Collect read-only evidence from PostgreSQL.
3. Write `problems.md`.
4. Write `approachs.md`.
5. Stop and wait for explicit instructions about `plan.md`.

Do not mix evidence collection with speculative fixes.
Do not write code changes until the user asks for implementation.

## 1. Clean up `task.md`

Before analysis, make `task.md` short and operational.

Required content:

- Problem: what is wrong, where, and why it matters.
- Scope: which DB, environment, and time window to analyse.
- Constraints: read-only DB access, allowed write paths, forbidden actions.
- Inputs: DSN source, config paths, related task files, baseline snapshot.
- Expected output: which files to create or update.

Cleanup rules:

- Remove noise, duplicated text, and unrelated notes.
- Keep commands reproducible and safe.
- Do not print secrets, passwords, or full DSN values in files or logs.
- State explicitly that production DB access is read-only.
- State explicitly that migrations and deploys are forbidden without a direct request.

Example structure:

```markdown
## Проблема
...

## Ограничения
- К БД обращаться только read-only.
- Писать только в каталог задачи.

## Входные данные
- DSN: из `dev/.env.prod`, переменная `POSTGRES_DSN`.
- Базовый снимок: `dev/tasks/.../sub5/analyse.md`.

## Ожидаемый результат
- `problems.md`
- `approachs.md`
```

## 2. Collect evidence

Use read-only queries only.
Capture a snapshot time and compare with a baseline if it exists.

Minimum metadata:

```sql
SELECT now() AS snapshot_at;
SELECT version();
SELECT pg_postmaster_start_time();
SELECT stats_reset FROM pg_stat_statements_info;
```

If `pg_stat_statements_info` is unavailable, use the extension/version-specific source.

### Workload

Use `pg_stat_statements` as the primary source.

```sql
SELECT
  queryid,
  calls,
  round(total_exec_time::numeric, 1) AS total_ms,
  round(mean_exec_time::numeric, 2) AS mean_ms,
  round(max_exec_time::numeric, 1) AS max_ms,
  rows,
  shared_blks_read,
  shared_blks_hit,
  temp_blks_read,
  temp_blks_written,
  wal_bytes,
  query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 50;
```

Also calculate:

- total DB time and average cores: `sum(total_exec_time) / window_seconds`.
- top query share: top 10, top 20, top 50.
- delta since baseline: `delta_calls`, `delta_total_ms`, `ms_per_min`.

### Current activity

```sql
SELECT
  state,
  wait_event_type,
  wait_event,
  count(*) AS cnt
FROM pg_stat_activity
WHERE pid <> pg_backend_pid()
GROUP BY 1, 2, 3
ORDER BY cnt DESC;
```

Check long queries, lock waits, idle backends, and connection sources.

### Memory and settings

```sql
SELECT name, setting, unit, source
FROM pg_settings
WHERE name IN (
  'shared_buffers',
  'work_mem',
  'maintenance_work_mem',
  'autovacuum_work_mem',
  'effective_cache_size',
  'max_connections',
  'max_worker_processes',
  'autovacuum_max_workers'
)
ORDER BY name;
```

```sql
SELECT name, bytes
FROM pg_shmem_allocations
ORDER BY bytes DESC
LIMIT 30;
```

Interpretation rules:

- `shared_buffers` is fixed shared memory.
- `work_mem` is per sort/hash operation, not per connection.
- `maintenance_work_mem` or `autovacuum_work_mem` can cause large peaks during vacuum/index work.
- `effective_cache_size` is a planner hint, not allocated RAM.
- High RSS can come from OS page cache, not only Postgres private memory.

### Tables, indexes, vacuum

```sql
SELECT
  relname,
  n_live_tup,
  n_dead_tup,
  seq_scan,
  idx_scan,
  n_tup_ins,
  n_tup_upd,
  n_tup_del,
  n_tup_hot_upd,
  autovacuum_count,
  autoanalyze_count
FROM pg_stat_user_tables
ORDER BY n_tup_upd DESC
LIMIT 30;
```

```sql
SELECT
  schemaname,
  relname,
  indexrelname,
  idx_scan,
  pg_size_pretty(pg_relation_size(indexrelid)) AS idx_size
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC, pg_relation_size(indexrelid) DESC
LIMIT 30;
```

Check table/index sizes with `pg_total_relation_size`.
Check unused indexes carefully: confirm over a long enough period.

### Query plans

For expensive queries, capture `EXPLAIN`.
Use `EXPLAIN (ANALYZE, BUFFERS)` only on a safe replica, staging, or with explicit approval.

```sql
EXPLAIN (COSTS OFF)
SELECT ...;
```

Record why the plan is bad: seq scan, bad index, OR filter, sort spill, lock contention, or large read amplification.

## 3. Write `problems.md`

`problems.md` must describe problems and how they were detected.

Required structure:

- Snapshot conditions.
- One section per problem.
- Evidence.
- Interpretation.
- Conclusions.

For each problem include:

- Symptom: what is slow, large, or growing.
- Evidence: queryid, SQL, source file, table/index names, metrics.
- Detection: which SQL or command revealed it.
- Output excerpt: key numbers from the query result.
- Why it is a problem: explain the mechanism, not only the number.

### Evidence format

Show the SQL used for detection.
Do not dump huge raw outputs; keep the relevant numbers.

````markdown
### Problem: Rotator reads too much from `crawl_states`

**Detection query**

```sql
SELECT queryid, calls, total_exec_time, shared_blks_read, query
FROM pg_stat_statements
WHERE queryid = 3053675198191507845;
```

**Observed output**

- `calls = 9527`
- `total_exec_time = 702002937 ms`
- `shared_blks_read = 5271703770`

**Why this is a problem**

- The query takes 47.7% of total DB time.
- It reads about 4.5 GB per call, which evicts shared buffers and increases OS page cache pressure.
- The plan filters most of the table through a primary key scan instead of using time indexes.
````

### Interpretation checklist

Always explain why the metric matters:

- High `total_exec_time`: consumes DB CPU/time budget.
- High `mean_exec_time`: bad latency for a frequent path.
- High `shared_blks_read`: physical reads or cache churn.
- High `shared_blks_hit` with high calls: CPU pressure and buffer lock pressure.
- High `temp_blks_written`: spill to disk, often `work_mem` or plan issue.
- High `wal_bytes`/`shared_blks_dirtied`: write amplification.
- High `n_dead_tup`: vacuum lag or churn.
- High seq scans on large tables: missing index or bad query shape.
- Unused large index: extra write and storage cost.
- Many idle connections: memory overhead and pool misconfiguration.

Do not claim causality without evidence.
Separate observed facts from hypotheses.

## 4. Write `approachs.md`

`approachs.md` must contain options, not a blind to-do list.

For each approach include:

- Problem it addresses.
- Proposed change.
- SQL/code/config example when useful.
- Expected effect.
- Risks and side effects.
- Verification steps.
- Rollback or safety note.

Group by priority:

- P0: removes main load or risk.
- P1: reduces significant waste.
- P2: cleanup, observability, long-term improvements.

### Approach format

```markdown
## P0. Split rotator query

**Problem**

- `crawl_states` rotator scans too much data because of OR condition.

**Change**

- Split into two indexed queries and merge ids in application code.

**Expected effect**

- Lower `shared_blks_read`, lower mean latency, less page cache pressure.

**Risks**

- Possible duplicate rows between branches.
- Need to verify both indexes are used.

**Verification**

- Compare `EXPLAIN`, `mean_exec_time`, `shared_blks_read`, and rows deleted.
```

Rules:

- Prefer fixes that remove root cause before micro-optimisations.
- Mark DB schema changes as migrations through `goose`.
- Mark production changes as requiring explicit user approval.
- Suggest measurements before and after each change.

## Safety

- Never run INSERT, UPDATE, DELETE, DDL, VACUUM FULL, REINDEX, or migration commands on production.
- Never expose DSN passwords, tokens, or private host details outside the task when not needed.
- If a diagnostic query can be heavy, limit it and note the risk.
- If data is missing, say what is missing and how to collect it.

## Quality checklist

- `task.md` cleaned and scoped before analysis.
- Snapshot time, DB version, and baseline are recorded.
- Every problem has detection SQL and key output.
- Every problem explains why the observed numbers are bad.
- `approachs.md` has expected effect, risks, and verification.
- No secrets, no guessed numbers, no production writes.
