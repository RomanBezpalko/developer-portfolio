# PROVEDENO — tech stack

| Layer | Technology |
|---|---|
| Language | TypeScript (strict, ESM) |
| Runtime | Node.js 26, run with `tsx` |
| Structure | npm workspaces |
| Telegram | grammY |
| HTTP | Fastify 5 (the local API also uses JWT sessions) |
| Database | PostgreSQL with `postgres` driver, plain SQL migrations |
| Validation | zod |
| Security | AES-256-GCM, HMAC verification, log redaction |
| External services | Telegram Bot API, Poster POS API |
| Tests | Vitest, PGlite, a fake Telegram |
| Hosting | Render Blueprint |

An earlier web mini-app (React, Vite) is archived in the repository and is not part of the product.
