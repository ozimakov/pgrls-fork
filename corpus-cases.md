# Precision corpus: cases for the rules that have none

**Status (2026-12-29):** [issue #321](https://github.com/pgrls/pgrls/issues/321). Batch 1 is [PR #322](https://github.com/pgrls/pgrls/pull/322): CI 7/7 green, no review yet. Batch 2 is [PR #323](https://github.com/pgrls/pgrls/pull/323), stacked on batch 1. Batch 3 is done on [`test/corpus-batch-3`](https://github.com/ozimakov/pgrls-fork/tree/test/corpus-batch-3), stacked on batch 2; as [PR #326](https://github.com/pgrls/pgrls/pull/326). Batch 4, the last one, is done on [`test/corpus-batch-4`](https://github.com/ozimakov/pgrls-fork/tree/test/corpus-batch-4), stacked on batch 3; it is [PR #329](https://github.com/pgrls/pgrls/pull/329). The SEC033 notes were corrected in batch 1 ([1d6efde](https://github.com/ozimakov/pgrls-fork/commit/1d6efde)) and merged into the later batches. Text edits posted: [text-edits.md](text-edits.md).

- [x] Batch 1: 11 rules, 23 cases
- [x] Batch 2: 17 rules, 34 cases
- [x] PR [#323](https://github.com/pgrls/pgrls/pull/323)
- [x] Issue [#324](https://github.com/pgrls/pgrls/issues/324) for SEC037 / SEC018; fix: [status](wrapped-role-functions.md)
- [x] Batch 3: 11 rules, 22 cases
- [x] PR [#326](https://github.com/pgrls/pgrls/pull/326)
- [x] Batch 4: 14 rules, 28 cases
- [x] PR [#329](https://github.com/pgrls/pgrls/pull/329)
- [ ] Wrapped SEC018 / SEC037 cases, once #323 and #325 merge

## Batch 4 PR text

Part of #321 (batch 4, the last one). Stacked on #322, #323 and #326: until those merge, this PR also shows their commits. New here: commit f10997b; the merge commit only brings in #322.

Adds 28 precision-corpus cases for fourteen rules that had no positive case: SEC016, SEC023, SEC029, SEC041, SEC043, SEC044, SEC045, SEC047, SEC048 and SEC050 to SEC054. Each rule gets one positive and one near-miss. With this, every rule that the corpus can hold has a positive case. HYG001 cannot have one, because a live database refuses a policy on a missing column.

No rule changes. pgrls labels all 28 correctly: no false positive, no false negative.

**Details**

- Each note says what was measured, for example that a member of a `BYPASSRLS` role reads every row after `SET ROLE`. I ran every case on PostgreSQL 15, 16, 17 and 18; all four agree with the notes.
- SEC051 is measured up to the change stream: it carries both tenants' rows. Realtime itself was not run; what it filters is taken from Supabase's documentation, and the notes say so.
- The near-misses for SEC029 and SEC047 still expect another rule (SEC016, SEC039), so they count as positive cases.
- Not covered: SEC029 also reports a membership granted `WITH SET FALSE`, which its documentation describes as a deliberate over-report. That syntax needs PostgreSQL 16, so the case would not load on 15.
- Harness: a case can name the schemas to scan (`storage` for SEC050). Roles, publications and foreign servers outlive the per-case reset, so the harness drops the ones that cases create, also after the last case.
- The foreign-table cases need the `file_fdw` extension, which the official PostgreSQL images include.
- `docs/PRECISION.md` and `corpus/results.json` are regenerated: 130 cases, 94 true positives.

**Tests**

- `corpus/` passes on PostgreSQL 16, 17 and 18 (18 with pglast 7.20). On 15 the lint cases pass; the verdict corpus fails there with or without this change, because it uses `GRANT ... WITH INHERIT`, which needs 16.
- `tests/`: 5,006 passed on one PostgreSQL 16 server. `demo/`, `ruff` and `mypy` pass.
- Not run locally: 12 tests that need Docker, and the tests that skip without it.
