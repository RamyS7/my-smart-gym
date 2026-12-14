---
name: feature-handoff
description: Run at the end of every feature session. Generates a Manual Test checklist from the diff and appends a handoff entry to docs/handoff.md.
---

# Feature Handoff

Follow these steps in order. Do not skip any.

## 1. Scope the change
Run:
```bash
git diff main...HEAD --stat
git log main..HEAD --oneline
```
Use the output to list touched files, migrations (`drizzle/` or `lib/db/migrations/`), and new env vars (diff of `env.ts` / `.env.example`).

## 2. Verify quality gates
Run:
```bash
pnpm lint && pnpm typecheck && pnpm test
```
If any command fails: **STOP**. Report the failing command and its output. Do not write the handoff entry.

## 3. Build the Manual Test checklist
Derive concrete, checkable items from the diff. Cover:
- **Happy path per role**: one item each for `ADMIN`, `TRAINER`, `MEMBER` (or state explicitly that a role has no access).
- **Auth/RBAC negatives**: unauthenticated request rejected; each disallowed role gets 401/403.
- **IDOR probes**: swap resource IDs across users and across gyms (tenants); expect 403/404, never data.
- **Zod rejection**: missing fields, wrong types, out-of-range values, extra fields — expect a validation error, no write.
- **Cache invalidation** (only if `lib/cache/` or Redis is touched): after a write, the next read reflects it; stale keys are cleared.

Omit sections that genuinely don't apply, and say why under Follow-ups.

## 4. Append to `docs/handoff.md`
Create the file (with a `# Handoff Log` heading) if missing. Append — never rewrite earlier entries:

```
## <YYYY-MM-DD> — <feat branch name>
**Summary:** <2-3 lines>
**Files touched:** <list>
**Migrations:** <yes/no — names>
**Env vars added:** <list or none>
**Manual test checklist:**
- [ ] ...
**Follow-ups / known gaps:** <list>
```

## 5. Stop
- Do **not** commit or push.
- Print the current branch name and a suggested PR title (Conventional Commits: `feat(<scope>): <desc>`).
- End the session.
