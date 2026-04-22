# Go Loan Management API — Full Phase 2 Guide

This document combines the full guided build for the project across the completed work so far, including:
- Phase 1 foundation
- Phase 1 improvements
- Phase 2 persistence and middleware
- commands, code snippets, migrations, and README-level setup details

---

# Project overview

A Go backend project for learning backend fundamentals through a loan management domain.

The API supports:
- customers
- loans
- repayments
- loan balances
- request logging
- request IDs
- panic recovery
- Postgres persistence

Project phases:
- Phase 1: beginner / foundation
- Phase 2: intermediate / persistence + middleware
- Phase 3: advanced / auth + testing + stronger architecture

---

# Recommended repo name

```text
go-loan-management-api
```

---

# High-level architecture

```text
request -> middleware -> handler -> service -> repository -> Postgres -> response
```

Responsibilities:
- handler: HTTP request/response logic
- service: business rules
- repository: database access
- middleware: cross-cutting concerns
- response: consistent JSON API formatting

---

# Phase 1 — Beginner / Foundation

## What Phase 1 is for

Phase 1 is about building the first complete working version of the Loan Management API using:
- Go basics in real backend code
- `net/http`
- JSON request/response
- structs, slices, maps, functions, methods
- simple layering:
  - handler
  - service
  - model
  - store

The goal is not production readiness. The goal is to understand the backend flow clearly:

```text
request -> handler -> service -> store -> response
```

## Phase 1 target endpoints

- `GET /health`
- `POST /customers`
- `GET /customers`
- `POST /loans`
- `GET /loans`
- `POST /repayments`
- `GET /loans/{id}/balance`

---

## Phase 1 folder structure

```text
go-loan-management-api/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── handler/
│   │   ├── health_handler.go
│   │   ├── customer_handler.go
│   │   ├── loan_handler.go
│   │   └── repayment_handler.go
│   ├── service/
│   │   ├── customer_service.go
│   │   ├── loan_service.go
│   │   └── repayment_service.go
│   ├── model/
│   │   ├── customer.go
│   │   ├── loan.go
│   │   └── repayment.go
│   └── store/
│       └── memory_store.go
├── go.mod
└── README.md
```

---

## Phase 1 project creation commands

```bash
mkdir -p go-loan-management-api
cd go-loan-management-api
go mod init go-loan-management-api

mkdir -p cmd/api
mkdir -p internal/handler
mkdir -p internal/service
mkdir -p internal/model
mkdir -p internal/store

touch cmd/api/main.go
touch internal/handler/health_handler.go
touch internal/handler/customer_handler.go
touch internal/handler/loan_handler.go
touch internal/handler/repayment_handler.go
touch internal/service/customer_service.go
touch internal/service/loan_service.go
touch internal/service/repayment_service.go
touch internal/model/customer.go
touch internal/model/loan.go
touch internal/model/repayment.go
touch internal/store/memory_store.go
touch README.md
```

---

## Phase 1 models

### `internal/model/customer.go`

```go
package model

// Customer represents a borrower in the system.
type Customer struct {
	ID       int    `json:"id"`
	FullName string `json:"full_name"`
	Email    string `json:"email"`
	Phone    string `json:"phone"`
}
```

### `internal/model/loan.go`

```go
package model

// Loan represents a loan issued to a customer.
type Loan struct {
	ID                int     `json:"id"`
	CustomerID        int     `json:"customer_id"`
	PrincipalAmount   float64 `json:"principal_amount"`
	InterestRate      float64 `json:"interest_rate"`
	TotalAmount       float64 `json:"total_amount"`
	OutstandingAmount float64 `json:"outstanding_amount"`
	Status            string  `json:"status"`
}
```

### `internal/model/repayment.go`

```go
package model

// Repayment represents a payment made against a loan.
type Repayment struct {
	ID     int     `json:"id"`
	LoanID int     `json:"loan_id"`
	Amount float64 `json:"amount"`
}
```

---

## Phase 1 in-memory store

### `internal/store/memory_store.go`

```go
package store

import "go-loan-management-api/internal/model"

// MemoryStore holds application data in memory.
type MemoryStore struct {
	Customers  []model.Customer
	Loans      []model.Loan
	Repayments []model.Repayment
}

// NewMemoryStore creates and returns an empty in-memory store.
func NewMemoryStore() *MemoryStore {
	return &MemoryStore{
		Customers:  []model.Customer{},
		Loans:      []model.Loan{},
		Repayments: []model.Repayment{},
	}
}
```

---

## Phase 1 health handler

### `internal/handler/health_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"
)

// HealthHandler is a simple HTTP handler for checking API status.
type HealthHandler struct{}

// GetHealth responds with a simple JSON status.
func (h *HealthHandler) GetHealth(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")

	response := map[string]string{
		"status": "ok",
	}

	_ = json.NewEncoder(w).Encode(response)
}
```

---

## Phase 1 initial main.go

### `cmd/api/main.go`

```go
package main

import (
	"log"
	"net/http"

	"go-loan-management-api/internal/handler"
)

func main() {
	healthHandler := &handler.HealthHandler{}

	http.HandleFunc("/health", healthHandler.GetHealth)

	log.Println("server running on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

Run:

```bash
go run ./cmd/api
```

Health check:

```bash
curl http://localhost:8080/health
```

---

## Phase 1 customer service

### `internal/service/customer_service.go`

```go
package service

import (
	"fmt"
	"strings"

	"go-loan-management-api/internal/model"
	"go-loan-management-api/internal/store"
)

// CustomerService contains customer-related business logic.
type CustomerService struct {
	store *store.MemoryStore
}

// NewCustomerService creates a new CustomerService.
func NewCustomerService(store *store.MemoryStore) *CustomerService {
	return &CustomerService{
		store: store,
	}
}

// CreateCustomer validates input, creates a customer, and stores it.
func (s *CustomerService) CreateCustomer(fullName, email, phone string) (model.Customer, error) {
	fullName = strings.TrimSpace(fullName)
	email = strings.TrimSpace(email)
	phone = strings.TrimSpace(phone)

	if fullName == "" {
		return model.Customer{}, fmt.Errorf("full_name is required")
	}
	if email == "" {
		return model.Customer{}, fmt.Errorf("email is required")
	}
	if phone == "" {
		return model.Customer{}, fmt.Errorf("phone is required")
	}

	customer := model.Customer{
		ID:       len(s.store.Customers) + 1,
		FullName: fullName,
		Email:    email,
		Phone:    phone,
	}

	s.store.Customers = append(s.store.Customers, customer)

	return customer, nil
}
```

---

## Phase 1 customer handler

### `internal/handler/customer_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"

	"go-loan-management-api/internal/service"
)

// CustomerHandler handles customer-related HTTP requests.
type CustomerHandler struct {
	service *service.CustomerService
}

// NewCustomerHandler creates a new CustomerHandler.
func NewCustomerHandler(service *service.CustomerService) *CustomerHandler {
	return &CustomerHandler{
		service: service,
	}
}

// CreateCustomerRequest represents the JSON body for creating a customer.
type CreateCustomerRequest struct {
	FullName string `json:"full_name"`
	Email    string `json:"email"`
	Phone    string `json:"phone"`
}

// CreateCustomer handles POST /customers.
func (h *CustomerHandler) CreateCustomer(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	var req CreateCustomerRequest

	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		http.Error(w, "invalid request body", http.StatusBadRequest)
		return
	}

	customer, err := h.service.CreateCustomer(req.FullName, req.Email, req.Phone)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	_ = json.NewEncoder(w).Encode(customer)
}
```

### `cmd/api/main.go` update

```go
package main

import (
	"log"
	"net/http"

	"go-loan-management-api/internal/handler"
	"go-loan-management-api/internal/service"
	"go-loan-management-api/internal/store"
)

func main() {
	memoryStore := store.NewMemoryStore()

	customerService := service.NewCustomerService(memoryStore)

	healthHandler := &handler.HealthHandler{}
	customerHandler := handler.NewCustomerHandler(customerService)

	http.HandleFunc("/health", healthHandler.GetHealth)
	http.HandleFunc("/customers", customerHandler.CreateCustomer)

	log.Println("server running on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

Test:

```bash
curl -X POST http://localhost:8080/customers   -H "Content-Type: application/json"   -d '{
    "full_name": "Paul Mburu",
    "email": "paul@example.com",
    "phone": "0712345678"
  }'
```

---

## Phase 1 loan service

### `internal/service/loan_service.go`

```go
package service

import (
	"fmt"

	"go-loan-management-api/internal/model"
	"go-loan-management-api/internal/store"
)

// LoanService contains business logic related to loans.
type LoanService struct {
	store *store.MemoryStore
}

// NewLoanService creates a new LoanService with access to the shared memory store.
func NewLoanService(store *store.MemoryStore) *LoanService {
	return &LoanService{
		store: store,
	}
}

// CreateLoan validates loan input, checks that the customer exists,
// calculates the total and outstanding amounts, then stores the loan.
func (s *LoanService) CreateLoan(customerID int, principalAmount, interestRate float64) (model.Loan, error) {
	if customerID <= 0 {
		return model.Loan{}, fmt.Errorf("customer_id must be greater than zero")
	}
	if principalAmount <= 0 {
		return model.Loan{}, fmt.Errorf("principal_amount must be greater than zero")
	}
	if interestRate < 0 {
		return model.Loan{}, fmt.Errorf("interest_rate cannot be negative")
	}

	customerExists := false
	for _, customer := range s.store.Customers {
		if customer.ID == customerID {
			customerExists = true
			break
		}
	}
	if !customerExists {
		return model.Loan{}, fmt.Errorf("customer not found")
	}

	interestAmount := principalAmount * (interestRate / 100)
	totalAmount := principalAmount + interestAmount

	loan := model.Loan{
		ID:                len(s.store.Loans) + 1,
		CustomerID:        customerID,
		PrincipalAmount:   principalAmount,
		InterestRate:      interestRate,
		TotalAmount:       totalAmount,
		OutstandingAmount: totalAmount,
		Status:            "active",
	}

	s.store.Loans = append(s.store.Loans, loan)

	return loan, nil
}

// ListLoans returns all loans currently stored in memory.
func (s *LoanService) ListLoans() []model.Loan {
	return s.store.Loans
}
```

## Phase 1 loan handler

### `internal/handler/loan_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"

	"go-loan-management-api/internal/service"
)

// LoanHandler handles loan-related HTTP requests.
type LoanHandler struct {
	service *service.LoanService
}

// NewLoanHandler creates a new LoanHandler.
func NewLoanHandler(service *service.LoanService) *LoanHandler {
	return &LoanHandler{
		service: service,
	}
}

// CreateLoanRequest represents the JSON body for creating a loan.
type CreateLoanRequest struct {
	CustomerID      int     `json:"customer_id"`
	PrincipalAmount float64 `json:"principal_amount"`
	InterestRate    float64 `json:"interest_rate"`
}

// CreateLoan handles POST /loans.
func (h *LoanHandler) CreateLoan(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	var req CreateLoanRequest

	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		http.Error(w, "invalid request body", http.StatusBadRequest)
		return
	}

	loan, err := h.service.CreateLoan(req.CustomerID, req.PrincipalAmount, req.InterestRate)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	_ = json.NewEncoder(w).Encode(loan)
}

// ListLoans handles GET /loans.
func (h *LoanHandler) ListLoans(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	loans := h.service.ListLoans()

	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(loans)
}
```

### `cmd/api/main.go` update

```go
package main

import (
	"log"
	"net/http"

	"go-loan-management-api/internal/handler"
	"go-loan-management-api/internal/service"
	"go-loan-management-api/internal/store"
)

func main() {
	memoryStore := store.NewMemoryStore()

	customerService := service.NewCustomerService(memoryStore)
	loanService := service.NewLoanService(memoryStore)

	healthHandler := &handler.HealthHandler{}
	customerHandler := handler.NewCustomerHandler(customerService)
	loanHandler := handler.NewLoanHandler(loanService)

	http.HandleFunc("/health", healthHandler.GetHealth)
	http.HandleFunc("/customers", customerHandler.CreateCustomer)

	http.HandleFunc("/loans", func(w http.ResponseWriter, r *http.Request) {
		switch r.Method {
		case http.MethodPost:
			loanHandler.CreateLoan(w, r)
		case http.MethodGet:
			loanHandler.ListLoans(w, r)
		default:
			http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		}
	})

	log.Println("server running on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

Tests:

```bash
curl -X POST http://localhost:8080/loans   -H "Content-Type: application/json"   -d '{
    "customer_id": 1,
    "principal_amount": 10000,
    "interest_rate": 12
  }'

curl http://localhost:8080/loans
```

---

## Phase 1 repayment service and loan balance

### `internal/service/repayment_service.go`

```go
package service

import (
	"fmt"

	"go-loan-management-api/internal/model"
	"go-loan-management-api/internal/store"
)

// RepaymentService contains business logic related to repayments.
type RepaymentService struct {
	store *store.MemoryStore
}

// NewRepaymentService creates a new RepaymentService.
func NewRepaymentService(store *store.MemoryStore) *RepaymentService {
	return &RepaymentService{
		store: store,
	}
}

// AddRepayment validates and records a repayment for a loan.
// It also updates the loan's outstanding balance and status.
func (s *RepaymentService) AddRepayment(loanID int, amount float64) (model.Repayment, error) {
	if loanID <= 0 {
		return model.Repayment{}, fmt.Errorf("loan_id must be greater than zero")
	}
	if amount <= 0 {
		return model.Repayment{}, fmt.Errorf("amount must be greater than zero")
	}

	loanIndex := -1
	for i, loan := range s.store.Loans {
		if loan.ID == loanID {
			loanIndex = i
			break
		}
	}
	if loanIndex == -1 {
		return model.Repayment{}, fmt.Errorf("loan not found")
	}

	loan := s.store.Loans[loanIndex]

	if loan.Status != "active" {
		return model.Repayment{}, fmt.Errorf("only active loans can accept repayments")
	}
	if amount > loan.OutstandingAmount {
		return model.Repayment{}, fmt.Errorf("repayment cannot exceed outstanding balance")
	}

	repayment := model.Repayment{
		ID:     len(s.store.Repayments) + 1,
		LoanID: loanID,
		Amount: amount,
	}

	s.store.Repayments = append(s.store.Repayments, repayment)

	loan.OutstandingAmount -= amount
	if loan.OutstandingAmount == 0 {
		loan.Status = "paid"
	}

	s.store.Loans[loanIndex] = loan

	return repayment, nil
}
```

### Extend `internal/service/loan_service.go`

```go
// GetLoanBalance returns the outstanding balance for a given loan ID.
func (s *LoanService) GetLoanBalance(loanID int) (float64, error) {
	if loanID <= 0 {
		return 0, fmt.Errorf("loan_id must be greater than zero")
	}

	for _, loan := range s.store.Loans {
		if loan.ID == loanID {
			return loan.OutstandingAmount, nil
		}
	}

	return 0, fmt.Errorf("loan not found")
}
```

### `internal/handler/repayment_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"

	"go-loan-management-api/internal/service"
)

// RepaymentHandler handles repayment-related HTTP requests.
type RepaymentHandler struct {
	service *service.RepaymentService
}

// NewRepaymentHandler creates a new RepaymentHandler.
func NewRepaymentHandler(service *service.RepaymentService) *RepaymentHandler {
	return &RepaymentHandler{
		service: service,
	}
}

// CreateRepaymentRequest represents the JSON body for creating a repayment.
type CreateRepaymentRequest struct {
	LoanID int     `json:"loan_id"`
	Amount float64 `json:"amount"`
}

// AddRepayment handles POST /repayments.
func (h *RepaymentHandler) AddRepayment(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	var req CreateRepaymentRequest

	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		http.Error(w, "invalid request body", http.StatusBadRequest)
		return
	}

	repayment, err := h.service.AddRepayment(req.LoanID, req.Amount)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	_ = json.NewEncoder(w).Encode(repayment)
}
```

### Extend `internal/handler/loan_handler.go`

```go
import (
	"encoding/json"
	"net/http"
	"strconv"
	"strings"

	"go-loan-management-api/internal/service"
)

// GetLoanBalance handles GET /loans/{id}/balance.
func (h *LoanHandler) GetLoanBalance(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	parts := strings.Split(strings.Trim(r.URL.Path, "/"), "/")

	if len(parts) != 3 || parts[0] != "loans" || parts[2] != "balance" {
		http.Error(w, "invalid path", http.StatusBadRequest)
		return
	}

	loanID, err := strconv.Atoi(parts[1])
	if err != nil {
		http.Error(w, "invalid loan id", http.StatusBadRequest)
		return
	}

	balance, err := h.service.GetLoanBalance(loanID)
	if err != nil {
		http.Error(w, err.Error(), http.StatusNotFound)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(map[string]float64{
		"outstanding_balance": balance,
	})
}
```

### `cmd/api/main.go` update

```go
package main

import (
	"log"
	"net/http"
	"strings"

	"go-loan-management-api/internal/handler"
	"go-loan-management-api/internal/service"
	"go-loan-management-api/internal/store"
)

func main() {
	memoryStore := store.NewMemoryStore()

	customerService := service.NewCustomerService(memoryStore)
	loanService := service.NewLoanService(memoryStore)
	repaymentService := service.NewRepaymentService(memoryStore)

	healthHandler := &handler.HealthHandler{}
	customerHandler := handler.NewCustomerHandler(customerService)
	loanHandler := handler.NewLoanHandler(loanService)
	repaymentHandler := handler.NewRepaymentHandler(repaymentService)

	http.HandleFunc("/health", healthHandler.GetHealth)
	http.HandleFunc("/customers", customerHandler.CreateCustomer)

	http.HandleFunc("/loans", func(w http.ResponseWriter, r *http.Request) {
		switch r.Method {
		case http.MethodPost:
			loanHandler.CreateLoan(w, r)
		case http.MethodGet:
			loanHandler.ListLoans(w, r)
		default:
			http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		}
	})

	http.HandleFunc("/loans/", func(w http.ResponseWriter, r *http.Request) {
		if strings.HasSuffix(r.URL.Path, "/balance") {
			loanHandler.GetLoanBalance(w, r)
			return
		}
		http.Error(w, "not found", http.StatusNotFound)
	})

	http.HandleFunc("/repayments", repaymentHandler.AddRepayment)

	log.Println("server running on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

Tests:

```bash
curl http://localhost:8080/loans/1/balance

curl -X POST http://localhost:8080/repayments   -H "Content-Type: application/json"   -d '{
    "loan_id": 1,
    "amount": 2000
  }'

curl http://localhost:8080/loans/1/balance
```

---

## Phase 1 improvements — consistent JSON responses

Create package:

```text
internal/response/
```

### `internal/response/response.go`

```go
package response

import (
	"encoding/json"
	"net/http"
)

// APIResponse is the standard response format for this API.
type APIResponse struct {
	Success bool        `json:"success"`
	Message string      `json:"message"`
	Data    interface{} `json:"data,omitempty"`
}

// WriteJSON writes a JSON response with the given HTTP status code.
func WriteJSON(w http.ResponseWriter, statusCode int, payload APIResponse) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(statusCode)
	_ = json.NewEncoder(w).Encode(payload)
}

// Success writes a standard success response.
func Success(w http.ResponseWriter, statusCode int, message string, data interface{}) {
	WriteJSON(w, statusCode, APIResponse{
		Success: true,
		Message: message,
		Data:    data,
	})
}

// Error writes a standard error response.
func Error(w http.ResponseWriter, statusCode int, message string) {
	WriteJSON(w, statusCode, APIResponse{
		Success: false,
		Message: message,
	})
}
```

Update handlers to use `response.Success(...)` and `response.Error(...)`.

Example health handler:

```go
package handler

import (
	"net/http"

	"go-loan-management-api/internal/response"
)

type HealthHandler struct{}

func (h *HealthHandler) GetHealth(w http.ResponseWriter, r *http.Request) {
	response.Success(w, http.StatusOK, "service is running", map[string]string{
		"status": "ok",
	})
}
```

Example success response:

```json
{
  "success": true,
  "message": "customer created successfully",
  "data": {
    "id": 1,
    "full_name": "Paul Mburu",
    "email": "paul@example.com",
    "phone": "0712345678"
  }
}
```

Example error response:

```json
{
  "success": false,
  "message": "full_name is required"
}
```

---

## Phase 1 improvements — `GET /customers`

Extend `internal/service/customer_service.go`:

```go
// ListCustomers returns all customers currently stored in memory.
func (s *CustomerService) ListCustomers() []model.Customer {
	return s.store.Customers
}
```

Extend `internal/handler/customer_handler.go`:

```go
// ListCustomers handles GET /customers.
func (h *CustomerHandler) ListCustomers(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	customers := h.service.ListCustomers()
	response.Success(w, http.StatusOK, "customers fetched successfully", customers)
}
```

Update `main.go` customers route to support both methods.

Test:

```bash
curl http://localhost:8080/customers
```

---

## Phase 1 improvements — reduce repeated lookup logic

Extend `internal/store/memory_store.go`:

```go
// FindCustomerByID looks up a customer by ID.
func (s *MemoryStore) FindCustomerByID(customerID int) (model.Customer, bool) {
	for _, customer := range s.Customers {
		if customer.ID == customerID {
			return customer, true
		}
	}
	return model.Customer{}, false
}

// FindLoanByID looks up a loan by ID.
func (s *MemoryStore) FindLoanByID(loanID int) (model.Loan, int, bool) {
	for i, loan := range s.Loans {
		if loan.ID == loanID {
			return loan, i, true
		}
	}
	return model.Loan{}, -1, false
}

// UpdateLoan replaces the loan at the given index.
func (s *MemoryStore) UpdateLoan(index int, loan model.Loan) bool {
	if index < 0 || index >= len(s.Loans) {
		return false
	}
	s.Loans[index] = loan
	return true
}
```

Then refactor services to use these helpers.

---

# Phase 2 — Persistence, repositories, middleware

## Phase 2 folder structure

```text
go-loan-management-api/
├── cmd/
│   └── api/
│       └── main.go
├── internal/
│   ├── apperror/
│   ├── config/
│   │   └── config.go
│   ├── db/
│   │   └── postgres.go
│   ├── handler/
│   ├── middleware/
│   │   ├── logging.go
│   │   ├── recovery.go
│   │   └── request_id.go
│   ├── model/
│   ├── repository/
│   │   ├── customer_repository.go
│   │   ├── postgres_customer_repository.go
│   │   ├── loan_repository.go
│   │   ├── postgres_loan_repository.go
│   │   ├── repayment_repository.go
│   │   └── postgres_repayment_repository.go
│   ├── response/
│   │   ├── response.go
│   │   └── http_error.go
│   └── service/
├── migrations/
├── .env
├── go.mod
└── README.md
```

---

## Phase 2 config

### `internal/config/config.go`

```go
package config

import (
	"fmt"
	"os"
)

// Config holds application configuration values loaded from the environment.
type Config struct {
	AppPort string
	DBURL   string
}

// Load reads configuration from environment variables.
func Load() (Config, error) {
	appPort := os.Getenv("APP_PORT")
	if appPort == "" {
		appPort = "8080"
	}

	dbURL := os.Getenv("DATABASE_URL")
	if dbURL == "" {
		return Config{}, fmt.Errorf("DATABASE_URL is required")
	}

	return Config{
		AppPort: appPort,
		DBURL:   dbURL,
	}, nil
}
```

---

## Phase 2 Postgres connection

### `internal/db/postgres.go`

```go
package db

import (
	"database/sql"
	"fmt"

	_ "github.com/lib/pq"
)

// NewPostgresConnection opens and verifies a Postgres database connection.
func NewPostgresConnection(databaseURL string) (*sql.DB, error) {
	database, err := sql.Open("postgres", databaseURL)
	if err != nil {
		return nil, fmt.Errorf("failed to open postgres connection: %w", err)
	}

	if err := database.Ping(); err != nil {
		return nil, fmt.Errorf("failed to ping postgres: %w", err)
	}

	return database, nil
}
```

Install dependency:

```bash
go get github.com/lib/pq
go mod tidy
```

`.env` example:

```env
APP_PORT=8080
DATABASE_URL=postgres://postgres:postgres@localhost:5432/go_loan_management_api?sslmode=disable
```

Export env vars manually:

```bash
export APP_PORT=8080
export DATABASE_URL='postgres://postgres:postgres@localhost:5432/go_loan_management_api?sslmode=disable'
```

---

## Phase 2 migrations

Create folder:

```text
migrations/
```

### `migrations/001_create_customers.sql`

```sql
CREATE TABLE IF NOT EXISTS customers (
    id SERIAL PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT NOT NULL,
    phone TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

### `migrations/002_create_loans.sql`

```sql
CREATE TABLE IF NOT EXISTS loans (
    id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(id),
    principal_amount DOUBLE PRECISION NOT NULL,
    interest_rate DOUBLE PRECISION NOT NULL,
    total_amount DOUBLE PRECISION NOT NULL,
    outstanding_amount DOUBLE PRECISION NOT NULL,
    status TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_loans_customer_id ON loans(customer_id);
CREATE INDEX IF NOT EXISTS idx_loans_status ON loans(status);
```

### `migrations/003_create_repayments.sql`

```sql
CREATE TABLE IF NOT EXISTS repayments (
    id SERIAL PRIMARY KEY,
    loan_id INT NOT NULL REFERENCES loans(id),
    amount DOUBLE PRECISION NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_repayments_loan_id ON repayments(loan_id);
```

Run migrations:

```bash
psql -d go_loan_management_api -f migrations/001_create_customers.sql
psql -d go_loan_management_api -f migrations/002_create_loans.sql
psql -d go_loan_management_api -f migrations/003_create_repayments.sql
```

---

## Phase 2 models with timestamps

### `internal/model/customer.go`

```go
package model

import "time"

type Customer struct {
	ID        int       `json:"id"`
	FullName  string    `json:"full_name"`
	Email     string    `json:"email"`
	Phone     string    `json:"phone"`
	CreatedAt time.Time `json:"created_at"`
}
```

### `internal/model/loan.go`

```go
package model

import "time"

type Loan struct {
	ID                int       `json:"id"`
	CustomerID        int       `json:"customer_id"`
	PrincipalAmount   float64   `json:"principal_amount"`
	InterestRate      float64   `json:"interest_rate"`
	TotalAmount       float64   `json:"total_amount"`
	OutstandingAmount float64   `json:"outstanding_amount"`
	Status            string    `json:"status"`
	CreatedAt         time.Time `json:"created_at"`
}
```

### `internal/model/repayment.go`

```go
package model

import "time"

type Repayment struct {
	ID        int       `json:"id"`
	LoanID    int       `json:"loan_id"`
	Amount    float64   `json:"amount"`
	CreatedAt time.Time `json:"created_at"`
}
```

---

## Repository interfaces

### `internal/repository/customer_repository.go`

```go
package repository

import (
	"context"

	"go-loan-management-api/internal/model"
)

type CustomerRepository interface {
	Create(ctx context.Context, customer model.Customer) (model.Customer, error)
	GetByID(ctx context.Context, id int) (model.Customer, error)
	List(ctx context.Context) ([]model.Customer, error)
}
```

### `internal/repository/loan_repository.go`

```go
package repository

import (
	"context"

	"go-loan-management-api/internal/model"
)

type LoanRepository interface {
	Create(ctx context.Context, loan model.Loan) (model.Loan, error)
	GetByID(ctx context.Context, id int) (model.Loan, error)
	List(ctx context.Context) ([]model.Loan, error)
	ListByCustomerID(ctx context.Context, customerID int) ([]model.Loan, error)
	Update(ctx context.Context, loan model.Loan) (model.Loan, error)
}
```

### `internal/repository/repayment_repository.go`

```go
package repository

import (
	"context"

	"go-loan-management-api/internal/model"
)

type RepaymentRepository interface {
	Create(ctx context.Context, repayment model.Repayment) (model.Repayment, error)
	GetByID(ctx context.Context, id int) (model.Repayment, error)
	ListByLoanID(ctx context.Context, loanID int) ([]model.Repayment, error)
}
```

---

## Postgres customer repository

### `internal/repository/postgres_customer_repository.go`

```go
package repository

import (
	"context"
	"database/sql"
	"errors"
	"fmt"

	"github.com/lib/pq"

	"go-loan-management-api/internal/apperror"
	"go-loan-management-api/internal/model"
)

type PostgresCustomerRepository struct {
	db *sql.DB
}

func NewPostgresCustomerRepository(db *sql.DB) *PostgresCustomerRepository {
	return &PostgresCustomerRepository{db: db}
}

func (r *PostgresCustomerRepository) Create(ctx context.Context, customer model.Customer) (model.Customer, error) {
	query := `
		INSERT INTO customers (full_name, email, phone)
		VALUES ($1, $2, $3)
		RETURNING id, full_name, email, phone, created_at
	`

	var savedCustomer model.Customer

	err := r.db.QueryRowContext(
		ctx,
		query,
		customer.FullName,
		customer.Email,
		customer.Phone,
	).Scan(
		&savedCustomer.ID,
		&savedCustomer.FullName,
		&savedCustomer.Email,
		&savedCustomer.Phone,
		&savedCustomer.CreatedAt,
	)
	if err != nil {
		var pqErr *pq.Error
		if errors.As(err, &pqErr) {
			if pqErr.Code == "23505" {
				return model.Customer{}, fmt.Errorf("%w: email already exists", apperror.ErrConflict)
			}
		}
		return model.Customer{}, fmt.Errorf("%w: failed to create customer", apperror.ErrInternal)
	}

	return savedCustomer, nil
}

func (r *PostgresCustomerRepository) GetByID(ctx context.Context, id int) (model.Customer, error) {
	query := `
		SELECT id, full_name, email, phone, created_at
		FROM customers
		WHERE id = $1
	`

	var customer model.Customer

	err := r.db.QueryRowContext(ctx, query, id).Scan(
		&customer.ID,
		&customer.FullName,
		&customer.Email,
		&customer.Phone,
		&customer.CreatedAt,
	)
	if err != nil {
		if errors.Is(err, sql.ErrNoRows) {
			return model.Customer{}, fmt.Errorf("%w: customer not found", apperror.ErrNotFound)
		}
		return model.Customer{}, fmt.Errorf("%w: failed to get customer by id", apperror.ErrInternal)
	}

	return customer, nil
}

func (r *PostgresCustomerRepository) List(ctx context.Context) ([]model.Customer, error) {
	query := `
		SELECT id, full_name, email, phone, created_at
		FROM customers
		ORDER BY id ASC
	`

	rows, err := r.db.QueryContext(ctx, query)
	if err != nil {
		return nil, fmt.Errorf("%w: failed to list customers", apperror.ErrInternal)
	}
	defer rows.Close()

	customers := []model.Customer{}

	for rows.Next() {
		var customer model.Customer
		err := rows.Scan(
			&customer.ID,
			&customer.FullName,
			&customer.Email,
			&customer.Phone,
			&customer.CreatedAt,
		)
		if err != nil {
			return nil, fmt.Errorf("%w: failed to scan customer row", apperror.ErrInternal)
		}
		customers = append(customers, customer)
	}

	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("%w: error while iterating customer rows", apperror.ErrInternal)
	}

	return customers, nil
}
```

---

## Postgres loan repository

### `internal/repository/postgres_loan_repository.go`

```go
package repository

import (
	"context"
	"database/sql"
	"errors"
	"fmt"

	"go-loan-management-api/internal/apperror"
	"go-loan-management-api/internal/model"
)

type PostgresLoanRepository struct {
	db *sql.DB
}

func NewPostgresLoanRepository(db *sql.DB) *PostgresLoanRepository {
	return &PostgresLoanRepository{db: db}
}

func (r *PostgresLoanRepository) Create(ctx context.Context, loan model.Loan) (model.Loan, error) {
	query := `
		INSERT INTO loans (
			customer_id,
			principal_amount,
			interest_rate,
			total_amount,
			outstanding_amount,
			status
		)
		VALUES ($1, $2, $3, $4, $5, $6)
		RETURNING id, customer_id, principal_amount, interest_rate, total_amount, outstanding_amount, status, created_at
	`

	var savedLoan model.Loan

	err := r.db.QueryRowContext(
		ctx,
		query,
		loan.CustomerID,
		loan.PrincipalAmount,
		loan.InterestRate,
		loan.TotalAmount,
		loan.OutstandingAmount,
		loan.Status,
	).Scan(
		&savedLoan.ID,
		&savedLoan.CustomerID,
		&savedLoan.PrincipalAmount,
		&savedLoan.InterestRate,
		&savedLoan.TotalAmount,
		&savedLoan.OutstandingAmount,
		&savedLoan.Status,
		&savedLoan.CreatedAt,
	)
	if err != nil {
		return model.Loan{}, fmt.Errorf("%w: failed to create loan", apperror.ErrInternal)
	}

	return savedLoan, nil
}

func (r *PostgresLoanRepository) GetByID(ctx context.Context, id int) (model.Loan, error) {
	query := `
		SELECT id, customer_id, principal_amount, interest_rate, total_amount, outstanding_amount, status, created_at
		FROM loans
		WHERE id = $1
	`

	var loan model.Loan

	err := r.db.QueryRowContext(ctx, query, id).Scan(
		&loan.ID,
		&loan.CustomerID,
		&loan.PrincipalAmount,
		&loan.InterestRate,
		&loan.TotalAmount,
		&loan.OutstandingAmount,
		&loan.Status,
		&loan.CreatedAt,
	)
	if err != nil {
		if errors.Is(err, sql.ErrNoRows) {
			return model.Loan{}, fmt.Errorf("%w: loan not found", apperror.ErrNotFound)
		}
		return model.Loan{}, fmt.Errorf("%w: failed to get loan by id", apperror.ErrInternal)
	}

	return loan, nil
}

func (r *PostgresLoanRepository) List(ctx context.Context) ([]model.Loan, error) {
	query := `
		SELECT id, customer_id, principal_amount, interest_rate, total_amount, outstanding_amount, status, created_at
		FROM loans
		ORDER BY id ASC
	`

	rows, err := r.db.QueryContext(ctx, query)
	if err != nil {
		return nil, fmt.Errorf("%w: failed to list loans", apperror.ErrInternal)
	}
	defer rows.Close()

	loans := []model.Loan{}

	for rows.Next() {
		var loan model.Loan
		err := rows.Scan(
			&loan.ID,
			&loan.CustomerID,
			&loan.PrincipalAmount,
			&loan.InterestRate,
			&loan.TotalAmount,
			&loan.OutstandingAmount,
			&loan.Status,
			&loan.CreatedAt,
		)
		if err != nil {
			return nil, fmt.Errorf("%w: failed to scan loan row", apperror.ErrInternal)
		}
		loans = append(loans, loan)
	}

	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("%w: error while iterating loan rows", apperror.ErrInternal)
	}

	return loans, nil
}

func (r *PostgresLoanRepository) ListByCustomerID(ctx context.Context, customerID int) ([]model.Loan, error) {
	query := `
		SELECT id, customer_id, principal_amount, interest_rate, total_amount, outstanding_amount, status, created_at
		FROM loans
		WHERE customer_id = $1
		ORDER BY id ASC
	`

	rows, err := r.db.QueryContext(ctx, query, customerID)
	if err != nil {
		return nil, fmt.Errorf("%w: failed to list loans by customer id", apperror.ErrInternal)
	}
	defer rows.Close()

	loans := []model.Loan{}

	for rows.Next() {
		var loan model.Loan
		err := rows.Scan(
			&loan.ID,
			&loan.CustomerID,
			&loan.PrincipalAmount,
			&loan.InterestRate,
			&loan.TotalAmount,
			&loan.OutstandingAmount,
			&loan.Status,
			&loan.CreatedAt,
		)
		if err != nil {
			return nil, fmt.Errorf("%w: failed to scan loan row", apperror.ErrInternal)
		}
		loans = append(loans, loan)
	}

	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("%w: error while iterating customer loan rows", apperror.ErrInternal)
	}

	return loans, nil
}

func (r *PostgresLoanRepository) Update(ctx context.Context, loan model.Loan) (model.Loan, error) {
	query := `
		UPDATE loans
		SET
			customer_id = $1,
			principal_amount = $2,
			interest_rate = $3,
			total_amount = $4,
			outstanding_amount = $5,
			status = $6
		WHERE id = $7
		RETURNING id, customer_id, principal_amount, interest_rate, total_amount, outstanding_amount, status, created_at
	`

	var updatedLoan model.Loan

	err := r.db.QueryRowContext(
		ctx,
		query,
		loan.CustomerID,
		loan.PrincipalAmount,
		loan.InterestRate,
		loan.TotalAmount,
		loan.OutstandingAmount,
		loan.Status,
		loan.ID,
	).Scan(
		&updatedLoan.ID,
		&updatedLoan.CustomerID,
		&updatedLoan.PrincipalAmount,
		&updatedLoan.InterestRate,
		&updatedLoan.TotalAmount,
		&updatedLoan.OutstandingAmount,
		&updatedLoan.Status,
		&updatedLoan.CreatedAt,
	)
	if err != nil {
		if errors.Is(err, sql.ErrNoRows) {
			return model.Loan{}, fmt.Errorf("%w: loan not found", apperror.ErrNotFound)
		}
		return model.Loan{}, fmt.Errorf("%w: failed to update loan", apperror.ErrInternal)
	}

	return updatedLoan, nil
}
```

---

## Postgres repayment repository

### `internal/repository/postgres_repayment_repository.go`

```go
package repository

import (
	"context"
	"database/sql"
	"errors"
	"fmt"

	"go-loan-management-api/internal/apperror"
	"go-loan-management-api/internal/model"
)

type PostgresRepaymentRepository struct {
	db *sql.DB
}

func NewPostgresRepaymentRepository(db *sql.DB) *PostgresRepaymentRepository {
	return &PostgresRepaymentRepository{db: db}
}

func (r *PostgresRepaymentRepository) Create(ctx context.Context, repayment model.Repayment) (model.Repayment, error) {
	query := `
		INSERT INTO repayments (loan_id, amount)
		VALUES ($1, $2)
		RETURNING id, loan_id, amount, created_at
	`

	var savedRepayment model.Repayment

	err := r.db.QueryRowContext(
		ctx,
		query,
		repayment.LoanID,
		repayment.Amount,
	).Scan(
		&savedRepayment.ID,
		&savedRepayment.LoanID,
		&savedRepayment.Amount,
		&savedRepayment.CreatedAt,
	)
	if err != nil {
		return model.Repayment{}, fmt.Errorf("%w: failed to create repayment", apperror.ErrInternal)
	}

	return savedRepayment, nil
}

func (r *PostgresRepaymentRepository) GetByID(ctx context.Context, id int) (model.Repayment, error) {
	query := `
		SELECT id, loan_id, amount, created_at
		FROM repayments
		WHERE id = $1
	`

	var repayment model.Repayment

	err := r.db.QueryRowContext(ctx, query, id).Scan(
		&repayment.ID,
		&repayment.LoanID,
		&repayment.Amount,
		&repayment.CreatedAt,
	)
	if err != nil {
		if errors.Is(err, sql.ErrNoRows) {
			return model.Repayment{}, fmt.Errorf("%w: repayment not found", apperror.ErrNotFound)
		}
		return model.Repayment{}, fmt.Errorf("%w: failed to get repayment by id", apperror.ErrInternal)
	}

	return repayment, nil
}

func (r *PostgresRepaymentRepository) ListByLoanID(ctx context.Context, loanID int) ([]model.Repayment, error) {
	query := `
		SELECT id, loan_id, amount, created_at
		FROM repayments
		WHERE loan_id = $1
		ORDER BY id ASC
	`

	rows, err := r.db.QueryContext(ctx, query, loanID)
	if err != nil {
		return nil, fmt.Errorf("%w: failed to list repayments by loan id", apperror.ErrInternal)
	}
	defer rows.Close()

	repayments := []model.Repayment{}

	for rows.Next() {
		var repayment model.Repayment
		err := rows.Scan(
			&repayment.ID,
			&repayment.LoanID,
			&repayment.Amount,
			&repayment.CreatedAt,
		)
		if err != nil {
			return nil, fmt.Errorf("%w: failed to scan repayment row", apperror.ErrInternal)
		}
		repayments = append(repayments, repayment)
	}

	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("%w: error while iterating repayment rows", apperror.ErrInternal)
	}

	return repayments, nil
}
```

---

## Application errors and response error handler

### `internal/apperror/apperror.go`

```go
package apperror

import "errors"

var (
	ErrNotFound   = errors.New("not found")
	ErrConflict   = errors.New("conflict")
	ErrValidation = errors.New("validation error")
	ErrInternal   = errors.New("internal error")
)
```

### `internal/response/http_error.go`

```go
package response

import (
	"errors"
	"net/http"

	"go-loan-management-api/internal/apperror"
)

// HandleError converts internal application errors into API responses.
func HandleError(w http.ResponseWriter, err error) {
	switch {
	case errors.Is(err, apperror.ErrValidation):
		Error(w, http.StatusBadRequest, err.Error())
	case errors.Is(err, apperror.ErrNotFound):
		Error(w, http.StatusNotFound, err.Error())
	case errors.Is(err, apperror.ErrConflict):
		Error(w, http.StatusConflict, err.Error())
	default:
		Error(w, http.StatusInternalServerError, "internal server error")
	}
}
```

---

## Services — repository-backed

### `internal/service/customer_service.go`

```go
package service

import (
	"context"
	"fmt"
	"strings"

	"go-loan-management-api/internal/model"
	"go-loan-management-api/internal/repository"
)

type CustomerService struct {
	customerRepository repository.CustomerRepository
	loanRepository     repository.LoanRepository
}

func NewCustomerService(
	customerRepository repository.CustomerRepository,
	loanRepository repository.LoanRepository,
) *CustomerService {
	return &CustomerService{
		customerRepository: customerRepository,
		loanRepository:     loanRepository,
	}
}

func (s *CustomerService) CreateCustomer(ctx context.Context, fullName, email, phone string) (model.Customer, error) {
	fullName = strings.TrimSpace(fullName)
	email = strings.TrimSpace(email)
	phone = strings.TrimSpace(phone)

	if fullName == "" {
		return model.Customer{}, fmt.Errorf("full_name is required")
	}
	if email == "" {
		return model.Customer{}, fmt.Errorf("email is required")
	}
	if phone == "" {
		return model.Customer{}, fmt.Errorf("phone is required")
	}

	customer := model.Customer{
		FullName: fullName,
		Email:    email,
		Phone:    phone,
	}

	return s.customerRepository.Create(ctx, customer)
}

func (s *CustomerService) ListCustomers(ctx context.Context) ([]model.Customer, error) {
	return s.customerRepository.List(ctx)
}

func (s *CustomerService) GetCustomerByID(ctx context.Context, customerID int) (model.Customer, error) {
	if customerID <= 0 {
		return model.Customer{}, fmt.Errorf("customer_id must be greater than zero")
	}
	return s.customerRepository.GetByID(ctx, customerID)
}

func (s *CustomerService) GetCustomerLoans(ctx context.Context, customerID int) ([]model.Loan, error) {
	if customerID <= 0 {
		return nil, fmt.Errorf("customer_id must be greater than zero")
	}

	_, err := s.customerRepository.GetByID(ctx, customerID)
	if err != nil {
		return nil, err
	}

	return s.loanRepository.ListByCustomerID(ctx, customerID)
}
```

### `internal/service/loan_service.go`

```go
package service

import (
	"context"
	"fmt"

	"go-loan-management-api/internal/model"
	"go-loan-management-api/internal/repository"
)

type LoanService struct {
	customerRepository repository.CustomerRepository
	loanRepository     repository.LoanRepository
}

func NewLoanService(
	customerRepository repository.CustomerRepository,
	loanRepository repository.LoanRepository,
) *LoanService {
	return &LoanService{
		customerRepository: customerRepository,
		loanRepository:     loanRepository,
	}
}

func (s *LoanService) CreateLoan(
	ctx context.Context,
	customerID int,
	principalAmount, interestRate float64,
) (model.Loan, error) {
	if customerID <= 0 {
		return model.Loan{}, fmt.Errorf("customer_id must be greater than zero")
	}
	if principalAmount <= 0 {
		return model.Loan{}, fmt.Errorf("principal_amount must be greater than zero")
	}
	if interestRate < 0 {
		return model.Loan{}, fmt.Errorf("interest_rate cannot be negative")
	}

	_, err := s.customerRepository.GetByID(ctx, customerID)
	if err != nil {
		return model.Loan{}, fmt.Errorf("customer not found")
	}

	interestAmount := principalAmount * (interestRate / 100)
	totalAmount := principalAmount + interestAmount

	loan := model.Loan{
		CustomerID:        customerID,
		PrincipalAmount:   principalAmount,
		InterestRate:      interestRate,
		TotalAmount:       totalAmount,
		OutstandingAmount: totalAmount,
		Status:            "active",
	}

	return s.loanRepository.Create(ctx, loan)
}

func (s *LoanService) ListLoans(ctx context.Context) ([]model.Loan, error) {
	return s.loanRepository.List(ctx)
}

func (s *LoanService) GetLoanBalance(ctx context.Context, loanID int) (float64, error) {
	if loanID <= 0 {
		return 0, fmt.Errorf("loan_id must be greater than zero")
	}

	loan, err := s.loanRepository.GetByID(ctx, loanID)
	if err != nil {
		return 0, err
	}

	return loan.OutstandingAmount, nil
}

func (s *LoanService) GetLoanByID(ctx context.Context, loanID int) (model.Loan, error) {
	if loanID <= 0 {
		return model.Loan{}, fmt.Errorf("loan_id must be greater than zero")
	}
	return s.loanRepository.GetByID(ctx, loanID)
}
```

### `internal/service/repayment_service.go`

```go
package service

import (
	"context"
	"database/sql"
	"fmt"

	"go-loan-management-api/internal/model"
	"go-loan-management-api/internal/repository"
)

type RepaymentService struct {
	db                  *sql.DB
	loanRepository      repository.LoanRepository
	repaymentRepository repository.RepaymentRepository
}

func NewRepaymentService(
	db *sql.DB,
	loanRepository repository.LoanRepository,
	repaymentRepository repository.RepaymentRepository,
) *RepaymentService {
	return &RepaymentService{
		db:                  db,
		loanRepository:      loanRepository,
		repaymentRepository: repaymentRepository,
	}
}

func (s *RepaymentService) AddRepayment(ctx context.Context, loanID int, amount float64) (model.Repayment, error) {
	if loanID <= 0 {
		return model.Repayment{}, fmt.Errorf("loan_id must be greater than zero")
	}
	if amount <= 0 {
		return model.Repayment{}, fmt.Errorf("amount must be greater than zero")
	}

	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return model.Repayment{}, fmt.Errorf("failed to begin transaction: %w", err)
	}
	defer func() {
		_ = tx.Rollback()
	}()

	var loan model.Loan
	getLoanQuery := `
		SELECT id, customer_id, principal_amount, interest_rate, total_amount, outstanding_amount, status, created_at
		FROM loans
		WHERE id = $1
	`

	err = tx.QueryRowContext(ctx, getLoanQuery, loanID).Scan(
		&loan.ID,
		&loan.CustomerID,
		&loan.PrincipalAmount,
		&loan.InterestRate,
		&loan.TotalAmount,
		&loan.OutstandingAmount,
		&loan.Status,
		&loan.CreatedAt,
	)
	if err != nil {
		if err == sql.ErrNoRows {
			return model.Repayment{}, fmt.Errorf("loan not found")
		}
		return model.Repayment{}, fmt.Errorf("failed to get loan: %w", err)
	}

	if loan.Status != "active" {
		return model.Repayment{}, fmt.Errorf("only active loans can accept repayments")
	}
	if amount > loan.OutstandingAmount {
		return model.Repayment{}, fmt.Errorf("repayment cannot exceed outstanding balance")
	}

	var savedRepayment model.Repayment
	createRepaymentQuery := `
		INSERT INTO repayments (loan_id, amount)
		VALUES ($1, $2)
		RETURNING id, loan_id, amount, created_at
	`

	err = tx.QueryRowContext(ctx, createRepaymentQuery, loanID, amount).Scan(
		&savedRepayment.ID,
		&savedRepayment.LoanID,
		&savedRepayment.Amount,
		&savedRepayment.CreatedAt,
	)
	if err != nil {
		return model.Repayment{}, fmt.Errorf("failed to create repayment: %w", err)
	}

	loan.OutstandingAmount -= amount
	if loan.OutstandingAmount == 0 {
		loan.Status = "paid"
	}

	updateLoanQuery := `
		UPDATE loans
		SET outstanding_amount = $1, status = $2
		WHERE id = $3
	`

	_, err = tx.ExecContext(ctx, updateLoanQuery, loan.OutstandingAmount, loan.Status, loan.ID)
	if err != nil {
		return model.Repayment{}, fmt.Errorf("failed to update loan after repayment: %w", err)
	}

	if err := tx.Commit(); err != nil {
		return model.Repayment{}, fmt.Errorf("failed to commit transaction: %w", err)
	}

	return savedRepayment, nil
}

func (s *RepaymentService) ListRepaymentsByLoanID(ctx context.Context, loanID int) ([]model.Repayment, error) {
	if loanID <= 0 {
		return nil, fmt.Errorf("loan_id must be greater than zero")
	}

	_, err := s.loanRepository.GetByID(ctx, loanID)
	if err != nil {
		return nil, err
	}

	return s.repaymentRepository.ListByLoanID(ctx, loanID)
}

func (s *RepaymentService) GetRepaymentByID(ctx context.Context, repaymentID int) (model.Repayment, error) {
	if repaymentID <= 0 {
		return model.Repayment{}, fmt.Errorf("repayment_id must be greater than zero")
	}
	return s.repaymentRepository.GetByID(ctx, repaymentID)
}
```

---

## Handlers — repository-backed

### `internal/handler/health_handler.go`

```go
package handler

import (
	"context"
	"database/sql"
	"net/http"
	"time"

	"go-loan-management-api/internal/response"
)

type HealthHandler struct {
	db *sql.DB
}

func NewHealthHandler(db *sql.DB) *HealthHandler {
	return &HealthHandler{db: db}
}

func (h *HealthHandler) GetHealth(w http.ResponseWriter, r *http.Request) {
	ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
	defer cancel()

	if err := h.db.PingContext(ctx); err != nil {
		response.Error(w, http.StatusServiceUnavailable, "database is unreachable")
		return
	}

	response.Success(w, http.StatusOK, "service is healthy", map[string]string{
		"status":   "ok",
		"database": "up",
	})
}
```

### `internal/handler/customer_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"
	"strconv"
	"strings"

	"go-loan-management-api/internal/response"
	"go-loan-management-api/internal/service"
)

type CustomerHandler struct {
	service *service.CustomerService
}

func NewCustomerHandler(service *service.CustomerService) *CustomerHandler {
	return &CustomerHandler{service: service}
}

type CreateCustomerRequest struct {
	FullName string `json:"full_name"`
	Email    string `json:"email"`
	Phone    string `json:"phone"`
}

func (h *CustomerHandler) CreateCustomer(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	var req CreateCustomerRequest
	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid request body")
		return
	}

	customer, err := h.service.CreateCustomer(r.Context(), req.FullName, req.Email, req.Phone)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusCreated, "customer created successfully", customer)
}

func (h *CustomerHandler) ListCustomers(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	customers, err := h.service.ListCustomers(r.Context())
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusOK, "customers fetched successfully", customers)
}

func (h *CustomerHandler) GetCustomerByID(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	parts := strings.Split(strings.Trim(r.URL.Path, "/"), "/")
	if len(parts) != 2 || parts[0] != "customers" {
		response.Error(w, http.StatusBadRequest, "invalid path")
		return
	}

	customerID, err := strconv.Atoi(parts[1])
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid customer id")
		return
	}

	customer, err := h.service.GetCustomerByID(r.Context(), customerID)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusOK, "customer fetched successfully", customer)
}

func (h *CustomerHandler) GetCustomerLoans(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	parts := strings.Split(strings.Trim(r.URL.Path, "/"), "/")
	if len(parts) != 3 || parts[0] != "customers" || parts[2] != "loans" {
		response.Error(w, http.StatusBadRequest, "invalid path")
		return
	}

	customerID, err := strconv.Atoi(parts[1])
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid customer id")
		return
	}

	loans, err := h.service.GetCustomerLoans(r.Context(), customerID)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusOK, "customer loans fetched successfully", loans)
}
```

### `internal/handler/loan_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"
	"strconv"
	"strings"

	"go-loan-management-api/internal/response"
	"go-loan-management-api/internal/service"
)

type LoanHandler struct {
	loanService      *service.LoanService
	repaymentService *service.RepaymentService
}

func NewLoanHandler(
	loanService *service.LoanService,
	repaymentService *service.RepaymentService,
) *LoanHandler {
	return &LoanHandler{
		loanService:      loanService,
		repaymentService: repaymentService,
	}
}

type CreateLoanRequest struct {
	CustomerID      int     `json:"customer_id"`
	PrincipalAmount float64 `json:"principal_amount"`
	InterestRate    float64 `json:"interest_rate"`
}

func (h *LoanHandler) CreateLoan(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	var req CreateLoanRequest
	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid request body")
		return
	}

	loan, err := h.loanService.CreateLoan(r.Context(), req.CustomerID, req.PrincipalAmount, req.InterestRate)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusCreated, "loan created successfully", loan)
}

func (h *LoanHandler) ListLoans(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	loans, err := h.loanService.ListLoans(r.Context())
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusOK, "loans fetched successfully", loans)
}

func (h *LoanHandler) GetLoanByID(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	parts := strings.Split(strings.Trim(r.URL.Path, "/"), "/")
	if len(parts) != 2 || parts[0] != "loans" {
		response.Error(w, http.StatusBadRequest, "invalid path")
		return
	}

	loanID, err := strconv.Atoi(parts[1])
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid loan id")
		return
	}

	loan, err := h.loanService.GetLoanByID(r.Context(), loanID)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusOK, "loan fetched successfully", loan)
}

func (h *LoanHandler) GetLoanBalance(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	parts := strings.Split(strings.Trim(r.URL.Path, "/"), "/")
	if len(parts) != 3 || parts[0] != "loans" || parts[2] != "balance" {
		response.Error(w, http.StatusBadRequest, "invalid path")
		return
	}

	loanID, err := strconv.Atoi(parts[1])
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid loan id")
		return
	}

	balance, err := h.loanService.GetLoanBalance(r.Context(), loanID)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusOK, "loan balance fetched successfully", map[string]float64{
		"outstanding_balance": balance,
	})
}

func (h *LoanHandler) GetLoanRepayments(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	parts := strings.Split(strings.Trim(r.URL.Path, "/"), "/")
	if len(parts) != 3 || parts[0] != "loans" || parts[2] != "repayments" {
		response.Error(w, http.StatusBadRequest, "invalid path")
		return
	}

	loanID, err := strconv.Atoi(parts[1])
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid loan id")
		return
	}

	repayments, err := h.repaymentService.ListRepaymentsByLoanID(r.Context(), loanID)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusOK, "loan repayments fetched successfully", repayments)
}
```

### `internal/handler/repayment_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"
	"strconv"
	"strings"

	"go-loan-management-api/internal/response"
	"go-loan-management-api/internal/service"
)

type RepaymentHandler struct {
	service *service.RepaymentService
}

func NewRepaymentHandler(service *service.RepaymentService) *RepaymentHandler {
	return &RepaymentHandler{service: service}
}

type CreateRepaymentRequest struct {
	LoanID int     `json:"loan_id"`
	Amount float64 `json:"amount"`
}

func (h *RepaymentHandler) AddRepayment(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	var req CreateRepaymentRequest
	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid request body")
		return
	}

	repayment, err := h.service.AddRepayment(r.Context(), req.LoanID, req.Amount)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusCreated, "repayment added successfully", repayment)
}

func (h *RepaymentHandler) GetRepaymentByID(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	parts := strings.Split(strings.Trim(r.URL.Path, "/"), "/")
	if len(parts) != 2 || parts[0] != "repayments" {
		response.Error(w, http.StatusBadRequest, "invalid path")
		return
	}

	repaymentID, err := strconv.Atoi(parts[1])
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid repayment id")
		return
	}

	repayment, err := h.service.GetRepaymentByID(r.Context(), repaymentID)
	if err != nil {
		response.HandleError(w, err)
		return
	}

	response.Success(w, http.StatusOK, "repayment fetched successfully", repayment)
}
```

---

## Middleware

### `internal/middleware/request_id.go`

```go
package middleware

import (
	"context"
	"fmt"
	"net/http"
	"time"
)

type contextKey string

const requestIDKey contextKey = "request_id"

func RequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		requestID := fmt.Sprintf("%d", time.Now().UnixNano())
		w.Header().Set("X-Request-ID", requestID)

		ctx := context.WithValue(r.Context(), requestIDKey, requestID)
		r = r.WithContext(ctx)

		next.ServeHTTP(w, r)
	})
}

func GetRequestID(r *http.Request) string {
	value := r.Context().Value(requestIDKey)
	if requestID, ok := value.(string); ok {
		return requestID
	}
	return ""
}
```

### `internal/middleware/logging.go`

```go
package middleware

import (
	"log"
	"net/http"
	"time"
)

type statusRecorder struct {
	http.ResponseWriter
	statusCode int
}

func (r *statusRecorder) WriteHeader(statusCode int) {
	r.statusCode = statusCode
	r.ResponseWriter.WriteHeader(statusCode)
}

func Logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()

		recorder := &statusRecorder{
			ResponseWriter: w,
			statusCode:     http.StatusOK,
		}

		next.ServeHTTP(recorder, r)

		requestID := GetRequestID(r)

		log.Printf(
			"request_id=%s method=%s path=%s status=%d duration=%s",
			requestID,
			r.Method,
			r.URL.Path,
			recorder.statusCode,
			time.Since(start),
		)
	})
}
```

### `internal/middleware/recovery.go`

```go
package middleware

import (
	"log"
	"net/http"

	"go-loan-management-api/internal/response"
)

func Recovery(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if recovered := recover(); recovered != nil {
				requestID := GetRequestID(r)

				log.Printf(
					"request_id=%s method=%s path=%s panic=%v",
					requestID,
					r.Method,
					r.URL.Path,
					recovered,
				)

				response.Error(w, http.StatusInternalServerError, "internal server error")
			}
		}()

		next.ServeHTTP(w, r)
	})
}
```

---

## DB constraints improvements

### `migrations/004_add_customer_email_unique_constraint.sql`

```sql
ALTER TABLE customers
ADD CONSTRAINT customers_email_unique UNIQUE (email);
```

### `migrations/005_add_loan_check_constraints.sql`

```sql
ALTER TABLE loans
ADD CONSTRAINT loans_principal_amount_positive CHECK (principal_amount > 0),
ADD CONSTRAINT loans_interest_rate_non_negative CHECK (interest_rate >= 0),
ADD CONSTRAINT loans_total_amount_non_negative CHECK (total_amount >= 0),
ADD CONSTRAINT loans_outstanding_amount_non_negative CHECK (outstanding_amount >= 0),
ADD CONSTRAINT loans_status_valid CHECK (status IN ('active', 'paid'));
```

### `migrations/006_add_repayment_check_constraints.sql`

```sql
ALTER TABLE repayments
ADD CONSTRAINT repayments_amount_positive CHECK (amount > 0);
```

Run them:

```bash
psql -d go_loan_management_api -f migrations/004_add_customer_email_unique_constraint.sql
psql -d go_loan_management_api -f migrations/005_add_loan_check_constraints.sql
psql -d go_loan_management_api -f migrations/006_add_repayment_check_constraints.sql
```

---

## Phase 2 main.go

### `cmd/api/main.go`

```go
package main

import (
	"log"
	"net/http"
	"strings"

	"go-loan-management-api/internal/config"
	"go-loan-management-api/internal/db"
	"go-loan-management-api/internal/handler"
	"go-loan-management-api/internal/middleware"
	"go-loan-management-api/internal/repository"
	"go-loan-management-api/internal/response"
	"go-loan-management-api/internal/service"
)

func main() {
	cfg, err := config.Load()
	if err != nil {
		log.Fatal(err)
	}

	postgresDB, err := db.NewPostgresConnection(cfg.DBURL)
	if err != nil {
		log.Fatal(err)
	}
	defer postgresDB.Close()

	log.Println("postgres connection established successfully")

	customerRepository := repository.NewPostgresCustomerRepository(postgresDB)
	loanRepository := repository.NewPostgresLoanRepository(postgresDB)
	repaymentRepository := repository.NewPostgresRepaymentRepository(postgresDB)

	customerService := service.NewCustomerService(customerRepository, loanRepository)
	loanService := service.NewLoanService(customerRepository, loanRepository)
	repaymentService := service.NewRepaymentService(postgresDB, loanRepository, repaymentRepository)

	healthHandler := handler.NewHealthHandler(postgresDB)
	customerHandler := handler.NewCustomerHandler(customerService)
	loanHandler := handler.NewLoanHandler(loanService, repaymentService)
	repaymentHandler := handler.NewRepaymentHandler(repaymentService)

	mux := http.NewServeMux()

	mux.HandleFunc("/health", healthHandler.GetHealth)

	mux.HandleFunc("/customers", func(w http.ResponseWriter, r *http.Request) {
		switch r.Method {
		case http.MethodPost:
			customerHandler.CreateCustomer(w, r)
		case http.MethodGet:
			customerHandler.ListCustomers(w, r)
		default:
			response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		}
	})

	mux.HandleFunc("/customers/", func(w http.ResponseWriter, r *http.Request) {
		switch {
		case strings.HasSuffix(r.URL.Path, "/loans"):
			customerHandler.GetCustomerLoans(w, r)
		default:
			customerHandler.GetCustomerByID(w, r)
		}
	})

	mux.HandleFunc("/loans", func(w http.ResponseWriter, r *http.Request) {
		switch r.Method {
		case http.MethodPost:
			loanHandler.CreateLoan(w, r)
		case http.MethodGet:
			loanHandler.ListLoans(w, r)
		default:
			response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		}
	})

	mux.HandleFunc("/loans/", func(w http.ResponseWriter, r *http.Request) {
		switch {
		case strings.HasSuffix(r.URL.Path, "/balance"):
			loanHandler.GetLoanBalance(w, r)
		case strings.HasSuffix(r.URL.Path, "/repayments"):
			loanHandler.GetLoanRepayments(w, r)
		default:
			loanHandler.GetLoanByID(w, r)
		}
	})

	mux.HandleFunc("/repayments", func(w http.ResponseWriter, r *http.Request) {
		switch r.Method {
		case http.MethodPost:
			repaymentHandler.AddRepayment(w, r)
		default:
			response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		}
	})

	mux.HandleFunc("/repayments/", func(w http.ResponseWriter, r *http.Request) {
		repaymentHandler.GetRepaymentByID(w, r)
	})

	var handlerWithMiddleware http.Handler = mux
	handlerWithMiddleware = middleware.Recovery(handlerWithMiddleware)
	handlerWithMiddleware = middleware.Logging(handlerWithMiddleware)
	handlerWithMiddleware = middleware.RequestID(handlerWithMiddleware)

	log.Printf("server running on :%s", cfg.AppPort)
	log.Fatal(http.ListenAndServe(":"+cfg.AppPort, handlerWithMiddleware))
}
```

Run app:

```bash
export APP_PORT=8080
export DATABASE_URL='postgres://postgres:postgres@localhost:5432/go_loan_management_api?sslmode=disable'
go run ./cmd/api
```

---

## Available endpoints after Phase 2

### Health
- `GET /health`

### Customers
- `POST /customers`
- `GET /customers`
- `GET /customers/{id}`
- `GET /customers/{id}/loans`

### Loans
- `POST /loans`
- `GET /loans`
- `GET /loans/{id}`
- `GET /loans/{id}/balance`
- `GET /loans/{id}/repayments`

### Repayments
- `POST /repayments`
- `GET /repayments/{id}`

---

## Example requests

### Health

```bash
curl http://localhost:8080/health
```

### Create customer

```bash
curl -X POST http://localhost:8080/customers   -H "Content-Type: application/json"   -d '{
    "full_name": "Paul Mburu",
    "email": "paul@example.com",
    "phone": "0712345678"
  }'
```

### Get customer by ID

```bash
curl http://localhost:8080/customers/1
```

### Create loan

```bash
curl -X POST http://localhost:8080/loans   -H "Content-Type: application/json"   -d '{
    "customer_id": 1,
    "principal_amount": 10000,
    "interest_rate": 12
  }'
```

### Get loan by ID

```bash
curl http://localhost:8080/loans/1
```

### Get loan balance

```bash
curl http://localhost:8080/loans/1/balance
```

### Add repayment

```bash
curl -X POST http://localhost:8080/repayments   -H "Content-Type: application/json"   -d '{
    "loan_id": 1,
    "amount": 2000
  }'
```

### Get repayment by ID

```bash
curl http://localhost:8080/repayments/1
```

### Get repayments for a loan

```bash
curl http://localhost:8080/loans/1/repayments
```

### Get loans for a customer

```bash
curl http://localhost:8080/customers/1/loans
```

---

## Applied backend and system design concepts

### ACID transactions
Applied in the repayment flow:
- insert repayment
- update loan outstanding balance and status
- both happen in one DB transaction

Snippet:

```go
tx, err := s.db.BeginTx(ctx, nil)
if err != nil {
	return model.Repayment{}, fmt.Errorf("failed to begin transaction: %w", err)
}
defer func() {
	_ = tx.Rollback()
}()

err = tx.QueryRowContext(ctx, createRepaymentQuery, loanID, amount).Scan(
	&savedRepayment.ID,
	&savedRepayment.LoanID,
	&savedRepayment.Amount,
	&savedRepayment.CreatedAt,
)
if err != nil {
	return model.Repayment{}, fmt.Errorf("failed to create repayment: %w", err)
}

_, err = tx.ExecContext(ctx, updateLoanQuery, loan.OutstandingAmount, loan.Status, loan.ID)
if err != nil {
	return model.Repayment{}, fmt.Errorf("failed to update loan after repayment: %w", err)
}

if err := tx.Commit(); err != nil {
	return model.Repayment{}, fmt.Errorf("failed to commit transaction: %w", err)
}
```

### Data integrity constraints

```sql
ALTER TABLE customers
ADD CONSTRAINT customers_email_unique UNIQUE (email);

ALTER TABLE loans
ADD CONSTRAINT loans_principal_amount_positive CHECK (principal_amount > 0),
ADD CONSTRAINT loans_interest_rate_non_negative CHECK (interest_rate >= 0),
ADD CONSTRAINT loans_status_valid CHECK (status IN ('active', 'paid'));

ALTER TABLE repayments
ADD CONSTRAINT repayments_amount_positive CHECK (amount > 0);
```

### Layered architecture

```text
request -> middleware -> handler -> service -> repository -> database -> response
```

### Repository pattern

```go
type CustomerRepository interface {
	Create(ctx context.Context, customer model.Customer) (model.Customer, error)
	GetByID(ctx context.Context, id int) (model.Customer, error)
	List(ctx context.Context) ([]model.Customer, error)
}
```

### Observability basics

```go
func RequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		requestID := fmt.Sprintf("%d", time.Now().UnixNano())
		w.Header().Set("X-Request-ID", requestID)
		ctx := context.WithValue(r.Context(), requestIDKey, requestID)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}
```

```go
func Logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		recorder := &statusRecorder{ResponseWriter: w, statusCode: http.StatusOK}
		next.ServeHTTP(recorder, r)

		log.Printf(
			"request_id=%s method=%s path=%s status=%d duration=%s",
			GetRequestID(r),
			r.Method,
			r.URL.Path,
			recorder.statusCode,
			time.Since(start),
		)
	})
}
```

### Defensive validation across layers

Service validation:

```go
if fullName == "" {
	return model.Customer{}, fmt.Errorf("full_name is required")
}
if email == "" {
	return model.Customer{}, fmt.Errorf("email is required")
}
if phone == "" {
	return model.Customer{}, fmt.Errorf("phone is required")
}
```

Database validation:

```sql
ALTER TABLE repayments
ADD CONSTRAINT repayments_amount_positive CHECK (amount > 0);
```

### Resource-oriented API design

Examples:
- `GET /customers/{id}`
- `GET /customers/{id}/loans`
- `GET /loans/{id}`
- `GET /loans/{id}/repayments`
- `GET /repayments/{id}`

---

## Phase 2 completion checklist

- [x] Postgres connection
- [x] SQL migrations
- [x] repository pattern
- [x] customers, loans, and repayments persisted in Postgres
- [x] richer retrieval endpoints
- [x] middleware
- [x] DB-aware health check
- [x] better error mapping
- [x] transaction-safe repayment flow

---

## Suggested branch names

Phase 1:
```text
feat/phase-1-foundation
```

Phase 1 cleanup:
```text
feat/phase-1-cleanup-json-responses-and-lookups
```

---

## Suggested commit messages

Phase 1:
```text
feat: implement phase 1 foundation for loan management API
```

Phase 1 cleanup:
```text
feat: improve phase 1 with consistent JSON responses and store lookup helpers
```

---

## Suggested PR description template

```md
## Summary

This PR implements or improves a phase of the Go Loan Management API.

## What was added
- project structure
- models
- handlers
- services
- repositories
- middleware
- migrations
- response formatting
- richer endpoints

## Business rules covered
- customer must exist before loan creation
- principal amount must be greater than zero
- interest rate cannot be negative
- repayment amount must be greater than zero
- repayment cannot exceed outstanding balance
- only active loans can accept repayments
- loan status changes to `paid` when fully settled

## Notes
- storage is Postgres-backed in Phase 2
- middleware includes request ID, logging, and recovery
- health check is DB-aware
```

---

## What remains before Phase 3

- general cleanup/refactor
- optional final README refinements

Phase 3 can then focus on:
- authentication
- JWT
- role-based access
- stronger testing
- more advanced architecture improvements
