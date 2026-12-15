# Supabase operations

The app's database has accumulated fresh-start, feature, and permission-repair SQL files in the repository root. Treat these as historical scripts until the current hosted schema and access policies have been compared with them.

## Before changing the live database

1. Identify the production Supabase project and confirm the current schema and row-level security policies.
2. Take a provider backup or point-in-time recovery checkpoint, and confirm retention is enabled for the current plan.
3. Test the change on a non-production database before applying it to production.
4. Put each new schema change in a timestamped file under `supabase/migrations/` and keep it additive where possible.
5. Apply it once, verify the app flows affected by it, and record the migration version.
6. Maintain a tested restore path; do not rely on the SQL history as a substitute for a data backup.

`FRESH_START_GUIDE.md` is the setup entry point for a new database. Do not run the historical `fix_*`, `quick_fix_*`, or `disable_rls` scripts on production without reviewing the exact policy changes. A public anon key is expected in the client; a service-role key must never use a `VITE_*` name or enter browser code.

No production database was accessed, changed, or backed up during workspace cleanup.
