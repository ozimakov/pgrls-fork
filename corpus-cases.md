# Precision corpus: cases for the rules that have none

**Status (2026-12-28):** batch 1 of 4 done on [`test/corpus-batch-1`](https://github.com/ozimakov/pgrls-fork/tree/test/corpus-batch-1). Issue and PR not opened upstream yet.

- [x] Batch 1: 11 rules, 23 cases, checked on PostgreSQL 15-18
- [ ] [Open the issue upstream](https://github.com/pgrls/pgrls/issues/new?title=Precision+corpus%3A+add+cases+for+the+rules+that+have+none&body=The+precision+corpus+%28%60corpus%2Fcases.py%60%29+backs+the+published+false-positive+numbers%2C+but+56+of+the+68+rules+have+no+positive+case+in+it.+Two+of+those+%28HYG004%2C+PERF005%29+need+runtime+data+and+are+out+of+scope+by+design%2C+so+54+are+left.+A+regression+in+any+of+them+does+not+show+in+the+corpus+gate.%0A%0A%2A%2APlan%3A%2A%2A+small+batches+grouped+by+theme%2C+each+a+separate+PR.+Every+rule+gets+one+positive+and+at+least+one+near-miss+that+must+stay+silent.+Labels+are+checked+against+what+Postgres+does%2C+not+against+what+pgrls+prints.+A+real+false+positive+found+on+the+way+gets+its+own+issue.%0A%0A-+%5B+%5D+Batch+1%2C+policies+that+admit+too+much%3A+SEC008%2C+SEC010%2C+SEC011%2C+SEC018%2C+SEC020%2C+SEC026%2C+SEC028%2C+SEC031%2C+SEC033%2C+SEC039%2C+SEC040%0A-+%5B+%5D+Batch+2%2C+other+policy+and+table+shapes%3A+SEC007%2C+SEC009%2C+SEC012%2C+SEC019%2C+SEC021%2C+SEC022%2C+SEC024%2C+SEC025%2C+SEC027%2C+SEC030%2C+SEC034%2C+SEC035%2C+SEC036%2C+SEC037%2C+PERF002%2C+PERF004%2C+HYG003%0A-+%5B+%5D+Batch+3%2C+functions%2C+triggers+and+views%3A+SEC013%2C+SEC014%2C+SEC015%2C+SEC017%2C+SEC042%2C+SEC046%2C+SEC055%2C+VIEW001-VIEW004%0A-+%5B+%5D+Batch+4%2C+roles%2C+grants%2C+partitions+and+platform+schemas%3A+SEC016%2C+SEC023%2C+SEC029%2C+SEC041%2C+SEC043%2C+SEC044%2C+SEC045%2C+SEC047%2C+SEC048%2C+SEC050-SEC054%0A%0AHYG001+needs+a+policy+on+a+missing+column%2C+which+a+live+database+refuses%2C+so+the+current+harness+cannot+hold+a+case+for+it.)
- [ ] [Open the PR upstream](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:test/corpus-batch-1?expand=1&title=test%28corpus%29%3A+label+cases+for+eleven+rules+on+policies+that+admit+too+much&body=Part+of+%23ISSUE+%28batch+1%29%0A%0AAdds+23+precision-corpus+cases+for+eleven+rules+that+had+none%3A+SEC008%2C+SEC010%2C+SEC011%2C+SEC018%2C+SEC020%2C+SEC026%2C+SEC028%2C+SEC031%2C+SEC033%2C+SEC039+and+SEC040.+Each+rule+gets+one+positive+and+at+least+one+near-miss+that+must+stay+silent.%0A%0ANo+rule+changes.+pgrls+labels+all+23+correctly%3A+no+false+positive%2C+no+false+negative.%0A%0A%2A%2ADetails%2A%2A%0A%0A-+New+base+%60_soft_delete_floor%60%3A+its+restrictive+floor+is+about+%60deleted_at%60%2C+not+the+tenant.+The+existing+base%27s+tenant+floor+would+block+the+leak+that+a+positive+case+is+about.%0A-+Each+note+says+what+a+caller+of+tenant+A+gets+on+Postgres.+I+ran+the+reads+and+writes+for+every+case+on+PostgreSQL+15%2C+16%2C+17+and+18%3B+all+four+agree+with+the+notes.%0A-+%60expect%60+includes+the+documented+companions%3A+SEC005+fires+on+a+constant+clause%2C+and+SEC038+does+not+look+at+%60TO%60.%0A-+The+harness+creates+the+%60anon%60+role%2C+for+SEC039.%0A-+%60docs%2FPRECISION.md%60+and+%60corpus%2Fresults.json%60+are+regenerated%3A+46+cases%2C+33+true+positives.%0A%0A%2A%2ATests%2A%2A%0A%0A-+%60corpus%2F%60+passes+on+PostgreSQL+16%2C+17+and+18%2C+and+on+pglast+7.20.+On+15+the+lint+cases+pass%3B+the+verdict+corpus+fails+there+with+or+without+this+change%2C+because+it+uses+%60GRANT+...+WITH+INHERIT%60%2C+which+needs+16.%0A-+%60tests%2F%60%3A+5%2C006+passed+on+PostgreSQL+16.+%60ruff%60+and+%60mypy%60+pass.%0A-+Not+run+locally%3A+12+tests+that+need+Docker%2C+and+in+the+other+files+the+tests+that+skip+without+it.) (replace `#ISSUE`)
- [ ] Batches 2-4

## Issue text

The precision corpus (`corpus/cases.py`) backs the published false-positive numbers, but 56 of the 68 rules have no positive case in it. Two of those (HYG004, PERF005) need runtime data and are out of scope by design, so 54 are left. A regression in any of them does not show in the corpus gate.

**Plan:** small batches grouped by theme, each a separate PR. Every rule gets one positive and at least one near-miss that must stay silent. Labels are checked against what Postgres does, not against what pgrls prints. A real false positive found on the way gets its own issue.

- [ ] Batch 1, policies that admit too much: SEC008, SEC010, SEC011, SEC018, SEC020, SEC026, SEC028, SEC031, SEC033, SEC039, SEC040
- [ ] Batch 2, other policy and table shapes: SEC007, SEC009, SEC012, SEC019, SEC021, SEC022, SEC024, SEC025, SEC027, SEC030, SEC034, SEC035, SEC036, SEC037, PERF002, PERF004, HYG003
- [ ] Batch 3, functions, triggers and views: SEC013, SEC014, SEC015, SEC017, SEC042, SEC046, SEC055, VIEW001-VIEW004
- [ ] Batch 4, roles, grants, partitions and platform schemas: SEC016, SEC023, SEC029, SEC041, SEC043, SEC044, SEC045, SEC047, SEC048, SEC050-SEC054

HYG001 needs a policy on a missing column, which a live database refuses, so the current harness cannot hold a case for it.

## PR text

Part of #ISSUE (batch 1)

Adds 23 precision-corpus cases for eleven rules that had none: SEC008, SEC010, SEC011, SEC018, SEC020, SEC026, SEC028, SEC031, SEC033, SEC039 and SEC040. Each rule gets one positive and at least one near-miss that must stay silent.

No rule changes. pgrls labels all 23 correctly: no false positive, no false negative.

**Details**

- New base `_soft_delete_floor`: its restrictive floor is about `deleted_at`, not the tenant. The existing base's tenant floor would block the leak that a positive case is about.
- Each note says what a caller of tenant A gets on Postgres. I ran the reads and writes for every case on PostgreSQL 15, 16, 17 and 18; all four agree with the notes.
- `expect` includes the documented companions: SEC005 fires on a constant clause, and SEC038 does not look at `TO`.
- The harness creates the `anon` role, for SEC039.
- `docs/PRECISION.md` and `corpus/results.json` are regenerated: 46 cases, 33 true positives.

**Tests**

- `corpus/` passes on PostgreSQL 16, 17 and 18, and on pglast 7.20. On 15 the lint cases pass; the verdict corpus fails there with or without this change, because it uses `GRANT ... WITH INHERIT`, which needs 16.
- `tests/`: 5,006 passed on PostgreSQL 16. `ruff` and `mypy` pass.
- Not run locally: 12 tests that need Docker, and in the other files the tests that skip without it.
