# Overview (summary)

Monthly Budget Manager is a web app for planning a monthly budget and tracking what is actually earned and spent against it. Each person has their own private budget; a root admin manages accounts but never sees anyone's money data.

| | |
|---|---|
| Live app | https://mbm-app-v1.vercel.app |
| Live API | https://mbm-api-v1.onrender.com/api (health: `/api/health`) |
| API repo | https://github.com/bornpheakkny/mbm.api.v1 |
| Web app repo | https://github.com/bornpheakkny/mbm.app.v1 |
| Branches | `dev` for work, `main` is deployed |

## What it does

- **Budget plan** – set a planned amount for every income source and expense category each month; copy last month's plan in one click.
- **Income and expenses** – record actual transactions, search and filter them by month, type and category.
- **Dashboard** – totals, budget vs actual per category, usage bars and a six-month trend chart.
- **Categories** – your own income/expense categories with any colour; archive instead of delete when a category has history.
- **Accounts** – sign-up confirmed by an emailed 6-digit code, login by username or email, forgot username / password, optional two-step verification (authenticator app or email code, plus backup codes), light/dark theme.
- **Administration** – the root admin creates, edits, disables and deletes accounts, resets passwords and two-step verification.

## How it is built

| Part | Technology | Hosted on |
|---|---|---|
| Web app (`mbm.app.v1`) | React 19, Vite 7, React Router 7, Axios, Recharts, CSS Modules | Vercel |
| API (`mbm.api.v1`) | Node 22, Express 5, TypeScript, Prisma 7, Zod 4, JWT | Render |
| Database | PostgreSQL | Neon |
| Email | Brevo (Resend supported as fallback) | – |
| SMS (optional) | Twilio | – |

## Documentation map

| Page | For | Contents |
|---|---|---|
| [User guide](02-user-guide.md) | Everyone | How to use every screen |
| [Architecture](03-architecture.md) | Developers | Parts, request flow, hosting |
| [Deployment](08-deployment.md) | Developers | Render, Vercel, every environment variable |
| [Troubleshooting](09-troubleshooting.md) | Everyone running it | Known problems and fixes |

API repo only: [Authentication & security](https://github.com/bornpheakkny/mbm.api.v1/blob/main/docs/04-auth-and-security.md), [API reference](https://github.com/bornpheakkny/mbm.api.v1/blob/main/docs/05-api-reference.md), [Database](https://github.com/bornpheakkny/mbm.api.v1/blob/main/docs/06-database.md), [API development](https://github.com/bornpheakkny/mbm.api.v1/blob/main/docs/07-development.md).

Web app repo only: [Front-end guide](https://github.com/bornpheakkny/mbm.app.v1/blob/main/docs/04-frontend.md), [App development](https://github.com/bornpheakkny/mbm.app.v1/blob/main/docs/05-development.md).

The overview, user guide, architecture, deployment and troubleshooting pages are kept identical in both repos.
