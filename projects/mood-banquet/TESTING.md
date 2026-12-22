# MOOD Banquet — testing

Run on 21 December 2026 on a clean copy of the `main` branch.

| Check | Result |
|---|---|
| Unit, integration and security tests (`node --test`) | 96 of 96 passed, after a production build and refreshing image file timestamps |
| ESLint | Passed |
| Production build | Passed |
| Playwright, four Chromium screen sizes | 45 passed, 3 skipped (video recording switched off) |
| Dependency audit | **Not clean** at the time of the run; an update is pending |

Two things to know about the tests: several of them need the build to exist first, and one compares image file timestamps, so a fresh clone fails it until the files are refreshed.

**Not run:** visual comparison tests; tests against real Telegram; tests of the live site.
