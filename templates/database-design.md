# Database Design: <Feature / Model Name>

**Author:** `database-expert` / `nosql-engineer`
**Related Architecture Doc:** <link/reference>

## Storage Choice

<store type> and why, per data placement guidance.

## Schema

### Relational (if applicable)

```
<schema definition>
```

**Relations:**

| Relation | Cardinality | onDelete | onUpdate | Rationale |
|----------|-------------|----------|----------|-----------|
| | | | | |

**Constraints:**

| Field | Constraint | Rationale |
|-------|------------|-----------|
| | | |

### Document Store (if applicable)

```
<document shape / validation schema>
```

**Embed vs. Reference Decisions:**

| Field | Embed or Reference | Rationale |
|-------|---------------------|-----------|
| | | |

## Indexes

| Index | Fields | Purpose |
|-------|--------|---------|
| | | |

## Migration Plan (Relational)

- **Reversible:** Yes / No
- **Production data impact:** None / Backfill required / Locking risk
- **Steps (if multi-step safe migration needed):**
  1. ...

## Money/Currency Fields (if applicable)

Confirm appropriate fixed-precision type used, not floating point.

## Query Patterns Supported

| Query Pattern | Supporting Index |
|-----------------|-------------------|
| | |

## Data Integrity Invariants

Critical rules enforced at the database level, independent of application code.

## Reviewed By

Infrastructure/database specialist sign-off for changes with performance/scale implications.
