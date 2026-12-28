# `--probe` and `--emit-repro` for `verify --mode anon-write`

**Status (2026-12-28):** [PR #318](https://github.com/pgrls/pgrls/pull/318) is open for [issue #317](https://github.com/pgrls/pgrls/issues/317). CI 7/7 green, no review yet. Text edits to post: [text-edits.md](text-edits.md).

- [x] Reproduce; no duplicate upstream
- [x] Proof records the path; probe; reproductions; tests; docs; changelog
- [x] Live on PostgreSQL 15-18; full suite, corpus, demo, ruff, mypy
- [x] Issue [#317](https://github.com/pgrls/pgrls/issues/317)
- [x] PR [#318](https://github.com/pgrls/pgrls/pull/318)
- [ ] Review and merge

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

**Bug found on the way (main, a3ab65a), all modes:** for a policy such as `body <> ''` the row the proof names is a NUL character, which Postgres text cannot store. The probe abstains (`unterminated quoted string`) and the generated script fails. Fixed together, since both flags need it.

Out of scope: a restrictive policy `TO anon` is left out of the proof when the leaking policy is `TO` a group `anon` inherits, so the verdict is a `LEAK` that Postgres refuses. The probe abstains there and names the policy.

## PR text

Fixes #317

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
