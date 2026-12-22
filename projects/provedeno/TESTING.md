# PROVEDENO — testing

Run on 21 December 2026 on a clean copy of the `master` branch.

| Check | Result |
|---|---|
| Vitest | 1,262 passed (91 files) |
| Type check | Passed |
| Build | Passed |
| `npm audit --audit-level=high` | 0 vulnerabilities |
| Local API smoke check (health, auth, validation, create) | Behaved as expected |
| Lint | Not configured in the project |

**Not run:** tests against real Telegram or Poster; checks of the live deployment. The repository has a manual test checklist for those; its results are not reported here.

Tests use an in-memory PostgreSQL (PGlite) and a fake Telegram, so they do not prove behaviour of the real services.
