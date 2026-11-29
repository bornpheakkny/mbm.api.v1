# Architecture

Two repositories, one database. The browser only talks to the API; the API alone talks to the database and to the email/SMS providers.

```mermaid
flowchart LR
  B["Browser<br/>React app (Vercel)<br/>mbm-app-v1.vercel.app"] -- "HTTPS JSON<br/>Bearer JWT" --> A["API (Render)<br/>Express 5 + Prisma 7<br/>mbm-api-v1.onrender.com/api"]
  A -- "SQL (pooled)" --> D[("Neon PostgreSQL")]
  A -- "verification / reset / MFA codes" --> E["Brevo email API"]
  A -. "SMS codes (optional)" .-> T["Twilio SMS API"]
```

## Parts

| Part | Responsibility |
|---|---|
| **Web app** (`mbm.app.v1`) | All screens. Keeps the session token in `localStorage` (`mbm_token`), sends it as `Authorization: Bearer …`, reads `GET /api/config` to know which options to show. Static build served by Vercel; every path rewrites to `index.html`. |
| **API** (`mbm.api.v1`) | REST endpoints under `/api`. Validates every body with Zod, checks the session on every request, applies rate limits, hashes passwords (bcrypt) and codes (SHA-256), sends email/SMS, runs a 12-hour cleanup job. |
| **Database** (Neon) | PostgreSQL. Schema and migrations managed by Prisma; the API uses the pooled URL at runtime and the direct URL for migrations. |
| **Brevo** | Sends all email (sign-up codes, reset codes, username reminders, email-change links, MFA codes). Resend is used only if Brevo is not configured. |
| **Twilio** | Optional SMS. Not configured in production, so the app hides phone options. |

## A request, end to end

1. The app calls e.g. `GET /api/summary?month=2026-11` with the bearer token.
2. `helmet`, CORS (only listed origins), JSON parsing and request logging run first.
3. `requireAuth` verifies the JWT, loads the user and rejects disabled accounts or tokens whose `ver` no longer matches the user's `tokenVersion` (changed on password change/reset).
4. The route validates its input with Zod, queries Prisma **scoped to the signed-in user's id**, and returns JSON.
5. Errors become `{ "error": "message" }` with a proper status (400 validation, 401, 403, 404, 409 conflict, 429 rate limit, 503 email/SMS could not be sent).

## Data ownership

Every category, budget and transaction row has a `userId`; every query filters by it, so users can only reach their own data. Admin routes manage accounts only and never return budget data.

## Hosting

| Service | Notes |
|---|---|
| Vercel | Builds `mbm.app.v1` `main` on every push. `VITE_API_URL` points at the API. |
| Render (free plan, `render.yaml`) | Builds `mbm.api.v1` `main`; a free service sleeps when idle, so the first request after a pause can take 30–60 s. Runs migrations on start. |
| Neon | One database, currently shared by local development and production. |
