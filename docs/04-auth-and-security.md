# Authentication & security

How accounts are created, verified and protected. Code: `src/routes/auth.ts`, `src/routes/mfa.ts`, `src/services/*`, `src/middleware/*`.

## Sign-up: no account until the code is confirmed

```mermaid
sequenceDiagram
  participant App
  participant API
  participant DB
  participant Mail as Brevo
  App->>API: POST /auth/register {name, username, email, password, currency}
  API->>DB: username / email free? (409 if taken by a verified account)
  API->>Mail: send 6-digit code
  Mail-->>API: accepted (else 503, nothing stored)
  API->>DB: insert PendingSignup (hashed code + token, 30 min)
  API-->>App: 201 {verificationRequired, verifyToken, channel, hint}
  App->>API: POST /auth/verify {verifyToken, code}
  API->>DB: re-check username/email, create User (email verified) + default categories, delete PendingSignup
  API-->>App: 200 {token, user}
```

- The code and token are stored only as SHA-256 hashes; the code expires after **30 minutes** and allows **5 wrong attempts**.
- `POST /auth/verify/resend` sends a new code after a **60 s** cooldown; the old code stays valid until the new one is delivered.
- Two people may start a sign-up with the same username: whoever confirms first gets it; the other gets 409 / "sign up again".
- Expired pending sign-ups are deleted by the cleanup job a day after they expire.
- Older accounts that were created unverified (before this flow) still get a code at their first login (`SIGNUP_VERIFY` auth token); unverified accounts with no entries are deleted after 7 days, and a new sign-up with the same email can replace one at once.

## Login

1. `POST /auth/login {identifier, password}` – identifier = username, email or phone (phone normalised to E.164, default country `DEFAULT_PHONE_COUNTRY`).
2. Wrong credentials → 401 with one generic message. Disabled account → 403.
3. Outcomes: `{token, user}`; or `{mfaRequired, method, mfaToken}` when two-step is on; or `{verificationRequired, …}` for an old unverified account.
4. `POST /auth/login/mfa {mfaToken, code}` accepts an authenticator code, an emailed code or a backup code. `/login/mfa/resend` re-sends the email code.

## Sessions

- JWT signed with `JWT_SECRET`, lifetime `JWT_EXPIRES_IN` (default `7d`), payload `{sub: userId, ver: tokenVersion}`.
- `requireAuth` re-reads the user on **every** request: a disabled account, or a token whose `ver` differs from `user.tokenVersion`, is rejected. Changing or resetting the password increments `tokenVersion`, ending all other sessions.
- `requireAdmin` additionally requires `role = ADMIN`.

## Recovery

| Flow | Endpoint(s) | Behaviour |
|---|---|---|
| Forgot username | `POST /auth/forgot-username {contact}` | Emails (or texts) the username. Same reply whether or not the account exists. |
| Forgot password | `POST /auth/forgot-password {identifier}` → `POST /auth/reset-password {resetToken, code, password}` | Always returns a `resetToken` (a decoy for unknown accounts) and the same message. Code: 6 digits, 30 min, 5 attempts. Reset signs out every session; two-step stays on. |
| Change email | `POST /auth/change-email`, link to `/verify-email?token=…` | The new address is used only after its link is opened (24 h). |

## Two-step verification (MFA)

| Method | Setup | Notes |
|---|---|---|
| Authenticator (TOTP) | `POST /auth/mfa/totp/setup` (QR + key) → `/totp/enable {password, code}` | RFC 6238, 30 s steps, one step of clock drift accepted. Secret stored AES-256-GCM encrypted with `MFA_ENCRYPTION_KEY`. |
| Email code | `/auth/mfa/email/setup` → `/email/enable {password, code}` | A 6-digit code per login, 10 min. |
| Backup codes | Shown once when MFA is enabled; `/auth/mfa/recovery-codes` regenerates | 10 codes like `K7QP-M2XD`, each single-use, stored hashed. |

Enabling, regenerating codes and disabling all require the current password. An admin can reset a user's MFA; only the root admin can reset the root admin's.

## Rate limits (per IP)

| Limiter | Window | Production limit | Used on |
|---|---|---|---|
| `authLimiter` | 15 min | 30 requests | login, verify, MFA, reset-password |
| `emailLimiter` | 60 min | 15 requests | register, resend, forgot-*, email setup |

In development the limits are 10× higher. Separate 60 s cooldowns apply per account to resending codes.

## Other protections

- Passwords: bcrypt (cost 10), minimum 8 characters.
- `helmet` security headers; JSON bodies limited to 1 MB.
- CORS: only origins listed in `CORS_ORIGIN` (comma-separated, `*` wildcard allowed, e.g. `https://mbm-app-v1-*.vercel.app`). Unknown origins are refused without CORS headers and logged once.
- Email/SMS failures return 503 and never leave half-created state. In production a missing email provider is an error, not a silent console print.
- The root admin (`ADMIN_EMAIL`) is created on start if missing and cannot be demoted, disabled, deleted or have its email changed.
