# Chapter 4: Microservice Communication Styles

## Introduction

Now that you understand what microservices are, how to model them, and how to extract them from a monolith, we face a new challenge: **How do microservices talk to each other?**

In a monolith, different parts of the application communicate through simple function calls in memory. With microservices, components are separated by network boundaries, requiring entirely different communication patterns.

This chapter explores the fundamental communication styles available when building microservices architectures. We'll cover:

- **Synchronous vs. Asynchronous Communication**
- **Request-Response Patterns**
- **Event-Driven Collaboration**
- **Different Communication Paradigms**
- **When to Use Each Style**

By the end, you'll understand the trade-offs of each approach and know how to choose the right communication style for your needs.

## The Fundamental Challenge

### From Function Calls to Network Calls

**In a Monolith:**
```go
// Simple function call (same process, same memory)
package main

type InventoryService struct{}
type PaymentService struct{}
type OrderRepository struct{}

func (s *InventoryService) CheckStock(items []Item) bool {
    // Check inventory logic
    return true
}

func (s *PaymentService) Charge(userID string, total float64) (*PaymentResult, error) {
    // Payment logic
    return &PaymentResult{Success: true}, nil
}

func (r *OrderRepository) Save(orderData *Order) (*Order, error) {
    // Save order logic
    return orderData, nil
}

func placeOrder(userID string, items []Item, total float64) (*Order, error) {
    inventoryService := &InventoryService{}
    paymentService := &PaymentService{}
    orderRepository := &OrderRepository{}
    
    // Check inventory
    inventoryAvailable := inventoryService.CheckStock(items) // Function call
    if !inventoryAvailable {
        return nil, errors.New("inventory unavailable")
    }
    
    // Process payment
    paymentResult, err := paymentService.Charge(userID, total) // Function call
    if err != nil {
        return nil, err
    }
    
    // Create order
    orderData := &Order{UserID: userID, Items: items, Total: total}
    order, err := orderRepository.Save(orderData) // Function call
    if err != nil {
        return nil, err
    }
    
    return order, nil
}

// Fast: microseconds
// Reliable: if one fails, all fails (atomic)
// Simple: no network issues
```

**With Microservices:**
```go
// Network calls (different processes, different servers)
package main

import (
	"bytes"
	"encoding/json"
	"net/http"
	"time"
)

func placeOrder(userID string, items []Item, total float64) (*Order, error) {
	httpClient := &http.Client{}
	
	// Check inventory (HTTP call to another service)
	itemsJSON, _ := json.Marshal(map[string]interface{}{"items": items})
	inventoryReq, _ := http.NewRequest("GET", "https://inventory-service/api/check", bytes.NewBuffer(itemsJSON))
	inventoryReq.Header.Set("Content-Type", "application/json")
	
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	inventoryReq = inventoryReq.WithContext(ctx)
	
	inventoryResponse, err := httpClient.Do(inventoryReq)
	// What if this times out?
	// What if inventory service is down?
	// What if network is slow?
	if err != nil {
		return nil, err
	}
	defer inventoryResponse.Body.Close()
	
	// Process payment (HTTP call to another service)
	paymentJSON, _ := json.Marshal(map[string]interface{}{
		"user_id": userID,
		"amount":  total,
	})
	paymentReq, _ := http.NewRequest("POST", "https://payment-service/api/charge", bytes.NewBuffer(paymentJSON))
	paymentReq.Header.Set("Content-Type", "application/json")
	
	ctx2, cancel2 := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel2()
	paymentReq = paymentReq.WithContext(ctx2)
	
	paymentResponse, err := httpClient.Do(paymentReq)
	// What if payment succeeds but response is lost?
	if err != nil {
		return nil, err
	}
	defer paymentResponse.Body.Close()
	
	// Create order (local database)
	orderData := &Order{UserID: userID, Items: items, Total: total}
	order, err := orderRepository.Save(orderData)
	if err != nil {
		return nil, err
	}
	
	return order, nil
}

// Slower: milliseconds to seconds
// Unreliable: network can fail
// Complex: many failure modes
```

### The Eight Fallacies of Distributed Computing

When designing microservice communication, beware of these false assumptions:

```
❌ FALLACY 1: The network is reliable
   Reality: Networks fail, packets get lost

❌ FALLACY 2: Latency is zero
   Reality: Network calls are 1000x slower than function calls

❌ FALLACY 3: Bandwidth is infinite
   Reality: Large payloads cost time and money

❌ FALLACY 4: The network is secure
   Reality: Need encryption, authentication, authorization

❌ FALLACY 5: Topology doesn't change
   Reality: Services move, IPs change, servers restart

❌ FALLACY 6: There is one administrator
   Reality: Multiple teams manage different services

❌ FALLACY 7: Transport cost is zero
   Reality: Network infrastructure has real costs

❌ FALLACY 8: The network is homogeneous
   Reality: Different protocols, versions, implementations
```

**Key Takeaway**: Microservice communication is fundamentally different from monolith communication. We must design for failure, latency, and network issues.

## Communication Styles Overview

There are two primary dimensions for categorizing communication:

### Dimension 1: Synchronous vs. Asynchronous

**Synchronous (Blocking):**
```
Service A makes request → Waits for response → Continues

┌──────────┐                     ┌──────────┐
│Service A │────── Request ─────→│Service B │
│          │                     │          │
│ (Waits)  │                     │(Process) │
│          │                     │          │
│          │◄──── Response ──────│          │
│(Continue)│                     │          │
└──────────┘                     └──────────┘

Examples: HTTP REST, gRPC
```

**Asynchronous (Non-blocking):**
```
Service A sends message → Continues immediately → Gets result later

┌──────────┐                     ┌──────────┐
│Service A │──── Message ───┐    │Service B │
│          │                │    │          │
│(Continue)│                │    │          │
│          │                └───→│(Process) │
│          │                     │          │
│          │◄──── Response ──────│(Later)   │
└──────────┘                     └──────────┘

Examples: Message queues, Event streams
```

### Dimension 2: One-to-One vs. One-to-Many

**One-to-One (Request-Response):**
```
One sender → One receiver

┌──────────┐        ┌──────────┐
│Service A │───────→│Service B │
└──────────┘        └──────────┘

Example: Get user profile
```

**One-to-Many (Publish-Subscribe):**
```
One sender → Multiple receivers

                    ┌──────────┐
                ┌──→│Service B │
┌──────────┐    │   └──────────┘
│Service A │────┤   ┌──────────┐
│(Publisher)│    ├──→│Service C │
└──────────┘    │   └──────────┘
                │   ┌──────────┐
                └──→│Service D │
                    └──────────┘

Example: Order placed event
```

### Communication Style Matrix

```
                │  One-to-One           │  One-to-Many
────────────────┼───────────────────────┼─────────────────────
Synchronous     │  Request/Response     │  --
                │  (HTTP, gRPC)         │  (Rare)
────────────────┼───────────────────────┼─────────────────────
Asynchronous    │  Async Request/Reply  │  Publish/Subscribe
                │  (Message Queue)      │  (Event Streaming)
────────────────┴───────────────────────┴─────────────────────
```

## Synchronous Communication: Request-Response

### HTTP REST APIs

The most common synchronous communication pattern.

**How It Works:**

```
Client Service                     Server Service
┌──────────────┐                  ┌──────────────┐
│              │                  │              │
│  1. Create   │                  │              │
│     HTTP     │                  │              │
│     Request  │                  │              │
│              │                  │              │
│  2. Send     │────── HTTP ─────→│  3. Receive  │
│     Request  │       Request    │     Request  │
│              │                  │              │
│              │                  │  4. Process  │
│  5. Wait     │                  │     Business │
│     (Blocked)│                  │     Logic    │
│              │                  │              │
│  7. Receive  │◄───── HTTP ──────│  6. Send     │
│     Response │       Response   │     Response │
│              │                  │              │
│  8. Continue │                  │              │
└──────────────┘                  └──────────────┘
```

**Example: Order Service Calling Payment Service**

```go
// Order Service (Client)
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

type CheckoutResponse struct {
	Status    string `json:"status"`
	PaymentID string `json:"payment_id,omitempty"`
	Error     string `json:"error,omitempty"`
}

type PaymentData struct {
	PaymentID string `json:"payment_id"`
}

type ErrorResponse struct {
	Error string `json:"error"`
}

func checkoutOrder(orderID, userID string) (*CheckoutResponse, error) {
	// 1. Get order details
	order, err := getOrder(orderID)
	if err != nil {
		return nil, err
	}
	
	// 2. Call Payment Service synchronously
	paymentRequest := map[string]interface{}{
		"user_id":  userID,
		"amount":   order.Total,
		"currency": "USD",
		"order_id": orderID,
	}
	
	paymentJSON, _ := json.Marshal(paymentRequest)
	req, _ := http.NewRequest("POST", "https://payment-service/api/v1/payments", bytes.NewBuffer(paymentJSON))
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", "Bearer xyz123")
	
	// Wait max 10 seconds
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	req = req.WithContext(ctx)
	
	client := &http.Client{}
	response, err := client.Do(req)
	
	// Handle timeout or connection errors
	if err != nil {
		if ctx.Err() == context.DeadlineExceeded {
			return &CheckoutResponse{
				Status: "timeout",
				Error:  "Payment service timed out",
			}, nil
		}
		return &CheckoutResponse{
			Status: "error",
			Error:  "Cannot reach payment service",
		}, nil
	}
	defer response.Body.Close()
	
	// 3. Check response
	if response.StatusCode == 201 {
		var paymentData PaymentData
		if err := json.NewDecoder(response.Body).Decode(&paymentData); err != nil {
			return nil, err
		}
		// Update order with payment info
		updateOrderPayment(orderID, paymentData.PaymentID)
		return &CheckoutResponse{
			Status:    "success",
			PaymentID: paymentData.PaymentID,
		}, nil
	}
	
	var errResponse ErrorResponse
	json.NewDecoder(response.Body).Decode(&errResponse)
	return &CheckoutResponse{
		Status: "failed",
		Error:  errResponse.Error,
	}, nil
}
```

**Advantages:**
```
✓ Simple and familiar (like web browsers)
✓ Easy to understand and debug
✓ Request-response cycle is clear
✓ Immediate feedback (know if it worked)
✓ Extensive tooling and libraries
```

**Disadvantages:**
```
✗ Caller blocked while waiting
✗ Both services must be available simultaneously
✗ Failure in one service affects caller immediately
✗ Can create cascading failures
✗ Tight temporal coupling (both must be up at same time)
```

### gRPC: Modern RPC Framework

**gRPC** is a high-performance, modern RPC (Remote Procedure Call) framework developed by Google.

**Key Features:**
- Uses Protocol Buffers (binary format, faster than JSON)
- HTTP/2 based (multiplexing, streaming)
- Strongly typed contracts
- Efficient serialization

**Example: Defining a Service**

```protobuf
// payment.proto
syntax = "proto3";

service PaymentService {
  rpc ProcessPayment(PaymentRequest) returns (PaymentResponse);
  rpc RefundPayment(RefundRequest) returns (RefundResponse);
}

message PaymentRequest {
  string user_id = 1;
  double amount = 2;
  string currency = 3;
  string order_id = 4;
}

message PaymentResponse {
  string payment_id = 1;
  string status = 2;
  string transaction_id = 3;
}
```

**Client Code:**

```go
// Generated from payment.proto
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	pb "path/to/payment" // Generated protobuf package
)

func main() {
	// Create channel to Payment Service
	conn, err := grpc.Dial(
		"payment-service:50051",
		grpc.WithTransportCredentials(insecure.NewCredentials()),
	)
	if err != nil {
		log.Fatalf("Failed to connect: %v", err)
	}
	defer conn.Close()
	
	client := pb.NewPaymentServiceClient(conn)
	
	// Make RPC call (looks like local function call!)
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	
	request := &pb.PaymentRequest{
		UserId:   "user123",
		Amount:   99.99,
		Currency: "USD",
		OrderId:  "order456",
	}
	
	response, err := client.ProcessPayment(ctx, request)
	if err != nil {
		log.Fatalf("RPC failed: %v", err)
	}
	
	fmt.Printf("Payment ID: %s\n", response.PaymentId)
	fmt.Printf("Status: %s\n", response.Status)
}
```

**Comparison: REST vs. gRPC**

```
┌────────────────────┬─────────────────┬──────────────────┐
│ Aspect             │ REST (JSON)     │ gRPC (Protobuf)  │
├────────────────────┼─────────────────┼──────────────────┤
│ Protocol           │ HTTP/1.1        │ HTTP/2           │
│ Payload Format     │ JSON (text)     │ Binary           │
│ Performance        │ Good            │ Excellent        │
│ Browser Support    │ Native          │ Requires proxy   │
│ Streaming          │ Limited         │ Built-in         │
│ Contract           │ Optional        │ Required         │
│ Human Readable     │ Yes             │ No (binary)      │
│ Type Safety        │ No              │ Yes              │
│ Code Generation    │ Optional        │ Required         │
└────────────────────┴─────────────────┴──────────────────┘
```

**When to Use:**
- **REST**: Public APIs, browser clients, simple CRUD
- **gRPC**: Internal services, high performance needs, streaming

### Synchronous Communication Pitfalls

**Problem 1: Cascading Failures**

```
User Request
    ↓
API Gateway (timeout: 30s)
    ↓
Order Service (timeout: 20s)
    ↓
Payment Service (timeout: 15s)
    ↓
Fraud Check Service (timeout: 10s)
    ↓
External Fraud API (slow! 12s)

Result: 
• Fraud Check times out
• Payment Service fails
• Order Service fails
• API Gateway fails
• User sees error
• ALL services affected by one slow external API!
```

**Solution: Circuit Breaker Pattern** (covered in Chapter 12)

**Problem 2: Tight Coupling**

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│Service A │────→│Service B │────→│Service C │
└──────────┘     └──────────┘     └──────────┘

If C is down:
• B cannot respond to A
• A cannot serve user
• Entire chain broken
```

**Solution: Asynchronous communication or fallback strategies**

## Asynchronous Communication: Message-Based

### Message Queues

A **message queue** decouples sender and receiver in time and space.

**Architecture:**

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│   Producer   │         │    Queue     │         │   Consumer   │
│  (Sender)    │         │  (Broker)    │         │  (Receiver)  │
└──────┬───────┘         └──────┬───────┘         └──────┬───────┘
       │                        │                        │
       │ 1. Send Message        │                        │
       ├───────────────────────→│                        │
       │                        │ (Message stored)       │
       │                        │                        │
       │ 2. Acknowledge         │                        │
       │◄───────────────────────┤                        │
       │                        │                        │
       │ (Producer continues)   │                        │
       │                        │                        │
       │                        │ 3. Poll/Subscribe      │
       │                        │◄───────────────────────┤
       │                        │                        │
       │                        │ 4. Deliver Message     │
       │                        ├───────────────────────→│
       │                        │                        │
       │                        │                        │
       │                        │ 5. Acknowledge         │
       │                        │◄───────────────────────┤
       │                        │ (Remove from queue)    │
```

**Key Characteristics:**
- **Temporal Decoupling**: Sender and receiver don't need to be available at the same time
- **Buffering**: Queue stores messages if receiver is slow or down
- **Retry**: Messages can be redelivered if processing fails
- **Load Leveling**: Absorbs traffic spikes

**Example: Order Processing with RabbitMQ**

```go
// Producer (Order Service)
package main

import (
	"encoding/json"
	"fmt"
	"log"

	"github.com/streadway/amqp"
)

type OrderEvent struct {
	EventType string  `json:"event_type"`
	OrderID   string  `json:"order_id"`
	UserID    string  `json:"user_id"`
	Total     float64 `json:"total"`
	Timestamp string  `json:"timestamp"`
}

func main() {
	// Connect to RabbitMQ
	conn, err := amqp.Dial("amqp://guest:guest@rabbitmq-server:5672/")
	if err != nil {
		log.Fatalf("Failed to connect: %v", err)
	}
	defer conn.Close()
	
	channel, err := conn.Channel()
	if err != nil {
		log.Fatalf("Failed to open channel: %v", err)
	}
	defer channel.Close()
	
	// Declare queue
	queue, err := channel.QueueDeclare(
		"order-events", // name
		true,           // durable
		false,          // delete when unused
		false,          // exclusive
		false,          // no-wait
		nil,            // arguments
	)
	if err != nil {
		log.Fatalf("Failed to declare queue: %v", err)
	}
	
	// Send message
	orderEvent := OrderEvent{
		EventType: "order_created",
		OrderID:   "ORD123",
		UserID:    "USER456",
		Total:     99.99,
		Timestamp: "2025-01-01T10:00:00Z",
	}
	
	body, err := json.Marshal(orderEvent)
	if err != nil {
		log.Fatalf("Failed to marshal JSON: %v", err)
	}
	
	err = channel.Publish(
		"",         // exchange
		queue.Name, // routing key
		false,      // mandatory
		false,      // immediate
		amqp.Publishing{
			DeliveryMode: amqp.Persistent, // Make message persistent
			ContentType:  "application/json",
			Body:         body,
		},
	)
	if err != nil {
		log.Fatalf("Failed to publish message: %v", err)
	}
	
	fmt.Println("Message sent! Order Service continues without waiting.")
}
```

```go
// Consumer (Email Notification Service)
package main

import (
	"encoding/json"
	"fmt"
	"log"

	"github.com/streadway/amqp"
)

func processOrder(delivery amqp.Delivery) {
	// Callback function to process messages
	var orderEvent OrderEvent
	err := json.Unmarshal(delivery.Body, &orderEvent)
	if err != nil {
		log.Printf("Failed to unmarshal: %v", err)
		return
	}
	
	fmt.Printf("Received order: %s\n", orderEvent.OrderID)
	
	// Send confirmation email
	userEmail := getUserEmail(orderEvent.UserID)
	sendEmail(
		userEmail,
		"Order Confirmation",
		fmt.Sprintf("Your order %s has been placed!", orderEvent.OrderID),
	)
	
	// Acknowledge message (remove from queue)
	delivery.Ack(false)
}

func main() {
	// Connect and consume
	conn, err := amqp.Dial("amqp://guest:guest@rabbitmq-server:5672/")
	if err != nil {
		log.Fatalf("Failed to connect: %v", err)
	}
	defer conn.Close()
	
	channel, err := conn.Channel()
	if err != nil {
		log.Fatalf("Failed to open channel: %v", err)
	}
	defer channel.Close()
	
	// Declare queue
	_, err = channel.QueueDeclare(
		"order-events", // name
		true,           // durable
		false,          // delete when unused
		false,          // exclusive
		false,          // no-wait
		nil,            // arguments
	)
	if err != nil {
		log.Fatalf("Failed to declare queue: %v", err)
	}
	
	// Set up consumer
	msgs, err := channel.Consume(
		"order-events", // queue
		"",             // consumer
		false,          // auto-ack (manual acknowledgment)
		false,          // exclusive
		false,          // no-local
		false,          // no-wait
		nil,            // args
	)
	if err != nil {
		log.Fatalf("Failed to register consumer: %v", err)
	}
	
	fmt.Println("Waiting for messages...")
	
	// Process messages
	forever := make(chan bool)
	
	go func() {
		for delivery := range msgs {
			processOrder(delivery)
		}
	}()
	
	<-forever
}
```

**Benefits:**

```
✓ Decoupling: Services don't need to know about each other
✓ Resilience: Messages persist if receiver is down
✓ Scalability: Multiple consumers can process messages in parallel
✓ Load Leveling: Queue absorbs traffic spikes
✓ Flexibility: Easy to add new consumers
```

**Drawbacks:**

```
✗ Complexity: Need to manage message broker
✗ Eventual Consistency: No immediate confirmation
✗ Debugging: Harder to trace message flow
✗ Message Ordering: Can be complex to guarantee
```

### Work Queues: Multiple Consumers

Distribute work across multiple workers:

```
                        ┌──────────────┐
                        │   Producer   │
                        └──────┬───────┘
                               │
                               ▼
                        ┌──────────────┐
                        │    Queue     │
                        │ [M1][M2][M3] │
                        │ [M4][M5][M6] │
                        └──────┬───────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
                ▼              ▼              ▼
         ┌──────────┐   ┌──────────┐   ┌──────────┐
         │Consumer 1│   │Consumer 2│   │Consumer 3│
         │ (Fast)   │   │ (Slow)   │   │ (Fast)   │
         └──────────┘   └──────────┘   └──────────┘
          M1, M4         M2             M3, M5, M6
```

**Use Case: Image Processing**

```go
// Producer: User uploads image
package main

import (
	"encoding/json"
)

type ProcessingTask struct {
	Task    string `json:"task"`
	ImageID string `json:"image_id"`
}

type UploadResponse struct {
	ImageID string `json:"image_id"`
	Status  string `json:"status"`
}

func uploadImage(imageFile []byte, queue MessageQueue) (*UploadResponse, error) {
	// Save to storage
	imageID, err := saveToStorage(imageFile)
	if err != nil {
		return nil, err
	}
	
	// Queue processing tasks
	tasks := []ProcessingTask{
		{Task: "generate_thumbnail", ImageID: imageID},
		{Task: "extract_metadata", ImageID: imageID},
		{Task: "run_content_moderation", ImageID: imageID},
	}
	
	for _, task := range tasks {
		taskJSON, _ := json.Marshal(task)
		queue.Send("image-processing", taskJSON)
	}
	
	return &UploadResponse{
		ImageID: imageID,
		Status:  "processing",
	}, nil
}

// Multiple consumers process tasks in parallel
// User doesn't wait for processing to complete!
```

## Event-Driven Architecture

### What Are Events?

**Event**: A notification that something has happened (past tense).

```
Examples:
• OrderPlaced
• PaymentCompleted
• UserRegistered
• InventoryUpdated
• EmailSent
```

**Key Difference from Commands:**

```
COMMAND (Request-Response):
"Please process this payment"
→ Directed to specific service
→ Expects response
→ Synchronous

EVENT (Publish-Subscribe):
"Payment was completed"
→ Broadcast to anyone interested
→ No response expected
→ Asynchronous
```

### Publish-Subscribe Pattern

**Architecture:**

```
                           ┌─────────────────┐
                           │     Event       │
                           │      Bus        │
                           │   (Pub/Sub)     │
                           └────────┬────────┘
                                    │
                ┌───────────────────┼───────────────────┐
                │                   │                   │
                ▼                   ▼                   ▼
         ┌────────────┐      ┌────────────┐     ┌────────────┐
         │ Email Svc  │      │Analytics   │     │Inventory   │
         │            │      │  Service   │     │  Service   │
         │"Send       │      │"Track      │     │"Update     │
         │ confirm"   │      │  order"    │     │  stock"    │
         └────────────┘      └────────────┘     └────────────┘

All subscribe to "OrderPlaced" event
Each handles it independently
```

**Example: E-Commerce Order Flow**

```go
// Order Service (Publisher)
package main

import (
	"time"
)

type OrderPlacedEvent struct {
	OrderID   string    `json:"order_id"`
	UserID    string    `json:"user_id"`
	Items     []Item    `json:"items"`
	Total     float64   `json:"total"`
	Timestamp time.Time `json:"timestamp"`
}

func placeOrder(userID string, items []Item, eventBus *EventBus) (*Order, error) {
	// Create order
	order, err := createOrder(userID, items)
	if err != nil {
		return nil, err
	}
	
	// Publish event
	event := OrderPlacedEvent{
		OrderID:   order.ID,
		UserID:    userID,
		Items:     items,
		Total:     order.Total,
		Timestamp: time.Now().UTC(),
	}
	eventBus.Publish("OrderPlaced", event)
	
	// Order Service is done! Doesn't wait for anything
	return order, nil
}

// Email Service (Subscriber)
func init() {
	eventBus.Subscribe("OrderPlaced", sendOrderConfirmation)
}

func sendOrderConfirmation(event OrderPlacedEvent) {
	userEmail := getUserEmail(event.UserID)
	sendEmail(Email{
		To:       userEmail,
		Subject:  "Order Confirmation",
		Template: "order_confirmation",
		Data: map[string]interface{}{
			"order_id": event.OrderID,
			"total":    event.Total,
		},
	})
}

// Analytics Service (Subscriber)
func init() {
	eventBus.Subscribe("OrderPlaced", trackOrder)
}

func trackOrder(event OrderPlacedEvent) {
	analytics.Track(AnalyticsEvent{
		Event:  "order_placed",
		UserID: event.UserID,
		Properties: map[string]interface{}{
			"order_total": event.Total,
			"item_count":  len(event.Items),
		},
	})
}

// Inventory Service (Subscriber)
func init() {
	eventBus.Subscribe("OrderPlaced", updateInventory)
}

func updateInventory(event OrderPlacedEvent) {
	for _, item := range event.Items {
		reduceStock(item.ProductID, item.Quantity)
	}
}

// Loyalty Service (Subscriber) - Can add new subscribers without changing publisher!
func init() {
	eventBus.Subscribe("OrderPlaced", awardPoints)
}

func awardPoints(event OrderPlacedEvent) {
	points := calculatePoints(event.Total)
	addLoyaltyPoints(event.UserID, points)
}
```

**Key Benefits:**

```
✓ Loose Coupling: Publisher doesn't know about subscribers
✓ Extensibility: Easy to add new subscribers
✓ Scalability: Services process events independently
✓ Resilience: If one subscriber fails, others continue
✓ Audit Trail: Events provide history of what happened
```

### Event Streaming with Apache Kafka

**Kafka** is a distributed event streaming platform for high-throughput scenarios.

**Architecture:**

```
┌─────────────────────────────────────────────────────────┐
│                    Kafka Cluster                        │
│                                                         │
│  Topic: "orders"                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Partition 0: [E1][E2][E3][E4][E5]               │  │
│  │ Partition 1: [E6][E7][E8][E9]                   │  │
│  │ Partition 2: [E10][E11][E12]                    │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
         ▲                              │
         │ Producers                    │ Consumers
         │                              ▼
┌────────────────┐            ┌────────────────┐
│ Order Service  │            │ Email Service  │
│ Payment Service│            │Analytics Svc   │
│ User Service   │            │Inventory Svc   │
└────────────────┘            └────────────────┘
```

**Key Features:**

```
1. Durability: Events stored on disk, can replay
2. Scalability: Partitioned for parallel processing
3. Ordering: Events in same partition are ordered
4. Retention: Keep events for days/weeks/forever
5. Stream Processing: Real-time event processing
```

**Example: Kafka Producer**

```go
package main

import (
	"encoding/json"
	"log"
	"time"

	"github.com/segmentio/kafka-go"
)

type OrderData struct {
	OrderID   string  `json:"order_id"`
	UserID    string  `json:"user_id"`
	Total     float64 `json:"total"`
	EventType string  `json:"event_type"`
	Timestamp string  `json:"timestamp"`
}

func placeOrder(orderData OrderData) error {
	// Create Kafka writer
	writer := kafka.NewWriter(kafka.WriterConfig{
		Brokers: []string{"kafka:9092"},
		Topic:   "orders",
	})
	defer writer.Close()
	
	// Prepare message
	event := OrderData{
		EventType: "OrderPlaced",
		OrderID:   orderData.OrderID,
		UserID:    orderData.UserID,
		Total:     orderData.Total,
		Timestamp: time.Now().UTC().Format(time.RFC3339),
	}
	
	valueBytes, err := json.Marshal(event)
	if err != nil {
		return err
	}
	
	// Publish to Kafka
	err = writer.WriteMessages(
		kafka.Message{
			Key:   []byte(orderData.UserID), // Partition key
			Value: valueBytes,
		},
	)
	
	return err
}
```

**Example: Kafka Consumer**

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"

	"github.com/segmentio/kafka-go"
)

type OrderEvent struct {
	EventType string  `json:"event_type"`
	OrderID   string  `json:"order_id"`
	UserID    string  `json:"user_id"`
	Total     float64 `json:"total"`
}

func main() {
	// Create Kafka reader
	reader := kafka.NewReader(kafka.ReaderConfig{
		Brokers: []string{"kafka:9092"},
		Topic:   "orders",
		GroupID: "email-service", // Consumer group for load balancing
	})
	defer reader.Close()
	
	fmt.Println("Waiting for messages...")
	
	for {
		message, err := reader.ReadMessage(context.Background())
		if err != nil {
			log.Printf("Error reading message: %v", err)
			continue
		}
		
		var event OrderEvent
		if err := json.Unmarshal(message.Value, &event); err != nil {
			log.Printf("Error unmarshaling: %v", err)
			continue
		}
		
		fmt.Printf("Processing: %s\n", event.EventType)
		
		if event.EventType == "OrderPlaced" {
			sendOrderConfirmationEmail(event)
		}
	}
}
```

### Event Sourcing

**Event Sourcing**: Store events as the source of truth, derive current state from events.

**Traditional Approach (State-based):**

```
Database: Current State
┌──────────────────────────────┐
│ order_id: 123                │
│ status: "shipped"            │  ← Only current state
│ total: 99.99                 │
│ updated_at: 2025-01-05       │
└──────────────────────────────┘

Lost history: How did it get to "shipped"?
```

**Event Sourcing Approach:**

```
Event Store: Complete History
┌─────────────────────────────────────────────────────┐
│ Event 1: OrderCreated                               │
│   order_id: 123, total: 99.99, time: 2025-01-01    │
├─────────────────────────────────────────────────────┤
│ Event 2: PaymentCompleted                           │
│   order_id: 123, payment_id: PAY456, time: 01-01   │
├─────────────────────────────────────────────────────┤
│ Event 3: OrderConfirmed                             │
│   order_id: 123, time: 2025-01-02                  │
├─────────────────────────────────────────────────────┤
│ Event 4: OrderShipped                               │
│   order_id: 123, tracking: TRK789, time: 01-05    │
└─────────────────────────────────────────────────────┘

Current state = Replay all events
Complete audit trail preserved!
```

**Benefits:**

```
✓ Complete Audit Trail: Know exactly what happened when
✓ Time Travel: Reconstruct state at any point in time
✓ Debugging: Replay events to reproduce bugs
✓ Analytics: Mine historical events for insights
✓ Event-Driven: Natural fit for event-driven architecture
```

**Drawbacks:**

```
✗ Complexity: More complex than CRUD
✗ Eventual Consistency: State derived asynchronously
✗ Event Schema Evolution: Hard to change event structure
✗ Storage: All events stored forever (can be large)
```

## Choosing Communication Styles

### Decision Matrix

```
┌───────────────────────┬─────────────────┬─────────────────┐
│ Use Case              │ Synchronous     │ Asynchronous    │
├───────────────────────┼─────────────────┼─────────────────┤
│ Need immediate        │ ✅ REST/gRPC    │ ❌ Too slow     │
│ response              │                 │                 │
├───────────────────────┼─────────────────┼─────────────────┤
│ Long-running task     │ ❌ Blocks       │ ✅ Queue/Event  │
│                       │    caller       │                 │
├───────────────────────┼─────────────────┼─────────────────┤
│ Multiple subscribers  │ ❌ Hard         │ ✅ Pub/Sub      │
│                       │                 │                 │
├───────────────────────┼─────────────────┼─────────────────┤
│ Guaranteed delivery   │ ⚠️ Need retry  │ ✅ Queue        │
│                       │   logic         │                 │
├───────────────────────┼─────────────────┼─────────────────┤
│ Simple query          │ ✅ REST API     │ ❌ Overkill    │
│                       │                 │                 │
├───────────────────────┼─────────────────┼─────────────────┤
│ High throughput       │ ⚠️ Limited     │ ✅ Kafka        │
│                       │                 │                 │
├───────────────────────┼─────────────────┼─────────────────┤
│ Loose coupling        │ ❌ Tight        │ ✅ Events       │
│                       │                 │                 │
└───────────────────────┴─────────────────┴─────────────────┘
```

### Real-World Scenarios

**Scenario 1: User Login**

```
Requirement: Validate credentials, return session token immediately

Choice: Synchronous (REST API)

Why:
✓ Need immediate response (user waiting)
✓ Simple request-response
✓ No need for queues

┌──────────────┐         ┌──────────────┐
│ Web Client   │── POST ─→│ Auth Service │
│              │         │              │
│              │◄─ Token ─│              │
└──────────────┘         └──────────────┘
```

**Scenario 2: Video Upload Processing**

```
Requirement: User uploads video, needs transcoding, thumbnails, etc.

Choice: Asynchronous (Message Queue)

Why:
✓ Long-running (minutes to hours)
✓ Multiple processing steps
✓ Don't block user
✗ User doesn't need immediate result

┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│ Upload API   │─ Queue ─→│ Transcode    │─ Queue ─→│ Thumbnail    │
│              │         │  Service     │         │  Service     │
│ (Returns     │         │              │         │              │
│  immediately)│         │ (Background) │         │ (Background) │
└──────────────┘         └──────────────┘         └──────────────┘
```

**Scenario 3: Order Placed**

```
Requirement: Multiple actions needed (email, inventory, analytics, loyalty)

Choice: Event-Driven (Pub/Sub)

Why:
✓ Multiple subscribers
✓ Loose coupling (can add more later)
✓ Each subscriber independent
✓ Extensible

┌──────────────┐
│ Order Service│
│ (Publisher)  │
└──────┬───────┘
       │ OrderPlaced Event
       │
       ├──────────────┬──────────────┬──────────────┐
       ▼              ▼              ▼              ▼
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Email   │   │Inventory │   │Analytics │   │ Loyalty  │
│  Service │   │ Service  │   │ Service  │   │ Service  │
└──────────┘   └──────────┘   └──────────┘   └──────────┘
```

**Scenario 4: Check Product Availability**

```
Requirement: Show real-time stock on product page

Choice: Synchronous (REST API or gRPC)

Why:
✓ Need immediate, accurate result
✓ Simple query
✓ User is waiting
✗ Async would be too slow for UI

┌──────────────┐         ┌──────────────┐
│  Frontend    │── GET ──→│ Inventory    │
│              │         │  Service     │
│              │◄─ Stock ─│              │
└──────────────┘         └──────────────┘
```

### Hybrid Approaches

Most real systems use a mix:

```
E-Commerce System Communication

Synchronous (REST):
├── Get product details
├── Check inventory
├── Validate coupon code
└── Get user profile

Asynchronous (Queue):
├── Process payment (long-running)
├── Generate invoice PDF
├── Send shipping label
└── Update analytics

Event-Driven (Pub/Sub):
├── OrderPlaced → Email, Inventory, Analytics
├── PaymentCompleted → Order, Accounting
├── UserRegistered → Email, CRM, Analytics
└── InventoryLow → Purchasing, Notifications
```

## Communication Patterns Comparison

### Pattern: Request-Response (Synchronous)

**Best For:**
- Simple queries
- CRUD operations
- Need immediate response
- Client-facing APIs

**Example Technologies:**
- HTTP REST
- gRPC
- GraphQL

**Code Pattern:**
```go
// Direct call, wait for response
package main

import (
	"encoding/json"
	"io"
	"net/http"
)

func main() {
	httpClient := &http.Client{}
	resp, err := httpClient.Get("https://service-b/data")
	if err != nil {
		// handle error
		return
	}
	defer resp.Body.Close()
	
	body, _ := io.ReadAll(resp.Body)
	var result map[string]interface{}
	json.Unmarshal(body, &result)
	// Use result immediately
}
```

### Pattern: Fire and Forget (Asynchronous)

**Best For:**
- Notifications
- Logging
- Metrics
- No response needed

**Example Technologies:**
- UDP
- One-way message queues

**Code Pattern:**
```go
// Send message, don't wait
messageQueue.Send("notifications", data)
// Continue immediately, no response
```

### Pattern: Request-Acknowledge-Callback

**Best For:**
- Long-running tasks
- Payment processing
- Complex workflows

**Example Technologies:**
- Webhooks
- Callback URLs

**Code Pattern:**
```go
import (
	"bytes"
	"encoding/json"
	"io"
	"net/http"
)

// 1. Send request with callback URL
type PaymentRequest struct {
	Amount      float64 `json:"amount"`
	CallbackURL string  `json:"callback_url"`
}

type PaymentResponse struct {
	TaskID string `json:"task_id"`
}

func processPayment() (string, error) {
	reqBody := PaymentRequest{
		Amount:      99.99,
		CallbackURL: "https://my-service/payment-callback",
	}
	
	jsonData, _ := json.Marshal(reqBody)
	resp, err := http.Post("https://payment-service/process", "application/json", bytes.NewBuffer(jsonData))
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()
	
	body, _ := io.ReadAll(resp.Body)
	var result PaymentResponse
	json.Unmarshal(body, &result)
	
	// Get immediate acknowledgment
	return result.TaskID, nil
}

// 2. Later, receive callback
func paymentCallback(w http.ResponseWriter, r *http.Request) {
	body, _ := io.ReadAll(r.Body)
	defer r.Body.Close()
	
	var result map[string]interface{}
	json.Unmarshal(body, &result)
	// Process payment result
	
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]string{"status": "received"})
}
```

### Pattern: Saga (Distributed Transaction)

**Best For:**
- Multi-step workflows
- Need to maintain consistency
- Compensating actions needed

**Example Technologies:**
- Message queues
- Event streams

**Code Pattern:**
```go
// Choreography-based saga
func placeOrder(orderData OrderData) error {
	// Step 1: Create order
	order, err := createOrder(orderData)
	if err != nil {
		return err
	}
	eventBus.Publish("OrderCreated", order)
	
	// Other services react to events:
	// - PaymentService processes payment → PaymentCompleted event
	// - InventoryService reserves stock → InventoryReserved event
	// - ShippingService creates shipment → ShipmentCreated event
	
	// If any step fails:
	// - Service publishes failure event
	// - Previous steps compensate (refund, unreserve, cancel)
	
	return nil
}
```

## Best Practices

### 1. Design for Failure

```go
import (
	"context"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"net/http"
	"time"
)

type User struct {
	ID   string `json:"id"`
	Name string `json:"name"`
}

// ❌ BAD: Assume network calls always work
func getUserBad(userID string) (*User, error) {
	resp, err := http.Get(fmt.Sprintf("https://user-service/users/%s", userID))
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	
	body, _ := io.ReadAll(resp.Body)
	var user User
	json.Unmarshal(body, &user)
	return &user, nil
}

// ✅ GOOD: Handle failures gracefully
func getUser(userID string) (*User, error) {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()
	
	req, err := http.NewRequestWithContext(ctx, "GET", 
		fmt.Sprintf("https://user-service/users/%s", userID), nil)
	if err != nil {
		return nil, err
	}
	
	client := &http.Client{}
	resp, err := client.Do(req)
	if err != nil {
		if ctx.Err() == context.DeadlineExceeded {
			log.Printf("Timeout getting user %s", userID)
			return nil, nil // Or cached data, or retry
		}
		return nil, err
	}
	defer resp.Body.Close()
	
	if resp.StatusCode == http.StatusNotFound {
		return nil, nil
	}
	
	if resp.StatusCode != http.StatusOK {
		log.Printf("HTTP error: status %d", resp.StatusCode)
		return nil, fmt.Errorf("HTTP error: %d", resp.StatusCode)
	}
	
	body, err := io.ReadAll(resp.Body)
	if err != nil {
		log.Printf("Unexpected error: %v", err)
		return nil, err
	}
	
	var user User
	if err := json.Unmarshal(body, &user); err != nil {
		return nil, err
	}
	
	return &user, nil
}
```

### 2. Use Timeouts

```go
import (
	"context"
	"net"
	"net/http"
	"time"
)

// Always set timeouts
func makeRequestWithTimeout(url string) (*http.Response, error) {
	client := &http.Client{
		Timeout: 10 * time.Second, // Overall timeout
		Transport: &http.Transport{
			DialContext: (&net.Dialer{
				Timeout: 3 * time.Second, // Connect timeout
			}).DialContext,
		},
	}
	
	resp, err := client.Get(url)
	return resp, err
}

// For queues, set visibility timeout
func receiveMessage(queue Queue) (*Message, error) {
	message, err := queue.ReceiveMessage(
		300 * time.Second, // 5 minutes to process
	)
	return message, err
}
```

### 3. Implement Retries with Backoff

```go
import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"math"
	"net/http"
	"time"
)

func callExternalService(data map[string]interface{}) (map[string]interface{}, error) {
	var result map[string]interface{}
	maxAttempts := 3
	
	for attempt := 0; attempt < maxAttempts; attempt++ {
		// Exponential backoff: 0s → 1s → 2s → 4s
		if attempt > 0 {
			waitTime := time.Duration(math.Pow(2, float64(attempt-1))) * time.Second
			if waitTime > 10*time.Second {
				waitTime = 10 * time.Second // Max 10 seconds
			}
			time.Sleep(waitTime)
		}
		
		jsonData, _ := json.Marshal(data)
		resp, err := http.Post("https://external-api", "application/json", bytes.NewBuffer(jsonData))
		
		if err != nil {
			if attempt == maxAttempts-1 {
				return nil, err // Last attempt, give up
			}
			continue // Retry
		}
		defer resp.Body.Close()
		
		if resp.StatusCode >= 200 && resp.StatusCode < 300 {
			body, _ := io.ReadAll(resp.Body)
			json.Unmarshal(body, &result)
			return result, nil
		}
		
		if attempt == maxAttempts-1 {
			return nil, fmt.Errorf("HTTP error: %d", resp.StatusCode)
		}
	}
	
	return result, nil
}

// Retries: 0s → 1s → 2s → 4s → give up
```

### 4. Idempotency

Ensure operations can be safely retried:

```go
import (
	"encoding/json"
	"net/http"

	"github.com/gorilla/mux"
)

// ❌ BAD: Not idempotent
func addItemBad(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	orderID := vars["order_id"]
	
	// Problem: Calling twice adds item twice!
	order, _ := getOrder(orderID)
	
	var item Item
	json.NewDecoder(r.Body).Decode(&item)
	order.Items = append(order.Items, item)
	order.Save()
	
	w.WriteHeader(http.StatusCreated)
}

// ✅ GOOD: Idempotent
func addItem(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	orderID := vars["order_id"]
	itemID := vars["item_id"]
	
	// Calling multiple times has same effect
	order, _ := getOrder(orderID)
	
	var itemData Item
	json.NewDecoder(r.Body).Decode(&itemData)
	
	// Check if item already exists
	existing := order.GetItem(itemID)
	if existing != nil {
		// Update existing
		existing.Update(itemData)
	} else {
		// Add new
		itemData.ID = itemID
		order.Items = append(order.Items, itemData)
	}
	
	order.Save()
	
	w.WriteHeader(http.StatusOK)
}
```

### 5. Use Circuit Breakers

Prevent cascading failures:

```go
import (
	"bytes"
	"encoding/json"
	"errors"
	"net/http"
	"sync"
	"time"
)

type CircuitBreaker struct {
	maxFailures      int
	timeoutDuration  time.Duration
	failureCount     int
	lastFailureTime  time.Time
	state            string // "closed", "open", "half-open"
	mutex            sync.RWMutex
}

func NewCircuitBreaker(maxFailures int, timeout time.Duration) *CircuitBreaker {
	return &CircuitBreaker{
		maxFailures:     maxFailures,
		timeoutDuration: timeout,
		state:           "closed",
	}
}

var ErrCircuitOpen = errors.New("circuit breaker is open")

func (cb *CircuitBreaker) Call(fn func() error) error {
	cb.mutex.Lock()
	defer cb.mutex.Unlock()
	
	// Check if circuit should transition from open to half-open
	if cb.state == "open" {
		if time.Since(cb.lastFailureTime) > cb.timeoutDuration {
			cb.state = "half-open"
			cb.failureCount = 0
		} else {
			return ErrCircuitOpen
		}
	}
	
	// Try to call the function
	err := fn()
	
	if err != nil {
		cb.failureCount++
		cb.lastFailureTime = time.Now()
		
		if cb.failureCount >= cb.maxFailures {
			cb.state = "open" // Open after max failures
		}
		return err
	}
	
	// Success: reset circuit
	cb.failureCount = 0
	cb.state = "closed"
	return nil
}

// Circuit breaker wraps external calls
var breaker = NewCircuitBreaker(
	5,               // Open after 5 failures
	60*time.Second,  // Stay open for 60s
)

func callPaymentService(data map[string]interface{}) (map[string]interface{}, error) {
	var result map[string]interface{}
	
	err := breaker.Call(func() error {
		jsonData, _ := json.Marshal(data)
		resp, err := http.Post("https://payment-service/charge", "application/json", bytes.NewBuffer(jsonData))
		if err != nil {
			return err
		}
		defer resp.Body.Close()
		
		if resp.StatusCode != http.StatusOK {
			return errors.New("payment service error")
		}
		
		return json.NewDecoder(resp.Body).Decode(&result)
	})
	
	if err != nil {
		if err == ErrCircuitOpen {
			// Circuit is open, fail fast
			return map[string]interface{}{
				"error": "Payment service unavailable, try later",
			}, err
		}
		return nil, err
	}
	
	return result, nil
}
```

### 6. Message Versioning

Plan for schema evolution:

```json
// Version 1
{
  "version": "1.0",
  "event_type": "OrderPlaced",
  "order_id": "123",
  "total": 99.99
}

// Version 2 (added fields, backward compatible)
{
  "version": "2.0",
  "event_type": "OrderPlaced",
  "order_id": "123",
  "total": 99.99,
  "currency": "USD",
  "tax": 8.99
}

// Consumer handles both:
if message['version'] == '1.0':
    currency = 'USD'  # Default
    tax = 0
else:
    currency = message.get('currency', 'USD')
    tax = message.get('tax', 0)
```

## Summary and Key Takeaways

### Communication Styles

```
Synchronous:
✓ REST (HTTP/JSON) - Simple, universal
✓ gRPC (HTTP/2/Protobuf) - High performance
✓ GraphQL - Flexible queries
When: Need immediate response, simple queries

Asynchronous:
✓ Message Queues (RabbitMQ, SQS) - Reliable delivery
✓ Event Streaming (Kafka) - High throughput, replay
✓ Pub/Sub (Redis, SNS) - Multiple subscribers
When: Long tasks, multiple subscribers, loose coupling
```

### Decision Framework

```
Ask yourself:

1. Do I need immediate response?
   YES → Synchronous (REST/gRPC)
   NO → Asynchronous (Queue/Event)

2. How many receivers?
   ONE → Request-Response
   MANY → Publish-Subscribe

3. How long does it take?
   < 1 second → Synchronous OK
   > 1 second → Asynchronous better

4. How important is reliability?
   CRITICAL → Queue (guaranteed delivery)
   BEST EFFORT → Direct call

5. Need to add subscribers later?
   YES → Event-driven
   NO → Direct call OK
```

### Best Practices Checklist

```
□ Always set timeouts
□ Implement retries with exponential backoff
□ Design for idempotency
□ Use circuit breakers for external calls
□ Handle failures gracefully
□ Version your messages/APIs
□ Monitor latency and errors
□ Use correlation IDs for tracing
□ Document communication contracts
□ Test failure scenarios
```

### The Path Forward

```
Chapter 4: Communication Styles ✓
    ↓
Chapter 5: Implementing Microservice Communication
    → Specific technologies (HTTP, gRPC, Kafka)
    → Protocols and data formats
    → Service mesh and API gateways
```

## Practical Exercise

**Scenario**: Design communication for a ride-sharing app (like Uber).

**Services:**
- User Service
- Driver Service
- Trip Service
- Payment Service
- Notification Service

**Tasks:**

1. **User requests ride**: Which communication style? Why?
2. **Driver accepts ride**: Notify user immediately. How?
3. **Trip completes**: Update multiple systems (payment, analytics, ratings). How?
4. **Send receipt email**: Can this fail without affecting trip? How?

**Example Solution:**

```
1. User requests ride:
   Style: Synchronous (REST)
   Why: Need immediate response (available drivers, ETA)
   
   User App → POST /trips → Trip Service
                          ← {trip_id, status: "searching"}

2. Driver accepts ride:
   Style: Real-time (WebSocket or Server-Sent Events)
   Why: User needs immediate notification
   
   Driver App → POST /trips/{id}/accept → Trip Service
   Trip Service → WebSocket → User App (real-time update)

3. Trip completes:
   Style: Event-driven (Pub/Sub)
   Why: Multiple systems need to react independently
   
   Trip Service → Publish "TripCompleted" event
                ├→ Payment Service (charge customer)
                ├→ Analytics Service (record metrics)
                ├→ Rating Service (request rating)
                └→ Loyalty Service (award points)

4. Send receipt email:
   Style: Asynchronous (Message Queue)
   Why: Can fail/retry without affecting trip completion
   
   Payment Service → Queue "send-receipt" → Email Service
   (If email fails, trip still completes successfully)
```

---

**Congratulations!** You now understand the fundamental communication patterns for microservices. In the next chapter, we'll dive into specific technologies and implementations for each pattern.
