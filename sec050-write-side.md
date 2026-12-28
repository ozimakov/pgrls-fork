# SEC050: bucket checked in `USING` but not in `WITH CHECK`

**Status (2026-12-28):** done on [`feat/sec050-write-side`](https://github.com/ozimakov/pgrls-fork/tree/feat/sec050-write-side). Issue and PR not opened upstream yet.

- [x] Reproduce on Postgres; no duplicate upstream
- [x] Rule, tests, docs, changelog
- [x] PostgreSQL 15-18; full suite, corpus, demo, ruff, mypy
- [ ] [Open the issue upstream](https://github.com/pgrls/pgrls/issues/new?title=SEC050+misses+a+bucket+checked+in+USING+but+not+in+WITH+CHECK&body=SEC050+checks+one+clause+of+a+%60storage.objects%60+policy%3A+%60USING%60%2C+or+%60WITH+CHECK%60+for+%60INSERT%60.+It+misses+a+policy+that+names+the+bucket+in+%60USING%60+but+not+in+an+explicit+%60WITH+CHECK%60%2C+which+replaces+%60USING%60+for+the+new+row.+The+rule%27s+docs+list+this+as+a+known+gap.%0A%0A%60%60%60sql%0ACREATE+POLICY+user_files+ON+storage.objects+FOR+ALL+TO+authenticated%0A++++USING+%28bucket_id+%3D+%27avatars%27+AND+owner_id+%3D+auth.uid%28%29%3A%3Atext%29%0A++++WITH+CHECK+%28owner_id+%3D+auth.uid%28%29%3A%3Atext%29%3B%0A%60%60%60%0A%0AMeasured+on+PostgreSQL+15-18+%28main%2C+a3ab65a%3A+no+SEC050+finding+in+any+case%29%3A%0A%0A%7C+Policy+%7C+Write+%7C+Result+%7C%0A%7C---%7C---%7C---%7C%0A%7C+%60FOR+ALL%60+%7C+%60INSERT%60+into+another+bucket+%7C+goes+through+%7C%0A%7C+%60FOR+ALL%60+%2F+%60FOR+UPDATE%60%2C+another+read+policy+covers+the+target+bucket+%7C+%60UPDATE+...+SET+bucket_id+%3D+%27docs%27+WHERE+id+%3D+1%60+%7C+goes+through+%7C%0A%7C+%60FOR+UPDATE%60%2C+reads+limited+to+the+same+bucket+%7C+the+same+%60UPDATE%60+%7C+refused%3A+Postgres+checks+the+new+row+against+the+read+policies+%7C%0A%0A%2A%2APlan%2A%2A%0A%0A1.+Report+the+first+two+cases%2C+and+say+in+the+message+which+write+gets+through+and+to+which+bucket.%0A2.+Stay+silent+on+the+third%2C+as+SEC040+does%3A+only+an+%60UPDATE%60+that+reads+no+column+gets+through.+Also+stay+silent+when+the+buckets+a+policy+names+are+not+known.%0A3.+Count+a+restrictive+policy+only+if+it+covers+the+command+and+the+role%2C+and+names+the+bucket+in+the+clause+that+checks+the+new+row.%0A4.+Test+each+case+against+what+Postgres+does.%0A%0AOut+of+scope%2C+both+existing+behaviour+of+the+current+check%3A+a+restrictive+%60FOR+SELECT%60+bucket+policy+also+silences+it+for+%60INSERT%60+policies%2C+and+a+%60USING%60+that+checks+the+bucket+only+inside+a+sub-select+is+reported.)
- [ ] [Open the PR upstream](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:feat/sec050-write-side?expand=1&title=fix%28rules%29%3A+SEC050+finds+a+bucket+checked+in+USING+but+not+in+WITH+CHECK&body=Fixes+%23ISSUE%0A%0ASEC050+now+reports+a+%60storage.objects%60+policy+that+names+the+bucket+in+%60USING%60+but+not+in+an+explicit+%60WITH+CHECK%60%3A%0A%0A%60%60%60%0AWARNING++SEC050++storage.objects.user_files%0A++Policy+%27user_files%27+on+storage.objects+%28ALL%29+names+the+bucket+in+USING+but+not+in+WITH+CHECK%2C+which+replaces+USING+for+the+new+row%2C+so+a+caller+can+INSERT+an+object+into+any+bucket.+...%0A%60%60%60%0A%0A%2A%2AWhen+it+fires%2A%2A%0A%0A-+%60FOR+ALL%60%3A+an+%60INSERT%60+can+target+any+bucket.%0A-+%60FOR+ALL%60+%2F+%60FOR+UPDATE%60%3A+another+read+policy+for+the+same+role+covers+a+different+bucket%2C+or+names+none%2C+so+an+%60UPDATE%60+can+move+an+object+there.%0A%0A%2A%2AWhen+it+stays+silent%2A%2A%0A%0A-+Reads+are+limited+to+the+same+bucket%3A+Postgres+refuses+the+%60UPDATE%60.%0A-+A+restrictive+policy+checks+the+bucket+of+the+new+row+for+that+command+and+role.%0A-+The+buckets+a+policy+names+are+not+known%2C+or+%60WITH+CHECK%60+uses+%60bucket_id%60+in+any+way%2C+sub-selects+included.%0A-+%60WITH+CHECK+%28true%29%60%3A+left+to+SEC020.%0A%0AThe+existing+findings+do+not+change.+A+policy+still+gets+at+most+one+SEC050+finding.%0A%0A%2A%2ATests%2A%2A%0A%0A-+25+new+test+cases.+21+of+them+run+the+%60INSERT%60+and+the+%60UPDATE%60+on+Postgres+and+compare+the+result+with+the+rule.+They+pass+on+PostgreSQL+15%2C+16%2C+17+and+18%2C+and+on+pglast+7.20.%0A-+One+old+test%2C+which+pinned+the+gap+for+%60FOR+ALL%60%2C+is+replaced+by+its+opposite.%0A-+2%2C153+random+policies+on+the+four+versions%2C+compared+with+the+writes+Postgres+allows%3A+2%2C095+agree%2C+53+are+missed+and+5+over-reported.+Those+looked+at+are+mostly+restrictive+policies+that+name+a+different+bucket.%0A-+%60tests%2F%60%3A+5%2C030+passed+on+PostgreSQL+16.+%60corpus%2F%60%2C+%60demo%2F%60%2C+%60ruff%60+and+%60mypy%60+pass.%0A-+Not+run+locally%3A+12+tests+that+need+Docker%2C+and+in+the+other+files+the+tests+that+skip+without+it.) (replace `#ISSUE`)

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

Fixes #ISSUE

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

The existing findings do not change. A policy still gets at most one SEC050 finding.

**Tests**

- 25 new test cases. 21 of them run the `INSERT` and the `UPDATE` on Postgres and compare the result with the rule. They pass on PostgreSQL 15, 16, 17 and 18, and on pglast 7.20.
- One old test, which pinned the gap for `FOR ALL`, is replaced by its opposite.
- 2,153 random policies on the four versions, compared with the writes Postgres allows: 2,095 agree, 53 are missed and 5 over-reported. Those looked at are mostly restrictive policies that name a different bucket.
- `tests/`: 5,030 passed on PostgreSQL 16. `corpus/`, `demo/`, `ruff` and `mypy` pass.
- Not run locally: 12 tests that need Docker, and in the other files the tests that skip without it.
