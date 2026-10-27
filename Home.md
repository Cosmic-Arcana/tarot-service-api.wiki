# tarot-service-api

Cosmic Arcana tarot service (NestJS): the write side of spreads. Owns the spread aggregate and announces spread.created through a transactional outbox, atomically with the write.

## Where it sits

Read from the compose files that start the application for validation.

```mermaid
flowchart LR
  ai_service_api[ai-service-api]
  cosmic_arcana_storefront[cosmic-arcana-storefront]
  history_service_api[history-service-api]
  redis[(redis)]:::store
  tarot_db[(tarot-db)]:::store
  tarot_service_api[tarot-service-api]
  cosmic_arcana_storefront -->|HTTP| tarot_service_api
  history_service_api -->|HTTP| tarot_service_api
  tarot_service_api -->|TCP| ai_service_api
  tarot_service_api -->|Redis| redis
  tarot_service_api -->|SQL| tarot_db
  classDef store fill:#eef2ff,stroke:#6366f1;
  classDef external stroke-dasharray: 4 3;
```

### Calls

- [ai-service-api](https://github.com/Cosmic-Arcana/ai-service-api/wiki) over TCP
- `redis` over Redis
- `tarot-db` over SQL

### Called by

- [cosmic-arcana-storefront](https://github.com/Cosmic-Arcana/cosmic-arcana-storefront/wiki) over HTTP
- [history-service-api](https://github.com/Cosmic-Arcana/history-service-api/wiki) over HTTP

## Contracts

- Depends on [cosmic-arcana-sdk](https://github.com/Cosmic-Arcana/cosmic-arcana-sdk/wiki), asking for `^0.1.0` (runtime)

## Security and dependencies

Open Dependabot alerts: 2 critical, 3 high, 3 medium, 1 low.
Packages in GitHub's dependency graph: 849.

- [Security policy](https://github.com/Cosmic-Arcana/tarot-service-api/security/policy)
- [Dependabot alerts](https://github.com/Cosmic-Arcana/tarot-service-api/security/dependabot)
- [Dependency graph](https://github.com/Cosmic-Arcana/tarot-service-api/network/dependencies)

Generated from the repositories by `npm run wiki` in [cosmic-arcana-infrastructure](https://github.com/Cosmic-Arcana/cosmic-arcana-infrastructure/wiki); edits made here are overwritten.
