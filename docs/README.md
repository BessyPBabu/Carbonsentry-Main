# CarbonSentry Documentation

This folder documents the CarbonSentry platform **as it exists in the code** (backend `main` at `cdf82da`, frontend `main` at `8dfff52`, December 2026). Nothing here describes planned features unless it says so.

CarbonSentry is a multi-tenant SaaS for **vendor carbon-compliance management**. An organization registers, adds its vendors, collects carbon documents from them through secure upload links, validates each document with an AI pipeline (Google Gemini via LangChain), scores vendor risk, lets compliance officers review flagged documents, chat with vendors in real time, and generate auditable PDF reports.

## Phase 1: system-level docs (English)

| # | Document | What it covers |
|---|----------|----------------|
| 1 | [Architecture overview](01-architecture.md) | Containers, request paths, sync vs async, multi-tenancy |
| 2 | [Tech stack](02-tech-stack.md) | Every library and service, with version and where it is used |
| 3 | [Module list](03-modules.md) | The 13 functional modules mapped to Django apps and React pages |
| 4 | [API reference](04-api-reference.md) | Every REST endpoint and the WebSocket, with role access |
| 5 | [Database / ER diagram](05-database-er.md) | Mermaid ER diagram plus table notes |
| 6 | [Workflows & sequence diagrams](06-workflows.md) | Registration, login, vendor onboarding, AI validation, review, chat, reports, scheduled jobs |
| 7 | [Design decisions](07-design-decisions.md) | Why Celery, Redis, Daphne, Channels, Gemini, LangChain, JWT, Postgres, etc., with an honest assessment of the LLM choice |

## Phase 2: module study notes (Malayalam + English technical terms)

Each file explains models, views, services and "how we built it" in Malayalam, keeps technical terms in English, and ends with **25 interview questions and answers** in the same style. PDF versions (Noto Sans Malayalam embedded) are in [modules/pdf/](modules/pdf/).

| Module | File |
|--------|------|
| 1. Authentication & Organization | [modules/01-auth-organization.md](modules/01-auth-organization.md) |
| 2. User Management | [modules/02-user-management.md](modules/02-user-management.md) |
| 3. RBAC (Role-Based Access Control) | [modules/03-rbac.md](modules/03-rbac.md) |
| 4. Vendor Management | [modules/04-vendor-management.md](modules/04-vendor-management.md) |
| 5. Document Management | [modules/05-document-management.md](modules/05-document-management.md) |
| 6. AI Validation | [modules/06-ai-validation.md](modules/06-ai-validation.md) |
| 7. Risk Analysis | [modules/07-risk-analysis.md](modules/07-risk-analysis.md) |
| 8. AI Review Queue | [modules/08-ai-review-queue.md](modules/08-ai-review-queue.md) |
| 9. Communication (real-time chat) | [modules/09-communication.md](modules/09-communication.md) |
| 10. Audit Trail | [modules/10-audit-trail.md](modules/10-audit-trail.md) |
| 11. Reporting | [modules/11-reporting.md](modules/11-reporting.md) |
| 12. AI Monitoring (Prometheus + Grafana) | [modules/12-monitoring.md](modules/12-monitoring.md) |
| 13. Carbon Knowledge page | [modules/13-carbon-knowledge.md](modules/13-carbon-knowledge.md) |

## Repository layout

```
carbonsentry/                 (root repo: Carbonsentry-Main)
├── backend/                  (separate repo: Carbonsentry-backend) Django project
│   ├── carbonsentry/         settings, urls, asgi, celery
│   ├── accounts/  vendors/  ai_validation/  communication/  audit_logs/  reports/
│   └── tests/                pytest suite (≈40 test files)
├── frontend/                 (separate repo: Carbonsentry-frontend) React 19 + Vite
├── nginx/nginx.conf          reverse proxy
├── monitoring/               prometheus.yml, alert_rules.yml, grafana provisioning
├── docker-compose.yml        full local/production stack (11 services)
└── docs/                     ← you are here
```

Diagrams use **Mermaid**. GitHub, VS Code (with a Mermaid extension) and most Markdown viewers render them.
