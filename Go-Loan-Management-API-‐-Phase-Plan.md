# Go Loan Management API - Phase Plan

## Overview

The project is divided into **3 main phases**:

1. **Phase 1 — Beginner / Foundation**
2. **Phase 2 — Intermediate**
3. **Phase 3 — Advanced**

These phases move from a simple in-memory learning API to a more production-style Go backend.

---

## Phase 1 — Beginner / Foundation

### Goal
Build the first working end-to-end version of the API while learning Go backend basics.

### Focus areas
- Go syntax in real backend code
- structs, slices, maps, functions, methods
- handlers and JSON
- service layer basics
- in-memory storage
- validation and basic business rules

### Main endpoints
- `GET /health`
- `POST /customers`
- `POST /loans`
- `GET /loans`
- `POST /repayments`
- `GET /loans/{id}/balance`

### Outcome
A complete local API that can:
- create customers
- create loans
- record repayments
- calculate outstanding balances
- update loan status to `paid` when fully settled

---

## Phase 2 — Intermediate

### Goal
Refactor the beginner version into a more realistic backend with persistence and cleaner boundaries.

### Focus areas
- repository layer
- Postgres
- migrations
- route params and richer CRUD
- middleware
- config/env setup
- better error handling

### Main additions
- `GET /loans/{id}`
- `GET /customers/{id}/loans`
- `GET /loans/{id}/repayments`
- Postgres-backed storage
- request logging and recovery middleware

### Outcome
A structured Go backend with persistent data and clearer architecture boundaries.

---

## Phase 3 — Advanced

### Goal
Make the API closer to a real production service.

### Focus areas
- authentication
- JWT
- role-based access
- transactions
- request IDs
- testing
- logging
- stronger domain rules
- cleaner architecture / DDD-lite

### Main additions
- login/auth endpoints
- protected routes
- transactional repayment processing
- audit-ready design
- robust test coverage

### Outcome
A more production-like loan backend with security, reliability, and maintainability.

---

## Delivery view

### Strategic phases
- Phase 1 — Beginner / Foundation
- Phase 2 — Intermediate
- Phase 3 — Advanced

### Possible implementation milestones
1. Foundation
2. Customers
3. Loans
4. Repayments
5. Polish

---

## Recommended execution order

1. Finish Phase 1 completely
2. Move storage to Postgres in Phase 2
3. Add auth, transactions, and stronger testing in Phase 3
