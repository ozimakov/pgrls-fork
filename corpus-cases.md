# Precision corpus: cases for the rules that have none

**Status (2026-12-28):** [issue #321](https://github.com/pgrls/pgrls/issues/321). Batch 1 is [PR #322](https://github.com/pgrls/pgrls/pull/322): CI 7/7 green, no review yet. Batch 2 is [PR #323](https://github.com/pgrls/pgrls/pull/323), stacked on batch 1.

- [x] Batch 1: 11 rules, 23 cases
- [x] Batch 2: 17 rules, 34 cases
- [x] PR [#323](https://github.com/pgrls/pgrls/pull/323)
- [x] Issue [#324](https://github.com/pgrls/pgrls/issues/324) for SEC037 / SEC018; fix: [status](wrapped-role-functions.md)
- [ ] Batches 3 and 4

## Batch 2 PR text

Part of #321 (batch 2). Stacked on #322: until that merges, this PR also shows its commit. Only the last commit is new.

Adds 34 precision-corpus cases for seventeen rules that had no positive case: SEC007, SEC009, SEC012, SEC019, SEC021, SEC022, SEC024, SEC025, SEC027, SEC030, SEC034, SEC035, SEC036, SEC037, PERF002, PERF004 and HYG003. Each rule gets one positive and one near-miss that must stay silent.

No rule changes, no false positives.

**One miss found, not fixed here**

SEC037 does not report `(SELECT auth.role()) = '<unknown role>'`, only the form without the `SELECT`. The corpus case uses the form it does report, and its note says so. SEC018 has the same gap. Both go into a separate issue.

**Details**

- Each note says what was measured: what a caller of tenant A reads or writes, or for example the error, the duplicate-key failure or the index used. I ran every case on PostgreSQL 15, 16, 17 and 18; all four agree with the notes.
- The harness gets two more Supabase stand-ins: `auth.email()` for SEC034 and an empty `auth.users` for SEC036.
- `_soft_delete_floor` takes `column=` and `floor_for=`. One batch 1 case now uses `column=` instead of a string replace.
- `docs/PRECISION.md` and `corpus/results.json` are regenerated: 80 cases, 52 true positives.

**Tests**

- `corpus/` passes on PostgreSQL 16, 17 and 18 (18 with pglast 7.20). On 15 the lint cases pass; the verdict corpus fails there with or without this change, because it uses `GRANT ... WITH INHERIT`, which needs 16.
- `tests/`: 5,006 passed on one PostgreSQL 16 server. `ruff` and `mypy` pass.
- Not run locally: `demo/`, 12 tests that need Docker, and the tests that skip without it.

## Issue text: SEC037 and SEC018 miss the wrapped form

SEC037 and SEC018 look for the function as a direct operand of the comparison. Written as a scalar sub-select, which is the form PERF001 asks for with `auth.role()`, the same policy is not reported.

| Policy | Reported |
|---|---|
| `auth.role() = 'authenticted'` | SEC037, PERF001 |
| `(SELECT auth.role()) = 'authenticted'` | nothing |
| `owner_role = current_user` | SEC018 |
| `owner_role = (SELECT current_user)` | nothing |

**Effect**

The wrapped policies behave the same as the bare ones. Measured on PostgreSQL 16:

- `owner_role = (SELECT current_user)`: a caller of tenant A reads tenant B's row, because both tenants share the `authenticated` role.
- `(SELECT auth.role()) = 'authenticted'`: tenant A does not read its own row.

For SEC037, following the advice hides the finding: `pgrls fix --rule PERF001` rewrites the first policy into the second, and the next `lint` says "no issues found".

**Reproduce** (0.60.1)

```sql
-- t.sql
CREATE SCHEMA auth;
CREATE FUNCTION auth.role() RETURNS text LANGUAGE sql STABLE AS $$ SELECT 'authenticated'::text $$;
CREATE TABLE public.reports (id int PRIMARY KEY, tenant_id int NOT NULL);
ALTER TABLE public.reports ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.reports FORCE ROW LEVEL SECURITY;
CREATE POLICY typo ON public.reports TO authenticated
    USING (tenant_id > 0 AND (SELECT auth.role()) = 'authenticted');
```

```
pgrls lint --sql-file t.sql --rule SEC037
```

**Plan**

- [ ] In both rules, look through a sub-select that has no `FROM` and returns a single value, as SEC030 does.
- [ ] A sub-select with a `FROM` stays a lookup and stays silent.
- [ ] Tests for both rules, and a corpus case for each wrapped form.

Found while adding corpus cases for #321.
