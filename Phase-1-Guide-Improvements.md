# Go Loan Management API — Phase 1 Guide

## Phase 1 — Beginner / Foundation

### What Phase 1 is for

Phase 1 is about building the **first complete working version** of the Loan Management API using:

- Go basics in real backend code
- `net/http`
- JSON request/response
- structs, slices, maps, functions, methods
- simple layering:
  - handler
  - service
  - model
  - store

At this phase, the goal is **not** production readiness. The goal is to understand the full backend flow clearly:

```text
request -> handler -> service -> store -> response
```

### What we will build in Phase 1

By the end of Phase 1, the API should support:

- `GET /health`
- `POST /customers`
- `POST /loans`
- `GET /loans`
- `POST /repayments`
- `GET /loans/{id}/balance`

### What each part means

#### `model`
This package holds the main data structures of the system.

Examples:
- `Customer`
- `Loan`
- `Repayment`

#### `store`
This package holds in-memory data for now.

Examples:
- slice of customers
- slice of loans
- slice of repayments

#### `service`
This package holds business rules.

Examples:
- validate customer exists before creating loan
- calculate total loan amount
- reject overpayment

#### `handler`
This package handles HTTP.

Examples:
- decode JSON request
- call service
- return JSON response

---

## Step 1 — Create the Phase 1 foundation

Use this structure:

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

## Step 2 — Add the domain models

These should go in the **`internal/model`** package.

### File: `internal/model/customer.go`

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

### File: `internal/model/loan.go`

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

### File: `internal/model/repayment.go`

```go
package model

// Repayment represents a payment made against a loan.
type Repayment struct {
	ID     int     `json:"id"`
	LoanID int     `json:"loan_id"`
	Amount float64 `json:"amount"`
}
```

### Why these belong in `model`
Because they are the core shapes of your application data. They are not HTTP-specific and they are not business logic.

---

## Step 3 — Add the in-memory store

This should go in the **`internal/store`** package.

### File: `internal/store/memory_store.go`

```go
package store

import "go-loan-management-api/internal/model"

// MemoryStore holds application data in memory.
// This is useful for Phase 1 because it avoids database complexity.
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

### Why this belongs in `store`
Because this package is responsible for holding data. In Phase 1, it replaces a database.

---

## Step 4 — Add the health handler

This should go in the **`internal/handler`** package.

### File: `internal/handler/health_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"
)

// HealthHandler is a simple HTTP handler for checking API status.
type HealthHandler struct{}

// GetHealth responds with a simple JSON status.
// This confirms that the server is running.
func (h *HealthHandler) GetHealth(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")

	response := map[string]string{
		"status": "ok",
	}

	_ = json.NewEncoder(w).Encode(response)
}
```

### Why this belongs in `handler`
Because it directly handles an HTTP request and writes an HTTP response.

---

## Step 5 — Wire the server in `main.go`

This should go in the **`cmd/api`** package.

### File: `cmd/api/main.go`

```go
package main

import (
	"log"
	"net/http"

	"go-loan-management-api/internal/handler"
)

func main() {
	// Create the health handler.
	healthHandler := &handler.HealthHandler{}

	// Register routes.
	http.HandleFunc("/health", healthHandler.GetHealth)

	log.Println("server running on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### Why this belongs in `cmd/api`
Because `main.go` is the application entry point. It starts the server and wires the handlers.

---

## Step 6 — Add customer service

This should go in the **`internal/service`** package.

### What this service should do
- validate customer input
- create a customer ID
- save customer into memory store

### File: `internal/service/customer_service.go`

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
	// Remove accidental spaces around input values.
	fullName = strings.TrimSpace(fullName)
	email = strings.TrimSpace(email)
	phone = strings.TrimSpace(phone)

	// Basic validation for Phase 1.
	if fullName == "" {
		return model.Customer{}, fmt.Errorf("full_name is required")
	}
	if email == "" {
		return model.Customer{}, fmt.Errorf("email is required")
	}
	if phone == "" {
		return model.Customer{}, fmt.Errorf("phone is required")
	}

	// Create the customer using the next in-memory ID.
	customer := model.Customer{
		ID:       len(s.store.Customers) + 1,
		FullName: fullName,
		Email:    email,
		Phone:    phone,
	}

	// Save into the in-memory store.
	s.store.Customers = append(s.store.Customers, customer)

	return customer, nil
}
```

### Why this belongs in `service`
Because validation and creation rules are business logic, not HTTP logic.

---

## Step 7 — Add customer handler

This should go in the **`internal/handler`** package.

### File: `internal/handler/customer_handler.go`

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
	// Ensure the endpoint only accepts POST requests.
	if r.Method != http.MethodPost {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	var req CreateCustomerRequest

	// Decode the incoming JSON body into the request struct.
	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		http.Error(w, "invalid request body", http.StatusBadRequest)
		return
	}

	// Call the service layer to apply business logic.
	customer, err := h.service.CreateCustomer(req.FullName, req.Email, req.Phone)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	// Return the created customer as JSON.
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	_ = json.NewEncoder(w).Encode(customer)
}
```

### Why `CreateCustomerRequest` stays here
Because it is HTTP request input, not a core domain model.

---

## Step 8 — Wire customer dependencies in `main.go`

Now update `cmd/api/main.go`.

### File: `cmd/api/main.go`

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
	// Create the in-memory store shared by all services.
	memoryStore := store.NewMemoryStore()

	// Create services.
	customerService := service.NewCustomerService(memoryStore)

	// Create handlers.
	healthHandler := &handler.HealthHandler{}
	customerHandler := handler.NewCustomerHandler(customerService)

	// Register routes.
	http.HandleFunc("/health", healthHandler.GetHealth)
	http.HandleFunc("/customers", customerHandler.CreateCustomer)

	log.Println("server running on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

---

## Step 9 — Run and test

### Run the API

```bash
go run ./cmd/api
```

### Test health

```bash
curl http://localhost:8080/health
```

Expected:

```json
{"status":"ok"}
```

### Test customer creation

```bash
curl -X POST http://localhost:8080/customers \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Paul Mburu",
    "email": "paul@example.com",
    "phone": "0712345678"
  }'
```

Expected response shape:

```json
{
  "id": 1,
  "full_name": "Paul Mburu",
  "email": "paul@example.com",
  "phone": "0712345678"
}
```

### What you have learned so far in Phase 1

At this point you’ve already touched:

- packages
- structs
- constructor functions
- pointers
- slices
- JSON tags
- HTTP handlers
- request decoding
- response encoding
- simple validation
- dependency wiring in `main.go`

### What comes next in Phase 1

The next clean order is:

1. add `LoanService`
2. add `LoanHandler`
3. implement `POST /loans`
4. implement `GET /loans`
5. add `RepaymentService`
6. add `RepaymentHandler`
7. implement `POST /repayments`
8. implement `GET /loans/{id}/balance`

The best next step is **`POST /loans`**, because that introduces your first real business rule: a loan cannot be created unless the customer exists.

---

## Step 10 — Add loan service

This goes in:

`internal/service/loan_service.go`

### Why it belongs there

Because this is business logic:
- validations
- customer existence check
- calculation of total amount
- loan creation rules

### File: `internal/service/loan_service.go`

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
	// Validate the customer ID.
	if customerID <= 0 {
		return model.Loan{}, fmt.Errorf("customer_id must be greater than zero")
	}

	// Validate the principal amount.
	if principalAmount <= 0 {
		return model.Loan{}, fmt.Errorf("principal_amount must be greater than zero")
	}

	// Validate the interest rate.
	if interestRate < 0 {
		return model.Loan{}, fmt.Errorf("interest_rate cannot be negative")
	}

	// Check whether the customer exists in memory.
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

	// Calculate simple interest amount.
	interestAmount := principalAmount * (interestRate / 100)

	// Calculate the total loan amount.
	totalAmount := principalAmount + interestAmount

	// Create the loan.
	loan := model.Loan{
		ID:                len(s.store.Loans) + 1,
		CustomerID:        customerID,
		PrincipalAmount:   principalAmount,
		InterestRate:      interestRate,
		TotalAmount:       totalAmount,
		OutstandingAmount: totalAmount,
		Status:            "active",
	}

	// Save the loan in the in-memory store.
	s.store.Loans = append(s.store.Loans, loan)

	return loan, nil
}

// ListLoans returns all loans currently stored in memory.
func (s *LoanService) ListLoans() []model.Loan {
	return s.store.Loans
}
```

---

## Step 11 — Add loan handler

This goes in:

`internal/handler/loan_handler.go`

### Why it belongs there

Because it handles:
- HTTP method checks
- JSON decoding
- calling service methods
- writing JSON responses

### File: `internal/handler/loan_handler.go`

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
	// Only allow POST requests.
	if r.Method != http.MethodPost {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	var req CreateLoanRequest

	// Decode the request body.
	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		http.Error(w, "invalid request body", http.StatusBadRequest)
		return
	}

	// Call the service layer.
	loan, err := h.service.CreateLoan(req.CustomerID, req.PrincipalAmount, req.InterestRate)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	// Return the created loan.
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	_ = json.NewEncoder(w).Encode(loan)
}

// ListLoans handles GET /loans.
func (h *LoanHandler) ListLoans(w http.ResponseWriter, r *http.Request) {
	// Only allow GET requests.
	if r.Method != http.MethodGet {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	loans := h.service.ListLoans()

	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(loans)
}
```

---

## Step 12 — Update `main.go` to wire loan dependencies

This goes in:

`cmd/api/main.go`

### Updated file: `cmd/api/main.go`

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
	// Create the shared in-memory store.
	memoryStore := store.NewMemoryStore()

	// Create services.
	customerService := service.NewCustomerService(memoryStore)
	loanService := service.NewLoanService(memoryStore)

	// Create handlers.
	healthHandler := &handler.HealthHandler{}
	customerHandler := handler.NewCustomerHandler(customerService)
	loanHandler := handler.NewLoanHandler(loanService)

	// Register routes.
	http.HandleFunc("/health", healthHandler.GetHealth)
	http.HandleFunc("/customers", customerHandler.CreateCustomer)

	// Route /loans to different handler methods based on HTTP method.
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

---

## Step 13 — Run and test

### Start the server

```bash
go run ./cmd/api
```

### Test 1: health

```bash
curl http://localhost:8080/health
```

Expected:

```json
{"status":"ok"}
```

### Test 2: create customer first

You must create a customer before creating a loan.

```bash
curl -X POST http://localhost:8080/customers \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Paul Mburu",
    "email": "paul@example.com",
    "phone": "0712345678"
  }'
```

Expected:

```json
{
  "id": 1,
  "full_name": "Paul Mburu",
  "email": "paul@example.com",
  "phone": "0712345678"
}
```

### Test 3: create loan

```bash
curl -X POST http://localhost:8080/loans \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 1,
    "principal_amount": 10000,
    "interest_rate": 12
  }'
```

Expected response:

```json
{
  "id": 1,
  "customer_id": 1,
  "principal_amount": 10000,
  "interest_rate": 12,
  "total_amount": 11200,
  "outstanding_amount": 11200,
  "status": "active"
}
```

Because:
- interest = `10000 * 12 / 100 = 1200`
- total = `10000 + 1200 = 11200`

### Test 4: list loans

```bash
curl http://localhost:8080/loans
```

Expected:

```json
[
  {
    "id": 1,
    "customer_id": 1,
    "principal_amount": 10000,
    "interest_rate": 12,
    "total_amount": 11200,
    "outstanding_amount": 11200,
    "status": "active"
  }
]
```

### What you just learned

#### In Go language terms
You used:
- structs
- constructor functions
- slices
- loops
- conditions
- package imports
- pointers
- float calculations
- explicit error returns

#### In backend terms
You used:
- HTTP POST and GET
- request parsing
- response writing
- service layer rules
- in-memory persistence
- dependency wiring

### Why the route switch in `main.go` matters

This pattern:

```go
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
```

is useful because the standard `net/http` multiplexer routes by path, not by path + method. So for the same `/loans` path, we manually decide what method should do.

### Small improvement suggestion

Later, we may extract a reusable method check helper, but for now this is good because it makes the logic easy to see.

### What comes next

The next best step is:

#### `POST /repayments`

That will teach:
- finding a loan
- checking whether it exists
- checking whether it is still active
- rejecting overpayment
- updating outstanding balance
- changing status to `paid` when balance reaches zero

That step is one of the most important in Phase 1 because it introduces state changes and stronger business rules.

---

## Step 14 — Add repayment service

This goes in:

`internal/service/repayment_service.go`

### Why it belongs there

Because all the repayment rules are business logic:
- validation
- checking loan state
- updating the loan
- storing the repayment

### File: `internal/service/repayment_service.go`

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
	// Validate loan ID.
	if loanID <= 0 {
		return model.Repayment{}, fmt.Errorf("loan_id must be greater than zero")
	}

	// Validate repayment amount.
	if amount <= 0 {
		return model.Repayment{}, fmt.Errorf("amount must be greater than zero")
	}

	// Find the loan in memory.
	loanIndex := -1
	for i, loan := range s.store.Loans {
		if loan.ID == loanID {
			loanIndex = i
			break
		}
	}

	// Reject if loan does not exist.
	if loanIndex == -1 {
		return model.Repayment{}, fmt.Errorf("loan not found")
	}

	// Get the loan from the store.
	loan := s.store.Loans[loanIndex]

	// Only active loans can accept repayments.
	if loan.Status != "active" {
		return model.Repayment{}, fmt.Errorf("only active loans can accept repayments")
	}

	// Prevent overpayment.
	if amount > loan.OutstandingAmount {
		return model.Repayment{}, fmt.Errorf("repayment cannot exceed outstanding balance")
	}

	// Create the repayment.
	repayment := model.Repayment{
		ID:     len(s.store.Repayments) + 1,
		LoanID: loanID,
		Amount: amount,
	}

	// Save the repayment.
	s.store.Repayments = append(s.store.Repayments, repayment)

	// Update the outstanding balance.
	loan.OutstandingAmount -= amount

	// If the loan is fully paid, update its status.
	if loan.OutstandingAmount == 0 {
		loan.Status = "paid"
	}

	// Write the updated loan back into the in-memory store.
	s.store.Loans[loanIndex] = loan

	return repayment, nil
}
```

---

## Step 15 — Add repayment handler

This goes in:

`internal/handler/repayment_handler.go`

### Why it belongs there

Because it handles:
- incoming HTTP request
- JSON decoding
- calling the service layer
- sending JSON response

### File: `internal/handler/repayment_handler.go`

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
	// Only allow POST requests.
	if r.Method != http.MethodPost {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	var req CreateRepaymentRequest

	// Decode request body.
	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		http.Error(w, "invalid request body", http.StatusBadRequest)
		return
	}

	// Call the business logic layer.
	repayment, err := h.service.AddRepayment(req.LoanID, req.Amount)
	if err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	// Return the created repayment.
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	_ = json.NewEncoder(w).Encode(repayment)
}
```

---

## Step 16 — Add loan balance lookup

We also want:

```http
GET /loans/{id}/balance
```

Since you are still using standard `net/http` without a router like `chi`, we’ll parse the path manually.

### First, extend loan service

This updates:

`internal/service/loan_service.go`

Add this method below `ListLoans()`.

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

So the full file stays the same, just with this extra method added.

### Next, extend loan handler

This updates:

`internal/handler/loan_handler.go`

You’ll need to add two imports:
- `strconv`
- `strings`

#### Updated imports for `internal/handler/loan_handler.go`

```go
import (
	"encoding/json"
	"net/http"
	"strconv"
	"strings"

	"go-loan-management-api/internal/service"
)
```

Now add this method below `ListLoans()`.

```go
// GetLoanBalance handles GET /loans/{id}/balance.
func (h *LoanHandler) GetLoanBalance(w http.ResponseWriter, r *http.Request) {
	// Only allow GET requests.
	if r.Method != http.MethodGet {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	// Expected path format: /loans/{id}/balance
	parts := strings.Split(strings.Trim(r.URL.Path, "/"), "/")

	// We expect exactly 3 parts: loans, {id}, balance
	if len(parts) != 3 || parts[0] != "loans" || parts[2] != "balance" {
		http.Error(w, "invalid path", http.StatusBadRequest)
		return
	}

	// Convert the loan ID from string to int.
	loanID, err := strconv.Atoi(parts[1])
	if err != nil {
		http.Error(w, "invalid loan id", http.StatusBadRequest)
		return
	}

	// Ask the service layer for the balance.
	balance, err := h.service.GetLoanBalance(loanID)
	if err != nil {
		http.Error(w, err.Error(), http.StatusNotFound)
		return
	}

	// Return the balance as JSON.
	w.Header().Set("Content-Type", "application/json")
	_ = json.NewEncoder(w).Encode(map[string]float64{
		"outstanding_balance": balance,
	})
}
```

---

## Step 17 — Update `main.go`

This updates:

`cmd/api/main.go`

### Updated file: `cmd/api/main.go`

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
	// Create the shared in-memory store.
	memoryStore := store.NewMemoryStore()

	// Create services.
	customerService := service.NewCustomerService(memoryStore)
	loanService := service.NewLoanService(memoryStore)
	repaymentService := service.NewRepaymentService(memoryStore)

	// Create handlers.
	healthHandler := &handler.HealthHandler{}
	customerHandler := handler.NewCustomerHandler(customerService)
	loanHandler := handler.NewLoanHandler(loanService)
	repaymentHandler := handler.NewRepaymentHandler(repaymentService)

	// Register routes.
	http.HandleFunc("/health", healthHandler.GetHealth)
	http.HandleFunc("/customers", customerHandler.CreateCustomer)

	// Handle /loans for POST and GET.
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

	// Handle /loans/{id}/balance.
	http.HandleFunc("/loans/", func(w http.ResponseWriter, r *http.Request) {
		if strings.HasSuffix(r.URL.Path, "/balance") {
			loanHandler.GetLoanBalance(w, r)
			return
		}

		http.Error(w, "not found", http.StatusNotFound)
	})

	// Handle repayments.
	http.HandleFunc("/repayments", repaymentHandler.AddRepayment)

	log.Println("server running on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### Why `strings` is imported here
Because we are checking whether the path ends with `/balance`.

---

## Step 18 — Run and test

### Start the server

```bash
go run ./cmd/api
```

### Test 1: create customer

```bash
curl -X POST http://localhost:8080/customers \
  -H "Content-Type: application/json" \
  -d '{
    "full_name": "Paul Mburu",
    "email": "paul@example.com",
    "phone": "0712345678"
  }'
```

Expected:

```json
{
  "id": 1,
  "full_name": "Paul Mburu",
  "email": "paul@example.com",
  "phone": "0712345678"
}
```

### Test 2: create loan

```bash
curl -X POST http://localhost:8080/loans \
  -H "Content-Type: application/json" \
  -d '{
    "customer_id": 1,
    "principal_amount": 10000,
    "interest_rate": 12
  }'
```

Expected:

```json
{
  "id": 1,
  "customer_id": 1,
  "principal_amount": 10000,
  "interest_rate": 12,
  "total_amount": 11200,
  "outstanding_amount": 11200,
  "status": "active"
}
```

### Test 3: check balance before repayment

```bash
curl http://localhost:8080/loans/1/balance
```

Expected:

```json
{
  "outstanding_balance": 11200
}
```

### Test 4: add repayment

```bash
curl -X POST http://localhost:8080/repayments \
  -H "Content-Type: application/json" \
  -d '{
    "loan_id": 1,
    "amount": 2000
  }'
```

Expected:

```json
{
  "id": 1,
  "loan_id": 1,
  "amount": 2000
}
```

### Test 5: check balance again

```bash
curl http://localhost:8080/loans/1/balance
```

Expected:

```json
{
  "outstanding_balance": 9200
}
```

Because:

```text
11200 - 2000 = 9200
```

### Test 6: overpayment should fail

```bash
curl -X POST http://localhost:8080/repayments \
  -H "Content-Type: application/json" \
  -d '{
    "loan_id": 1,
    "amount": 50000
  }'
```

Expected response body:

```text
repayment cannot exceed outstanding balance
```

### Test 7: full settlement

If the remaining balance is `9200`, do:

```bash
curl -X POST http://localhost:8080/repayments \
  -H "Content-Type: application/json" \
  -d '{
    "loan_id": 1,
    "amount": 9200
  }'
```

Then:

```bash
curl http://localhost:8080/loans
```

Expected loan state:

```json
[
  {
    "id": 1,
    "customer_id": 1,
    "principal_amount": 10000,
    "interest_rate": 12,
    "total_amount": 11200,
    "outstanding_amount": 0,
    "status": "paid"
  }
]
```

### What you learned in this step

#### Go language concepts
You used:
- loops with index lookup
- slice mutation by index
- struct copying and reassignment
- string splitting
- string trimming
- integer conversion with `strconv.Atoi`
- explicit error handling

#### Backend concepts
You used:
- state transition
- balance calculation
- overpayment prevention
- status update logic
- path parsing
- service-layer business rules

### Important Go concept here: updating a slice item

This line is very important:

```go
s.store.Loans[loanIndex] = loan
```

Why?

Because after reading:

```go
loan := s.store.Loans[loanIndex]
```

you are working on a copied value.

So after updating `loan.OutstandingAmount` and `loan.Status`, you must write it back into the slice.

That is a very useful Go behavior to understand.

### Where each file belongs

#### `internal/service/repayment_service.go`
Contains repayment business rules.

#### `internal/handler/repayment_handler.go`
Contains repayment HTTP handling.

#### `internal/service/loan_service.go`
Now also includes balance lookup logic.

#### `internal/handler/loan_handler.go`
Now also includes route-path balance handling.

#### `cmd/api/main.go`
Wires everything together.

### What Phase 1 now includes

At this point, you have:

- `GET /health`
- `POST /customers`
- `POST /loans`
- `GET /loans`
- `POST /repayments`
- `GET /loans/{id}/balance`

That is the full original Phase 1 API scope.

### Best next step

Before moving to Phase 2, the smartest next move is a **Phase 1 cleanup pass**:

- improve response format
- return consistent JSON errors
- add `GET /customers`
- add helper methods for finding customer/loan
- reduce repeated method checks
- possibly split route registration a little more cleanly

The most useful next improvement is **consistent JSON response formatting**, because right now success responses are JSON, but error responses are plain text.


---

## Phase 1 Improvement — Consistent JSON Response Formatting

### Why this improvement matters

Initially, the API mixed:
- success responses as JSON
- error responses as plain text using `http.Error`

That makes client integration inconsistent. A cleaner API should return JSON for both success and error cases.

### Goal

Instead of returning a plain-text error like:

```text
customer not found
```

return a consistent JSON error like:

```json
{
  "success": false,
  "message": "customer not found"
}
```

And a success response like:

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

### New package

Create this package:

```text
internal/response/response.go
```

### File: `internal/response/response.go`

```go
package response

import (
	"encoding/json"
	"net/http"
)

// APIResponse is the standard response format for this API.
// It can be used for both success and error responses.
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

### Update: `internal/handler/health_handler.go`

```go
package handler

import (
	"net/http"

	"go-loan-management-api/internal/response"
)

// HealthHandler is a simple HTTP handler for checking API status.
type HealthHandler struct{}

// GetHealth responds with a simple JSON status.
// This confirms that the server is running.
func (h *HealthHandler) GetHealth(w http.ResponseWriter, r *http.Request) {
	response.Success(w, http.StatusOK, "service is running", map[string]string{
		"status": "ok",
	})
}
```

### Update: `internal/handler/customer_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"

	"go-loan-management-api/internal/response"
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
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	var req CreateCustomerRequest

	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid request body")
		return
	}

	customer, err := h.service.CreateCustomer(req.FullName, req.Email, req.Phone)
	if err != nil {
		response.Error(w, http.StatusBadRequest, err.Error())
		return
	}

	response.Success(w, http.StatusCreated, "customer created successfully", customer)
}
```

### Update: `internal/handler/loan_handler.go`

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
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	var req CreateLoanRequest

	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid request body")
		return
	}

	loan, err := h.service.CreateLoan(req.CustomerID, req.PrincipalAmount, req.InterestRate)
	if err != nil {
		response.Error(w, http.StatusBadRequest, err.Error())
		return
	}

	response.Success(w, http.StatusCreated, "loan created successfully", loan)
}

// ListLoans handles GET /loans.
func (h *LoanHandler) ListLoans(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodGet {
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	loans := h.service.ListLoans()
	response.Success(w, http.StatusOK, "loans fetched successfully", loans)
}

// GetLoanBalance handles GET /loans/{id}/balance.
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

	balance, err := h.service.GetLoanBalance(loanID)
	if err != nil {
		response.Error(w, http.StatusNotFound, err.Error())
		return
	}

	response.Success(w, http.StatusOK, "loan balance fetched successfully", map[string]float64{
		"outstanding_balance": balance,
	})
}
```

### Update: `internal/handler/repayment_handler.go`

```go
package handler

import (
	"encoding/json"
	"net/http"

	"go-loan-management-api/internal/response"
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
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		return
	}

	var req CreateRepaymentRequest

	err := json.NewDecoder(r.Body).Decode(&req)
	if err != nil {
		response.Error(w, http.StatusBadRequest, "invalid request body")
		return
	}

	repayment, err := h.service.AddRepayment(req.LoanID, req.Amount)
	if err != nil {
		response.Error(w, http.StatusBadRequest, err.Error())
		return
	}

	response.Success(w, http.StatusCreated, "repayment added successfully", repayment)
}
```

### Update: `cmd/api/main.go`

```go
package main

import (
	"log"
	"net/http"
	"strings"

	"go-loan-management-api/internal/handler"
	"go-loan-management-api/internal/response"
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

	http.HandleFunc("/customers", func(w http.ResponseWriter, r *http.Request) {
		switch r.Method {
		case http.MethodPost:
			customerHandler.CreateCustomer(w, r)
		case http.MethodGet:
			customerHandler.ListCustomers(w, r)
		default:
			response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		}
	})

	http.HandleFunc("/loans", func(w http.ResponseWriter, r *http.Request) {
		switch r.Method {
		case http.MethodPost:
			loanHandler.CreateLoan(w, r)
		case http.MethodGet:
			loanHandler.ListLoans(w, r)
		default:
			response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
		}
	})

	http.HandleFunc("/loans/", func(w http.ResponseWriter, r *http.Request) {
		if strings.HasSuffix(r.URL.Path, "/balance") {
			loanHandler.GetLoanBalance(w, r)
			return
		}

		response.Error(w, http.StatusNotFound, "not found")
	})

	http.HandleFunc("/repayments", repaymentHandler.AddRepayment)

	log.Println("server running on :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### Sample success response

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

### Sample error response

```json
{
  "success": false,
  "message": "full_name is required"
}
```

---

## Phase 1 Improvement — Add `GET /customers`

### Why this improvement matters

Before this improvement, customers could be created but not listed back. Adding `GET /customers` makes the customer flow more complete and reinforces list endpoint design.

### Update: `internal/service/customer_service.go`

Add this method below `CreateCustomer()`:

```go
// ListCustomers returns all customers currently stored in memory.
func (s *CustomerService) ListCustomers() []model.Customer {
	return s.store.Customers
}
```

### Update: `internal/handler/customer_handler.go`

Add this method:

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

### Route update in `cmd/api/main.go`

Make `/customers` handle both `POST` and `GET`:

```go
http.HandleFunc("/customers", func(w http.ResponseWriter, r *http.Request) {
	switch r.Method {
	case http.MethodPost:
		customerHandler.CreateCustomer(w, r)
	case http.MethodGet:
		customerHandler.ListCustomers(w, r)
	default:
		response.Error(w, http.StatusMethodNotAllowed, "method not allowed")
	}
})
```

### Sample response for `GET /customers`

```json
{
  "success": true,
  "message": "customers fetched successfully",
  "data": [
    {
      "id": 1,
      "full_name": "Paul Mburu",
      "email": "paul@example.com",
      "phone": "0712345678"
    },
    {
      "id": 2,
      "full_name": "Jane Doe",
      "email": "jane@example.com",
      "phone": "0700000000"
    }
  ]
}
```

---

## Phase 1 Improvement — Reduce Repeated Lookup Logic

### Why this improvement matters

As the API grows, services should focus on business rules, not repeated slice lookup loops. Moving lookup helpers into the store makes services easier to read and prepares the codebase for a future repository pattern.

### Update: `internal/store/memory_store.go`

```go
package store

import "go-loan-management-api/internal/model"

// MemoryStore holds application data in memory.
// This is useful for Phase 1 because it avoids database complexity.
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

// FindCustomerByID looks up a customer by ID.
// It returns the customer and true if found, otherwise a zero-value customer and false.
func (s *MemoryStore) FindCustomerByID(customerID int) (model.Customer, bool) {
	for _, customer := range s.Customers {
		if customer.ID == customerID {
			return customer, true
		}
	}

	return model.Customer{}, false
}

// FindLoanByID looks up a loan by ID.
// It returns the loan, its index in the slice, and true if found.
func (s *MemoryStore) FindLoanByID(loanID int) (model.Loan, int, bool) {
	for i, loan := range s.Loans {
		if loan.ID == loanID {
			return loan, i, true
		}
	}

	return model.Loan{}, -1, false
}

// UpdateLoan replaces the loan at the given index.
// It returns false if the index is invalid.
func (s *MemoryStore) UpdateLoan(index int, loan model.Loan) bool {
	if index < 0 || index >= len(s.Loans) {
		return false
	}

	s.Loans[index] = loan
	return true
}
```

### Refactor: `internal/service/loan_service.go`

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

	_, found := s.store.FindCustomerByID(customerID)
	if !found {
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

// GetLoanBalance returns the outstanding balance for a given loan ID.
func (s *LoanService) GetLoanBalance(loanID int) (float64, error) {
	if loanID <= 0 {
		return 0, fmt.Errorf("loan_id must be greater than zero")
	}

	loan, _, found := s.store.FindLoanByID(loanID)
	if !found {
		return 0, fmt.Errorf("loan not found")
	}

	return loan.OutstandingAmount, nil
}
```

### Refactor: `internal/service/repayment_service.go`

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

	loan, loanIndex, found := s.store.FindLoanByID(loanID)
	if !found {
		return model.Repayment{}, fmt.Errorf("loan not found")
	}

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

	updated := s.store.UpdateLoan(loanIndex, loan)
	if !updated {
		return model.Repayment{}, fmt.Errorf("failed to update loan")
	}

	return repayment, nil
}
```

### What this refactor improves

- services become easier to read
- repeated lookup logic is removed
- store responsibilities are clearer
- the code is better prepared for repository-based persistence in Phase 2

---

## Updated Phase 1 Status

At this point, Phase 1 includes:

- `GET /health`
- `POST /customers`
- `GET /customers`
- `POST /loans`
- `GET /loans`
- `POST /repayments`
- `GET /loans/{id}/balance`

And the codebase now has:
- consistent JSON success/error responses
- cleaner list endpoints
- reusable in-memory lookup helpers
- reduced service duplication
