# Recruiting Performance Dashboard

Internal recruiter performance dashboard. Rankings use Arrivals, then Hired, then Paid. The roster and sample stats live in the app — there is no database.

## Stack

- Next.js App Router + TypeScript
- Tailwind CSS + shadcn/ui
- In-memory local data (no Supabase, no SQL)

## Setup

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The dashboard has no login or network restriction: anyone who can reach the URL can view and edit it. See `.env.example` for configuration. Do not commit `.env`.

Slack setup is in [DEPLOYMENT.md](DEPLOYMENT.md). The Slack app and Cloudflare are not configured by this repository.

## Scripts

```bash
npm run dev
npm run lint
npm run typecheck
npm run test
npm run build
```
