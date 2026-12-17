# 3. Module List

CarbonSentry has **13 functional modules** (the official 11-module spec, plus AI monitoring and the Carbon Knowledge page). They live in **6 Django apps** and a set of React pages.

| # | Module | Purpose | Backend (app / key files) | Frontend (pages) | Roles |
|---|--------|---------|---------------------------|------------------|-------|
| 1 | Authentication & Organization | Org self-registration with email verification, login/logout, token refresh, forgot/reset/forced password change | `accounts`: `auth_views.py`, `auth_serializers.py`, `views.py` (Organization*), `authentication.py`, `utils/email_verification.py`, `throttling.py`, `tasks.py` | `pages/Auth/*` | Public + all |
| 2 | User Management | Admin invites users, edits, enables/disables, deletes, resets passwords, resends invites; role confirmed after the user sets a password | `accounts`: `views.py` (User*), `serializers.py`, `utils/passwords.py`, `utils/tokens.py` | `pages/Admin/UserManagement.jsx`, `AddUser.jsx`, `EditUser.jsx`, `Settings.jsx` | Admin |
| 3 | RBAC | Admin / Compliance Officer / Viewer (+ pending "user") permissions on every endpoint and route | `accounts/permissions/roles.py`, `get_permissions()` in views; `ProtectedRoute.jsx`, `App.jsx` | Sidebar per role | All |
| 4 | Vendor Management | Create vendors (single or CSV bulk), edit, list/filter, email campaigns with upload links, industry & document-type config | `vendors`: `models.py`, `views/vendor_views.py`, `bulk_views.py`, `config_views.py`, `services/vendor_creator.py`, `bulk_import.py`, `csv_parser.py`, `email_*`, `upload_token_services.py` | `pages/Officer/Vendors/*` | Officer (write), Admin/Viewer (read) |
| 5 | Document Management | Required-document slots per vendor, public upload by token, versions, secure file view/download, resend link, expiry + reminders | `vendors`: `Document`, `DocumentVersion`, `DocumentExpiryReminder`, `views/upload_views.py`, `document_views.py`, `media_views.py`, `tasks.py` | `pages/Officer/Documents/*` (`ManualUpload.jsx` is a "not available" placeholder), `pages/Public/VendorUpload.jsx` | Officer, vendor (public) |
| 6 | AI Validation | Async pipeline: input gate → preprocess → relevance + authenticity (parallel) → metadata extraction → confidence + flag decision | `ai_validation`: `tasks.py`, `services/orchestrator.py` and the step services, `langchain_client.py`, `prompt_registry.py`, `schemas.py` | `pages/Validation/ValidationDetails.jsx`, `components/Validation/*` | Officer (trigger), all (read) |
| 7 | Risk Analysis | Rule-based vendor risk score 0–100 + level (low/medium/high/critical/unknown) with explanation | `ai_validation/services/risk_calculator.py`, `emissions.py`, `units.py`, `VendorRiskProfile`, `IndustryEmissionThreshold`, `vendors/management/commands/recalculate_risk.py` | `pages/Validation/VendorRiskList.jsx`, `VendorRiskAnalysis.jsx`, `DecisionTrace.jsx` | All (read), Officer (recalculate) |
| 8 | AI Review Queue | Human review of flagged/failed validations: assign, approve / reject / needs changes, email vendor | `ai_validation`: `ManualReviewQueue`, `ManualReviewQueueViewSet` (`assign`, `resolve`) | `pages/Validation/AIReviewQueue.jsx`, `ReviewDetailsPanel.jsx` | Officer |
| 9 | Communication | Real-time officer ↔ vendor chat; vendor joins by emailed link + OTP; internal notes | `communication`: `models.py`, `views.py`, `consumers.py`, `services.py`, `routing.py`, `signals.py` | `pages/Officer/Vendors/CommunicationPage.jsx`, `pages/Public/VendorChatPage.jsx` | Officer, vendor (public) |
| 10 | Audit Trail | Immutable log of who did what, when, from which IP; filters + CSV export | `audit_logs`: `models.py`, `services.py`, `signals.py`, `context.py`, `views.py` | `pages/Officer/AuditLogs/AuditLogsPage.jsx`, `components/Vendors/AuditHistory.jsx` | Admin, Officer |
| 11 | Reporting | 5 report types, generate → submit → approve/return workflow, PDF export | `reports`: `models.py`, `views.py`, `services.py`, `compliance_engine.py`, `schema.py` | `pages/Reports/ReportsPage.jsx`, `ReportPreview.jsx`, `GenerateReportModal.jsx` | Officer (generate/submit), Admin (approve/return), Viewer (approved only) |
| 12 | AI Monitoring | Custom Prometheus metrics for validations and Gemini calls, Grafana dashboards, alert rules, summary API | `ai_validation/metrics.py`, `worker_metrics.py`, `platform_metrics.py`, `AIMonitoringView`; `monitoring/` | `pages/Admin/MonitoringPage.jsx`, `components/Monitoring/AIMonitoringPanel.jsx` | Admin |
| 13 | Carbon Knowledge | Reference page on carbon regulations/standards with live industry emission thresholds | `IndustryEmissionThresholdListView` (`/api/ai-validation/thresholds/`) | `pages/Admin/CarbonKnowledge.jsx` | All roles |

## Django apps at a glance

| App | Models | Notes |
|-----|--------|-------|
| `accounts` | `Organization`, `User` | Custom user (`AUTH_USER_MODEL = 'accounts.User'`), email login, UUID PKs |
| `vendors` | `Industry`, `DocumentType`, `IndustryRequiredDocument`, `Vendor`, `VendorBulkUpload`, `Document`, `DocumentVersion`, `EmailCampaign`, `EmailDispatch`, `DocumentExpiryReminder` | Largest app; management commands `sample_data`, `recalculate_risk`, `assign_industry_owners`, `verify_data` |
| `ai_validation` | `DocumentValidation`, `ExtractedMetadata`, `AIAuditLog`, `IndustryEmissionThreshold`, `VendorRiskProfile`, `ManualReviewQueue` | AI pipeline, risk, review queue, monitoring |
| `communication` | `ChatToken`, `Message` | WebSocket consumer |
| `audit_logs` | `AuditLog` | Signals + explicit `log_action` |
| `reports` | `Report` | JSON `data` snapshot + PDF render on demand |
