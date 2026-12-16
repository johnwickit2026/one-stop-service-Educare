# One-Stop Service Platform (Open Source)

An open-source, multi-tenant **One-Stop Service Platform** built for educational institutions (schools, colleges, universities) and organizations. Institutions can enable only the departments they need—from **34 modular departments** across Academics, Admissions, Exams, HR, Finance, and Campus Operations—and run them from **one unified account** across Web, Mobile (Android & iOS), and Classroom Smart Boards (**Exam Mania**).

> **Project Status:** Architecture, Business Requirements (BRD), and Functional Requirements (FRD) finalized. Currently preparing initial repository scaffolding and Phase 1 pilot implementation.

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

## Documentation in This Repository

| Document | Description |
|---|---|
| [ARCHITECTURE_AND_PLAN.md](./ARCHITECTURE_AND_PLAN.md) | System architecture, DB & scaling strategy, APIs, 34-department feature list, 13-week Phase 1 sprint plan, and governance. |
| [One_Stop_Platform_Architecture_and_Plan_with_diagrams.docx](./One_Stop_Platform_Architecture_and_Plan_with_diagrams.docx) | Word document with rendered architecture, sequence, ERD, and Gantt diagrams. |
| [Client_Overview_One_Stop_Platform.md](./Client_Overview_One_Stop_Platform.md) | Plain-English overview for schools, organizations, and non-technical stakeholders. |
| [Academic_Service_Platform_BRD.docx](./Academic_Service_Platform_BRD.docx) | Business Requirements Document (42 BRs + 34-department catalogue). |
| [Academic_Service_Platform_FRD.docx](./Academic_Service_Platform_FRD.docx) | Functional Requirements Document (pilot workflows W01–W05, acceptance tests AT01–AT09). |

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
