# MOOD Banquet — architecture

There is no relational database: the server keeps encrypted JSON files on disk, so there is no ER diagram. There are no user accounts on the website, so there is no login flow; manager access is shown below.

## System architecture

```mermaid
flowchart LR
    G[Guest] --> W[React single-page app]
    W -->|POST /api/lead| S[Node.js server]
    S --> F[(Encrypted JSON files)]
    S <-->|Bot API, long polling| TG[Telegram]
    TG <--> M[Managers' group]
    W -.optional.-> GA[Analytics / Ads]
```

## Backend architecture

```mermaid
flowchart TB
    main[server.mjs] --> routes[routes: lead, static files]
    routes --> security[security: token, origin, rate limit, audit log]
    routes --> storage[storage: atomic encrypted writes]
    routes --> delivery[telegram: delivery with retries]
    main --> polling[telegram: polling]
    polling --> leads[lead actions]
    polling --> managers[registration and commands]
    main --> reminders[reminder scheduler]
    main --> retention[retention cleanup]
```

## API integration: from form to Telegram

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    participant F as Storage
    participant T as Telegram
    B->>S: GET /api/csrf
    S-->>B: token
    B->>S: POST /api/lead
    S->>S: origin, token, rate limit, bot checks, validation
    S->>F: save enquiry
    S->>T: send to managers
    alt delivered
        S-->>B: 200
    else Telegram unavailable
        S-->>B: 202, saved and retried later
    end
```

## Manager access flow

```mermaid
sequenceDiagram
    participant M as Manager
    participant Bot
    participant T as Telegram
    M->>Bot: /register
    Bot->>T: is this user in the managers' group?
    T-->>Bot: membership
    Bot->>M: consent, then name and phone
    M->>Bot: data
    Bot->>M: registered, can act on enquiries
```
