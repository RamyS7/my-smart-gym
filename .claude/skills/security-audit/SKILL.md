---
name: security-audit
description: Review staged or recent changes for RBAC, IDOR, input-validation, and secrets issues before merge.
---

# Security Audit

## Scope
Review the diff, choosing the first that is non-empty:
1. `git diff --cached` (staged)
2. `git diff main...HEAD` (branch)
3. `git diff HEAD~1` (last commit)

Read surrounding code where needed to judge a hunk; do not review untouched files except to resolve helpers (`requireRole`, `env`, limiter).

## Checklist
Check every changed Server Action, Route Handler, query, and client component against:

- **AuthZ**: every Server Action / Route Handler calls `requireRole(...)` or an equivalent session check before doing work. Flag any mutation lacking one.
- **IDOR**: every query using a route/body `id` is additionally filtered by the caller's `userId` / `gymId` / membership. Flag bare `where(eq(table.id, params.id))`.
- **Input validation**: every external input (params, searchParams, body, `formData`, headers, cookies) is parsed by a Zod schema before use. Flag direct destructuring of `req.json()` / `formData`.
- **Secrets & env**: no literals that look like keys/tokens/passwords/connection strings; all `process.env.*` access goes through the validated `env` module.
- **SQL/injection**: no string-interpolated SQL; Drizzle query builder or parameterized `sql` template only.
- **Rate limiting**: auth, signup, password reset, and write-heavy endpoints hit the Redis limiter.
- **Logging**: no PII, no tokens, no full request bodies in logs.
- **Client/server boundary**: no role checks that exist ONLY in client components.

## Output format
Group findings by severity. Omit empty groups.

```
### BLOCKER
- `path/to/file.ts:42` — <problem>. Fix: <concrete change>.

### HIGH
- ...

### MEDIUM
- ...

### NIT
- ...
```

Severity guide:
- **BLOCKER**: exploitable now (missing authZ, IDOR, secret committed, SQL injection).
- **HIGH**: missing validation or rate limit on an exposed path; client-only role check.
- **MEDIUM**: defense-in-depth gaps, risky logging, direct `process.env` access.
- **NIT**: style or hardening suggestions.

End with exactly one line:
`SAFE TO MERGE` (no BLOCKER/HIGH) or `CHANGES REQUIRED`.
