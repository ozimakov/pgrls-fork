# SEC050: bucket checked in `USING` but not in `WITH CHECK`

**Status (2026-12-28):** [PR #320](https://github.com/pgrls/pgrls/pull/320) is open for [issue #319](https://github.com/pgrls/pgrls/issues/319). The first CI run failed: a new test left the role `anon` behind. Fixed in [8e6f7a5](https://github.com/ozimakov/pgrls-fork/commit/8e6f7a5); no review yet. [7d12398](https://github.com/ozimakov/pgrls-fork/commit/7d12398) removes an over-report: a restrictive policy that bars the `UPDATE`. Text edits to post: [text-edits.md](text-edits.md).

- [x] Reproduce on Postgres; no duplicate upstream
- [x] Rule, tests, docs, changelog
- [x] PostgreSQL 15-18; full suite, corpus, demo, ruff, mypy
- [x] Issue [#319](https://github.com/pgrls/pgrls/issues/319)
- [x] PR [#320](https://github.com/pgrls/pgrls/pull/320)
- [ ] CI green, review and merge

## Issue text

SEC050 checks one clause of a `storage.objects` policy: `USING`, or `WITH CHECK` for `INSERT`. It misses a policy that names the bucket in `USING` but not in an explicit `WITH CHECK`, which replaces `USING` for the new row. The rule's docs list this as a known gap.

```sql
CREATE POLICY user_files ON storage.objects FOR ALL TO authenticated
    USING (bucket_id = 'avatars' AND owner_id = auth.uid()::text)
    WITH CHECK (owner_id = auth.uid()::text);
```

Measured on PostgreSQL 15-18 (main, a3ab65a: no SEC050 finding in any case):

| Policy | Write | Result |
|---|---|---|
| `FOR ALL` | `INSERT` into another bucket | goes through |
| `FOR ALL` / `FOR UPDATE`, another read policy covers the target bucket | `UPDATE ... SET bucket_id = 'docs' WHERE id = 1` | goes through |
| `FOR UPDATE`, reads limited to the same bucket | the same `UPDATE` | refused: Postgres checks the new row against the read policies |

**Plan**

1. Report the first two cases, and say in the message which write gets through and to which bucket.
2. Stay silent on the third, as SEC040 does: only an `UPDATE` that reads no column gets through. Also stay silent when the buckets a policy names are not known.
3. Count a restrictive policy only if it covers the command and the role, and names the bucket in the clause that checks the new row.
4. Test each case against what Postgres does.

Out of scope, both existing behaviour of the current check: a restrictive `FOR SELECT` bucket policy also silences it for `INSERT` policies, and a `USING` that checks the bucket only inside a sub-select is reported.

## PR text

Fixes #319

SEC050 now reports a `storage.objects` policy that names the bucket in `USING` but not in an explicit `WITH CHECK`:

```
WARNING  SEC050  storage.objects.user_files
  Policy 'user_files' on storage.objects (ALL) names the bucket in USING but not in WITH CHECK, which replaces USING for the new row, so a caller can INSERT an object into any bucket. ...
```

**When it fires**

- `FOR ALL`: an `INSERT` can target any bucket.
- `FOR ALL` / `FOR UPDATE`: another read policy for the same role covers a different bucket, or names none, so an `UPDATE` can move an object there.

**When it stays silent**

- Reads are limited to the same bucket: Postgres refuses the `UPDATE`.
- A restrictive policy checks the bucket of the new row for that command and role.
- The buckets a policy names are not known, or `WITH CHECK` uses `bucket_id` in any way, sub-selects included.
- `WITH CHECK (true)`: left to SEC020.
- A restrictive policy keeps every object of the bucket from the `UPDATE`: that write is not reported.

The existing findings do not change. A policy still gets at most one SEC050 finding.

**Tests**

- 26 new test cases. 22 of them run the `INSERT` and the `UPDATE` on Postgres and compare the result with the rule. They pass on PostgreSQL 15, 16, 17 and 18, and on pglast 7.20.
- One old test, which pinned the gap for `FOR ALL`, is replaced by its opposite.
- 2,209 random policies on PostgreSQL 16, compared with the writes Postgres allows: 2,152 agree, 57 are missed, none is over-reported. Every miss has a restrictive policy on the table.
- `tests/`: 5,031 passed on PostgreSQL 16. `corpus/`, `demo/`, `ruff` and `mypy` pass.
- Not run locally: 12 tests that need Docker, and in the other files the tests that skip without it.
