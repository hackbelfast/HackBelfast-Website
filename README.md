# HackBelfast-Website

The public HackBelfast website and the February 2027 registration platform scaffold share the React and Vite app in `frontend/`.

## Run locally

Use Node.js 22 or newer and npm. The installed Supabase SDK requires Node.js 22 or newer. From the repository root, run:

```sh
cd frontend
npm ci
npm run dev
```

Open the local URL printed by Vite. The public website and the registration-closed pages work without environment variables or a running Supabase instance.

From `frontend/`, run `npm run build` to type-check and create a production build in `dist/`. Run `npm run preview` to serve that build locally.

## Optional Supabase setup

When the development Supabase project is available, copy `frontend/.env.example` to `frontend/.env.local` and fill in `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` with that project's values. Restart Vite after changing the file. Use only browser-safe values in `VITE_` variables and keep privileged keys and email provider credentials in server-side secret storage.

Set the same two variables to the development project values in Vercel Preview and to the production project values in Vercel Production. Use test accounts, fake applications and test-only notification recipients in development and preview deployments.

The root `supabase/` directory reserves locations for migrations, database tests and Edge Functions. Raj will add the Supabase CLI configuration, migrations and seed data. See the [February MVP integration contract](docs/february-mvp-contract.md) for page ownership and business rules, and the [frontend README](frontend/README.md) for tooling notes.
