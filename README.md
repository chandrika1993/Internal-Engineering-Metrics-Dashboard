# Internal Engineering Metrics Dashboard

An internal engineering metrics dashboard I designed and built to help engineering leaders understand delivery health without moving between deployment, pull-request, and incident tools. The product combines an operational overview, server-driven team analytics, configurable date ranges, cross-team comparison, and repository-level drill-downs in one responsive interface.

Rather than treating metrics as a collection of static charts, the project focuses on making the underlying data layer reliable and scalable. Every dashboard interaction, from filtering a team list to changing the incident severity, is reflected consistently across the API, query layer, and UI.

<p align="center">
  <img src="documentation/screenshots/Big%20Screens/Dashboard%20at%20load%201.png" alt="Dashboard overview with KPI cards, deployment history and incident distribution charts" width="100%">
</p>

**Tech stack:** Next.js (App Router), React, TypeScript, Tailwind CSS, Recharts, PostgreSQL, Drizzle ORM, PGlite (static demo), Firebase Hosting.

## Screenshots

### Dashboard

Organisation-wide KPIs (deployments, cycle lead time, PR throughput, incidents), deployment history, incident distribution by severity, and a searchable, filterable team performance table.

<table>
  <tr>
    <td width="50%"><img src="documentation/screenshots/Big%20Screens/Dashboard%20at%20load%202.png" alt="Dashboard team performance table"></td>
    <td width="50%"><img src="documentation/screenshots/Big%20Screens/TeamPerformanceWithFilter.png" alt="Team performance table filtered by search and department"></td>
  </tr>
  <tr>
    <td align="center"><sub>Team performance with server-side pagination</sub></td>
    <td align="center"><sub>Search and department filter</sub></td>
  </tr>
</table>

### Team Detail

Per-team KPIs, weekly deployment trend, repositories owned by the team, and recent incidents with severity and status.

<table>
  <tr>
    <td width="50%"><img src="documentation/screenshots/Big%20Screens/Team%20Page%201.png" alt="Team detail page with KPIs, deployment trend and repositories"></td>
    <td width="50%"><img src="documentation/screenshots/Big%20Screens/Team%20Page%202.png" alt="Team detail page with recent incidents"></td>
  </tr>
  <tr>
    <td align="center"><sub>KPIs, deployment trend and repositories</sub></td>
    <td align="center"><sub>Recent incidents</sub></td>
  </tr>
</table>

### Repository Drill-down

Repository-level metrics with quick date presets and tabs for deployment velocity, pull requests and incidents.

<table>
  <tr>
    <td colspan="2"><img src="documentation/screenshots/Big%20Screens/Repository%20Detail%20Page.png" alt="Repository detail page with KPIs and deployment velocity chart"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Repository overview and deployment velocity</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="documentation/screenshots/Big%20Screens/Repository%20Detail%20Page%20-%20PR%20Metrics.png" alt="Repository pull request list with lines added and removed"></td>
    <td width="50%"><img src="documentation/screenshots/Big%20Screens/Repository%20Detail%20Page%20-%20Incidents%20Metrics.png" alt="Repository incidents list with severity and resolution status"></td>
  </tr>
  <tr>
    <td align="center"><sub>Pull requests</sub></td>
    <td align="center"><sub>Incidents</sub></td>
  </tr>
</table>

### Team Comparison

Select 2 to 3 teams to compare deployments, lead time, PRs merged and incidents side by side, with the best performer highlighted and weekly trend charts.

<table>
  <tr>
    <td width="50%"><img src="documentation/screenshots/Big%20Screens/Compare%20Page%20Charts%202.png" alt="Comparison hub showing three teams with KPI bars and trend charts"></td>
    <td width="50%"><img src="documentation/screenshots/Big%20Screens/Compare%20Page%20Initial%20Load%20State.png" alt="Comparison hub empty state before teams are selected"></td>
  </tr>
  <tr>
    <td align="center"><sub>Three teams compared</sub></td>
    <td align="center"><sub>Empty state</sub></td>
  </tr>
</table>

### Mobile

Every page is fully responsive.

<table>
  <tr>
    <td width="20%"><img src="documentation/screenshots/Small%20Screens%20%28Mobile%20Devices%29%20/Dashboard.png" alt="Mobile dashboard"></td>
    <td width="20%"><img src="documentation/screenshots/Small%20Screens%20%28Mobile%20Devices%29%20/Dashboard%20Charts.png" alt="Mobile dashboard charts"></td>
    <td width="20%"><img src="documentation/screenshots/Small%20Screens%20%28Mobile%20Devices%29%20/Team%20Detail%20Page%20with%20Metrics.png" alt="Mobile team detail page"></td>
    <td width="20%"><img src="documentation/screenshots/Small%20Screens%20%28Mobile%20Devices%29%20/Repository%20PR%20Chart.png" alt="Mobile repository pull requests"></td>
    <td width="20%"><img src="documentation/screenshots/Small%20Screens%20%28Mobile%20Devices%29%20/Compare%20Page%20Graphs.png" alt="Mobile comparison charts"></td>
  </tr>
  <tr>
    <td align="center"><sub>Dashboard</sub></td>
    <td align="center"><sub>Charts</sub></td>
    <td align="center"><sub>Team detail</sub></td>
    <td align="center"><sub>Pull requests</sub></td>
    <td align="center"><sub>Comparison</sub></td>
  </tr>
</table>

More screenshots, including the date range picker and additional mobile views, are in [`documentation/screenshots`](documentation/screenshots).

## Live Demo

**[chandrika-metrics-demo.web.app](https://chandrika-metrics-demo.web.app)**

The demo is a static build of the same app, with no server. PostgreSQL runs in the browser through [PGlite](https://pglite.dev) (Postgres compiled to WebAssembly). On first load the page runs the project's Drizzle migration, fills the tables with the same seed script as `npm run db:seed` (with a fixed random seed, so the data is the same on every visit), and then answers each `/api/*` request by calling the real route handlers and queries in `src/app/api` and `src/lib`. The demo wiring lives in `src/demo`.

Build and deploy it to Firebase Hosting (free Spark plan):

```bash
firebase hosting:sites:create chandrika-metrics-demo   # once
npm run deploy:demo
```

`npm run build:demo` alone writes the static site to `out/`.

## Quick Start

### Prerequisites
- Node.js 20+
- pnpm (`npm install -g pnpm`)
- Docker (for PostgreSQL)

### Setup

```bash
# 1. Install dependencies
pnpm install

# 2. Start PostgreSQL
docker compose up -d db

# 3. Run database migrations
pnpm db:migrate

# 4. Seed the database
pnpm db:seed

# 5. Start the dev server
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

### Database

PostgreSQL runs on `localhost:5434`:
- User: `devpulse`
- Password: `devpulse`
- Database: `devpulse`

To reset the database, re-run `pnpm db:seed` (it clears existing data first).

To inspect the DB interactively: `pnpm db:studio`

### Project Structure

```
src/
  app/                    # Next.js App Router pages & API routes
    api/                  # Backend API endpoints
      teams/              # GET /api/teams, GET /api/teams/[slug]
      metrics/            # GET /api/metrics/overview, GET /api/metrics/trends
    teams/[slug]/         # Team detail page
      repos/[repoName]/   # Repository drill-down page
    compare/              # Team comparison page
    page.tsx              # Dashboard overview
    layout.tsx            # Root layout with nav
  components/             # React components
  db/                     # Drizzle schema, connection, seed
  lib/                    # Query functions, utilities
  types/                  # Shared TypeScript types
```

### Complete Documentation

[Screenshots - Small and Big Screens](/documentation/screenshots)

[Documentation](/documentation/documentation.md)

