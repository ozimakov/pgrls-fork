# SEC051: texts that did not match Supabase Realtime

**Status (2026-12-29):** fixed on [`fix/sec051-text`](https://github.com/ozimakov/pgrls-fork/tree/fix/sec051-text). [PR #328](https://github.com/pgrls/pgrls/pull/328) is open for [issue #327](https://github.com/pgrls/pgrls/issues/327). CI 7/7 green, no review yet.

- [x] Run Realtime's filter on PostgreSQL 16; correct the texts; test; full suite, demo, ruff, mypy
- [x] Issue [#327](https://github.com/pgrls/pgrls/issues/327)
- [x] PR [#328](https://github.com/pgrls/pgrls/pull/328)
- [ ] Review and merge

## Issue text

SEC051 says that with RLS off Realtime sends each change to every subscriber, and that with RLS on it checks each change. Both are wrong. The finding itself is right: with RLS off, one tenant's changes reach other tenants.

Measured by running Realtime's filter, `realtime.apply_rls` from [supabase/walrus](https://github.com/supabase/walrus/blob/21d9978/sql/walrus_migration_0016_fix_apply_rls_role_leak.sql), on PostgreSQL 16 with hand-made WAL records and one subscriber per tenant (Realtime itself was not run):

| Table | `INSERT` / `UPDATE` | `DELETE` |
|---|---|---|
| RLS off, role has `SELECT` | the row, to both tenants | the primary key, to both tenants |
| RLS off, no `SELECT` | `Error 401: Unauthorized`, no row | an event without values |
| RLS off, no primary key | `Error 400: Bad Request, no primary key`, no row | not measured |
| RLS on, role has `SELECT` | the row, only to the tenant who may read it | the primary key, to both tenants |

**Plan**

1. Correct the message, the docstring, `docs/RULES.md`, `README.md` and `AGENTS.md`: the subscriber's role needs `SELECT`, and a `DELETE` is not checked against RLS.
2. Pin the corrected message in a test.

The rule's behaviour does not change. It does not look at grants, and the docs will say so.

## PR text

Fixes #327

SEC051's texts said that with RLS off every subscriber receives every change, and that with RLS on Realtime checks each change. They now say what its filter does:

- RLS off: a change reaches every subscriber whose role has `SELECT` on the table.
- RLS on: Realtime checks each `INSERT` and `UPDATE`. A `DELETE` is not checked and still sends the primary key.

Changed: the message, the docstring, `docs/RULES.md`, `README.md`, `AGENTS.md` and two comments. What the rule reports does not change.

**Also corrected**

- "bypasses the row filtering the REST API would have enforced": with RLS off, the REST API does not filter rows either.
- The example table had no primary key. Realtime then sends an error, not the row.
- SEC032, not only SEC001, can report the same table: when it has policies but RLS is off.
- The docs now say that the rule does not look at grants.

**Tests**

- One new test pins the message; it fails on the old source.
- The behaviour was measured by running `realtime.apply_rls` from supabase/walrus on PostgreSQL 16 with hand-made WAL records. Realtime itself was not run.
- `tests/`: 5,007 passed on PostgreSQL 16. `demo/`, `ruff` and `mypy` pass.
- Not run locally: 12 tests that need Docker, and the tests that skip without it.
