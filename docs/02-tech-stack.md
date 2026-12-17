# 2. Tech Stack

Versions are from `backend/requirements.txt`, `frontend/package.json`, the Dockerfiles and `docker-compose.yml`.

## 2.1 Backend

| Technology | Version | Role in CarbonSentry | Where |
|------------|---------|----------------------|-------|
| Python | 3.12 (`python:3.12-slim`) | Language | `backend/Dockerfile` |
| Django | 5.2.12 | Web framework, ORM, admin, migrations | everywhere |
| Django REST Framework | 3.16.1 | REST API: views, viewsets, serializers, permissions, throttling, pagination | all apps |
| djangorestframework-simplejwt | 5.5.1 | JWT access/refresh tokens, rotation, blacklist app | `accounts` |
| Django Channels | 4.3.2 | WebSocket consumers (vendor ↔ officer chat) | `communication/consumers.py` |
| channels-redis | 4.3.0 | Redis channel layer so messages reach every Daphne process | `settings.CHANNEL_LAYERS` |
| Daphne | ≥ 4.1 | ASGI server: HTTP + WebSocket in one process | `entrypoint.sh`, `Procfile` |
| Celery | 5.6.3 | Background tasks and retries | `*/tasks.py`, `vendors/services/email_tasks.py` |
| Celery beat | (Celery) | Cron-style schedule: expiry, reminders, stuck-run recovery | `settings.CELERY_BEAT_SCHEDULE` |
| redis-py / django-redis | 5.0.1 / 6.0.0 | Redis client; Django cache backend | `settings.CACHES` |
| PostgreSQL driver psycopg2-binary | 2.9.11 | DB driver | `settings.DATABASES` |
| LangChain core | 1.2.19 | Message objects, `with_structured_output` | `ai_validation/services/langchain_client.py` |
| langchain-google-genai | 4.2.1 | `ChatGoogleGenerativeAI` (Gemini chat model wrapper) | same |
| Google Gemini | `gemini-2.5-flash` (primary) + a fallback flash model | Multimodal (image) classification + extraction | same |
| Pydantic | 2.12.5 | Output schemas the LLM must fill (`RelevanceOutput`, `AuthenticityOutput`, `MetadataOutput`) | `ai_validation/services/schemas.py` |
| pdf2image (+ poppler-utils) | 1.16.3 | Render PDF page 1 to JPEG at 150 dpi | `document_preprocessor.py` |
| Pillow | 10.1.0 | Image handling, JPEG re-encoding, blank-page check | same |
| python-magic (+ libmagic1) / filetype | 0.4.27 / 1.2.0 | Content-based MIME sniffing of uploads | `vendors/services/file_types.py` |
| ReportLab | 4.4.10 | PDF report generation | `reports/services.py` (`PDFExporter`) |
| django-prometheus | 2.4.1 | `/metrics` endpoint, request/DB metrics middleware | `settings.MIDDLEWARE`, `urls.py` |
| prometheus_client | 0.24.1 | Custom AI metrics (counters, histograms, gauges), multiprocess mode for Celery | `ai_validation/metrics.py`, `worker_metrics.py` |
| django-cors-headers | 4.9.0 | CORS for the SPA origin | settings |
| WhiteNoise | 6.12.0 | Serve compressed static files from Django | settings |
| python-dotenv | 1.2.1 | Load `.env` | settings |
| dj-database-url | 3.1.2 | Installed; `DATABASE_URL` block is commented out (settings use `DB_*`) | settings |
| gunicorn | 25.3.0 | Installed, **not used** by any entrypoint (Daphne serves) | — |
| google-genai | 1.67.0 | Google's SDK; used **indirectly** by langchain-google-genai (no direct imports in app code) | — |
| google-generativeai | 0.3.2 | Older Google SDK, **not imported** anywhere | — |
| pytest / pytest-django | 9.0.2 / 4.12.0 | Backend tests (`backend/tests/`) | `pytest.ini`, `settings_test.py` |

## 2.2 Frontend

| Technology | Version | Role |
|------------|---------|------|
| React | 19.2 | UI |
| Vite | 7.2 | Dev server and build |
| React Router DOM | 7.13 | Role-based route trees |
| Tailwind CSS (+ `@tailwindcss/vite`) | 4.1 | Styling |
| axios | 1.13 | HTTP client with JWT interceptors |
| jwt-decode | 4.0 | Read role/expiry from the access token |
| Recharts | 3.7 | Dashboard and emissions charts |
| lucide-react | 0.563 | Icons |
| react-toastify | 11.0 | Toast notifications |
| date-fns, clsx | 4.1, 2.1 | Date formatting, class names |
| Vitest + Testing Library + jsdom | 4.1 / 16.3 / 29 | Frontend tests |
| ESLint | 9.39 | Linting |

## 2.3 Infrastructure

| Component | Image / version | Role |
|-----------|-----------------|------|
| PostgreSQL | `postgres:16-alpine` | Primary database |
| Redis | `redis:7-alpine` | Celery broker + result backend, Channels layer, cache |
| Nginx | `nginx:1.27-alpine` | Reverse proxy, WebSocket upgrade, token redaction in logs, 12 MB body limit |
| Prometheus | `prom/prometheus:v2.53.0` | Metrics scraping (15 d retention) + alert rules |
| Grafana | `grafana/grafana:11.1.0` | Dashboards, served under `/grafana/`, embedded in Admin UI |
| node_exporter | `prom/node-exporter:v1.8.2` | Host CPU, memory, disk, load |
| redis_exporter | `oliver006/redis_exporter:v1.62.0` | Redis metrics, Celery queue length |
| Docker Compose | — | Orchestrates the 11 services |
| SMTP | any (env `EMAIL_HOST`…) | Transactional emails |

## 2.4 External services

| Service | Used for | Required? |
|---------|----------|-----------|
| Google Gemini API (`GEMINI_API_KEY`) | AI validation steps (relevance, authenticity, extraction) | Required for AI validation; the rest of the app works without it |
| SMTP server | Verification, invites, password reset, vendor upload links, chat OTP, expiry reminders | Required in production |
| Managed Redis (e.g. Upstash, `rediss://`) | Optional PaaS deployment | Optional |

## 2.5 Environment variables (names only)

`DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`, `DJANGO_SECRET_KEY`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `REDIS_URL`, `GEMINI_API_KEY`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, `EMAIL_USE_SSL`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `DEFAULT_FROM_EMAIL`, `FRONTEND_URL`, `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS`, `TRUSTED_PROXIES`, `DJANGO_TIME_ZONE`, `ENVIRONMENT`, `DOCUMENT_EXPIRY_REMINDER_DAYS`, `RISK_EMISSION_CHANGE_PCT`, `RISK_PEER_ZSCORE`, `RISK_PEER_MIN_COUNT`, `RISK_PEER_MIN_DIFFERENCE_PCT`, `GRAFANA_URL`, `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`, `GRAFANA_ROOT_URL`, `VITE_API_BASE_URL`, `VITE_WS_BASE_URL`. See `.env.example` for the full list.

## 2.6 Cleanup candidates spotted while documenting

These are in `requirements.txt` but not used by the running code: `gunicorn`, `google-generativeai` (the old SDK), `dj-database-url` (only in a commented block). Keep `google-genai`: `langchain-google-genai` depends on it. Run `pip check` after removing anything.
