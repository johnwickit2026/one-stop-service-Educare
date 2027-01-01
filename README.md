# One-Stop Service Platform (Open Source)

An open-source, multi-tenant **One-Stop Service Platform** built for educational institutions (schools, colleges, universities) and organizations. Institutions can enable only the departments they need—from **34 modular departments** across Academics, Admissions, Exams, HR, Finance, and Campus Operations—and run them from **one unified account** across Web, Mobile (Android & iOS), and Classroom Smart Boards (**Exam Mania**).

> **Project Status:** Architecture, Business Requirements (BRD), Functional Requirements (FRD), AI Hierarchy, and Role-Based School Feature Specifications finalized (stored on the `documentation` branch). Currently preparing initial repository scaffolding and Phase 1 pilot implementation.

---

## Why This Project Exists (The Ecosystem Gap)

Many schools and institutions—especially in emerging markets—rely on fragmented, closed-source, or expensive legacy tools for attendance, class diaries, exams, HR, and accounts. Data is entered repeatedly across disconnected systems, multi-campus visibility is poor, and local language support (English, Bangla, Arabic with RTL) is often missing.

This project aims to provide an **open, modular, security-first alternative** where:
- **Schools and organizations** can self-host or deploy a single department (e.g., *Academics & Diary* or *HR & Leave*) and add more modules without vendor lock-in.
- **Developers and contributors** can build, extend, or customize independent department modules using a clean TypeScript monorepo.

---

## Key Features & Planned Modules

- **Multi-Tenant Core (Shared by All Packages):** Organization workspaces, PostgreSQL Row-Level Security (RLS) isolation, 4-layer deny-by-default RBAC Policy Engine, verified guardian–child links, audit logging, and bulk import/export.
- **34 Modular Departments:**
  - **Academic Services (D03–D11):** Admissions, Registrar, Curriculum, Timetables, Teaching & Worksheets (`W01`), Student Attendance, Exam Office & Digital Board (`W04`), Results, Higher-Ed Advising.
  - **People & Finance (D12–D17):** HR Administration, Time & Leave with pending balance reservations (`W02`), Payroll & Benefits, Automated Evidence-Based KPIs (`W03`), Accounts & Cashier, Finance & Treasury.
  - **Purchasing & Campus (D18–D25):** Procurement, Stores & Fixed Assets, Library, Laboratories, Facilities, Transport, Hostel, Canteen.
  - **Student & Institutional (D26–D34):** Health & Wellbeing, Student Affairs, Reception & Security, Communication & Staff Chat, IT Service Desk, Quality Assurance, Research, Careers & Alumni, Public Website & AI Admissions Desk (`W05`).

---

## Role-Based School Dashboards

Detailed feature specifications for the school pilot cover six role-based dashboards:

- **Teacher Dashboard:** Staff profile & QR contact, monthly attendance calendar, searchable student directory & summaries, student attendance & leave review, personal & class routines, class notes, lesson evaluations, courses & syllabuses, exam schedules, marks entry & comparison, report cards & tabulation sheets, notices/events/resources, multilingual top bar (English, বাংলা, عربي), and AI-assisted workflows (student résumé feedback, competition matching, weekly exam drafting, and photo/prompt class organization).
- **Student Dashboard:** Unified overview of classes, tasks, exams, attendance, results, and notices; a living **student résumé/profile** (academics, ECA, language proficiency, achievements, character, skills) updated through teacher-reviewed feedback; weekly AI-generated exams with disclosed privacy/portal rules; competition recommendations; leave requests; and fee balance / semester enrollment tracking.
- **Parent Dashboard:** Role-protected access limited to linked children; child attendance & leave submissions; routines, courses, and syllabuses; teacher tasks & feedback; exam schedules, marks, and report cards; competition recommendations; staff communication; tuition invoices/payments; and semester enrollment submission & tracking.
- **Client Master Admin Dashboard:** Multi-campus, faculty, department, session, shift, and branding configuration; staff/student/guardian account lifecycle & module/seat entitlements; verified guardian–child linking; time-bound delegated authority; governance meetings & consolidated campus reports; and validated trial data imports with audit logs.
- **Coordinator / Department Admin Dashboard:** Worksheet & classwork review/approval workflows, curriculum mapping & syllabus coverage tracking, conflict-aware routine & substitute allocation, attendance/leave exception resolution, live-balance staff leave approvals, and evidence-based staff KPI scorecards.
- **Exam Controller & Digital Board ("Exam Mania") Dashboard:** Exam sittings, blueprints, accommodations, seating & invigilation rosters; AI/teacher paper & answer-key moderation with version freezing; room-paired live digital countdown board with audio alerts & restart recovery; disruption/retake adjudication; double-marking, moderation & result publication; and post-publication mark recheck/appeal history.

---

## AI Hierarchy, Routing & Safeguards

AI capabilities are structured around task-specialist models with strict application-level governance (**models are never an authorization layer**):

| Model / Role | Responsibility |
|---|---|
| **Opus** | Complex reasoning, multi-step orchestration, student-progress analysis, and competition matching. |
| **Sonnet** | Normal conversational chat, explaining approved school records, and image/document understanding. |
| **Haiku** | Short, well-scoped text tasks (summaries, translations, formatting). |
| **Fable** | Production-issue analysis and engineer-fix verification (does not modify software directly). |
| **ChatGPT** | Document generation, image generation, and formatting tasks. |

**Core Safeguards:**
1. Enforce user role, permissions, and linked-account checks *before* retrieving records or invoking any model.
2. Route requests to the least complex suitable specialist; reserve Opus for multi-step reasoning/orchestration.
3. Treat AI outputs as drafts or recommendations—require staff confirmation before updating official records, routines, or exams.
4. Send only minimum necessary data through school-approved integrations; cite sources and deadlines for web-retrieved competitions.
5. Keep fee calculations, payments, and enrollment submissions inside verified app workflows (AI only explains records).

---

## Architecture & Tech Stack

- **Backend:** **NestJS** (Node.js 20 LTS, TypeScript) — **Modular Monolith** with strict module boundaries and a transactional outbox for cross-department handoffs.
- **Database, Auth, Storage & Realtime:** **Supabase** (PostgreSQL 16 with **RLS**, `pgvector`, Supavisor pooling, Supabase Auth, private Storage buckets, Supabase Realtime).
- **Background Jobs:** **pg-boss** (PostgreSQL-backed queue for notifications, imports, PDF/Excel reports, and AI tasks).
- **Frontend & Mobile:** **React 18 + Vite + TypeScript** (Tailwind CSS, shadcn/ui, TanStack Router/Query, i18next for English, Bangla, and Arabic) packaged for **Android & iOS via Capacitor** (with SQLite offline queue), plus a kiosk route for **Exam Mania** classroom boards. **Next.js** is planned for public SEO portals (D34).

---

## Planned Monorepo Structure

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
│  └─ api-client/      # Generated OpenAPI 3.1 client
├─ supabase/           # SQL migrations, RLS policies, seed scripts
├─ infra/              # docker-compose.yml, Caddyfile, backup scripts
├─ docs/adr/           # Architecture Decision Records
└─ AGENTS.md           # Tenancy, security, and coding standards
```

---

## Documentation

All project specification and planning documents are maintained on the **`documentation`** branch under `Documents/`:

| Document | Description |
|---|---|
| [ARCHITECTURE_AND_PLAN.md](../../blob/documentation/Documents/ARCHITECTURE_AND_PLAN.md) | System architecture, DB & scaling strategy, APIs, 34-department feature list, 13-week Phase 1 sprint plan, and governance. |
| [One_Stop_Platform_Architecture_and_Plan_with_diagrams.docx](../../blob/documentation/Documents/One_Stop_Platform_Architecture_and_Plan_with_diagrams.docx) / [.pdf](../../blob/documentation/Documents/One_Stop_Platform_Architecture_and_Plan_with_diagrams.pdf) | Architecture, sequence, ERD, and Gantt diagrams. |
| [Academic_Service_Platform_BRD.docx](../../blob/documentation/Documents/Academic_Service_Platform_BRD.docx) | Business Requirements Document (42 BRs + 34-department catalogue). |
| [Academic_Service_Platform_FRD.docx](../../blob/documentation/Documents/Academic_Service_Platform_FRD.docx) | Functional Requirements Document (pilot workflows W01–W05, acceptance tests AT01–AT09). |
| [AI_Hierarchy.md](../../blob/documentation/Documents/AI_Hierarchy.md) / [.pdf](../../blob/documentation/Documents/AI_Hierarchy.pdf) | AI model specialist hierarchy, feature-based routing, and governance safeguards. |
| [Sit_one_school/feature.md](../../blob/documentation/Documents/Sit_one_school/feature.md) / [School_Feature_List.pdf](../../blob/documentation/Documents/Sit_one_school/School_Feature_List.pdf) | Detailed feature list across Teacher, Parent, Student, Master Admin, Coordinator, and Exam Controller dashboards. |

---

## Roadmap

1. **Phase 1 — Foundation & Pilot:** Multi-tenant core (tenancy, entitlements, RBAC, RLS, audit), School Pilot (`W01`: Timetable, Attendance, Worksheets, Diary, Guardian Portal), Corporate HR Leave Pilot (`W02`), Capacitor mobile builds, and `AT01`–`AT04` acceptance tests.
2. **Phase 2 — Department Packages:** Admissions (`D03`), HR Lifecycle (`D12`), Staff Chat (`D29`), Accounts (`D16`), Finance (`D17`), Payroll (`D14`), and payment gateways.
3. **Phase 3 — Exams, KPI & AI:** Exam Mania Board App & Results (`D09`, `D10`, `W04`), Automated KPIs (`D15`, `W03`), AI Admissions Agent (`W05`), and Public Website (`D34`).
4. **Phase 4 — Broader Rollout:** Higher Education (`D11`) and Campus Services (`D18`–`D28`, `D31`–`D33`).

---

## Contributing

Contributions are welcome! Once the Phase 1 monorepo is initialized:
1. Fork the repository and create a feature branch from `main`.
2. Follow the tenancy, permission-guard, and testing conventions in `AGENTS.md` (every endpoint must include cross-tenant isolation and role-denial tests).
3. Open a Pull Request describing your changes and linked requirement IDs (e.g., `FR-07.02`).

---

## License

This project is intended to be released under an open-source license (e.g., **MIT** or **Apache-2.0** — to be finalized with the initial code release).
