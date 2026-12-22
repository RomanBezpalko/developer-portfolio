# TAKT — architecture

Diagrams are simplified from the code and the repository's architecture document. Planning formulas are deliberately left out.

## System architecture

```mermaid
flowchart LR
    U[Manager] --> P[Poster admin panel]
    P -->|iframe| W[TAKT web app<br/>React]
    W -->|HTTPS, bearer token| S[Next.js route handlers]
    S --> DB[(PostgreSQL)]
    S -->|account token| API[Poster API]
```

The browser never calls Poster directly and never receives the Poster token.

## Backend architecture

```mermaid
flowchart TB
    R[Route handlers<br/>app/api] --> A[Auth<br/>sessions, rights re-check, login throttle]
    R --> G[Goals]
    R --> D[Distribution]
    R --> M[Dashboard metrics<br/>pure functions]
    D --> C[Planner core<br/>pure functions]
    G --> PC[Poster client<br/>pagination, validation, aggregation]
    D --> PC
    M --> PC
    A --> DB[(Drizzle + PostgreSQL)]
    G --> DB
    D --> DB
    M --> DB
    PC --> EXT[Poster API]
```

Calculations live in pure modules, separate from HTTP and database code, so they can be tested directly.

## API

| Method and path | Purpose |
|---|---|
| `POST /api/poster/session` | Sign in with a Poster code |
| `GET /api/me`, `GET /api/spots` | Current user; venues of the account |
| `GET /api/goals`, `GET /api/goals/facts` | Goals and last facts |
| `PUT /api/goals/draft`, `POST /api/goals/approve` | Save and approve a goal |
| `GET /api/distribution`, `POST /api/distribution/preview`, `POST /api/distribution` | Daily plan: read, preview, save |
| `GET /api/dashboard/sales`, `GET /api/dashboard/drivers` | Plan–fact and growth |
| `GET /api/health` | Health check |

## Database (ER, key fields only)

```mermaid
erDiagram
    accounts ||--o{ sessions : has
    accounts ||--o{ monthly_goals : has
    accounts ||--o{ plans : has
    accounts ||--o{ fact_days : caches
    plans ||--o{ plan_days : contains

    accounts {
        uuid id PK
        text poster_account_number UK
        text access_token_encrypted
    }
    sessions {
        uuid id PK
        text token_hash UK
        uuid account_id FK
        timestamp expires_at
    }
    monthly_goals {
        uuid id PK
        uuid account_id FK
        int spot_id
        int year
        int month
        int version
        text status
    }
    plans {
        uuid id PK
        uuid account_id FK
        int spot_id
        int version
    }
    plan_days {
        uuid plan_id FK
        date date
        int revenue_plan
        int transactions_plan
    }
    fact_days {
        uuid account_id FK
        int spot_id
        date date
        numeric revenue
        int transactions
    }
```

## Authentication flow

```mermaid
sequenceDiagram
    participant B as Browser (iframe)
    participant S as TAKT server
    participant P as Poster API
    participant D as Database
    B->>S: POST /api/poster/session {code}
    S->>P: exchange code (signed request)
    P-->>S: account token and user
    S->>P: read employee rights
    P-->>S: rights
    alt rights are sufficient
        S->>D: one transaction: account (token encrypted) + session (token hash)
        S-->>B: session token
    else
        S-->>B: 403
    end
    B->>S: API call with bearer token
    S->>D: find session by hash
    S->>P: re-check rights periodically
```

## API integration: reading sales

```mermaid
sequenceDiagram
    participant S as TAKT server
    participant D as Database
    participant P as Poster API
    S->>D: cached closed days
    S->>P: missing days and recent days
    P-->>S: payment report and analytics
    S->>S: validate, aggregate by business date
    S->>D: cache closed days only
```

## Security measures in the code

- Access from Poster employee rights, re-checked during the session.
- Only a hash of the session token is stored; no cookies.
- Poster tokens encrypted with AES-256-GCM.
- Every business query is scoped by the account taken from the session.
- Login rate limiting; framing restricted to Poster with Content-Security-Policy.

These are implemented and unit-tested. The application has not had an external security audit.
