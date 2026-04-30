---
name: supabase-postgres-best-practices
description: Postgres performance optimization and best practices from Supabase. Use this skill when writing, reviewing, or optimizing Postgres queries, schema designs, or database configurations.
license: MIT
metadata:
  author: supabase
  version: "1.1.0"
  organization: Supabase
  date: January 2026
  source: https://github.com/supabase/agent-skills
  security_audit: PASSED — Official Supabase team, MIT license, no bash/network calls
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

## Critical Rules

### 1. Query Performance (CRITICAL)

#### Always add indexes for filtered columns
```sql
-- BAD: Full table scan
SELECT * FROM properties WHERE city = 'CDMX';

-- GOOD: Index on filtered column
CREATE INDEX idx_properties_city ON properties(city);
SELECT * FROM properties WHERE city = 'CDMX';
```

#### Use partial indexes for common filters
```sql
-- Instead of full index, use partial for common queries
CREATE INDEX idx_active_projects ON projects(created_at)
WHERE status = 'active';
```

#### Avoid SELECT *
```sql
-- BAD: Fetches all columns including blobs
SELECT * FROM creatives;

-- GOOD: Only what you need
SELECT id, name, image_url, angle FROM creatives;
```

#### Use EXPLAIN ANALYZE
```sql
-- Always check query plans for slow queries
EXPLAIN ANALYZE SELECT p.*, c.name
FROM projects p
JOIN creatives c ON c.project_id = p.id
WHERE p.user_id = 'uuid-here';
```

### 2. Connection Management (CRITICAL)

#### Use connection pooling
- Always use Supabase's built-in pgBouncer (port 6543)
- For serverless: use `connection_limit=1` per function
- Never open persistent connections from edge functions

#### Avoid long-running transactions
```sql
-- BAD: Holds lock for entire duration
BEGIN;
-- ... slow processing ...
UPDATE projects SET status = 'done' WHERE id = 1;
COMMIT;

-- GOOD: Quick transaction, process outside
-- Process data in app code, then:
UPDATE projects SET status = 'done' WHERE id = 1;
```

### 3. Security & RLS (CRITICAL)

#### Always enable RLS on user-facing tables
```sql
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;

-- Policy: users can only see their own projects
CREATE POLICY "Users see own projects"
ON projects FOR SELECT
USING (auth.uid() = user_id);

-- Policy: users can only insert their own
CREATE POLICY "Users insert own projects"
ON projects FOR INSERT
WITH CHECK (auth.uid() = user_id);
```

#### Use auth.uid() not current_user
```sql
-- BAD: Uses Postgres role
WHERE owner = current_user;

-- GOOD: Uses Supabase auth context
WHERE user_id = auth.uid();
```

#### Never bypass RLS in client code
```sql
-- Service role key bypasses RLS — ONLY use server-side
-- NEVER expose service role key to frontend
```

### 4. Schema Design (HIGH)

#### Use UUIDs for primary keys
```sql
CREATE TABLE projects (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

#### Use TIMESTAMPTZ not TIMESTAMP
```sql
-- BAD: No timezone info
created_at TIMESTAMP DEFAULT now();

-- GOOD: Always timezone-aware
created_at TIMESTAMPTZ DEFAULT now();
```

#### Add foreign key constraints with ON DELETE
```sql
-- Always specify cascade behavior
ALTER TABLE creatives
ADD CONSTRAINT fk_project
FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE;
```

### 5. Concurrency & Locking (MEDIUM-HIGH)

#### Use SELECT FOR UPDATE SKIP LOCKED for queues
```sql
-- Process next available job without blocking
SELECT * FROM jobs
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;
```

#### Avoid full table locks
```sql
-- BAD: Locks entire table
LOCK TABLE projects IN EXCLUSIVE MODE;

-- GOOD: Row-level locking
SELECT * FROM projects WHERE id = 1 FOR UPDATE;
```

### 6. Data Access Patterns (MEDIUM)

#### Use proper pagination
```sql
-- BAD: OFFSET is slow for large tables
SELECT * FROM creatives ORDER BY created_at OFFSET 1000 LIMIT 20;

-- GOOD: Cursor-based pagination
SELECT * FROM creatives
WHERE created_at < '2026-03-20T00:00:00Z'
ORDER BY created_at DESC
LIMIT 20;
```

#### Batch operations
```sql
-- BAD: Individual inserts
INSERT INTO creatives (name) VALUES ('A');
INSERT INTO creatives (name) VALUES ('B');

-- GOOD: Batch insert
INSERT INTO creatives (name) VALUES ('A'), ('B'), ('C');
```

### 7. Monitoring & Diagnostics (LOW-MEDIUM)

#### Check for missing indexes
```sql
-- Find slow queries
SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;
```

#### Monitor table bloat
```sql
-- Check for tables needing VACUUM
SELECT relname, n_dead_tup, last_vacuum, last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

### 8. Advanced Features (LOW)

#### Use generated columns for computed values
```sql
ALTER TABLE properties
ADD COLUMN search_text TEXT GENERATED ALWAYS AS (
  name || ' ' || city || ' ' || COALESCE(description, '')
) STORED;

CREATE INDEX idx_properties_search ON properties USING gin(to_tsvector('spanish', search_text));
```

#### Use JSONB for flexible data
```sql
-- Good for semi-structured data like ad config
ALTER TABLE projects ADD COLUMN draft_config JSONB DEFAULT '{}';

-- Query JSONB efficiently
CREATE INDEX idx_draft_config_angles ON projects USING gin((draft_config->'angles'));
```

## References

- https://www.postgresql.org/docs/current/
- https://supabase.com/docs
- https://wiki.postgresql.org/wiki/Performance_Optimization
- https://supabase.com/docs/guides/database/overview
- https://supabase.com/docs/guides/auth/row-level-security
