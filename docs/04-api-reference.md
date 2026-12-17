# 4. API Reference

Base URL: `/api/`. All endpoints return JSON unless noted. Source of truth: each app's `urls.py` and views.

## 4.1 Conventions

| Item | Value |
|------|-------|
| Auth header | `Authorization: Bearer <access_token>` |
| Default permission | `IsAuthenticated` (set in `REST_FRAMEWORK`) |
| Default auth class | `accounts.authentication.PasswordChangeEnforcingJWTAuthentication` |
| Pagination | `PageNumberPagination`, `PAGE_SIZE = 10` (`?page=N`), some views override |
| IDs | UUID everywhere |
| Errors | `400` validation (`{"field": ["msg"]}` or `{"error": "..."}`), `401` no/expired token, `403` role or forced-password block, `404` not found **or not in your organization**, `429` throttled |

**Role legend:** `Public` = no login · `Any` = any logged-in active user · `Admin` · `Officer` · `Viewer` · `R/O` = read-only (Viewer allowed only GET/HEAD/OPTIONS).

Every staff endpoint is scoped to `request.user.organization`.

## 4.2 Accounts: `/api/accounts/`

### Authentication

| Method | Path | Access | Body / params | Notes |
|--------|------|--------|---------------|-------|
| POST | `auth/login/` | Public, throttle `login` 5/min | `email`, `password` | Returns `access`, `refresh`, user info. Unverified org or disabled user is rejected. Writes `user_login` / `login_failed` audit entries |
| POST | `auth/logout/` | Any | `refresh` | Blacklists the refresh token |
| POST | `auth/token/refresh/` | Public | `refresh` | Returns new `access` and a **rotated** `refresh` (old one blacklisted) |
| POST | `auth/password/forgot/` | Public, throttled | `email` | Always the same response (no account enumeration); email sent by Celery |
| POST | `auth/password/reset/` | Public, throttled | `uid`, `token`, `new_password` … | Completes reset from the email link |
| POST | `auth/password/change/` | Any (allowed even when restricted) | current/new password | Used for forced change after invite or admin reset; confirms a pending role |

### Organization

| Method | Path | Access | Body | Notes |
|--------|------|--------|------|-------|
| POST | `organizations/register/` | Public, throttle `register` 10/h | `name`, `industry`, `country`, `admin_email`, `password` | Creates org (unverified) + admin user; sends verification email |
| GET | `organizations/verify-email/<token>/` | Public | — | Token stored hashed; valid 24 h; activates org and admin |
| POST | `organizations/resend-verification/` | Public, throttle 5/min | `email` | Same response whether or not the email exists |
| GET / PUT | `organizations/me/` | Admin | `name`, `industry`, `country` | `primary_email` read-only |

### Users

| Method | Path | Access | Body | Notes |
|--------|------|--------|------|-------|
| GET | `users/me/` | Any (R/O) | — | Current user profile |
| GET | `users/` | Admin | — | Users of the admin's org |
| POST | `users/add/` | Admin | `full_name`, `email`, `role` (`officer`/`viewer`) | Saved with role `user` (pending) and `intended_role`; invite email queued; `email_status` tracks queued/sent/failed |
| GET / PUT / PATCH / DELETE | `users/<uuid:id>/` | Admin | `full_name`, `role`, `is_active` | Admin cannot demote/disable themself |
| POST | `users/<uuid:user_id>/reset-password/` | Admin | — | Temporary password emailed; user must change it |
| POST | `users/<uuid:user_id>/resend-invite/` | Admin | — | For pending users |

## 4.3 Vendors & Documents: `/api/vendors/`

| Method | Path | Access | Body / params | Notes |
|--------|------|--------|---------------|-------|
| GET | `` (root) | Any (R/O) | `search`, `industry`, `compliance_status`, `risk_level`, `ordering` (default `-last_updated`), `page`, `page_size` | Vendor list |
| POST | `` | Officer | `name`, `industry`, `country`, `contact_email`, optional send-email flag | Creates vendor + one `Document` slot per required document type of the industry |
| GET | `<uuid:vendor_id>/` | Any (R/O) | — | Vendor detail |
| PATCH | `<uuid:vendor_id>/` | Officer | editable fields | Risk fields are read-only (computed) |
| GET | `<uuid:vendor_id>/documents/` | Any (R/O) | — | The vendor's document slots |
| POST | `bulk-upload/` | Officer | multipart CSV | Validates all rows first, then imports; result stored in `VendorBulkUpload` |
| POST | `send-emails/` | Officer | `vendor_ids[]` | Queues `send_bulk_vendor_emails_task`; returns `job_id`. Job state kept in cache (org-scoped key, 24 h) |
| GET | `send-emails/<uuid:job_id>/` | Officer | — | Job progress: `total`, `sent`, `failed`, `skipped`, `status` |
| GET | `documents/` | Any (R/O) | `status`, `vendor`, `search`, `page`, `page_size` | All documents in org |
| GET | `documents/<uuid:document_id>/` | Any (R/O) | — | Detail incl. validation summary |
| POST | `documents/<uuid:document_id>/resend-link/` | Officer | — | New/reused upload token emailed to vendor |
| GET | `documents/<uuid:document_id>/file/` | Any (R/O) | — | Streams the file after an org check; MIME sniffed from content, `X-Content-Type-Options: nosniff`, safe file name. nginx has no public `/media` route |
| GET | `documents/<uuid:document_id>/download/` | Any (R/O) | — | Same view (subclass) |
| GET | `upload/<str:token>/` | Public | — | Vendor upload page data: vendor + pending document slots. 72 h token |
| POST | `upload/<str:token>/` | Public | multipart `document_id`, `file`, optional expiry | Stores file + `DocumentVersion`, recalculates risk, **queues `validate_document_async`** |
| GET / POST | `config/industries/` | GET Any; POST platform staff | `name`, `description` | Global + org industries |
| GET / POST | `config/document-types/` | GET Any; POST platform staff | `name`, `description` | |
| GET / POST | `config/industry-documents/` | GET Any; POST platform staff | `industry`, `document_type`, `mandatory` | Required docs per industry |

## 4.4 AI Validation, Risk, Review: `/api/ai-validation/`

### Validations (`DocumentValidationViewSet`, read-only + actions)

| Method | Path | Access | Notes |
|--------|------|--------|-------|
| GET | `validations/` | Any (R/O) | Filter `status`, `vendor` |
| GET | `validations/<id>/` | Any (R/O) | Step results + extracted metadata |
| POST | `validations/trigger_validation/` | Officer | Body `document_id`; queues the Celery task, returns task id |
| GET | `validations/<id>/audit_logs/` | Officer | Raw prompts/responses per step (`AIAuditLog`) |
| GET | `validations/statistics/` | Officer | Counts by status, avg confidence |
| GET | `validations/recent/` | Officer | Latest runs |

### Risk profiles (`VendorRiskProfileViewSet`)

| Method | Path | Access | Notes |
|--------|------|--------|-------|
| GET | `risk-profiles/` | Any (R/O) | Filter `risk_level`, `ordering` |
| GET | `risk-profiles/<id>/` | Any (R/O) | Score, level, `risk_explanation` rules, `emission_history` |
| GET | `risk-profiles/dashboard_stats/` | Officer | Counts per level |
| GET | `risk-profiles/high_risk/` | Officer | High + critical vendors |
| POST | `risk-profiles/<id>/recalculate/` | Officer | Runs `RiskCalculator` now |

### Manual review queue (`ManualReviewQueueViewSet`)

| Method | Path | Access | Notes |
|--------|------|--------|-------|
| GET | `manual-reviews/` | Officer | Filter `status`, `priority` |
| GET | `manual-reviews/<id>/` | Officer | |
| POST | `manual-reviews/<id>/assign/` | Officer | Assign to self |
| POST | `manual-reviews/<id>/resolve/` | Officer | Body `decision` = `approved` / `rejected` / `needs_changes`, `notes` (required for approve/reject), optional `vendor_reason` (≤ 500 chars, emailed to vendor) |

### Other

| Method | Path | Access | Notes |
|--------|------|--------|-------|
| GET | `monitoring/` | Admin | AI metrics summary + `grafana_url` |
| GET | `emissions-overview/` | Admin, Officer | Org emissions by vendor/industry/period |
| GET | `thresholds/` | Any (R/O) | Industry emission thresholds (used by Carbon Knowledge page) |

## 4.5 Communication: `/api/communication/`

| Method | Path | Access | Notes |
|--------|------|--------|-------|
| GET | `chats/` | Officer | Vendors with conversations, unread counts |
| GET | `chats/<uuid:vendor_id>/messages/` | Officer | Paginated history; `?mark_read=` |
| POST | `invite/` | Officer | `vendor_id`, optional `email`; creates `ChatToken` (72 h) with OTP and emails link + OTP |
| POST | `tokens/<uuid:token_id>/revoke/` | Officer | Revoke link |
| GET | `validate/<uuid:token>/` | Public, throttle 30/min | Is the chat link valid? |
| POST | `verify-otp/` | Public, throttle 20/min | `token`, `otp`; 5 wrong attempts revoke the link; success returns `session_secret` (signed, ≤ 8 h) |
| POST | `ws-ticket/` | Officer | `vendor_id`; returns one-time `ticket` valid 30 s |
| GET | `vendor-history/<uuid:token>/` | Public (needs session secret), throttle 60/min | Vendor-side message history |

### WebSocket

`ws(s)://<host>/ws/chat/<vendor_id>/`

| Client | How it authenticates |
|--------|---------------------|
| Officer | `?ticket=<one-time ticket>` from `ws-ticket/` |
| Vendor | `?chat_token=<link token>` **and** subprotocols `["carbonsentry.chat", <session_secret>]` (secret travels in the `Sec-WebSocket-Protocol` header, not the URL) |

Close codes: `4000` no credentials, `4001` bad ticket, `4002` bad chat link/session, `4003` not allowed (wrong org/role/disabled).

Messages: client sends `{"content": "...", "message_type": "vendor_message" | "internal_note"}`; the consumer saves a `Message` and broadcasts a `chat_message` event to the group `chat_vendor_<vendor_id>`. Internal notes can only be sent by officers and are skipped for vendor sockets. Vendors see officer messages as "Compliance Officer" (no name/email leak).

## 4.6 Audit logs: `/api/audit_logs/`

| Method | Path | Access | Params |
|--------|------|--------|--------|
| GET | `` | Admin, Officer | `action`, `actor`, `entity_type`, `vendor`, `date_from`, `date_to`, `page` |
| GET | `<id>/` | Admin, Officer | |
| GET | `export_csv/` | Admin, Officer | Same filters; CSV download |
| GET | `actors/` | Admin, Officer | Distinct actors for filter dropdown |
| GET | `action_choices/` | Admin, Officer | Action enum for filter dropdown |

## 4.7 Reports: `/api/reports/`

| Method | Path | Access | Notes |
|--------|------|--------|-------|
| GET | `` | Any (Viewer sees approved only) | Filter `report_type`, `status`, `vendor`, `ordering` |
| GET | `<id>/` | Any (as above) | Full JSON `data` |
| PATCH | `<id>/` | Officer | Edit title/notes of own org's draft |
| DELETE | `<id>/` | Officer | |
| POST | `generate/` | Officer | `report_type` (`vendor_risk`, `compliance_summary`, `emissions_overview`, `document_audit`, `vendor_compliance_report`), optional `vendor_id`, `date_from`, `date_to` |
| POST | `<id>/submit/` | Officer | `generated` → `submitted` |
| PATCH | `<id>/approve/` | Admin | `submitted` → `approved` (+ `approval_notes`) |
| PATCH | `<id>/return/` | Admin | `submitted` → `returned` with notes |
| GET | `<id>/download_pdf/` | Any (as above) | ReportLab PDF (`application/pdf`) |

## 4.8 Platform endpoints

| Path | Notes |
|------|-------|
| `/metrics` | django-prometheus; scraped inside the Docker network. nginx returns 404 for it publicly |
| `/admin/` | Django admin |
