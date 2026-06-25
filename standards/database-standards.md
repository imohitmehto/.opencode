# Database Standards

Applies to relational and document database usage.

## Data Placement

- Structured, transactional, relationally-constrained data → relational database.
- Flexible, evolving-schema content → document store.
- This split is deliberate per `solution-architect`'s architecture decisions.

## Relational Database

### Schema Design
- Money/currency fields use appropriate fixed-precision type, never floating point.
- Foreign key cascade behavior is set deliberately, considered case by case.
- Unique constraints are enforced at the schema level for any field requiring uniqueness.
- Critical invariants are enforced with database-level constraints.

### Migrations
- Migrations are reviewed in their generated SQL form before applying.
- Destructive changes on tables with production data use a safe, multi-step pattern.
- Migrations affecting large tables are assessed for locking behavior.

### Querying
- No N+1 query patterns.
- Indexes exist for frequently-queried columns.
- Slow queries are diagnosed with query plan analysis before fixing.

### Backups
- Backups run on a defined schedule and are periodically test-restored.
- The restore procedure is documented.

## Document Database

### Schema Design
- Even flexible content enforces required envelope fields (id, status, type).
- Embed data that's small, always read together, and bounded.
- Reference data that's large, shared, or updated independently.
- Avoid unbounded array growth in a single document.

### Indexing
- Unique index on lookup fields.
- Compound index on (status, date) for content filtering.
- New query patterns get an index before shipping.

### State Management (e.g., draft/published)
- State fields are modeled as explicit, indexed fields.
- Public queries filter on published state explicitly.

## General

- Schema changes with performance implications are reviewed jointly by database and infrastructure specialists before shipping.
- No direct production database access for ad hoc fixes without review.
- Test data never contains real user sensitive data.
