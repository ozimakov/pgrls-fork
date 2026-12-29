# Edits to the upstream issue and PR texts

**Status (2026-12-29):** all posted (checked 2026-12-29). Found by checking every claim in the open PRs, their issues and the corpus notes.

### [Issue #313](https://github.com/pgrls/pgrls/issues/313)

Replace

```
as a non-admin with one admin row present.
```

with

```
as a non-admin who has `SELECT` on `auth.users`, with one admin row present. (Without it, the query is an error.)
```

### [PR #314](https://github.com/pgrls/pgrls/pull/314)

Replace

```
- The SEC036 title and message no longer say `EXISTS`.
```

with

```
- The SEC036 title and message no longer say `EXISTS`. The message now says that the policy passes for every user who may read `auth.users`; for others the query is an error.
```

### [Issue #315](https://github.com/pgrls/pgrls/issues/315)

Replace

```
Findings land in the run summary instead of on the PR diff.
```

with

```
So GitHub cannot tie a finding to a line.
```

### [Issue #317](https://github.com/pgrls/pgrls/issues/317)

Replace

```
Fixed together, since a contact form has exactly this policy.
```

with

```
Fixed together, since both flags need it.
```

### [PR #320](https://github.com/pgrls/pgrls/pull/320)

Replace

```
- `WITH CHECK (true)`: left to SEC020.
```

with

```
- `WITH CHECK (true)`: left to SEC020.
- A restrictive policy keeps every object of the bucket from the `UPDATE`: that write is not reported.
```

Replace

```
- 25 new test cases. 21 of them run
```

with

```
- 26 new test cases. 22 of them run
```

Replace

```
- 2,153 random policies on the four versions, compared with the writes Postgres allows: 2,095 agree, 53 are missed and 5 over-reported. Those looked at are mostly restrictive policies that name a different bucket.
```

with

```
- 2,209 random policies on PostgreSQL 16, compared with the writes Postgres allows: 2,152 agree, 57 are missed, none is over-reported. Every miss has a restrictive policy on the table.
```

Replace

```
5,030 passed
```

with

```
5,031 passed
```

### [Issue #321](https://github.com/pgrls/pgrls/issues/321)

Replace

```
A regression in any of them does not show in the corpus gate.
```

with

```
If one of them stops firing, the corpus gate does not notice.
```

### [PR #323](https://github.com/pgrls/pgrls/pull/323)

Replace

```
Only the last commit is new.
```

with

```
New here: commit f10997b; the merge commit only brings in #322.
```

### [PR #325](https://github.com/pgrls/pgrls/pull/325)

Replace

```
The wrapped form behaves the same on Postgres, and PERF001 asks for it.
```

with

```
The wrapped form behaves the same on Postgres, and for `auth.role()` it is what PERF001 asks for.
```

### [PR #326](https://github.com/pgrls/pgrls/pull/326)

Replace

```
Only the last commit is new.
```

with

```
New here: commit 5f23a56; the merge commit only brings in the earlier batches.
```
