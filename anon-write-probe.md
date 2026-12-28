# `--probe` and `--emit-repro` for `verify --mode anon-write`

**Status (2026-12-28):** done on [`feat/anon-write-probe`](https://github.com/ozimakov/pgrls-fork/tree/feat/anon-write-probe). Issue and PR not opened upstream yet.

- [x] Reproduce; no duplicate upstream
- [x] Proof records the path; probe; reproductions; tests; docs; changelog
- [x] Live on PostgreSQL 15-18; full suite, corpus, demo, ruff, mypy
- [ ] [Open the issue upstream](https://github.com/pgrls/pgrls/issues/new?title=verify+--mode+anon-write%3A+support+--probe+and+--emit-repro&body=%60pgrls+verify+--mode+anon-write%60+%28%23307%29+rejects+%60--probe%60+and+%60--emit-repro%60%2C+so+its+verdicts+cannot+be+checked+against+the+live+database+or+reproduced%3A%0A%0A%60%60%60%0A%24+pgrls+verify+--mode+anon-write+--probe%0AError%3A+--probe+is+not+supported+with+--mode+anon-write+yet%3B+the+mode+reports+the+static+verdict+only.%0A%60%60%60%0A%0A%2A%2APlan%2A%2A%0A%0A1.+Record+in+each+leaking+proof+how+the+write+gets+through%3A+role%2C+session%2C+and+the+policy+and+row+for+each+check+%28an+%60UPDATE%60+may+need+two+policies%29.%0A2.+%60--probe%60%3A+run+%60INSERT%60%2C+%60UPDATE%60+and+%60DELETE%60+as+each+anonymous+session%2C+roll+back%2C+one+result+per+command.+Aim+%60UPDATE%60+%2F+%60DELETE%60+at+the+seeded+row+with+%60WHERE+CURRENT+OF%60%3A+it+reads+no+column%2C+so+it+needs+no+%60SELECT%60+policy%2C+and+it+locks+no+real+row.%0A3.+Count+only+an+RLS+refusal+as+a+rejection.+A+constraint%2C+a+trigger+or+a+missing+privilege+is+an+abstain.%0A4.+%60--emit-repro%60%3A+a+script+and+a+test+per+leaking+command.%0A%0A%2A%2ABug+found+on+the+way+%28main%2C+a3ab65a%29%2C+all+modes%3A%2A%2A+for+a+policy+such+as+%60body+%3C%3E+%27%27%60+the+row+the+proof+names+is+a+NUL+character%2C+which+Postgres+text+cannot+store.+The+probe+abstains+%28%60unterminated+quoted+string%60%29+and+the+generated+script+fails.+Fixed+together%2C+since+a+contact+form+has+exactly+this+policy.%0A%0AOut+of+scope%3A+a+restrictive+policy+%60TO+anon%60+is+left+out+of+the+proof+when+the+leaking+policy+is+%60TO%60+a+group+%60anon%60+inherits%2C+so+the+verdict+is+a+%60LEAK%60+that+Postgres+refuses.+The+probe+abstains+there+and+names+the+policy.)
- [ ] [Open the PR upstream](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:feat/anon-write-probe?expand=1&title=feat%28verify%29%3A+--probe+and+--emit-repro+for+--mode+anon-write&body=Fixes+%23ISSUE%0A%0A%60pgrls+verify+--mode+anon-write%60+now+supports+%60--probe%60+and+%60--emit-repro%60.%0A%0A%60%60%60%0ATABLE+++++++++++++++++MODE++++++++STATIC++OBSERVED++++++++RESULT%0Apublic.form+%28INSERT%29++anon-write++LEAK++++write+admitted++LEAK+CONFIRMED%0Apublic.form+%28UPDATE%29++anon-write++PROVEN++write+rejected++AGREE%0A%60%60%60%0A%0A%2A%2AApproach%2A%2A%0A%0A-+A+leaking+proof+carries+the+role%2C+the+session%2C+and+the+policy+and+row+for+each+check.+The+probe+and+the+reproduction+both+read+it.%0A-+The+probe+has+one+result+per+command.+It+acts+as+the+anonymous+roles+themselves%2C+which+hold+the+table+privileges+until+the+rollback%2C+because+the+mode+judges+policies+alone.%0A-+%60UPDATE%60+%2F+%60DELETE%60+use+%60WHERE+CURRENT+OF%60+on+the+seeded+row%3A+no+%60SELECT%60+policy+needed%2C+no+real+row+locked.%0A-+Only+a+refusal+raised+by+the+RLS+check+counts+as+a+rejection.+Constraints%2C+triggers+and+missing+privileges+are+an+abstain.%0A-+%60--emit-repro%60+recreates+every+policy+the+write+takes+and+the+restrictive+ones+that+bind+it.%0A%0A%2A%2AAlso+fixed%2C+in+every+mode%3A%2A%2A+for+%60body+%3C%3E+%27%27%60+the+prover+names+a+NUL+character%2C+which+Postgres+text+cannot+store%2C+so+the+probe+abstained+and+the+script+failed.%0A%0A%2A%2AOutput+changes%3A%2A%2A+JSON+results+of+this+mode+have+a+%60command%60%3B+the+SARIF+rule+is+%60pgrls-probe-anon-write%60.+The+reproductions+of+the+other+modes+are+byte-identical+%28341+compared%29.%0A%0A%2A%2ATests%2A%2A%0A%0A-+25+new+tests.+The+existing+test+that+compares+random+policies+with+Postgres+now+also+runs+the+probe+on+them.%0A-+The+probe%2C+repro+and+verify+tests%2C+live+ones+included%2C+pass+on+PostgreSQL+15%2C+16%2C+17+and+18%2C+and+on+pglast+7.20.%0A-+1%2C080+random+policy+sets+on+the+four+versions%3A+no+proof+contradicted+by+the+probe%2C+and+every+reproduction+ran%2C+except+those+the+script+marks+as+needing+an+edit+or+that+read+another+table.%0A-+%60tests%2F%60%3A+5%2C010+passed+on+PostgreSQL+16.+%60corpus%2F%60%2C+%60demo%2F%60%2C+%60ruff%60+and+%60mypy%60+pass.%0A-+Not+run+locally%3A+12+tests+that+need+Docker%2C+and+in+the+other+files+the+tests+that+skip+without+it.) (replace `#ISSUE`)

`CHANGELOG.md` conflicts with #314 and #316: whichever merges later needs a small rebase.

## Issue text

`pgrls verify --mode anon-write` (#307) rejects `--probe` and `--emit-repro`, so its verdicts cannot be checked against the live database or reproduced:

```
$ pgrls verify --mode anon-write --probe
Error: --probe is not supported with --mode anon-write yet; the mode reports the static verdict only.
```

**Plan**

1. Record in each leaking proof how the write gets through: role, session, and the policy and row for each check (an `UPDATE` may need two policies).
2. `--probe`: run `INSERT`, `UPDATE` and `DELETE` as each anonymous session, roll back, one result per command. Aim `UPDATE` / `DELETE` at the seeded row with `WHERE CURRENT OF`: it reads no column, so it needs no `SELECT` policy, and it locks no real row.
3. Count only an RLS refusal as a rejection. A constraint, a trigger or a missing privilege is an abstain.
4. `--emit-repro`: a script and a test per leaking command.

**Bug found on the way (main, a3ab65a), all modes:** for a policy such as `body <> ''` the row the proof names is a NUL character, which Postgres text cannot store. The probe abstains (`unterminated quoted string`) and the generated script fails. Fixed together, since a contact form has exactly this policy.

Out of scope: a restrictive policy `TO anon` is left out of the proof when the leaking policy is `TO` a group `anon` inherits, so the verdict is a `LEAK` that Postgres refuses. The probe abstains there and names the policy.

## PR text

Fixes #ISSUE

`pgrls verify --mode anon-write` now supports `--probe` and `--emit-repro`.

```
TABLE                 MODE        STATIC  OBSERVED        RESULT
public.form (INSERT)  anon-write  LEAK    write admitted  LEAK CONFIRMED
public.form (UPDATE)  anon-write  PROVEN  write rejected  AGREE
```

**Approach**

- A leaking proof carries the role, the session, and the policy and row for each check. The probe and the reproduction both read it.
- The probe has one result per command. It acts as the anonymous roles themselves, which hold the table privileges until the rollback, because the mode judges policies alone.
- `UPDATE` / `DELETE` use `WHERE CURRENT OF` on the seeded row: no `SELECT` policy needed, no real row locked.
- Only a refusal raised by the RLS check counts as a rejection. Constraints, triggers and missing privileges are an abstain.
- `--emit-repro` recreates every policy the write takes and the restrictive ones that bind it.

**Also fixed, in every mode:** for `body <> ''` the prover names a NUL character, which Postgres text cannot store, so the probe abstained and the script failed.

**Output changes:** JSON results of this mode have a `command`; the SARIF rule is `pgrls-probe-anon-write`. The reproductions of the other modes are byte-identical (341 compared).

**Tests**

- 25 new tests. The existing test that compares random policies with Postgres now also runs the probe on them.
- The probe, repro and verify tests, live ones included, pass on PostgreSQL 15, 16, 17 and 18, and on pglast 7.20.
- 1,080 random policy sets on the four versions: no proof contradicted by the probe, and every reproduction ran, except those the script marks as needing an edit or that read another table.
- `tests/`: 5,010 passed on PostgreSQL 16. `corpus/`, `demo/`, `ruff` and `mypy` pass.
- Not run locally: 12 tests that need Docker, and in the other files the tests that skip without it.
