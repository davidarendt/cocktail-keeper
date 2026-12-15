# Cocktail Keeper

Cocktail catalog and menu management built with React, TypeScript, Vite, and Supabase. The app supports cocktail recipes, ingredient catalogs, tags, roles, search, and photo management.

## Local development

```bash
npm ci
npm run dev
```

Build check:

```bash
npm run build
```

`npm run lint` is available but currently reports existing type-safety and unused-variable violations; it is not a release gate yet.

## Supabase setup

Follow [FRESH_START_GUIDE.md](FRESH_START_GUIDE.md) for a clean database setup, then [ADMIN_SETUP_GUIDE.md](ADMIN_SETUP_GUIDE.md) for the administrator profile. The SQL files at the project root include historical setup and repair scripts; use the fresh-start guide as the current entry point and review each script before running it against an existing database.

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in a local `.env` file. These are public client configuration values; enforce access with Supabase Row Level Security. Never put a service-role key or other private credential in a `VITE_*` variable.
