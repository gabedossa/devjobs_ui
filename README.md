# DevJobs UI

[![CI](https://github.com/gabedossa/devjobs_ui/actions/workflows/ci.yml/badge.svg)](https://github.com/gabedossa/devjobs_ui/actions/workflows/ci.yml)

A developer job board built with **Next.js 16 (App Router)**, **React 19**,
**TypeScript** and **Tailwind CSS 3**. Job listings come from the public
[Remotive API](https://remotive.com/api/remote-jobs), proxied and normalized
by a Next.js route handler.

**Live demo:** https://devjobs-ui.vercel.app

## Features

- Browse remote software-development jobs with "load more" pagination
  (12 per page)
- Filter by title/company, country and full-time-only, with instant
  client-side results
- Job detail modal with description, tags, salary (when provided) and a link
  to apply on the original posting
- Dark/light theme toggle with system-preference detection, persisted in
  `localStorage`
- Responsive layout with a mobile filter popup
- Company logos via `next/image` with graceful fallback

## How it works

```text
Browser ──► GET /api/jobs?limit&offset ──► app/api/jobs/route.ts
                                              │ fetch (revalidate: 1h)
                                              ▼
                                    Remotive API (software-dev, 100 jobs)
                                              │ filter dev titles,
                                              │ normalize country/type/time
                                              ▼
                                    { jobs, total, countries }
```

The route handler filters the Remotive feed down to developer roles and
normalizes each posting (country, contract type, relative posting time) using
the helpers in `app/utils/jobUtils.ts` — the same helpers covered by unit
tests.

## Tech stack

| Layer     | Technology                                             |
| --------- | ------------------------------------------------------ |
| Framework | Next.js 16.5 (App Router), React 19.3                  |
| Language  | TypeScript 5.9 (strict)                                |
| Styling   | Tailwind CSS 3.4 + CSS custom properties (theming)     |
| Data      | Remotive public API via a server route handler         |
| Tests     | Jest 30 + Testing Library (36 tests in 3 suites)       |
| Quality   | ESLint 10 (flat config) + GitHub Actions CI             |
| Deploy    | Vercel                                                 |

## Getting started

Prerequisites: Node.js 20+ (CI uses Node 22).

```bash
git clone https://github.com/gabedossa/devjobs_ui.git
cd devjobs_ui
npm install
npm run dev
```

Open http://localhost:3000. No API key or environment variables are needed —
the Remotive API is public.

## Scripts

| Command             | What it does                                  |
| ------------------- | --------------------------------------------- |
| `npm run dev`       | Start the development server                  |
| `npm run build`     | Production build                              |
| `npm run start`     | Serve the production build                    |
| `npm run lint`      | ESLint (Next.js core-web-vitals rules)        |
| `npm test`          | Jest test suites                              |
| `npm run test:coverage` | Jest with coverage report                 |

## Tests

36 tests across 3 suites, run in CI on every push and pull request:

- `app/__tests__/jobUtils.test.ts` — country normalization, contract-type
  mapping and relative-time formatting
- `app/__tests__/JobListing.test.tsx` — job card rendering
- `app/__tests__/JobModal.test.tsx` — job detail modal rendering and closing

## Project structure

```text
devjobs_ui/
├── app/
│   ├── api/jobs/route.ts      # Remotive proxy + normalization
│   ├── component/
│   │   ├── Home.tsx           # Listing, filters, theme, pagination
│   │   ├── JobListing.tsx     # Job card
│   │   ├── JobModal.tsx       # Job detail modal
│   │   └── popup.tsx          # Mobile filter popup
│   ├── utils/jobUtils.ts      # Normalization helpers (tested)
│   ├── types/                 # Shared TypeScript types
│   ├── __tests__/             # Jest + Testing Library suites
│   ├── layout.tsx
│   └── page.tsx
├── .github/workflows/ci.yml   # Lint + tests + build + npm audit
├── eslint.config.mjs          # ESLint flat config
├── jest.config.ts
└── tailwind.config.ts
```

## License

Portfolio project by [Gabriel Vitor dos Santos](https://www.linkedin.com/in/gabrieldossa/).
Free to use and modify.
