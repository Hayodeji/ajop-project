# Ajop — Ajo Savings Group Manager

A full-stack TypeScript application for running **ajo** (rotating savings groups) without the notebook: create groups, manage members, track contributions, schedule payouts, send reminders, and keep an auditable record of every cycle.

## What it does

- **Groups & members** — create savings groups, add members, assign payout rotation order
- **Contributions** — record who has paid each cycle and who is outstanding
- **Payouts** — track whose turn it is to receive the pot and confirm disbursement
- **Reminders** — scheduled reminders for upcoming contributions
- **Subscriptions & payments** — subscription plans with payment webhook handling and a payment callback flow
- **Admin** — admin dashboard and role-based access (admin / member)
- **Public pages** — shareable public group views

## Architecture

```
ajop-project/
├── ajo-manager-api/   NestJS REST API (TypeScript)
│   ├── src/           auth, groups, members, contributions, payouts,
│   │                  reminders, subscriptions, webhook, admin, public
│   └── db/migrations/ SQL migrations (schema, profiles, subscriptions, roles)
└── ajopot/            React + Vite web client (TypeScript)
    └── src/           pages, components, hooks, Zustand stores, React Query
```

**Backend:** NestJS 10, Supabase (Postgres + Auth), class-validator DTOs, scheduled jobs (`@nestjs/schedule`), PDF generation (PDFKit), Docker, deployed on Railway.

**Frontend:** React 18, Vite, TypeScript, Tailwind CSS, Zustand for client state, TanStack React Query for server state, React Router, Formik + Yup, Docker + nginx, deployed on Railway.

## Running locally

### API

```bash
cd ajo-manager-api
cp .env.example .env   # fill in Supabase + app values
pnpm install
pnpm run start:dev
```

Apply the SQL migrations in `ajo-manager-api/db/migrations/` to your Supabase/Postgres database in order (0001 → 0005).

### Web client

```bash
cd ajopot
cp .env.example .env   # VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY, VITE_API_URL
pnpm install
pnpm dev
```

## Tests

```bash
cd ajo-manager-api
pnpm test        # unit tests (Jest)
pnpm run test:e2e
```

## Author

Abdulazeez Ibrahim Deji — full-stack developer (React · Next.js · React Native · NestJS)
GitHub: [@Hayodeji](https://github.com/Hayodeji) · LinkedIn: [ibrahim-abdulazeez](https://www.linkedin.com/in/ibrahim-abdulazeez-03420b286)
