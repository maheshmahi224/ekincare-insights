# eKincare Insights — ORM Analytics Dashboard

> Internal online-reputation-management (ORM) analytics for eKincare reviews across Play Store, iOS and Google Business.

## Overview

eKincare Insights is a login-gated analytics dashboard for monitoring customer reviews and reputation signals. It brings review data into one place with KPI cards, global filters, platform breakdowns, issue analysis, SLA tracking, a "live action center" and a raw-data view, so an operations/support team can spot recurring complaints and respond faster.

Data is backed by **Supabase**, and the repo includes a Supabase Edge Function (`supabase/functions/sheets-data`) suggesting review data is also pulled from / synced with Google Sheets. The app is marked `noindex, nofollow` in `index.html` — it is an internal tool, not a public marketing site.

> Honesty note: how complete/live each view is depends on the connected Supabase project and data pipeline, which are not in this repo. Treat page names below as what the UI implements, not as a guarantee of live data.

## Features

Routes are defined in `src/App.tsx`; everything except `/login` sits behind an auth guard.

- **Login** (`/login`) — session-based sign-in screen.
- **Analytics** (`/`) — main dashboard (`Analytics.tsx`, the largest page) with KPI cards and charts.
- **Reviews** (`/reviews`) — browsable review list with a data table.
- **Platform Analytics** (`/platforms`) — per-platform breakdown (Play Store / iOS / Google Business per the page metadata).
- **Issue Analysis** (`/issues`) — grouping/analysis of complaint themes.
- **SLA Tracking** (`/sla`) — response-time / SLA monitoring view.
- **Live Action Center** (`/live`) — action-oriented view for reviews needing attention.
- **Raw Data** (`/raw`) — underlying records table.
- **Global filters** — a `FiltersProvider` + `GlobalFilters` bar shared across pages, plus an app sidebar and page shell layout.
- **Charts & tables** — Recharts visualisations and TanStack Table data grids.

## Tech Stack

- **React 18** + **TypeScript**, **Vite 5**
- **React Router DOM 6**
- **Tailwind CSS 3** + **shadcn/ui** (Radix UI primitives)
- **Supabase** (`@supabase/supabase-js`) — database/auth backend + Edge Function
- **TanStack React Query** (data fetching/caching) and **TanStack Table**
- **Recharts** (charts), **React Hook Form** + **Zod** (forms/validation)
- **Lucide React** icons, **Sonner** toasts
- **Vitest** + Testing Library, **ESLint**
- Deployment config for **Vercel** (`vercel.json`) is included

## Project Structure

```text
.
├── index.html                  # Title/meta (noindex — internal tool)
├── .env.example                # Supabase env var names (no real values)
├── src/
│   ├── App.tsx                 # Routes + auth guard + providers
│   ├── components/             # AppSidebar, DataTable, GlobalFilters, KpiCard, PageShell, ui/
│   ├── integrations/supabase/  # Supabase client setup
│   └── pages/                  # Login, Analytics, Reviews, PlatformAnalytics,
│                               # IssueAnalysis, SLATracking, LiveActionCenter, RawData
├── supabase/
│   ├── config.toml
│   └── functions/sheets-data/  # Edge Function (Sheets data sync)
└── vercel.json
```

## Getting Started

Prerequisites: Node.js + npm, and a Supabase project with the expected tables/data.

```bash
git clone https://github.com/maheshmahi224/ekincare-insights.git
cd ekincare-insights
npm install
```

Create a `.env` file based on `.env.example`:

```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key_here
VITE_SUPABASE_PROJECT_ID=your_project_id_here
```

> ⚠️ A real `.env` file is committed in this repo. Before making the repo public or sharing it, remove it from git history and rotate any keys it contained. Never commit real keys — `.env.example` is the template.

Then run it:

```bash
npm run dev
```

### Available scripts (from `package.json`)

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Production build |
| `npm run build:dev` | Build in development mode |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm run test` / `npm run test:watch` | Run Vitest |

## Usage

1. Sign in on `/login`.
2. Use the sidebar to move between Analytics, Reviews, Platforms, Issues, SLA, Live Action Center and Raw Data.
3. Apply global filters (e.g. platform/date) — they carry across pages via the filters context.
4. Deploy the `sheets-data` Edge Function to your Supabase project if you rely on the Sheets sync.

## Roadmap / Ideas

- Remove the committed `.env` from history and rotate exposed keys.
- Replace the session-flag auth guard with real Supabase Auth + row-level security checks.
- Document the Supabase schema and the Sheets sync contract in the repo.
- Add tests around filter logic and KPI calculations.

## Author

**S. Maheshwara Chary** — [github.com/maheshmahi224](https://github.com/maheshmahi224)

## Licence

MIT — see [LICENSE](./LICENSE).
