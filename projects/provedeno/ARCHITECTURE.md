# PROVEDENO — architecture

Diagrams are simplified from the code.

## System architecture

```mermaid
flowchart LR
    E[Employee / Owner] <--> TG[Telegram]
    TG -->|webhook| S[PROVEDENO server]
    S -->|Bot API| TG
    S --> DB[(PostgreSQL)]
    S <-->|OAuth, finance API, webhook| P[Poster]
```

## Backend architecture (npm workspaces)

```mermaid
flowchart TB
    server[apps/server<br/>tenants, webhooks, Poster connection,<br/>repositories, operator tools]
    bot[apps/bot<br/>menus, forms, approval cards]
    api[apps/api<br/>request rules, Poster client,<br/>local HTTP API]
    shared[packages/shared<br/>zod schemas, types, texts]
    server --> bot
    server --> api
    api --> shared
    bot --> shared
```

The bot and the rules do not import each other. The bot talks to an interface, which the hosted server implements with direct calls and local mode implements over HTTP.

## Request lifecycle

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> pending: sent
    pending --> approved: approver confirms
    pending --> rejected: approver rejects
    approved --> processing: posting to Poster
    processing --> completed
    completed --> [*]
    rejected --> [*]
    processing --> failed
    failed --> processing: retry or confirm match
    failed --> rejected
    pending --> needs_correction
    needs_correction --> pending
```

The diagram follows the transition table in the code. Additional conditions apply to some steps, for example a check in Poster before a retry.

## Database (ER, main tables)

```mermaid
erDiagram
    tenants ||--o{ users : has
    tenants ||--o| tenant_groups : has
    tenants ||--o| tenant_poster : connects
    tenants ||--o{ tenant_bots : uses
    tenants ||--o{ operations : owns
    operations ||--o{ operation_events : logs
    tenant_bots ||--o{ telegram_updates : queues

    tenants {
        uuid id PK
        text name
        text status
        text access_mode
    }
    users {
        uuid tenant_id PK
        bigint telegram_id PK
        text role
        text status
    }
    operations {
        text id PK
        uuid tenant_id FK
        text status
        text poster_transaction_id
        jsonb record
    }
    operation_events {
        text id PK
        text operation_id FK
        text from_status
        text to_status
    }
    tenant_poster {
        uuid tenant_id PK
        text account UK
        text access_token_enc
    }
    tenant_bots {
        uuid id PK
        bigint telegram_bot_id UK
        text token_enc
    }
    telegram_updates {
        uuid bot_id PK
        bigint update_id PK
        text payload_enc
    }
```

Other tables hold bot session state, one-time linking codes, card copies, an audit log and error events.

## API integration: approval and posting

```mermaid
sequenceDiagram
    participant A as Approver
    participant B as Bot
    participant R as Request rules
    participant D as Database
    participant P as Poster
    A->>B: Confirm
    B->>R: approve and post
    R->>D: pending to approved (only one caller wins)
    R->>D: mark "in flight"
    R->>P: create transaction
    alt success
        P-->>R: transaction id
        R->>D: completed + event
    else error or lost answer
        R->>D: failed
        A->>B: check in Poster / retry
    end
    R-->>B: updated record
```

## Authentication flow

```mermaid
sequenceDiagram
    participant O as Owner
    participant B as Bot
    participant S as Server
    participant P as Poster
    O->>B: Connect Poster
    B-->>O: page opened inside Telegram
    O->>S: Telegram initData (signature verified)
    S-->>O: one-time state cookie, Poster URL
    O->>P: sign in and grant access
    P->>S: callback with code
    S->>S: check state, exchange code
    S->>S: store token encrypted
```

- Telegram webhooks are accepted only with the correct secret header, compared in constant time.
- An update is stored (encrypted) before the server answers 200, so a crash does not lose it.
- Poster webhooks are checked by signature.
- Roles are checked in the request rules, per restaurant.
