# Phase 3 Scope - Advanced

## Phase objective

Make the API more production-like by adding authentication, stronger reliability, testing, transactional integrity, and cleaner domain boundaries.

---

## Problem statement

The system has core functionality and persistence, but it still lacks security, stronger safety guarantees, structured observability, and test coverage expected in a more mature backend.

---

## Users

### Primary users
- Admin
- Loan Officer
- Customer (optional read-only or limited access, depending on final implementation)

### Main needs in this phase
- secure access to the API
- controlled permissions by role
- safe repayment processing
- improved reliability and maintainability
- stronger confidence through testing

---

## In scope

### Functional scope
Existing Phase 1 and Phase 2 functionality, plus:
- auth/login flow
- protected endpoints
- role-aware access decisions
- safer repayment processing
- audit-friendly response and logging patterns

### Technical scope
- JWT authentication
- password hashing
- auth middleware
- role-based access control
- transactional repayment processing
- request IDs
- structured logging
- unit tests
- handler tests
- cleaner error design
- stronger domain logic
- optional DDD-lite refinements

### Domain scope
Rules such as:
- only allowed roles can create loans
- only active loans can accept repayments
- repayment cannot exceed outstanding amount
- fully repaid loans transition to `paid`
- failed repayment writes do not leave partial updates

---

## Out of scope

- full microservices split
- Kafka/event streaming
- CQRS/event sourcing
- Kubernetes
- multi-tenant architecture
- advanced BI/reporting stack
- full notification platform

---

## Deliverables

- auth endpoints and middleware
- protected API routes
- role-based permissions
- transactional repayment flow
- test coverage for critical paths
- structured logging and request tracing
- cleaner service/domain boundaries

---

## Success criteria

The phase is complete when:
- authenticated access works correctly
- protected endpoints reject unauthorized access
- repayment processing is transaction-safe
- critical business rules are covered by tests
- logs and request IDs improve traceability
- service logic is easier to maintain and reason about

---

## Milestones

1. Add user/auth model
2. Add password hashing
3. Add login/auth endpoints
4. Protect routes with JWT
5. Add roles/permissions
6. Add transaction-safe repayment flow
7. Add tests for critical paths
8. Improve logging and tracing
9. Cleanup and architecture refinement

---

## Risks

- adding security without clear role rules
- weak transaction design around repayments
- insufficient test coverage on critical financial flows
- overcomplicating architecture with advanced patterns too soon

---

## Exit criteria

This phase is complete when:
- authentication and authorization are stable
- repayment flow is safe and tested
- logs and request tracing are useful
- the API is maintainable enough for further feature growth
