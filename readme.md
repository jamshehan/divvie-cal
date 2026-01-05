# Income Calendar

Next.js + Postgres MVP for portfolio income calendar.

## Local setup
1) Install deps
- `pnpm i`

2) Start Postgres
- `cp .env.example .env`
- `pnpm db:up`

3) Prisma
- `pnpm db:generate`
- `pnpm db:migrate`

4) Run
- `pnpm dev`

## Deploy (Vercel)
- Set `DATABASE_URL` in Vercel env vars
- Deploy via Git integration
