# SubTrack v2 — Supabase upgrade

This version adds Supabase email/password authentication, per-user cloud subscription storage protected by Row Level Security (RLS), a bank-statement CSV recurring-payment suggestion workflow, and a secure Gmail Edge Function starter.

## 1. Create the Supabase project

1. Create/sign in at https://supabase.com/.
2. Create a project and save its database password securely.
3. In Project Settings → API (or Data API), copy the **Project URL** and the **anon/public** or **publishable** key.
4. Never use the `service_role` or secret key in browser code.

## 2. Create the database

1. Open Supabase → SQL Editor → New query.
2. Copy the full contents of `supabase/migrations/001_init.sql`.
3. Run it. This creates `profiles` and `subscriptions`, enables RLS, and creates user-only policies.

The `subscriptions.user_id` column is required and is set from the authenticated user in the app. RLS is the security boundary: users can only select/insert/update/delete rows where `auth.uid() = user_id`.

## 3. Configure authentication

1. Supabase → Authentication → Providers → Email: enable Email.
2. For a quick test, you may disable email confirmation in a development project. For a public app, keep confirmation enabled and configure SMTP for reliable delivery.
3. Authentication → URL Configuration:
   - Site URL: your GitHub Pages URL, e.g. `https://YOURNAME.github.io/SubTrack/`
   - Add the same URL under Redirect URLs.
4. Password reset redirect uses the current app URL.

## 4. Configure the frontend

Open `index.html` and replace:

```js
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

with your Project URL and anon/public (or publishable) key. These are intended for browser use when RLS is correctly configured. Never paste a service-role/secret key here.

Upload the updated `index.html` and the `supabase` folder to your GitHub repository, commit, and wait for GitHub Pages to deploy.

## 5. Test account isolation

1. Open the live site and create Account A.
2. Add a test subscription.
3. Log out and create Account B using another email address.
4. Account B should see an empty subscription list and cannot access Account A's rows.
5. Log back into Account A and confirm its record remains.

If account confirmation is enabled, check the confirmation email before first sign-in.

## 6. Bank statement CSV detection

Open Detect subscriptions → upload CSV. The detector accepts common columns such as `date`, `transaction date`, `description`, `narration`, `merchant`, `amount`, `debit`, or `withdrawal`.

- It runs in the browser using PapaParse.
- It groups similar merchant descriptions and flags merchants with 2+ matching transactions.
- It suggests likely recurring amounts/cycles; it does not prove that a payment is a subscription.
- Review and correct each suggestion before saving.
- Only the final subscription record is sent to your Supabase database.
- Use a redacted statement. Remove account numbers, addresses and irrelevant transactions.

Bank formats vary. Some CSVs require column mapping or date/amount parsing adjustments. The detector is a starter heuristic, not a bank-grade recurring-payment engine.

## 7. Gmail integration — secure deployment required

The Gmail UI is intentionally marked "setup required". A browser-only static app must not hold Google client secrets or Gmail refresh tokens. The included `supabase/functions/gmail-scan/index.ts` is a server-side Edge Function starter.

Before enabling it:
1. Create a Google Cloud project.
2. Enable the Gmail API.
3. Configure the OAuth consent screen and authorized domains.
4. Create OAuth client credentials appropriate for a server-side OAuth flow.
5. Configure a secure callback/authorization flow and store OAuth client secret + refresh tokens in Supabase secrets or a dedicated encrypted token store.
6. Deploy and test the Edge Function with least-privilege Gmail read-only scope.
7. Add token revocation, disconnect, deletion, rate limits, audit logs and explicit consent before production use.

The function starter expects a verified user JWT and a Gmail access token supplied by a secure OAuth/token-broker flow. It deliberately does **not** implement OAuth token acquisition or token persistence; do not expose refresh tokens in frontend JavaScript or localStorage. Gmail access should use the narrowest practical read-only scope and users must be able to disconnect/revoke access.

For reference:
- Gmail API: https://developers.google.com/gmail/api
- Gmail scopes: https://developers.google.com/gmail/api/auth/scopes
- Supabase Auth: https://supabase.com/docs/guides/auth
- Supabase RLS: https://supabase.com/docs/guides/database/postgres/row-level-security
- Supabase Edge Functions: https://supabase.com/docs/guides/functions

## 8. Deploying to GitHub Pages

Keep `index.html` at the repository root. Upload the `supabase` folder and `SETUP.md` too. GitHub Pages serves the frontend; Supabase runs authentication and database services.

## Current feature status

- Supabase email/password registration, login, session persistence, password reset: implemented, requires project configuration.
- User-specific CRUD and database-level RLS: implemented, requires SQL migration.
- Dashboard, renewals, analytics, search/filter, CSV export: implemented against the signed-in user's cloud records.
- Bank CSV recurring-payment suggestions: implemented client-side heuristic.
- Gmail detection: secure Edge Function starter only; OAuth setup/token broker/deployment are still required.
- Automated emails, native app integrations, direct Netflix/Spotify billing APIs: not included. These services generally do not expose a universal third-party consumer billing API.
