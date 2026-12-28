# Precision corpus: cases for the rules that have none

**Status (2026-12-28):** [issue #321](https://github.com/pgrls/pgrls/issues/321). Batch 1 is [PR #322](https://github.com/pgrls/pgrls/pull/322): CI 7/7 green, no review yet. Batch 2 is [PR #323](https://github.com/pgrls/pgrls/pull/323), stacked on batch 1. Batch 3 is done on [`test/corpus-batch-3`](https://github.com/ozimakov/pgrls-fork/tree/test/corpus-batch-3), stacked on batch 2; as [PR #326](https://github.com/pgrls/pgrls/pull/326). Batch 4, the last one, is done on [`test/corpus-batch-4`](https://github.com/ozimakov/pgrls-fork/tree/test/corpus-batch-4), stacked on batch 3; its PR is not opened yet. The SEC033 notes were corrected in batch 1 ([1d6efde](https://github.com/ozimakov/pgrls-fork/commit/1d6efde)) and merged into the later batches. Text edits to post: [text-edits.md](text-edits.md).

- [x] Batch 1: 11 rules, 23 cases
- [x] Batch 2: 17 rules, 34 cases
- [x] PR [#323](https://github.com/pgrls/pgrls/pull/323)
- [x] Issue [#324](https://github.com/pgrls/pgrls/issues/324) for SEC037 / SEC018; fix: [status](wrapped-role-functions.md)
- [x] Batch 3: 11 rules, 22 cases
- [x] PR [#326](https://github.com/pgrls/pgrls/pull/326)
- [x] Batch 4: 14 rules, 28 cases
- [ ] [Open the batch 4 PR upstream](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:test/corpus-batch-4?expand=1&title=test%28corpus%29%3A+label+cases+for+fourteen+rules+on+roles%2C+grants+and+schemas&body=Part+of+%23321+%28batch+4%2C+the+last+one%29.+Stacked+on+%23322%2C+%23323+and+%23326%3A+until+those+merge%2C+this+PR+also+shows+their+commits.+New+here%3A+commit+84305f0%3B+the+merge+commit+only+brings+in+the+earlier+batches.%0A%0AAdds+28+precision-corpus+cases+for+fourteen+rules+that+had+no+positive+case%3A+SEC016%2C+SEC023%2C+SEC029%2C+SEC041%2C+SEC043%2C+SEC044%2C+SEC045%2C+SEC047%2C+SEC048+and+SEC050+to+SEC054.+Each+rule+gets+one+positive+and+one+near-miss.+With+this%2C+65+of+the+68+rules+have+a+positive+case.+HYG001+cannot+have+one%2C+because+a+live+database+refuses+a+policy+on+a+missing+column%3B+HYG004+and+PERF005+need+runtime+data.%0A%0ANo+rule+changes.+pgrls+labels+all+28+correctly%3A+no+false+positive%2C+no+false+negative.%0A%0A%2A%2ADetails%2A%2A%0A%0A-+Each+note+says+what+was+measured%2C+for+example+that+a+member+of+a+%60BYPASSRLS%60+role+reads+every+row+after+%60SET+ROLE%60.+I+ran+every+case+on+PostgreSQL+15%2C+16%2C+17+and+18%3B+all+four+agree+with+the+notes.%0A-+SEC051+is+measured+up+to+the+change+stream%3A+it+carries+both+tenants%27+rows.+Realtime+itself+was+not+run%3B+what+it+filters+is+taken+from+Supabase%27s+documentation%2C+and+the+notes+say+so.%0A-+The+near-misses+for+SEC029+and+SEC047+still+expect+another+rule+%28SEC016%2C+SEC039%29%2C+so+they+count+as+positive+cases.%0A-+Not+covered%3A+SEC029+also+reports+a+membership+granted+%60WITH+SET+FALSE%60%2C+which+its+documentation+describes+as+a+deliberate+over-report.+That+syntax+needs+PostgreSQL+16%2C+so+the+case+would+not+load+on+15.%0A-+Harness%3A+a+case+can+name+the+schemas+to+scan+%28%60storage%60+for+SEC050%29.+Roles%2C+publications+and+foreign+servers+outlive+the+per-case+reset%2C+so+the+harness+drops+the+ones+that+cases+create%2C+also+after+the+last+case.%0A-+The+foreign-table+cases+need+the+%60file_fdw%60+extension%2C+which+the+official+PostgreSQL+images+include.%0A-+%60docs%2FPRECISION.md%60+and+%60corpus%2Fresults.json%60+are+regenerated%3A+130+cases%2C+94+true+positives.%0A%0A%2A%2ATests%2A%2A%0A%0A-+%60corpus%2F%60+passes+on+PostgreSQL+16%2C+17+and+18+%2818+with+pglast+7.20%29.+On+15+the+lint+cases+pass%3B+the+verdict+corpus+fails+there+with+or+without+this+change%2C+because+it+uses+%60GRANT+...+WITH+INHERIT%60%2C+which+needs+16.%0A-+%60tests%2F%60%3A+5%2C006+passed+on+one+PostgreSQL+16+server.+%60demo%2F%60%2C+%60ruff%60+and+%60mypy%60+pass.%0A-+Not+run+locally%3A+12+tests+that+need+Docker%2C+and+the+tests+that+skip+without+it.)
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
