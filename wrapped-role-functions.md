# SEC018 and SEC037 miss a function wrapped in a SELECT

**Status (2026-12-28):** fixed on [`fix/wrapped-role-functions`](https://github.com/ozimakov/pgrls-fork/tree/fix/wrapped-role-functions). [PR #325](https://github.com/pgrls/pgrls/pull/325) is open. Text edits to post: [text-edits.md](text-edits.md).

- [x] Issue [#324](https://github.com/pgrls/pgrls/issues/324)
- [x] Fix, tests, docs
- [x] PR [#325](https://github.com/pgrls/pgrls/pull/325)
- [ ] CI green, review and merge
- [ ] Corpus cases, once #322 and #323 merge

## PR text

Fixes #324

SEC018 and SEC037 now report a policy whether the function is bare or wrapped in a `SELECT`:

| Policy | Before | Now |
|---|---|---|
| `owner_role = (SELECT current_user)` | nothing | SEC018 |
| `(SELECT auth.role()) = 'admin'` | nothing | SEC037 |

The wrapped form behaves the same on Postgres, and for `auth.role()` it is what PERF001 asks for. Before, `pgrls fix` for PERF001 made the SEC037 finding disappear while the policy stayed broken.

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
