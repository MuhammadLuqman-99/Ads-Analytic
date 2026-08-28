# Ads-Analytic

Multi-platform ads analytics dashboard. Connect **Meta (Facebook / Instagram)**, **TikTok** and **Shopee** ad accounts once and see campaign spend and performance in one place. Multi-tenant SaaS with OAuth account linking, email verification and Stripe billing.

**Stack:** Go 1.24 (Gin, GORM, PostgreSQL 16, Redis 7, JWT, Stripe, Sentry, Prometheus) · Next.js + TypeScript frontend (Playwright e2e, Vitest) · Docker Compose · Nginx + Let's Encrypt · Grafana / Loki / Prometheus observability stack.

**Architecture:** Clean Architecture in Go — `internal/domain` (entities, repository interfaces, domain services) → `internal/usecase` (analytics, auth, billing, oauth, sync) → `internal/delivery/http` (Gin handlers) and `internal/infrastructure` (Postgres persistence, Redis cache, email providers, one connector per ad platform). A separate `cmd/worker` process runs the scheduled per-platform sync jobs with retry, and PostgreSQL row-level security isolates each tenant's data.

## Run it

```bash
cp .env.example .env   # fill in DB, Redis, JWT, email and platform OAuth keys
make dev               # API + worker + frontend + Postgres + Redis (docker-compose.dev.yml)

# or run the pieces on their own
make run               # Go API on :8080
make worker            # background sync worker
make frontend-dev      # Next.js dev server
make test              # Go + frontend tests
```

See [`deploy/README.md`](deploy/README.md) for the production setup (SSL, migrations, observability).
