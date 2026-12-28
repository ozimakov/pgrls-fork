# SEC018 and SEC037 miss a function wrapped in a SELECT

**Status (2026-12-28):** fixed on [`fix/wrapped-role-functions`](https://github.com/ozimakov/pgrls-fork/tree/fix/wrapped-role-functions). PR not opened upstream yet.

- [x] Issue [#324](https://github.com/pgrls/pgrls/issues/324)
- [x] Fix, tests, docs
- [ ] [Open the PR upstream](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:fix/wrapped-role-functions?expand=1&title=fix%28rules%29%3A+SEC018+and+SEC037+see+a+function+wrapped+in+a+SELECT&body=Fixes+%23324%0A%0ASEC018+and+SEC037+now+report+a+policy+whether+the+function+is+bare+or+wrapped+in+a+%60SELECT%60%3A%0A%0A%7C+Policy+%7C+Before+%7C+Now+%7C%0A%7C---%7C---%7C---%7C%0A%7C+%60owner_role+%3D+%28SELECT+current_user%29%60+%7C+nothing+%7C+SEC018+%7C%0A%7C+%60%28SELECT+auth.role%28%29%29+%3D+%27admin%27%60+%7C+nothing+%7C+SEC037+%7C%0A%0AThe+wrapped+form+behaves+the+same+on+Postgres%2C+and+PERF001+asks+for+it.+Before%2C+%60pgrls+fix%60+for+PERF001+made+the+SEC037+finding+disappear+while+the+policy+stayed+broken.%0A%0A%2A%2AHow%2A%2A%0A%0AThe+SEC019+fixer+already+looked+through+casts+and+a+%60%28SELECT+...%29%60+without+a+%60FROM%60.+That+helper+moves+to+%60ast_utils%60+unchanged%2C+and+the+two+rules+use+it.%0A%0AStill+silent%2C+with+tests%3A+a+sub-select+that+reads+a+table%2C+%60%28SELECT+lower%28current_user%29%29%60%2C+%60%28SELECT+auth.role%28%29%29+%3C%3E+%27admin%27%60%2C+and+known+role+names.%0A%0A%2A%2AWhat+users+will+see%2A%2A%0A%0AProjects+with+the+wrapped+form+can+get+new+warnings.+Two+demo+policies+do+%28%60%28SELECT+auth.role%28%29%29+%3D+%27admin%27%60%2C+cases+26+and+40%29%3B+%60demo%2FREADME.md%60+is+updated.%0A%0A%2A%2ATests%2A%2A%0A%0A-+23+new+test+cases.+12+fail+without+the+change%2C+including+one+that+applies+the+PERF001+fix+and+checks+that+SEC037+still+fires.+The+other+11+pin+what+must+stay+silent.%0A-+Wrapped+and+bare+policies+give+the+expected+findings+when+read+from+PostgreSQL+15%2C+16%2C+17+and+18.%0A-+%60tests%2F%60%3A+5%2C029+passed+on+one+PostgreSQL+16+server.+%60demo%2F%60+%28119%29%2C+%60corpus%2F%60+%2855%29%2C+%60ruff%60+and+%60mypy%60+pass.+The+two+rules%27+tests+also+pass+on+pglast+7.20.%0A-+Not+run+locally%3A+12+tests+that+need+Docker%2C+and+the+tests+that+skip+without+it.%0A%0AThe+corpus+cases+from+the+issue%27s+plan+are+not+in+this+PR%3A+they+change+the+same+files+as+%23322+and+%23323%2C+so+they+follow+once+those+merge.)
- [ ] Corpus cases, once #322 and #323 merge

## PR text

Fixes #324

SEC018 and SEC037 now report a policy whether the function is bare or wrapped in a `SELECT`:

| Policy | Before | Now |
|---|---|---|
| `owner_role = (SELECT current_user)` | nothing | SEC018 |
| `(SELECT auth.role()) = 'admin'` | nothing | SEC037 |

The wrapped form behaves the same on Postgres, and PERF001 asks for it. Before, `pgrls fix` for PERF001 made the SEC037 finding disappear while the policy stayed broken.

**How**

The SEC019 fixer already looked through casts and a `(SELECT ...)` without a `FROM`. That helper moves to `ast_utils` unchanged, and the two rules use it.

Still silent, with tests: a sub-select that reads a table, `(SELECT lower(current_user))`, `(SELECT auth.role()) <> 'admin'`, and known role names.

**What users will see**

Projects with the wrapped form can get new warnings. Two demo policies do (`(SELECT auth.role()) = 'admin'`, cases 26 and 40); `demo/README.md` is updated.

**Tests**

- 23 new test cases. 12 fail without the change, including one that applies the PERF001 fix and checks that SEC037 still fires. The other 11 pin what must stay silent.
- Wrapped and bare policies give the expected findings when read from PostgreSQL 15, 16, 17 and 18.
- `tests/`: 5,029 passed on one PostgreSQL 16 server. `demo/` (119), `corpus/` (55), `ruff` and `mypy` pass. The two rules' tests also pass on pglast 7.20.
- Not run locally: 12 tests that need Docker, and the tests that skip without it.

The corpus cases from the issue's plan are not in this PR: they change the same files as #322 and #323, so they follow once those merge.
