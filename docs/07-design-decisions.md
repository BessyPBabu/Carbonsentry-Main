# 7. Design Decisions (Why each technology)

Each decision is written as a short ADR (Architecture Decision Record): **context → decision → why → trade-offs / alternatives**. Where a choice is weak or optional, this document says so plainly.

---

## D1. Django + Django REST Framework for the backend

- **Context:** Multi-tenant business app with many related tables, role-based access, admin tooling, file uploads, emails.
- **Decision:** Django 5.2 + DRF 3.16.
- **Why:** Mature ORM with migrations and transactions (`select_for_update` is used heavily for upload and validation races); built-in admin; DRF gives serializers, viewsets/routers, permission classes, throttling and pagination out of the box, which map directly onto the RBAC and rate-limit requirements; Python is also the natural language for the AI/PDF pipeline, so one codebase covers both.
- **Trade-offs:** Heavier than FastAPI/Flask; synchronous ORM (fine because slow work is in Celery). Alternatives: FastAPI (faster, async-native, but you hand-build auth, admin, migrations), Node/Express (would split the AI pipeline into a second language).

## D2. PostgreSQL

- **Why:** Relational data with strong integrity (unique-together, partial unique constraints for global vs org-specific industries, `PROTECT` foreign keys); `JSONField` for flexible AI output (`raw_extracted_data`, `risk_explanation`, report `data`) without a separate document DB; row locks (`SELECT … FOR UPDATE`) for concurrency; production-grade on every host (Render, RDS, Docker).
- **Alternatives:** MySQL (weaker JSON + partial index support), MongoDB (loses relational integrity, which this domain needs). SQLite only for quick local runs.

## D3. UUID primary keys everywhere

- **Why:** IDs appear in URLs (`/vendors/<uuid>/`, `/upload/…`). Sequential integers leak record counts and invite ID-guessing across tenants (IDOR). UUIDs remove that class of bug; also safe to generate before insert (bulk create).
- **Trade-off:** Larger indexes than integers; negligible at this scale.

## D4. JWT authentication (SimpleJWT) instead of session cookies

- **Why:** The frontend is a separate SPA (Vercel/another origin in the PaaS plan), so stateless bearer tokens avoid cross-site cookie + CSRF complications. Short access (60 min) + refresh (1 day) with **rotation and blacklist** limits damage if a refresh token leaks; logout blacklists the refresh token.
- **Custom twist:** `PasswordChangeEnforcingJWTAuthentication` blocks every endpoint except password/profile when `must_change_password` is set or the role is still pending. It sits in the *authentication* class because views that set their own `permission_classes` would bypass a default permission.
- **Trade-offs:** Tokens live in `localStorage` (readable by XSS); an httpOnly refresh cookie would be stronger. Access tokens cannot be revoked before expiry (blacklist applies to refresh tokens).

## D5. Celery for background work

- **Context:** AI validation takes 10–60 s and calls a rate-limited external API; emails depend on SMTP; documents expire on a schedule.
- **Decision:** Celery 5 worker + Celery beat.
- **Why:**
  - Keeps HTTP requests fast: the upload endpoint answers immediately and queues `validate_document_async`.
  - **Retries** (`max_retries=2`), **time limits** (soft 180 s / hard 220 s) and **late acknowledgement** (`acks_late`, `reject_on_worker_lost`, `prefetch_multiplier=1`) so a crashed worker's job is redelivered rather than lost.
  - **Beat** provides cron-like jobs (expiry at 00:30, reminders at 03:30, stuck-run recovery every 5 min) in the same codebase.
  - Horizontal scaling: add workers without touching the web tier.
- **Alternatives considered:** Django-Q / Huey / RQ (simpler, fewer features), Django 5's own tasks framework (too new), threads in the web process (lost on restart, no retries). Celery is the industry default for Django and the most recognised in interviews.
- **Fallback:** without `REDIS_URL`, tasks run eagerly (inline). Good for development/tests.

## D6. Redis (one service, four jobs)

| Job | Setting | Why Redis |
|-----|---------|-----------|
| Celery **broker** | `CELERY_BROKER_URL` | Fast in-memory queue, simple to run, supported natively |
| Celery **result backend** | `CELERY_RESULT_BACKEND` | Task ids returned to the UI can be looked up |
| Channels **layer** | `channels_redis.core.RedisChannelLayer` | Chat messages must reach sockets held by *other* Daphne processes; Redis pub/sub does that fan-out |
| Django **cache** | `django_redis` | One-time WebSocket tickets (atomic delete = single use), AI result cache keyed by file SHA-256 (30 days), vendor email job progress (24 h), throttle counters shared by all processes |

- **Why not RabbitMQ:** RabbitMQ is a better pure broker, but would add a second service and still need Redis for Channels and cache. One Redis keeps ops small.
- **Trade-off:** Redis is a single point of failure for async work; durable queues are weaker than RabbitMQ's. Settings cap connections (`max_connections=5`) to fit managed free tiers such as Upstash, and handle `rediss://` TLS.

## D7. Daphne (ASGI) instead of Gunicorn (WSGI)

- **Why:** Real-time chat needs WebSockets. WSGI servers like Gunicorn cannot hold WebSocket connections. Daphne is the reference ASGI server for Django Channels and serves **HTTP and WebSocket from one process** (`carbonsentry/asgi.py` → `ProtocolTypeRouter`). One server, one port, one container.
- **Alternatives:** Uvicorn/Hypercorn (also ASGI, often faster), or Gunicorn for HTTP + Daphne for `/ws` only. Gunicorn is still in `requirements.txt` but unused.
- **Trade-off:** Daphne is slower than Uvicorn under heavy HTTP load; acceptable at this scale.

## D8. Django Channels for chat

- **Why:** Officers and vendors need instant messages without polling. Channels adds WebSocket consumers that reuse Django's ORM, auth and settings. Groups (`chat_vendor_<id>`) give room-style broadcast.
- **Security design:**
  - Officer sockets: a **one-time 30 s ticket** from `POST /ws-ticket/` (never the JWT in the URL, which would end up in logs).
  - Vendor sockets (vendors have no account): emailed **link token + 6-digit OTP** (5 attempts) → a **signed session secret** (Django `signing`, ≤ 8 h) sent as a WebSocket **subprotocol**, i.e. in a header, not the URL.
  - `AllowedHostsOriginValidator` rejects cross-origin sockets; internal notes are filtered out for vendor sockets; vendors see "Compliance Officer", never the officer's name/email.
- **Alternatives:** Polling (simple, wasteful), Server-Sent Events (one-way), third-party (Pusher/Firebase: cost, data leaves the system).

## D9. Google Gemini as the LLM (and is an LLM even needed?)

### What the LLM actually does in this code

The LLM is used **only in the AI validation pipeline** (`ai_validation/services/`). Three calls per document:

| Step | Output schema | Purpose |
|------|---------------|---------|
| Relevance | `RelevanceOutput(is_relevant, document_type, confidence, indicators)` | Is this a carbon compliance document, and which type? |
| Authenticity | `AuthenticityOutput(score 50–100, indicators, red_flags)` | Completeness + obvious red flags (SAMPLE/DRAFT watermarks, placeholders, impossible dates) |
| Extraction | `MetadataOutput(co2_value, unit, issue/expiry date, issuing authority, certificate no., standard, vendor name, reporting period, per-field confidence)` | Turn the document into structured data |

**Not LLM:** risk scoring (`risk_calculator.py`), report generation (`reports/`), compliance engine, flag decisions and the final confidence formula. These are deterministic rules on purpose (explainable, repeatable, auditable).

### Is an LLM needed? Honest assessment

| Step | Is the LLM justified? | Reasoning |
|------|----------------------|-----------|
| **Extraction** | **Yes, the strongest case.** | Vendors upload PDFs and scans from many issuers (Verra, Gold Standard, ISO 14064 verifiers, in-house GHG reports), each with a different layout and wording ("Valid until", "Period end", "tCO2e", "metric tons"). A regex/template approach needs one parser per issuer and breaks on scans. A multimodal LLM reads the page image (and the PDF text layer when present) and returns typed fields with confidence in one call. The non-LLM alternative is OCR (Tesseract) + regex + per-template rules: cheaper, offline, but much more code and lower recall on unseen layouts. |
| **Relevance** | **Useful, but replaceable.** | A keyword/embedding classifier on extracted text would catch most cases (the prompt itself is keyword-driven). The LLM wins on scans without a text layer and on picking the closest document type. Could be merged into the extraction call to save one API call. |
| **Authenticity** | **Weakest; should be described honestly.** | An LLM looking at one rendered page cannot detect real forgery (edited numbers, fake issuer). The prompt sets a floor of 50 and mainly scores *completeness* and obvious red flags. Treat it as a "plausibility check", not fraud detection. Real authenticity needs registry lookup (e.g. verifying a certificate number against Verra/Gold Standard registries), PDF metadata/signature checks, or issuer APIs. |

**Conclusion to give in an interview:** the LLM is justified for **unstructured document understanding** (classification + extraction from heterogeneous PDFs/scans), which is the core pain the product solves. Everything that must be **explainable and repeatable** (risk, compliance status, reports) is rule-based. Humans stay in the loop: anything below 50 % confidence or with red flags goes to the **AI Review Queue**.

### Why Gemini specifically

- **Multimodal**: accepts the page image directly; no separate OCR service.
- **Structured output**: works with LangChain `with_structured_output(PydanticSchema)`, so the response is validated against a schema.
- **Cost/latency**: `gemini-2.5-flash` is a cheap, fast "flash" tier with a free tier suitable for a project of this size; temperature `0.0` for repeatable extraction.
- **Fallback model** configured for when the primary's daily quota runs out.
- **Alternatives:** OpenAI GPT-4o-mini / Claude Haiku (similar capability; different pricing), open-source vision models self-hosted (no per-call cost, but GPU hosting), cloud OCR + rules (AWS Textract, Google Document AI; strong OCR, but still needs field-mapping logic).

### Cost and safety controls built around the LLM

1. **Input gate** (`input_gate.py`) rejects wrong type, < 1 KB, blank/corrupt files *before* any API call.
2. **Early exit**: clearly irrelevant document (confidence ≥ 70) skips extraction.
3. **Cache** by file SHA-256 per step (30 days): re-validation of the same file is free.
4. **Parallel** relevance + authenticity (thread pool, 45 s cap) to cut latency.
5. **Timeouts** per call (20/20/30 s) enforced with a thread future, **retry with server-suggested delay** (capped 10 s), **daily-quota detection** → permanent switch to fallback.
6. **Prompt-injection guard**: PDF text is wrapped in `<document_text>` and the prompt says to treat it as data only.
7. **AIAuditLog** stores prompt, raw response, parsed output and model for every call (traceability).
8. **Prometheus metrics** for calls, failures, retries, fallbacks, durations, confidence.

### Known limitation

Only **page 1** is sent as an image (`convert_from_path(first_page=1, last_page=1, dpi=150)`). Extraction also receives the PDF **text layer of the first 10 pages** (≤ 8000 chars) when one exists, but scanned multi-page reports with figures on later pages may be missed.

## D10. LangChain (is it needed?)

### What is used

Only three things from LangChain: `ChatGoogleGenerativeAI` (model wrapper), `HumanMessage` (text + image content), and `.with_structured_output(PydanticSchema)`. No chains, agents, memory, retrievers, vector stores or LangGraph.

### History

The first version (`353a988`) called Gemini directly with the `google-generativeai` SDK (`services/gemini_client.py`) and parsed JSON out of free text. Commit `cc1d24c` ("added langchain: for AI Agent use") replaced it with `langchain_client.py`. Despite that commit message, no agent features are used; the real gain was structured output.

### Honest assessment: **optional**

| For LangChain | Against LangChain |
|---------------|-------------------|
| `with_structured_output` turns a Pydantic model into the provider's schema/tool call and parses the reply into a validated object: less glue code | Google's own `google-genai` SDK supports `response_schema` with Pydantic directly, so the same result is possible without LangChain |
| **Provider-agnostic**: switching to OpenAI/Anthropic means changing `ChatGoogleGenerativeAI` to `ChatOpenAI`/`ChatAnthropic`; prompts and schemas stay | Today both primary and fallback are Gemini, so the portability is not exercised |
| Standard message format for multimodal input | Extra dependencies (`langchain-core`, `langsmith`, …) and frequent breaking version changes |
| Easy to add LangSmith tracing later | Retry/timeout/fallback logic was hand-written anyway in `langchain_client.py` |

**How to justify it in an interview:** "We used LangChain as a thin abstraction for structured output and to keep the option of switching or mixing LLM providers (e.g. a non-Google fallback) without touching the pipeline. We deliberately did not use chains or agents because the pipeline is a fixed sequence, which our own orchestrator controls. If provider portability is not needed, replacing it with the `google-genai` SDK is a small, contained change because all LLM access goes through one class, `LangChainClient`."

## D11. Pydantic schemas for LLM output

- **Why:** The LLM must return typed data (`float`, `bool`, dates as strings). Pydantic validates it; `ValidationError` is caught and not retried (a schema error will not fix itself). Values are then cleaned (`validators.py`: date sanity, CO2 parsing, unit normalisation) before saving.

## D12. Rule-based risk engine (not ML, not LLM)

- **Why:** Compliance decisions must be **explainable** to auditors and vendors. Each rule contributes points with a message saved in `risk_explanation` (shown as the Decision Trace in the UI). Bands: low 0+, medium 40+, high 60+, critical 80+, capped at 100; thresholds per industry (`IndustryEmissionThreshold`); tunable via env (`RISK_EMISSION_CHANGE_PCT`, `RISK_PEER_ZSCORE`, …).
- **Alternative:** ML model (needs labelled history we don't have, and is harder to explain).

## D13. Human-in-the-loop review queue

- **Why:** AI is probabilistic. Low confidence (< 50), ≥ 2 red flags, type mismatch, vendor-name mismatch, missing key fields or emissions above threshold send the document to `ManualReviewQueue` with a priority. Officers approve/reject/request changes; vendors are emailed the reason. This keeps a human accountable for every non-obvious decision.

## D14. Audit trail with signals + explicit `log_action`

- **Why:** Compliance software must answer "who did what, when, from where". Model `post_save` signals capture data changes even from code paths that forget to log; explicit `log_action` captures intent-level events (login, report approved, chat invite). A `ContextVar` (`AuditContextMiddleware`) gives signals access to the current request; Celery and AI work is logged with `SYSTEM`/`AI` actors. Client IP is taken from `X-Forwarded-For` **only** when the request comes from a `TRUSTED_PROXIES` address, so it cannot be spoofed.

## D15. ReportLab for PDFs

- **Why:** Pure-Python PDF generation (tables, headers/footers, cover page) with no headless browser. Reports store a **JSON snapshot** in `Report.data`, so an approved report does not change when vendor data changes later; the PDF is rendered from that snapshot on download.
- **Alternatives:** WeasyPrint (HTML/CSS → PDF; nicer templates, heavier system deps), headless Chrome (heaviest).

## D16. Prometheus + Grafana for AI monitoring

- **Why:** Admins need to see AI health (success rate, Gemini errors/fallbacks/retries, durations, queue length). Prometheus pulls metrics from Django (`django-prometheus`) and from the Celery worker (multiprocess `prometheus_client` on port 9808); exporters add Redis and host metrics; `alert_rules.yml` defines `AIValidationFailureRateHigh`, `AIValidationsStuck`, `GeminiErrorsSpiking`, `TargetDown`. Grafana is provisioned from files and embedded (iframe) in the Admin Monitoring page.
- **Alternatives:** Sentry (errors, not metrics), Datadog/New Relic (paid SaaS), Flower (Celery only).

## D17. Nginx in front

- **Why:** One public entry point that routes `/` → React, `/api` `/admin` `/ws` → Daphne (with WebSocket `Upgrade` headers), `/grafana` → Grafana; sets `X-Forwarded-*`; enforces a 12 MB body limit (just above the 10 MB app limit so Django returns a friendly error); **redacts upload/chat tokens and WS tickets from access logs**.

## D18. React 19 + Vite + Tailwind

- **Why:** SPA with three role dashboards; Vite gives fast dev/builds; Tailwind for consistent styling without a component library; Recharts for charts; axios interceptors centralise JWT handling and single-flight refresh.
- **Alternatives:** Next.js (SSR not needed for an authenticated dashboard), CRA (deprecated).

## D19. Docker Compose

- **Why:** 11 services (DB, Redis, web, worker, beat, frontend, nginx, Prometheus, Grafana, 2 exporters) start with one command; same image for web/worker/beat, role chosen by `entrypoint.sh`. A `Procfile` + `vercel.json` support a split PaaS deployment.

## D20. Security choices for vendor-facing links

| Need | Choice | Why |
|------|--------|-----|
| Vendors upload without an account | `secrets.token_urlsafe(32)` link, 72 h, reused while valid | Unguessable, expiring, no password to manage |
| Vendors chat without an account | Link + emailed OTP → signed session | Link alone could be forwarded; OTP proves mailbox access |
| Stored file names | Random UUID path, original name kept as metadata | No path traversal, no guessable URLs; files served only through authenticated views |
| Abuse | DRF throttles per endpoint | Brute-force protection on login, OTP, token validation |
