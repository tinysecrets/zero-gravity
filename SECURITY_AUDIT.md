# Security audit — 2026-12-15

## Findings and disposition

- The 2026-10-11 audit recorded GHSA-vfj7-8cjw-p6xm (CVE-2026-93687) through the development-only ESLint dependency chain.
- GitHub withdrew that advisory on 2026-10-23, stating that it was not a practically exploitable vulnerability: https://github.com/advisories/GHSA-vfj7-8cjw-p6xm
- The previous report that this was an active High-severity residual finding is superseded.
- The current dependency graph reports **0 vulnerabilities** under a full `npm audit --audit-level=high`, including development dependencies.
- Next.js and `eslint-config-next` are aligned at 16.5.1. Compatible transitive fixes were applied with non-forced `npm audit fix`; no dependency was downgraded and no unreviewed fork or override was added.
- ESLint remains at 9.39.5 because the Next.js ESLint plugins declare peer support through ESLint 9; ESLint 10 produced peer-dependency conflicts and was not retained.

## Verification

Verified locally with Node 22.24.0 after a clean `npm ci`:

- `npm run lint` — passed.
- `npm run typecheck` — passed.
- `npm test` — 19 test files, 232 tests passed.
- `npm run build` — passed with Next.js 16.5.1.
- `npm audit --audit-level=high` — 0 vulnerabilities.

GitHub Actions repeats the locked install, full dependency audit, lint, TypeScript check, tests, and production build on pushes and pull requests. Its result for the maintenance commit must be checked before declaring the GitHub run clean.

## Operational safety

Release verification must not start a live automation cycle, create a live Stripe checkout, or send outreach. Keep the persisted scheduler pause state and both automatic provider-action flags unchanged during verification.
