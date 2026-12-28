# Precision corpus: cases for the rules that have none

**Status (2026-12-28):** [issue #321](https://github.com/pgrls/pgrls/issues/321). Batch 1 is [PR #322](https://github.com/pgrls/pgrls/pull/322): CI 7/7 green, no review yet. Batch 2 is [PR #323](https://github.com/pgrls/pgrls/pull/323), stacked on batch 1. Batch 3 is done on [`test/corpus-batch-3`](https://github.com/ozimakov/pgrls-fork/tree/test/corpus-batch-3), stacked on batch 2; its PR is not opened yet.

- [x] Batch 1: 11 rules, 23 cases
- [x] Batch 2: 17 rules, 34 cases
- [x] PR [#323](https://github.com/pgrls/pgrls/pull/323)
- [x] Issue [#324](https://github.com/pgrls/pgrls/issues/324) for SEC037 / SEC018; fix: [status](wrapped-role-functions.md)
- [x] Batch 3: 11 rules, 22 cases
- [ ] [Open the batch 3 PR upstream](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:test/corpus-batch-3?expand=1&title=test%28corpus%29%3A+label+cases+for+eleven+rules+on+functions%2C+triggers+and+views&body=Part+of+%23321+%28batch+3%29.+Stacked+on+%23322+and+%23323%3A+until+those+merge%2C+this+PR+also+shows+their+commits.+Only+the+last+commit+is+new.%0A%0AAdds+22+precision-corpus+cases+for+eleven+rules+that+had+no+positive+case%3A+SEC013%2C+SEC014%2C+SEC015%2C+SEC017%2C+SEC042%2C+SEC046%2C+SEC055+and+VIEW001+to+VIEW004.+Each+rule+gets+one+positive+and+one+near-miss.%0A%0ANo+rule+changes.+pgrls+labels+all+22+correctly%3A+no+false+positive%2C+no+false+negative.%0A%0A%2A%2ADetails%2A%2A%0A%0A-+Each+note+says+what+was+measured%2C+for+example+that+tenant+A+reads+tenant+B%27s+row+through+a+view%2C+or+that+a+cached+plan+keeps+the+first+tenant.+I+ran+every+case+on+PostgreSQL+15%2C+16%2C+17+and+18%3B+all+four+agree+with+the+notes.%0A-+The+near-miss+for+SEC042+still+expects+SEC014%2C+because+SEC014+reports+every+%60SECURITY+DEFINER%60+function.+It+counts+as+a+positive+case.%0A-+The+VIEW002+case+filters+with+%60NOT+LIKE%60.+With+%60status+%3D+%27published%27%60+nothing+leaks%3A+Postgres+treats+%60%3D%60+as+leakproof+and+runs+it+before+the+caller%27s+function.+VIEW002+reports+that+view+too.%0A-+The+harness+creates+the+role+%60app_owner%60%2C+an+ordinary+owner+that+RLS+binds.%0A-+%60docs%2FPRECISION.md%60+and+%60corpus%2Fresults.json%60+are+regenerated%3A+102+cases%2C+68+true+positives.%0A%0A%2A%2ATests%2A%2A%0A%0A-+%60corpus%2F%60+passes+on+PostgreSQL+16%2C+17+and+18+%2818+with+pglast+7.20%29.+On+15+the+lint+cases+pass%3B+the+verdict+corpus+fails+there+with+or+without+this+change%2C+because+it+uses+%60GRANT+...+WITH+INHERIT%60%2C+which+needs+16.%0A-+%60tests%2F%60%3A+5%2C006+passed+on+one+PostgreSQL+16+server.+%60demo%2F%60%2C+%60ruff%60+and+%60mypy%60+pass.%0A-+Not+run+locally%3A+12+tests+that+need+Docker%2C+and+the+tests+that+skip+without+it.)
- [ ] Batch 4
- [ ] Wrapped SEC018 / SEC037 cases, once #323 and #325 merge

## Batch 3 PR text

Part of #321 (batch 3). Stacked on #322 and #323: until those merge, this PR also shows their commits. Only the last commit is new.

Adds 22 precision-corpus cases for eleven rules that had no positive case: SEC013, SEC014, SEC015, SEC017, SEC042, SEC046, SEC055 and VIEW001 to VIEW004. Each rule gets one positive and one near-miss.

No rule changes. pgrls labels all 22 correctly: no false positive, no false negative.

**Details**

- Each note says what was measured, for example that tenant A reads tenant B's row through a view, or that a cached plan keeps the first tenant. I ran every case on PostgreSQL 15, 16, 17 and 18; all four agree with the notes.
- The near-miss for SEC042 still expects SEC014, because SEC014 reports every `SECURITY DEFINER` function. It counts as a positive case.
- The VIEW002 case filters with `NOT LIKE`. With `status = 'published'` nothing leaks: Postgres treats `=` as leakproof and runs it before the caller's function. VIEW002 reports that view too.
- The harness creates the role `app_owner`, an ordinary owner that RLS binds.
- `docs/PRECISION.md` and `corpus/results.json` are regenerated: 102 cases, 68 true positives.

**Tests**

- `corpus/` passes on PostgreSQL 16, 17 and 18 (18 with pglast 7.20). On 15 the lint cases pass; the verdict corpus fails there with or without this change, because it uses `GRANT ... WITH INHERIT`, which needs 16.
- `tests/`: 5,006 passed on one PostgreSQL 16 server. `demo/`, `ruff` and `mypy` pass.
- Not run locally: 12 tests that need Docker, and the tests that skip without it.
