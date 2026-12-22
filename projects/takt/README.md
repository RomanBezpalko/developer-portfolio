# TAKT — sales planning for restaurants on Poster data

**Коротко українською:** застосунок усередині адмінпанелі Poster: менеджер задає цілі на місяць, система розподіляє їх по днях і порівнює план із фактом. Багато незалежних акаунтів (закладів) в одній системі. Beta 1.0.0, ще не розгорнуто. Код приватний.

![Sales screen](../../assets/takt/sales.png)

*All screenshots show the real interface with synthetic demo data; the API is stubbed in the browser.*

| | |
|---|---|
| Status | Beta 1.0.0 · not deployed yet |
| Stack | TypeScript, Next.js 16, React 19, PostgreSQL, Drizzle ORM |
| Source | Private repository (access on request) |

## Documents

- [Project overview](PROJECT_OVERVIEW.md)
- [Features](FEATURES.md)
- [Architecture and diagrams](ARCHITECTURE.md)
- [Tech stack](TECH_STACK.md)
- [Testing](TESTING.md)
- [Development process](DEVELOPMENT_PROCESS.md)
- [Limitations](LIMITATIONS.md)

## Running it

The source is private, so there is no public run instruction. In the repository: Node.js 26, PostgreSQL (or an embedded substitute for local work), Poster application credentials in environment variables, then `npm ci`, `npm run db:migrate`, `npm run dev`.

## API example

`POST /api/poster/session` exchanges a one-time Poster code for a session:

```json
{ "code": "<one-time code from Poster>" }
```

```json
{ "sessionToken": "<opaque token>", "expiresAt": "<ISO date>", "user": { "name": "Demo Manager" }, "account": { "name": "Demo Cafe" } }
```

Every other call sends `Authorization: Bearer <token>`. The shape above is taken from the route code; it is an illustration, not a captured response.
