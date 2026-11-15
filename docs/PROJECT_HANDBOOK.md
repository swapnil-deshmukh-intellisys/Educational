# Educational / Clarivoo Teacher Dashboard — Project Handbook

> **Repository:** [vaishnavsawant1994-stack/Educational](https://github.com/vaishnavsawant1994-stack/Educational)  
> **Documentation review:** 15 November 2026 · **Scope:** checked-in source and existing documentation, not a fresh end-to-end certification.

## 1. Purpose and intended audience

**Goal:** Frontend prototype for teacher dashboards, class planning, students, MCQs, tests, results and messaging.

**Who this serves:** Teachers, classroom administrators and education product teams.

## 2. Product features and expected journeys

1. Navigate teacher-facing sidebar and dashboard.
2. Present student/class and assessment destinations.
3. Demonstrate profile and recent-activity interfaces.
4. Prototype responsive educational UI.

These are described product areas or repository-supported development paths. See the status and limitations below before claiming live feature completeness.

## 3. Technical architecture and project structure

React/Vite JavaScript app. Manifest is named `clarivoo`; `src/` and `public/` provide UI assets and components.

## 4. Implementation maturity and evidence

Mostly frontend prototype. Some numbers/content are representative; no independently qualified backend or database is established at root.

**Evidence level:** Repository source, current README and available manifest/structure were inspected. No new unit-test run, database migration, browser acceptance, security penetration test, CI re-run or live deployment is implied by this document. Treat older gate reports as date- and commit-specific records.

## 5. Installation, development and validation

`npm install`, `npm run dev`; check compilation using `npm run build` and UI/style issues with `npm run lint`.

Recheck exact commands, package versions and environment variables against the current source. Use disposable credentials and isolated local/test data; never run destructive migrations or seed scripts against an unknown database.

## 6. Security, data and operational boundaries

- Student records and test results are sensitive.
- Do not imply scores, messages or attendance persist unless an API proves it.
- Teacher/admin permissions must be enforced server-side.

For production use additionally verify access control, errors, secrets, backup/recovery, monitoring and relevant legal/privacy responsibilities.

## 7. Recommended next milestones

1. Define staff/student role matrix.
2. Specify assessment entities and grading rules.
3. Implement secure persistence and data permissions.
4. Test real teacher workflows and accessibility.

## 8. Source documents and change policy

- [`README.md`](../README.md)
- [`package.json`](../package.json)
- [`src/`](../src/)

This handbook supplements rather than replaces authoritative specs, security rules and exact-SHA qualification. Update it whenever the application architecture, deployment status, feature contract or project ownership changes.
