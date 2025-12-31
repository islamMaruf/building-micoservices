# Chapter 10: From Monitoring to Observability

## Introduction

In a monolithic application, debugging is relatively straightforward—you have one codebase, one server, and one log file. But with microservices, a single user request might flow through dozens of services across hundreds of instances. When something goes wrong, how do you figure out what happened?

Consider this scenario:
```
User reports: "Checkout is slow"

In a monolith:
→ Check the logs
→ Look at CPU/memory
→ Profile the application
→ Done

In microservices (20 services involved):
→ Which service is slow?
→ Which instance?
→ What was the request path?
→ Was it a dependency issue?
→ Network problem?
→ Database query?
→ Where do you even start?
```

This chapter explores:
- **Monitoring vs. Observability**: Understanding the difference
- **The Three Pillars**: Metrics, logs, and traces
- **Distributed Tracing**: Following requests across services
- **Correlation IDs**: Connecting the dots
- **Observability Tools**: Prometheus, Grafana, Jaeger, ELK stack
- **Best Practices**: Building observable systems

By the end, you'll understand how to build systems that reveal their internal state, making debugging and optimization possible even in complex distributed environments.

## Monitoring vs. Observability

### Traditional Monitoring

**Monitoring** answers known questions: "Is the service up?" "Is CPU above 80%?"

```
Traditional Monitoring:
┌──────────────────────────────────────┐
│  Known Metrics                       │
│  • CPU usage                         │
│  • Memory usage                      │
│  • Disk space                        │
│  • Request count                     │
│  • Error count                       │
│  • Response time (average)           │
└──────────────────────────────────────┘
        ↓
   Dashboard shows:
   ✓ CPU: 45%
   ✓ Memory: 2.3 GB
   ✓ Requests/sec: 150
   ✗ Error rate: 5%

Good for: "Is something wrong?"
Bad for: "Why is it wrong?"
```

**Problem with Monitoring Alone:**

```
Alert: "User Service error rate at 5%"

Questions monitoring can't answer:
• Which users are affected?
• What specific requests are failing?
• Is it all endpoints or just one?
• Is it a recent deployment?
• Is it related to a specific dependency?
• What's the root cause?

Monitoring tells you WHAT is wrong
Observability tells you WHY it's wrong
```

### Observability

**Observability** is the ability to understand the internal state of a system by examining its outputs. It enables you to ask new questions without having to predict them in advance.

```
Observability:
┌──────────────────────────────────────┐
│  Rich Context                        │
│  • Detailed traces                   │
│  • Structured logs                   │
│  • High-cardinality metrics          │
│  • Request context                   │
│  • User information                  │
│  • Service dependencies              │
└──────────────────────────────────────┘
        ↓
   Can answer:
   • Which specific users affected?
   • What was the exact request?
   • What path did it take?
   • Where did it slow down?
   • What was different about failing requests?
   • Root cause analysis

Good for: Understanding unknown unknowns
```

**Example Comparison:**

```
Scenario: Checkout is slow for some users

Traditional Monitoring:
Dashboard shows:
  - Average response time: 500ms (normal)
  - Error rate: 0% (good)
  - CPU/Memory: Normal

Result: "Everything looks fine" 🤷
(But users ARE experiencing slowness!)


Observable System:
Query: "Show me requests > 2 seconds for checkout"
Results:
  - 50 slow requests found
  - All from users with 100+ items in cart
  - All hit database query timeout
  - Specific query identified: 
    "SELECT * FROM cart_items WHERE user_id = ? AND status = 'active'"
  - No index on status column!

Result: Root cause identified! 🎯
Add index → Problem solved
```

### The Shift to Observability

```
Monitoring Era (2000s):
• Predefined metrics
• Known failure modes
• Static dashboards
• "Is it up?"

Observability Era (2020s):
• Ad-hoc queries
• Unknown failure modes
• Dynamic exploration
• "Why did it fail?"

Microservices demand observability:
• Too many services to predict all failure modes
• Dynamic system (auto-scaling, deployments)
• Complex interactions
• Need to investigate in real-time
```

## The Three Pillars of Observability

```
┌────────────────────────────────────────────────┐
│         Observability Foundation               │
├────────────────────────────────────────────────┤
│                                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ METRICS  │  │   LOGS   │  │  TRACES  │    │
│  │          │  │          │  │          │    │
│  │"What?"   │  │"Details" │  │"Where?"  │    │
│  └──────────┘  └──────────┘  └──────────┘    │
│       ↓             ↓              ↓          │
│   Numbers      Text Events    Request Flow   │
│  Over Time     with Context    Across Svcs   │
│                                                │
└────────────────────────────────────────────────┘

All three work together for complete observability
```

### Pillar 1: Metrics

**Metrics** are numerical measurements over time.

```
Types of Metrics:

1. Counters (always increasing)
   • Total requests: 15,482,392
   • Total errors: 1,234
   • Increases monotonically

2. Gauges (current value)
   • Active connections: 42
   • Memory usage: 2.3 GB
   • CPU usage: 65%
   • Can go up or down

3. Histograms (distribution)
   • Request duration percentiles
   • p50: 50ms
   • p95: 200ms
   • p99: 500ms

4. Summaries
   • Pre-calculated percentiles
   • Less flexible but lower overhead
```

**Example: Instrumenting with Prometheus (Go)**

```go
// user_service/metrics.go
package main

import (
	"encoding/json"
	"net/http"
	"strconv"
	"time"

	"github.com/gorilla/mux"
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
	// Define metrics
	requestCount = prometheus.NewCounterVec(
		prometheus.CounterOpts{
			Name: "http_requests_total",
			Help: "Total HTTP requests",
		},
		[]string{"method", "endpoint", "status"},
	)

	requestDuration = prometheus.NewHistogramVec(
		prometheus.HistogramOpts{
			Name:    "http_request_duration_seconds",
			Help:    "HTTP request duration in seconds",
			Buckets: prometheus.DefBuckets,
		},
		[]string{"method", "endpoint"},
	)

	activeUsers = prometheus.NewGauge(
		prometheus.GaugeOpts{
			Name: "active_users",
			Help: "Number of currently active users",
		},
	)

	databaseConnections = prometheus.NewGauge(
		prometheus.GaugeOpts{
			Name: "database_connections_active",
			Help: "Number of active database connections",
		},
	)
)

func init() {
	// Register metrics
	prometheus.MustRegister(requestCount)
	prometheus.MustRegister(requestDuration)
	prometheus.MustRegister(activeUsers)
	prometheus.MustRegister(databaseConnections)
}

// Middleware to record metrics
func metricsMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()

		// Wrap ResponseWriter to capture status code
		wrapped := &responseWriter{ResponseWriter: w, statusCode: http.StatusOK}

		// Call next handler
		next.ServeHTTP(wrapped, r)

		// Record metrics
		duration := time.Since(start).Seconds()
		endpoint := mux.CurrentRoute(r).GetName()
		if endpoint == "" {
			endpoint = "unknown"
		}

		requestCount.WithLabelValues(
			r.Method,
			endpoint,
			strconv.Itoa(wrapped.statusCode),
		).Inc()

		requestDuration.WithLabelValues(
			r.Method,
			endpoint,
		).Observe(duration)
	})
}

type responseWriter struct {
	http.ResponseWriter
	statusCode int
}

func (rw *responseWriter) WriteHeader(code int) {
	rw.statusCode = code
	rw.ResponseWriter.WriteHeader(code)
}

type User struct {
	ID       string `json:"id"`
	Name     string `json:"name"`
	IsActive bool   `json:"is_active"`
}

func listUsers(w http.ResponseWriter, r *http.Request) {
	users := getUsersFromDB()

	// Update gauge
	activeCount := 0
	for _, u := range users {
		if u.IsActive {
			activeCount++
		}
	}
	activeUsers.Set(float64(activeCount))

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(users)
}

func createUser(w http.ResponseWriter, r *http.Request) {
	var user User
	if err := json.NewDecoder(r.Body).Decode(&user); err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	createdUser := createUserInDB(user)
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(createdUser)
}

func main() {
	router := mux.NewRouter()

	// Apply metrics middleware
	router.Use(metricsMiddleware)

	// Register routes
	router.HandleFunc("/users", listUsers).Methods("GET").Name("list_users")
	router.HandleFunc("/users", createUser).Methods("POST").Name("create_user")

	// Expose metrics endpoint
	router.Handle("/metrics", promhttp.Handler())

	// Start server
	http.ListenAndServe(":8000", router)
}
```

**Prometheus Configuration:**

```yaml
# prometheus.yml
global:
  scrape_interval: 15s  # Scrape every 15 seconds

scrape_configs:
  - job_name: 'user-service'
    static_configs:
      - targets: ['user-service:8001']
    
  - job_name: 'product-service'
    static_configs:
      - targets: ['product-service:8001']
    
  - job_name: 'order-service'
    static_configs:
      - targets: ['order-service:8001']

# Prometheus discovers services and scrapes /metrics
```

**Querying Metrics (PromQL):**

```promql
# Request rate (requests per second)
rate(http_requests_total[5m])

# Error rate
rate(http_requests_total{status=~"5.."}[5m])
/ 
rate(http_requests_total[5m])

# 95th percentile latency
histogram_quantile(0.95, 
  rate(http_request_duration_seconds_bucket[5m])
)

# Requests by endpoint
sum by (endpoint) (
  rate(http_requests_total[5m])
)
```

**Grafana Dashboard:**

```
┌───────────────────────────────────────────────┐
│  User Service - Overview                      │
├───────────────────────────────────────────────┤
│                                               │
│  Requests/sec: 150    Errors: 0.5%           │
│  ──────────────────   ─────────────           │
│   /\ 150              5                       │
│  /  \                /\                       │
│ /    \──────────    /  \                      │
│                                               │
│  Latency (ms)                                 │
│  ─────────────                                │
│  p50: 50ms   p95: 200ms   p99: 500ms         │
│                                               │
│  Top Endpoints by Traffic                     │
│  ────────────────────────                     │
│  GET  /users        45 req/s                  │
│  POST /users        10 req/s                  │
│  GET  /users/:id    95 req/s                  │
│                                               │
└───────────────────────────────────────────────┘
```

### Pillar 2: Logs

**Logs** are timestamped text records of events.

**Structured Logging:**

```go
// Bad: Unstructured logs (hard to parse)
fmt.Println("User alice@example.com logged in from 192.168.1.1")

// Good: Structured logs (easy to query)
import (
	"go.uber.org/zap"
)

logger, _ := zap.NewProduction()
defer logger.Sync()

logger.Info("user_login",
	zap.String("user_email", "alice@example.com"),
	zap.String("ip_address", "192.168.1.1"),
	zap.Int("user_id", 123),
	zap.String("timestamp", "2026-01-01T10:30:00Z"),
)

// Output (JSON):
// {
//   "level": "info",
//   "ts": 1704106200.123,
//   "msg": "user_login",
//   "user_email": "alice@example.com",
//   "ip_address": "192.168.1.1",
//   "user_id": 123,
//   "timestamp": "2026-01-01T10:30:00Z"
// }
```

**Log Levels:**

```go
import (
	"go.uber.org/zap"
)

logger, _ := zap.NewProduction()
defer logger.Sync()

// DEBUG: Detailed diagnostic info
logger.Debug("Database query",
	zap.String("query", "SELECT * FROM users WHERE id = ?"),
	zap.Int("user_id", 123),
)

// INFO: General informational messages
logger.Info("User registered",
	zap.Int("user_id", 123),
	zap.String("email", "alice@example.com"),
)

// WARNING: Something unexpected but not an error
logger.Warn("API rate limit approaching",
	zap.Int("requests_remaining", 10),
)

// ERROR: An error occurred but application continues
logger.Error("Failed to send email",
	zap.Int("user_id", 123),
	zap.Error(err),
)

// CRITICAL/FATAL: Serious error, application may not continue
logger.Fatal("Database connection lost",
	zap.Int("attempts", 5),
)
```

**Context-Rich Logging:**

```go
// user_service/main.go
package main

import (
	"context"
	"encoding/json"
	"net/http"
	"time"

	"github.com/google/uuid"
	"github.com/gorilla/mux"
	"go.uber.org/zap"
)

type contextKey string

const (
	requestIDKey contextKey = "request_id"
	userIDKey    contextKey = "user_id"
	loggerKey    contextKey = "logger"
	startTimeKey contextKey = "start_time"
)

var baseLogger *zap.Logger

func init() {
	baseLogger, _ = zap.NewProduction()
}

func addRequestContext(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Add context to all logs for this request
		requestID := r.Header.Get("X-Request-ID")
		if requestID == "" {
			requestID = uuid.New().String()
		}
		userID := getUserIDFromToken(r.Header.Get("Authorization"))

		// Create logger with context
		logger := baseLogger.With(
			zap.String("request_id", requestID),
			zap.String("user_id", userID),
			zap.String("method", r.Method),
			zap.String("path", r.URL.Path),
			zap.String("ip", r.RemoteAddr),
		)

		logger.Info("request_started")

		// Add to context
		ctx := context.WithValue(r.Context(), requestIDKey, requestID)
		ctx = context.WithValue(ctx, userIDKey, userID)
		ctx = context.WithValue(ctx, loggerKey, logger)
		ctx = context.WithValue(ctx, startTimeKey, time.Now())

		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

func getUser(w http.ResponseWriter, r *http.Request) {
	logger := r.Context().Value(loggerKey).(*zap.Logger)
	vars := mux.Vars(r)
	userID := vars["user_id"]

	logger.Info("fetching_user", zap.String("target_user_id", userID))

	user, err := fetchUserFromDB(userID)
	if err != nil {
		logger.Error("database_error",
			zap.Error(err),
			zap.String("target_user_id", userID),
		)
		http.Error(w, "Database error", http.StatusInternalServerError)
		return
	}

	if user == nil {
		logger.Warn("user_not_found", zap.String("target_user_id", userID))
		http.Error(w, "User not found", http.StatusNotFound)
		return
	}

	logger.Info("user_fetched", zap.String("target_user_id", userID))
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(user)
}

func logResponse(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		logger := r.Context().Value(loggerKey).(*zap.Logger)
		startTime := r.Context().Value(startTimeKey).(time.Time)

		wrapped := &statusWriter{ResponseWriter: w, status: http.StatusOK}
		next.ServeHTTP(wrapped, r)

		duration := time.Since(startTime).Milliseconds()
		logger.Info("request_completed",
			zap.Int("status", wrapped.status),
			zap.Int64("duration_ms", duration),
		)
	})
}

type statusWriter struct {
	http.ResponseWriter
	status int
}

func (w *statusWriter) WriteHeader(status int) {
	w.status = status
	w.ResponseWriter.WriteHeader(status)
}

func main() {
	defer baseLogger.Sync()

	router := mux.NewRouter()
	router.Use(addRequestContext)
	router.Use(logResponse)

	router.HandleFunc("/users/{user_id}", getUser).Methods("GET")

	http.ListenAndServe(":8000", router)
}

// Example log output (JSON):
// {
//   "level": "info",
//   "ts": 1704106200.123,
//   "msg": "user_fetched",
//   "request_id": "abc123",
//   "user_id": "456",
//   "target_user_id": "789",
//   "method": "GET",
//   "path": "/users/789",
//   "ip": "192.168.1.1"
// }
```

**Centralized Logging (ELK Stack):**

```
┌──────────────┐
│ User Service │──┐
└──────────────┘  │
                  │
┌──────────────┐  │
│Product Svc   │──┤
└──────────────┘  │   Logs
                  │   (JSON)
┌──────────────┐  │      │
│ Order Svc    │──┤      ↓
└──────────────┘  │  ┌──────────┐
                  └─→│Logstash  │ (Parse & Transform)
                     └────┬─────┘
                          │
                          ↓
                     ┌──────────┐
                     │Elasticsearch│ (Store & Index)
                     └────┬─────┘
                          │
                          ↓
                     ┌──────────┐
                     │ Kibana   │ (Visualize & Search)
                     └──────────┘

Query: "Show all errors for request_id=abc123"
```

**Elasticsearch Query:**

```json
GET /logs-*/_search
{
  "query": {
    "bool": {
      "must": [
        { "term": { "request_id": "abc123" } },
        { "term": { "level": "error" } }
      ]
    }
  },
  "sort": [
    { "timestamp": "asc" }
  ]
}
```

### Pillar 3: Distributed Traces

**Traces** show the path of a request through multiple services.

```
Single Request Across Multiple Services:

User → API Gateway → User Service → Database
                   → Order Service → Payment Service
                                   → Email Service

How do we track this entire flow?
→ Distributed Tracing!
```

**Trace Structure:**

```
Trace (unique ID for entire request)
│
├─ Span 1: API Gateway
│  ├─ Duration: 300ms
│  └─ Spans: 2, 3, 4
│
├─ Span 2: User Service
│  ├─ Duration: 50ms
│  └─ Parent: Span 1
│
├─ Span 3: Order Service
│  ├─ Duration: 200ms
│  ├─ Parent: Span 1
│  └─ Spans: 4, 5
│
├─ Span 4: Payment Service
│  ├─ Duration: 150ms
│  └─ Parent: Span 3
│
└─ Span 5: Email Service
   ├─ Duration: 100ms
   └─ Parent: Span 3

Timeline:
0ms       50ms      150ms     300ms
│─────────│─────────│─────────│
API Gateway────────────────────┘
  User Svc──┘
  Order Service──────────────┘
    Payment─────────┘
    Email──────┘
```

**OpenTelemetry Implementation:**

```go
// Install: go get go.opentelemetry.io/otel go.opentelemetry.io/otel/exporters/jaeger

package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/jaeger"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.17.0"
	"go.opentelemetry.io/otel/trace"
)

var tracer trace.Tracer

func initTracer() (*sdktrace.TracerProvider, error) {
	// Create Jaeger exporter
	exp, err := jaeger.New(jaeger.WithCollectorEndpoint(
		jaeger.WithEndpoint("http://jaeger:14268/api/traces"),
	))
	if err != nil {
		return nil, err
	}

	tp := sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(exp),
		sdktrace.WithResource(resource.NewWithAttributes(
			semconv.SchemaURL,
			semconv.ServiceName("order-service"),
		)),
	)

	otel.SetTracerProvider(tp)
	tracer = tp.Tracer("order-service")

	return tp, nil
}

type Order struct {
	UserID    int    `json:"user_id"`
	ProductID int    `json:"product_id"`
	PaymentID string `json:"payment_id,omitempty"`
	ID        string `json:"id,omitempty"`
}

func createOrder(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	var order Order
	if err := json.NewDecoder(r.Body).Decode(&order); err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	// Manual span for validation
	ctx, validateSpan := tracer.Start(ctx, "validate_order")
	validateSpan.SetAttributes(
		attribute.Int("user_id", order.UserID),
		attribute.Int("product_id", order.ProductID),
	)

	if !validateOrder(order.UserID, order.ProductID) {
		validateSpan.SetAttributes(attribute.String("validation_result", "failed"))
		validateSpan.End()
		http.Error(w, "Invalid order", http.StatusBadRequest)
		return
	}
	validateSpan.SetAttributes(attribute.String("validation_result", "success"))
	validateSpan.End()

	// Fetch user
	ctx, userSpan := tracer.Start(ctx, "fetch_user")
	user, err := fetchUser(ctx, order.UserID)
	userSpan.End()
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	// Fetch product
	ctx, productSpan := tracer.Start(ctx, "fetch_product")
	product, err := fetchProduct(ctx, order.ProductID)
	productSpan.End()
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	// Charge payment
	ctx, paymentSpan := tracer.Start(ctx, "charge_payment")
	payment, err := chargePayment(ctx, order.UserID, product.Price)
	paymentSpan.End()
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}
	order.PaymentID = payment.ID

	// Save order
	ctx, saveSpan := tracer.Start(ctx, "save_order")
	savedOrder, err := saveOrderToDB(ctx, &order)
	saveSpan.End()
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	// Send confirmation
	ctx, emailSpan := tracer.Start(ctx, "send_confirmation")
	sendConfirmation(ctx, user.Email, savedOrder.ID)
	emailSpan.End()

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(savedOrder)
}

func main() {
	tp, err := initTracer()
	if err != nil {
		panic(err)
	}
	defer func() {
		if err := tp.Shutdown(context.Background()); err != nil {
			fmt.Printf("Error shutting down tracer provider: %v\n", err)
		}
	}()

	http.HandleFunc("/orders", createOrder)
	http.ListenAndServe(":8000", nil)
}
```

**Trace Visualization (Jaeger):**

```
Trace Timeline:
┌────────────────────────────────────────────────────────┐
│ Trace ID: abc123-def456-ghi789                        │
│ Duration: 450ms                                        │
├────────────────────────────────────────────────────────┤
│                                                        │
│ POST /orders                          [450ms] ████████│
│  ├─ validate_order                    [ 10ms] █       │
│  ├─ fetch_user                        [ 50ms] ███     │
│  ├─ fetch_product                     [ 40ms] ██      │
│  ├─ charge_payment                    [200ms] ████████│
│  ├─ save_order                        [ 30ms] ██      │
│  └─ send_confirmation                 [120ms] █████   │
│                                                        │
│ Slowest Span: charge_payment (200ms)                  │
│ Service Graph: Order→User, Order→Product,             │
│                Order→Payment, Order→Email              │
└────────────────────────────────────────────────────────┘

Click on span to see:
• Start/end time
• Attributes (user_id, product_id, etc.)
• Tags
• Logs
• Related spans
```

## Correlation IDs

**Correlation IDs** (or Request IDs) tie together all logs, metrics, and traces for a single request.

```
Request Flow with Correlation ID:

Client sends: X-Request-ID: abc123

┌─────────────┐ X-Request-ID: abc123  ┌──────────────┐
│   Client    │ ──────────────────→  │ API Gateway  │
└─────────────┘                       └──────┬───────┘
                                             │
                                             ↓
                                      X-Request-ID: abc123
                                      ┌──────────────┐
                                      │ User Service │
                                      └──────┬───────┘
                                             │
                                             ↓
                                      X-Request-ID: abc123
                                      ┌──────────────┐
                                      │Order Service │
                                      └──────────────┘

All services log with request_id=abc123
All metrics tagged with request_id=abc123
All traces have trace_id=abc123

Can query across all pillars:
"Show me everything for request abc123"
```

**Implementation:**

```go
// middleware.go
package main

import (
	"context"
	"net/http"

	"github.com/google/uuid"
)

type contextKey string

const requestIDKey contextKey = "request_id"

func setRequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Use existing ID from client, or generate new one
		requestID := r.Header.Get("X-Request-ID")
		if requestID == "" {
			requestID = uuid.New().String()
		}

		// Add to context
		ctx := context.WithValue(r.Context(), requestIDKey, requestID)

		// Add to response headers (for client debugging)
		w.Header().Set("X-Request-ID", requestID)

		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

func callDownstreamService(ctx context.Context, url string, method string) (*http.Response, error) {
	// Propagate request ID to downstream services
	req, err := http.NewRequestWithContext(ctx, method, url, nil)
	if err != nil {
		return nil, err
	}

	requestID, ok := ctx.Value(requestIDKey).(string)
	if ok {
		req.Header.Set("X-Request-ID", requestID)
	}

	client := &http.Client{}
	return client.Do(req)
}

// Usage in application
func getUser(w http.ResponseWriter, r *http.Request) {
	requestID := r.Context().Value(requestIDKey).(string)
	userID := mux.Vars(r)["user_id"]

	logger.Info("fetching_user",
		zap.String("request_id", requestID),
		zap.String("user_id", userID),
	)

	// Call downstream service
	url := fmt.Sprintf("http://profile-service/profiles/%s", userID)
	resp, err := callDownstreamService(r.Context(), url, "GET")
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}
	defer resp.Body.Close()

	// Return response
	w.Header().Set("Content-Type", "application/json")
	io.Copy(w, resp.Body)
}
```

## Real-World Observability Architecture

```
┌─────────────────────────────────────────────────────┐
│              Microservices                          │
│  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐               │
│  │Svc A│  │Svc B│  │Svc C│  │Svc D│               │
│  └──┬──┘  └──┬──┘  └──┬──┘  └──┬──┘               │
└─────┼───────┼───────┼───────┼─────────────────────┘
      │       │       │       │
      │       │       │       │
  ┌───▼───────▼───────▼───────▼───┐
  │   Observability Backend        │
  ├────────────────────────────────┤
  │                                │
  │  Metrics → Prometheus          │
  │           ↓                    │
  │          Grafana (Dashboards)  │
  │                                │
  │  Logs   → Loki/Elasticsearch   │
  │           ↓                    │
  │          Kibana (Search)       │
  │                                │
  │  Traces → Jaeger/Tempo         │
  │           ↓                    │
  │          Jaeger UI (Viz)       │
  │                                │
  └────────────────────────────────┘
```

**Example: Netflix Observability Stack**

```
Netflix uses:
• Metrics: Atlas (custom)
• Logs: Elasticsearch + Kibana
• Traces: Zipkin (distributed tracing)
• APM: Custom tools

Scale:
• Billions of metrics per day
• Trillions of log events per day
• Millions of traces per day
• 700+ microservices
```

## Alerting

Turn observability data into actionable alerts.

**Alert Definition:**

```yaml
# prometheus/alerts.yml
groups:
  - name: user-service-alerts
    interval: 30s
    rules:
      # High error rate
      - alert: HighErrorRate
        expr: |
          rate(http_requests_total{status=~"5..", service="user-service"}[5m])
          / 
          rate(http_requests_total{service="user-service"}[5m])
          > 0.05
        for: 2m
        labels:
          severity: critical
          service: user-service
        annotations:
          summary: "High error rate on user-service"
          description: "Error rate is {{ $value | humanizePercentage }} (threshold: 5%)"
      
      # High latency
      - alert: HighLatency
        expr: |
          histogram_quantile(0.95,
            rate(http_request_duration_seconds_bucket{service="user-service"}[5m])
          ) > 1
        for: 5m
        labels:
          severity: warning
          service: user-service
        annotations:
          summary: "High latency on user-service"
          description: "P95 latency is {{ $value }}s (threshold: 1s)"
      
      # Service down
      - alert: ServiceDown
        expr: up{service="user-service"} == 0
        for: 1m
        labels:
          severity: critical
          service: user-service
        annotations:
          summary: "User service is down"
          description: "User service has been down for more than 1 minute"
      
      # Low throughput (unexpected)
      - alert: LowThroughput
        expr: |
          rate(http_requests_total{service="user-service"}[5m]) < 10
        for: 10m
        labels:
          severity: warning
          service: user-service
        annotations:
          summary: "Unusually low traffic on user-service"
          description: "Request rate is {{ $value }} req/s (expected: >10)"
```

**Alert Routing (Alertmanager):**

```yaml
# alertmanager.yml
global:
  slack_api_url: 'https://hooks.slack.com/services/XXX'

route:
  receiver: 'default'
  group_by: ['alertname', 'service']
  group_wait: 10s
  group_interval: 5m
  repeat_interval: 4h
  
  routes:
    # Critical alerts → PagerDuty + Slack
    - match:
        severity: critical
      receiver: pagerduty-critical
      continue: true
    
    - match:
        severity: critical
      receiver: slack-critical
    
    # Warning alerts → Slack only
    - match:
        severity: warning
      receiver: slack-warnings

receivers:
  - name: 'default'
    slack_configs:
      - channel: '#alerts'
        title: 'Alert: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
  
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - service_key: '<pagerduty_key>'
  
  - name: 'slack-critical'
    slack_configs:
      - channel: '#incidents'
        title: '🚨 CRITICAL: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
        color: 'danger'
  
  - name: 'slack-warnings'
    slack_configs:
      - channel: '#alerts'
        title: '⚠️  WARNING: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
        color: 'warning'
```

## SLOs, SLIs, and SLAs

**Service Level Objectives** guide observability and alerting strategy.

### Definitions

```
SLI (Service Level Indicator):
• Measurement of service behavior
• Examples: Latency, availability, error rate

SLO (Service Level Objective):
• Target for SLI
• Internal goal
• Example: "99.9% of requests complete in < 200ms"

SLA (Service Level Agreement):
• Contract with consequences
• External commitment
• Example: "99.95% uptime or customer gets refund"

Relationship:
SLI < SLO < SLA
(Measurement < Internal goal < External contract)
```

**Example SLOs:**

```yaml
# user-service SLOs
slos:
  availability:
    sli: "Percentage of successful requests"
    target: "99.9%"
    window: "30 days"
    calculation: |
      (successful_requests / total_requests) * 100
  
  latency:
    sli: "95th percentile latency"
    target: "200ms"
    window: "30 days"
    calculation: |
      histogram_quantile(0.95, http_request_duration_seconds)
  
  error_rate:
    sli: "Percentage of failed requests"
    target: "< 0.1%"
    window: "30 days"
    calculation: |
      (failed_requests / total_requests) * 100
```

**Error Budget:**

```
SLO: 99.9% availability
Error Budget: 0.1% (downtime allowed)

30 days = 43,200 minutes
Error budget = 43,200 * 0.001 = 43.2 minutes

Current status:
Used:      15 minutes (35% of budget)
Remaining: 28.2 minutes (65% of budget)

Actions:
✓ Remaining > 50%: Deploy freely, innovate
⚠️  Remaining < 50%: Be cautious with changes
❌ Remaining < 10%: Freeze deployments, focus on stability
```

## Practical Debugging Scenario

**Problem**: "Checkout is slow for some users"

### Step 1: Check Metrics

```promql
# Query: Are we seeing high latency overall?
histogram_quantile(0.95, 
  rate(http_request_duration_seconds_bucket{
    service="order-service",
    endpoint="/checkout"
  }[5m])
)

Result: p95 = 500ms (normal), p99 = 5000ms (high!)

Insight: Not all requests are slow, only tail latency
```

### Step 2: Check Logs

```
# Query Elasticsearch
GET /logs-*/_search
{
  "query": {
    "bool": {
      "must": [
        { "term": { "service": "order-service" } },
        { "term": { "endpoint": "/checkout" } },
        { "range": { "duration_ms": { "gte": 2000 } } }
      ]
    }
  },
  "size": 100,
  "sort": [{ "timestamp": "desc" }]
}

Result: 50 slow requests found
Common pattern: All have large cart size (100+ items)

Insight: Slowness correlated with cart size
```

### Step 3: Distributed Trace

```
# Find slow trace in Jaeger
Query: service="order-service" AND duration > 2s

Trace timeline:
POST /checkout                     [5200ms] ██████████
 ├─ validate_cart                  [ 100ms] █
 ├─ calculate_total                [4500ms] █████████  ← Bottleneck!
 │  └─ fetch_product_prices        [4400ms] ████████
 ├─ charge_payment                 [ 200ms] █
 └─ create_order                   [ 100ms] █

Insight: fetch_product_prices is slow for large carts
```

### Step 4: Root Cause

```go
// Slow code (N+1 query problem)
func calculateTotal(db *sql.DB, cartItems []CartItem) (float64, error) {
    total := 0.0
    for _, item := range cartItems {  // 100 items
        // Separate database query for each product!
        var price float64
        err := db.QueryRow("SELECT price FROM products WHERE id = ?", item.ProductID).Scan(&price)
        if err != nil {
            return 0, err
        }
        total += price * float64(item.Quantity)
    }
    return total, nil
}

// 100 items = 100 database queries = 4.5 seconds!
```

### Step 5: Fix

```go
// Fixed code (batch query)
func calculateTotal(db *sql.DB, cartItems []CartItem) (float64, error) {
    // Fetch all products in one query
    productIDs := make([]interface{}, len(cartItems))
    for i, item := range cartItems {
        productIDs[i] = item.ProductID
    }
    
    placeholders := strings.Repeat("?,", len(productIDs))
    placeholders = placeholders[:len(placeholders)-1] // Remove last comma
    
    query := fmt.Sprintf("SELECT id, price FROM products WHERE id IN (%s)", placeholders)
    rows, err := db.Query(query, productIDs...)
    if err != nil {
        return 0, err
    }
    defer rows.Close()
    
    // Create lookup map
    priceMap := make(map[int]float64)
    for rows.Next() {
        var id int
        var price float64
        if err := rows.Scan(&id, &price); err != nil {
            return 0, err
        }
        priceMap[id] = price
    }
    
    // Calculate total
    total := 0.0
    for _, item := range cartItems {
        total += priceMap[item.ProductID] * float64(item.Quantity)
    }
    return total, nil
}

// 100 items = 1 database query = 50ms!
```

### Step 6: Verify

```
Deploy fix → Monitor metrics

Before:
p99 latency: 5000ms

After:
p99 latency: 200ms

✓ Problem solved!
```

## Best Practices

### 1. Instrument Everything

```go
// Instrument at multiple levels

// Application level
func listUsers(w http.ResponseWriter, r *http.Request) {
    // Automatic tracing via middleware
    // Metric via middleware
    
    logger.Info("listing_users")  // Log
    json.NewEncoder(w).Encode(users)
}

// Business level
func processPayment(ctx context.Context, userID int, amount float64) (*PaymentResult, error) {
    ctx, span := tracer.Start(ctx, "process_payment")
    defer span.End()
    
    paymentAttempts.Inc()  // Counter
    logger.Info("payment_processing",
        zap.Int("user_id", userID),
        zap.Float64("amount", amount))
    
    result, err := chargeCreditCard(ctx, userID, amount)
    if err != nil {
        paymentFailures.Inc()
        logger.Error("payment_failed", zap.Error(err))
        return nil, err
    }
    
    if result.Success {
        paymentSuccess.Inc()
        logger.Info("payment_success", zap.String("payment_id", result.ID))
    } else {
        paymentFailures.Inc()
        logger.Error("payment_failed", zap.String("error", result.Error))
    }
    
    return result, nil
}
```

### 2. Use Structured Logging

```go
// Always use structured logging
logger.Info("user_action",
    zap.String("action", "login"),
    zap.Int("user_id", 123),
    zap.String("ip", "192.168.1.1"),
    zap.Bool("success", true),
    zap.Int("duration_ms", 150),
)

// NOT this:
fmt.Printf("User %d logged in from %s in %dms", userID, ip, duration)
```

### 3. Define SLOs

```
For each service, define:
1. Availability SLO (e.g., 99.9%)
2. Latency SLO (e.g., p95 < 200ms)
3. Error rate SLO (e.g., < 0.1%)

Alert on SLO violations, not arbitrary thresholds
```

### 4. Propagate Context

```go
// Always propagate request ID and trace context
func callDownstream(ctx context.Context, url string) (*http.Response, error) {
    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        return nil, err
    }
    
    // Add request ID
    requestID := ctx.Value(requestIDKey).(string)
    req.Header.Set("X-Request-ID", requestID)
    
    // Add trace context (automatic with OpenTelemetry propagator)
    otel.GetTextMapPropagator().Inject(ctx, propagation.HeaderCarrier(req.Header))
    
    client := &http.Client{}
    return client.Do(req)
}
```

### 5. Sample Wisely

```go
// High-volume services: Sample traces
// Sample 1% of requests, but always sample slow/failed requests

import (
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
)

// Create sampler that samples 1% normally
sampler := sdktrace.ParentBased(
    sdktrace.TraceIDRatioBased(0.01),  // Sample 1% normally
    // But always sample if:
    // - Parent is sampled (handled by ParentBased)
    // - Request is slow (use custom sampler)
    // - Request failed (use custom sampler)
)

tp := sdktrace.NewTracerProvider(
    sdktrace.WithSampler(sampler),
    // Other options...
)
```

### 6. Dashboard for Every Service

```
Standard dashboard for each service:
• Request rate
• Error rate
• Latency (p50, p95, p99)
• Resource usage (CPU, memory)
• Dependency health
• Recent deployments
• Top endpoints
```

### 7. Runbooks for Alerts

```markdown
# Alert: HighErrorRate

## Severity: Critical

## Description
Error rate > 5% for 2+ minutes

## Impact
Users experiencing failures

## Diagnosis
1. Check Grafana dashboard for service
2. Query logs: `service:"user-service" AND level:"error"`
3. Find failing traces in Jaeger
4. Check recent deployments

## Resolution
1. If recent deployment: Rollback
2. If database issue: Check database health
3. If dependency issue: Check dependency status
4. Escalate to on-call engineer if unresolved in 15min

## Prevention
Add tests for failure scenario
```

## Summary and Key Takeaways

### Core Concepts

```
Monitoring:
• Answers known questions
• Predefined metrics
• "Is it working?"

Observability:
• Answers unknown questions
• Explore and investigate
• "Why isn't it working?"

Three Pillars:
1. Metrics: Aggregated numbers over time
2. Logs: Detailed event records
3. Traces: Request flow across services

Together → Complete observability
```

### Implementation Checklist

```
□ Instrument services with metrics (Prometheus)
□ Implement structured logging (JSON)
□ Add distributed tracing (OpenTelemetry)
□ Use correlation IDs for all requests
□ Set up centralized logging (ELK/Loki)
□ Create Grafana dashboards
□ Define SLOs for each service
□ Configure meaningful alerts
□ Write runbooks for alerts
□ Set up trace visualization (Jaeger)
```

### Tools Ecosystem

```
Metrics:
• Prometheus (collection & storage)
• Grafana (visualization)

Logs:
• ELK Stack (Elasticsearch, Logstash, Kibana)
• Loki + Grafana
• Splunk (commercial)

Traces:
• Jaeger (open source)
• Zipkin (open source)
• Tempo (Grafana Labs)

All-in-One:
• Datadog (commercial)
• New Relic (commercial)
• Grafana Cloud (metrics + logs + traces)
```

### The Path Forward

```
Chapter 10: Monitoring & Observability ✓
    ↓
Chapter 11: Security
    → Authentication & Authorization
    → Service-to-service security
    → API security
```

## Practical Exercise

**Scenario**: Instrument a microservice for observability

**Tasks**:

1. **Add Metrics**:
   - Instrument with Prometheus
   - Track request count, duration, error rate
   - Expose `/metrics` endpoint

2. **Add Structured Logging**:
   - Use JSON logging
   - Include correlation IDs
   - Log key events (request start/end, errors)

3. **Add Distributed Tracing**:
   - Instrument with OpenTelemetry
   - Propagate trace context
   - Add custom spans

4. **Create Dashboard**:
   - Build Grafana dashboard
   - Show request rate, error rate, latency
   - Add service dependency graph

5. **Configure Alerts**:
   - High error rate (> 5%)
   - High latency (p95 > 1s)
   - Service down

**Bonus**:
- Set up Jaeger for trace visualization
- Define SLOs
- Create runbook for alerts
- Implement sampling strategy

---

**Congratulations!** You now understand how to build observable microservices. Next, we'll explore security in distributed systems.
