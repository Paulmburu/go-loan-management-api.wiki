# Phase 2 Scope — Intermediate

## Phase objective

Evolve the beginner API into a more realistic backend with persistence, cleaner architecture boundaries, richer retrieval flows, and basic middleware.

---

## Problem statement

The Phase 1 API works locally in memory, but it needs durable storage, cleaner separation of concerns, and more realistic request handling to behave like an actual backend service.

---

## Users

### Primary users
- Admin
- Loan Officer

### Main needs in this phase
- retrieve persisted customers and loans
- retrieve specific loans and repayments
- continue repayments after server restarts
- trace requests more clearly
- rely on cleaner backend structure

---

## In scope

### Functional scope
Existing Phase 1 functionality, plus:
- `GET /loans/{id}`
- `GET /customers/{id}/loans`
- `GET /loans/{id}/repayments`

### Technical scope
- repository layer
- Postgres integration
- migrations
- environment-based config
- middleware:
  - logging
  - recovery
  - request ID
- better error handling
- route params

### Data scope
Persist:
- customers
- loans
- repayments

### Business scope
Retain Phase 1 rules and make them work against database-backed storage.

---

## Out of scope

- JWT authentication
- role-based access
- advanced reporting
- idempotency keys
- external payment gateways
- audit log system
- background jobs
- Docker orchestration
- microservices
- event-driven architecture

---

## Deliverables

- Postgres-backed API
- migration files
- repository implementations
- middleware added
- env/config loading
- richer retrieval endpoints
- cleaner package separation

---

## Success criteria

The phase is complete when:
- data persists across restarts
- repository layer is in place
- migrations can create schema successfully
- core endpoints work with Postgres
- new retrieval endpoints work correctly
- middleware logs and recovers requests safely

---

## Milestones

1. Add repository contracts
2. Add Postgres schema and migrations
3. Implement repository methods
4. Wire services to repositories
5. Add config/env loading
6. Add middleware
7. Add richer retrieval endpoints
8. Test persisted flows
9. Cleanup and documentation

---

## Risks

- introducing DB complexity before repository boundaries are clear
- weak schema design
- poor error mapping from DB errors to API responses
- overengineering architecture too early

---

## Exit criteria for moving to Phase 3

Move to Phase 3 only when:
- core flows are persistent and stable
- repository pattern is working
- middleware is in place
- configuration is environment-driven
- retrieval endpoints behave consistently
