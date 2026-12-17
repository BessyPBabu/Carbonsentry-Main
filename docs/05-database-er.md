# 5. Database Design (ER Diagram)

Database: **PostgreSQL 16**. All primary keys are **UUID** (`uuid4`), which avoids guessable IDs in URLs and makes multi-tenant leaks harder. Django's own tables (sessions, content types, SimpleJWT `token_blacklist_*`) are omitted.

## 5.1 Full ER diagram

```mermaid
erDiagram
    Organization ||--o{ User : "has"
    Organization ||--o{ Vendor : "owns"
    Organization ||--o{ Industry : "custom (nullable org = global)"
    Organization ||--o{ DocumentType : "custom (nullable org = global)"
    Organization ||--o{ VendorBulkUpload : ""
    Organization ||--o{ EmailCampaign : ""
    Organization ||--o{ VendorRiskProfile : ""
    Organization ||--o{ AuditLog : ""
    Organization ||--o{ Report : ""

    Industry ||--o{ IndustryRequiredDocument : "requires"
    DocumentType ||--o{ IndustryRequiredDocument : ""
    Industry ||--o{ Vendor : "classifies (PROTECT)"
    Industry ||--o| IndustryEmissionThreshold : "has"
    Industry ||--o{ EmailCampaign : ""

    Vendor ||--o{ Document : "has slots"
    DocumentType ||--o{ Document : "type (PROTECT)"
    Document ||--o{ DocumentVersion : "history"
    Document ||--o{ DocumentExpiryReminder : ""
    Document ||--o| DocumentValidation : "validated by"
    Document ||--o{ ExtractedMetadata : ""

    DocumentValidation ||--o| ExtractedMetadata : "produces"
    DocumentValidation ||--o{ AIAuditLog : "per AI step"
    DocumentValidation ||--o{ ManualReviewQueue : "flagged into"
    User ||--o{ ManualReviewQueue : "assigned_to"

    Vendor ||--o| VendorRiskProfile : "scored by"
    EmailCampaign ||--o{ EmailDispatch : ""
    Vendor ||--o{ EmailDispatch : ""
    User ||--o{ VendorBulkUpload : "uploaded_by"

    Vendor ||--o{ ChatToken : ""
    User ||--o{ ChatToken : "created_by"
    Vendor ||--o{ Message : ""
    User ||--o{ Message : "sender (officer)"

    User ||--o{ AuditLog : "actor"
    Vendor ||--o{ Report : "optional subject"
    User ||--o{ Report : "generated_by / approved_by"

    Organization {
        uuid id PK
        string name UK
        string industry
        string country
        email primary_email
        bool is_verified
        string email_verification_token "sha256 hash"
        datetime email_verification_sent_at
        datetime email_verified_at
    }
    User {
        uuid id PK
        uuid organization_id FK
        email email UK
        string full_name
        string role "admin|officer|viewer|user(pending)"
        string intended_role "officer|viewer"
        string email_status "queued|sent|failed"
        bool is_active
        bool must_change_password
        datetime password_changed_at
        datetime disabled_at
    }
    Industry {
        uuid id PK
        uuid organization_id FK "null = global"
        string name
    }
    DocumentType {
        uuid id PK
        uuid organization_id FK "null = global"
        string name
    }
    IndustryRequiredDocument {
        uuid id PK
        uuid industry_id FK
        uuid document_type_id FK
        bool mandatory
    }
    Vendor {
        uuid id PK
        uuid organization_id FK
        uuid industry_id FK
        string name
        string country
        email contact_email "unique per org"
        string compliance_status "pending|compliant|non_compliant|expired"
        string risk_level "unknown|low|medium|high|critical"
        string upload_token UK
        datetime upload_token_expires_at
    }
    Document {
        uuid id PK
        uuid vendor_id FK
        uuid document_type_id FK
        file file
        string file_name
        bigint file_size
        string status "pending|uploaded|valid|expired|invalid|flagged"
        int upload_attempts
        date expiry_date
        datetime uploaded_at
    }
    DocumentVersion {
        uuid id PK
        uuid document_id FK
        file file
        int version_number
        date expiry_date
    }
    DocumentValidation {
        uuid id PK
        uuid document_id FK "one-to-one"
        string status "pending|processing|completed|failed|requires_review"
        string current_step
        bool is_relevant
        string detected_document_type
        decimal relevance_confidence
        decimal authenticity_score
        json authenticity_red_flags
        decimal overall_confidence
        bool requires_manual_review
        string flagged_reason
        int retry_count
    }
    ExtractedMetadata {
        uuid id PK
        uuid document_validation_id FK "one-to-one"
        uuid document_id FK
        decimal co2_value
        string co2_unit
        date issue_date
        date expiry_date
        string issuing_authority
        string certificate_number
        string verification_standard
        json raw_extracted_data
    }
    AIAuditLog {
        uuid id PK
        uuid document_validation_id FK
        string validation_step
        text prompt_sent
        text raw_response
        json parsed_response
        string model_used
        bool success
    }
    IndustryEmissionThreshold {
        uuid id PK
        uuid industry_id FK "one-to-one"
        decimal low_threshold
        decimal medium_threshold
        decimal high_threshold
        decimal critical_threshold
    }
    VendorRiskProfile {
        uuid id PK
        uuid vendor_id FK "one-to-one"
        uuid organization_id FK
        string risk_level
        decimal risk_score "0-100"
        int total_documents
        int validated_documents
        int flagged_documents
        decimal total_co2_emissions
        bool exceeds_threshold
        json risk_explanation "list of rules"
        json emission_history
    }
    ManualReviewQueue {
        uuid id PK
        uuid document_validation_id FK
        string priority "low|medium|high"
        string reason
        uuid assigned_to_id FK
        string status "pending|in_progress|resolved"
        string resolution_decision
        text reviewer_notes
    }
    ChatToken {
        uuid id PK
        uuid token UK
        uuid vendor_id FK
        uuid created_by_id FK
        email sent_to_email
        datetime expires_at "72h"
        bool is_revoked
        string otp_code "6 digits"
        bool otp_verified
        int otp_attempts
    }
    Message {
        uuid id PK
        uuid vendor_id FK
        string message_type "vendor_message|internal_note"
        string sender_type "officer|vendor"
        uuid sender_id FK
        text content
        bool is_read
    }
    AuditLog {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK "null = system/AI/vendor"
        string action "36 choices"
        string entity_type
        string entity_id
        json details
        ip ip_address
        datetime created_at
    }
    Report {
        uuid id PK
        uuid organization_id FK
        uuid vendor_id FK
        string report_type
        string title
        string status "draft|generated|submitted|returned|approved"
        json data "frozen snapshot"
        date date_from
        date date_to
        uuid generated_by_id FK
        uuid approved_by_id FK
        text approval_notes
    }
    VendorBulkUpload {
        uuid id PK
        uuid organization_id FK
        uuid uploaded_by_id FK
        int total_rows
        int success_count
        int failure_count
        json error_summary
    }
    EmailCampaign {
        uuid id PK
        uuid organization_id FK
        uuid industry_id FK
        string subject
        text body_template
        uuid job_id
    }
    EmailDispatch {
        uuid id PK
        uuid campaign_id FK
        uuid vendor_id FK
        email recipient_email
        string status "sent|failed"
    }
    DocumentExpiryReminder {
        uuid id PK
        uuid document_id FK
        date expiry_date
        int window_days
        email recipient_email
    }
```

## 5.2 Key constraints and indexes

| Table | Constraint / index | Why |
|-------|--------------------|-----|
| `vendor` | `unique_together (organization, contact_email)` | Same vendor can exist in two orgs, but not twice in one |
| `vendor` | indexes `(organization, compliance_status)`, `(organization, risk_level)` | Dashboard filters |
| `documents` | `unique_together (vendor, document_type)` | One slot per required type; re-uploads create `DocumentVersion` rows instead |
| `document_versions` | `unique_together (document, version_number)` | Ordered history, files never deleted |
| `industries` | partial unique: global name unique where `organization IS NULL`; `(organization, name)` unique otherwise | Global + per-org config without clashes |
| `email_dispatches` | `unique_together (campaign, vendor)` | Idempotent campaign: a retried Celery task does not email twice |
| `document_expiry_reminders` | `unique_together (document, expiry_date, window_days)` | One reminder per window, even if beat runs twice |
| `industry_required_documents` | `unique_together (industry, document_type)` | |
| `AuditLog` | indexes `(organization, -created_at)`, `(action)`, `(entity_type, entity_id)` | Fast filtered timeline |
| `User` | indexes `(organization, role)`, `(organization, is_active)` | User management lists |

## 5.3 Delete behaviour (on_delete)

| Relation | Rule | Reason |
|----------|------|--------|
| Organization → everything | `CASCADE` | Deleting a tenant removes its data |
| Vendor → Industry, Document → DocumentType | `PROTECT` | Cannot delete config that is in use |
| Report/Message/ChatToken/AuditLog → User | `SET_NULL` | Keep history when a user is deleted |
| Vendor → Document → Validation → Metadata/AIAuditLog/Review | `CASCADE` | Child rows have no meaning alone |
| Report → Vendor | `SET_NULL` | Approved reports survive vendor deletion |

## 5.4 Status enums (state machines)

```mermaid
stateDiagram-v2
    direction LR
    state "Document.status" as D {
        [*] --> pending: vendor created
        pending --> uploaded: vendor uploads
        uploaded --> valid: AI completed, no flags
        uploaded --> flagged: AI flagged
        uploaded --> invalid: AI failed / input gate
        flagged --> valid: reviewer approves
        flagged --> invalid: reviewer rejects
        valid --> expired: beat job / metadata expiry
        flagged --> expired
        invalid --> uploaded: re-upload
        expired --> uploaded: re-upload
    }
```

```mermaid
stateDiagram-v2
    direction LR
    state "Report.status" as R {
        [*] --> generated: generate
        generated --> submitted: officer submits
        submitted --> approved: admin approves
        submitted --> returned: admin returns
        returned --> submitted: officer resubmits
    }
```
