# API reference

Base URL: `https://mbm-api-v1.onrender.com/api` (local: `http://localhost:4000/api`). JSON in and out. Authenticated routes need `Authorization: Bearer <token>`. Errors are `{ "error": "message" }` (validation errors may add `details`).

Auth column: **–** public · **user** signed in · **admin** signed-in admin.

## Service

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/health` | – | `{status, time, mode, email, sms}` – mode is `production`/`development`, email/sms show the active provider |
| GET | `/config` | – | `{sms}` – whether the app should offer phone options |

## Sign-up, login, recovery (`/auth`)

| Method | Path | Auth | Body → result |
|---|---|---|---|
| POST | `/auth/register` | – | `{name, username, email, password, currency?}` → 201 `{verificationRequired, verifyToken, channel, hint}`. 409 taken, 503 code not sent |
| POST | `/auth/verify` | – | `{verifyToken, code}` → `{token, user}` (creates the account) |
| POST | `/auth/verify/resend` | – | `{verifyToken}` → new `{verifyToken, channel, hint}`; 429 within 60 s |
| POST | `/auth/login` | – | `{identifier, password}` → `{token, user}` or `{mfaRequired, method, mfaToken, emailHint}` or `{verificationRequired, …}` |
| POST | `/auth/login/mfa` | – | `{mfaToken, code}` → `{token, user}` (+ `recoveryCodesLeft` when a backup code was used) |
| POST | `/auth/login/mfa/resend` | – | `{mfaToken}` → re-sends the email code |
| POST | `/auth/forgot-username` | – | `{contact}` (email or phone) → generic `{ok, message}` |
| POST | `/auth/forgot-password` | – | `{identifier}` → `{ok, resetToken, message}` (always) |
| POST | `/auth/reset-password` | – | `{resetToken, code, password}` → `{ok}`; signs out all sessions |
| POST | `/auth/verify-email` | – | `{token}` from an emailed link → confirms an email / email change |

## My account (`/auth`, signed in)

| Method | Path | Body → result |
|---|---|---|
| GET | `/auth/me` | → `{user}` |
| PATCH | `/auth/me` | `{name?, username?, currency?, preferences?}` → `{user}` |
| POST | `/auth/change-password` | `{currentPassword, newPassword}` → `{ok, token}` (a fresh session); other sessions end |
| POST | `/auth/resend-verification` | → re-sends the email confirmation link |
| POST | `/auth/change-email` | `{newEmail, password}` → link sent to the new address |
| POST | `/auth/change-email/resend` · DELETE `/auth/change-email` | resend / cancel a pending email change |
| POST | `/auth/phone` | `{phone, password}` → SMS code to the new number (needs Twilio) |
| POST | `/auth/phone/verify` | `{code}` → phone added / changed |
| DELETE | `/auth/phone/pending` · `/auth/phone` | cancel a pending number / remove the phone |

`preferences` = `{barColor: 'category' | 'status', badgeStyle: 'soft' | 'solid' | 'outline'}`.

## Two-step verification (`/auth/mfa`, signed in)

| Method | Path | Body → result |
|---|---|---|
| GET | `/auth/mfa` | → `{method, recoveryCodesLeft, emailVerified}` |
| POST | `/auth/mfa/totp/setup` | → `{secret, otpauthUrl, qrDataUrl}` (nothing enabled yet) |
| POST | `/auth/mfa/totp/enable` | `{password, code}` → `{user, recoveryCodes[10]}` |
| POST | `/auth/mfa/email/setup` | → emails a code, `{ok}` |
| POST | `/auth/mfa/email/enable` | `{password, code}` → `{user, recoveryCodes[10]}` |
| POST | `/auth/mfa/recovery-codes` | `{password}` → new `{recoveryCodes}` |
| POST | `/auth/mfa/disable` | `{password}` → `{user}` |

## Budget data (signed in, always scoped to the caller)

| Method | Path | Body / query → result |
|---|---|---|
| GET | `/categories` | `?type=INCOME\|EXPENSE&includeArchived=true` → categories |
| POST | `/categories` | `{name (≤60), type, color?, sortOrder?}` |
| PATCH | `/categories/:id` | `{name?, color?, sortOrder?, archived?}` |
| DELETE | `/categories/:id` | 409 if it has transactions (archive instead) |
| GET | `/budgets` | `?month=YYYY-MM` → planned amount per category |
| PUT | `/budgets` | `{month, items:[{categoryId, amount ≥ 0}]}` (≤ 200 items) bulk upsert |
| POST | `/budgets/copy` | `{from?, to, overwrite=false}` (from defaults to the previous month) |
| GET | `/transactions` | `?month=&type=&categoryId=&q=&page=1&pageSize=100 (≤500)` |
| POST | `/transactions` | `{categoryId, date YYYY-MM-DD, description (≤200), amount > 0, note? (≤500)}` |
| PUT · DELETE | `/transactions/:id` | update / delete one entry |
| GET | `/summary` | `?month=YYYY-MM` → totals + income/expense tables (budgeted vs actual) |
| GET | `/summary/trend` | `?end=YYYY-MM&months=6` → income vs expenses per month |

## Administration (`/admin`, admin only – accounts, never budget data)

| Method | Path | Body / query → result |
|---|---|---|
| GET | `/admin/users` | `?q=&role=USER\|ADMIN&status=active\|disabled` → `{users}` |
| POST | `/admin/users` | `{name, username, email? or phone?, password, currency?, role?}` → account with default categories; the user confirms their email/phone with a code at first login |
| PATCH | `/admin/users/:id` | `{name?, username?, email?, phone?, currency?, role?, active?}` |
| POST | `/admin/users/:id/reset-password` | `{password}` |
| POST | `/admin/users/:id/reset-mfa` | turns the user's two-step off |
| DELETE | `/admin/users/:id` | deletes the account and all its data |

Root-admin rules: it cannot be demoted, disabled, deleted or have its email changed; only the root admin can reset its own password or MFA; nobody can remove their own admin access.
