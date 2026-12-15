# Security audit — 2026-12-15

## Previous finding and current disposition

- The 2026-10-11 audit recorded GHSA-vfj7-8cjw-p6xm (CVE-2026-93687) through the development-only ESLint dependency chain.
- GitHub withdrew that advisory on 2026-10-23, stating that it was not a practically exploitable vulnerability: https://github.com/advisories/GHSA-vfj7-8cjw-p6xm
- The previous report that this was an active High-severity residual finding is superseded. Do not downgrade Next.js or eslint-config-next, and do not add an unreviewed dependency fork or override for this withdrawn advisory.

## Verification

GitHub Actions CI now runs the locked install, a full dependency audit (including development dependencies), ESLint, TypeScript, Vitest, and the optimized production build on pushes and pull requests.

The first CI run is pending/in progress at the time of this audit update. Its result must be checked before declaring the current dependency graph and application checks clean.

## Operational safety

Release verification must not start a live automation cycle, create a live Stripe checkout, or send outreach. Keep the persisted scheduler pause state and both automatic provider-action flags unchanged during verification.