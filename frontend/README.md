# Frontend Directory Structure

Proposed frontend organisation based only on the Aarohi Foundation Complete Website PRD.

## Planned application structure

```text
frontend/
├── public/
│   ├── images/
│   ├── icons/
│   └── documents/
├── src/
│   ├── app/                 # App shell, route definitions and providers
│   ├── assets/              # Local images, icons and fonts
│   ├── components/
│   │   ├── common/          # Shared layout, buttons, forms and status labels
│   │   ├── layout/          # Header, navigation, footer and page shell
│   │   └── feedback/        # Loading, empty, error and confirmation states
│   ├── pages/
│   │   ├── public/          # Home, About, Mission, Vision, Team, Contact
│   │   ├── programs/        # Location search, regular courses, workshops, details
│   │   ├── registration/    # Student registration and fee disclosure
│   │   ├── auth/            # Student and authorised staff sign-in screens
│   │   ├── student/         # Student dashboard, profile and program history
│   │   ├── learning/        # LMS, classes, materials, assignments and progress
│   │   ├── payments/        # Payment status, receipts and refund status
│   │   ├── examinations/    # Exam registration, admit card, exam and results
│   │   ├── certificates/    # Certificate list and public verification
│   │   ├── careers/         # Jobs, internships, applications and employers
│   │   ├── scholarships/    # Scholarship applications and status
│   │   ├── social-impact/   # Women empowerment, rural development and volunteers
│   │   ├── partners/        # Trainer, centre and partner information/applications
│   │   ├── events/          # Events, news, gallery, stories and reports
│   │   ├── support/         # Helpdesk, tickets, feedback and AI help entry
│   │   └── admin/           # Admin dashboard and management screens
│   ├── features/            # Feature-level UI grouped by domain
│   ├── hooks/               # Reusable UI hooks
│   ├── services/             # Future API client boundaries; no API implemented
│   ├── routes/               # Route guards and route grouping
│   ├── constants/            # Navigation, labels and status constants
│   ├── types/                # Shared frontend types/interfaces
│   ├── utils/                # Pure frontend utilities
│   ├── styles/               # Global styles, tokens and responsive rules
│   └── i18n/                 # Hindi and English language resources
└── tests/
    ├── components/
    ├── pages/
    └── accessibility/
```

## PRD mapping

- Public website: Foundation introduction, About, Mission/Vision, team, contact, news, events, gallery and annual reports.
- Programs: country/state/district/city/area/centre filters, regular courses, single-day workshops, eligibility, seats and registration status.
- Student journey: registration, student account, dashboard, learning materials, attendance, payments, examinations, results and certificates.
- Career and social development: jobs, internships, employers, scholarships, volunteers, women empowerment, rural development and partners.
- Operations: role-based admin areas, trainer/centre management, communications, reports and support.
- Cross-cutting: responsive/mobile-first layouts, accessible components, Hindi/English language structure, privacy/consent and policy pages.

## Scope boundary

This is a folder and architecture scaffold only. It intentionally contains no finished UI, routing implementation, backend, database, payment gateway, authentication, LMS logic, AI integration or live API connections. Build and integration choices remain subject to technical discovery and Foundation approval, as stated in the PRD.
