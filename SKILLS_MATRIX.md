# Technical skills matrix

**English** · [Українська](SKILLS_MATRIX.uk.md)

**How to read this.** The matrix records what the *repositories* show, not a personal proficiency level. Much of the code was written by AI agents under my direction, so a technology listed here means "used in a project I ran", not "I can write it unaided". No Junior/Middle/Senior level is derived from the number of technologies.

**Confidence** = how strong the evidence is that the technology is present and working:
**High** — code plus passing automated tests; **Medium** — code or configuration, partly verified; **Low** — little code, unverified.

## 1. Used in substantial projects

| Technology | Project | Evidence | Confidence |
|---|---|---|---|
| TypeScript | TAKT, PROVEDENO | Source code; type check passes in both | High |
| Node.js | TAKT, PROVEDENO, MOOD | Servers, scripts, test runs | High |
| React | TAKT, MOOD | Screens and components; component and browser tests | High |
| Next.js (route handlers) | TAKT | 14 API route files; production build passes | High |
| Vite | MOOD | Build configuration; build passes | High |
| Fastify | PROVEDENO | Webhook server and local HTTP API | High |
| grammY / Telegram Bot API | PROVEDENO | Menus, step-by-step forms, webhooks; test suite with a fake Telegram | High |
| Telegram Bot API (direct HTTP) | MOOD | Lead delivery, manager commands; integration tests with a mock | High |
| PostgreSQL | TAKT, PROVEDENO | Schemas and migrations; TAKT database suites ran on PostgreSQL 16 locally (CI targets 17); PROVEDENO tests use in-memory PGlite | High |
| Drizzle ORM | TAKT | Schema, migrations, queries | High |
| SQL migrations (without ORM) | PROVEDENO | 9 migration files | High |
| zod | PROVEDENO | Shared validation schemas | High |
| Poster POS API | TAKT, PROVEDENO | Sign-in flows, sales reports, financial transactions; tested against fakes | Medium |
| Webhooks and signature checks | PROVEDENO | Telegram secret header, Poster signature; unit tests | High |
| Authentication and authorization | TAKT, PROVEDENO | Sessions, roles, rights checks; unit tests | High |
| Encryption at rest (AES-256-GCM) | TAKT, PROVEDENO, MOOD | Encryption modules and tests | High |
| REST-style HTTP APIs | TAKT, PROVEDENO, MOOD | Route code and tests | High |
| Vitest | TAKT, PROVEDENO | 1,790 and 1,262 passing tests | High |
| Node test runner | TAKT, MOOD | `node --test` suites | High |
| Playwright (incl. axe accessibility checks) | TAKT, MOOD | Browser tests (Chromium run) | High |
| ESLint | TAKT, MOOD | Configuration; passes | High |
| GitHub Actions | TAKT | CI workflow: tests, build, browser matrix, database job | Medium |
| Git, branches, pull requests | TAKT, PROVEDENO, MOOD | History; merged pull requests in MOOD | High |
| Render (Blueprint) | TAKT, PROVEDENO, MOOD | `render.yaml` files; live state not verified | Medium |

## 2. Used in own smaller or experimental projects

| Technology | Project | Evidence | Confidence |
|---|---|---|---|
| Luau / Roblox Studio tooling (Rojo) | Arena game | 206 passing tests for pure logic; not yet checked in Studio | Medium |
| Python (aiogram, aiohttp, pytest) | Tender bot experiment | 113 passing tests on a branch | Medium |
| AI agent workflow (roles, plans, reviews) | TAKT, PROVEDENO, Studio experiments | Agent role files, plans, commit co-authorship | High |

## 3. Introductory evidence only

| Technology | Project | Evidence | Confidence |
|---|---|---|---|
| Java (OOP basics) | Console exercise (2024) | Abstract class, interface, enum; compiles | Low |

## 4. Not confirmed by the repositories

Docker · Kubernetes · cloud platforms (AWS, Azure, GCP) · Redis or message queues · GraphQL · language-model API integration · n8n, Make, Zapier · mobile development · standalone SQL data analysis · English proficiency level · commercial employment experience · work in a development team.
