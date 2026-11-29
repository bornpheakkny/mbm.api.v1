# Deployment & configuration

Push to `main` deploys both parts: Render builds the API, Vercel builds the app. Work on `dev`, then merge `dev` into `main`.

## API on Render (`mbm.api.v1`)

| Setting | Value |
|---|---|
| Runtime | Node, version 22 (`NODE_VERSION=22`, `engines.node` 22.x) |
| Build command | `npm ci --include=dev && npm run build` |
| Start command | `npm run start:prod` (applies migrations, then starts) |
| Health check path | `/api/health` |
| Branch | `main` (auto-deploy) |

`render.yaml` describes the same service as a Blueprint. The live service was created by hand, so its variables must be set in **Render → mbm-api-v1 → Environment**.

### API environment variables

| Variable | Required | Example / default | Purpose |
|---|---|---|---|
| `NODE_ENV` | **yes, `production`** | defaults to `production` on Render when unset | Production behaviour: strict rate limits, email/SMS failures are errors |
| `DATABASE_URL` | yes | Neon pooled URL (`…-pooler…`) | Runtime database connection |
| `DIRECT_URL` | yes | Neon direct URL | Migrations |
| `JWT_SECRET` | yes | 64+ random hex chars | Signs session tokens (changing it signs everyone out) |
| `JWT_EXPIRES_IN` | no | `7d` | Session lifetime |
| `MFA_ENCRYPTION_KEY` | recommended | random, 16+ chars | Encrypts authenticator secrets; falls back to `JWT_SECRET` if unset. Changing it (or `JWT_SECRET` when it is the fallback) breaks existing authenticator setups |
| `CORS_ORIGIN` | yes | `https://mbm-app-v1.vercel.app,https://mbm-app-v1-*.vercel.app` | Allowed web origins, comma-separated, `*` wildcard |
| `APP_URL` | yes | `https://mbm-app-v1.vercel.app` | Links in emails |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | yes (first start) | – | Root admin, created if missing. Change the password after first login |
| `ADMIN_NAME`, `ADMIN_USERNAME` | no | `Administrator`, `admin` | Root admin display name and username |
| `BREVO_API_KEY` | yes for email | `xkeysib-…` | Brevo transactional email |
| `EMAIL_FROM` | yes | `Budget Manager <sender@gmail.com>` | Must be a sender verified in Brevo |
| `RESEND_API_KEY` | no | – | Fallback provider, only used without Brevo |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` | no | `AC…`, token, `+1…` | SMS. Without them the app hides phone options |
| `DEFAULT_PHONE_COUNTRY` | no | `KH` | Country for phone numbers typed without `+` |
| `PORT` | no | set by Render | Listen port |

Generate secrets with `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`.

### Check it

- `GET /api/health` → `"mode":"production"`, `"email":"brevo"`, `"sms":"twilio"` or `"not configured"`.
- `GET /api/config` → `{"sms": false}` while Twilio is not set.
- Render logs at start: `📧 Email via Brevo, from …` (or a warning if no provider).

## App on Vercel (`mbm.app.v1`)

| Setting | Value |
|---|---|
| Framework | Vite (auto-detected) |
| Build command / output | `npm run build` / `dist` |
| Environment variable | `VITE_API_URL=https://mbm-api-v1.onrender.com/api` (no trailing slash) |
| Branch | `main` |

`vercel.json` rewrites every path to `index.html`, so deep links such as `/budget` work. `VITE_API_URL` is baked in at build time: redeploy after changing it.

## Email (Brevo)

1. Create a Brevo account. In **Senders, domains & dedicated IPs → Senders**, add the sending address (e.g. a Gmail address) and confirm the email Brevo sends.
2. **SMTP & API → API keys**: create a key (transactional email permission is enough) → `BREVO_API_KEY`.
3. `EMAIL_FROM` = `Name <that verified address>`.
4. Delivery can be followed in Brevo → Transactional → Logs. The first emails from a free-mail sender may land in spam.

## SMS (Twilio, optional)

1. Create a Twilio account; copy the Account SID and Auth Token.
2. Get a phone number (Phone Numbers → Buy a number).
3. Messaging → Settings → Geo permissions: enable the destination countries (e.g. Cambodia).
4. Trial accounts can only text numbers listed in Verified Caller IDs; upgrade before real users depend on it.
5. Set `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` on Render. `/api/health` then shows `"sms":"twilio"`.

## Release checklist

1. On `dev`: `npm run lint` and `npm run build` pass in both repos.
2. New migrations are additive (production keeps running during the deploy).
3. Merge `dev` into `main` and push; Render and Vercel deploy automatically.
4. Check `/api/health`, then log in on the live app.
