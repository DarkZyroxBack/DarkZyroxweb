# DarkZyroxYT Creator Hub — Fresh Complete Package

This is the complete local project. It includes the previously configured `.env.local` for the Supabase project, owner email, YouTube API and channel settings. Keep that file private.

## Included rewards

- Daily login: **50 coins**, automatically claimed when a signed-in user opens Account, once every rolling 24 hours.
- AFK: **10 coins per completed minute**, default daily cap is unlimited. The tab must remain open and visible; time is measured through server heartbeats.
- Discord: **200 coins**, one-time per account, credited after the invite link is opened and the server-side 3-second timer completes. This checks a link visit, not actual server membership.
- Linkvertise: owner-configured URL and reward; users submit a request and the owner approves or rejects it in Admin.
- Redeem codes: owner creates/edits/disables/deletes codes, sets coin reward, maximum uses and optional expiry.
- Wallet: every credit/debit is written to `coin_ledger`; a database trigger updates `profiles.coin_balance` in the same transaction. The Wallet API reads the signed-in user’s own profile and ledger through their cookie-backed session and RLS. The Wallet API does not depend on a service/secret key, so a secret-key configuration issue cannot turn the wallet into “Unavailable”. Pages refresh the wallet after rewards.
- Admin: owner-only user balances, resource marketplace, reward settings, Linkvertise reviews and redeem-code management.
- Email/password registration and login, plus Google login.
- YouTube Videos, Shorts and Live displays. YouTube links are promotional only; no coins are awarded for YouTube engagement.

## One-time setup

1. Extract this ZIP into a new folder. Do not merge it into the old project folder.
2. Open the Supabase SQL Editor for the configured project and run the complete `supabase/schema.sql` file once. It is designed to be re-runnable, keeps existing users/resources/balances, repairs the old daily-claim function signature, and reconciles legacy wallet balances. It does not drop user accounts or resource data.
3. Double-click `START-DarkZyroxYT.bat`. It installs packages if needed and opens `http://localhost:3000`.

The SQL file is the only database script needed for this package. Do not run older `daily-wallet-fix.sql` or wallet-repair scripts separately.

## Owner access

`OWNER_EMAIL` is set to `darkzyrox5@gmail.com`. Sign in using that email to open `/admin`. Owner-only admin APIs and private resource storage still use a server-only Supabase secret key. The code accepts `SUPABASE_SECRET_KEY` (current name) or the older `SUPABASE_SERVICE_ROLE_KEY` name. Set your password yourself through Register (or use Google login). Never put a password in the project files.

## Private configuration

`.env.local` contains private Supabase and YouTube credentials. Do not upload it to GitHub, post it in Discord, or share this ZIP with anyone. `.gitignore` excludes `.env.local`.

## Checks and limitations

The project has been updated to keep wallet changes ledger-driven and daily rewards visible on the Account page. Run `npm run typecheck` after package installation to verify the local TypeScript compiler. A full production build was not run in this environment, so test locally before publishing.
