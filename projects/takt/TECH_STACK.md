# TAKT — tech stack

| Layer | Technology |
|---|---|
| Language | TypeScript |
| Front end | React 19, Next.js 16 |
| Back end | Next.js route handlers on Node.js 26 |
| Database | PostgreSQL (CI: 17), `pg` driver, Drizzle ORM, SQL migrations |
| External service | Poster POS API |
| Unit and component tests | Vitest, Testing Library, jsdom, PGlite, Node test runner |
| Browser tests | Playwright, axe-core |
| Load tests (scripts in repo) | autocannon |
| Quality | ESLint, TypeScript compiler, cspell (Ukrainian dictionary), npm audit |
| CI | GitHub Actions |
| Hosting (configured, not deployed) | Render Blueprint |
