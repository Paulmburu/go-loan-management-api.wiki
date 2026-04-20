# Phase 1 Scope — Beginner / Foundation

## Phase objective

Build the first working version of the Go Loan Management API using in-memory storage while learning core backend concepts in Go.

---

## Problem statement

Build a Go backend API that allows staff to:
- register customers
- create loans
- record repayments
- view loan balances

This phase is focused on learning and a complete local end-to-end flow, not production readiness.

---

## Users

### Primary users
- Admin
- Loan Officer

### What they need to do
- create customer records
- create loans for customers
- record repayments
- view all loans
- view outstanding loan balance

---

## In scope

### Core entities
- Customer
- Loan
- Repayment

### Functional scope
- `GET /health`
- `POST /customers`
- `POST /loans`
- `GET /loans`
- `POST /repayments`
- `GET /loans/{id}/balance`

### Technical scope
- Go
- `net/http`
- JSON request/response
- in-memory storage
- handler + service + model + store structure

### Business rules
- customer must exist before loan creation
- principal amount must be greater than zero
- interest rate must not be negative
- repayment amount must be greater than zero
- repayment cannot exceed outstanding balance
- loan becomes `paid` when outstanding balance reaches zero

---

## Out of scope

- authentication
- authorization / RBAC
- Postgres
- migrations
- middleware beyond minimal basics
- notifications
- penalties
- overdue scheduling
- dashboard/UI
- external payment integrations
- PDF statements
- reporting

---

## Deliverables

- running local API
- project structure created
- in-memory storage working
- endpoints documented
- sample requests via curl or Postman
- balance calculation working
- loan status updates working

---

## Success criteria

The phase is complete when:
- server starts successfully
- all defined endpoints work
- invalid requests return safe errors
- repayment updates outstanding balance correctly
- full repayment changes loan status to `paid`

---

## Milestones

1. Project structure
2. Models
3. Health endpoint
4. Customer creation
5. Loan creation
6. Loan listing
7. Repayment recording
8. Balance lookup
9. Final cleanup

---

## Risks

- mixing handler and service logic
- adding too much complexity too early
- unclear loan calculation rules
- trying to add database before core API works

---

## Exit criteria for moving to Phase 2

Move to Phase 2 only when:
- Phase 1 endpoints are stable
- code structure is understandable
- core business rules work correctly
- in-memory flow is complete end to end
