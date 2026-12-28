# Precision corpus: cases for the rules that have none

**Status (2026-12-28):** [issue #321](https://github.com/pgrls/pgrls/issues/321). Batch 1 is [PR #322](https://github.com/pgrls/pgrls/pull/322): CI 7/7 green, no review yet. Batch 2 is done on [`test/corpus-batch-2`](https://github.com/ozimakov/pgrls-fork/tree/test/corpus-batch-2), stacked on batch 1; its PR is not opened yet.

- [x] Batch 1: 11 rules, 23 cases
- [x] Batch 2: 17 rules, 34 cases
- [ ] [Open the batch 2 PR upstream](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:test/corpus-batch-2?expand=1&title=test%28corpus%29%3A+label+cases+for+seventeen+more+rules+on+policy+and+table+shapes&body=Part+of+%23321+%28batch+2%29.+Stacked+on+%23322%3A+until+that+merges%2C+this+PR+also+shows+its+commit.+Only+the+last+commit+is+new.%0A%0AAdds+34+precision-corpus+cases+for+seventeen+rules+that+had+no+positive+case%3A+SEC007%2C+SEC009%2C+SEC012%2C+SEC019%2C+SEC021%2C+SEC022%2C+SEC024%2C+SEC025%2C+SEC027%2C+SEC030%2C+SEC034%2C+SEC035%2C+SEC036%2C+SEC037%2C+PERF002%2C+PERF004+and+HYG003.+Each+rule+gets+one+positive+and+one+near-miss+that+must+stay+silent.%0A%0ANo+rule+changes%2C+no+false+positives.%0A%0A%2A%2AOne+miss+found%2C+not+fixed+here%2A%2A%0A%0ASEC037+does+not+report+%60%28SELECT+auth.role%28%29%29+%3D+%27%3Cunknown+role%3E%27%60%2C+only+the+form+without+the+%60SELECT%60.+The+corpus+case+uses+the+form+it+does+report%2C+and+its+note+says+so.+SEC018+has+the+same+gap.+Both+go+into+a+separate+issue.%0A%0A%2A%2ADetails%2A%2A%0A%0A-+Each+note+says+what+was+measured%3A+what+a+caller+of+tenant+A+reads+or+writes%2C+or+for+example+the+error%2C+the+duplicate-key+failure+or+the+index+used.+I+ran+every+case+on+PostgreSQL+15%2C+16%2C+17+and+18%3B+all+four+agree+with+the+notes.%0A-+The+harness+gets+two+more+Supabase+stand-ins%3A+%60auth.email%28%29%60+for+SEC034+and+an+empty+%60auth.users%60+for+SEC036.%0A-+%60_soft_delete_floor%60+takes+%60column%3D%60+and+%60floor_for%3D%60.+One+batch+1+case+now+uses+%60column%3D%60+instead+of+a+string+replace.%0A-+%60docs%2FPRECISION.md%60+and+%60corpus%2Fresults.json%60+are+regenerated%3A+80+cases%2C+52+true+positives.%0A%0A%2A%2ATests%2A%2A%0A%0A-+%60corpus%2F%60+passes+on+PostgreSQL+16%2C+17+and+18+%2818+with+pglast+7.20%29.+On+15+the+lint+cases+pass%3B+the+verdict+corpus+fails+there+with+or+without+this+change%2C+because+it+uses+%60GRANT+...+WITH+INHERIT%60%2C+which+needs+16.%0A-+%60tests%2F%60%3A+5%2C006+passed+on+one+PostgreSQL+16+server.+%60ruff%60+and+%60mypy%60+pass.%0A-+Not+run+locally%3A+%60demo%2F%60%2C+12+tests+that+need+Docker%2C+and+the+tests+that+skip+without+it.)
- [ ] [Open the issue for SEC037 / SEC018 upstream](https://github.com/pgrls/pgrls/issues/new?title=SEC037+and+SEC018+miss+the+function+when+it+is+wrapped+in+a+SELECT&body=SEC037+and+SEC018+look+for+the+function+as+a+direct+operand+of+the+comparison.+Written+as+a+scalar+sub-select%2C+which+is+the+form+PERF001+asks+for+with+%60auth.role%28%29%60%2C+the+same+policy+is+not+reported.%0A%0A%7C+Policy+%7C+Reported+%7C%0A%7C---%7C---%7C%0A%7C+%60auth.role%28%29+%3D+%27authenticted%27%60+%7C+SEC037%2C+PERF001+%7C%0A%7C+%60%28SELECT+auth.role%28%29%29+%3D+%27authenticted%27%60+%7C+nothing+%7C%0A%7C+%60owner_role+%3D+current_user%60+%7C+SEC018+%7C%0A%7C+%60owner_role+%3D+%28SELECT+current_user%29%60+%7C+nothing+%7C%0A%0A%2A%2AEffect%2A%2A%0A%0AThe+wrapped+policies+behave+the+same+as+the+bare+ones.+Measured+on+PostgreSQL+16%3A%0A%0A-+%60owner_role+%3D+%28SELECT+current_user%29%60%3A+a+caller+of+tenant+A+reads+tenant+B%27s+row%2C+because+both+tenants+share+the+%60authenticated%60+role.%0A-+%60%28SELECT+auth.role%28%29%29+%3D+%27authenticted%27%60%3A+tenant+A+does+not+read+its+own+row.%0A%0AFor+SEC037%2C+following+the+advice+hides+the+finding%3A+%60pgrls+fix+--rule+PERF001%60+rewrites+the+first+policy+into+the+second%2C+and+the+next+%60lint%60+says+%22no+issues+found%22.%0A%0A%2A%2AReproduce%2A%2A+%280.60.1%29%0A%0A%60%60%60sql%0A--+t.sql%0ACREATE+SCHEMA+auth%3B%0ACREATE+FUNCTION+auth.role%28%29+RETURNS+text+LANGUAGE+sql+STABLE+AS+%24%24+SELECT+%27authenticated%27%3A%3Atext+%24%24%3B%0ACREATE+TABLE+public.reports+%28id+int+PRIMARY+KEY%2C+tenant_id+int+NOT+NULL%29%3B%0AALTER+TABLE+public.reports+ENABLE+ROW+LEVEL+SECURITY%3B%0AALTER+TABLE+public.reports+FORCE+ROW+LEVEL+SECURITY%3B%0ACREATE+POLICY+typo+ON+public.reports+TO+authenticated%0A++++USING+%28tenant_id+%3E+0+AND+%28SELECT+auth.role%28%29%29+%3D+%27authenticted%27%29%3B%0A%60%60%60%0A%0A%60%60%60%0Apgrls+lint+--sql-file+t.sql+--rule+SEC037%0A%60%60%60%0A%0A%2A%2APlan%2A%2A%0A%0A-+%5B+%5D+In+both+rules%2C+look+through+a+sub-select+that+has+no+%60FROM%60+and+returns+a+single+value%2C+as+SEC030+does.%0A-+%5B+%5D+A+sub-select+with+a+%60FROM%60+stays+a+lookup+and+stays+silent.%0A-+%5B+%5D+Tests+for+both+rules%2C+and+a+corpus+case+for+each+wrapped+form.%0A%0AFound+while+adding+corpus+cases+for+%23321.)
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
