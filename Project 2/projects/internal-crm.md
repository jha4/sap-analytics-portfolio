# Internal CRM

A custom CRM covering the full path from first enquiry to running contract, extended with time tracking, leave management and invoicing. Built without a third-party CRM core.

**Stack:** Django 6 · Django REST Framework · Python 3.12 · React 19 · TypeScript (strict) · PostgreSQL · Redis · Celery · OpenAPI

## Platform

- **Single sign-on with Microsoft Entra ID**, no password login
- **Role-based access control, fail-closed:** 7 areas × 4 actions, built-in roles plus custom roles; every endpoint declares its permission code in the OpenAPI schema
- **Audit log** of all write and operational actions, including denied access attempts
- **GDPR features:** data export, deletion with pseudonymisation of the audit log, objection list (Art. 21), restriction of processing (Art. 18), automated retention runs

## Sales

- Leads with **one-step conversion** into company, contact and opportunity
- Opportunities with a configurable stage model, Kanban and table views, line items, weighted value and loss reasons
- Quotes with version history, frozen once sent
- Forecast separated by currency

## Delivery and subscriptions

- Consulting projects with staffing, budget and utilisation reporting
- Subscriptions with booked use cases, an MRR rule and cancellation with notice-period checks
- **Win automation:** a won opportunity creates the subscription, its line items and onboarding tasks in one transaction
- **Renewal radar:** daily job with reminders at 60, 30 and 7 days
- Reports (pipeline, MRR trend, renewals, activities, utilisation), all exportable as CSV
- Account 360 view and permission-filtered full-text search (Cmd/Ctrl + K)

## Team extension: time tracking and leave

- Weekly timesheet grid against projects and internal categories, monthly submission with approval or rejection
- Timesheet PDFs per customer and month with signature block
- Leave requests counted per working day using a holiday calendar, yearly leave balance, approval workflow
- An employee role that only sees the team area

## User interface

- Fully bilingual (German / English), including error messages and accessibility labels
- Light, dark and high-contrast themes via design tokens
- **WCAG 2.1 AA** baseline: full keyboard operation including Kanban moves, focus management, live regions
- **Optimistic locking** on every update, with a "your change vs. current version" comparison instead of silent overwrites

## Quality

- End-to-end acceptance tests mapped one-to-one to the requirements in the technical concept
- Performance tests proving query counts stay constant when data volume doubles
- CI checks that the OpenAPI schema matches the code and that the generated frontend types match the schema
- Every deviation from the concept is registered with an ID that also appears in the code

## What I did

Built the backend and frontend against a written technical concept, including the permission model, GDPR functions, automation jobs, the time-tracking and leave extension, and the test suite.
