# One-Stop Service Platform — Architecture, Tech Stack & Execution Plan

**Prepared for:** Senior Technical Review  
**Source Documents:** `Academic_Service_Platform_BRD.docx` (v0.1), `Academic_Service_Platform_FRD.docx` (v0.1), Platform Architecture Diagram  
**Status:** Draft v1.0 — Ready for Sign-off  

---

## 1. Executive Summary

We are building a **multi-tenant SaaS "One-Stop Service Platform"** targeting educational institutions (schools, colleges, universities) and corporate/enterprise clients. Organisations subscribe modularly to only the departments they need (from **34 departments** across Academics, HR, Finance, Procurement, Campus Services, and Student Services) and operate across Web, Mobile (Android & iOS), and Classroom Smart Boards ("Exam Mania") with a single account.

### Confirmed Target Context
- **Year 1 Scale:** ~**100 institutions**, ~**1,000 users per school** (**~100,000 total accounts** across staff, students, and guardians).
- **Team:** **4 experienced developers** leveraging AI-assisted workflows.
- **Hosting:** **Hostinger VPS** (for compute/API) paired with **Supabase** (managed PostgreSQL, Auth, Storage, Realtime) in the same cloud region (Singapore or Mumbai).
- **Client Delivery:** Single **React + Vite** codebase packaged with **Capacitor** for Android & iOS (plus PWA/kiosk mode for classroom boards), and **Next.js** reserved later for public SEO websites (D34).

### Core Architectural Decisions (TL;DR)
1. **Modular Monolith, Not Microservices:** Each of the 34 departments is a strictly isolated module in a single **NestJS** backend with its own PostgreSQL schema. Modules communicate only via public service interfaces and transactional outbox events. Busy modules (Exams, Chat) can be extracted later without rewriting.
2. **One PostgreSQL Database with Row-Level Security (RLS), No Sharding:** 100k users is well within a single well-tuned PostgreSQL instance. Every row carries `tenant_id`, and PostgreSQL RLS enforces isolation at the database layer as a backstop to application guards.
3. **Hostinger VPS + Supabase (Not Hostinger Shared Hosting/DB):** Hostinger shared/cloud plans only offer MySQL/MariaDB, block inbound WebSockets, cap HTTP requests at 120s, and forbid persistent background workers. A **Hostinger KVM 4 VPS** running Docker (`caddy` + `api` + `worker`) paired with **Supabase Pro** gives us managed PostgreSQL, backups, Auth, Storage, and Realtime without needing a dedicated DBA.
4. **One Frontend Codebase via React + Vite + Capacitor:** Avoids maintaining separate web and React Native UI codebases while bundling the app natively (preventing Apple App Store Guideline 4.2 rejections and supporting offline SQLite queues).

---

## 2. System Design & Architecture

### 2.1 High-Level System Architecture

```mermaid
flowchart TB
    subgraph Clients
        WEB["Web App (React + Vite) — Admin, Staff, Guardian Portal"]
        MOB["Android & iOS App (Same React App bundled via Capacitor)"]
        BRD["Board App 'Exam Mania' (Same React App, Kiosk Route)"]
        PUB["Public Website + AI Admissions Chat (Phase 3 / Next.js)"]
    end

    GW["Cloudflare (DNS, TLS, WAF, Load Balancer) + Caddy on Hostinger VPS"]

    subgraph Backend["Hostinger VPS — NestJS Modular Monolith (Docker)"]
        direction TB
        CORE["Core: Tenancy, Entitlements, RBAC Policy Guard, Audit"]
        MODS["Domain Modules: Academics, Admissions, HR, Leave, KPI, Exams, Accounts, Finance... (34)"]
        SHARED["Shared: Workflow/Approvals, Notifications, Files, Reporting, Import/Export"]
    end

    subgraph Async["Async Processing (2nd Container on VPS)"]
        Q["Job Queue (pg-boss in PostgreSQL)"]
        WK["Worker: Notifications, Bulk Imports, PDF/Excel Reports, KPI Calc, AI Jobs, Outbox Relay"]
    end

    subgraph Data["Supabase (Managed, Same Region)"]
        PG[("PostgreSQL 16 + RLS + pgvector + FTS")]
        AUTH[("Supabase Auth (JWT / OTP / MFA)")]
        S3[("Supabase Storage (Private Buckets)")]
        RT[("Supabase Realtime (Broadcast & Presence)")]
    end

    subgraph External
        AI["LLM Provider (Gemini / OpenAI)"]
        SMS["SMS / Email / Push (FCM, Resend, BD SMS Gateway)"]
        PAY["Payment Gateways (SSLCommerz, bKash, Nagad — Phase 2)"]
        DEV["Attendance / Gate Devices"]
    end

    WEB --> GW
    MOB --> GW
    BRD --> GW
    PUB --> GW
    GW --> CORE
    CORE --> MODS
    MODS --> SHARED
    MODS --> PG
    CORE --> AUTH
    SHARED --> S3
    MODS --> RT
    MODS --> Q
    Q --> WK
    WK --> PG
    WK --> AI
    WK --> SMS
    PAY --> GW
    DEV --> GW
```

### 2.2 Request Flow (Every Protected Action)

Every request across Web, Mobile, Board, Exports, and Background Jobs passes through the exact same **4-layer Policy Engine** check (BRD `BR-01`, FRD `S01`):
1. **Identity:** Valid JWT & active user.
2. **Membership:** User belongs to the requested `X-Org-Id` tenant.
3. **Entitlement:** Tenant's active subscription includes the required module/feature.
4. **Role & Scope:** User's role allows the action on the target campus, department, class, or linked child.

```mermaid
sequenceDiagram
    participant C as Client (Web, Mobile, Board)
    participant G as Cloudflare and Caddy
    participant A as Auth Guard (Supabase JWT)
    participant P as Policy Engine
    participant M as Domain Module
    participant DB as PostgreSQL (RLS)
    participant O as Outbox and pg-boss

    C->>G: Request + Bearer JWT + X-Org-Id + Idempotency-Key + If-Match
    G->>A: Verify JWT signature and expiry
    A->>P: Load active membership and roles
    P->>P: Check feature, role, and record scope
    alt Denied
        P-->>C: 403 Forbidden (no private details leaked)
    else Allowed
        P->>M: Execute command
        M->>DB: SET LOCAL app.tenant_id and update with version check
        M->>DB: Insert audit_log and outbox_event (same transaction)
        M-->>C: 200 or 201 with new version
        O->>O: Relay event to Notifications and cross-module handoffs
    end
```

### 2.3 Key Architectural Patterns

| Concern | Design Decision | Why (BRD / FRD Requirement) |
|---|---|---|
| **Deny-by-Default Guardrails** | Every API route must declare `@Feature()` and `@Permission()` decorators, or the NestJS app refuses to boot. `tenant_id` is read only from the verified session, never from the request body. | Prevents accidental cross-tenant leaks or unprotected endpoints (`BR-01`, `AT01`, `AT02`). |
| **Cross-Module Handoffs** | **Transactional Outbox** pattern. Modules never write directly to another module's tables; they emit domain events in the same DB transaction, and the worker delivers them to licensed modules. | Enforces `BR-37` (record ownership) and supports standalone module purchases (`BR-03`–`BR-08`). |
| **Idempotency** | Required `Idempotency-Key` header on all state-changing `POST`/`PUT` requests, stored per tenant in Postgres. | Prevents duplicate seats, leave deductions, receipts, or webhooks on retries (`S02.3`, `S06.1`). |
| **Optimistic Concurrency** | Every mutable table has a `version` integer. Writes send `If-Match: <version>`; stale edits return `409 Conflict` with both versions. | Prevents silent overwrites across laptop and mobile (`S02.2`). |
| **Effective-Dated History** | `audit_log` is append-only. Assignments, transfers, and syllabus/policy versions use `effective_from` / `effective_to` dates. | Preserves historical attendance, KPI evidence, and published results (`D04`, `D10`, `W03`). |
| **Classroom Board Timer** | Server stores an authoritative `end_at` timestamp. The board computes `end_at - serverNow` and re-syncs on reconnect/restart. Answer keys are stripped from board payloads. | Ensures board restarts restore exact remaining time and keys never leak (`BR-20`, `W04`). |
| **Secure Files** | Private Supabase Storage buckets (`tenant/{id}/...`). Downloads use short-lived signed URLs issued only after a Policy Engine check. | A copied link never grants unauthorized access (`BR-01`, `AT02`). |
| **Offline Support (Mobile)** | Capacitor app uses local SQLite for pending actions (attendance, transport boarding, drafts) queued with `Idempotency-Key` and shown as "Pending". | Supports poor connectivity in classrooms and buses (`S02.3`, `D23`). |
| **AI Controls** | Dedicated AI module using `pgvector` filtered by `tenant_id` and `approved_version`. AI executes actions only via staff-authorized commands, with full prompt/response/action logging. | Enforces `BR-35`, `BR-36`, `W04`, `W05`. |

### 2.4 Capacity & Cost Plan (100 Schools / ~100,000 Users)

| Metric | Year 1 Estimate | Handling Strategy |
|---|---|---|
| **Accounts** | ~100k (~10% staff, 40% students, 50% guardians) | Single PostgreSQL instance; tables grow by a few million rows/year. |
| **Peak Concurrent Users** | 5k–15k (morning attendance 8–10 AM, result days) | Stateless API; run 3–4 Node cluster processes on KVM 4. |
| **Peak API Throughput** | ~200–800 req/s | 1× Hostinger KVM 4 initially; add a 2nd VPS behind Cloudflare Load Balancer before first exam/result season for high availability. |
| **Peak DB Writes** | ~100k attendance marks/day (peaks of a few hundred/s) | Postgres handles thousands of writes/s. Batch register updates. |
| **DB Connections** | High process count across API + workers | Connect via **Supavisor (transaction pooling mode)**, never direct DB connections per process. |
| **Realtime Connections** | **Primary cost risk** if 50k guardians stay connected | Open Supabase Realtime **only on active screens** (chat, approval queues, live board, attendance). Use FCM/APNs push notifications for everything else. If Realtime pricing scales poorly, swap to self-hosted Socket.IO. |
| **Storage** | ~100–500 GB/year (worksheets, docs, PDFs) | Supabase Storage; compress images client-side before upload. |

**Estimated Monthly Infrastructure Cost:**
- **Pilot (1–5 schools):** Hostinger KVM 2 (~$10–15) + Supabase Pro ($25) + Cloudflare/Sentry Free = **~$40–60/month** (plus SMS/AI usage).
- **100 Schools (~100k users):** 2× Hostinger KVM 4 (~$30–40) + Supabase Pro + Compute/Storage ($75–200) + Cloudflare LB ($5) + Monitoring ($0–30) = **~$110–275/month** (plus SMS/AI usage).

---

## 3. Tech Stack & Hosting Rationale

### 3.1 Stack Selection

| Layer | Technology | Rationale |
|---|---|---|
| **Language** | **TypeScript** (full-stack) | Shared Zod schemas & generated OpenAPI client across backend, web, and mobile. |
| **App Frontend** | **React 18 + Vite**, TanStack Router, TanStack Query, Tailwind CSS, shadcn/ui, React Hook Form + Zod, i18next | One SPA codebase for Web, Mobile, and Board. Supports Bangla & English in P1, Arabic (RTL) in P2. |
| **Mobile Wrapper** | **Capacitor** (bundled static build + SQLite, Push, Camera, Secure Storage plugins) | Delivers Android & iOS apps from the React codebase without building a second UI in React Native. Bundling assets locally avoids Apple Guideline 4.2 rejection. |
| **Public Website (P3)** | **Next.js** (D34 only) | Reserved strictly for public marketing & school admissions pages where SSR/SEO matter. |
| **Backend API** | **NestJS** (Node.js 20 LTS) | Enforces modular boundaries, dependency injection, and Guards (ideal for deny-by-default RBAC across 34 modules). |
| **ORM & Migrations** | **Drizzle ORM** + raw SQL migrations | Type-safe, lightweight, and works cleanly with PostgreSQL RLS, triggers, and partitioning. |
| **Database** | **Supabase PostgreSQL 16** (with `pgvector` & Supavisor) | Managed backups, point-in-time recovery (PITR), upgrades, and RLS without needing a dedicated DBA. |
| **Auth** | **Supabase Auth** | Handles password hashing, JWTs, refresh rotation, OTP, and admin MFA securely out of the box. |
| **Job Queue** | **pg-boss** (PostgreSQL-backed) | Zero extra infrastructure (no Redis required for Year 1). Runs in a 2nd Docker container on the VPS. |
| **Realtime & Files** | **Supabase Realtime** & **Supabase Storage** | Managed WebSocket broadcast/presence and S3-compatible private file storage. |
| **Reports / Exports** | **ExcelJS** + **Playwright** (HTML-to-PDF in worker) | Generates official report cards, tabulation sheets, and Excel exports with audit headers. |
| **Observability & CI/CD** | **Sentry**, **Better Stack / Uptime Kuma**, **GitHub Actions** | Automated lint, type-check, cross-tenant API tests, Docker build, and VPS deploy. |

### 3.2 Why Not Hostinger Shared DB or Next.js for Everything?
- **Hostinger Shared / Cloud Hosting:** Only supports MySQL/MariaDB (no PostgreSQL RLS or `pgvector`), blocks inbound WebSockets, enforces a 120s HTTP timeout, and disallows background workers. **Hostinger VPS** is viable for compute, paired with **Supabase** for managed Postgres.
- **Next.js as the Backend:** Next.js API routes/Server Actions are poorly suited for persistent workers, bulk imports, PDF rendering, and strict modular monolith boundaries. Separating NestJS (API/Workers) from React (UI) keeps mobile, web, and board clients clean.

### 3.3 Monorepo Structure
```text
one-stop-app/
├─ apps/
│  ├─ web/             # React + Vite (Admin, Staff, Guardian, Board routes)
│  │  ├─ android/      # Capacitor Android project
│  │  └─ ios/          # Capacitor iOS project
│  └─ api/             # NestJS modular monolith + worker entrypoint
│     └─ src/modules/  # core, academics, admissions, hr, leave, kpi, exams, accounts, ...
├─ packages/
│  ├─ shared-types/    # Zod schemas & TypeScript contracts
│  └─ api-client/      # Auto-generated typed client from OpenAPI 3.1
├─ supabase/           # SQL migrations, RLS policies, seed scripts
├─ infra/              # docker-compose.yml, Caddyfile, backup scripts
├─ docs/adr/           # Architecture Decision Records
└─ AGENTS.md           # Mandatory coding, tenancy, & security rules for the team/AI tools
```

---

## 4. Database Design & Scaling Strategy

### 4.1 Database Types Used

| # | Type | Technology | Purpose |
|---|---|---|---|
| 1 | **Primary Relational** | **PostgreSQL 16 (Supabase)** | All transactional data across modules (`core`, `academics`, `hr`, `accounts`, etc.) isolated by schema and protected by RLS. |
| 2 | **Vector Store** | **pgvector** (in Postgres) | Tenant-scoped embeddings for approved classwork (AI quiz drafting) and admissions knowledge bases. |
| 3 | **Full-Text Search** | **Postgres FTS** (`tsvector` + GIN) | Searchable student/staff directories and catalogues, always inheriting RLS tenant isolation. |
| 4 | **Object Storage** | **Supabase Storage (S3)** | Worksheets, attachments, ID photos, generated PDFs/Excel files under `tenant/{id}/...`. |
| 5 | **Audit / Outbox** | **Partitioned Postgres Tables** | Monthly-partitioned append-only `audit_log` and `outbox_events`. |
| 6 | **On-Device Local** | **SQLite (Capacitor) / IndexedDB** | Offline drafts, pending sync queue, and cached board exam session/deadline. |

*Deferred until needed:* **Redis** (only if caching/rate-limiting outgrows Postgres/in-memory), **OpenSearch** (only if FTS lags), **ClickHouse** (only if analytics queries impact OLTP).

### 4.2 Should We Shard the Database?
**No.** Sharding on day one adds severe operational complexity (cross-shard joins, distributed transactions, schema migrations, and debugging overhead) for zero benefit at 100k users.

**Scaling Ladder (move to the next step only when metrics require it):**
1. Proper composite indexes (`(tenant_id, ...)`), query tuning, and **Supavisor** connection pooling.
2. **Table partitioning** by month on high-volume tables (`attendance_marks`, `audit_log`, `outbox_events`).
3. **Read replica** on Supabase for heavy reporting, tabulation sheets, and exports.
4. Vertical compute upgrade on Supabase.
5. **Only at massive scale (thousands of schools):** Shard by `tenant_id` (e.g., Citus) or move enterprise tenants to dedicated DB instances. Because `tenant_id` is on every table, every index, and we use UUIDs with zero cross-tenant joins, sharding later is a data migration, not a rewrite.

### 4.3 Core Platform Data Model

```mermaid
erDiagram
    TENANT ||--o{ SUBSCRIPTION : has
    SUBSCRIPTION ||--o{ TENANT_FEATURE : grants
    FEATURE ||--o{ TENANT_FEATURE : "enabled as"
    TENANT ||--o{ CAMPUS : has
    TENANT ||--o{ MEMBERSHIP : has
    USER ||--o{ MEMBERSHIP : "belongs via"
    MEMBERSHIP ||--o{ ROLE_ASSIGNMENT : has
    ROLE ||--o{ ROLE_ASSIGNMENT : "assigned as"
    ROLE ||--o{ ROLE_PERMISSION : has
    PERMISSION ||--o{ ROLE_PERMISSION : in
    ROLE_ASSIGNMENT }o--|| SCOPE : "limited to"
    USER ||--o{ GUARDIAN_LINK : guardian
    STUDENT ||--o{ GUARDIAN_LINK : child
    TENANT ||--o{ AUDIT_LOG : records
    TENANT ||--o{ OUTBOX_EVENT : emits

    TENANT { uuid id string name string type string status }
    FEATURE { string code string module string depends_on }
    TENANT_FEATURE { uuid tenant_id string feature_code date starts_on date ends_on jsonb limits }
    USER { uuid id string email string phone bool mfa_enabled }
    MEMBERSHIP { uuid id uuid tenant_id uuid user_id string kind string status }
    ROLE_ASSIGNMENT { uuid membership_id uuid role_id uuid scope_id date effective_from date effective_to }
    SCOPE { uuid id string type uuid ref_id }
    GUARDIAN_LINK { uuid guardian_user_id uuid student_id string verified_status date effective_from }
    AUDIT_LOG { uuid id uuid actor_id string action jsonb before jsonb after timestamp at }
```

Every domain table includes: `id (uuid)`, `tenant_id (uuid)`, `version (int)`, `created_by (uuid)`, `created_at`, `updated_at`, plus `effective_from` / `effective_to` where historical tracking applies.

---

## 5. API, Realtime & Event Design

### 5.1 API Conventions
- **Style:** REST + JSON, OpenAPI 3.1, versioned at `/api/v1`.
- **Headers:** `Authorization: Bearer <Supabase JWT>`, `X-Org-Id: <tenant_uuid>`, `Idempotency-Key: <uuid>` (on mutations), `If-Match: <version>` (on updates).
- **Pagination & Errors:** Cursor-based pagination (`?cursor=&limit=`); RFC 7807 `application/problem+json` error responses.
- **Service Tokens:** Scoped tokens for Classroom Boards (paired to a room/sitting) and AI Workers.

### 5.2 Endpoint Catalogue (Core & Pilot Detailed, Later Phases Summarised)

- **Auth & Context** *(Login/MFA/Reset handled by Supabase Auth SDK)*:
  `POST /auth/invitations/{token}/accept` · `GET /me` · `GET /me/memberships` · `POST /me/switch-org` · `GET /me/permissions`
- **Platform Master Admin (`/platform/*`):**
  `CRUD /platform/tenants` · `POST|PATCH /platform/tenants/{id}/subscriptions` · `GET /platform/feature-catalog` · `POST /platform/tenants/{id}/entitlements/preview` · `PUT /platform/tenants/{id}/entitlements` · `POST /platform/tenants/{id}/owner-invitation` · `POST /platform/support-access` · `GET /platform/usage` · `GET /platform/audit`
- **Client Master Admin (`/org/*`):**
  `GET|PATCH /org` · `GET /org/entitlements` · `CRUD /org/campuses|departments|cost-centres` · `CRUD /org/users` · `POST /org/users/invite|import` · `POST /org/users/{id}/deactivate` · `CRUD /org/roles` · `PUT /org/roles/{id}/permissions` · `POST|PATCH /org/role-assignments` · `POST /org/guardian-links/{id}/verify|revoke` · `GET /org/audit`
- **Academics & Teaching (Pilot W01):**
  `CRUD /academics/sessions|classes|sections|subjects|teaching-assignments` · `GET|POST /academics/students` · `POST /academics/students/import` · `GET /academics/timetable` · `GET /me/classes` · `POST /attendance/registers` · `PUT /attendance/registers/{id}/marks` · `POST /attendance/registers/{id}/close` · `POST /attendance/corrections/{id}/approve|reject` · `POST|PATCH /worksheets` · `POST /worksheets/{id}/versions|submit|return|approve|publish` · `GET /worksheets/review-queue` · `CRUD /diary-entries|homework` · `GET /guardian/children` · `GET /guardian/children/{sid}/diary|homework|attendance`
- **HR & Leave (Pilot W02):**
  `GET|POST /hr/employees` · `POST /hr/employees/import` · `CRUD /hr/calendars|leave-types|leave-policies` · `POST /hr/leave-balances/opening` · `GET /me/leave-balances` · `POST /leave/requests/preview` · `GET|POST /leave/requests` · `POST /leave/requests/{id}/approve|reject|return|withdraw|cancel` · `GET /leave/approvals/queue` · `GET /hr/employees/{id}/balance-history`
- **Shared Services:**
  `POST /files/upload-url|complete` · `GET /files/{id}/download-url` · `GET /notifications` · `POST /notifications/{id}/read` · `POST /imports` · `GET /imports/{id}` · `POST /reports/{code}/run` · `GET /jobs/{id}`
- **Later Phases (P2–P4):**
  `/kpi/*` · `/exams/*` · `/board/session` · `/admissions/*` · `/accounts/*` · `/finance/*` · `/payroll/*` · `/procurement/*` · `/chat/*` · `/messages/campaigns/*` · `/ai/*` · `/webhooks/payments/{provider}` · `/webhooks/devices/attendance`

### 5.3 Realtime & Domain Events
- **Supabase Realtime Broadcasts:** `notification.created`, `record.updated`, `board.sitting.state`, `job.completed`, `chat.message`, `presence.update`.
- **Domain Outbox Events:**
  - `admissions.application.accepted` → `registry.learner.created` → `accounts.invoice.generated`
  - `leave.request.approved` → `payroll.unpaid_days.recorded`
  - `worksheet.submitted` → `kpi.evidence.recorded`
  - `procurement.goods.received` → `stores.stock.increased` + `finance.commitment.updated`
  - `accounts.bill.posted` → `finance.actual.recorded`

---

## 6. Feature List (Platform Core + 34 Departments)

**Phases:** **P1** = Foundation & Pilot · **P2** = Department Packages · **P3** = Exams & Automation · **P4** = Broader Rollout

### 6.1 Shared Platform Core (Included in Every Package)
- **P1:** Multi-tenant workspaces & RLS isolation, Platform Master Admin (subscriptions/entitlements/support access), Client Master Admin (campuses/users/roles/delegations), SSO across web/mobile/board + org switcher + admin MFA, verified guardian–child links, audit log, private file storage, notifications (in-app/push/email/SMS), approval engine, bulk import/export (preview/validate/deduplicate), English & Bangla UI, mobile offline queue.
- **P2:** Arabic UI (RTL), Staff Chat (presence, direct/group, offline delivery), cross-module reporting & dashboards.
- **P3:** AI Services layer (tenant-scoped `pgvector` retrieval, usage budgets, action audit log).

### 6.2 34-Department Modular Marketplace

| Group | # | Department | Core Scope | Phase |
|---|---|---|---|---|
| **Platform & Gov** | D01 | Platform Ownership | Client register, licences, usage vs entitlement, renewals | **P1** |
| | D02 | Client Governance | Org chart, delegations, board resolutions, policy acknowledgements | P2 |
| **Academic Services** | D03 | Admissions | Enquiries, applications, interviews, merit/waitlists, seat control, AI desk | P2 (AI: P3) |
| | D04 | Registrar | Learner IDs, enrolment history, transfers, promotions, certificates | P1 (basic), P2 |
| | D05 | Curriculum | Versioned curricula, learning outcomes, teaching allocation, coverage | P2 |
| | D06 | Timetables | Routine builder, conflict checks, substitutions, today/tomorrow cards | **P1** |
| | D07 | Teaching & Learning | My classes, worksheet review (`W01`), class diary, homework, resources | **P1** |
| | D08 | Student Attendance | Daily/period registers, corrections, guardian leave requests, alerts | **P1** |
| | D09 | Exam Office & Board | Item bank, AI paper drafts, board pairing, authoritative timer (`W04`) | P3 |
| | D10 | Assessment & Results | Mark entry, moderation, grading rules, report cards, tabulation, appeals | P3 |
| | D11 | Higher Education | Course registration, prerequisites, waitlists, credits, degree audit | P4 |
| **People & Finance** | D12 | HR Administration | Employee directory, posts, recruitment, onboarding, transfers, exit | P2 (basic: P1) |
| | D13 | Employee Time & Leave | Shifts, calendars, leave wallet, pending reservation (`W02`), approvals | **P1** |
| | D14 | Payroll & Benefits | Salary structures, pay runs, payslips, provident fund, bank files | P2 |
| | D15 | Performance (KPI) | Role scorecards, automated evidence-based KPIs (`W03`), disputes | P3 |
| | D16 | Accounts & Cashier | Fee plans, invoices, receipts, payment gateways, journals, bank recon | P2 |
| | D17 | Finance & Treasury | Budgets, commitments, standalone actuals import, variance, cash forecast | P2 |
| **Purchasing & Campus** | D18 | Procurement | Requisitions, quotations, POs, partial receipts, 3-way match | P4 |
| | D19 | Stores & Fixed Assets | Stock ledger, barcode/QR tags, asset custody, depreciation | P4 |
| | D20 | Library | Catalogue, circulation, reservations, fines, clearance | P4 |
| | D21 | Laboratories | Lab bookings, equipment readiness, consumables, fault logs | P4 |
| | D22 | Facilities | Buildings/rooms, work orders, preventive maintenance, room closures | P4 |
| | D23 | Transport & Fleet | Routes, stops, manifests, offline boarding, guardian alerts | P4 |
| | D24 | Hostel & Residential | Rooms/beds, allocation, roll call, weekend/out-passes | P4 |
| | D25 | Food & Canteen | Menus, meal entitlements, meal cards, waste reconciliation | P4 |
| **Student & Inst.** | D26 | Health & Wellbeing | Clinic visits, confidential counselling/safeguarding records | P4 |
| | D27 | Student Affairs | Clubs, events, behaviour, scholarships & fee concessions | P4 |
| | D28 | Reception & Security | Visitors, badges, pickup authorisation, early release, incidents | P4 |
| | D29 | Communication | Notices, campaigns, templates, family portal, feedback | P1 (notices), P2 |
| | D30 | IT Service Desk | Support tickets, device pairing, access reviews, integration retries | P2 |
| | D31 | Quality Assurance | Standards, evidence requests, audits, corrective actions | P4 |
| | D32 | Research | Grants, projects, contributor honoraria, publications | P4 |
| | D33 | Careers & Alumni | Internships, placements, employer evaluations, alumni | P4 |
| | D34 | Public Website | Public pages, intake notices, campaign leads, AI knowledge base | P3 |

---

## 7. Execution & Team Plan

### 7.1 Phased Delivery Roadmap

```mermaid
gantt
    title Delivery Roadmap (4-Developer Team)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Phase 1: Foundation & Pilot
    Monorepo, Core Tenancy, Auth, RLS & Guardrails :p1a, 2027-01-01, 4w
    School Pilot W01 (Timetable, Attendance, Worksheets, Diary) :p1b, after p1a, 6w
    Company Pilot W02 (HR Employees, Calendars, Leave Reservation) :p1c, after p1a, 5w
    Capacitor Mobile Packaging, AT01-AT04 & Pilot UAT :p1d, after p1b, 3w

    section Phase 2: Department Packages
    Admissions (D03), HR Lifecycle (D12), Staff Chat (D29) :p2a, after p1d, 6w
    Accounts (D16), Finance (D17), Payroll (D14) & Gateways :p2b, after p2a, 8w

    section Phase 3: Exams, KPI & AI
    Exam Mania Board App & Results (D09, D10, W04) :p3a, after p2b, 6w
    Automated KPIs (D15, W03) & AI Admissions Agent (W05, D34) :p3b, after p3a, 5w

    section Phase 4: Broader Rollout
    Higher Ed (D11) & Campus Services (D18-D28, D31-D33) :p4a, after p3b, 12w
```

### 7.2 Phase 1 (Pilot) Sprint Breakdown (~13 Weeks)

- **Weeks 1–4 — Foundation & Security Core:**
  - Monorepo (`pnpm` + Turborepo), Docker Compose (`caddy`, `api`, `worker`), CI/CD (GitHub Actions + cross-tenant test gate).
  - Supabase setup: Auth, Storage, Core schema (`tenants`, `subscriptions`, `features`, `users`, `memberships`, `roles`, `scopes`, `guardian_links`, `audit_log`, `outbox_events`), and RLS policies.
  - NestJS Policy Engine (`@Feature()`, `@Permission()`), `Idempotency-Key` middleware, optimistic locking, `pg-boss` worker setup.
  - Platform Master Admin & Client Master Admin UIs.
- **Weeks 5–10 — Parallel Vertical Slices (W01 + W02):**
  - **Track A (School Pilot W01):** Sessions/classes/sections, teacher assignments, basic timetable & today/tomorrow cards, student attendance register & corrections, worksheet draft → review → approve → publish workflow, class diary, guardian child-switcher portal.
  - **Track B (Corporate Pilot W02):** Employee directory & bulk CSV import, working calendars, leave types/policies, opening balances, leave request preview, atomic reservation on pending leave, approval/rejection/cancellation flows.
  - **Shared:** In-app/push/email/SMS notifications, signed file uploads/downloads, English & Bangla i18n.
- **Weeks 11–13 — Mobile Packaging, Hardening & Pilot Sign-off:**
  - Capacitor Android & iOS builds with offline SQLite sync queue and FCM push.
  - Execute FRD Acceptance Tests **AT01** (Licences), **AT02** (Cross-tenant privacy), **AT03** (Worksheet/stale edit), **AT04** (HR-only leave idempotency).
  - Deploy to Hostinger VPS + Supabase Pro and onboard pilot school + pilot HR company.

### 7.3 Team Ownership & Engineering Governance (4 Developers)

| Role | Primary Ownership | Mandatory Review Gate |
|---|---|---|
| **Dev A** | **Platform Core & Security:** Tenancy, entitlements, Policy Engine, RLS policies, Supabase Auth integration, audit log | Must review **every PR** touching auth, tenancy, permissions, or SQL migrations |
| **Dev B** | **Frontend & Mobile:** React + Vite architecture, shadcn/ui design system, Capacitor (Android/iOS), offline SQLite queue, Board app | Must review all UI patterns, shared components, and mobile store builds |
| **Dev C** | **Academic Modules:** Registrar, timetable, attendance, worksheets, diary, and later Exams/Results | Owns academic domain integrity and `W01`/`W04` workflows |
| **Dev D** | **HR, Finance & Infra:** Employees, leave, later Payroll/Accounts/Finance; Hostinger VPS, Docker, CI/CD, backups & monitoring | Must review money/balance logic, deployment scripts, and backup restore drills |

**Governance Rules:**
1. Branch protection on `main` — zero direct pushes. Every PR requires ≥1 approval (and **Dev A + 1** for security/migrations/money).
2. Automated **cross-tenant isolation tests** and **permission-denial tests** must pass in CI before merge.
3. Architecture decisions logged as short ADRs in `docs/adr/`.

### 7.4 Top Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| **Scope creep (34 modules)** | Delays launch indefinitely | Strictly lock Phase 1 to Core + `W01` + `W02`. Keep payments, payroll, and AI out of Phase 1. |
| **Cross-tenant data leak** | Fatal loss of trust & legal exposure | Enforce RLS in PostgreSQL + deny-by-default NestJS guards + automated `AT01`/`AT02` tests in CI. |
| **Realtime connection costs at 100k users** | Unexpected Supabase bill | Subscribe to Realtime only on active screens; use push notifications for background alerts. |
| **Single VPS outage on exam/result day** | All 100 schools offline | Add a 2nd Hostinger VPS behind Cloudflare Load Balancer before exam/result season; test automated DB restores monthly. |
| **Hardware/audio surprises on Smart Boards** | Exam timer fails in classroom | Test the Board app (`AT06`) on the actual pilot smart-board hardware before committing to Phase 3. |

---

## 8. Senior Review & Sign-Off Checklist

Before we scaffold the repository, please confirm:
- [ ] **Architecture Approval:** Modular monolith (NestJS) + Hostinger VPS + Supabase PostgreSQL (no sharding) + React/Vite/Capacitor.
- [ ] **Phase 1 Scope Lock:** Core platform + School Pilot (`W01`) + Corporate HR Leave Pilot (`W02`).
- [ ] **Team Assignment:** Map the 4 developers to **Dev A, Dev B, Dev C, Dev D**.
- [ ] **Data Residency:** Confirm Singapore or Mumbai is acceptable for Supabase & Hostinger VPS (no legal requirement to host inside Bangladesh).
- [ ] **Pilot Hardware & Clients:** Confirm the pilot school, pilot HR company, and target classroom board OS/model.
