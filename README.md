# Aarohi Foundation — Digital Education & Skill Development Platform

> **Education for All · Skills for Life · Opportunities for Everyone**

Aarohi Foundation is planned as a centralized digital platform for education, skill development, student services, career opportunities, and social development across India. This repository is the shared working space for the eight-person development team.

**Project status:** The repository is currently being organised. This README documents the proposed implementation stack and the capabilities described in the Aarohi Foundation Complete Website PRD. The PRD defines requirements, but final providers, costs, deployment, and integrations must be confirmed by the Foundation before production.

## Contents
- [Project goals](#project-goals)
- [Requirements at a glance](#requirements-at-a-glance)
- [Proposed technology stack](#proposed-technology-stack)
- [Architecture](#architecture)
- [Core modules](#core-modules)
- [Repository structure](#repository-structure)
- [Data and API conventions](#data-and-api-conventions)
- [Security and privacy](#security-and-privacy)
- [Testing and quality](#testing-and-quality)
- [Environment configuration](#environment-configuration)
- [Eight-person team workflow](#eight-person-team-workflow)
- [Implementation phases](#implementation-phases)
- [Getting started](#getting-started)
- [Important business rules](#important-business-rules)

## Project goals

Students should be able to find upcoming programs near them, register for eligible programs, learn online or in person, track attendance and progress, take examinations, receive certificates, and explore career opportunities. Foundation staff should manage programs, locations, trainers, centres, payments, communications, reports, and permissions through controlled administrative tools.

The platform should be mobile-first, accessible, responsive, suitable for low-bandwidth users, and initially support English and Hindi.

## Requirements at a glance

Requirements below are drawn from the project PRD:

- **Public website:** Home, About, mission, vision, team, contact, news, events, gallery, student stories, and annual reports.
- **Location-based discovery:** Country → State → District → City/Town → Area/Locality → Training Centre.
- **Programs:** Regular multi-day courses and a separate single-day workshop module, with eligibility, schedule, seats, venue/mode, fees, and registration status.
- **Student journey:** Registration, unique student ID, login, dashboard, program history, learning materials, attendance, progress, payments, examinations, results, certificates, and support.
- **Learning management system (LMS):** Course modules, live-class links, recorded lessons, downloadable notes, assignments, quizzes, practice tests, and completion tracking.
- **Payments:** Disclosed fees, server-side verification, payment states, transaction references, receipts, refunds, and reconciliation.
- **Examinations and certificates:** Admit cards, timed exams, autosave, automatic submission at expiry, evaluation, results, PDF certificates, and QR/unique-ID verification.
- **Career and social development:** Jobs, internships, employers, scholarships, volunteers, women empowerment, rural development, and partners.
- **Operations:** Trainer and centre management, role-based administration, notifications, analytics, exports, audit logs, and helpdesk.
- **Trust and safety:** Privacy notices, consent records, access controls, backups, security monitoring, and relevant policies.

## Proposed technology stack

The PRD specifies required capabilities, but does not mandate every framework or vendor. The following is the **proposed stack for team alignment**, subject to technical review and Foundation approval.

| Layer | Proposed technology | Purpose |
|---|---|---|
| Frontend language | TypeScript | Shared types and safer refactoring |
| Frontend framework | React.js | Component-based user interface |
| Build tooling | Vite | Local development and production bundling |
| Routing | React Router | Public, student, trainer, and admin navigation |
| UI and styling | CSS Modules or organised CSS; reusable accessible components | Responsive layouts and consistent UI |
| Forms and validation | React Hook Form + Zod (proposed) | Form state and input validation |
| Backend runtime | Node.js | Server-side runtime |
| Backend framework | Express.js with TypeScript | REST API, middleware, and business logic |
| API design | REST + JSON; OpenAPI documentation | Predictable frontend/backend integration |
| Database | PostgreSQL | Relational student, program, payment, exam, and certificate records |
| Database access | Prisma ORM | Typed queries, schema management, and migrations |
| Authentication and permissions | Secure authentication + role-based access control (RBAC) | Login and server-side permission enforcement |
| File storage | S3-compatible object storage (provider TBD) | Private uploads, learning files, receipts, and generated PDFs |
| Background jobs | Redis + BullMQ, if required after design review | Retryable notifications, reminders, and document jobs |
| Testing | Vitest, React Testing Library, Supertest, Playwright (proposed) | Unit, component, API, and end-to-end testing |
| Code quality | ESLint, Prettier, TypeScript checks | Consistent code and early error detection |
| Collaboration | Git + GitHub | Branches, pull requests, review, issues, and history |
| Continuous integration | GitHub Actions (proposed) | Automated linting, type checks, and tests |
| Hosting | Provider TBD | Frontend/API hosting, configuration, backups, and monitoring |

### Integrations to decide before implementation

The PRD describes these integration categories, but **the providers have not been finalised**:

- **Payments:** Gateway supporting required payment methods, server-side verification, webhooks, refunds, and reconciliation.
- **Email:** Transactional provider for receipts and course/account notifications.
- **WhatsApp/SMS:** Approved provider/API with opt-in consent, delivery status, and notification logs.
- **AI features:** Provider/model selected only after privacy, cost, quality, and human-review requirements are evaluated.
- **PDF and QR:** Server-side certificate/admit-card PDF generation and a public verification flow that exposes only necessary information.
- **Video/live classes:** Approved links or a selected platform; access should be limited to eligible users where appropriate.

Do not add API keys, credentials, payment secrets, or real student data to the repository. Do not select paid services until budget and approval are confirmed.

## Architecture

~~~
Browser / Mobile Web
        |
        v
React + TypeScript frontend (Vite)
        |
        | HTTPS / REST JSON
        v
Node.js + Express + TypeScript API
        |
        +---- Authentication, RBAC, validation, audit logging
        |
        +---- Prisma ORM ---- PostgreSQL
        |
        +---- Object storage for private files and generated documents
        |
        +---- Optional Redis / BullMQ background workers
        |
        +---- Approved external services
              Payment / Email / WhatsApp-SMS / AI
~~~

**Responsibilities:** The frontend presents information and gathers input. The API enforces permissions and business rules. PostgreSQL is the source of truth for relational records. Object storage holds files and does not replace database records. External service results must be verified server-side where security or payment correctness matters.

## Core modules

| Module | Main responsibilities |
|---|---|
| Public website and content | Home, Foundation information, team, contact, news, events, gallery, reports |
| Locations | Hierarchical locations and training centres; activation/deactivation |
| Programs and workshops | Courses, one-day programs, schedules, eligibility, seats, fees, registration windows |
| Registration and accounts | Student details, declarations, consent, unique IDs, login, profile, program history |
| Student dashboard | Status, schedules, study materials, attendance, payments, exams, certificates |
| LMS | Learning modules, video/class links, notes, assignments, quizzes, progress |
| Payments and refunds | Order creation, gateway verification, transaction status, receipts, refunds, reconciliation |
| Examination and results | Exam eligibility, admit card, question bank, timed exam, autosave, evaluation, results |
| Certificates | Eligibility rules, PDF generation, unique verification ID/QR, public verification |
| Careers and internships | Employers, opportunities, applications, status updates, outcome tracking |
| Scholarships and social impact | Applications, document review, volunteers, women empowerment, rural development |
| Trainers, centres, partners | Applications, verification, assignments, permissions, agreements, renewals |
| Notifications and support | Consent-based messages, templates, delivery logs, helpdesk tickets |
| Administration and reporting | Role-specific dashboards, exports, analytics, audit records, operational controls |

## Repository structure

The repository is being organised with a separate frontend and a planned backend. This is a **target structure**, not proof that all modules have been implemented.

~~~
.
├── frontend/
│   ├── public/                 # Public static files
│   ├── src/
│   │   ├── app/                # App shell and providers
│   │   ├── assets/             # Images, icons, fonts
│   │   ├── components/         # Shared UI components
│   │   ├── pages/              # Pages grouped by domain
│   │   ├── features/           # Domain-level functionality
│   │   ├── hooks/              # Reusable React hooks
│   │   ├── services/           # Frontend API client boundaries
│   │   ├── routes/             # Route definitions and guards
│   │   ├── constants/          # Shared constants
│   │   ├── types/              # TypeScript types
│   │   ├── utils/              # Pure utilities
│   │   ├── styles/             # Global styles and design tokens
│   │   └── i18n/               # English/Hindi resources
│   └── tests/
├── backend/                    # Planned Node.js/Express API
│   ├── src/
│   │   ├── config/             # Environment/service configuration
│   │   ├── common/             # Shared errors and response helpers
│   │   ├── middleware/         # Auth, RBAC, validation, rate limits
│   │   ├── modules/            # Domain modules
│   │   ├── jobs/               # Background jobs, if adopted
│   │   └── app.ts              # Planned API entry
│   ├── prisma/                 # Planned schema and migrations
│   └── tests/
├── docs/                       # Architecture, API, decisions, runbooks
├── .env.example                # Planned safe variable-name template
└── README.md
~~~

The actual repository may not yet contain every path shown. Add files as implementation begins, keep frontend/backend responsibilities separate, and document agreed structural changes.

## Data and API conventions

- Use TypeScript types for API request/response contracts and validate incoming data at runtime.
- Use a consistent JSON response format and predictable error codes/messages.
- Use an API version prefix for public endpoints when appropriate, such as /api/v1.
- Keep business rules in backend services, not only in React components.
- Use PostgreSQL foreign keys, unique constraints, indexes, and transactions where appropriate.
- Use reviewed Prisma migrations for schema changes; do not make undocumented production schema edits.
- Store timestamps consistently (UTC on the server) and display them in the relevant timezone.
- Paginate large lists and apply filtering/sorting on the API where appropriate.
- Document endpoints, permissions, request examples, and error responses in OpenAPI.
- Never trust a payment success screen or uploaded screenshot as proof of payment. Verify gateway status on the server and validate webhook signatures.

## Security and privacy

Security is required throughout development, not just before launch.

- Use HTTPS in deployed environments and secure password hashing; never store plaintext passwords.
- Enforce authentication and server-side role permissions on every protected API.
- Follow least privilege: users access only records and actions needed for their role and location.
- Validate and normalise input on the server; use rate limits and safe error handling.
- Protect sessions/tokens and implement expiry, logout, and appropriate account recovery controls.
- Keep secrets in deployment environment variables or a secret manager; commit only safe placeholders.
- Restrict file type/size, check uploads, use private storage where needed, and use time-limited links for private files.
- Audit sensitive admin, payment, exam, and permission changes without logging passwords, tokens, or unnecessary personal data.
- Record communication consent and candidate-profile sharing consent; define privacy notices and data-retention/deletion workflows.
- Create encrypted backups, monitor failures, and test recovery.
- Add age-appropriate safeguards and parent/guardian consent where required.
- Review privacy, terms, fees, refunds, examination, certificate, grievance, child-protection, and partner policies before launch.
- Do not claim courses or certificates are government-recognised/accredited unless the Foundation holds required authorisation.
- Keep human review for AI-assisted question papers, evaluation support, and other consequential decisions.

The Foundation should obtain appropriate legal review before launch. This README is engineering guidance, not legal advice.

## Testing and quality

Suggested quality gates for each pull request:

1. Formatting and lint checks pass.
2. TypeScript type-check passes.
3. Relevant unit, component, and API tests pass.
4. Critical user workflows receive end-to-end coverage as the application grows.
5. Permissions and invalid inputs are tested, including direct API calls.
6. Payment, exam timer/autosave, certificate verification, and privacy-sensitive flows receive dedicated tests.
7. Responsive layouts, keyboard navigation, accessible labels, loading/empty/error states, and English/Hindi content are checked.
8. Database migrations are reviewed and tested against a development/test database.

Never use real student information or live payment credentials in automated tests.

## Environment configuration

Each developer should maintain local environment files outside Git. Create a safe .env.example containing variable **names only**, never real secrets.

Expected categories (exact names to be finalised):

- Application environment and frontend API base URL
- PostgreSQL connection string
- Authentication/session secrets
- Object storage endpoint, bucket, and credentials
- Payment gateway credentials and webhook secret
- Email and WhatsApp/SMS provider credentials
- Redis connection string, if background workers are adopted
- AI provider configuration, if AI features are approved
- Logging, monitoring, and allowed frontend origins

Never paste secrets into issues, pull requests, screenshots, or source files. Rotate any credential that is accidentally exposed.

## Eight-person team workflow

Suggested ownership to discuss at kickoff; adjust based on each person's skills.

| Workstream | Primary ownership | Coordinate with |
|---|---|---|
| 1. Frontend foundation | React/TypeScript setup, app shell, routing, design system, responsive layout | All frontend modules |
| 2. Public website and content | Home, About, events, news, gallery, reports, language resources | Frontend foundation and content owner |
| 3. Programs and locations | Location filters, course/workshop listings, eligibility, seats, registration states | Backend programs and locations |
| 4. Student accounts and dashboard | Registration forms, profiles, dashboard, student journey | Authentication, API contracts, privacy |
| 5. Backend foundation and security | Express API, validation, auth, RBAC, errors, logs, OpenAPI | All backend modules |
| 6. Database and admin operations | PostgreSQL/Prisma schema, migrations, reports, admin data workflows | Backend foundation and module owners |
| 7. LMS, exams, certificates | Learning progress, attendance, exam workflow, results, PDFs/QR | Student dashboard, database, security |
| 8. Integrations and quality | Payment/notification coordination, automated tests, CI, release checklist | All workstreams; provider approval |

**Shared responsibilities:** Everyone writes tests for their changes, updates documentation, reviews pull requests, protects personal data, and communicates API/schema changes before merging. Assign a release coordinator and a pull-request reviewer; these roles may rotate.

### Git collaboration rules

1. Pull the latest main branch before starting a task.
2. Create a short-lived branch such as feature/program-search, fix/login-validation, or docs/api-conventions.
3. Keep each pull request focused on one feature or fix.
4. Include purpose, screenshots where relevant, tests performed, migration notes, and configuration changes in the PR description.
5. Request at least one teammate review; configure branch protection and required checks when possible.
6. Resolve conflicts carefully. Never commit secrets, build outputs, local databases, or real user data.
7. Use issues to record scope, acceptance criteria, owner, dependencies, and status.
8. Discuss shared API types and database migrations before parallel work depends on them.

Suggested commit prefixes: feat, fix, docs, test, refactor, chore, security.

## Implementation phases

The PRD timeline is indicative, not a guaranteed delivery commitment. Recommended order:

1. **Discovery and design:** Confirm scope, roles, fee rules, policies, content, UI/UX, architecture, and providers.
2. **Foundation website and admin:** Public pages, content management, authentication, permissions, locations, and programs.
3. **Registration and payments:** Eligibility, seats, registration, gateway verification, receipts, and refund workflow.
4. **Student dashboard and LMS:** Profiles, class access, study resources, attendance, and progress.
5. **Examinations and certificates:** Eligibility, admit cards, timed exams, evaluation, results, PDF/QR verification.
6. **Career, social, and partner modules:** Jobs, internships, scholarships, volunteers, centres, and partners.
7. **Quality and launch:** Accessibility, security testing, backup/restore, staff training, monitoring, policies, and acceptance testing.

Complete core requirements before optional enhancements. Mobile apps may be considered after the website stabilises, as the PRD suggests.

## Getting started

The repository is currently a scaffold. Setup commands should be added after frontend/backend package files, dependencies, and environment variables are agreed and committed. Do not assume the application is runnable until those files exist.

1. Read this README and the [frontend structure guide](frontend/README.md).
2. Review the source PRD and agree on module ownership and first-release scope.
3. Agree API conventions, TypeScript configuration, database migration process, branch strategy, and test gates.
4. Create an issue before beginning work that affects shared APIs or database models.

## Important business rules

The PRD describes the fee model below; the Foundation must confirm and approve it before payment implementation.

- Online course tuition: **₹0** under the stated model.
- Student registration: **₹100**.
- Examination: **₹500** when an eligible student opts to take the examination.
- Registration plus examination: **₹600**, excluding any separately disclosed single-day program fee.
- Any workshop fee must be clearly displayed before registration.
- Registration should only be accepted for upcoming programs that are open, subject to eligibility and available seats. Ongoing, completed, cancelled, or closed programs should not accept new registrations unless an authorised admin explicitly reopens registration under defined rules.
- Certificates should only be issued when approved completion and passing criteria are satisfied.
- Scholarship or financial assistance must never be promised before eligibility, funding, and approval are confirmed.

## Project documentation

- [Frontend folder structure and PRD mapping](frontend/README.md)
- Source document: Aarohi_Foundation_Complete_Website_PRD.pdf. Add the PDF to the repository if the team needs it available directly on GitHub.
- Record architecture decisions, API contracts, schema changes, and release steps in repository documentation as those files are created.

---

**Guiding principle:** Build a secure, understandable, maintainable platform that all eight team members can work on confidently. Keep decisions documented, protect student data, and confirm business and integration requirements before production release.
