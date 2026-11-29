# API development

## Prerequisites

Node.js 22, npm, and a PostgreSQL database (a Neon project, or local Postgres).

## Setup

```bash
git clone https://github.com/bornpheakkny/mbm.api.v1.git
cd mbm.api.v1
npm install            # also runs prisma generate
cp .env.example .env   # then fill in the values below
npm run db:deploy      # apply migrations
npm run db:seed        # optional: demo user demo@mbm.app / demo12345
npm start              # http://localhost:4000 (watch mode)
```

Minimum `.env` for local work: `DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET` (16+ chars), `CORS_ORIGIN=http://localhost:5173`, `ADMIN_EMAIL` + `ADMIN_PASSWORD` (root admin created on start). The full list is in [Deployment](08-deployment.md).

Without email/SMS keys, development prints every email and SMS (with its code) to the terminal, so sign-up and recovery can be tested offline. **With `BREVO_API_KEY` set, real emails are sent** – run `BREVO_API_KEY="" npm start` to test with fake addresses without bouncing mail.

## Scripts

| Script | Does |
|---|---|
| `npm start` / `npm run dev` | Watch mode with `tsx` |
| `npm run build` | `prisma generate` + compile to `dist/` |
| `npm run start:prod` | `prisma migrate deploy` then `node dist/server.js` (used by Render) |
| `npm run typecheck`, `npm run lint`, `npm run lint:fix` | Checks |
| `npm run db:migrate` | Create + apply a migration (`prisma migrate dev`) |
| `npm run db:deploy` | Apply pending migrations |
| `npm run db:studio` | Browse data in Prisma Studio |
| `npm run db:seed` | Recreate the demo user |

## Code layout

| Path | Contains |
|---|---|
| `src/server.ts` | Start-up: admin bootstrap, cleanup schedule, listen |
| `src/app.ts` | Express app: helmet, CORS, JSON, logging, `/api/health`, `/api/config`, routers, error handler |
| `src/config/env.ts` | Zod-validated environment |
| `src/routes/` | `auth`, `mfa`, `categories`, `budgets`, `transactions`, `summary`, `admin` |
| `src/services/` | `email`, `sms`, `contactCodes`, `pendingSignups`, `authTokens`, `unverifiedAccounts`, `bootstrapAdmin`, `defaultCategories` |
| `src/lib/` | Prisma client, crypto (hashing, AES-GCM), TOTP, contacts (username/phone rules), preferences, HTTP errors |
| `src/middleware/` | `requireAuth` / `requireAdmin`, rate limits, error handler |
| `prisma/` | Schema, migrations, seed |

## Conventions

- Validate every input with Zod at the top of the route; throw `badRequest` / `conflict` / `forbidden` / `notFound` from `src/lib/http`.
- Every budget-data query filters by `uid(req)`.
- Store only hashes of tokens and codes; never log secrets.
- Migrations must stay additive while dev and production share the database.
- Work on `dev`; merge to `main` to deploy.
