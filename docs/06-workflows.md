# 6. Workflows & Sequence Diagrams

## 6.1 End-to-end business flow

```mermaid
flowchart LR
    A[Org registers] --> B[Verify email]
    B --> C[Admin invites officers / viewers]
    C --> D[Officer adds vendors<br/>single or CSV]
    D --> E[Document slots created<br/>from industry requirements]
    E --> F[Email campaign:<br/>upload link per vendor]
    F --> G[Vendor uploads document]
    G --> H[AI validation<br/>Celery + Gemini]
    H -->|clean| I[Document valid]
    H -->|flagged / failed| J[AI Review Queue]
    J -->|approve| I
    J -->|reject / needs changes| K[Vendor emailed,<br/>re-uploads]
    K --> G
    I --> L[Risk score recalculated]
    J --> L
    L --> M[Reports: generate → submit → approve]
    D -.-> N[Chat with vendor]
    H -.-> O[Metrics → Prometheus → Grafana]
    A -.-> P[Every step → AuditLog]
```

## 6.2 Organization registration and email verification

```mermaid
sequenceDiagram
    actor U as New admin
    participant FE as React
    participant API as Django
    participant DB as Postgres
    participant Q as Redis/Celery
    participant M as SMTP

    U->>FE: Fill register form
    FE->>API: POST /accounts/organizations/register/
    API->>DB: create Organization(is_verified=False)<br/>+ admin User(is_active=False)<br/>store sha256(token)
    API->>Q: send_verification_email_task.delay(org_id)
    API-->>FE: 201 "check your email"
    Q->>M: email with /verify-email/<raw token>
    U->>FE: click link
    FE->>API: GET /organizations/verify-email/<token>/
    API->>DB: find org by hash, check 24h age
    API->>DB: org.is_verified=True, admin.is_active=True
    API-->>FE: 200 → redirect to login
```

Re-registering an existing email does not reveal that it exists: a placeholder flow sends an "account exists" email instead (`send_account_exists_email_task`).

## 6.3 Login, token refresh, forced password change

```mermaid
sequenceDiagram
    actor U as User
    participant FE as React (api.js)
    participant API as Django

    U->>FE: email + password
    FE->>API: POST /auth/login/ (throttle 5/min)
    API-->>FE: access (60 min) + refresh (1 day) + role
    FE->>FE: store tokens, route by role
    FE->>API: GET /vendors/ (Bearer access)
    API-->>FE: 401 (expired)
    FE->>API: POST /auth/token/refresh/ (one shared promise)
    API-->>FE: new access + rotated refresh (old blacklisted)
    FE->>API: retry original request
    Note over API: If user.must_change_password or role=="user",<br/>PasswordChangeEnforcingJWTAuthentication returns 403<br/>for everything except /auth/* and GET users/me, organizations/me
    FE->>API: POST /auth/password/change/
    API->>API: set password, confirm_role(): role = intended_role
```

## 6.4 Admin invites a user

```mermaid
sequenceDiagram
    actor A as Admin
    participant API as Django
    participant DB as Postgres
    participant W as Celery worker
    actor N as Invited user

    A->>API: POST /accounts/users/add/ {email, role: officer}
    API->>DB: User(role="user", intended_role="officer",<br/>unusable password, must_change_password)
    API->>W: send_invite_email_task(user_id) via enqueue() (broker outage is logged, not a 500)
    W->>N: email with set-password link
    W->>DB: email_status = sent / failed
    N->>API: reset/set password via link
    API->>DB: role = "officer" (confirmed), audit user_role_confirmed
```

## 6.5 Vendor onboarding and upload link

```mermaid
sequenceDiagram
    actor O as Officer
    participant API as Django
    participant DB as Postgres
    participant W as Celery
    actor V as Vendor

    O->>API: POST /vendors/ or /vendors/bulk-upload/ (CSV)
    API->>DB: Vendor + Document(status=pending) per IndustryRequiredDocument
    O->>API: POST /vendors/send-emails/ {vendor_ids}
    API->>API: queue_vendor_emails(): job state {total, sent, failed, skipped}<br/>in cache key email_job:<org>:<job_id> (24h)
    API->>W: send_bulk_vendor_emails_task.delay({org, vendor_ids, job_id})
    loop each vendor
        W->>DB: reuse or create upload_token (72h)
        W->>V: email with /upload/<token>
        W->>W: update job counters in cache
    end
    O->>API: GET /vendors/send-emails/<job_id>/ (poll progress)
```

## 6.6 Vendor upload → AI validation (core pipeline)

```mermaid
sequenceDiagram
    actor V as Vendor
    participant API as Django (Daphne)
    participant DB as Postgres
    participant R as Redis
    participant W as Celery worker
    participant G as Gemini (LangChain)

    V->>API: POST /vendors/upload/<token>/ (document_id, file)
    API->>API: token valid? slot uploadable? MIME + size checks
    API->>DB: lock Document (select_for_update), save file,<br/>DocumentVersion, status=uploaded, reset old validation
    API->>DB: RiskCalculator.calculate(vendor)
    API->>DB: AuditLog document_uploaded (actor=SYSTEM)
    API->>R: validate_document_async.delay(document_id)
    API-->>V: 200 uploaded

    R->>W: task
    W->>DB: lock Document, get_or_create DocumentValidation(processing)
    W->>W: Input gate (extension, MIME, size ≥1KB, entropy) — no API cost
    W->>W: Preprocess: PDF page 1 → JPEG 150dpi, base64
    par Relevance
        W->>G: RelevanceOutput (20s timeout)
    and Authenticity
        W->>G: AuthenticityOutput (20s timeout)
    end
    alt irrelevant with confidence ≥ 70
        W->>DB: flag + ManualReviewQueue(high), skip extraction
    else
        W->>G: MetadataOutput extraction (30s timeout)
        W->>W: overall_confidence = 0.3·rel + 0.3·auth + 0.4·avg(field conf)
        W->>W: flag rules (low conf <50, ≥2 red flags, type mismatch,<br/>vendor name mismatch, missing CO2/date/authority,<br/>exceeds high threshold, ...)
        W->>DB: ExtractedMetadata, Document.status = valid / flagged / expired
        W->>DB: ManualReviewQueue if flagged
    end
    W->>DB: RiskCalculator.calculate(vendor)
    W->>W: Prometheus metrics (duration, confidence, outcome)
```

Reliability details (from `ai_validation/tasks.py`, `run_guard.py`):

- `soft_time_limit=180 s`, `time_limit=220 s`, `max_retries=2`; `acks_late` + `reject_on_worker_lost` so a crashed worker's job is redelivered.
- **Stale-run guard:** every write happens inside `current_run(document_id, file_name)`, which locks the document and raises `StaleRun` if the vendor uploaded a newer file meanwhile. Old results never overwrite new uploads.
- Each LLM step is cached by **SHA-256 of the file** (`document_cache.py`, 30 days), so re-validating the same file costs no API calls.
- Gemini rate limits: honours the server's `retryDelay` (capped at 10 s), switches permanently to the fallback model when the primary's **daily** quota is exhausted.
- `recover_stuck_validations` (beat, every 5 min) re-queues runs stuck in `processing` longer than 600 s.
- After a final failure, the run is marked `failed` and placed in the review queue with priority `high`; the document keeps its status.

## 6.7 AI Review Queue resolution

```mermaid
sequenceDiagram
    actor O as Officer
    participant API as Django
    participant DB as Postgres
    participant W as Celery
    actor V as Vendor

    O->>API: GET /ai-validation/manual-reviews/?status=pending
    O->>API: POST manual-reviews/<id>/assign/ (row lock, status in_progress)
    O->>API: POST manual-reviews/<id>/resolve/ {decision, notes, vendor_reason}
    alt approved
        API->>DB: review resolved, Document valid (or expired if past expiry)
    else rejected
        API->>DB: review resolved, Document invalid
    else needs_changes
        API->>DB: review in_progress
    end
    API->>DB: AuditLog review_resolved, RiskCalculator.calculate
    opt decision == needs_changes and vendor_reason given
        API->>DB: flagged_reason = "Reviewer reason: ..." (re-upload allowed)
        API->>W: send_changes_requested_email_task (transaction.on_commit)
        W->>V: email with reason + fresh upload link
    end
```

## 6.8 Real-time chat (officer ↔ vendor)

```mermaid
sequenceDiagram
    actor O as Officer
    actor V as Vendor
    participant API as Django REST
    participant WS as ChatConsumer (Daphne)
    participant C as Redis (cache + channel layer)
    participant DB as Postgres

    O->>API: POST /communication/invite/ {vendor_id}
    API->>DB: ChatToken (72h, 6-digit OTP)
    API-->>V: email: /vendor-chat/<token> + OTP

    V->>API: GET /communication/validate/<token>/
    V->>API: POST /communication/verify-otp/ {token, otp}
    Note over API: 5 wrong OTPs → token revoked
    API-->>V: session_secret (signed, ≤ 8h)
    V->>WS: connect ?chat_token=... subprotocols [carbonsentry.chat, secret]
    WS->>WS: verify token + secret → accept

    O->>API: POST /communication/ws-ticket/ {vendor_id}
    API->>C: store ticket (30s, single use)
    O->>WS: connect ?ticket=...
    WS->>C: redeem (delete) ticket → user, check org + role

    O->>WS: {"content": "...", "message_type": "vendor_message"}
    WS->>DB: save Message
    WS->>C: group_send chat_vendor_<id>
    C-->>WS: chat_message to every socket in group (any Daphne process)
    WS-->>V: message (sender shown as "Compliance Officer")
```

## 6.9 Report workflow

```mermaid
sequenceDiagram
    actor O as Officer
    actor A as Admin
    actor Vw as Viewer
    participant API as Django

    O->>API: POST /reports/generate/ {report_type, vendor_id?, date_from?, date_to?}
    API->>API: ReportGenerator → JSON snapshot in Report.data (status generated)
    O->>API: POST /reports/<id>/submit/
    A->>API: PATCH /reports/<id>/approve/ (or /return/ with notes)
    O-->>API: if returned: edit, submit again
    Vw->>API: GET /reports/ (approved only)
    Vw->>API: GET /reports/<id>/download_pdf/ → ReportLab PDF
```

## 6.10 Scheduled jobs (Celery beat, UTC)

| Schedule | Task | What it does |
|----------|------|--------------|
| Daily 00:30 | `vendors.tasks.expire_overdue_documents` | Batches documents whose `expiry_date` passed → `expired`, audit `document_expired`, recalculates risk |
| Daily 03:30 | `vendors.tasks.send_document_expiry_reminders` | Emails vendors whose documents expire within `DOCUMENT_EXPIRY_REMINDER_DAYS` (default 30); `DocumentExpiryReminder` prevents duplicates |
| Every 5 min | `ai_validation.tasks.recover_stuck_validations` | Re-queues validations stuck in `processing` |

## 6.11 Audit logging path

```mermaid
flowchart LR
    REQ[HTTP request] --> MW[AuditContextMiddleware<br/>stores request in ContextVar]
    MW --> V[View]
    V -->|explicit| LA[log_action(action, entity, actor, details)]
    V --> ORM[model.save]
    ORM -->|post_save signals<br/>Vendor, Document, Validation, Review| SIG[audit_logs.signals]
    SIG --> LA
    WSK[WebSocket consumer] -->|client_context(ip=scope_ip)| LA
    TASK[Celery task] -->|actor=SYSTEM or AI| LA
    LA --> IP[client IP: X-Forwarded-For only from TRUSTED_PROXIES]
    IP --> DB[(AuditLog)]
```
