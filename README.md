# OpsHub Demo (GitHub Pages)

**Static** portfolio demo of **OpsHub**: a multi-role operations console for dropshipping.

> **Notice of origin.** Taken/adapted from work developed for a client (or equivalent origin). History was restarted; secrets and sensitive brands are excluded. Refactors and this demo may include **AI assistance**. It is **not** the client's repository or production environment.

**Pages:** https://anidroid1184.github.io/opshub-demo/

## Context / problem

The full product (local monorepo `coinnecta_web`, branch `portfolio/v2`) is a FastAPI backend with a Jinja2 frontend, role-based JWT, Redis and Postgres/Docker. GitHub Pages only serves static files: it cannot run FastAPI or Redis. This demo isolates the **portfolio UI** (mock login + dashboard by role) to show the OpsHub look without secrets or an API.

## Technical decisions

| Topic | Decision | Why |
|------|----------|---------|
| Demo stack | Static HTML/CSS/JS + the product's CSS | Deployable on Pages; zero runtime |
| Auth | Mock `sessionStorage` (selected role) | Pages cannot issue a real JWT |
| Roles | CEO, supervisor, managers, dropshipper (narrative + fixture stats) | The real product filters menus/API by the `role` claim in the JWT |
| DB | None on Pages | Catalog/orders live in the monorepo's Postgres/SQLite |
| Cache | N/A on Pages | Redis in the original Docker stack (sessions/queues) |
| Pages vs API | Mock UI only | FastAPI does not run on Pages |
| Rebrand | **OpsHub** (not the client's brand) | Safe public portfolio |
| Docker | Not in this repo | Compose stays in the original monorepo |

## Discarded alternatives

- **Vite/React SPA just for Pages:** overkill; the original front end is already an HTML/Jinja MPA.
- **Proxy to a public API:** it would expose surface with no value for the demo and would require secrets.
- **GitHub Actions building Docker:** Pages does not serve containers, only static artifacts.

## How to see the demo

1. Open https://anidroid1184.github.io/opshub-demo/
2. Choose a mock role → Continue → dashboard with fixtures.

Locally: serve the repo folder (`python -m http.server 8080` or Live Server) and open `/`.

## How to run the full backend

In the portfolio workspace (not this repo):

```bash
cd /home/sebastian/projects/portfolio/coinnecta_web   # OpsHub product
mise trust && mise install
cp .env.example .env   # optional
mise run up            # API :18000, Redis, Postgres
mise run ready
```

Real auth: JWT (`python-jose` / bcrypt), claims `sub` + `role`. See the monorepo's README.

## Honest limitations of the static demo

- There is no real login, persistence or API calls.
- The dashboard numbers are fixtures.
- It does not show every screen by role from the monorepo, only a representative view.
- No Redis, Celery, connectors or Alembic.

<!-- Generated: 2026-08-09 -->
