# Chapter 5: Implementing Microservice Communication

## Introduction

In Chapter 4, we explored the fundamental communication styles—synchronous vs. asynchronous, request-response vs. event-driven. Now it's time to get practical: **How do we actually implement these patterns?**

This chapter dives into specific technologies, protocols, and tools you'll use to enable microservices to communicate. We'll cover:

- **HTTP/REST APIs**: Implementation details and best practices
- **gRPC**: High-performance RPC framework
- **Message Brokers**: RabbitMQ, Apache Kafka, AWS SQS
- **API Gateways**: Unified entry points
- **Service Discovery**: Finding services dynamically
- **Service Mesh**: Advanced communication infrastructure

By the end, you'll know how to choose and implement the right communication technology for your needs.

## HTTP REST APIs: The Universal Standard

REST (Representational State Transfer) using HTTP is the most common way microservices communicate.

### REST Principles

**1. Resources**: Everything is a resource with a unique identifier (URI)

```
Resources:
GET    /users           → List of users
GET    /users/123       → Specific user
GET    /orders          → List of orders
GET    /orders/456      → Specific order
GET    /orders/456/items → Order items
```

**2. HTTP Methods**: Standard verbs for operations

```
GET     /users/123     → Read (retrieve user)
POST    /users         → Create (new user)
PUT     /users/123     → Update (replace user)
PATCH   /users/123     → Partial update
DELETE  /users/123     → Delete user
```

**3. Stateless**: Each request contains all necessary information

```
❌ BAD: Server remembers state
Request 1: POST /login → Session stored on server
Request 2: GET /profile → Uses server-side session

✅ GOOD: Client sends state
Request 1: POST /login → Returns JWT token
Request 2: GET /profile
           Header: Authorization: Bearer <JWT>
           (Token contains all needed info)
```

**4. Standard HTTP Status Codes**

```
2xx Success:
200 OK                  → Request succeeded
201 Created             → Resource created
204 No Content          → Success, no body

3xx Redirection:
301 Moved Permanently   → Resource moved
304 Not Modified        → Use cached version

4xx Client Errors:
400 Bad Request         → Invalid request
401 Unauthorized        → Authentication required
403 Forbidden           → No permission
404 Not Found           → Resource doesn't exist
409 Conflict            → State conflict
422 Unprocessable       → Validation failed

5xx Server Errors:
500 Internal Server Error → Generic server error
502 Bad Gateway          → Upstream service error
503 Service Unavailable  → Temporarily down
504 Gateway Timeout      → Upstream timeout
```

### Implementing a REST API

**Example: Product Service API**

```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"strconv"
	"sync"

	"github.com/google/uuid"
	"github.com/gorilla/mux"
)

// Product represents a product model
type Product struct {
	ID          string  `json:"id"`
	Name        string  `json:"name"`
	Description string  `json:"description"`
	Price       float64 `json:"price"`
	Category    string  `json:"category"`
	InStock     bool    `json:"in_stock"`
}

// In-memory database (use real DB in production)
var (
	products = make(map[string]Product)
	mu       sync.RWMutex
)

// GET /api/v1/products - List all products
func listProducts(w http.ResponseWriter, r *http.Request) {
	// Query parameters
	page, _ := strconv.Atoi(r.URL.Query().Get("page"))
	if page == 0 {
		page = 1
	}
	perPage, _ := strconv.Atoi(r.URL.Query().Get("per_page"))
	if perPage == 0 {
		perPage = 20
	}
	category := r.URL.Query().Get("category")

	mu.RLock()
	defer mu.RUnlock()

	// Filter
	filtered := []Product{}
	for _, p := range products {
		if category == "" || p.Category == category {
			filtered = append(filtered, p)
		}
	}

	// Paginate
	start := (page - 1) * perPage
	end := start + perPage
	if start > len(filtered) {
		start = len(filtered)
	}
	if end > len(filtered) {
		end = len(filtered)
	}
	paginated := filtered[start:end]

	response := map[string]interface{}{
		"data":     paginated,
		"page":     page,
		"per_page": perPage,
		"total":    len(filtered),
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(response)
}

// GET /api/v1/products/{id} - Get single product
func getProduct(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	productID := vars["id"]

	mu.RLock()
	product, exists := products[productID]
	mu.RUnlock()

	if !exists {
		http.Error(w, `{"error":"Product not found"}`, http.StatusNotFound)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(product)
}

// POST /api/v1/products - Create product
func createProduct(w http.ResponseWriter, r *http.Request) {
	var data map[string]interface{}
	if err := json.NewDecoder(r.Body).Decode(&data); err != nil {
		http.Error(w, `{"error":"Invalid JSON"}`, http.StatusBadRequest)
		return
	}

	// Validation
	requiredFields := []string{"name", "price", "category"}
	for _, field := range requiredFields {
		if _, exists := data[field]; !exists {
			http.Error(w, fmt.Sprintf(`{"error":"Missing required field: %s"}`, field), http.StatusBadRequest)
			return
		}
	}

	price, ok := data["price"].(float64)
	if !ok || price <= 0 {
		http.Error(w, `{"error":"Price must be positive"}`, http.StatusBadRequest)
		return
	}

	// Create
	productID := uuid.New().String()
	description, _ := data["description"].(string)
	inStock, _ := data["in_stock"].(bool)
	if _, exists := data["in_stock"]; !exists {
		inStock = true
	}

	product := Product{
		ID:          productID,
		Name:        data["name"].(string),
		Description: description,
		Price:       price,
		Category:    data["category"].(string),
		InStock:     inStock,
	}

	mu.Lock()
	products[productID] = product
	mu.Unlock()

	// Return with Location header
	w.Header().Set("Content-Type", "application/json")
	w.Header().Set("Location", fmt.Sprintf("/api/v1/products/%s", productID))
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(product)
}

// PUT /api/v1/products/{id} - Update product
func updateProduct(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	productID := vars["id"]

	mu.RLock()
	_, exists := products[productID]
	mu.RUnlock()

	if !exists {
		http.Error(w, `{"error":"Product not found"}`, http.StatusNotFound)
		return
	}

	var data map[string]interface{}
	if err := json.NewDecoder(r.Body).Decode(&data); err != nil {
		http.Error(w, `{"error":"Invalid JSON"}`, http.StatusBadRequest)
		return
	}

	// Validation
	requiredFields := []string{"name", "price", "category"}
	for _, field := range requiredFields {
		if _, exists := data[field]; !exists {
			http.Error(w, fmt.Sprintf(`{"error":"Missing required field: %s"}`, field), http.StatusBadRequest)
			return
		}
	}

	// Update (full replacement)
	description, _ := data["description"].(string)
	inStock, _ := data["in_stock"].(bool)

	product := Product{
		ID:          productID,
		Name:        data["name"].(string),
		Description: description,
		Price:       data["price"].(float64),
		Category:    data["category"].(string),
		InStock:     inStock,
	}

	mu.Lock()
	products[productID] = product
	mu.Unlock()

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(product)
}

// PATCH /api/v1/products/{id} - Partial update
func patchProduct(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	productID := vars["id"]

	mu.Lock()
	defer mu.Unlock()

	product, exists := products[productID]
	if !exists {
		http.Error(w, `{"error":"Product not found"}`, http.StatusNotFound)
		return
	}

	var data map[string]interface{}
	if err := json.NewDecoder(r.Body).Decode(&data); err != nil {
		http.Error(w, `{"error":"Invalid JSON"}`, http.StatusBadRequest)
		return
	}

	// Update only provided fields
	if name, ok := data["name"].(string); ok {
		product.Name = name
	}
	if description, ok := data["description"].(string); ok {
		product.Description = description
	}
	if price, ok := data["price"].(float64); ok {
		product.Price = price
	}
	if category, ok := data["category"].(string); ok {
		product.Category = category
	}
	if inStock, ok := data["in_stock"].(bool); ok {
		product.InStock = inStock
	}

	products[productID] = product

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(product)
}

// DELETE /api/v1/products/{id} - Delete product
func deleteProduct(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	productID := vars["id"]

	mu.Lock()
	defer mu.Unlock()

	if _, exists := products[productID]; !exists {
		http.Error(w, `{"error":"Product not found"}`, http.StatusNotFound)
		return
	}

	delete(products, productID)
	w.WriteHeader(http.StatusNoContent)
}

func main() {
	r := mux.NewRouter()

	// Routes
	r.HandleFunc("/api/v1/products", listProducts).Methods("GET")
	r.HandleFunc("/api/v1/products", createProduct).Methods("POST")
	r.HandleFunc("/api/v1/products/{id}", getProduct).Methods("GET")
	r.HandleFunc("/api/v1/products/{id}", updateProduct).Methods("PUT")
	r.HandleFunc("/api/v1/products/{id}", patchProduct).Methods("PATCH")
	r.HandleFunc("/api/v1/products/{id}", deleteProduct).Methods("DELETE")

	fmt.Println("Server starting on :5000")
	http.ListenAndServe(":5000", r)
}
```

### REST API Best Practices

**1. Versioning**

```
Option 1: URL Path (Most common)
GET /api/v1/products
GET /api/v2/products

Option 2: Header
GET /api/products
Header: API-Version: 1

Option 3: Query Parameter
GET /api/products?version=1
```

**2. Use Proper HTTP Methods**

```
✅ CORRECT:
GET    /products       → List products
POST   /products       → Create product
GET    /products/123   → Get product
PUT    /products/123   → Update product
DELETE /products/123   → Delete product

❌ WRONG:
GET  /getProducts
POST /createProduct
POST /updateProduct/123
POST /deleteProduct/123
```

**3. Return Appropriate Status Codes**

```go
// Success cases
w.WriteHeader(http.StatusOK)              // 200 OK
w.WriteHeader(http.StatusCreated)         // 201 Created
w.WriteHeader(http.StatusNoContent)       // 204 No Content

// Client error cases
http.Error(w, `{"error":"msg"}`, http.StatusBadRequest)  // 400
http.Error(w, `{"error":"msg"}`, http.StatusNotFound)    // 404
http.Error(w, `{"error":"msg"}`, http.StatusConflict)    // 409

// Server error cases
http.Error(w, `{"error":"msg"}`, http.StatusInternalServerError) // 500
http.Error(w, `{"error":"msg"}`, http.StatusServiceUnavailable)  // 503
```

**4. HATEOAS (Hypermedia)**

Include links to related resources:

```json
{
  "id": "123",
  "name": "Laptop",
  "price": 999.99,
  "_links": {
    "self": "/api/v1/products/123",
    "category": "/api/v1/categories/electronics",
    "reviews": "/api/v1/products/123/reviews",
    "add_to_cart": {
      "href": "/api/v1/cart/items",
      "method": "POST"
    }
  }
}
```

**5. Pagination**

```go
func listProducts(w http.ResponseWriter, r *http.Request) {
	page, _ := strconv.Atoi(r.URL.Query().Get("page"))
	if page == 0 {
		page = 1
	}
	perPage, _ := strconv.Atoi(r.URL.Query().Get("per_page"))
	if perPage == 0 {
		perPage = 20
	}

	// ... get data ...

	nextPage := ""
	if hasNext {
		nextPage = fmt.Sprintf("/api/v1/products?page=%d", page+1)
	}
	prevPage := ""
	if page > 1 {
		prevPage = fmt.Sprintf("/api/v1/products?page=%d", page-1)
	}

	response := map[string]interface{}{
		"data": items,
		"pagination": map[string]interface{}{
			"page":        page,
			"per_page":    perPage,
			"total_pages": totalPages,
			"total_items": totalItems,
		},
		"_links": map[string]interface{}{
			"self": fmt.Sprintf("/api/v1/products?page=%d", page),
			"next": nextPage,
			"prev": prevPage,
		},
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(response)
}
```

**6. Filtering and Sorting**

```
GET /api/v1/products?category=electronics&min_price=100&max_price=500
GET /api/v1/products?sort=price&order=asc
GET /api/v1/products?search=laptop
```

## gRPC: High-Performance RPC

gRPC is a modern, high-performance RPC framework using Protocol Buffers and HTTP/2.

### Why gRPC?

```
Advantages over REST:
✓ Faster: Binary protocol (Protocol Buffers)
✓ Streaming: Bidirectional streaming built-in
✓ Type-safe: Strong contracts via .proto files
✓ Code generation: Client/server code auto-generated
✓ Multiple languages: Works across many languages

Disadvantages:
✗ Not browser-friendly: Needs grpc-web proxy
✗ Binary format: Not human-readable
✗ Steeper learning curve
```

### Implementing gRPC

**Step 1: Define Service Contract (.proto file)**

```protobuf
// product_service.proto
syntax = "proto3";

package product;

// Service definition
service ProductService {
  // Unary RPC (request-response)
  rpc GetProduct(GetProductRequest) returns (Product);
  
  // Server streaming
  rpc ListProducts(ListProductsRequest) returns (stream Product);
  
  // Client streaming
  rpc CreateProducts(stream CreateProductRequest) returns (CreateProductsResponse);
  
  // Bidirectional streaming
  rpc UpdateProductsStream(stream UpdateProductRequest) returns (stream UpdateProductResponse);
}

// Message definitions
message Product {
  string id = 1;
  string name = 2;
  string description = 3;
  double price = 4;
  string category = 5;
  bool in_stock = 6;
}

message GetProductRequest {
  string id = 1;
}

message ListProductsRequest {
  string category = 1;
  int32 page = 2;
  int32 per_page = 3;
}

message CreateProductRequest {
  string name = 1;
  double price = 2;
  string category = 3;
}

message CreateProductsResponse {
  int32 created_count = 1;
  repeated string product_ids = 2;
}

message UpdateProductRequest {
  string id = 1;
  Product product = 2;
}

message UpdateProductResponse {
  string id = 1;
  bool success = 2;
}
```

**Step 2: Generate Code**

```bash
# Install Protocol Buffers compiler
# Install gRPC tools

# Generate Go code
protoc --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  product_service.proto

# Generates:
# - product_service.pb.go (message types)
# - product_service_grpc.pb.go (service interface and client)
```

**Step 3: Implement Server**

```go
// product_service_server.go
package main

import (
	"context"
	"fmt"
	"log"
	"net"
	"sync"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"
	
	pb "path/to/product_service"
)

type productServer struct {
	pb.UnimplementedProductServiceServer
	products map[string]*pb.Product
	mu       sync.RWMutex
}

// Unary RPC
func (s *productServer) GetProduct(ctx context.Context, req *pb.GetProductRequest) (*pb.Product, error) {
	productID := req.GetId()

	s.mu.RLock()
	product, exists := s.products[productID]
	s.mu.RUnlock()

	if !exists {
		return nil, status.Errorf(codes.NotFound, "Product %s not found", productID)
	}

	return product, nil
}

// Server streaming RPC
func (s *productServer) ListProducts(req *pb.ListProductsRequest, stream pb.ProductService_ListProductsServer) error {
	category := req.GetCategory()

	s.mu.RLock()
	defer s.mu.RUnlock()

	for _, product := range s.products {
		if category == "" || product.Category == category {
			if err := stream.Send(product); err != nil {
				return err
			}
		}
	}

	return nil
}

// Client streaming RPC
func (s *productServer) CreateProducts(stream pb.ProductService_CreateProductsServer) error {
	var createdIDs []string

	for {
		req, err := stream.Recv()
		if err == io.EOF {
			// Client finished sending
			return stream.SendAndClose(&pb.CreateProductsResponse{
				CreatedCount: int32(len(createdIDs)),
				ProductIds:   createdIDs,
			})
		}
		if err != nil {
			return err
		}

		// Create product
		productID := uuid.New().String()
		product := &pb.Product{
			Id:       productID,
			Name:     req.GetName(),
			Price:    req.GetPrice(),
			Category: req.GetCategory(),
		}

		s.mu.Lock()
		s.products[productID] = product
		s.mu.Unlock()

		createdIDs = append(createdIDs, productID)
	}
}

func main() {
	lis, err := net.Listen("tcp", ":50051")
	if err != nil {
		log.Fatalf("failed to listen: %v", err)
	}

	s := grpc.NewServer()
	pb.RegisterProductServiceServer(s, &productServer{
		products: make(map[string]*pb.Product),
	})

	fmt.Println("gRPC server started on port 50051")
	if err := s.Serve(lis); err != nil {
		log.Fatalf("failed to serve: %v", err)
	}
}
```

**Step 4: Implement Client**

```go
// product_service_client.go
package main

import (
	"context"
	"fmt"
	"io"
	"log"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	
	pb "path/to/product_service"
)

func main() {
	// Create connection to server
	conn, err := grpc.Dial("localhost:50051", grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		log.Fatalf("did not connect: %v", err)
	}
	defer conn.Close()

	client := pb.NewProductServiceClient(conn)
	ctx, cancel := context.WithTimeout(context.Background(), time.Second*10)
	defer cancel()

	// Unary call
	fmt.Println("=== Unary Call ===")
	resp, err := client.GetProduct(ctx, &pb.GetProductRequest{Id: "123"})
	if err != nil {
		log.Printf("Error: %v", err)
	} else {
		fmt.Printf("Product: %s, Price: $%.2f\n", resp.GetName(), resp.GetPrice())
	}

	// Server streaming
	fmt.Println("\n=== Server Streaming ===")
	stream, err := client.ListProducts(ctx, &pb.ListProductsRequest{Category: "electronics"})
	if err != nil {
		log.Fatalf("ListProducts failed: %v", err)
	}

	for {
		product, err := stream.Recv()
		if err == io.EOF {
			break
		}
		if err != nil {
			log.Fatalf("Error receiving: %v", err)
		}
		fmt.Printf("- %s: $%.2f\n", product.GetName(), product.GetPrice())
	}

	// Client streaming
	fmt.Println("\n=== Client Streaming ===")
	createStream, err := client.CreateProducts(ctx)
	if err != nil {
		log.Fatalf("CreateProducts failed: %v", err)
	}

	products := []struct {
		name     string
		price    float64
		category string
	}{
		{"Laptop", 999.99, "electronics"},
		{"Mouse", 29.99, "electronics"},
		{"Keyboard", 79.99, "electronics"},
	}

	for _, p := range products {
		if err := createStream.Send(&pb.CreateProductRequest{
			Name:     p.name,
			Price:    p.price,
			Category: p.category,
		}); err != nil {
			log.Fatalf("Failed to send: %v", err)
		}
	}

	createResp, err := createStream.CloseAndRecv()
	if err != nil {
		log.Fatalf("Failed to receive response: %v", err)
	}
	fmt.Printf("Created %d products\n", createResp.GetCreatedCount())
}
```

### gRPC vs REST Comparison

```
Performance Test: 1000 requests

REST (HTTP/1.1 + JSON):
├── Throughput: 1,000 req/sec
├── Latency (p50): 50ms
├── Latency (p99): 150ms
└── Payload Size: 500 bytes

gRPC (HTTP/2 + Protobuf):
├── Throughput: 5,000 req/sec (5x better)
├── Latency (p50): 10ms (5x better)
├── Latency (p99): 30ms (5x better)
└── Payload Size: 100 bytes (5x smaller)

gRPC is significantly faster for service-to-service calls!
```

## Message Brokers: Asynchronous Communication

### RabbitMQ: Feature-Rich Message Broker

RabbitMQ implements AMQP (Advanced Message Queuing Protocol).

**Key Concepts:**

```
Producer → Exchange → Queue → Consumer

┌──────────┐     ┌──────────┐     ┌───────┐     ┌──────────┐
│ Producer │────→│ Exchange │────→│ Queue │────→│ Consumer │
└──────────┘     └──────────┘     └───────┘     └──────────┘
```

**Exchange Types:**

```
1. Direct Exchange: Route by exact key match
┌──────────────────┐
│ Direct Exchange  │
└────────┬─────────┘
    key="error" │
         ├──────────→ Error Queue
    key="info"  │
         └──────────→ Info Queue

2. Topic Exchange: Route by pattern matching
┌──────────────────┐
│  Topic Exchange  │
└────────┬─────────┘
    "orders.*" │
         ├──────────→ All Orders Queue
    "orders.paid" │
         └──────────→ Paid Orders Queue

3. Fanout Exchange: Broadcast to all queues
┌──────────────────┐
│ Fanout Exchange  │
└────────┬─────────┘
         ├──────────→ Queue 1
         ├──────────→ Queue 2
         └──────────→ Queue 3

4. Headers Exchange: Route by message headers
```

**Implementation Example:**

```go
// producer.go
package main

import (
	"encoding/json"
	"log"

	"github.com/streadway/amqp"
)

type Order struct {
	OrderID string                   `json:"order_id"`
	UserID  string                   `json:"user_id"`
	Total   float64                  `json:"total"`
	Items   []map[string]interface{} `json:"items"`
}

func main() {
	// Connect
	conn, err := amqp.Dial("amqp://guest:guest@localhost:5672/")
	if err != nil {
		log.Fatalf("Failed to connect: %v", err)
	}
	defer conn.Close()

	ch, err := conn.Channel()
	if err != nil {
		log.Fatalf("Failed to open channel: %v", err)
	}
	defer ch.Close()

	// Declare exchange and queue
	err = ch.ExchangeDeclare(
		"orders", // name
		"topic",  // type
		true,     // durable
		false,    // auto-deleted
		false,    // internal
		false,    // no-wait
		nil,      // arguments
	)
	if err != nil {
		log.Fatalf("Failed to declare exchange: %v", err)
	}

	q, err := ch.QueueDeclare(
		"order_processing", // name
		true,               // durable
		false,              // delete when unused
		false,              // exclusive
		false,              // no-wait
		nil,                // arguments
	)
	if err != nil {
		log.Fatalf("Failed to declare queue: %v", err)
	}

	err = ch.QueueBind(
		q.Name,    // queue name
		"order.*", // routing key
		"orders",  // exchange
		false,
		nil,
	)
	if err != nil {
		log.Fatalf("Failed to bind queue: %v", err)
	}

	// Publish message
	order := Order{
		OrderID: "123",
		UserID:  "user456",
		Total:   99.99,
		Items: []map[string]interface{}{
			{"product_id": "P1", "quantity": 2},
		},
	}

	body, err := json.Marshal(order)
	if err != nil {
		log.Fatalf("Failed to marshal: %v", err)
	}

	err = ch.Publish(
		"orders",        // exchange
		"order.created", // routing key
		false,           // mandatory
		false,           // immediate
		amqp.Publishing{
			DeliveryMode:  amqp.Persistent, // persistent
			ContentType:   "application/json",
			CorrelationId: "req-123",
			Body:          body,
		},
	)
	if err != nil {
		log.Fatalf("Failed to publish: %v", err)
	}

	log.Println("Message published")
}
```

```go
// consumer.go
package main

import (
	"encoding/json"
	"log"

	"github.com/streadway/amqp"
)

type Order struct {
	OrderID string                   `json:"order_id"`
	UserID  string                   `json:"user_id"`
	Total   float64                  `json:"total"`
	Items   []map[string]interface{} `json:"items"`
}

func processOrder(order Order) error {
	log.Printf("Processing order: %s", order.OrderID)
	// Business logic here
	return nil
}

func main() {
	// Connect
	conn, err := amqp.Dial("amqp://guest:guest@localhost:5672/")
	if err != nil {
		log.Fatalf("Failed to connect: %v", err)
	}
	defer conn.Close()

	ch, err := conn.Channel()
	if err != nil {
		log.Fatalf("Failed to open channel: %v", err)
	}
	defer ch.Close()

	// Set prefetch count (process one at a time)
	err = ch.Qos(
		1,     // prefetch count
		0,     // prefetch size
		false, // global
	)
	if err != nil {
		log.Fatalf("Failed to set QoS: %v", err)
	}

	// Start consuming
	msgs, err := ch.Consume(
		"order_processing", // queue
		"",                 // consumer
		false,              // auto-ack (manual acknowledgment)
		false,              // exclusive
		false,              // no-local
		false,              // no-wait
		nil,                // args
	)
	if err != nil {
		log.Fatalf("Failed to register consumer: %v", err)
	}

	forever := make(chan bool)

	go func() {
		for d := range msgs {
			var order Order
			err := json.Unmarshal(d.Body, &order)
			if err != nil {
				log.Printf("Error unmarshaling: %v", err)
				d.Nack(false, true) // Reject and requeue
				continue
			}

			// Process message
			err = processOrder(order)
			if err != nil {
				log.Printf("Error processing: %v", err)
				d.Nack(false, true) // Reject and requeue
			} else {
				d.Ack(false) // Acknowledge message
			}
		}
	}()

	log.Println("Waiting for messages...")
	<-forever
}
```

### Apache Kafka: Distributed Event Streaming

Kafka is designed for high-throughput, distributed event streaming.

**Key Concepts:**

```
Topic: Stream of events
Partition: Ordered, immutable sequence of events
Offset: Position in partition
Consumer Group: Multiple consumers share workload

Topic: "orders" (3 partitions)
┌─────────────────────────────────────────────┐
│ Partition 0: [E1][E2][E3][E4][E5]          │
│              offset: 0   1   2   3   4      │
├─────────────────────────────────────────────┤
│ Partition 1: [E6][E7][E8][E9]              │
│              offset: 0   1   2   3          │
├─────────────────────────────────────────────┤
│ Partition 2: [E10][E11][E12]               │
│              offset: 0    1    2            │
└─────────────────────────────────────────────┘

Consumer Group: "order-processors"
├─ Consumer 1 → Partition 0
├─ Consumer 2 → Partition 1
└─ Consumer 3 → Partition 2
```

**Producer Example:**

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"time"

	"github.com/segmentio/kafka-go"
)

type OrderEvent struct {
	EventType string  `json:"event_type"`
	OrderID   string  `json:"order_id"`
	UserID    string  `json:"user_id"`
	Total     float64 `json:"total"`
	Timestamp string  `json:"timestamp"`
}

func main() {
	// Create producer
	writer := kafka.NewWriter(kafka.WriterConfig{
		Brokers:      []string{"localhost:9092"},
		Topic:        "orders",
		Balancer:     &kafka.Hash{},      // Key-based partitioning
		RequiredAcks: kafka.RequireAll,   // Wait for all replicas
		MaxAttempts:  3,                  // Retries
		BatchSize:    1,                  // For immediate delivery
		BatchTimeout: 10 * time.Millisecond,
	})
	defer writer.Close()

	// Create message
	orderEvent := OrderEvent{
		EventType: "OrderPlaced",
		OrderID:   "123",
		UserID:    "user456",
		Total:     99.99,
		Timestamp: "2025-01-01T10:00:00Z",
	}

	value, err := json.Marshal(orderEvent)
	if err != nil {
		log.Fatalf("Failed to marshal: %v", err)
	}

	// Send with key (determines partition - same user always goes to same partition)
	msg := kafka.Message{
		Key:   []byte("user456"),
		Value: value,
		Headers: []kafka.Header{
			{Key: "source", Value: []byte("order-service")},
		},
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// Write message
	err = writer.WriteMessages(ctx, msg)
	if err != nil {
		log.Fatalf("Failed to send: %v", err)
	}

	log.Println("Message sent successfully")
}
```

**Consumer Example:**

```go
package main

import (
	"context"
	"encoding/json"
	"log"

	"github.com/segmentio/kafka-go"
)

type OrderEvent struct {
	EventType string  `json:"event_type"`
	OrderID   string  `json:"order_id"`
	UserID    string  `json:"user_id"`
	Total     float64 `json:"total"`
	Timestamp string  `json:"timestamp"`
}

func processOrderEvent(event OrderEvent) error {
	log.Printf("Processing order event: %s", event.OrderID)
	// Business logic here
	return nil
}

func main() {
	// Create consumer
	reader := kafka.NewReader(kafka.ReaderConfig{
		Brokers:        []string{"localhost:9092"},
		Topic:          "orders",
		GroupID:        "order-processors", // Consumer group
		StartOffset:    kafka.FirstOffset,  // Start from beginning if no offset
		CommitInterval: 0,                  // Manual commit
	})
	defer reader.Close()

	log.Println("Consumer started...")

	// Process messages
	for {
		msg, err := reader.ReadMessage(context.Background())
		if err != nil {
			log.Printf("Error reading message: %v", err)
			continue
		}

		var event OrderEvent
		err = json.Unmarshal(msg.Value, &event)
		if err != nil {
			log.Printf("Error unmarshaling: %v", err)
			continue
		}

		log.Printf("Partition: %d, Offset: %d", msg.Partition, msg.Offset)
		log.Printf("Event: %s, Order: %s", event.EventType, event.OrderID)

		// Process event
		err = processOrderEvent(event)
		if err != nil {
			log.Printf("Error processing: %v", err)
			// Don't commit, will reprocess on restart
			continue
		}

		// Commit offset (mark as processed)
		err = reader.CommitMessages(context.Background(), msg)
		if err != nil {
			log.Printf("Error committing: %v", err)
		}
	}
}
```

**Kafka vs RabbitMQ:**

```
┌────────────────────┬──────────────────┬──────────────────┐
│ Feature            │ RabbitMQ         │ Kafka            │
├────────────────────┼──────────────────┼──────────────────┤
│ Type               │ Message Broker   │ Event Stream     │
│ Throughput         │ 20K msg/sec      │ 1M+ msg/sec      │
│ Message Retention  │ Until consumed   │ Configurable     │
│ Ordering           │ Per queue        │ Per partition    │
│ Replay             │ No               │ Yes              │
│ Complexity         │ Lower            │ Higher           │
│ Use Case           │ Task queues      │ Event streaming  │
│                    │ Work distribution│ Log aggregation  │
│                    │ RPC patterns     │ Real-time data   │
└────────────────────┴──────────────────┴──────────────────┘
```

## API Gateway: Unified Entry Point

An API Gateway is a single entry point for all client requests, routing to appropriate backend services.

### Why API Gateways?

**Without API Gateway:**

```
Mobile App ──┐
             ├──→ Auth Service :8001
             ├──→ Product Service :8002
Web App ─────┼──→ Order Service :8003
             ├──→ Payment Service :8004
Desktop ─────┘   └→ User Service :8005

Problems:
• Clients must know all service endpoints
• No centralized auth/rate limiting
• Cross-cutting concerns duplicated
• CORS issues with web clients
```

**With API Gateway:**

```
Mobile App ──┐
             │
Web App ─────┼──→ API Gateway :443
             │      (Single entry point)
Desktop ─────┘
                    ↓
       ┌────────────┼────────────┐
       ↓            ↓            ↓
Auth Service   Product Svc   Order Svc
```

### API Gateway Features

```
1. Routing
   Route requests to appropriate backend service

2. Authentication/Authorization
   Validate JWT tokens, API keys

3. Rate Limiting
   Prevent abuse (100 requests/minute per user)

4. Load Balancing
   Distribute traffic across instances

5. Caching
   Cache frequent requests

6. Request/Response Transformation
   Modify requests/responses

7. Protocol Translation
   HTTP → gRPC, REST → GraphQL

8. Monitoring/Logging
   Centralized logging and metrics

9. Circuit Breaking
   Prevent cascading failures

10. API Composition
    Combine multiple backend calls into one
```

### Implementing with Kong

**Kong Configuration:**

```yaml
# kong.yml
services:
  - name: product-service
    url: http://product-service:8001
    routes:
      - name: product-route
        paths:
          - /api/products
        methods:
          - GET
          - POST
    plugins:
      - name: rate-limiting
        config:
          minute: 100
      - name: cors
      - name: jwt

  - name: order-service
    url: http://order-service:8002
    routes:
      - name: order-route
        paths:
          - /api/orders
    plugins:
      - name: jwt
      - name: request-size-limiting
        config:
          allowed_payload_size: 10
```

### API Gateway Pattern: Backend for Frontend (BFF)

Different clients have different needs. Create specialized gateways:

```
┌─────────────┐         ┌─────────────┐
│  Mobile App │         │   Web App   │
└──────┬──────┘         └──────┬──────┘
       │                       │
       ↓                       ↓
┌──────────────┐       ┌──────────────┐
│  Mobile BFF  │       │   Web BFF    │
│ (Optimized   │       │ (Optimized   │
│  for mobile) │       │  for web)    │
└──────┬───────┘       └──────┬───────┘
       │                      │
       └──────────┬───────────┘
                  ↓
    ┌────────────────────────┐
    │  Backend Microservices │
    └────────────────────────┘

Mobile BFF:
• Lightweight payloads
• Optimized for slow networks
• Includes app-specific fields

Web BFF:
• Rich data
• Includes web-specific formatting
• Server-side rendering support
```

## Service Discovery

In dynamic environments (containers, cloud), services come and go. How do services find each other?

### The Problem

```
Hardcoded endpoints (doesn't work in cloud):
ORDER_SERVICE_URL="http://192.168.1.100:8001"

Problems:
• IPs change when containers restart
• Can't scale (only one instance)
• Manual configuration required
```

### Solution: Service Discovery

**Service Registry:**

```
┌──────────────────────────────────┐
│       Service Registry           │
│      (Consul/Eureka/etcd)        │
│                                  │
│  product-service:                │
│    ├─ 10.0.1.5:8001             │
│    ├─ 10.0.1.6:8001             │
│    └─ 10.0.1.7:8001             │
│                                  │
│  order-service:                  │
│    ├─ 10.0.2.3:8002             │
│    └─ 10.0.2.4:8002             │
└──────────────────────────────────┘
         ▲              │
         │ Register     │ Discover
         │              ↓
┌────────┴────┐   ┌─────────────┐
│  Services   │   │  Consumers  │
└─────────────┘   └─────────────┘
```

**Client-Side Discovery:**

```go
// Using Consul for service discovery
package main

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"

	capi "github.com/hashicorp/consul/api"
)

type ProductResponse struct {
	ID    string  `json:"id"`
	Name  string  `json:"name"`
	Price float64 `json:"price"`
}

func callProductService(productID string) (*ProductResponse, error) {
	// Connect to Consul
	config := capi.DefaultConfig()
	config.Address = "consul-server:8500"
	consulClient, err := capi.NewClient(config)
	if err != nil {
		return nil, err
	}
	
	// Discover product service instances
	services, _, err := consulClient.Health().Service("product-service", "", true, nil)
	if err != nil {
		return nil, err
	}
	
	if len(services) == 0 {
		return nil, fmt.Errorf("no healthy product-service instances")
	}
	
	// Pick an instance (simple - first one, could implement round-robin)
	service := services[0]
	host := service.Service.Address
	port := service.Service.Port
	
	// Make request
	url := fmt.Sprintf("http://%s:%d/products/%s", host, port, productID)
	resp, err := http.Get(url)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	
	body, err := io.ReadAll(resp.Body)
	if err != nil {
		return nil, err
	}
	
	var product ProductResponse
	if err := json.Unmarshal(body, &product); err != nil {
		return nil, err
	}
	
	return &product, nil
}
```

**Service Registration:**

```go
// product_service.go
package main

import (
	"fmt"
	"log"
	"os"
	"os/signal"
	"syscall"

	capi "github.com/hashicorp/consul/api"
)

func registerService() error {
	// Connect to Consul
	config := capi.DefaultConfig()
	config.Address = "consul-server:8500"
	consulClient, err := capi.NewClient(config)
	if err != nil {
		return err
	}
	
	// Register this service instance
	registration := &capi.AgentServiceRegistration{
		ID:      "product-service-1",
		Name:    "product-service",
		Address: "10.0.1.5",
		Port:    8001,
		Tags:    []string{"v1", "production"},
		Check: &capi.AgentServiceCheck{
			HTTP:     "http://10.0.1.5:8001/health",
			Interval: "10s",
			Timeout:  "5s",
		},
	}
	
	err = consulClient.Agent().ServiceRegister(registration)
	if err != nil {
		return err
	}
	
	fmt.Println("Registered with Consul")
	
	// Deregister on shutdown
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, os.Interrupt, syscall.SIGTERM)
	
	go func() {
		<-sigChan
		fmt.Println("Deregistering service...")
		consulClient.Agent().ServiceDeregister("product-service-1")
		os.Exit(0)
	}()
	
	return nil
}

func main() {
	// Register when service starts
	if err := registerService(); err != nil {
		log.Fatalf("Failed to register service: %v", err)
	}
	
	// Start your service here
	// ...
	
	// Keep running
	select {}
}
```

## Service Mesh: Advanced Communication Infrastructure

A **service mesh** provides infrastructure layer for service-to-service communication.

### What is a Service Mesh?

```
Without Service Mesh:
Each service implements:
├── Load balancing
├── Circuit breaking
├── Retries
├── Timeouts
├── TLS
├── Metrics
└── Tracing

Code scattered across services!


With Service Mesh (e.g., Istio, Linkerd):
┌──────────────────┐
│    Service A     │
│  (Business Logic)│
└────────┬─────────┘
         │
    ┌────▼─────┐  Sidecar Proxy handles:
    │  Proxy   │  ├── Load balancing
    │ (Envoy)  │  ├── Circuit breaking
    └────┬─────┘  ├── Retries
         │         ├── TLS
         │         ├── Metrics
         │         └── Tracing
         ↓
    Network
         ↓
    ┌────┴─────┐
    │  Proxy   │
    │ (Envoy)  │
    └────┬─────┘
         │
┌────────▼─────────┐
│    Service B     │
│  (Business Logic)│
└──────────────────┘

All communication goes through proxies (sidecars)
```

### Service Mesh Benefits

```
✓ No code changes: Communication logic in sidecar
✓ Consistent policies: Applied uniformly
✓ Observability: Automatic metrics, tracing
✓ Security: Mutual TLS (mTLS) by default
✓ Traffic management: A/B testing, canary deployments
✓ Resilience: Automatic retries, circuit breaking
```

### Example: Istio Configuration

```yaml
# Virtual Service (routing rules)
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: product-service
spec:
  hosts:
    - product-service
  http:
    - match:
        - headers:
            user-type:
              exact: premium
      route:
        - destination:
            host: product-service
            subset: v2
          weight: 100
    - route:
        - destination:
            host: product-service
            subset: v1
          weight: 90
        - destination:
            host: product-service
            subset: v2
          weight: 10
---
# Destination Rule (load balancing, circuit breaking)
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: product-service
spec:
  host: product-service
  trafficPolicy:
    loadBalancer:
      simple: ROUND_ROBIN
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        maxRequestsPerConnection: 5
    outlierDetection:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
```

## Summary and Key Takeaways

### Technology Matrix

```
┌────────────────┬─────────────┬──────────────┬─────────────┐
│ Need           │ Technology  │ When to Use  │ Pros/Cons   │
├────────────────┼─────────────┼──────────────┼─────────────┤
│ Sync API       │ HTTP REST   │ Public APIs  │ Simple,     │
│                │             │ CRUD ops     │ universal   │
├────────────────┼─────────────┼──────────────┼─────────────┤
│ High perf RPC  │ gRPC        │ Internal svc │ Fast, but   │
│                │             │ Heavy traffic│ complex     │
├────────────────┼─────────────┼──────────────┼─────────────┤
│ Async tasks    │ RabbitMQ    │ Work queues  │ Reliable,   │
│                │             │ Task distrib │ flexible    │
├────────────────┼─────────────┼──────────────┼─────────────┤
│ Event stream   │ Kafka       │ Event sourcing│ Scalable,  │
│                │             │ Log aggreg   │ replay      │
├────────────────┼─────────────┼──────────────┼─────────────┤
│ API entry      │ Kong/       │ Edge gateway │ Centralized │
│                │ AWS Gateway │              │ management  │
├────────────────┼─────────────┼──────────────┼─────────────┤
│ Service disc   │ Consul/     │ Dynamic env  │ Auto config │
│                │ Eureka      │ (Kubernetes) │             │
├────────────────┼─────────────┼──────────────┼─────────────┤
│ Service mesh   │ Istio/      │ Complex comm │ Powerful,   │
│                │ Linkerd     │ Observability│ heavy       │
└────────────────┴─────────────┴──────────────┴─────────────┘
```

### Best Practices

```
1. Start Simple
   ├── Begin with HTTP REST
   └── Add complexity only when needed

2. Use API Gateway
   ├── Single entry point
   └── Centralized cross-cutting concerns

3. Implement Service Discovery
   ├── Don't hardcode endpoints
   └── Handle dynamic environments

4. Consider gRPC for Internal Communication
   ├── Better performance
   └── Type safety

5. Use Message Queues for Async
   ├── Decouple services
   └── Reliable delivery

6. Implement Observability
   ├── Distributed tracing (Jaeger, Zipkin)
   ├── Centralized logging (ELK, Splunk)
   └── Metrics (Prometheus, Grafana)

7. Design for Failure
   ├── Timeouts
   ├── Retries
   ├── Circuit breakers
   └── Fallbacks

8. Version Your APIs
   ├── /api/v1/...
   └── Support multiple versions during migration

9. Use Service Mesh for Mature Systems
   ├── When you have many services
   └── Need advanced traffic management

10. Document Everything
    ├── OpenAPI/Swagger for REST
    ├── .proto files for gRPC
    └── Keep docs updated
```

### The Path Forward

```
Chapter 5: Implementing Communication ✓
    ↓
Chapter 6: Workflow
    → Sagas for distributed transactions
    → Business process modeling
    → Coordination patterns
```

## Practical Exercise

**Scenario**: Build a simple order processing system with two services:
1. Order Service
2. Payment Service

**Requirements**:
- Order Service receives orders via REST API
- Order Service calls Payment Service synchronously to charge
- If payment succeeds, publish "OrderConfirmed" event to message queue
- Email Service (bonus) consumes event and sends confirmation

**Your Tasks**:
1. Implement REST API in Order Service
2. Make HTTP call from Order Service to Payment Service
3. Set up RabbitMQ or Kafka
4. Publish event when order confirmed
5. (Bonus) Create Email Service consumer

**Starter Code Hints**:

```go
// order_service.go
package main

import (
	"encoding/json"
	"net/http"

	"github.com/gorilla/mux"
)

type OrderData struct {
	OrderID   string                   `json:"order_id"`
	UserID    string                   `json:"user_id"`
	Total     float64                  `json:"total"`
	Items     []map[string]interface{} `json:"items"`
}

type PaymentResult struct {
	Status    string `json:"status"`
	PaymentID string `json:"payment_id"`
}

func createOrder(w http.ResponseWriter, r *http.Request) {
	var orderData OrderData
	if err := json.NewDecoder(r.Body).Decode(&orderData); err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}
	
	// 1. Validate order
	// ...
	
	// 2. Call Payment Service (sync)
	paymentResult, err := callPaymentService(orderData)
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}
	
	// 3. If payment success, publish event (async)
	if paymentResult.Status == "success" {
		publishEvent("OrderConfirmed", orderData)
	}
	
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(orderData)
}

func callPaymentService(orderData OrderData) (*PaymentResult, error) {
	// Implement payment service call
	return &PaymentResult{Status: "success"}, nil
}

func publishEvent(eventType string, data OrderData) {
	// Implement event publishing to RabbitMQ/Kafka
}

func main() {
	r := mux.NewRouter()
	r.HandleFunc("/orders", createOrder).Methods("POST")
	http.ListenAndServe(":8000", r)
}
```

Try implementing this end-to-end!

---

**Congratulations!** You now have hands-on knowledge of implementing microservice communication. Next, we'll explore how to manage complex workflows that span multiple services.
