# 1. Architecture Overview

## 1.1 One-paragraph summary

CarbonSentry is a **React single-page app** talking to a **Django REST API** served by **Daphne** (an ASGI server, so the same process serves HTTP and WebSockets). Slow work (AI validation, emails, scheduled expiry jobs) runs in **Celery workers** that receive jobs through **Redis**. Redis is also the **Django Channels layer** (real-time chat fan-out) and the **Django cache** (WebSocket tickets, AI result cache). **PostgreSQL** stores everything. **Nginx** is the single entry point. **Prometheus** scrapes Django, the Celery worker, Redis and the host; **Grafana** visualises it and is embedded in the Admin monitoring page.

## 1.2 Container diagram

```mermaid
flowchart LR
    subgraph Client
        B[Browser<br/>React 19 SPA]
        V[Vendor browser<br/>public upload / chat pages]
    end

    B -->|HTTPS /api, WSS /ws| N
    V -->|HTTPS /upload, /vendor-chat| N

    subgraph Docker host
        N[nginx :80]
        F[frontend<br/>static React build]
        W[web<br/>Daphne + Django ASGI<br/>REST + WebSocket]
        CW[celery_worker]
        CB[celery_beat<br/>scheduler]
        R[(Redis 7<br/>broker, result backend,<br/>channel layer, cache)]
        P[(PostgreSQL 16)]
        M[(media volume<br/>uploaded files)]
        PR[Prometheus]
        G[Grafana]
        NE[node_exporter]
        RE[redis_exporter]
    end

    N -->|/| F
    N -->|/api, /admin, /ws| W
    N -->|/grafana| G
    W --> P
    W --> R
    W --> M
    CW --> P
    CW --> R
    CW --> M
    CB --> R
    CW -->|HTTPS| GEM[Google Gemini API<br/>via LangChain]
    CW -->|SMTP| SMTP[Mail server]
    W -->|SMTP| SMTP
    PR -->|scrape /metrics| W
    PR -->|scrape :9808| CW
    PR --> NE
    PR --> RE
    RE --> R
    G --> PR
```

Defined in `docker-compose.yml` (11 services: `db`, `redis`, `web`, `celery_worker`, `celery_beat`, `frontend`, `prometheus`, `node_exporter`, `redis_exporter`, `grafana`, `nginx`). The backend image is one `Dockerfile`; `entrypoint.sh` picks the role (`web`, `celery`, `beat`).

## 1.3 Logical layers inside the backend

```mermaid
flowchart TB
    URL[urls.py<br/>route] --> MW[Middleware<br/>Prometheus, CORS, WhiteNoise,<br/>Security, Auth, AuditContext]
    MW --> AUTH[PasswordChangeEnforcingJWTAuthentication]
    AUTH --> PERM[Permission classes<br/>IsAdmin / IsOfficer / IsViewerReadOnly ...]
    PERM --> VIEW[View / ViewSet<br/>thin: parse, check, respond]
    VIEW --> SER[Serializer<br/>validation + shape]
    VIEW --> SVC[Service layer<br/>business logic]
    SVC --> ORM[Django ORM models]
    SVC --> TASK[Celery task .delay]
    SVC --> AUD[audit_logs.services.log_action]
    ORM --> DB[(PostgreSQL)]
```

The project follows a **"thin views, fat services"** layout in the larger apps:

| App | Service modules |
|-----|-----------------|
| `vendors` | `services/vendor_creator.py`, `bulk_import.py`, `csv_parser.py`, `email_*`, `upload_token_services.py`, `industry_mapper.py` |
| `ai_validation` | `services/orchestrator.py`, `input_gate.py`, `document_preprocessor.py`, `relevance_classifier.py`, `authenticity_analyzer.py`, `metadata_extractor.py`, `langchain_client.py`, `risk_calculator.py`, `document_cache.py`, `run_guard.py`, … |
| `communication` | `services.py` (WebSocket tickets, vendor session secrets, invites) |
| `audit_logs` | `services.py` (`log_action`, trusted-proxy IP parsing), `context.py` (request context var) |
| `reports` | `services.py` (`ReportGenerator`, `PDFExporter`), `compliance_engine.py` |

## 1.4 Synchronous vs asynchronous paths

| Path | Runs where | Why |
|------|-----------|-----|
| All REST requests | Daphne (`web`) | Request/response |
| WebSocket chat | Daphne (`web`) + Redis channel layer | Long-lived connections; fan-out across processes |
| AI document validation | Celery worker (`validate_document_async`) | Takes 10–60 s, calls an external API, must retry and survive restarts |
| Emails (invite, reset, verification, vendor campaigns, expiry reminders) | Celery worker | SMTP is slow/unreliable; request should not wait |
| Daily document expiry, expiry reminders, stuck-validation recovery | Celery beat → worker | Time-based jobs (`CELERY_BEAT_SCHEDULE` in `settings.py`) |

**Fallback mode:** if `REDIS_URL` is empty, `settings.py` sets `CELERY_TASK_ALWAYS_EAGER = True`, uses the in-memory channel layer and local-memory cache. The app then runs with no Redis (tasks execute inline). Useful for development and tests; not for production.

## 1.5 Multi-tenancy model

- Every tenant is an `accounts.Organization`. Every `User`, `Vendor`, `Report`, `AuditLog` and `VendorRiskProfile` carries an `organization` foreign key (directly or through `vendor`).
- **Isolation is enforced in querysets**: views filter by `request.user.organization` (for example `Vendor.objects.filter(organization=request.user.organization)`). There is a dedicated test file, `tests/test_isolation_guard.py`.
- Configuration tables (`Industry`, `DocumentType`) can be **global** (`organization = NULL`) or **org-specific**; `OrgScopedConfigQuerySet.visible_to(org)` returns both.
- Shared schema, single database (no schema-per-tenant).

## 1.6 Security architecture (summary)

| Concern | Mechanism | Where |
|---------|-----------|-------|
| Staff authentication | JWT (SimpleJWT), 60 min access / 1 day refresh, rotation + blacklist | `settings.SIMPLE_JWT`, `accounts/auth_views.py` |
| Forced password change | Custom auth class blocks all but password/profile endpoints | `accounts/authentication.py` |
| Authorisation | Role permission classes (`IsAdmin`, `IsOfficer`, `IsAdminOrOfficer`, `IsViewerReadOnly`, `IsPlatformStaff`) | `accounts/permissions/roles.py` |
| Vendor upload (no account) | Random 32-byte URL token, 72 h expiry | `vendors/services/upload_token_services.py` |
| Vendor chat (no account) | Chat link token + 6-digit OTP (5 attempts) → signed session secret sent as WebSocket subprotocol | `communication/views.py`, `services.py`, `consumers.py` |
| Officer WebSocket auth | One-time 30 s ticket stored in cache (no JWT in URL) | `communication/services.py` |
| Rate limiting | DRF scoped throttles: login 5/min, register 10/h, OTP 20/min, … | `settings.REST_FRAMEWORK` |
| File safety | Extension + MIME sniffing (`python-magic`/`filetype`), size limit 10 MB, random stored names | `vendors/services/file_types.py`, `ai_validation/services/input_gate.py` |
| Audit | Every significant action written to `AuditLog` with actor and client IP (trusted-proxy aware) | `audit_logs/` |
| Log hygiene | nginx redacts upload/chat tokens and WS tickets from access logs | `nginx/nginx.conf` |

## 1.7 Frontend architecture

- **React 19 + Vite**, **React Router v7**, **Tailwind CSS v4**, **Recharts** for charts, **axios** for HTTP, **react-toastify** for notifications.
- `src/services/api.js`: one axios instance; request interceptor attaches `Authorization: Bearer <access>`; response interceptor refreshes the token once (shared `refreshPromise` so parallel 401s trigger a single refresh) and stores the rotated refresh token.
- `src/context/AuthContext.jsx`: logged-in user and role; `ProtectedRoute` guards role sections.
- Route trees per role in `App.jsx`: `/admin/*`, `/officer/*`, `/viewer/*`, plus public `/upload/:token` and `/vendor-chat/:token`.
- Tests: Vitest + Testing Library (≈35 test files in `src/tests`).

## 1.8 Deployment targets

- **Docker Compose** (root repo) runs the whole stack behind nginx on one host.
- A `Procfile` (`web`: Daphne, `worker`: Celery) and `frontend/vercel.json` exist for a PaaS split (backend on Render, frontend on Vercel, managed Redis such as Upstash, which is why `settings.py` handles `rediss://` TLS URLs).
