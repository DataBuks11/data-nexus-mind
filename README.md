# Universal Memory (Data Nexus Mind)

A universal memory layer for AI assistants: connect your AI bots — ChatGPT, Gemini, Claude, and more — store conversations and context in one place, and access that memory across all of them.

**Live:** [data-nexus-mind.vercel.app](https://data-nexus-mind.vercel.app)

## What it does

- **Connect AI bots** — link multiple AI assistants to a single memory store
- **Memory Center** — create, browse, and manage stored memories, filterable by bot and sync status, with a dedicated memory detail view
- **Dashboard** — overview of total memories, connected bots, recent activity, and recent memory interactions
- **Commands** — command interface for working with your connected bots and memories
- **Analytics** — usage and memory analytics views
- **Accounts** — authenticated, protected routes with per-user settings and support pages

## Tech stack

- **Frontend:** React, Vite, TypeScript, Tailwind CSS, shadcn/ui (Radix), React Router, TanStack Query, Framer Motion, Spline (3D)
- **Backend:** Supabase (Postgres, Auth)
- **Deployment:** Vercel

## Run locally

```sh
git clone https://github.com/DataBuks11/data-nexus-mind.git
cd data-nexus-mind
npm install
npm run dev
```

Configure your Supabase project credentials in a local `.env` file (see `supabase/` for the backend setup) — never commit real credentials.

Other scripts: `npm run build`, `npm run preview`, `npm run lint`.
