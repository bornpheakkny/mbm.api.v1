# Database

PostgreSQL on Neon, modelled with Prisma 7 (`prisma/schema.prisma`; generated client in `src/generated/prisma`). Runtime connects through `@prisma/adapter-pg` with `DATABASE_URL` (pooled); migrations use `DIRECT_URL` via `prisma.config.ts`.

```mermaid
erDiagram
  User ||--o{ Category : owns
  User ||--o{ Budget : plans
  User ||--o{ Transaction : records
  User ||--o{ AuthToken : has
  User ||--o{ RecoveryCode : has
  Category ||--o{ Budget : "planned for"
  Category ||--o{ Transaction : "classifies"
  PendingSignup }o..o| User : "becomes (on verify)"
```

## Models

| Model | Purpose | Key fields and rules |
|---|---|---|
| **User** | An account | `username` unique (DB default `user_<random>` for old rows), `email` / `phone` unique and optional, `passwordHash`, `currency` (default USD), `role` USER/ADMIN, `active`, `emailVerifiedAt` / `phoneVerifiedAt`, `pendingEmail` / `pendingPhone`, `preferences` JSON, `tokenVersion` (session invalidation), `mfaMethod` TOTP/EMAIL, `totpSecret` (encrypted), `lastLoginAt` |
| **PendingSignup** | A sign-up waiting for its code | name, username, email/phone, passwordHash, currency, `channel`, `tokenHash` unique, `codeHash`, `attempts`, `expiresAt` (30 min), `sentAt`. Becomes a User on verify; no foreign keys |
| **AuthToken** | One-time codes and links | `type`: SIGNUP_VERIFY, EMAIL_VERIFY, EMAIL_CHANGE, PHONE_CHANGE, PASSWORD_RESET, MFA_CHALLENGE, MFA_EMAIL_SETUP; `tokenHash` unique, `codeHash`, `channel`, `attempts`, `expiresAt`, `usedAt` |
| **RecoveryCode** | Two-step backup codes | `codeHash`, `usedAt` (single use) |
| **Category** | Income source or expense category | `type` INCOME/EXPENSE, `name` unique per user+type, `color` (preset name or hex), `sortOrder`, `archived` |
| **Budget** | Planned amount | `month` "YYYY-MM", `amount` decimal(12,2), unique per category+month |
| **Transaction** | Actual income/expense | `type`, `date` (date only), `description`, `amount` decimal(12,2), `note`; a category with transactions cannot be deleted (Restrict) |

Deleting a user cascades to their categories, budgets, transactions, tokens and backup codes.

## Migrations (`prisma/migrations`)

| Migration | Change |
|---|---|
| `20261118000000_init` | Users, categories, budgets, transactions |
| `20261118100000_user_roles` | Roles, active flag, root admin support |
| `20261118120000_email_mfa` | Email verification, MFA, auth tokens, recovery codes |
| `20261118150000_email_change` | Pending email change |
| `20261119090000_user_preferences` | `preferences` JSON (bar colour, badge style) |
| `20261119120000_username_phone` | Usernames (backfilled), phone fields; existing accounts marked verified |
| `20261119180000_pending_signup` | `PendingSignup` table |

- Create a migration locally: `npm run db:migrate` (`prisma migrate dev`).
- Apply in production: automatic, `npm run start:prod` runs `prisma migrate deploy` before starting.
- Because local development and production currently share one Neon database, a migration applied locally is live immediately: keep migrations additive (new tables/nullable columns, DB defaults) so the running production code keeps working.

## Background cleanup (every 12 h and at start)

- Deletes **pending sign-ups** that expired more than 24 h ago.
- Deletes **never-verified USER accounts** older than 7 days with no login in that time and no transactions (never the root admin). Note: this also applies to accounts an admin created that were never logged into.

## Seed data

`npm run db:seed` creates a demo user (`demo@mbm.app` / `demo12345`) with sample November 2026 data. It deletes and recreates that demo user each time.
