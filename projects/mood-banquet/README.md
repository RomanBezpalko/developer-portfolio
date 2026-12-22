# MOOD Banquet — landing page with calculator and Telegram lead desk

**Коротко українською:** банкетний сайт ресторану: гість проходить калькулятор і залишає заявку, менеджери отримують її в Telegram, беруть у роботу, фіксують дзвінки та отримують нагадування. Код приватний.

![Calculator walkthrough](../../assets/mood/calculator-walkthrough.gif)

*Recorded on a local copy. Server calls are stubbed and the name and phone number are fictitious.*

| | |
|---|---|
| Status | Working locally; Render deployment configured. The live site was not tested for this portfolio |
| Stack | JavaScript, React 19, Vite, Node.js HTTP server, Telegram Bot API |
| Source | Private repository (access on request) |

## Documents

- [Project overview](PROJECT_OVERVIEW.md)
- [Features](FEATURES.md)
- [Architecture and diagrams](ARCHITECTURE.md)
- [Tech stack](TECH_STACK.md)
- [Testing](TESTING.md)
- [Development process](DEVELOPMENT_PROCESS.md)
- [Limitations](LIMITATIONS.md)

## API examples (local server)

```text
GET  /healthz    -> 200 {"ok":true}
GET  /api/csrf   -> 200 {"ok":true,"token":"<one-time token>"}
POST /api/lead   -> 403 without an Origin header
POST /api/lead   -> 403 with a wrong security token
POST /api/lead   -> 503 when Telegram is not configured
```
