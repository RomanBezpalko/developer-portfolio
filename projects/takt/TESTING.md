# TAKT — testing

Run on 21 December 2026 on a clean copy of the `main` branch.

| Check | Result |
|---|---|
| `vitest run` (unit and component) | 1,790 passed, 4 skipped (96 files passed, 1 skipped) |
| `node --test` (scripts) | 85 passed |
| Database suites | 899 passed (41 files) on PostgreSQL 16; CI uses 17 |
| Playwright, Chromium only | 126 passed, 9 skipped |
| `tsc --noEmit` | Passed |
| ESLint | Passed |
| `next build` | Passed |
| Spelling (cspell) | No issues |
| `npm audit --omit=dev --audit-level=high` | 0 vulnerabilities |
| Early Poster API proof of concept | 26 passed (with placeholder credentials) |

**Not run:** Firefox, WebKit and mobile WebKit browser projects (configured in CI); load and soak scripts; any test against a live deployment.

The repository also contains a test strategy, test cases, a traceability matrix, smoke and sanity checklists and a defect log.
