# Chapter 3: Splitting the Monolith

## Introduction

You've learned what microservices are and how to model them. But here's the reality: most companies don't start with microservices. They start with a monolith that grows over time until it becomes difficult to maintain, deploy, and scale.

This chapter is about **evolution, not revolution**. We'll explore practical, incremental strategies for breaking apart existing monolithic applications into microservices without destroying your business in the process.

**What You'll Learn:**
- Why and when to split a monolith
- Patterns for safe decomposition
- How to migrate data and functionality gradually
- Common pitfalls and how to avoid them
- Real-world migration stories

**Important**: Splitting a monolith is risky and complex. We'll focus on minimizing risk through incremental, reversible changes.

## Should You Split Your Monolith?

Before we discuss *how* to split, let's discuss *if* you should.

### Signs You Might Need Microservices

```
✅ GOOD REASONS TO SPLIT:

1. Deployment bottlenecks
   • Takes days to deploy simple changes
   • Must coordinate releases across teams
   • Frequent deployment failures

2. Scaling challenges
   • Need to scale one feature, must scale entire app
   • Running out of vertical scaling options
   • Different components have wildly different load

3. Team coordination problems
   • Multiple teams stepping on each other's code
   • Merge conflicts daily
   • Slow feature delivery due to coordination

4. Technology limitations
   • Stuck with legacy tech stack
   • Can't adopt new technologies
   • Need different languages for different problems

5. Clear domain boundaries
   • Application naturally divides into distinct areas
   • Teams aligned to business capabilities
```

### Signs You Should Keep Your Monolith

```
❌ BAD REASONS TO SPLIT:

1. "Everyone else is doing it"
   • Microservices are trendy
   • Resume-driven development

2. Small team (< 10 developers)
   • Microservices overhead not worth it
   • Better to focus on business features

3. Unclear domains
   • Can't identify clear service boundaries
   • High coupling throughout codebase

4. No operational maturity
   • No CI/CD pipelines
   • No monitoring/logging infrastructure
   • No containerization experience

5. It's working fine
   • Monolith meeting current needs
   • Fast development and deployment
   • Happy team and customers
```

### The "Monolith First" Strategy

**Recommendation**: Start with a well-structured monolith, extract microservices later when needed.

```
Phase 1: Modular Monolith (Start here)
┌────────────────────────────────────┐
│        Monolithic Application      │
│                                    │
│  ┌──────────┐  ┌──────────┐       │
│  │  User    │  │ Product  │       │
│  │  Module  │  │  Module  │       │
│  └──────────┘  └──────────┘       │
│  ┌──────────┐  ┌──────────┐       │
│  │  Order   │  │ Payment  │       │
│  │  Module  │  │  Module  │       │
│  └──────────┘  └──────────┘       │
└────────────────────────────────────┘

Benefits:
• Clear module boundaries (preparation for later split)
• Simple deployment and testing
• Lower operational overhead
• Fast development


Phase 2: Gradual Extraction (When pain points emerge)
┌──────────────────────┐  ┌─────────────────┐
│  Monolith (Smaller)  │  │  Auth Service   │
│  ┌────────┐          │  │  (Extracted)    │
│  │Product │          │  └─────────────────┘
│  └────────┘          │  
│  ┌────────┐          │  ┌─────────────────┐
│  │ Order  │          │  │ Payment Service │
│  └────────┘          │  │  (Extracted)    │
└──────────────────────┘  └─────────────────┘


Phase 3: Full Microservices (If needed)
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│  User   │ │Product  │ │  Order  │ │ Payment │
│ Service │ │ Service │ │ Service │ │ Service │
└─────────┘ └─────────┘ └─────────┘ └─────────┘
```

**Key Insight**: You can stop at any phase. Many successful companies operate with a hybrid approach—some services extracted, others remain in the monolith.

## The Strangler Fig Pattern: Fundamental Migration Strategy

The **Strangler Fig Pattern** (named after a tree that grows around and eventually replaces its host) is the safest way to migrate from monolith to microservices.

### How It Works

```
Step 1: Original Monolith
┌─────────────────────────────────┐
│         Monolith                │
│                                 │
│  Feature A                      │
│  Feature B                      │
│  Feature C                      │
│                                 │
└─────────────────────────────────┘
         ▲
         │
      All traffic


Step 2: Intercept Traffic
┌──────────────┐
│    Proxy     │  ← New routing layer
│   (Routing)  │
└──────┬───────┘
       │
       ├──────────────────────────┐
       ▼                          ▼
┌─────────────┐           ┌─────────────┐
│  Monolith   │           │ New Service │
│             │           │  Feature A  │
│  Feature A  │           │   (New)     │
│  Feature B  │           └─────────────┘
│  Feature C  │
└─────────────┘

• Feature A requests → New service
• Feature B, C → Still monolith


Step 3: Gradually Extract
┌──────────────┐
│    Proxy     │
└──────┬───────┘
       │
       ├─────────┬────────────┬─────────┐
       ▼         ▼            ▼         ▼
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│ Service │ │ Service │ │Monolith │ │ Service │
│    A    │ │    B    │ │         │ │    C    │
└─────────┘ └─────────┘ │(Shrinks)│ └─────────┘
                        └─────────┘


Step 4: Complete (Optional)
┌──────────────┐
│  API Gateway │
└──────┬───────┘
       │
       ├─────────┬────────────┬─────────┐
       ▼         ▼            ▼         ▼
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│ Service │ │ Service │ │ Service │ │ Service │
│    A    │ │    B    │ │    C    │ │    D    │
└─────────┘ └─────────┘ └─────────┘ └─────────┘

Monolith fully replaced (if desired)
```

### Benefits of Strangler Fig

1. **Incremental**: Migrate one piece at a time
2. **Reversible**: Can roll back individual services
3. **Low Risk**: Failures isolated to one service
4. **Continuous Delivery**: Business keeps running during migration
5. **Learning**: Learn from each extraction before next one

### Real-World Example: Soundcloud

Soundcloud migrated from Ruby on Rails monolith to microservices over several years:

```
Year 1:
• Built new auth service
• Routed all authentication through new service
• Monolith still did everything else

Year 2:
• Extracted audio upload service
• Extracted streaming service
• Still running monolith for other features

Year 3-5:
• Gradually extracted more services
• Never had a "big bang" migration
• Monolith became smaller over time

Result:
• Continuous operation during migration
• Learned lessons incrementally
• Could roll back problematic extractions
```

## Step-by-Step Extraction Process

Let's walk through a detailed example of extracting one service.

### Example Scenario: E-Commerce Monolith

**Current State:**
```
┌────────────────────────────────────────────┐
│          E-Commerce Monolith               │
│                                            │
│  User Management                           │
│  • Registration, login, profiles           │
│                                            │
│  Product Catalog                           │
│  • Products, categories, search            │
│                                            │
│  Shopping Cart                             │
│  • Add/remove items, calculate totals      │
│                                            │
│  Order Processing                          │
│  • Checkout, order creation, tracking      │
│                                            │
│  Payment                                   │
│  • Payment processing, refunds             │
│                                            │
│  Single Database (PostgreSQL)              │
└────────────────────────────────────────────┘
```

**Goal**: Extract Payment functionality into a separate microservice.

### Phase 1: Preparation (Weeks 1-2)

#### Step 1.1: Create Seam in the Code

A **seam** is a clear interface between the code you want to extract and the rest of the monolith.

**Before (Tight Coupling):**
```go
// Scattered payment code throughout monolith
package main

import (
	"database/sql"
	"github.com/stripe/stripe-go/v74"
	stripe_client "github.com/stripe/stripe-go/v74/client"
)

type OrderController struct {
	db *sql.DB
}

func (c *OrderController) Checkout(orderID string) (map[string]interface{}, error) {
	var order Order
	err := c.db.QueryRow("SELECT * FROM orders WHERE id = $1", orderID).Scan(
		&order.ID, &order.Total, &order.CardToken,
	)
	if err != nil {
		return nil, err
	}

	// Payment code mixed in
	sc := &stripe_client.API{}
	sc.Init(apiKey, nil)
	charge, err := sc.Charges.New(&stripe.ChargeParams{
		Amount:   stripe.Int64(int64(order.Total * 100)),
		Currency: stripe.String(string(stripe.CurrencyUSD)),
		Source:   &stripe.SourceParams{Token: stripe.String(order.CardToken)},
	})
	if err != nil {
		return nil, err
	}

	// Update order directly
	_, err = c.db.Exec("UPDATE orders SET payment_status = $1 WHERE id = $2",
		"paid", orderID)
	if err != nil {
		return nil, err
	}

	return map[string]interface{}{"status": "success"}, nil
}
```

**After (Clear Seam):**
```go
// Create PaymentService interface within monolith
package main

import (
	"database/sql"
	"github.com/stripe/stripe-go/v74"
	stripe_client "github.com/stripe/stripe-go/v74/client"
)

// PaymentService - Seam: All payment logic goes through this interface.
// Later, we'll replace this with a remote service call.
type PaymentService struct {
	stripeClient *stripe_client.API
}

type PaymentResult struct {
	Success       bool
	TransactionID string
	Amount        float64
}

func NewPaymentService(apiKey string) *PaymentService {
	sc := &stripe_client.API{}
	sc.Init(apiKey, nil)
	return &PaymentService{stripeClient: sc}
}

func (s *PaymentService) ProcessPayment(orderID string, amount float64, cardToken string) (*PaymentResult, error) {
	// All payment logic encapsulated here
	charge, err := s.stripeClient.Charges.New(&stripe.ChargeParams{
		Amount:   stripe.Int64(int64(amount * 100)),
		Currency: stripe.String(string(stripe.CurrencyUSD)),
		Source:   &stripe.SourceParams{Token: stripe.String(cardToken)},
	})
	if err != nil {
		return nil, err
	}

	return &PaymentResult{
		Success:       true,
		TransactionID: charge.ID,
		Amount:        float64(charge.Amount) / 100,
	}, nil
}

func (s *PaymentService) RefundPayment(transactionID string) error {
	// Refund logic
	return nil
}

// OrderController now uses PaymentService
type OrderController struct {
	db             *sql.DB
	paymentService *PaymentService
}

func NewOrderController(db *sql.DB, paymentService *PaymentService) *OrderController {
	return &OrderController{
		db:             db,
		paymentService: paymentService, // Inject dependency
	}
}

func (c *OrderController) Checkout(orderID string) (*PaymentResult, error) {
	var order Order
	err := c.db.QueryRow("SELECT id, total, card_token FROM orders WHERE id = $1", orderID).Scan(
		&order.ID, &order.Total, &order.CardToken,
	)
	if err != nil {
		return nil, err
	}

	// Call through seam
	result, err := c.paymentService.ProcessPayment(
		order.ID,
		order.Total,
		order.CardToken,
	)
	if err != nil {
		return nil, err
	}

	if result.Success {
		_, err = c.db.Exec("UPDATE orders SET payment_status = $1, transaction_id = $2 WHERE id = $3",
			"paid", result.TransactionID, orderID)
		if err != nil {
			return nil, err
		}
	}

	return result, nil
}
```

**Benefits:**
- All payment code now in one place
- Clear interface (can be replaced later)
- Rest of codebase doesn't know payment implementation details

#### Step 1.2: Identify Data Dependencies

Map out what data the payment functionality needs:

```
PAYMENT DATA NEEDS:

Owns (Will move to new service):
├── payments table
│   ├── payment_id
│   ├── transaction_id
│   ├── amount
│   ├── currency
│   ├── status
│   └── created_at
│
└── payment_methods table
    ├── method_id
    ├── user_id (reference)
    ├── card_last_four
    ├── card_type
    └── expiry_date

References (Stays in monolith):
├── orders.order_id (reference only)
└── users.user_id (reference only)

Shared (Problem!):
└── transaction_log table
    Used by both payment and order services
    → Need to decide who owns it
```

**Decision Matrix:**

```
Data Migration Options:

Option 1: Copy Data
┌─────────────┐         ┌─────────────┐
│  Monolith   │         │   Payment   │
│             │         │   Service   │
│  orders ──────────────→  orders     │
│  (master)   │  sync   │  (replica)  │
└─────────────┘         └─────────────┘

Option 2: Reference by ID
┌─────────────┐         ┌─────────────┐
│  Monolith   │         │   Payment   │
│             │         │   Service   │
│  orders     │         │             │
│  (keeps)    │         │  payments   │
│             │         │  (stores    │
│             │         │   order_id) │
└─────────────┘         └─────────────┘
                 API calls when
               payment needs order data

Option 3: Move Data
┌─────────────┐         ┌─────────────┐
│  Monolith   │         │   Payment   │
│             │         │   Service   │
│  orders     │         │  payments   │
│  (no longer │         │  orders     │
│   has       │         │  (moved)    │
│   orders)   │         │             │
└─────────────┘         └─────────────┘
```

**For Payment Service:**
- **Move**: `payments`, `payment_methods` tables (Payment service owns)
- **Reference**: `user_id`, `order_id` (stored as IDs, fetch via API when needed)

#### Step 1.3: Set Up Monitoring

Before making changes, establish visibility:

```go
// Add metrics to track payment operations
package main

import (
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var (
	paymentProcessCalls = promauto.NewCounter(prometheus.CounterOpts{
		Name: "payment_process_calls_total",
		Help: "Total number of payment process calls",
	})

	paymentProcessSuccess = promauto.NewCounter(prometheus.CounterOpts{
		Name: "payment_process_success_total",
		Help: "Total number of successful payment processes",
	})

	paymentProcessFailure = promauto.NewCounter(prometheus.CounterOpts{
		Name: "payment_process_failure_total",
		Help: "Total number of failed payment processes",
	})

	paymentProcessDuration = promauto.NewHistogram(prometheus.HistogramOpts{
		Name:    "payment_process_duration_seconds",
		Help:    "Duration of payment processing",
		Buckets: prometheus.DefBuckets,
	})
)

type PaymentService struct {
	// fields...
}

func (s *PaymentService) ProcessPayment(orderID string, amount float64, cardToken string) (*PaymentResult, error) {
	// Track calls
	paymentProcessCalls.Inc()

	start := time.Now()
	defer func() {
		// Track latency
		duration := time.Since(start).Seconds()
		paymentProcessDuration.Observe(duration)
	}()

	result, err := s.doPayment(amount, cardToken)
	if err != nil {
		paymentProcessFailure.Inc()
		return nil, err
	}

	paymentProcessSuccess.Inc()
	return result, nil
}
```

**Metrics to Track:**
- Number of payment calls
- Success/failure rates
- Latency (how long payments take)
- Error types

**Why**: After extraction, you'll compare these metrics to ensure the new service performs similarly.

### Phase 2: Build and Test New Service (Weeks 3-4)

#### Step 2.1: Create New Microservice

Build the new payment service alongside the monolith:

```
Project Structure:

payment-service/
├── src/
│   ├── api/
│   │   └── payment_routes.py      # REST API endpoints
│   ├── domain/
│   │   ├── payment.py             # Business logic
│   │   └── payment_repository.py  # Data access
│   ├── infrastructure/
│   │   ├── stripe_gateway.py      # External API
│   │   └── database.py            # DB connection
│   └── main.py                    # Application entry
├── tests/
│   ├── unit/
│   ├── integration/
│   └── contract/                  # Contract tests with monolith
├── Dockerfile
├── requirements.txt
└── README.md
```

**Example Payment Service:**

```go
// payment_service/src/api/payment_routes.go
package api

import (
	"encoding/json"
	"net/http"

	"github.com/gorilla/mux"
	"payment-service/domain"
)

type PaymentAPI struct {
	paymentService *domain.PaymentService
}

func NewPaymentAPI(paymentService *domain.PaymentService) *PaymentAPI {
	return &PaymentAPI{paymentService: paymentService}
}

type ProcessPaymentRequest struct {
	OrderID   string  `json:"order_id"`
	Amount    float64 `json:"amount"`
	Currency  string  `json:"currency"`
	CardToken string  `json:"card_token"`
}

// POST /api/v1/payments
func (a *PaymentAPI) ProcessPayment(w http.ResponseWriter, r *http.Request) {
	var req ProcessPaymentRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	result, err := a.paymentService.ProcessPayment(
		req.OrderID,
		req.Amount,
		req.Currency,
		req.CardToken,
	)
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(result)
}

// GET /api/v1/payments/{payment_id}
func (a *PaymentAPI) GetPayment(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	paymentID := vars["payment_id"]

	payment, err := a.paymentService.GetPayment(paymentID)
	if err != nil {
		http.Error(w, err.Error(), http.StatusNotFound)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(payment)
}

// POST /api/v1/payments/{payment_id}/refund
func (a *PaymentAPI) RefundPayment(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	paymentID := vars["payment_id"]

	result, err := a.paymentService.RefundPayment(paymentID)
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(result)
}

func (a *PaymentAPI) RegisterRoutes(router *mux.Router) {
	router.HandleFunc("/api/v1/payments", a.ProcessPayment).Methods("POST")
	router.HandleFunc("/api/v1/payments/{payment_id}", a.GetPayment).Methods("GET")
	router.HandleFunc("/api/v1/payments/{payment_id}/refund", a.RefundPayment).Methods("POST")
}
```

```go
// payment_service/src/domain/payment.go
package domain

import (
	"errors"
	"payment-service/infrastructure"
	"payment-service/repository"
)

type PaymentService struct {
	stripeGateway *infrastructure.StripeGateway
	repository    *repository.PaymentRepository
}

func NewPaymentService(gateway *infrastructure.StripeGateway, repo *repository.PaymentRepository) *PaymentService {
	return &PaymentService{
		stripeGateway: gateway,
		repository:    repo,
	}
}

type PaymentResponse struct {
	PaymentID     string `json:"payment_id"`
	Status        string `json:"status"`
	TransactionID string `json:"transaction_id"`
}

func (s *PaymentService) ProcessPayment(orderID string, amount float64, currency, cardToken string) (*PaymentResponse, error) {
	// Business logic
	if amount <= 0 {
		return nil, errors.New("amount must be positive")
	}

	// Call payment gateway
	transaction, err := s.stripeGateway.Charge(
		amount,
		currency,
		cardToken,
	)
	if err != nil {
		return nil, err
	}

	// Save to database
	payment := &repository.Payment{
		OrderID:       orderID,
		TransactionID: transaction.ID,
		Amount:        amount,
		Currency:      currency,
		Status:        "completed",
		Gateway:       "stripe",
	}

	savedPayment, err := s.repository.Save(payment)
	if err != nil {
		return nil, err
	}

	return &PaymentResponse{
		PaymentID:     savedPayment.ID,
		Status:        "success",
		TransactionID: transaction.ID,
	}, nil
}
```

#### Step 2.2: Set Up Separate Database

Create a new database for the payment service:

```sql
-- payment_service database

CREATE TABLE payments (
    payment_id VARCHAR(50) PRIMARY KEY,
    order_id VARCHAR(50) NOT NULL,      -- Reference to order (no foreign key!)
    transaction_id VARCHAR(100),
    amount DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    status VARCHAR(20) NOT NULL,
    gateway VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_payments_order ON payments(order_id);
CREATE INDEX idx_payments_status ON payments(status);

CREATE TABLE payment_methods (
    method_id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50) NOT NULL,       -- Reference to user (no foreign key!)
    card_last_four VARCHAR(4),
    card_type VARCHAR(20),
    expiry_month INT,
    expiry_year INT,
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_payment_methods_user ON payment_methods(user_id);
```

**Key Point**: Notice there are NO foreign key constraints to the monolith's database. We store IDs, but don't enforce referential integrity across databases.

#### Step 2.3: Migrate Data

Copy existing payment data from monolith to new service:

```go
// migration_script.go
// One-time data migration from monolith to payment service.
// Run this during low-traffic period.
package main

import (
	"database/sql"
	"fmt"
	"log"

	_ "github.com/lib/pq"
)

type Payment struct {
	ID            string
	OrderID       string
	TransactionID string
	Amount        float64
	Currency      string
	Status        string
	CreatedAt     string
}

type PaymentMethod struct {
	ID           string
	UserID       string
	CardLastFour string
	CardType     string
	IsDefault    bool
	CreatedAt    string
}

func connectToMonolith() (*sql.DB, error) {
	return sql.Open("postgres", "postgres://user:pass@monolith:5432/monolith_db")
}

func connectToPaymentService() (*sql.DB, error) {
	return sql.Open("postgres", "postgres://user:pass@payment-service:5432/payment_db")
}

func migratePayments() error {
	// Connect to both databases
	monolithDB, err := connectToMonolith()
	if err != nil {
		return fmt.Errorf("failed to connect to monolith: %w", err)
	}
	defer monolithDB.Close()

	paymentDB, err := connectToPaymentService()
	if err != nil {
		return fmt.Errorf("failed to connect to payment service: %w", err)
	}
	defer paymentDB.Close()

	// Copy payments
	rows, err := monolithDB.Query("SELECT id, order_id, transaction_id, amount, currency, status, created_at FROM payments")
	if err != nil {
		return fmt.Errorf("failed to query payments: %w", err)
	}
	defer rows.Close()

	var payments []Payment
	for rows.Next() {
		var p Payment
		if err := rows.Scan(&p.ID, &p.OrderID, &p.TransactionID, &p.Amount, &p.Currency, &p.Status, &p.CreatedAt); err != nil {
			return err
		}
		payments = append(payments, p)
	}

	for _, payment := range payments {
		_, err := paymentDB.Exec(`
			INSERT INTO payments (
				payment_id, order_id, transaction_id,
				amount, currency, status, created_at
			) VALUES ($1, $2, $3, $4, $5, $6, $7)
		`,
			payment.ID,
			payment.OrderID,
			payment.TransactionID,
			payment.Amount,
			payment.Currency,
			payment.Status,
			payment.CreatedAt,
		)
		if err != nil {
			return fmt.Errorf("failed to insert payment %s: %w", payment.ID, err)
		}
	}

	fmt.Printf("Migrated %d payments\n", len(payments))

	// Copy payment methods
	rowsMethods, err := monolithDB.Query("SELECT id, user_id, card_last_four, card_type, is_default, created_at FROM payment_methods")
	if err != nil {
		return fmt.Errorf("failed to query payment methods: %w", err)
	}
	defer rowsMethods.Close()

	var methods []PaymentMethod
	for rowsMethods.Next() {
		var m PaymentMethod
		if err := rowsMethods.Scan(&m.ID, &m.UserID, &m.CardLastFour, &m.CardType, &m.IsDefault, &m.CreatedAt); err != nil {
			return err
		}
		methods = append(methods, m)
	}

	for _, method := range methods {
		_, err := paymentDB.Exec(`
			INSERT INTO payment_methods (
				method_id, user_id, card_last_four,
				card_type, is_default, created_at
			) VALUES ($1, $2, $3, $4, $5, $6)
		`,
			method.ID,
			method.UserID,
			method.CardLastFour,
			method.CardType,
			method.IsDefault,
			method.CreatedAt,
		)
		if err != nil {
			return fmt.Errorf("failed to insert payment method %s: %w", method.ID, err)
		}
	}

	fmt.Printf("Migrated %d payment methods\n", len(methods))
	return nil
}

func main() {
	if err := migratePayments(); err != nil {
		log.Fatal(err)
	}
}
```

### Phase 3: Dark Launch (Week 5)

**Dark Launch**: New service runs in production but isn't handling real traffic yet.

#### Step 3.1: Deploy Service (Shadow Mode)

```
┌──────────────┐
│   Monolith   │
│              │
│  Payment     │ ← Still handles all production traffic
│  Logic       │
└──────────────┘

┌──────────────┐
│   Payment    │
│   Service    │ ← Running but not used yet
│   (Dark)     │    (can test in production environment)
└──────────────┘
```

**Benefits:**
- Test deployment process
- Verify infrastructure works
- Test service in production environment
- No risk (not handling real traffic)

#### Step 3.2: Parallel Run (Validation)

Send traffic to BOTH old and new code, compare results:

```go
// In monolith
package main

import (
	"encoding/json"
	"log"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var (
	paymentComparisonMismatch = promauto.NewCounter(prometheus.CounterOpts{
		Name: "payment_comparison_mismatch_total",
		Help: "Total payment comparison mismatches",
	})

	paymentComparisonMatch = promauto.NewCounter(prometheus.CounterOpts{
		Name: "payment_comparison_match_total",
		Help: "Total payment comparison matches",
	})

	paymentNewServiceError = promauto.NewCounter(prometheus.CounterOpts{
		Name: "payment_new_service_error_total",
		Help: "Total new payment service errors",
	})
)

type PaymentService struct {
	newServiceClient *PaymentServiceClient
}

func NewPaymentService() *PaymentService {
	return &PaymentService{
		newServiceClient: NewPaymentServiceClient("https://payment-service.internal"),
	}
}

func (s *PaymentService) ProcessPayment(orderID string, amount float64, cardToken string) (*PaymentResult, error) {
	// OLD: Execute existing logic (production)
	oldResult, err := s.processPaymentOld(orderID, amount, cardToken)
	if err != nil {
		return nil, err
	}

	// NEW: Call new service (shadow, don't use result yet)
	go func() {
		newResult, err := s.newServiceClient.ProcessPayment(orderID, amount, cardToken)
		if err != nil {
			// New service failed, but we don't care yet
			log.Printf("New payment service error: %v", err)
			paymentNewServiceError.Inc()
			return
		}

		// Compare results
		oldJSON, _ := json.Marshal(oldResult)
		newJSON, _ := json.Marshal(newResult)

		if string(oldJSON) != string(newJSON) {
			log.Printf("Payment mismatch for order %s", orderID)
			paymentComparisonMismatch.Inc()
		} else {
			paymentComparisonMatch.Inc()
		}
	}()

	// IMPORTANT: Return old result (production still uses old code)
	return oldResult, nil
}

func (s *PaymentService) processPaymentOld(orderID string, amount float64, cardToken string) (*PaymentResult, error) {
	// Old implementation
	return &PaymentResult{}, nil
}
```

**Monitor:**
- Do results match?
- Is new service's latency acceptable?
- Any errors in new service?

**Duration**: Run for days or weeks until confident.

### Phase 4: Cutover (Week 6)

#### Step 4.1: Gradual Traffic Shift (Canary Release)

Slowly shift production traffic to new service:

```
Day 1: 1% traffic to new service
┌──────────────┐
│    Proxy     │
└──────┬───────┘
       │
       ├─────── 1% ──────┐
       │                 ▼
       │          ┌──────────────┐
       │          │   Payment    │
       │          │   Service    │
       │          └──────────────┘
       │
       └─────── 99% ─────┐
                         ▼
                  ┌──────────────┐
                  │   Monolith   │
                  └──────────────┘


Day 3: 10% traffic (if metrics good)
Day 5: 50% traffic
Day 7: 100% traffic (full cutover)
```

**Implementation with Feature Flag:**

```go
// In monolith
package main

import (
	"math/rand"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var (
	paymentRoutedToNewService = promauto.NewCounter(prometheus.CounterOpts{
		Name: "payment_routed_to_new_service_total",
		Help: "Total payments routed to new service",
	})

	paymentRoutedToOldCode = promauto.NewCounter(prometheus.CounterOpts{
		Name: "payment_routed_to_old_code_total",
		Help: "Total payments routed to old code",
	})
)

type PaymentService struct {
	newServiceClient *PaymentServiceClient
	config           *Config
}

func (s *PaymentService) ProcessPayment(orderID string, amount float64, cardToken string) (*PaymentResult, error) {
	// Feature flag determines routing
	useNewService := s.shouldUseNewService()

	var result *PaymentResult
	var err error

	if useNewService {
		// Route to new service
		result, err = s.newServiceClient.ProcessPayment(orderID, amount, cardToken)
		paymentRoutedToNewService.Inc()
	} else {
		// Use old code
		result, err = s.processPaymentOld(orderID, amount, cardToken)
		paymentRoutedToOldCode.Inc()
	}

	return result, err
}

func (s *PaymentService) shouldUseNewService() bool {
	// Read from feature flag service or config
	rolloutPercentage := s.config.GetInt("payment_service_rollout", 0)
	return rand.Float64()*100 < float64(rolloutPercentage)
}

// Config service
// Day 1: payment_service_rollout = 1
// Day 3: payment_service_rollout = 10
// Day 5: payment_service_rollout = 50
// Day 7: payment_service_rollout = 100
```

#### Step 4.2: Monitor Closely

**Key Metrics Dashboard:**

```
┌───────────────────────────────────────────┐
│     Payment Service Migration             │
├───────────────────────────────────────────┤
│                                           │
│  Traffic Split:                           │
│  Old: ████████░░ 80%                      │
│  New: ██░░░░░░░░ 20%                      │
│                                           │
│  Success Rate:                            │
│  Old: 99.5%  ✓                            │
│  New: 99.4%  ⚠️ (Slightly lower)          │
│                                           │
│  Latency (P95):                           │
│  Old: 150ms                               │
│  New: 180ms  ⚠️ (30ms slower)             │
│                                           │
│  Error Rate:                              │
│  Old: 0.5%                                │
│  New: 0.6%  ⚠️                             │
│                                           │
└───────────────────────────────────────────┘
```

**Decision Points:**

```
✅ Continue rollout if:
   • Success rates similar (within 0.5%)
   • Latency acceptable (< 50ms difference)
   • Error rates not increasing
   • No customer complaints

❌ Halt rollout if:
   • Success rate drops > 1%
   • Latency increases > 100ms
   • New errors appearing
   • Customer complaints spike

🔄 Rollback if:
   • Critical bugs discovered
   • System instability
   • Data inconsistencies
```

#### Step 4.3: Complete Cutover

Once 100% traffic on new service for several days without issues:

```go
// Remove old code
package main

type PaymentService struct {
	paymentServiceClient *PaymentServiceClient
}

func NewPaymentService() *PaymentService {
	// Only talk to new service now
	return &PaymentService{
		paymentServiceClient: NewPaymentServiceClient("https://payment-service.internal"),
	}
}

func (s *PaymentService) ProcessPayment(orderID string, amount float64, cardToken string) (*PaymentResult, error) {
	// Simply delegate to new service
	return s.paymentServiceClient.ProcessPayment(orderID, amount, cardToken)
}
```

### Phase 5: Cleanup (Week 7+)

#### Step 5.1: Remove Old Code

```go
# Delete old payment processing code from monolith
# No longer needed since everything goes through new service
```

#### Step 5.2: Drop Old Database Tables

```sql
-- In monolith database
-- Wait 30+ days after cutover before dropping!

-- First, take a backup
pg_dump monolith_db --table=payments --table=payment_methods > backup.sql

-- Then drop tables
DROP TABLE IF EXISTS payments CASCADE;
DROP TABLE IF EXISTS payment_methods CASCADE;
```

**Why wait 30 days?** In case you need to roll back or compare data.

#### Step 5.3: Documentation

Update documentation:

```markdown
# Payment Processing

## Architecture
Payment processing is now handled by the Payment Service.

## API
Base URL: https://payment-service.internal/api/v1

### Process Payment
POST /payments
{
  "order_id": "string",
  "amount": number,
  "currency": "string",
  "card_token": "string"
}

### Get Payment
GET /payments/{payment_id}

### Refund
POST /payments/{payment_id}/refund

## Team
Owner: Payments Team (@payments-team)
On-call: payments-oncall@company.com

## Runbooks
- [Payment Service Deployment](link)
- [Troubleshooting Payment Failures](link)
- [Rollback Procedure](link)
```

## Common Migration Patterns

### Pattern 1: Branch by Abstraction

Create abstraction layer, switch implementations:

```go
// Step 1: Define abstraction
package main

import "errors"

type PaymentProcessor interface {
	Process(orderID string, amount float64, cardToken string) (*PaymentResult, error)
}

// Step 2: Old implementation
type MonolithPaymentProcessor struct {
	// old monolith dependencies
}

func (p *MonolithPaymentProcessor) Process(orderID string, amount float64, cardToken string) (*PaymentResult, error) {
	// Old monolith code
	return &PaymentResult{}, nil
}

// Step 3: New implementation
type MicroservicePaymentProcessor struct {
	client *PaymentServiceClient
}

func NewMicroservicePaymentProcessor(client *PaymentServiceClient) *MicroservicePaymentProcessor {
	return &MicroservicePaymentProcessor{client: client}
}

func (p *MicroservicePaymentProcessor) Process(orderID string, amount float64, cardToken string) (*PaymentResult, error) {
	// Call new service
	return p.client.ProcessPayment(orderID, amount, cardToken)
}

// Step 4: Switch via configuration
func GetPaymentProcessor(config *Config) (PaymentProcessor, error) {
	if config.GetBool("use_new_payment_service", false) {
		client := NewPaymentServiceClient("https://payment-service.internal")
		return NewMicroservicePaymentProcessor(client), nil
	}
	return &MonolithPaymentProcessor{}, nil
}

// Usage (same everywhere, regardless of implementation)
func main() {
	processor, err := GetPaymentProcessor(config)
	if err != nil {
		panic(err)
	}

	result, err := processor.Process(orderID, amount, cardToken)
	if err != nil {
		// handle error
	}
	// use result
}
```

### Pattern 2: Change Data Capture (CDC)

Keep databases in sync during transition:

```
┌──────────────────────┐
│  Monolith Database   │
│                      │
│  INSERT payment      │
│  UPDATE payment      │
└──────────┬───────────┘
           │
           │ Database triggers or
           │ CDC tool (Debezium)
           │
           ▼
┌──────────────────────┐
│    Message Queue     │
│    (Kafka/RabbitMQ)  │
└──────────┬───────────┘
           │
           │ Consume events
           │
           ▼
┌──────────────────────┐
│ Payment Service DB   │
│                      │
│ (Stays in sync)      │
└──────────────────────┘
```

**Use Case**: Ensures both databases have same data during migration period.

### Pattern 3: UI Composition

Extract service, compose UI from multiple services:

```
Before (Monolith serves entire page):
┌────────────────────────────────────┐
│         Monolith                   │
│  ┌──────────────────────────────┐  │
│  │  Order Page HTML             │  │
│  │  • Order details             │  │
│  │  • Payment status            │  │
│  │  • Shipping info             │  │
│  └──────────────────────────────┘  │
└────────────────────────────────────┘


After (Composed from services):
┌────────────────────────────────────┐
│      Frontend / API Gateway        │
└────────┬───────────────────────────┘
         │
         ├───── GET order ──────┐
         │                      ▼
         │               ┌──────────────┐
         │               │ Order Service│
         │               └──────────────┘
         │
         ├─── GET payment ──────┐
         │                      ▼
         │               ┌──────────────┐
         │               │Payment Svc   │
         │               └──────────────┘
         │
         └─── GET shipping ─────┐
                                ▼
                         ┌──────────────┐
                         │Shipping Svc  │
                         └──────────────┘

Frontend combines responses into single page
```

### Pattern 4: Database View

Create read-only view for monolith while migrating writes:

```
Phase 1: Writes go to new service, reads still from monolith

┌──────────────┐         ┌──────────────┐
│   Monolith   │         │   Payment    │
│              │         │   Service    │
│  SELECT      │         │              │
│  payments    │         │  INSERT      │
│  (reads)     │         │  UPDATE      │
│              │         │  (writes)    │
└──────┬───────┘         └──────┬───────┘
       │                        │
       │                        │
       │  Replicate writes      │
       │  to monolith DB ◄──────┤
       │  (CDC or API calls)    │
       │                        │
       ▼                        ▼
┌──────────────┐         ┌──────────────┐
│  Monolith DB │         │  Payment DB  │
│  (read view) │         │  (master)    │
└──────────────┘         └──────────────┘


Phase 2: Migrate reads to new service too

Eventually remove view from monolith
```

## Handling Data Consistency

One of the hardest problems: maintaining consistency across services.

### The Problem

```
Scenario: User places order, needs to:
1. Create order (Order Service)
2. Charge payment (Payment Service)
3. Reserve inventory (Inventory Service)

What if payment succeeds but inventory reservation fails?
```

### Solution 1: Saga Pattern (Choreography)

Services coordinate through events:

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│   Order     │       │   Payment   │       │  Inventory  │
│   Service   │       │   Service   │       │   Service   │
└──────┬──────┘       └──────┬──────┘       └──────┬──────┘
       │                     │                     │
       │ 1. OrderCreated     │                     │
       ├────────────────────►│                     │
       │                     │ 2. ProcessPayment   │
       │                     │                     │
       │                     │ 3. PaymentSucceeded │
       │◄────────────────────┤                     │
       │                     │                     │
       │ 4. PaymentSucceeded │                     │
       ├────────────────────────────────────────►  │
       │                     │                     │
       │                     │ 5. InventoryReserved │
       │◄────────────────────────────────────────  │
       │                     │                     │
       │ 6. OrderConfirmed   │                     │
       │                     │                     │
       ▼                     ▼                     ▼
```

**If step 5 fails (out of stock):**

```
       │                     │                     │
       │ 5. InventoryFailed  │                     │
       │◄────────────────────────────────────────  │
       │                     │                     │
       │ 6. CompensatePayment│                     │
       ├────────────────────►│                     │
       │                     │ 7. Refund           │
       │                     │                     │
       │ 8. OrderCancelled   │                     │
       │                     │                     │
```

Each service handles failures by triggering compensating actions.

### Solution 2: Saga Pattern (Orchestration)

Central coordinator manages the flow:

```
┌────────────────────────────────────┐
│       Order Orchestrator           │
│  (Knows entire workflow)           │
└────────┬───────────────────────────┘
         │
         │ 1. Call Payment Service
         ├──────────────────────┐
         │                      ▼
         │               ┌─────────────┐
         │               │   Payment   │
         │               │   Service   │
         │               └─────────────┘
         │ 2. Payment Success
         │◄─────────────────────┤
         │
         │ 3. Call Inventory Service
         ├──────────────────────┐
         │                      ▼
         │               ┌─────────────┐
         │               │  Inventory  │
         │               │   Service   │
         │               └─────────────┘
         │ 4. Inventory Fail
         │◄─────────────────────┤
         │
         │ 5. Compensate: Refund Payment
         ├──────────────────────┐
         │                      ▼
         │               ┌─────────────┐
         │               │   Payment   │
         │               │   Service   │
         │               └─────────────┘
```

### Solution 3: Event Sourcing

Store events instead of current state:

```
Event Log:
1. OrderCreated(orderId=123, items=[...])
2. PaymentProcessed(orderId=123, amount=99.99)
3. InventoryReserved(orderId=123, items=[...])
4. OrderConfirmed(orderId=123)

Current State = Replay all events

If something fails, can audit entire history
```

## Common Pitfalls and How to Avoid Them

### Pitfall 1: Big Bang Migration

```
❌ WRONG: "Let's rewrite everything in one go!"

Problems:
• Months without releases
• High risk (all or nothing)
• No learning from mistakes
• Difficult to roll back

✅ RIGHT: Incremental extraction
• One service at a time
• Continuous delivery
• Low risk
• Learn and adjust
```

### Pitfall 2: Distributed Monolith

```
❌ WRONG: Split code but keep shared database

┌─────────┐ ┌─────────┐ ┌─────────┐
│Service A│ │Service B│ │Service C│
└────┬────┘ └────┬────┘ └────┬────┘
     │           │           │
     └───────────┴───────────┘
                 │
          ┌──────▼──────┐
          │   Shared    │
          │   Database  │
          └─────────────┘

Still coupled at database level!
No independence gained!

✅ RIGHT: Separate databases per service
```

### Pitfall 3: Ignoring Network Failures

```
❌ WRONG: Assume network calls always work

result = payment_service.process_payment(...)
# What if this call fails?
# What if it times out?
# What if it succeeds but response is lost?

✅ RIGHT: Handle failures gracefully

try:
    result = payment_service.process_payment(
        ...,
        timeout=5  # Don't wait forever
    )
except TimeoutError:
    # Maybe payment processed, maybe not
    # Need idempotency!
except ServiceUnavailable:
    # Retry with exponential backoff
    # Or queue for later
```

### Pitfall 4: Premature Optimization

```
❌ WRONG: Extract every tiny function into a service

├── GetUserService
├── UpdateUserService
├── ValidateEmailService
├── HashPasswordService
└── SendWelcomeEmailService

Too fine-grained! (Nanoservices)
More cost than benefit

✅ RIGHT: Extract cohesive business capabilities

├── UserManagementService
└── NotificationService

Right-sized services
```

### Pitfall 5: Not Planning Rollback

```
❌ WRONG: "We'll only move forward"

What if new service has critical bug?
What if performance is terrible?
Can you switch back to monolith?

✅ RIGHT: Feature flags for instant rollback

if feature_flags.is_enabled('payment_service'):
    use_new_service()
else:
    use_old_code()

Toggle flag → instant rollback
```

## Success Metrics

How do you know if your migration is successful?

### Technical Metrics

```
Before Migration (Monolith):
├── Deployment Frequency: Once per month
├── Lead Time: 2 weeks (code to production)
├── MTTR (Mean Time to Repair): 4 hours
├── Change Failure Rate: 15%
└── Max Scale: 10 servers (entire app)

After Migration (Microservices):
├── Deployment Frequency: 50/day (per team)
├── Lead Time: 2 hours
├── MTTR: 15 minutes (isolate to one service)
├── Change Failure Rate: 5%
└── Max Scale: 
    • 100 servers (payment service - high load)
    • 5 servers (admin service - low load)
    Cost-efficient scaling!
```

### Business Metrics

```
Team Velocity:
└── Features shipped per quarter: 3x increase

Time to Market:
└── New feature to production: 80% reduction

Operational Costs:
└── Infrastructure costs: 30% reduction
    (Right-sizing each service)

Team Satisfaction:
└── Developer satisfaction: 40% increase
    (Less coordination, clearer ownership)
```

## Real-World Case Studies

### Case Study 1: Amazon (2001-2006)

**Problem**: Monolithic application slowing down development

**Approach**:
- Mandate: All teams must expose data via APIs
- "Two-pizza teams" (6-10 people per service)
- Gradual extraction over 5+ years

**Result**:
- Thousands of microservices
- Teams deploy independently
- Foundation for AWS (sold internal tools as services)

### Case Study 2: Netflix (2008-2016)

**Problem**: Database corruption took down entire site

**Approach**:
- Started with monolith on own datacenter
- Moved to AWS with microservices architecture
- Extracted services gradually (strangler pattern)
- Built entire infrastructure around microservices (Eureka, Hystrix, etc.)

**Result**:
- 500+ microservices
- Handles 200M+ subscribers
- Can deploy thousands of times per day
- Survived AWS region failures

### Case Study 3: Monzo (Bank, 2015-present)

**Problem**: Started as monolith, needed to scale

**Approach**:
- Modular monolith first
- Extracted services as needed
- Eventually 1,500+ microservices
- Heavy automation and tooling investment

**Result**:
- 6M+ customers
- Can release multiple times per day
- Teams work independently
- Highly available (99.99%+)

## Summary and Key Takeaways

### Migration Principles

1. **Incremental over Big Bang**: One service at a time
2. **Strangler Fig Pattern**: Gradually replace the monolith
3. **Monitor Everything**: Before, during, and after migration
4. **Feature Flags**: Enable easy rollback
5. **Data Separation**: Each service owns its data
6. **Saga Pattern**: Handle distributed transactions
7. **Team Ownership**: Assign clear ownership of each service

### Step-by-Step Checklist

```
□ Identify pain points (do we really need this?)
□ Start with modular monolith (clean boundaries)
□ Choose first service to extract (high value, low risk)
□ Create seam in monolith code
□ Build new service alongside monolith
□ Migrate data to new service database
□ Dark launch (deploy without traffic)
□ Parallel run (shadow mode comparison)
□ Gradual traffic shift (canary release)
□ Monitor metrics closely
□ Complete cutover (100% traffic)
□ Remove old code and cleanup
□ Document and celebrate!
□ Repeat for next service
```

### Red Flags to Watch For

```
🚩 Teams can't deploy independently
🚩 Services share databases
🚩 Changes require coordinating multiple services
🚩 Microservices calling each other in chains (A→B→C→D)
🚩 No clear service boundaries
🚩 No monitoring/observability
🚩 No automated testing
🚩 "We're done!" after extracting 2 services
    (It's a continuous evolution)
```

### The Path Forward

```
Chapter 3: Splitting the Monolith ✓
    ↓
Chapter 4: Microservice Communication Styles
    → How services talk to each other
    → Synchronous vs. asynchronous
    → Event-driven architectures
```

## Practical Exercise

**Scenario**: You have a monolithic blog platform:

```
Blog Monolith:
├── User authentication
├── Article writing & editing
├── Comments
├── Email notifications
├── Analytics tracking
└── Ad serving
```

**Your Task**:
1. Which service would you extract FIRST and why?
2. What metrics would you track?
3. How would you handle rollback if something goes wrong?
4. Draw the before/after architecture

**Hint**: Think about:
- Business value vs. technical risk
- Which has clearest boundaries?
- Which is causing most pain?

**Example Answer**:

```
FIRST SERVICE TO EXTRACT: Email Notifications

WHY:
✓ Clear boundary (only sends emails)
✓ Low risk (if it fails, core features still work)
✓ High value (decouples from main app, can scale independently)
✓ Easy rollback (just switch flag)
✗ Not business-critical (so safe to experiment)

ARCHITECTURE:
Before:
┌────────────────────────────┐
│      Blog Monolith         │
│  • Auth                    │
│  • Articles                │
│  • Comments                │
│  • Email (extract this!)   │
│  • Analytics               │
│  • Ads                     │
└────────────────────────────┘

After:
┌────────────────────────────┐     ┌─────────────────┐
│      Blog Monolith         │────▶│ Email Service   │
│  • Auth                    │ API │ (Extracted)     │
│  • Articles                │     │                 │
│  • Comments                │     │ Owns:           │
│  • Analytics               │     │ • Email queue   │
│  • Ads                     │     │ • Templates     │
└────────────────────────────┘     │ • Send logic    │
                                   └─────────────────┘

METRICS TO TRACK:
• Email delivery rate (before vs. after)
• Email send latency
• Failed deliveries
• Queue depth
• Service availability

ROLLBACK PLAN:
if (feature_flags.email_service_enabled) {
    email_service.send(...)
} else {
    old_email_code.send(...)  // Fallback
}

Toggle flag instantly reverts to old code!
```

---

**Congratulations!** You now understand how to safely migrate from a monolith to microservices. In the next chapter, we'll explore how these services communicate with each other.
