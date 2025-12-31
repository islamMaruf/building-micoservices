# Chapter 6: Workflow - Managing Business Processes Across Microservices

## Introduction

In a monolithic application, managing a multi-step business process is straightforward—everything happens within a single database transaction. But in microservices, where each service owns its data, coordinating workflows becomes significantly more complex.

Consider this seemingly simple business process:

**Place an Order:**
1. Validate inventory (Inventory Service)
2. Charge payment (Payment Service)  
3. Create order (Order Service)
4. Send confirmation email (Notification Service)

In a monolith, this is one database transaction—either all steps succeed, or all are rolled back. In microservices, **there is no distributed transaction**. Each service has its own database. How do we ensure consistency?

This chapter explores:
- **Distributed Transactions**: Why they're problematic
- **The Saga Pattern**: Coordinating multi-service workflows
- **Choreography vs Orchestration**: Two approaches to sagas
- **Compensation**: Handling failures
- **Workflow Engines**: Tools for complex processes
- **Best Practices**: Design patterns for reliable workflows

By the end, you'll understand how to design reliable, multi-service business processes without distributed transactions.

## The Problem: Lost ACID Guarantees

### ACID in a Monolith

In traditional databases, ACID properties guarantee consistency:

```
ACID Properties:
┌──────────────────────────────────────────────────┐
│ A - Atomicity: All or nothing                   │
│     (All operations succeed or all fail)         │
│                                                  │
│ C - Consistency: Valid state                     │
│     (Data always meets constraints)              │
│                                                  │
│ I - Isolation: No interference                   │
│     (Concurrent transactions don't affect each)  │
│                                                  │
│ D - Durability: Changes persist                  │
│     (Committed data survives crashes)            │
└──────────────────────────────────────────────────┘
```

**Monolith Example:**

```sql
-- Single database transaction
BEGIN TRANSACTION;

  -- Deduct inventory
  UPDATE inventory SET quantity = quantity - 1 
  WHERE product_id = 'P123';
  
  -- Charge customer
  INSERT INTO charges (user_id, amount) 
  VALUES ('U456', 99.99);
  
  -- Create order
  INSERT INTO orders (user_id, total) 
  VALUES ('U456', 99.99);

COMMIT;  -- All succeed together

-- If ANY step fails, entire transaction rolls back
-- Database guarantees atomicity!
```

### The Microservices Challenge

With microservices, each service has its own database:

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ Inventory Svc   │  │  Payment Svc    │  │  Order Svc      │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ Inventory DB    │  │  Payment DB     │  │  Order DB       │
│ [Product qty]   │  │  [Charges]      │  │  [Orders]       │
└─────────────────┘  └─────────────────┘  └─────────────────┘

Cannot span a single transaction across all three!
```

**The Problem Scenario:**

```
Step 1: Inventory Service - Reserve stock ✓ Success
Step 2: Payment Service - Charge customer ✓ Success  
Step 3: Order Service - Create order ❌ FAILS (service down)

Now what?
• Inventory is reserved but no order exists
• Customer was charged but got no order
• System is inconsistent!
• No automatic rollback like in monolith
```

## Two-Phase Commit: Why It Doesn't Work

**Two-Phase Commit (2PC)** is the traditional solution for distributed transactions, but it's problematic for microservices.

### How 2PC Works

```
Phase 1: PREPARE (Voting)
Coordinator: "Everyone ready to commit?"

┌─────────────┐
│ Coordinator │
└──────┬──────┘
       │
       ├──── "Prepare?" ────→ Service A → "Yes, ready" ──┐
       │                                                  │
       ├──── "Prepare?" ────→ Service B → "Yes, ready" ──┤
       │                                                  │
       └──── "Prepare?" ────→ Service C → "Yes, ready" ──┘
                                                          │
Phase 2: COMMIT                                           │
All voted "Yes" ←─────────────────────────────────────────┘

┌─────────────┐
│ Coordinator │
└──────┬──────┘
       │
       ├──── "Commit!" ─────→ Service A → Commits
       │
       ├──── "Commit!" ─────→ Service B → Commits
       │
       └──── "Commit!" ─────→ Service C → Commits
```

### Why 2PC Doesn't Work for Microservices

**Problems:**

```
1. Blocking Protocol
   All services must wait during prepare phase
   If coordinator crashes, services are blocked indefinitely
   
   ┌──────────┐
   │Service A │ ← Locked, waiting...
   └──────────┘
   ┌──────────┐
   │Service B │ ← Locked, waiting...
   └──────────┘
   ┌──────────┐ 💥 CRASH
   │Coordinator│
   └──────────┘

2. Tight Coupling
   All services must support 2PC protocol
   Reduces autonomy
   
3. Performance
   Multiple round trips
   Locks held during entire process
   
4. Availability
   If one service is down, entire transaction fails
   Goes against microservices principle of independent operation

5. Coordinator is Single Point of Failure
   If coordinator crashes between phases, system stuck
```

**Real-World Example:**

```
E-commerce order with 2PC:

Services involved:
• Inventory (checks stock)
• Payment (charges card)
• Order (creates order)
• Shipping (creates shipment)
• Loyalty (awards points)

If ANY service is slow or down:
→ Entire transaction blocked
→ All databases locked
→ User waits indefinitely
→ System unavailable

This violates microservices principles!
```

**Industry Consensus**: Don't use 2PC in microservices. Use sagas instead.

## The Saga Pattern: Better Alternative

A **saga** is a sequence of local transactions where each transaction updates data within a single service. If a step fails, compensating transactions undo the changes.

### Key Concepts

```
Instead of:
┌──────────────────────────────────────┐
│   One Distributed Transaction        │
│   (All or nothing, locked)           │
└──────────────────────────────────────┘

Use:
┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
│ Tx 1 │→ │ Tx 2 │→ │ Tx 3 │→ │ Tx 4 │
└──────┘  └──────┘  └──────┘  └──────┘
  ↓         ↓         ↓         ↓
Commit    Commit    Commit    Commit
locally   locally   locally   locally

Each transaction commits immediately
No locks across services
```

**If a step fails, compensate:**

```
Forward Progress (Happy Path):
T1 → T2 → T3 → T4 ✓

Failure at T3:
T1 ✓ → T2 ✓ → T3 ❌

Compensation (Undo):
C1 ← C2 ← (T3 failed, compensate previous steps)

Where:
T = Transaction
C = Compensating transaction (undo)
```

### Saga Example: Order Placement

**Happy Path (All succeed):**

```
Order Placement Saga:

Step 1: Reserve Inventory
┌──────────────────┐
│ Inventory Service│
│ RESERVE(item, 1) │ ✓ Success
└──────────────────┘
        ↓
Step 2: Charge Payment
┌──────────────────┐
│  Payment Service │
│ CHARGE($99.99)   │ ✓ Success
└──────────────────┘
        ↓
Step 3: Create Order
┌──────────────────┐
│  Order Service   │
│ CREATE_ORDER()   │ ✓ Success
└──────────────────┘
        ↓
Step 4: Notify Customer
┌──────────────────┐
│ Email Service    │
│ SEND_EMAIL()     │ ✓ Success
└──────────────────┘

All steps succeeded → Order complete!
```

**Failure Path (Compensate):**

```
Order Placement Saga (Payment Fails):

Step 1: Reserve Inventory
┌──────────────────┐
│ Inventory Service│
│ RESERVE(item, 1) │ ✓ Success
└──────────────────┘
        ↓
Step 2: Charge Payment
┌──────────────────┐
│  Payment Service │
│ CHARGE($99.99)   │ ❌ FAILED (insufficient funds)
└──────────────────┘
        ↓
Compensation:
Step 1: Unreserve Inventory
┌──────────────────┐
│ Inventory Service│
│ UNRESERVE(item,1)│ ✓ Compensated
└──────────────────┘

Final state: Inventory released, no charge, no order
System consistent again!
```

## Two Saga Approaches: Choreography vs Orchestration

There are two ways to implement sagas:

### 1. Choreography: Event-Driven (Decentralized)

Services listen to events and react independently. No central coordinator.

**Architecture:**

```
┌──────────────────┐
│  Order Service   │
│  Places order    │
└────────┬─────────┘
         │ Publishes: OrderPlaced
         ↓
    ┌─────────┐
    │ Event   │
    │  Bus    │
    └────┬────┘
         │
         ├────────────────┬────────────────┐
         ↓                ↓                ↓
┌────────────────┐ ┌──────────────┐ ┌──────────────┐
│ Inventory Svc  │ │ Payment Svc  │ │ Email Svc    │
│ Subscribes to  │ │ Subscribes to│ │ Subscribes to│
│ OrderPlaced    │ │ OrderPlaced  │ │ OrderPlaced  │
└────────┬───────┘ └──────┬───────┘ └──────────────┘
         │                │
         │ Reserve        │ Charge
         │                │
         ↓                ↓
    Publishes:       Publishes:
    InventoryReserved PaymentCompleted
```

**Implementation Example:**

```go
package main

import (
	"encoding/json"
	"fmt"
)

// Event structures
type OrderPlacedEvent struct {
	OrderID string                   `json:"order_id"`
	UserID  string                   `json:"user_id"`
	Items   []map[string]interface{} `json:"items"`
	Total   float64                  `json:"total"`
}

type InventoryReservedEvent struct {
	OrderID string                   `json:"order_id"`
	Items   []map[string]interface{} `json:"items"`
}

type PaymentCompletedEvent struct {
	OrderID  string `json:"order_id"`
	ChargeID string `json:"charge_id"`
}

type PaymentFailedEvent struct {
	OrderID string `json:"order_id"`
	Reason  string `json:"reason"`
}

// Order Service (Initiator)
type OrderService struct {
	eventBus *EventBus
}

func (s *OrderService) PlaceOrder(userID string, items []map[string]interface{}) map[string]interface{} {
	// Create order record
	order := s.createOrder(userID, items)
	
	// Publish event (no waiting!)
	event := OrderPlacedEvent{
		OrderID: order.ID,
		UserID:  userID,
		Items:   items,
		Total:   order.Total,
	}
	s.eventBus.Publish("OrderPlaced", event)
	
	return map[string]interface{}{
		"order_id": order.ID,
		"status":   "pending",
	}
}

// Inventory Service (Reactor)
type InventoryService struct {
	eventBus *EventBus
}

func (s *InventoryService) HandleOrderPlaced(event OrderPlacedEvent) {
	err := s.reserveInventory(event.Items)
	
	if err != nil {
		// Publish failure
		failEvent := map[string]interface{}{
			"order_id": event.OrderID,
			"reason":   err.Error(),
		}
		s.eventBus.Publish("InventoryReservationFailed", failEvent)
		return
	}
	
	// Publish success
	successEvent := InventoryReservedEvent{
		OrderID: event.OrderID,
		Items:   event.Items,
	}
	s.eventBus.Publish("InventoryReserved", successEvent)
}

// Payment Service (Reactor)
type PaymentService struct {
	eventBus *EventBus
}

func (s *PaymentService) HandleInventoryReserved(event InventoryReservedEvent) {
	charge, err := s.chargeCustomer(event.OrderID)
	
	if err != nil {
		// Publish failure
		failEvent := PaymentFailedEvent{
			OrderID: event.OrderID,
			Reason:  err.Error(),
		}
		s.eventBus.Publish("PaymentFailed", failEvent)
		return
	}
	
	// Publish success
	successEvent := PaymentCompletedEvent{
		OrderID:  event.OrderID,
		ChargeID: charge.ID,
	}
	s.eventBus.Publish("PaymentCompleted", successEvent)
}

// Inventory Service (Compensator)
func (s *InventoryService) HandlePaymentFailed(event PaymentFailedEvent) {
	// Compensate: unreserve inventory
	s.unreserveInventory(event.OrderID)
	
	unreservedEvent := map[string]interface{}{
		"order_id": event.OrderID,
	}
	s.eventBus.Publish("InventoryUnreserved", unreservedEvent)
}

// Order Service (Final State)
func (s *OrderService) HandlePaymentCompleted(event PaymentCompletedEvent) {
	// Mark order as confirmed
	s.confirmOrder(event.OrderID)
	
	confirmedEvent := map[string]interface{}{
		"order_id": event.OrderID,
	}
	s.eventBus.Publish("OrderConfirmed", confirmedEvent)
}

func (s *OrderService) HandlePaymentFailed(event PaymentFailedEvent) {
	// Mark order as failed
	s.failOrder(event.OrderID, event.Reason)
	
	failedEvent := map[string]interface{}{
		"order_id": event.OrderID,
	}
	s.eventBus.Publish("OrderFailed", failedEvent)
}

// Event bus setup
func init() {
	eventBus := NewEventBus()
	
	inventorySvc := &InventoryService{eventBus: eventBus}
	paymentSvc := &PaymentService{eventBus: eventBus}
	orderSvc := &OrderService{eventBus: eventBus}
	
	eventBus.Subscribe("OrderPlaced", inventorySvc.HandleOrderPlaced)
	eventBus.Subscribe("InventoryReserved", paymentSvc.HandleInventoryReserved)
	eventBus.Subscribe("PaymentFailed", inventorySvc.HandlePaymentFailed)
	eventBus.Subscribe("PaymentCompleted", orderSvc.HandlePaymentCompleted)
	eventBus.Subscribe("PaymentFailed", orderSvc.HandlePaymentFailed)
}
```

**Choreography Flow Diagram:**

```
Success Flow:
OrderPlaced → InventoryReserved → PaymentCompleted → OrderConfirmed

Failure Flow (Payment fails):
OrderPlaced → InventoryReserved → PaymentFailed → InventoryUnreserved → OrderFailed

┌──────────┐  OrderPlaced    ┌──────────┐  InventoryReserved  ┌─────────┐
│  Order   │────────────────→│Inventory │────────────────────→│ Payment │
│ Service  │                 │ Service  │                     │ Service │
└────┬─────┘                 └──────────┘                     └────┬────┘
     │                                                              │
     │                                                              │
     │ OrderConfirmed        PaymentCompleted                      │
     │◄────────────────────────────────────────────────────────────┘
     │
     │ (Success!)
     
     
Failure:
┌──────────┐  OrderPlaced    ┌──────────┐  InventoryReserved  ┌─────────┐
│  Order   │────────────────→│Inventory │────────────────────→│ Payment │
│ Service  │                 │ Service  │                     │ Service │
└────┬─────┘                 └────┬─────┘                     └────┬────┘
     │                            │                                 │
     │                            │                                 ❌ FAIL
     │                            │                                 │
     │                            │  PaymentFailed                  │
     │                            │◄────────────────────────────────┘
     │                            │
     │                            │ (Compensate)
     │                            │ Unreserve inventory
     │  OrderFailed               │
     │◄───────────────────────────┘
```

**Choreography Pros:**

```
✓ Loose coupling: Services don't know about each other
✓ Simple to add new participants
✓ High autonomy: Each service decides what to do
✓ No single point of failure
✓ Scales well
```

**Choreography Cons:**

```
✗ Hard to understand overall flow (scattered logic)
✗ Difficult to track saga state
✗ Testing complex (many event paths)
✗ Cyclic dependencies possible
✗ No single view of "what's happening"
```

### 2. Orchestration: Central Coordinator (Centralized)

A central orchestrator explicitly calls services in sequence.

**Architecture:**

```
┌─────────────────────────────────────┐
│     Order Saga Orchestrator         │
│   (Knows entire workflow)           │
└─────────────┬───────────────────────┘
              │
    ┌─────────┼─────────┬─────────┐
    │         │         │         │
    ↓         ↓         ↓         ↓
┌────────┐ ┌──────┐ ┌────────┐ ┌──────┐
│Inventory│ │Payment│ │ Order │ │Email│
│ Service│ │Service│ │Service│ │ Svc │
└────────┘ └──────┘ └────────┘ └──────┘
```

**Implementation Example:**

```go
package main

import (
	"errors"
	"fmt"

	"github.com/google/uuid"
)

type SagaStatus string

const (
	Started            SagaStatus = "started"
	InventoryReserved  SagaStatus = "inventory_reserved"
	PaymentCompleted   SagaStatus = "payment_completed"
	OrderConfirmed     SagaStatus = "order_confirmed"
	Failed             SagaStatus = "failed"
	Compensated        SagaStatus = "compensated"
)

type SagaState struct {
	SagaID          string                   `json:"saga_id"`
	Status          SagaStatus               `json:"status"`
	UserID          string                   `json:"user_id"`
	Items           []map[string]interface{} `json:"items"`
	StepsCompleted  []string                 `json:"steps_completed"`
	ReservationID   string                   `json:"reservation_id,omitempty"`
	ChargeID        string                   `json:"charge_id,omitempty"`
	OrderID         string                   `json:"order_id,omitempty"`
	Error           string                   `json:"error,omitempty"`
}

type OrderSagaOrchestrator struct {
	inventorySvc *InventoryService
	paymentSvc   *PaymentService
	orderSvc     *OrderService
	emailSvc     *EmailService
}

func NewOrderSagaOrchestrator(inventorySvc *InventoryService, paymentSvc *PaymentService, orderSvc *OrderService, emailSvc *EmailService) *OrderSagaOrchestrator {
	return &OrderSagaOrchestrator{
		inventorySvc: inventorySvc,
		paymentSvc:   paymentSvc,
		orderSvc:     orderSvc,
		emailSvc:     emailSvc,
	}
}

func (o *OrderSagaOrchestrator) ExecuteOrderSaga(userID string, items []map[string]interface{}) map[string]interface{} {
	sagaID := uuid.New().String()
	
	// Save saga state
	sagaState := &SagaState{
		SagaID:         sagaID,
		Status:         Started,
		UserID:         userID,
		Items:          items,
		StepsCompleted: []string{},
	}
	o.saveSagaState(sagaState)
	
	// Step 1: Reserve inventory
	fmt.Printf("[Saga %s] Step 1: Reserving inventory...\n", sagaID)
	inventoryResult, err := o.inventorySvc.Reserve(items)
	if err != nil {
		fmt.Printf("[Saga %s] FAILED at inventory: %v\n", sagaID, err)
		sagaState.Status = Failed
		sagaState.Error = err.Error()
		o.saveSagaState(sagaState)
		return map[string]interface{}{"success": false, "error": err.Error()}
	}
	sagaState.StepsCompleted = append(sagaState.StepsCompleted, "inventory_reserved")
	sagaState.Status = InventoryReserved
	sagaState.ReservationID = inventoryResult["reservation_id"].(string)
	o.saveSagaState(sagaState)
	
	// Step 2: Charge payment
	fmt.Printf("[Saga %s] Step 2: Charging payment...\n", sagaID)
	paymentResult, err := o.paymentSvc.Charge(userID, o.calculateTotal(items))
	if err != nil {
		fmt.Printf("[Saga %s] FAILED at payment: %v\n", sagaID, err)
		o.compensateSaga(sagaState)
		return map[string]interface{}{"success": false, "error": err.Error()}
	}
	sagaState.StepsCompleted = append(sagaState.StepsCompleted, "payment_completed")
	sagaState.Status = PaymentCompleted
	sagaState.ChargeID = paymentResult["charge_id"].(string)
	o.saveSagaState(sagaState)
	
	// Step 3: Create order
	fmt.Printf("[Saga %s] Step 3: Creating order...\n", sagaID)
	orderResult, err := o.orderSvc.CreateOrder(userID, items, o.calculateTotal(items))
	if err != nil {
		fmt.Printf("[Saga %s] FAILED at order creation: %v\n", sagaID, err)
		o.compensateSaga(sagaState)
		return map[string]interface{}{"success": false, "error": err.Error()}
	}
	sagaState.StepsCompleted = append(sagaState.StepsCompleted, "order_created")
	sagaState.Status = OrderConfirmed
	sagaState.OrderID = orderResult["order_id"].(string)
	o.saveSagaState(sagaState)
	
	// Step 4: Send confirmation email
	fmt.Printf("[Saga %s] Step 4: Sending confirmation...\n", sagaID)
	o.emailSvc.SendConfirmation(userID, sagaState.OrderID)
	
	fmt.Printf("[Saga %s] SUCCESS!\n", sagaID)
	return map[string]interface{}{"success": true, "order_id": sagaState.OrderID}
}

func (o *OrderSagaOrchestrator) compensateSaga(sagaState *SagaState) {
	fmt.Printf("[Saga %s] COMPENSATING...\n", sagaState.SagaID)
	
	// Compensate in reverse order
	for _, step := range sagaState.StepsCompleted {
		if step == "payment_completed" {
			fmt.Println("  - Refunding payment...")
			o.paymentSvc.Refund(sagaState.ChargeID)
		}
	}
	
	for _, step := range sagaState.StepsCompleted {
		if step == "inventory_reserved" {
			fmt.Println("  - Unreserving inventory...")
			o.inventorySvc.Unreserve(sagaState.ReservationID)
		}
	}
	
	sagaState.Status = Compensated
	o.saveSagaState(sagaState)
	fmt.Printf("[Saga %s] COMPENSATED\n", sagaState.SagaID)
}

func (o *OrderSagaOrchestrator) saveSagaState(state *SagaState) {
	// Save to database
}

func (o *OrderSagaOrchestrator) calculateTotal(items []map[string]interface{}) float64 {
	// Calculate total from items
	return 99.99
}
```

**Orchestration Flow:**

```
Orchestrator explicitly calls each service:

1. Call Inventory.reserve()
   ├─ Success → Continue
   └─ Failure → Return error (nothing to compensate)

2. Call Payment.charge()
   ├─ Success → Continue
   └─ Failure → Compensate: Inventory.unreserve()

3. Call Order.create()
   ├─ Success → Continue
   └─ Failure → Compensate: Payment.refund(), Inventory.unreserve()

4. Call Email.send()
   ├─ Success → Done!
   └─ Failure → (Best effort, don't compensate previous steps)
```

**Orchestration Pros:**

```
✓ Clear workflow: All logic in one place
✓ Easy to understand
✓ Easy to track state
✓ Explicit error handling
✓ Easier to test
✓ Can implement complex logic (conditions, loops)
```

**Orchestration Cons:**

```
✗ Central orchestrator is coupling point
✗ Orchestrator can become complex ("god object")
✗ Less service autonomy
✗ Orchestrator is potential bottleneck
✗ Orchestrator is single point of failure (needs to be reliable)
```

### Choreography vs Orchestration: When to Use Each

```
Use CHOREOGRAPHY when:
✓ Simple workflows (2-3 services)
✓ Services highly decoupled
✓ Event-driven architecture already in place
✓ Many optional participants
✓ Workflow can evolve independently

Example: "Order placed" triggers:
• Email notification (optional)
• Analytics tracking (optional)
• Loyalty points (optional)
• Recommendation update (optional)


Use ORCHESTRATION when:
✓ Complex workflows (4+ services)
✓ Need clear visibility of flow
✓ Strict ordering required
✓ Conditional logic needed
✓ Need to track saga state
✓ Compensation logic complex

Example: "Book flight" requires:
1. Reserve seat (must happen first)
2. Charge payment (depends on #1)
3. Issue ticket (depends on #2)
4. Send confirmation (depends on #3)
Strict sequence, clear compensation path
```

## Implementing Compensating Transactions

Compensation is not always simple rollback. You need to design **semantic compensation**.

### Types of Compensation

**1. Direct Rollback (Undo):**

```
Action: Reserve inventory (quantity -= 1)
Compensation: Unreserve (quantity += 1)

Before:  { product_id: 'P123', quantity: 10 }
Action:  Reserve 1
After:   { product_id: 'P123', quantity: 9 }
Compensate: Unreserve 1
After:   { product_id: 'P123', quantity: 10 }

Simple arithmetic reversal
```

**2. Logical Rollback (Cancel):**

```
Action: Charge credit card
Compensation: Refund credit card

Cannot "undo" the charge (it happened!)
Instead, issue refund transaction

Transactions:
1. CHARGE: $99.99
2. REFUND: -$99.99
Net effect: $0, but both transactions exist in history
```

**3. Semantic Compensation (Business Logic):**

```
Action: Send "order confirmed" email
Compensation: Send "order cancelled" email

Cannot "unsend" email!
Compensate with another action that makes business sense
```

**4. No Compensation Needed:**

```
Action: Log analytics event
Compensation: None

Some actions are informational only
Failed saga doesn't require undo
```

### Compensation Challenges

**Challenge 1: Compensating Transactions Can Also Fail**

```go
// Main action
err := paymentSvc.Charge(userID, amount)
if err != nil {
	// Compensate
	compErr := inventorySvc.Unreserve(items)
	if compErr != nil {
		// Compensation failed! Now what?
		// Manual intervention may be required
		alertOperationsTeam(sagaID, "Compensation failed!")
		logForManualFix(sagaID, sagaState)
	}
}
```

**Solution: Idempotent Compensations**

Make compensations safe to retry:

```go
type ReservationStatus string

const (
	Active    ReservationStatus = "active"
	Cancelled ReservationStatus = "cancelled"
)

type Reservation struct {
	ID     string
	Status ReservationStatus
	Items  []Item
}

// Idempotent: can be called multiple times safely
func unreserveInventory(reservationID string) map[string]string {
	reservation := getReservation(reservationID)
	
	if reservation == nil {
		// Already unreserved (or never existed)
		return map[string]string{"status": "already_unreserved"}
	}
	
	if reservation.Status == Active {
		// Unreserve
		releaseInventory(reservation.Items)
		reservation.Status = Cancelled
		saveReservation(reservation)
		return map[string]string{"status": "unreserved"}
	}
	
	if reservation.Status == Cancelled {
		// Already cancelled
		return map[string]string{"status": "already_unreserved"}
	}
	
	return map[string]string{"status": "unknown"}
}
```

**Challenge 2: Partial Failures**

```
What if network fails between action and recording that it happened?

Inventory.reserve() called → Network timeout
Did it succeed or fail? Unknown!

Solution: Make operations idempotent with request IDs:
```

```go
func reserveInventory(items []Item, idempotencyKey string) (*Reservation, error) {
	// Check if already processed
	if alreadyProcessed(idempotencyKey) {
		return getCachedResult(idempotencyKey), nil
	}
	
	// Process
	reservation, err := doReserve(items)
	if err != nil {
		return nil, err
	}
	
	// Cache result
	cacheResult(idempotencyKey, reservation)
	
	return reservation, nil
}

// Caller can retry safely
```

**Challenge 3: Compensation Order**

Compensate in **reverse order** of execution:

```
Forward:
1. Reserve inventory ✓
2. Charge payment ✓
3. Create order ❌ FAIL

Compensation (reverse order):
3. (Nothing to compensate, didn't execute)
2. Refund payment
1. Unreserve inventory
```

### Example: Robust Compensation

```go
package main

import (
	"fmt"
	"math"
	"time"

	"github.com/google/uuid"
)

type CompensationAction struct {
	Action     string
	ResourceID string
}

type OrderSagaOrchestrator struct {
	inventorySvc *InventoryService
	paymentSvc   *PaymentService
	orderSvc     *OrderService
}

func (o *OrderSagaOrchestrator) ExecuteOrderSaga(userID string, items []Item) map[string]interface{} {
	sagaID := uuid.New().String()
	compensationStack := []CompensationAction{} // Track what needs compensation
	
	// Step 1: Reserve inventory
	reservation, err := o.inventorySvc.Reserve(
		items,
		fmt.Sprintf("%s-inventory", sagaID), // idempotency key
	)
	if err != nil {
		o.compensate(compensationStack, sagaID)
		return map[string]interface{}{"success": false, "error": err.Error()}
	}
	compensationStack = append(compensationStack, CompensationAction{
		Action:     "unreserve_inventory",
		ResourceID: reservation.ID,
	})
	
	// Step 2: Charge payment
	charge, err := o.paymentSvc.Charge(
		userID,
		o.calculateTotal(items),
		fmt.Sprintf("%s-payment", sagaID), // idempotency key
	)
	if err != nil {
		o.compensate(compensationStack, sagaID)
		return map[string]interface{}{"success": false, "error": err.Error()}
	}
	compensationStack = append(compensationStack, CompensationAction{
		Action:     "refund_payment",
		ResourceID: charge.ID,
	})
	
	// Step 3: Create order
	order, err := o.orderSvc.CreateOrder(
		userID,
		items,
		fmt.Sprintf("%s-order", sagaID), // idempotency key
	)
	if err != nil {
		o.compensate(compensationStack, sagaID)
		return map[string]interface{}{"success": false, "error": err.Error()}
	}
	// No compensation needed for order creation
	
	return map[string]interface{}{"success": true, "order_id": order.ID}
}

func (o *OrderSagaOrchestrator) compensate(compensationStack []CompensationAction, sagaID string) {
	// Execute compensations in reverse order with retries
	for i := len(compensationStack) - 1; i >= 0; i-- {
		action := compensationStack[i]
		
		// Retry compensation up to 3 times
		for attempt := 0; attempt < 3; attempt++ {
			var err error
			
			if action.Action == "refund_payment" {
				err = o.paymentSvc.Refund(
					action.ResourceID,
					fmt.Sprintf("%s-refund-%s", sagaID, action.ResourceID),
				)
			} else if action.Action == "unreserve_inventory" {
				err = o.inventorySvc.Unreserve(
					action.ResourceID,
					fmt.Sprintf("%s-unreserve-%s", sagaID, action.ResourceID),
				)
			}
			
			if err == nil {
				// Success, break retry loop
				break
			}
			
			if attempt == 2 { // Last attempt
				// Log for manual intervention
				o.logCompensationFailure(sagaID, action.Action, action.ResourceID, err.Error())
				o.alertOpsTeam(sagaID, action.Action)
			} else {
				// Wait before retry (exponential backoff)
				waitTime := time.Duration(math.Pow(2, float64(attempt))) * time.Second
				time.Sleep(waitTime)
			}
		}
	}
}

func (o *OrderSagaOrchestrator) calculateTotal(items []Item) float64 {
	return 99.99
}

func (o *OrderSagaOrchestrator) logCompensationFailure(sagaID, action, resourceID, error string) {
	// Log to database/monitoring
}

func (o *OrderSagaOrchestrator) alertOpsTeam(sagaID, action string) {
	// Alert operations team
}
```

## Workflow Engines

For complex sagas, consider using a workflow engine.

### Popular Workflow Engines

```
1. Temporal (temporal.io)
   • Durable execution
   • Automatic retries
   • Long-running workflows
   • Language: Go, Java, Python, TypeScript

2. Camunda
   • BPMN-based
   • Visual workflow designer
   • Mature, enterprise-ready
   • Language: Java primarily

3. Apache Airflow
   • DAG-based workflows
   • Popular for data pipelines
   • Python-based

4. AWS Step Functions
   • Managed service (AWS only)
   • Visual workflow designer
   • Integrates with AWS services
```

### Example: Temporal Workflow

```go
// Temporal workflow definition
package main

import (
	"time"

	"go.temporal.io/sdk/workflow"
)

// Activity definitions
func ReserveInventory(ctx workflow.Context, items []Item) (*ReservationResult, error) {
	// Call inventory service
	return inventorySvc.Reserve(items), nil
}

func ChargePayment(ctx workflow.Context, userID string, amount float64) (*ChargeResult, error) {
	// Call payment service
	return paymentSvc.Charge(userID, amount), nil
}

func CreateOrder(ctx workflow.Context, userID string, items []Item, total float64) (*OrderResult, error) {
	// Call order service
	return orderSvc.CreateOrder(userID, items, total), nil
}

func CompensateInventory(ctx workflow.Context, reservationID string) error {
	// Compensation activity
	return inventorySvc.Unreserve(reservationID)
}

func CompensatePayment(ctx workflow.Context, chargeID string) error {
	// Compensation activity
	return paymentSvc.Refund(chargeID)
}

// Workflow definition
type OrderWorkflowInput struct {
	UserID string
	Items  []Item
}

type CompensationItem struct {
	Type string
	ID   string
}

func OrderWorkflow(ctx workflow.Context, input OrderWorkflowInput) (map[string]interface{}, error) {
	compensationStack := []CompensationItem{}
	ao := workflow.ActivityOptions{
		StartToCloseTimeout: 30 * time.Second,
		RetryPolicy: &temporal.RetryPolicy{
			MaximumAttempts:        3,
			BackoffCoefficient:     2.0,
			InitialInterval:        time.Second,
			MaximumInterval:        10 * time.Second,
		},
	}
	ctx = workflow.WithActivityOptions(ctx, ao)
	
	// Execute activities with automatic retries
	var reservation ReservationResult
	err := workflow.ExecuteActivity(ctx, ReserveInventory, input.Items).Get(ctx, &reservation)
	if err != nil {
		return map[string]interface{}{"success": false, "error": err.Error()}, err
	}
	compensationStack = append(compensationStack, CompensationItem{Type: "inventory", ID: reservation.ID})
	
	var charge ChargeResult
	total := calculateTotal(input.Items)
	err = workflow.ExecuteActivity(ctx, ChargePayment, input.UserID, total).Get(ctx, &charge)
	if err != nil {
		// Compensate
		compensate(ctx, compensationStack)
		return map[string]interface{}{"success": false, "error": err.Error()}, err
	}
	compensationStack = append(compensationStack, CompensationItem{Type: "payment", ID: charge.ID})
	
	var order OrderResult
	err = workflow.ExecuteActivity(ctx, CreateOrder, input.UserID, input.Items, total).Get(ctx, &order)
	if err != nil {
		// Compensate
		compensate(ctx, compensationStack)
		return map[string]interface{}{"success": false, "error": err.Error()}, err
	}
	
	return map[string]interface{}{"success": true, "order_id": order.ID}, nil
}

func compensate(ctx workflow.Context, compensationStack []CompensationItem) {
	// Compensate in reverse order
	for i := len(compensationStack) - 1; i >= 0; i-- {
		item := compensationStack[i]
		
		if item.Type == "payment" {
			workflow.ExecuteActivity(ctx, CompensatePayment, item.ID).Get(ctx, nil)
		} else if item.Type == "inventory" {
			workflow.ExecuteActivity(ctx, CompensateInventory, item.ID).Get(ctx, nil)
		}
	}
}

func calculateTotal(items []Item) float64 {
	return 99.99
}
```

**Benefits of Workflow Engines:**

```
✓ Automatic retries
✓ Durable state (survives crashes)
✓ Timeout handling
✓ Visual workflow monitoring
✓ Built-in compensation support
✓ Handles long-running workflows (days/weeks)
✓ Testing support
```

## Best Practices

### 1. Design for Idempotency

Every operation should be safely retryable:

```go
// Include idempotency key in requests
func reserveInventory(items []Item, idempotencyKey string) (*ReservationResult, error) {
	// Check if already processed
	cached := getFromCache(idempotencyKey)
	if cached != nil {
		return cached, nil
	}
	
	// Process
	result, err := doReserve(items)
	if err != nil {
		return nil, err
	}
	
	// Cache for future retries
	saveToCache(idempotencyKey, result, 86400) // TTL: 24 hours
	
	return result, nil
}
```

### 2. Use Request IDs for Tracing

```go
import (
	"github.com/google/uuid"
)

requestID := uuid.New().String()

// Include in all service calls
headers := map[string]string{
	"X-Request-ID": requestID,
}

inventorySvc.Reserve(items, headers)
paymentSvc.Charge(userID, amount, headers)
orderSvc.Create(orderData, headers)

// Can trace entire saga across services
```

### 3. Implement Timeouts

```go
import (
	"context"
	"time"
)

// Don't wait forever
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

result, err := inventorySvc.Reserve(ctx, items)
if err != nil {
	if ctx.Err() == context.DeadlineExceeded {
		// Handle timeout
		fmt.Println("Request timed out")
	}
}
```

### 4. Store Saga State

```go
import (
	"time"

	"github.com/google/uuid"
)

type SagaState struct {
	SagaID         string    `json:"saga_id"`
	Status         string    `json:"status"`
	StepsCompleted []string  `json:"steps_completed"`
	CreatedAt      time.Time `json:"created_at"`
	UpdatedAt      time.Time `json:"updated_at"`
}

sagaState := &SagaState{
	SagaID:         uuid.New().String(),
	Status:         "in_progress",
	StepsCompleted: []string{},
	CreatedAt:      time.Now().UTC(),
	UpdatedAt:      time.Now().UTC(),
}

// Save to database
sagaRepository.Save(sagaState)

// Update after each step
sagaState.StepsCompleted = append(sagaState.StepsCompleted, "inventory_reserved")
sagaState.UpdatedAt = time.Now().UTC()
sagaRepository.Update(sagaState)

// Enables recovery and debugging
```

### 5. Monitor Saga Duration

```go
import (
	"time"
)

// Track how long sagas take
startTime := time.Now()

defer func() {
	duration := time.Since(startTime).Seconds()
	metrics.Histogram("saga.duration", duration)
	
	if duration > 30 { // Alert if taking too long
		alert("Saga taking too long", map[string]interface{}{
			"saga_id": sagaID,
		})
	}
}()

executeSaga()
```

### 6. Plan for Manual Intervention

Some failures require human intervention:

```go
if compensationFailed {
	// Create ticket for operations team
	createSupport Ticket(SupportTicket{
		Title:       fmt.Sprintf("Saga %s compensation failed", sagaID),
		Description: fmt.Sprintf("Manual intervention required for %s", sagaID),
		Priority:    "high",
		SagaState:   sagaState,
	})
	
	// Store in "needs manual fix" queue
	manualQueue.Add(sagaID, sagaState)
}
```

## Summary and Key Takeaways

### Core Concepts

```
1. No Distributed Transactions
   • Don't use 2PC in microservices
   • Blocking, complex, reduces availability

2. Use Sagas Instead
   • Sequence of local transactions
   • Compensate on failure
   • Eventual consistency

3. Two Saga Patterns
   • Choreography: Event-driven, decentralized
   • Orchestration: Central coordinator, explicit flow

4. Compensation
   • Design semantic compensations
   • Make them idempotent
   • Execute in reverse order
   • Plan for compensation failures
```

### When to Use Each Pattern

```
Choreography:
├── Simple workflows
├── Event-driven architecture
├── High autonomy desired
└── Optional participants

Orchestration:
├── Complex workflows
├── Need visibility
├── Strict ordering
└── Complex compensation
```

### Workflow Design Checklist

```
□ Each step is idempotent
□ Compensation defined for each step
□ Request IDs for tracing
□ Timeouts configured
□ Saga state persisted
□ Monitoring in place
□ Manual intervention plan
□ Testing scenarios:
   □ All steps succeed
   □ Each step fails individually
   □ Compensation failures
   □ Network failures / timeouts
```

### The Path Forward

```
Chapter 6: Workflow ✓
    ↓
Chapter 7: Build
    → CI/CD for microservices
    → Repository strategies
    → Build pipelines
```

## Practical Exercise

**Scenario**: Design a saga for hotel booking:

**Steps:**
1. Reserve hotel room (Hotel Service)
2. Charge customer (Payment Service)
3. Book transportation (Transport Service)
4. Send confirmation (Email Service)

**Your Tasks:**

1. **Design Choreography Version**
   - What events are published?
   - How do services react?
   - What happens on failure?

2. **Design Orchestration Version**
   - Draw orchestrator flow
   - Define compensation steps
   - Handle timeout scenarios

3. **Handle These Failures:**
   - Payment declined (after room reserved)
   - Transport unavailable (after payment charged)
   - Email service down (after everything else succeeded)

**Solution Hints:**

```go
// Orchestration approach
package main

import "fmt"

type HotelBookingSaga struct {
	hotelSvc     *HotelService
	paymentSvc   *PaymentService
	transportSvc *TransportService
	emailSvc     *EmailService
}

type CompensationAction struct {
	Action     string
	ResourceID string
}

func (s *HotelBookingSaga) Execute(userID, hotelID string, dates DateRange) map[string]interface{} {
	compensationStack := []CompensationAction{}
	
	// Reserve hotel
	reservation, err := s.hotelSvc.Reserve(hotelID, dates)
	if err != nil {
		return map[string]interface{}{"success": false, "error": err.Error()}
	}
	compensationStack = append(compensationStack, CompensationAction{
		Action:     "cancel_hotel",
		ResourceID: reservation.ID,
	})
	
	// Charge payment
	charge, err := s.paymentSvc.Charge(userID, reservation.Total)
	if err != nil {
		s.compensate(compensationStack)
		return map[string]interface{}{"success": false, "error": err.Error()}
	}
	compensationStack = append(compensationStack, CompensationAction{
		Action:     "refund_payment",
		ResourceID: charge.ID,
	})
	
	// Book transport (optional)
	transport, err := s.transportSvc.Book(userID, hotelID, dates)
	if err != nil {
		// Check if it's TransportUnavailable error
		if _, ok := err.(*TransportUnavailableError); ok {
			// Continue without transport (optional feature)
			fmt.Println("Transport unavailable, continuing without it")
		} else {
			s.compensate(compensationStack)
			return map[string]interface{}{"success": false, "error": err.Error()}
		}
	} else {
		compensationStack = append(compensationStack, CompensationAction{
			Action:     "cancel_transport",
			ResourceID: transport.ID,
		})
	}
	
	// Send confirmation (best effort)
	err = s.emailSvc.SendConfirmation(userID, reservation)
	if err != nil {
		// Log but don't fail saga
		logError("Email failed, but booking succeeded")
	}
	
	return map[string]interface{}{"success": true, "reservation_id": reservation.ID}
}

func (s *HotelBookingSaga) compensate(compensationStack []CompensationAction) {
	// Compensate in reverse order
	for i := len(compensationStack) - 1; i >= 0; i-- {
		action := compensationStack[i]
		
		switch action.Action {
		case "cancel_hotel":
			s.hotelSvc.Cancel(action.ResourceID)
		case "refund_payment":
			s.paymentSvc.Refund(action.ResourceID)
		case "cancel_transport":
			s.transportSvc.Cancel(action.ResourceID)
		}
	}
}

type TransportUnavailableError struct {
	Message string
}

func (e *TransportUnavailableError) Error() string {
	return e.Message
}

func logError(message string) {
	fmt.Println("ERROR:", message)
}
```

Try implementing both choreography and orchestration versions!

---

**Congratulations!** You now understand how to manage complex, multi-service workflows reliably. Next, we'll explore how to build and deploy these microservices.
