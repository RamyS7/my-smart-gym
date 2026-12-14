# CLAUDE.md — Operating Contract

## Project
Multi-tenant gym management system (members, trainers, admins) on Next.js App Router.

## Branching
- NEVER commit to `main` or `develop`.
- Branch from latest `main`: `git fetch && git checkout -b feat/<scope>-<kebab-desc> origin/main`.
- One feature per branch.
- Never force-push.

## Quality gates (must pass before handoff)
- `pnpm lint`
- `pnpm typecheck`
- `pnpm test`
- If any fail, fix before claiming done. Never report "done" with a red gate.

## Architecture rules
- All mutations go through Server Actions or Route Handlers — never trust client input.
- Every input validated with a Zod schema colocated in `lib/validators/`.
- Drizzle queries only inside `lib/db/` or `server/` — never in `app/` components.
- Redis access via `lib/cache/` wrapper only.

## Security (non-negotiable)
- RBAC enforced server-side via `requireRole(ADMIN|TRAINER|MEMBER)` on every
  protected action/route. UI gating is cosmetic only.
- IDOR prevention: every resource fetch scoped by `ownerId` / `gymId` / membership —
  never trust `params.id` alone.
- No secrets in code; use `env.ts` with Zod-parsed `process.env`.
- Rate-limit auth + write endpoints via Redis.

## Forbidden
- `any`
- `@ts-ignore`
- `eslint-disable` without a justification comment on the same line
- Raw SQL outside migrations
- Client-side role checks as the sole guard

## Session end
- Invoke the `feature-handoff` skill.

## Before any security-sensitive change
- Auth, RBAC, payments, PII: invoke the `security-audit` skill.
