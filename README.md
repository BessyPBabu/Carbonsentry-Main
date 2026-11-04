<div align="center">

# CarbonSentry

### AI-Driven Carbon Audit & Supply Chain Compliance Platform

*Automating regulatory compliance across value chains — from document ingestion to verified emission reporting.*

[![Frontend](https://img.shields.io/badge/GitHub-Frontend-0969da?style=for-the-badge&logo=github)](https://github.com/BessyPBabu/Carbonsentry-frontend.git)
[![Backend](https://img.shields.io/badge/GitHub-Backend-0969da?style=for-the-badge&logo=github)](https://github.com/BessyPBabu/Carbonsentry-backend.git)
[![Video Pitch](https://img.shields.io/badge/Watch-Project%20Demo-FF0000?style=for-the-badge&logo=youtube)](#INSERT_YOUTUBE_LINK_HERE) <!-- TODO: add the YouTube demo link -->

</div>

---

## The Problem: The 2026 Compliance Crunch

Carbon reporting is no longer voluntary. Three converging mandates are creating an enforcement cliff-edge that most organizations are unprepared for:

| Regulation | Scope | Deadline |
|---|---|---|
| **SEBI BRSR Core** | Mandatory reasonable assurance on Scope 3 emissions — top 1,000 listed Indian companies | FY 2024–25 |
| **EU Carbon Border Adjustment Mechanism (CBAM)** | Carbon tariffs on Steel, Aluminium, Cement, and Fertilizers entering the EU | Phased from 2026 |
| **NGT Enforcement (Kochi)** | Penalties up to **₹1.9 Crore** for emission monitoring failures | Active |

The core bottleneck is not intention — it is **operational capacity**. Manually auditing thousands of vendor-submitted compliance documents is slow, error-prone, and legally indefensible.

---

## The Solution

CarbonSentry replaces a manual, spreadsheet-driven audit process with an AI-powered compliance pipeline. Every vendor document is ingested, classified, validated, and risk-scored automatically. Human reviewers are only engaged where AI confidence falls below threshold — making the workflow scalable without sacrificing auditability.

```
Vendor submits PDF  →  AI validates & extracts  →  Risk scored  →  Officer reviews edge cases  →  Verified report
```

---

## System Architecture

```mermaid
graph TD

    %% ── Actors ──────────────────────────────────────────────────
    ADMIN(["Admin"])
    CO(["Compliance Officer"])
    VENDOR(["Value-chain Vendor"])
    VIEWER(["Stakeholder / Viewer"])

    %% ── Module 1: Auth & Org Management ────────────────────────
    subgraph AUTH ["M1 · Auth & Org Management"]
        direction TB
        A1["Org registration + email verify"]
        A2["User login / forgot password"]
        A3["Org-level data isolation"]
    end

    %% ── Module 2 & 3: User Mgmt + RBAC ─────────────────────────
    subgraph USERMGMT ["M2–M3 · User Management & RBAC"]
        direction TB
        U1["Create Officers & Viewers"]
        U2["Invite email → password reset → role confirmed"]
        U3["Enable / disable accounts"]
        U4["Role permissions enforced on every API call"]
    end

    %% ── Module 4: Vendor Management ─────────────────────────────
    subgraph VENDOR_MOD ["M4 · Vendor Management"]
        direction TB
        V1["Bulk CSV onboarding"]
        V2["Manual vendor addition"]
        V3["Vendor detail — single source of truth"]
    end

    %% ── Module 5: Document Management ───────────────────────────
    subgraph DOC_MOD ["M5 · Document Management"]
        direction TB
        D1["Secure tokenised upload link → vendor email"]
        D2["Track status: Pending / Valid / Expired / AI Review"]
        D3["Upload count · expiry metadata · view & download"]
    end

    %% ── Module 6: AI Validation ──────────────────────────────────
    subgraph AI_MOD ["M6 · AI Validation Engine"]
        direction TB
        AI1["Input gate: extension · MIME · entropy check"]
        AI2["Parallel: relevance classifier + authenticity analyser"]
        AI3["Metadata extraction: CO2 · dates · issuing authority"]
        AI4["Confidence scoring → auto-approve or flag"]
    end

    %% ── Module 7: Risk Analysis ──────────────────────────────────
    subgraph RISK_MOD ["M7 · Risk Analysis"]
        direction TB
        R1["Vendor risk score: low / medium / high / critical"]
        R2["Industry emission threshold comparison"]
        R3["Detect expired docs & abnormal emission patterns"]
    end

    %% ── Module 8: AI Review Queue ────────────────────────────────
    subgraph QUEUE_MOD ["M8 · AI Review Queue"]
        direction TB
        Q1["Display flagged documents + AI reasoning"]
        Q2["Show confidence score per validation step"]
        Q3["Officer: approve / reject with mandatory notes"]
    end

    %% ── Module 9: Communication ──────────────────────────────────
    subgraph COMM_MOD ["M9 · Communication"]
        direction TB
        C1["In-platform chat inside Vendor Detail view"]
        C2["Vendor-centric message timeline"]
        C3["Triggered only when clarification is required"]
    end

    %% ── Module 10: Audit & Traceability ──────────────────────────
    subgraph AUDIT_MOD ["M10 · Audit & Traceability"]
        direction TB
        AU1["Immutable log: every user, AI & system action"]
        AU2["Who · what · when — full decision trail"]
        AU3["Regulatory audit export ready"]
    end

    %% ── Module 11: Reporting ─────────────────────────────────────
    subgraph REPORT_MOD ["M11 · Reporting"]
        direction TB
        RP1["Officer submits compliance report per vendor"]
        RP2["Admin approves final report"]
        RP3["Viewer: read-only access + download"]
    end

    %% ── Observability ────────────────────────────────────────────
    subgraph OBS ["Observability · Admin only"]
        direction TB
        OB1["Prometheus: validation metrics & Gemini call counters"]
        OB2["Grafana: AI performance dashboards"]
    end

    %% ── Data store ───────────────────────────────────────────────
    DB[("PostgreSQL\nOrg-isolated data")]

    %% ── Flows ────────────────────────────────────────────────────

    ADMIN -->|"registers org"| AUTH
    AUTH -->|"isolates tenant data"| DB
    AUTH -.->|"invite email"| CO
    CO -->|"resets password → role confirmed"| USERMGMT

    ADMIN -->|"manages users"| USERMGMT
    USERMGMT -->|"enforces on all modules"| DB

    CO -->|"bulk CSV / manual add"| VENDOR_MOD
    VENDOR_MOD -->|"stores vendor records"| DB
    VENDOR_MOD -.->|"secure token email"| VENDOR

    VENDOR -->|"uploads PDF via secure link"| DOC_MOD
    DOC_MOD -->|"stores document + metadata"| DB
    CO -->|"triggers resend on expired/invalid"| DOC_MOD

    DOC_MOD -->|"triggers validation"| AI_MOD
    AI_MOD -->|"updates document status"| DB
    AI_MOD -->|"calculates vendor risk"| RISK_MOD
    AI_MOD -.->|"low confidence → flag"| QUEUE_MOD

    RISK_MOD -->|"updates risk profile"| DB

    CO -->|"reviews flagged docs"| QUEUE_MOD
    QUEUE_MOD -->|"manual override → document status"| DB
    QUEUE_MOD -->|"clarification needed"| COMM_MOD
    COMM_MOD -->|"logs messages"| DB

    AUDIT_MOD -->|"reads all action logs"| DB
    AI_MOD -->|"writes AI audit log"| AUDIT_MOD
    QUEUE_MOD -->|"writes review decisions"| AUDIT_MOD

    CO -->|"generates report"| REPORT_MOD
    ADMIN -->|"approves report"| REPORT_MOD
    VIEWER -->|"read-only access"| REPORT_MOD
    REPORT_MOD <-->|"report data"| DB

    ADMIN -->|"monitors AI pipeline"| OBS
    AI_MOD -->|"emits Prometheus metrics"| OBS

    %% ── Styles ───────────────────────────────────────────────────
    classDef actor fill:#EEEDFE,stroke:#534AB7,stroke-width:2px,color:#26215C
    classDef db    fill:#E1F5EE,stroke:#0F6E56,stroke-width:2px,color:#04342C
    classDef obs   fill:#FAEEDA,stroke:#854F0B,stroke-width:1.5px,color:#412402

    class ADMIN,CO,VENDOR,VIEWER actor
    class DB db
    class OBS obs
```

---

## Module Overview

| # | Module | Owner | Core Responsibility |
|---|---|---|---|
| M1 | Auth & Org Management | System | Registration, email verify, login, org data isolation |
| M2 | User Management | Admin | Create officers & viewers, invite flow, enable/disable |
| M3 | RBAC | System | Role-enforced permissions on every API endpoint |
| M4 | Vendor Management | Officer | CSV bulk onboarding, manual add, vendor detail view |
| M5 | Document Management | Officer + Vendor | Secure upload links, status tracking, upload count, download |
| M6 | AI Validation | AI Engine | Gate → classify → extract → confidence score → flag |
| M7 | Risk Analysis | AI Engine | Emission threshold scoring, expired doc detection |
| M8 | AI Review Queue | Officer | Human-in-the-loop review with mandatory audit comments |
| M9 | Communication | Officer + Vendor | In-platform vendor chat tied to vendor detail view |
| M10 | Audit & Traceability | System | Immutable log of all user, AI, and system actions |
| M11 | Reporting | Officer + Admin + Viewer | Submit, approve, view, and download compliance reports |


---

## Role Permissions

| Action | Admin | Compliance Officer | Viewer |
|---|:---:|:---:|:---:|
| Org registration & user management | ✓ | — | — |
| Vendor onboarding & document ops | — | ✓ | — |
| Trigger AI validation & resend links | — | ✓ | — |
| Review AI-flagged documents | — | ✓ | — |
| Communicate with vendors | — | ✓ | — |
| Submit compliance reports | — | ✓ | — |
| Approve compliance reports | ✓ | — | — |
| View reports & dashboards | ✓ | ✓ | ✓ |


---

## AI Validation Pipeline

Each uploaded vendor document passes through a fast-fail pipeline before any model inference is attempted:

```
Upload received
    │
    ▼
[Input Gate]  ── extension whitelist · MIME sniff · entropy check ──► reject instantly if invalid
    │
    ▼
[Preprocess]  ── PDF→JPEG at 150 DPI · resize to 1024px max
    │
    ├──────────────────────┐
    ▼                      ▼
[Relevance              [Authenticity          }  parallel · 5 s timeout each
 Classifier]             Analyser]             }
    │                      │
    └──────────┬───────────┘
               ▼
    [Fan-in Decision Gate]
    is_relevant=false + confidence ≥ 70?  ──► flag immediately, skip extraction
               │
               ▼
    [Metadata Extraction]  ── CO2 value · dates · issuing authority · cert number
               │
               ▼
    [Confidence Score]  ── relevance(30%) + authenticity(30%) + extraction(40%)
               │
    ┌──────────┴──────────┐
    ▼                     ▼
[Auto-approve]     [Flag for Human Review]
 status=valid       → AI Review Queue
                    → Manual override with mandatory notes
```

**Typical throughput after optimisation:**
- Valid documents: 5–12 seconds end-to-end
- Irrelevant documents: < 10 seconds (extraction skipped)
- Corrupt or blank files: < 1 second (gate rejection, zero API cost)

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4, Recharts | Role-specific SPA dashboards |
| Backend | Python, Django 5, Django REST Framework | Business logic and REST API |
| Realtime | Django Channels, Daphne (ASGI) | WebSocket chat and live updates |
| Database | PostgreSQL 16 | Org-isolated relational data store |
| AI Engine | Google Gemini 2.5 Flash (via LangChain) | Document classification & extraction |
| Task Queue | Celery + Redis | Async validation pipeline, `celery_worker` for jobs, `celery_beat` for the daily schedule |
| Reports | ReportLab | Compliance report PDFs |
| Monitoring | Prometheus, Grafana | Scrapes Django `/metrics` (including review queue and processing counts read at scrape time) and the Celery worker's metrics (port 9808, internal only); provisioned AI-pipeline dashboards |
| Hosting | Docker Compose, nginx (deployable to AWS EC2 with Let's Encrypt) | Containerised stack behind an nginx reverse proxy |

## Run locally

```bash
cp .env.example .env            # then fill in the placeholders (DB password, secret key, Gemini key, Grafana admin password)
docker compose up -d --build
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py sample_data
```

- App: http://localhost
- Grafana: http://localhost/grafana/ (log in with `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`)
- Everything else (database, Redis, Celery, Prometheus and the exporters) stays on the internal Docker network.

Environment variables are listed in `.env.example`.

---

## Deployment

The stack runs from `docker-compose.yml`. The architecture is deployable to AWS EC2 with Docker Compose, nginx and Let's Encrypt (previously deployed); there is no live deployment at the moment.

| Service | Role |
|---|---|
| `web` | Django served by Daphne on port 8000 (internal) |
| `celery_worker` | Runs document validation and email tasks |
| `celery_beat` | Celery's built-in scheduler: marks overdue documents expired daily at 00:30 UTC and sends expiry reminders daily at 03:30 UTC |
| `frontend` | Built React app served by nginx |
| `db`, `redis` | PostgreSQL and Redis, internal only |
| `node_exporter`, `redis_exporter` | Host CPU, memory, disk and Redis/Celery queue length metrics for Prometheus (internal only, no alerting configured) |
| `prometheus`, `grafana` | Metrics scraping and dashboards (Grafana is served from the `/grafana/` sub-path through nginx, anonymous access is disabled and the admin panel embeds it in an iframe) |
| `nginx` | Public reverse proxy on ports 80 and 443 |

When deployed on a server, TLS certificates come from Let's Encrypt. The `nginx/nginx.conf` in this repo is the HTTP-only routing config used locally; certificate and HTTPS settings belong to the server it is deployed on.

After a deploy that changes models, run `docker compose exec web python manage.py migrate`. After changing how emissions are counted, run `docker compose exec web python manage.py recalculate_risk --dry-run` and then without `--dry-run`.

---

## Workflow — End to End

```
1. Admin registers org          → email verification → secure login

2. Admin creates users          → invite email sent → user resets password
                                  → role confirmed → role-specific dashboard

3. Officer onboards vendors     → CSV bulk upload or manual entry
                                  → secure tokenised link emailed to each vendor

4. Vendor uploads PDF           → via secure link (no account required)
                                  → document status: Pending

5. AI validates document        → gate → classify → extract → score
                                  → status: Valid / Flagged / Invalid

6. Officer reviews queue        → inspects AI reasoning & confidence
                                  → approves or rejects with mandatory notes
                                  → communicates with vendor if clarification needed

7. Risk profiles updated        → per vendor, per industry threshold
                                  → compliance status visible in vendor detail

8. Reports generated            → Officer submits → Admin approves
                                  → Viewer accesses read-only report + download

9. Full audit trail             → every action logged with actor, timestamp, decision
```

---

## Regulatory Alignment

CarbonSentry is designed against the 2026 enforcement landscape:

- **SEBI BRSR Core** — Scope 3 supply chain document collection and verification workflow maps directly to "reasonable assurance" requirements.
- **EU CBAM** — Per-vendor emission extraction and certificate validation supports embedded carbon reporting for cross-border goods.
- **NGT / Local enforcement** — Immutable audit logs and timestamped decision trails provide defensible evidence in regulatory proceedings.

---

## Future Roadmap

- **Carbon Credit Marketplace** — Direct API integration with verified offset registries (Verra, Gold Standard) to purchase credits against verified emission gaps.
- **Predictive Analytics** — Forecasting models for future carbon tax liabilities based on vendor emission trends.
- **AI Vendor Communication Bot** — Automated clarification requests for missing or expired documentation, reducing officer workload.
- **Multi-jurisdiction Reporting** — Parallel report formats for BRSR, CBAM, GRI, and CDP in a single workflow.

---

## Quick Links

| | |
|---|---|
| Frontend code | [github.com/BessyPBabu/Carbonsentry-frontend](https://github.com/BessyPBabu/Carbonsentry-frontend.git) |
| Backend code | [github.com/BessyPBabu/Carbonsentry-backend](https://github.com/BessyPBabu/Carbonsentry-backend.git) |
| Video demo | TODO: YouTube link to be added |

---

<div align="center">
<sub>Built for the 2026 regulatory landscape · SEBI BRSR · EU CBAM · NGT compliant audit trail</sub>
</div>
