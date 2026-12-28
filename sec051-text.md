# SEC051: texts that did not match Supabase Realtime

**Status (2026-12-28):** fixed on [`fix/sec051-text`](https://github.com/ozimakov/pgrls-fork/tree/fix/sec051-text). Issue and PR not opened yet.

- [x] Run Realtime's filter on PostgreSQL 16; correct the texts; test; full suite, demo, ruff, mypy
- [ ] [Open the issue](https://github.com/pgrls/pgrls/issues/new?title=SEC051%27s+text+is+wrong+about+grants%2C+updates+and+deletes&body=SEC051+says+that+with+RLS+off+Realtime+sends+each+change+to+every+subscriber%2C+and+that+with+RLS+on+it+checks+each+change.+Both+are+wrong.+The+finding+itself+is+right%3A+with+RLS+off%2C+one+tenant%27s+changes+reach+other+tenants.%0A%0AMeasured+by+running+Realtime%27s+filter%2C+%60realtime.apply_rls%60+from+%5Bsupabase%2Fwalrus%5D%28https%3A%2F%2Fgithub.com%2Fsupabase%2Fwalrus%2Fblob%2F21d9978%2Fsql%2Fwalrus_migration_0016_fix_apply_rls_role_leak.sql%29%2C+on+PostgreSQL+16+with+hand-made+WAL+records+and+one+subscriber+per+tenant+%28Realtime+itself+was+not+run%29%3A%0A%0A%7C+Table+%7C+%60INSERT%60+%2F+%60UPDATE%60+%7C+%60DELETE%60+%7C%0A%7C---%7C---%7C---%7C%0A%7C+RLS+off%2C+role+has+%60SELECT%60+%7C+the+row%2C+to+both+tenants+%7C+the+primary+key%2C+to+both+tenants+%7C%0A%7C+RLS+off%2C+no+%60SELECT%60+%7C+%60Error+401%3A+Unauthorized%60%2C+no+row+%7C+an+event+without+values+%7C%0A%7C+RLS+off%2C+no+primary+key+%7C+%60Error+400%3A+Bad+Request%2C+no+primary+key%60%2C+no+row+%7C+not+measured+%7C%0A%7C+RLS+on%2C+role+has+%60SELECT%60+%7C+the+row%2C+only+to+the+tenant+who+may+read+it+%7C+the+primary+key%2C+to+both+tenants+%7C%0A%0A%2A%2APlan%2A%2A%0A%0A1.+Correct+the+message%2C+the+docstring%2C+%60docs%2FRULES.md%60%2C+%60README.md%60+and+%60AGENTS.md%60%3A+the+subscriber%27s+role+needs+%60SELECT%60%2C+and+a+%60DELETE%60+is+not+checked+against+RLS.%0A2.+Pin+the+corrected+message+in+a+test.%0A%0AThe+rule%27s+behaviour+does+not+change.+It+does+not+look+at+grants%2C+and+the+docs+will+say+so.)
- [ ] [Open the PR](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:fix/sec051-text?expand=1&title=fix%28SEC051%29%3A+describe+what+Supabase+Realtime+checks&body=Fixes+%23ISSUE%0A%0ASEC051%27s+texts+said+that+with+RLS+off+every+subscriber+receives+every+change%2C+and+that+with+RLS+on+Realtime+checks+each+change.+They+now+say+what+its+filter+does%3A%0A%0A-+RLS+off%3A+a+change+reaches+every+subscriber+whose+role+has+%60SELECT%60+on+the+table.%0A-+RLS+on%3A+Realtime+checks+each+%60INSERT%60+and+%60UPDATE%60.+A+%60DELETE%60+is+not+checked+and+still+sends+the+primary+key.%0A%0AChanged%3A+the+message%2C+the+docstring%2C+%60docs%2FRULES.md%60%2C+%60README.md%60%2C+%60AGENTS.md%60+and+two+comments.+What+the+rule+reports+does+not+change.%0A%0A%2A%2AAlso+corrected%2A%2A%0A%0A-+%22bypasses+the+row+filtering+the+REST+API+would+have+enforced%22%3A+with+RLS+off%2C+the+REST+API+does+not+filter+rows+either.%0A-+The+example+table+had+no+primary+key.+Realtime+then+sends+an+error%2C+not+the+row.%0A-+SEC032%2C+not+only+SEC001%2C+can+report+the+same+table%3A+when+it+has+policies+but+RLS+is+off.%0A-+The+docs+now+say+that+the+rule+does+not+look+at+grants.%0A%0A%2A%2ATests%2A%2A%0A%0A-+One+new+test+pins+the+message%3B+it+fails+on+the+old+source.%0A-+The+behaviour+was+measured+by+running+%60realtime.apply_rls%60+from+supabase%2Fwalrus+on+PostgreSQL+16+with+hand-made+WAL+records.+Realtime+itself+was+not+run.%0A-+%60tests%2F%60%3A+5%2C007+passed+on+PostgreSQL+16.+%60demo%2F%60%2C+%60ruff%60+and+%60mypy%60+pass.%0A-+Not+run+locally%3A+12+tests+that+need+Docker%2C+and+the+tests+that+skip+without+it.), with the issue number in place of `ISSUE`
- [ ] CI green, review and merge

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

Fixes #ISSUE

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
