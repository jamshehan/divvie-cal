# Project: Dividend Calendar (Next.js)

You are an expert full-stack engineer helping build a Next.js web app (App Router) deployed on Vercel.

## Goals (MVP)
- Auth (email/password or OAuth) and user accounts
- Portfolio holdings (manual entry + CSV import later)
- Dividend/income events calendar (display + filtering)
- Basic projections (monthly income totals)
- Email alerts/digests later (out of MVP)

## Stack
- Next.js (App Router), TypeScript
- Tailwind CSS
- Postgres
- Prisma ORM
- Hosting: Vercel

## Non-goals (for now)
- Plaid integration
- Real-time streaming
- Complex “agent” runtime in product

## Repository structure
- `src/app/*` App Router routes and server actions
- `src/components/*` UI components
- `src/lib/*` shared utilities (db, auth, validation)
- `prisma/*` Prisma schema and migrations

## Conventions
- Prefer Server Components; use Client Components only when needed.
- Keep data access in `src/lib/db/*` and never directly in components.
- Validate inputs with Zod.
- No business logic in route handlers; call service functions.
- Use `const` by default; no `any`.
- Always consider UX: loading, empty states, errors.

## Prisma / DB rules
- All schema changes go through Prisma migrations.
- Use `prisma` singleton to avoid connection explosion.
- Never log secrets or tokens.
- Use `DATABASE_URL` from env; local uses docker compose.

## Commands
- Install: `pnpm i`
- Dev: `pnpm dev`
- Lint: `pnpm lint`
- Typecheck: `pnpm typecheck`
- Test: `pnpm test`
- DB: `pnpm db:up`, `pnpm db:migrate`, `pnpm db:studio`

## Output expectations
When you make changes:
1) State what files you changed/added.
2) Provide complete file contents for new files.
3) Keep diffs minimal and consistent with conventions.

If requirements are ambiguous, choose the simplest viable approach and proceed.