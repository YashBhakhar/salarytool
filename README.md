# Salary Management Tool

  An HR dashboard for managing **10,000 employees**: employee records, salary analytics by country, job title and department, and fast search with
  server-side pagination.

  ## Features

  - **Employee management:** create, view, update and delete employees, with validation on the API
  - **Search and filters:** debounced search plus a country filter, with server-side pagination
  - **Salary analytics:** salary insights by country, job title and department, plus organisation-wide stats
  - **Realistic data:** a seed script generates 10,000 employees
  - **Tested:** API tests and UI tests with Vitest

  ## Tech stack

  | Layer | Tech |
  | --- | --- |
  | Frontend | React, TypeScript, Vite, Tailwind CSS, React Query |
  | Backend | Node.js, Express, TypeScript |
  | Database | SQLite (better-sqlite3), indexed on country and job title |
  | Testing | Vitest, React Testing Library |
  | Tooling | npm workspaces monorepo, Prettier, ESLint |

  ## Architecture

  A monorepo with two apps:

  ```text
  apps/
  ├── api/   Express API — modules: employee, analytics
  │          each module: routes → controller → service → repository
  └── web/   React app — modules: employees, analytics
             each module: pages, components, hooks (React Query), services

  More detail: architecture notes (artifacts/architecture-notes.md) · scaling notes (artifacts/scaling-notes.md) · trade-offs (artifacts/tradeoffs.md)

  API

  ┌────────┬──────────────────────────────────────────┬────────────────────────────────────────┐
  │ Method │                  Route                   │              What it does              │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ GET    │ /employees?page=&limit=&search=&country= │ List employees (paginated, searchable) │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ GET    │ /employees/:id                           │ Get one employee                       │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ POST   │ /employees                               │ Create an employee                     │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ PATCH  │ /employees/:id                           │ Update an employee                     │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ DELETE │ /employees/:id                           │ Delete an employee                     │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ GET    │ /analytics/global-stats                  │ Organisation-wide salary stats         │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ GET    │ /analytics/country-salary                │ Salary insights by country             │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ GET    │ /analytics/job-title                     │ Salary insights by job title           │
  ├────────┼──────────────────────────────────────────┼────────────────────────────────────────┤
  │ GET    │ /analytics/departments                   │ Salary insights by department          │
  └────────┴──────────────────────────────────────────┴────────────────────────────────────────┘

  Run locally

  npm install
  cd apps/api && npm run seed && cd ../..   # seed 10,000 employees
  npm run dev                               # starts the API and the web app

  Tests

  npm run test

  **Step 4: About box**
  - **Description:** `HR salary dashboard for 10,000 employees — React, React Query, Express, SQLite, TypeScript monorepo with Vitest`
  - **Topics:** `react` `typescript` `express` `sqlite` `react-query` `tailwindcss` `vitest` `monorepo` `dashboard`
