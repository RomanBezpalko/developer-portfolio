# PROVEDENO — expense approval bot for restaurants on Poster

**Коротко українською:** співробітник подає заявку на витрату, дохід чи переказ прямо в Telegram-групі, власник або адміністратор перевіряє її, і лише після погодження операція записується у Poster. Один сервіс для багатьох закладів. Beta 1.3.5. Код приватний.

<img src="../../assets/provedeno/owner-card.png" alt="Approval card" width="360">

*Screenshots come from the project's own user guide; personal data is covered with solid blocks.*

| | |
|---|---|
| Status | Beta 1.3.5 · deployment configured on Render; live state not verified for this portfolio |
| Stack | TypeScript, Node.js, grammY, Fastify, PostgreSQL, zod |
| Source | Private repository (access on request) |

## Documents

- [Project overview](PROJECT_OVERVIEW.md)
- [Features](FEATURES.md)
- [Architecture and diagrams](ARCHITECTURE.md)
- [Tech stack](TECH_STACK.md)
- [Testing](TESTING.md)
- [Development process](DEVELOPMENT_PROCESS.md)
- [Limitations](LIMITATIONS.md)

## API example (local development API, demo data)

Create an expense request (the internal token and user id headers are omitted here):

```http
POST /api/v1/operations
```

```json
{ "operationType": "expense", "amountMinor": 15000, "operationDate": "2026-12-20",
  "categoryId": "demo-supplies", "accountId": "demo-cash", "comment": "Demo: napkins" }
```

Response: `201`, status `pending`. A request without credentials gets `401`; an invalid body gets `400 invalid_operation` with the list of failed fields.

Amounts are integers in kopiykas, so no floating-point rounding is involved.
