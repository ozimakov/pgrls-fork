# File and line numbers for `lint --sql-file` (github, SARIF)

**Status (2026-12-28):** [PR #316](https://github.com/pgrls/pgrls/pull/316) is open for [issue #315](https://github.com/pgrls/pgrls/issues/315). no review yet. [15542e6](https://github.com/ozimakov/pgrls-fork/commit/15542e6) rewords what GitHub does with the lines, which was not checked. Text edits to post: [text-edits.md](text-edits.md).

- [x] Reproduce; no duplicate upstream
- [x] Shared span lookup, file mapping, both formats, tests, docs, changelog
- [x] Full suite, corpus, demo, ruff, mypy, SARIF validator
- [x] Issue [#315](https://github.com/pgrls/pgrls/issues/315)
- [x] PR [#316](https://github.com/pgrls/pgrls/pull/316)
- [ ] Review and merge

## Issue text

`pgrls lint --sql-file` reads source text, but its `github` and `sarif` reports carry no file or line. So GitHub cannot tie a finding to a line. AGENTS.md lists this as a follow-on.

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

Fixes #315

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
