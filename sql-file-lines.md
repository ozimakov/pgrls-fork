# File and line numbers for `lint --sql-file` (github, SARIF)

**Status (2026-12-28):** done on [`feat/sql-file-source-lines`](https://github.com/ozimakov/pgrls-fork/tree/feat/sql-file-source-lines). Issue and PR not opened upstream yet.

- [x] Reproduce; no duplicate upstream
- [x] Shared span lookup, file mapping, both formats, tests, docs, changelog
- [x] Full suite, corpus, demo, ruff, mypy, SARIF validator
- [ ] [Open the issue upstream](https://github.com/pgrls/pgrls/issues/new?title=lint+--sql-file%3A+put+the+file+and+line+in+github+and+SARIF+output&body=%60pgrls+lint+--sql-file%60+reads+source+text%2C+but+its+%60github%60+and+%60sarif%60+reports+carry+no+file+or+line.+Findings+land+in+the+run+summary+instead+of+on+the+PR+diff.+AGENTS.md+lists+this+as+a+follow-on.%0A%0AMeasured+on+main+%28a3ab65a%29%3A%0A%0A%60%60%60%0A%24+pgrls+lint+--sql-file+db%2F001.sql+--format+github%0A%3A%3Aerror+title%3DSEC002+public.docs%3A%3ATable+public.docs+has+...%0A%60%60%60%0A%0AFor+SARIF%2C+Microsoft%27s+validator+%28%60%40microsoft%2Fsarif-multitool-linux%60+5.10.0%2C+%60--rule-kind+%27Sarif%3BGhas%27%60%29+reports+GH1016+on+every+result%3A+%60physicalLocation%60+%22is+required+by+the+GitHub+Advanced+Security+service%22.%0A%0A%2A%2APlan%2A%2A%0A%0A1.+Move+the+span+lookup+of+%60pgrls+lsp%60+%28%23227%29+to+a+module+with+no+LSP+dependency+and+use+it+in+both+places.%0A2.+Follow+drops%2C+re-creates%2C+renames+and+%60ALTER+POLICY%60.+The+lookup+takes+the+first+%60CREATE%60%2C+which+names+the+wrong+file+when+several+migrations+are+linted+together.%0A3.+Map+each+finding+to+its+own+%60--sql-file%60+input%2C+with+paths+relative+to+the+checkout.%0A4.+Emit+%60file%3D%60+%2F+%60line%3D%60+%2F+%60endLine%3D%60%2C+and+a+SARIF+%60physicalLocation%60.%0A%0AUnchanged%3A+live+database%2C+%60--migrations%60%2C+%60--snapshot%60%2C+SQL+on+stdin%2C+and+every+other+format.%0A%0AOut+of+scope%3A+lines+for+%60--migrations%60+and+%60--format+gitlab%60.+The+validator+also+asks+for+%60help%60+and+%60fullDescription%60+on+each+SARIF+rule+%28GH2012%29%2C+with+or+without+this+change.)
- [ ] [Open the PR upstream](https://github.com/pgrls/pgrls/compare/main...ozimakov:pgrls-fork:feat/sql-file-source-lines?expand=1&title=feat%28lint%29%3A+name+the+file+and+lines+in+github+%2F+sarif+output+for+--sql-file&body=Fixes+%23ISSUE%0A%0A%60pgrls+lint+--sql-file%60+findings+now+carry+the+file+and+lines+of+the+statement+that+defines+the+object%2C+in+%60--format+github%60+and+%60--format+sarif%60%3A%0A%0A%60%60%60%0A%3A%3Aerror+file%3Ddb%2F002.sql%2Cline%3D2%2CendLine%3D3%2Ctitle%3DSEC003+public.docs.p%3A%3A...%0A%60%60%60%0A%0A%2A%2AApproach%2A%2A%0A%0A-+The+language+server%27s+span+lookup+moves+to+%60pgrls.source_spans%60%2C+which+needs+no+LSP+package.+Both+use+it.%0A-+It+replays+statements+in+order%2C+so+a+finding+points+at+the+last+%60CREATE%60%2C+or+at+the+%60ALTER+POLICY%60+that+last+wrote+the+predicate%2C+and+follows+renames.%0A-+Paths+are+relative+to+%60GITHUB_WORKSPACE%60%2C+else+the+current+directory%2C+else+absolute.%0A-+%60Violation.source%60+is+excluded+from+equality%2C+so+baselines+do+not+change+when+a+statement+moves.%0A%0A%2A%2ABehaviour+changes%2A%2A%0A%0A-+%60pgrls+lsp%60+gets+the+same+lookup%2C+so+its+ranges+move+in+those+cases+%28drop+and+re-create%2C+rename%2C+%60ALTER+POLICY%60%2C+a+policy+named+like+a+granted+column%29.%0A-+Reports+for+stdin+and+every+other+source+are+unchanged%2C+as+are+the+other+formats.%0A%0A%2A%2ATests%2A%2A%0A%0A-+37+new+tests.+Every+offline+finding+in+the+SQL+of+this+repo%27s+fixtures+and+tests+%281%2C828%29+resolves+to+a+statement.%0A-+Microsoft%27s+SARIF+validator+with+GitHub%27s+rules%3A+GH1016+%28missing+%60physicalLocation%60%29+is+gone+for+%60--sql-file%60.+GH2012+%28rule+%60help%60+%2F+%60fullDescription%60%29+remains%2C+as+before.%0A-+%60tests%2F%60%3A+5%2C043+passed+on+PostgreSQL+16.+%60corpus%2F%60%2C+%60demo%2F%60%2C+%60ruff%60+and+%60mypy%60+pass.+The+offline%2C+LSP+and+new+tests+also+pass+on+pglast+7.20.%0A-+Not+run+locally%3A+12+tests+that+need+Docker%2C+plus+the+tests+that+skip+without+it%2C+and+PostgreSQL+15%2C+17+and+18.+Not+checked%3A+how+GitHub+displays+the+annotations+on+a+real+PR.) (replace `#ISSUE`)

## Issue text

`pgrls lint --sql-file` reads source text, but its `github` and `sarif` reports carry no file or line. Findings land in the run summary instead of on the PR diff. AGENTS.md lists this as a follow-on.

Measured on main (a3ab65a):

```
$ pgrls lint --sql-file db/001.sql --format github
::error title=SEC002 public.docs::Table public.docs has ...
```

For SARIF, Microsoft's validator (`@microsoft/sarif-multitool-linux` 5.10.0, `--rule-kind 'Sarif;Ghas'`) reports GH1016 on every result: `physicalLocation` "is required by the GitHub Advanced Security service".

**Plan**

1. Move the span lookup of `pgrls lsp` (#227) to a module with no LSP dependency and use it in both places.
2. Follow drops, re-creates, renames and `ALTER POLICY`. The lookup takes the first `CREATE`, which names the wrong file when several migrations are linted together.
3. Map each finding to its own `--sql-file` input, with paths relative to the checkout.
4. Emit `file=` / `line=` / `endLine=`, and a SARIF `physicalLocation`.

Unchanged: live database, `--migrations`, `--snapshot`, SQL on stdin, and every other format.

Out of scope: lines for `--migrations` and `--format gitlab`. The validator also asks for `help` and `fullDescription` on each SARIF rule (GH2012), with or without this change.

## PR text

Fixes #ISSUE

`pgrls lint --sql-file` findings now carry the file and lines of the statement that defines the object, in `--format github` and `--format sarif`:

```
::error file=db/002.sql,line=2,endLine=3,title=SEC003 public.docs.p::...
```

**Approach**

- The language server's span lookup moves to `pgrls.source_spans`, which needs no LSP package. Both use it.
- It replays statements in order, so a finding points at the last `CREATE`, or at the `ALTER POLICY` that last wrote the predicate, and follows renames.
- Paths are relative to `GITHUB_WORKSPACE`, else the current directory, else absolute.
- `Violation.source` is excluded from equality, so baselines do not change when a statement moves.

**Behaviour changes**

- `pgrls lsp` gets the same lookup, so its ranges move in those cases (drop and re-create, rename, `ALTER POLICY`, a policy named like a granted column).
- Reports for stdin and every other source are unchanged, as are the other formats.

**Tests**

- 37 new tests. Every offline finding in the SQL of this repo's fixtures and tests (1,828) resolves to a statement.
- Microsoft's SARIF validator with GitHub's rules: GH1016 (missing `physicalLocation`) is gone for `--sql-file`. GH2012 (rule `help` / `fullDescription`) remains, as before.
- `tests/`: 5,043 passed on PostgreSQL 16. `corpus/`, `demo/`, `ruff` and `mypy` pass. The offline, LSP and new tests also pass on pglast 7.20.
- Not run locally: 12 tests that need Docker, plus the tests that skip without it, and PostgreSQL 15, 17 and 18. Not checked: how GitHub displays the annotations on a real PR.
