# Chapter 12: Resiliency

## Introduction

In a monolithic application, when something fails, the entire application fails. But in microservices, failure is not an exception—it's the norm. With dozens of services communicating over unreliable networks, failures will happen constantly. The question isn't "Will failures occur?" but "How will your system respond when they do?"

Consider this scenario:
```
Monolith Failure:
Application crashes → Everything stops → Fix and restart

Microservices Failure:
Service A is slow (not down!) →
  Service B waits for A →
    Service C waits for B →
      Service D waits for C →
        Entire system grinds to halt

One slow service cascades into system-wide failure!
This is called a "cascading failure"
```

This chapter explores:
- **Failure Modes**: Understanding what can go wrong
- **Circuit Breakers**: Preventing cascading failures
- **Retry Policies**: Handling transient failures
- **Timeouts**: Failing fast when needed
- **Bulkheads**: Isolating failures
- **Graceful Degradation**: Maintaining partial functionality

By the end, you'll know how to build resilient systems that handle failures gracefully and recover automatically.

## Understanding Failure Modes

### Common Failures in Distributed Systems

```
1. Network Failures
   • Packet loss
   • Network partition
   • DNS failure

2. Service Failures
   • Service crash
   • Service overload
   • Slow response (worst!)

3. Resource Failures
   • Out of memory
   • Disk full
   • CPU saturation

4. Dependency Failures
   • Database down
   • Cache unavailable
   • External API failure

5. Data Failures
   • Data corruption
   • Schema mismatch
   • Invalid data
```

### Cascading Failures

```
The Domino Effect:

Payment Service is slow (5 seconds per request)
         ↓
Order Service calls Payment (waits 5 seconds)
         ↓
Order Service thread pool exhausted (all threads waiting)
         ↓
Order Service stops accepting new requests
         ↓
User Service calls Order (hangs indefinitely)
         ↓
User Service thread pool exhausted
         ↓
API Gateway calls User Service (times out)
         ↓
All requests fail!

One slow service → Entire system down
```

**Visualization:**

```
Time: 0s                    Time: 30s
┌────────────┐              ┌────────────┐
│  Payment   │ Slow         │  Payment   │ Still slow
│  Service   │              │  Service   │
└────────────┘              └──────┬─────┘
                                   │
┌────────────┐              ┌─────▼──────┐
│   Order    │ Healthy      │   Order    │ Overwhelmed
│  Service   │              │  Service   │ (all threads blocked)
└────────────┘              └──────┬─────┘
                                   │
┌────────────┐              ┌─────▼──────┐
│    User    │ Healthy      │    User    │ Failing
│  Service   │              │  Service   │ (timeout errors)
└────────────┘              └────────────┘

Result: 100% failure rate
```

## Circuit Breakers

**Circuit Breaker** stops cascading failures by detecting failures and preventing further calls.

### Circuit Breaker States

```
┌─────────────────────────────────────────────┐
│         Circuit Breaker States              │
├─────────────────────────────────────────────┤
│                                             │
│   ┌─────────┐                               │
│   │ CLOSED  │ ← Normal operation            │
│   └────┬────┘                               │
│        │ Failures exceed threshold          │
│        ↓                                    │
│   ┌─────────┐                               │
│   │  OPEN   │ ← Reject requests immediately │
│   └────┬────┘                               │
│        │ After timeout period               │
│        ↓                                    │
│   ┌──────────┐                              │
│   │HALF-OPEN │ ← Try limited requests       │
│   └─┬─────┬──┘                              │
│     │     │                                 │
│ Success  Failure                            │
│     │     │                                 │
│     ↓     ↓                                 │
│  CLOSED  OPEN                               │
│                                             │
└─────────────────────────────────────────────┘

CLOSED (Green):
• Requests pass through normally
• Count failures
• If failures > threshold → OPEN

OPEN (Red):
• Reject requests immediately
• Fast fail (no waiting)
• After timeout → HALF-OPEN

HALF-OPEN (Yellow):
• Allow limited test requests
• If success → CLOSED
• If failure → OPEN
```

### Go Implementation

```go
// circuit_breaker.go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"
	"time"

	"github.com/sony/gobreaker"
)

// PaymentRequest represents payment request payload
type PaymentRequest struct {
	UserID int     `json:"user_id"`
	Amount float64 `json:"amount"`
}

// PaymentResponse represents payment response
type PaymentResponse struct {
	ID     string  `json:"id"`
	Status string  `json:"status"`
	Amount float64 `json:"amount"`
}

// CircuitBreakerSettings configures the circuit breaker
type CircuitBreakerSettings struct {
	Name          string
	MaxRequests   uint32
	Interval      time.Duration
	Timeout       time.Duration
	ReadyToTrip   func(counts gobreaker.Counts) bool
	OnStateChange func(name string, from gobreaker.State, to gobreaker.State)
}

// NewPaymentCircuitBreaker creates a circuit breaker for payment service
func NewPaymentCircuitBreaker() *gobreaker.CircuitBreaker {
	settings := gobreaker.Settings{
		Name:        "PaymentService",
		MaxRequests: 3,  // Max requests in half-open state
		Interval:    0,  // 0 means never clear counts
		Timeout:     30 * time.Second, // After 30s, try half-open
		ReadyToTrip: func(counts gobreaker.Counts) bool {
			// Open circuit if 3 consecutive failures
			failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
			return counts.Requests >= 3 && failureRatio >= 0.6
		},
		OnStateChange: func(name string, from gobreaker.State, to gobreaker.State) {
			fmt.Printf("Circuit breaker '%s': %s -> %s\n", name, from, to)
		},
	}
	return gobreaker.NewCircuitBreaker(settings)
}

// CallPaymentService calls payment service with circuit breaker protection
func CallPaymentService(cb *gobreaker.CircuitBreaker, userID int, amount float64) (*PaymentResponse, error) {
	// Execute with circuit breaker
	result, err := cb.Execute(func() (interface{}, error) {
		// Create request payload
		payload := PaymentRequest{
			UserID: userID,
			Amount: amount,
		}
		jsonData, err := json.Marshal(payload)
		if err != nil {
			return nil, fmt.Errorf("failed to marshal request: %w", err)
		}

		// Create HTTP request with timeout
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		req, err := http.NewRequestWithContext(ctx, "POST",
			"http://payment-service/api/charges",
			bytes.NewBuffer(jsonData))
		if err != nil {
			return nil, fmt.Errorf("failed to create request: %w", err)
		}
		req.Header.Set("Content-Type", "application/json")

		// Execute request
		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			return nil, fmt.Errorf("request failed: %w", err)
		}
		defer resp.Body.Close()

		if resp.StatusCode != http.StatusOK {
			return nil, fmt.Errorf("payment failed with status: %d", resp.StatusCode)
		}

		// Parse response
		var paymentResp PaymentResponse
		if err := json.NewDecoder(resp.Body).Decode(&paymentResp); err != nil {
			return nil, fmt.Errorf("failed to decode response: %w", err)
		}

		return &paymentResp, nil
	})

	if err != nil {
		return nil, err
	}

	return result.(*PaymentResponse), nil
}

// Usage example
func main() {
	// Create circuit breaker
	cb := NewPaymentCircuitBreaker()

	// Make payment call
	result, err := CallPaymentService(cb, 123, 99.99)
	if err != nil {
		fmt.Printf("Payment failed: %v\n", err)
		// Use fallback or return error to user
		return
	}

	fmt.Printf("Payment successful: %+v\n", result)
}
```

### Real-World Example: Netflix Hystrix

Netflix created **Hystrix**, the most famous circuit breaker library.

```java
// Hystrix example (Java)
@HystrixCommand(
    fallbackMethod = "getDefaultRecommendations",
    commandProperties = {
        @HystrixProperty(
            name = "circuitBreaker.requestVolumeThreshold",
            value = "10"
        ),
        @HystrixProperty(
            name = "circuitBreaker.errorThresholdPercentage",
            value = "50"
        ),
        @HystrixProperty(
            name = "circuitBreaker.sleepWindowInMilliseconds",
            value = "10000"
        )
    }
)
public List<Movie> getRecommendations(int userId) {
    return recommendationService.getRecommendations(userId);
}

public List<Movie> getDefaultRecommendations(int userId) {
    // Fallback: Return popular movies
    return popularMoviesCache.get();
}
```

**Go equivalent with gobreaker:**

```go
// recommendation_service.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"time"

	"github.com/sony/gobreaker"
)

type Movie struct {
	ID    int    `json:"id"`
	Title string `json:"title"`
}

// Create circuit breaker
var breaker = gobreaker.NewCircuitBreaker(gobreaker.Settings{
	Name:        "RecommendationService",
	MaxRequests: 3,
	Interval:    time.Minute,
	Timeout:     60 * time.Second, // Try to close after 60 seconds
	ReadyToTrip: func(counts gobreaker.Counts) bool {
		return counts.ConsecutiveFailures > 5
	},
})

func getRecommendations(userID int) ([]Movie, error) {
	// Get movie recommendations with circuit breaker
	result, err := breaker.Execute(func() (interface{}, error) {
		ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		defer cancel()

		url := fmt.Sprintf("http://recommendation-service/users/%d/recommendations", userID)
		req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
		if err != nil {
			return nil, err
		}

		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			return nil, err
		}
		defer resp.Body.Close()

		if resp.StatusCode != http.StatusOK {
			return nil, fmt.Errorf("unexpected status: %d", resp.StatusCode)
		}

		var movies []Movie
		if err := json.NewDecoder(resp.Body).Decode(&movies); err != nil {
			return nil, err
		}

		return movies, nil
	})

	if err != nil {
		return nil, err
	}

	return result.([]Movie), nil
}

// Fallback mechanism
func getRecommendationsWithFallback(userID int) []Movie {
	recommendations, err := getRecommendations(userID)
	if err != nil {
		// Log the error
		log.Printf("Recommendations failed: %v", err)

		// Return fallback (popular movies)
		return getPopularMovies()
	}

	return recommendations
}

func getPopularMovies() []Movie {
	// Fallback: Return cached popular movies
	return []Movie{
		{ID: 1, Title: "The Shawshank Redemption"},
		{ID: 2, Title: "The Godfather"},
		{ID: 3, Title: "The Dark Knight"},
	}
}
```

## Retry Policies

Not all failures are permanent. **Transient failures** (temporary network glitches, brief overload) should be retried.

### Retry Strategies

```
1. Fixed Delay:
   Try → Wait 1s → Try → Wait 1s → Try
   
   Problem: Can overwhelm recovering service

2. Linear Backoff:
   Try → Wait 1s → Try → Wait 2s → Try → Wait 3s
   
   Better, but still predictable

3. Exponential Backoff:
   Try → Wait 1s → Try → Wait 2s → Try → Wait 4s → Try → Wait 8s
   
   Good, gives service time to recover

4. Exponential Backoff + Jitter:
   Try → Wait (1s±random) → Try → Wait (2s±random) → Try
   
   Best! Randomization prevents thundering herd
```

**Thundering Herd Problem:**

```
Without Jitter:
1000 clients all retry at exact same time
         ↓
All hit service simultaneously
         ↓
Service overwhelmed again
         ↓
All retry again at same time
         ↓
Endless cycle!

With Jitter:
1000 clients retry at different times
         ↓
Service gets gradual traffic
         ↓
Service recovers
```

### Go Implementation

```go
// retry.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"math"
	"math/rand"
	"net/http"
	"time"
)

// RetryConfig holds retry configuration
type RetryConfig struct {
	MaxRetries      int
	BaseDelay       time.Duration
	MaxDelay        time.Duration
	ExponentialBase float64
	Jitter          bool
}

// DefaultRetryConfig returns default retry configuration
func DefaultRetryConfig() RetryConfig {
	return RetryConfig{
		MaxRetries:      3,
		BaseDelay:       1 * time.Second,
		MaxDelay:        60 * time.Second,
		ExponentialBase: 2.0,
		Jitter:          true,
	}
}

// RetryWithExponentialBackoff executes function with retry logic
func RetryWithExponentialBackoff(config RetryConfig, fn func() error) error {
	var lastErr error

	for attempt := 0; attempt <= config.MaxRetries; attempt++ {
		err := fn()
		if err == nil {
			return nil // Success
		}

		lastErr = err

		// Last attempt, don't retry
		if attempt == config.MaxRetries {
			break
		}

		// Calculate delay with exponential backoff
		delay := time.Duration(float64(config.BaseDelay) * math.Pow(config.ExponentialBase, float64(attempt)))
		if delay > config.MaxDelay {
			delay = config.MaxDelay
		}

		// Add jitter (randomize ±25%)
		if config.Jitter {
			jitterFactor := 0.75 + 0.5*rand.Float64()
			delay = time.Duration(float64(delay) * jitterFactor)
		}

		fmt.Printf("Attempt %d failed: %v. Retrying in %.2fs...\n", attempt+1, err, delay.Seconds())
		time.Sleep(delay)
	}

	return fmt.Errorf("all retries exhausted: %w", lastErr)
}

// CallExternalAPI calls external API with retry logic
func CallExternalAPI(endpoint string) (map[string]interface{}, error) {
	var result map[string]interface{}

	err := RetryWithExponentialBackoff(DefaultRetryConfig(), func() error {
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		req, err := http.NewRequestWithContext(ctx, "GET", endpoint, nil)
		if err != nil {
			return fmt.Errorf("failed to create request: %w", err)
		}

		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			return fmt.Errorf("request failed: %w", err)
		}
		defer resp.Body.Close()

		if resp.StatusCode != http.StatusOK {
			return fmt.Errorf("unexpected status: %d", resp.StatusCode)
		}

		if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
			return fmt.Errorf("failed to decode response: %w", err)
		}

		return nil
	})

	return result, err
}

// ResilientAPICall combines circuit breaker and retry
func ResilientAPICall(cb *gobreaker.CircuitBreaker, url string) (map[string]interface{}, error) {
	var result map[string]interface{}

	// Circuit breaker wraps retry logic
	data, err := cb.Execute(func() (interface{}, error) {
		// Retry with exponential backoff
		config := RetryConfig{
			MaxRetries:      2,
			BaseDelay:       500 * time.Millisecond,
			MaxDelay:        5 * time.Second,
			ExponentialBase: 2.0,
			Jitter:          true,
		}

		var apiResult map[string]interface{}
		err := RetryWithExponentialBackoff(config, func() error {
			ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
			defer cancel()

			req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
			if err != nil {
				return err
			}

			resp, err := http.DefaultClient.Do(req)
			if err != nil {
				return err
			}
			defer resp.Body.Close()

			if resp.StatusCode != http.StatusOK {
				return fmt.Errorf("status: %d", resp.StatusCode)
			}

			return json.NewDecoder(resp.Body).Decode(&apiResult)
		})

		if err != nil {
			return nil, err
		}

		return apiResult, nil
	})

	if err != nil {
		return nil, err
	}

	result = data.(map[string]interface{})
	return result, nil
}
```

### When to Retry vs When Not to Retry

```
✓ Safe to Retry:
• Network timeouts
• 500/502/503/504 errors
• Connection refused
• DNS lookup failures
• Read timeouts
• Idempotent operations (GET, PUT, DELETE)

✗ Do NOT Retry:
• 400 Bad Request (won't succeed on retry)
• 401 Unauthorized (need new credentials)
• 403 Forbidden (no permission)
• 404 Not Found (resource doesn't exist)
• 422 Validation Error (invalid data)
• Non-idempotent operations without idempotency key (POST)
```

**Idempotency Keys for POST:**

```go
// idempotency.go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"

	"github.com/google/uuid"
)

type Order struct {
	ID              string `json:"id"`
	UserID          int    `json:"user_id"`
	ProductID       int    `json:"product_id"`
	IdempotencyKey  string `json:"idempotency_key"`
}

func createOrder(userID, productID int, idempotencyKey string) (*Order, error) {
	// Generate idempotency key if not provided
	if idempotencyKey == "" {
		idempotencyKey = uuid.New().String()
	}

	// Check if order already created with this key
	existingOrder, err := getOrderByIdempotencyKey(idempotencyKey)
	if err == nil && existingOrder != nil {
		return existingOrder, nil
	}

	// Create new order
	order := &Order{
		ID:             uuid.New().String(),
		UserID:         userID,
		ProductID:      productID,
		IdempotencyKey: idempotencyKey,
	}

	return saveOrderToDB(order)
}

func getOrderByIdempotencyKey(key string) (*Order, error) {
	// Query database for order with this idempotency key
	// This is a placeholder
	return nil, fmt.Errorf("not found")
}

func saveOrderToDB(order *Order) (*Order, error) {
	// Save to database
	// This is a placeholder
	return order, nil
}

// Usage (safe to retry even with POST)
func makeOrderWithRetry() (*Order, error) {
	idempotencyKey := uuid.New().String()

	config := RetryConfig{
		MaxRetries:      3,
		BaseDelay:       1 * time.Second,
		MaxDelay:        10 * time.Second,
		ExponentialBase: 2.0,
		Jitter:          true,
	}

	var order Order
	err := RetryWithExponentialBackoff(config, func() error {
		payload := map[string]interface{}{
			"user_id":    123,
			"product_id": 456,
		}
		jsonData, _ := json.Marshal(payload)

		req, err := http.NewRequest("POST", "http://order-service/api/orders", bytes.NewBuffer(jsonData))
		if err != nil {
			return err
		}

		req.Header.Set("Content-Type", "application/json")
		req.Header.Set("Idempotency-Key", idempotencyKey)

		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			return err
		}
		defer resp.Body.Close()

		return json.NewDecoder(resp.Body).Decode(&order)
	})

	if err != nil {
		return nil, err
	}

	return &order, nil
}
```

## Timeouts

**Timeouts** prevent indefinite waiting. Always set explicit timeouts!

```
Without Timeout:
Service A calls Service B (Service B is stuck)
         ↓
Service A waits forever
         ↓
All threads blocked
         ↓
Service A stops responding

With Timeout:
Service A calls Service B (Service B is stuck)
         ↓
Timeout after 2 seconds
         ↓
Service A continues
         ↓
Service A remains healthy
```

### Setting Timeouts

```go
// timeouts.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

// ❌ BAD: No timeout
func callServiceBad() error {
	resp, err := http.Get("http://slow-service/api")
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	return nil
}

// ✓ GOOD: With timeout
func callServiceGood() error {
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	req, err := http.NewRequestWithContext(ctx, "GET", "http://slow-service/api", nil)
	if err != nil {
		return err
	}

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	return nil
}

// ✓ BETTER: Separate connect and read timeouts
func callServiceBetter() error {
	client := &http.Client{
		Timeout: 5 * time.Second, // Overall timeout
		Transport: &http.Transport{
			DialContext: (&net.Dialer{
				Timeout: 1 * time.Second, // Connect timeout
			}).DialContext,
			ResponseHeaderTimeout: 5 * time.Second, // Read timeout
		},
	}

	resp, err := client.Get("http://slow-service/api")
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	return nil
}

// Handle timeout with fallback
func callServiceWithFallback() (map[string]interface{}, error) {
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	req, err := http.NewRequestWithContext(ctx, "GET", "http://service/api", nil)
	if err != nil {
		return nil, err
	}

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		// Check if timeout
		if ctx.Err() == context.DeadlineExceeded {
			fmt.Println("Request timed out, using cached data")
			return getCachedData(), nil
		}
		return nil, err
	}
	defer resp.Body.Close()

	var result map[string]interface{}
	if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
		return nil, err
	}

	return result, nil
}

func getCachedData() map[string]interface{} {
	return map[string]interface{}{"cached": true}
}
```

### Timeout Propagation

```
Request Flow:
API Gateway (30s timeout)
    ↓
User Service (10s timeout)
    ↓
Order Service (5s timeout)
    ↓
Payment Service (2s timeout)

Each service has shorter timeout than its caller
Prevents timeout chains
```

**Implementation:**

```go
// timeout_propagation.go
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"time"

	"github.com/gorilla/mux"
)

// Service timeouts configuration
var timeouts = map[string]time.Duration{
	"payment_service":        2 * time.Second,
	"inventory_service":      3 * time.Second,
	"shipping_service":       5 * time.Second,
	"notification_service":   1 * time.Second,
}

type OrderRequest struct {
	UserID    int     `json:"user_id"`
	ProductID int     `json:"product_id"`
	Amount    float64 `json:"amount"`
}

type OrderResponse struct {
	OrderID string `json:"order_id"`
}

func createOrderHandler(w http.ResponseWriter, r *http.Request) {
	var req OrderRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		http.Error(w, "Invalid request", http.StatusBadRequest)
		return
	}

	// Get auth token from request
	authToken := r.Header.Get("Authorization")
	headers := map[string]string{"Authorization": authToken}

	orderID := uuid.New().String()

	// Check payment (2s timeout)
	payment, err := callService(
		r.Context(),
		"POST",
		"http://payment-service/api/charges",
		map[string]interface{}{
			"user_id": req.UserID,
			"amount":  req.Amount,
		},
		headers,
		timeouts["payment_service"],
	)
	if err != nil {
		log.Printf("Payment failed: %v", err)
		http.Error(w, "Payment failed", http.StatusInternalServerError)
		return
	}

	// Reserve inventory (3s timeout)
	inventory, err := callService(
		r.Context(),
		"POST",
		"http://inventory-service/api/reserve",
		map[string]interface{}{
			"product_id": req.ProductID,
			"quantity":   1,
		},
		headers,
		timeouts["inventory_service"],
	)
	if err != nil {
		log.Printf("Inventory reservation failed: %v", err)
		http.Error(w, "Inventory error", http.StatusInternalServerError)
		return
	}

	// Schedule shipping (5s timeout)
	_, err = callService(
		r.Context(),
		"POST",
		"http://shipping-service/api/shipments",
		map[string]interface{}{"order_id": orderID},
		headers,
		timeouts["shipping_service"],
	)
	if err != nil {
		log.Printf("Shipping failed: %v", err)
		http.Error(w, "Shipping error", http.StatusInternalServerError)
		return
	}

	// Send notification (1s timeout, non-critical)
	_, err = callService(
		r.Context(),
		"POST",
		"http://notification-service/api/notify",
		map[string]interface{}{
			"user_id": req.UserID,
			"message": "Order placed",
		},
		headers,
		timeouts["notification_service"],
	)
	if err != nil {
		// Log but don't fail order
		log.Printf("Notification timeout, will retry later: %v", err)
	}

	// Return success
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(OrderResponse{OrderID: orderID})
}

func callService(ctx context.Context, method, url string, body interface{}, headers map[string]string, timeout time.Duration) (map[string]interface{}, error) {
	// Create context with timeout
	ctx, cancel := context.WithTimeout(ctx, timeout)
	defer cancel()

	// Marshal body
	jsonData, err := json.Marshal(body)
	if err != nil {
		return nil, err
	}

	// Create request
	req, err := http.NewRequestWithContext(ctx, method, url, bytes.NewBuffer(jsonData))
	if err != nil {
		return nil, err
	}

	// Set headers
	req.Header.Set("Content-Type", "application/json")
	for key, value := range headers {
		req.Header.Set(key, value)
	}

	// Execute request
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("status: %d", resp.StatusCode)
	}

	var result map[string]interface{}
	if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
		return nil, err
	}

	return result, nil
}

func main() {
	r := mux.NewRouter()
	r.HandleFunc("/api/orders", createOrderHandler).Methods("POST")

	log.Println("Order service starting on :8000")
	log.Fatal(http.ListenAndServe(":8000", r))
}
```

## Bulkheads

**Bulkhead pattern** isolates resources to prevent one failure from affecting others.

```
Ship Bulkheads (compartments):
┌─────┬─────┬─────┬─────┐
│  A  │  B  │  C  │  D  │
└─────┴─────┴─────┴─────┘

If compartment B floods:
┌─────┬─────┬─────┬─────┐
│  A  │ ≈≈≈ │  C  │  D  │
└─────┴─────┴─────┴─────┘

Ship stays afloat!
Other compartments unaffected

Same principle for services:
Isolate resources per dependency
```

### Thread Pool Bulkheads

```go
// bulkhead.go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

// Bulkhead implements the bulkhead pattern using buffered channels
type Bulkhead struct {
	name    string
	semaphore chan struct{}
	mu      sync.RWMutex
	active  int
}

// NewBulkhead creates a new bulkhead with max workers
func NewBulkhead(name string, maxWorkers int) *Bulkhead {
	return &Bulkhead{
		name:      name,
		semaphore: make(chan struct{}, maxWorkers),
	}
}

// Execute runs function within bulkhead constraints
func (b *Bulkhead) Execute(ctx context.Context, fn func() (interface{}, error)) (interface{}, error) {
	// Try to acquire semaphore
	select {
	case b.semaphore <- struct{}{}:
		// Acquired, proceed
		defer func() { <-b.semaphore }()
	case <-ctx.Done():
		return nil, fmt.Errorf("bulkhead %s: context cancelled", b.name)
	default:
		return nil, fmt.Errorf("bulkhead %s: pool exhausted", b.name)
	}

	b.mu.Lock()
	b.active++
	b.mu.Unlock()

	defer func() {
		b.mu.Lock()
		b.active--
		b.mu.Unlock()
	}()

	// Execute with timeout
	resultChan := make(chan interface{}, 1)
	errorChan := make(chan error, 1)

	go func() {
		result, err := fn()
		if err != nil {
			errorChan <- err
		} else {
			resultChan <- result
		}
	}()

	select {
	case result := <-resultChan:
		return result, nil
	case err := <-errorChan:
		return nil, err
	case <-ctx.Done():
		return nil, fmt.Errorf("bulkhead %s: operation timed out", b.name)
	}
}

// GetStats returns bulkhead statistics
func (b *Bulkhead) GetStats() map[string]interface{} {
	b.mu.RLock()
	defer b.mu.RUnlock()

	return map[string]interface{}{
		"name":     b.name,
		"active":   b.active,
		"capacity": cap(b.semaphore),
	}
}

// Create separate bulkheads for each dependency
var (
	paymentBulkhead   = NewBulkhead("payment", 10)
	inventoryBulkhead = NewBulkhead("inventory", 20)
	shippingBulkhead  = NewBulkhead("shipping", 5)
)

// Service call functions with bulkhead protection

func CallPaymentService(userID int, amount float64) (map[string]interface{}, error) {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	result, err := paymentBulkhead.Execute(ctx, func() (interface{}, error) {
		// Make actual HTTP call
		return callService(
			ctx,
			"POST",
			"http://payment-service/api/charges",
			map[string]interface{}{
				"user_id": userID,
				"amount":  amount,
			},
			nil,
			2*time.Second,
		)
	})

	if err != nil {
		return nil, err
	}

	return result.(map[string]interface{}), nil
}

func CallInventoryService(productID int) (map[string]interface{}, error) {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
	defer cancel()

	result, err := inventoryBulkhead.Execute(ctx, func() (interface{}, error) {
		url := fmt.Sprintf("http://inventory-service/api/products/%d/stock", productID)
		return callService(
			ctx,
			"GET",
			url,
			nil,
			nil,
			2*time.Second,
		)
	})

	if err != nil {
		return nil, err
	}

	return result.(map[string]interface{}), nil
}

func CallShippingService(orderID string) (map[string]interface{}, error) {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	result, err := shippingBulkhead.Execute(ctx, func() (interface{}, error) {
		return callService(
			ctx,
			"POST",
			"http://shipping-service/api/shipments",
			map[string]interface{}{"order_id": orderID},
			nil,
			5*time.Second,
		)
	})

	if err != nil {
		return nil, err
	}

	return result.(map[string]interface{}), nil
}
```

**Scenario: Without Bulkheads**

```
Thread Pool (Shared):
┌────────────────────────────────────┐
│ 20 threads total                   │
│                                    │
│ Payment calls:   15 threads (hung!)│
│ Inventory calls:  5 threads (ok)   │
│ Shipping calls:   0 threads! ❌    │
└────────────────────────────────────┘

Payment service is slow
All threads exhausted by payment calls
Inventory and shipping can't execute
```

**Scenario: With Bulkheads**

```
Separate Thread Pools:
┌────────────────────┐
│ Payment Bulkhead   │
│ 10 threads         │
│ 10 threads (hung!) │ ← Isolated
└────────────────────┘

┌────────────────────┐
│ Inventory Bulkhead │
│ 20 threads         │
│  5 threads (ok) ✓  │ ← Working
└────────────────────┘

┌────────────────────┐
│ Shipping Bulkhead  │
│ 5 threads          │
│  2 threads (ok) ✓  │ ← Working
└────────────────────┘

Payment service is slow
Only payment bulkhead affected
Inventory and shipping continue working
```

## Graceful Degradation

**Graceful degradation**: When a dependency fails, provide reduced functionality instead of total failure.

```
Full Functionality:
GET /api/products/123
{
  "id": 123,
  "name": "Laptop",
  "price": 999.99,
  "inventory": 5,           ← From Inventory Service
  "recommendations": [...],  ← From Recommendation Service
  "reviews_summary": {...}   ← From Review Service
}

With Degradation (Recommendation Service down):
GET /api/products/123
{
  "id": 123,
  "name": "Laptop",
  "price": 999.99,
  "inventory": 5,           ← Still available
  "recommendations": null,   ← Gracefully missing
  "reviews_summary": {...}   ← Still available
}

Better than: "500 Internal Server Error"
```

### Implementation

```go
// graceful_degradation.go
package main

import (
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"strconv"

	"github.com/gorilla/mux"
)

type Product struct {
	ID          int                    `json:"id"`
	Name        string                 `json:"name"`
	Price       float64                `json:"price"`
	Inventory   *int                   `json:"inventory,omitempty"`
	Recommendations []map[string]interface{} `json:"recommendations,omitempty"`
	ReviewsSummary  *ReviewSummary     `json:"reviews_summary,omitempty"`
}

type ReviewSummary struct {
	AverageRating float64 `json:"average_rating"`
	TotalCount    int     `json:"total_count"`
}

func getProductHandler(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	productID, _ := strconv.Atoi(vars["id"])

	// Core data (required)
	product, err := getProductFromDB(productID)
	if err != nil {
		log.Printf("Failed to fetch product: %v", err)
		http.Error(w, "Product not found", http.StatusNotFound)
		return
	}

	// Enrich with additional data (optional)
	productData := Product{
		ID:              product.ID,
		Name:            product.Name,
		Price:           product.Price,
		Inventory:       getInventory(productID),
		Recommendations: getRecommendations(productID),
		ReviewsSummary:  getReviewsSummary(productID),
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(productData)
}

func getInventory(productID int) *int {
	// Get inventory with fallback
	url := fmt.Sprintf("http://inventory-service/api/products/%d/stock", productID)

	var result map[string]interface{}
	err := callServiceWithTimeout(url, "GET", nil, 2, &result)
	if err != nil {
		log.Printf("Inventory service unavailable: %v", err)
		return nil // Graceful degradation
	}

	if quantity, ok := result["quantity"].(float64); ok {
		qty := int(quantity)
		return &qty
	}
	return nil
}

func getRecommendations(productID int) []map[string]interface{} {
	// Get recommendations with fallback
	url := fmt.Sprintf("http://recommendation-service/api/products/%d/recommendations", productID)

	var result []map[string]interface{}
	err := callServiceWithTimeout(url, "GET", nil, 2, &result)
	if err != nil {
		log.Printf("Recommendation service unavailable: %v", err)
		// Return cached popular products as fallback
		return getCachedPopularProducts()
	}

	return result
}

func getReviewsSummary(productID int) *ReviewSummary {
	// Get reviews summary with fallback
	url := fmt.Sprintf("http://review-service/api/products/%d/summary", productID)

	var result ReviewSummary
	err := callServiceWithTimeout(url, "GET", nil, 2, &result)
	if err != nil {
		log.Printf("Review service unavailable: %v", err)
		return nil // No fallback, just omit
	}

	return &result
}

func getCachedPopularProducts() []map[string]interface{} {
	// Fallback: Return cached popular products
	// In real implementation, get from cache
	return []map[string]interface{}{
		{"id": 1, "name": "Popular Product 1"},
		{"id": 2, "name": "Popular Product 2"},
	}
}

func callServiceWithTimeout(url, method string, body interface{}, timeoutSec int, result interface{}) error {
	ctx, cancel := context.WithTimeout(context.Background(), time.Duration(timeoutSec)*time.Second)
	defer cancel()

	req, err := http.NewRequestWithContext(ctx, method, url, nil)
	if err != nil {
		return err
	}

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("status: %d", resp.StatusCode)
	}

	return json.NewDecoder(resp.Body).Decode(result)
}

type ProductDB struct {
	ID    int
	Name  string
	Price float64
}

func getProductFromDB(productID int) (*ProductDB, error) {
	// Placeholder for database query
	return &ProductDB{
		ID:    productID,
		Name:  "Sample Product",
		Price: 99.99,
	}, nil
}
```

### Critical vs Non-Critical Dependencies

```
Critical (Fail if unavailable):
• User authentication
• Payment processing
• Core data retrieval

Non-Critical (Degrade if unavailable):
• Recommendations
• Reviews
• Analytics
• Notifications
• Social features

Strategy:
• Critical: Fail fast, return error
• Non-Critical: Return null/default, log warning
```

## Health Checks

Health checks help orchestrators (like Kubernetes) detect and handle failures.

### Liveness vs Readiness

```
Liveness Probe:
"Is the service alive?"
• Checks if application is running
• If fails: Restart container

Readiness Probe:
"Is the service ready to accept traffic?"
• Checks if application can serve requests
• If fails: Remove from load balancer

Example:
┌────────────────────────────────┐
│ Service starting up            │
│ Liveness:  ✓ (running)         │
│ Readiness: ✗ (not ready yet)   │
│ → No traffic sent              │
└────────────────────────────────┘

┌────────────────────────────────┐
│ Service ready                  │
│ Liveness:  ✓                   │
│ Readiness: ✓                   │
│ → Receiving traffic            │
└────────────────────────────────┘

┌────────────────────────────────┐
│ Database connection lost       │
│ Liveness:  ✓ (app still runs)  │
│ Readiness: ✗ (can't serve)     │
│ → Traffic stopped              │
└────────────────────────────────┘

┌────────────────────────────────┐
│ Application deadlocked         │
│ Liveness:  ✗                   │
│ Readiness: ✗                   │
│ → Container restarted          │
└────────────────────────────────┘
```

### Implementation

```go
// health.go
package main

import (
	"database/sql"
	"encoding/json"
	"net/http"
	"time"

	"github.com/gorilla/mux"
	_ "github.com/lib/pq"
)

type HealthStatus string

const (
	HealthStatusUP       HealthStatus = "UP"
	HealthStatusDOWN     HealthStatus = "DOWN"
	HealthStatusDEGRADED HealthStatus = "DEGRADED"
)

type HealthCheck struct {
	Status  HealthStatus `json:"status"`
	Message string       `json:"message"`
}

type HealthResponse struct {
	Status    HealthStatus           `json:"status"`
	Checks    map[string]HealthCheck `json:"checks,omitempty"`
	Timestamp string                 `json:"timestamp"`
}

var (
	db    *sql.DB
	cache *redis.Client // Assume redis client is initialized
)

func checkDatabase() HealthCheck {
	// Check database connection
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	err := db.PingContext(ctx)
	if err != nil {
		return HealthCheck{
			Status:  HealthStatusDOWN,
			Message: fmt.Sprintf("Database error: %v", err),
		}
	}

	return HealthCheck{
		Status:  HealthStatusUP,
		Message: "Database connection healthy",
	}
}

func checkCache() HealthCheck {
	// Check cache connection
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	err := cache.Ping(ctx).Err()
	if err != nil {
		return HealthCheck{
			Status:  HealthStatusDEGRADED,
			Message: fmt.Sprintf("Cache error: %v", err),
		}
	}

	return HealthCheck{
		Status:  HealthStatusUP,
		Message: "Cache connection healthy",
	}
}

func checkExternalAPI() HealthCheck {
	// Check external API
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	req, err := http.NewRequestWithContext(ctx, "GET", "http://external-api/health", nil)
	if err != nil {
		return HealthCheck{
			Status:  HealthStatusDEGRADED,
			Message: fmt.Sprintf("External API error: %v", err),
		}
	}

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return HealthCheck{
			Status:  HealthStatusDEGRADED,
			Message: fmt.Sprintf("External API error: %v", err),
		}
	}
	defer resp.Body.Close()

	if resp.StatusCode == http.StatusOK {
		return HealthCheck{
			Status:  HealthStatusUP,
			Message: "External API healthy",
		}
	}

	return HealthCheck{
		Status:  HealthStatusDEGRADED,
		Message: fmt.Sprintf("External API returned %d", resp.StatusCode),
	}
}

func livenessHandler(w http.ResponseWriter, r *http.Request) {
	// Liveness probe: Is application running?
	// Simple check: Can we respond?
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(HealthResponse{
		Status:    HealthStatusUP,
		Timestamp: time.Now().UTC().Format(time.RFC3339),
	})
}

func readinessHandler(w http.ResponseWriter, r *http.Request) {
	// Readiness probe: Can we serve traffic?
	checks := map[string]HealthCheck{
		"database":     checkDatabase(),
		"cache":        checkCache(),
		"external_api": checkExternalAPI(),
	}

	// Determine overall status
	overallStatus := HealthStatusUP
	httpCode := http.StatusOK

	for _, check := range checks {
		if check.Status == HealthStatusDOWN {
			overallStatus = HealthStatusDOWN
			httpCode = http.StatusServiceUnavailable
			break
		} else if check.Status == HealthStatusDEGRADED && overallStatus == HealthStatusUP {
			overallStatus = HealthStatusDEGRADED
			httpCode = http.StatusOK // Still ready, but degraded
		}
	}

	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(httpCode)
	json.NewEncoder(w).Encode(HealthResponse{
		Status:    overallStatus,
		Checks:    checks,
		Timestamp: time.Now().UTC().Format(time.RFC3339),
	})
}

func main() {
	r := mux.NewRouter()
	r.HandleFunc("/health/liveness", livenessHandler).Methods("GET")
	r.HandleFunc("/health/readiness", readinessHandler).Methods("GET")

	log.Println("Health check server starting on :8000")
	log.Fatal(http.ListenAndServe(":8000", r))
}
```

**Kubernetes Configuration:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  template:
    spec:
      containers:
        - name: app
          image: user-service:latest
          ports:
            - containerPort: 8000
          
          # Liveness probe
          livenessProbe:
            httpGet:
              path: /health/liveness
              port: 8000
            initialDelaySeconds: 30
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
          
          # Readiness probe
          readinessProbe:
            httpGet:
              path: /health/readiness
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 2
          
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
```

## Rate Limiting and Load Shedding

### Load Shedding

**Load shedding**: Reject requests proactively when overloaded.

```
Without Load Shedding:
Queue size: 0 → 100 → 500 → 1000 → 5000
Response time: 50ms → 200ms → 2s → 10s → 30s
All requests slow, none fast

With Load Shedding:
Queue size: 0 → 100 → 150 (max)
Response time: 50ms → 200ms → 500ms (rejected: 503)
Some requests fast, some rejected (better than all slow)
```

**Implementation:**

```go
// load_shedding.go
package main

import (
	"encoding/json"
	"net/http"
	"sync"

	"github.com/gorilla/mux"
)

type LoadShedder struct {
	maxConcurrent   int
	currentRequests int
	mu              sync.Mutex
}

func NewLoadShedder(maxConcurrent int) *LoadShedder {
	return &LoadShedder{
		maxConcurrent:   maxConcurrent,
		currentRequests: 0,
	}
}

func (ls *LoadShedder) CanAcceptRequest() bool {
	ls.mu.Lock()
	defer ls.mu.Unlock()

	if ls.currentRequests >= ls.maxConcurrent {
		return false
	}
	ls.currentRequests++
	return true
}

func (ls *LoadShedder) RequestCompleted() {
	ls.mu.Lock()
	defer ls.mu.Unlock()
	ls.currentRequests--
}

var loadShedder = NewLoadShedder(100)

// Middleware to check load
func loadSheddingMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if !loadShedder.CanAcceptRequest() {
			w.Header().Set("Content-Type", "application/json")
			w.Header().Set("Retry-After", "5")
			w.WriteHeader(http.StatusServiceUnavailable)
			json.NewEncoder(w).Encode(map[string]interface{}{
				"error":       "Service overloaded",
				"message":     "Too many concurrent requests. Please retry later.",
				"retry_after": 5,
			})
			return
		}

		defer loadShedder.RequestCompleted()
		next.ServeHTTP(w, r)
	})
}

func main() {
	r := mux.NewRouter()

	// Apply load shedding middleware
	r.Use(loadSheddingMiddleware)

	// Your routes here
	r.HandleFunc("/api/orders", createOrderHandler).Methods("POST")

	log.Println("Server with load shedding starting on :8000")
	log.Fatal(http.ListenAndServe(":8000", r))
}
```

## Chaos Engineering

**Chaos Engineering**: Intentionally inject failures to test resiliency.

```
Chaos Engineering Principles:
1. Define steady state (normal metrics)
2. Hypothesize behavior under failure
3. Inject failures in production
4. Verify system remains in steady state
```

### Netflix Chaos Monkey

```
Chaos Monkey:
• Randomly terminates EC2 instances
• Forces engineers to build resilient services
• Runs continuously in production

Other Netflix Chaos Tools:
• Latency Monkey: Inject artificial delays
• Chaos Kong: Simulate entire region failure
• Chaos Gorilla: Simulate availability zone failure
```

**Go Chaos Testing:**

```go
// chaos_test.go
package main

import (
	"context"
	"fmt"
	"math/rand"
	"testing"
	"time"
)

// ChaosTest provides chaos testing utilities
type ChaosTest struct{}

// RandomFailure randomly fails with given probability
func (ct *ChaosTest) RandomFailure(failureRate float64) error {
	if rand.Float64() < failureRate {
		return fmt.Errorf("chaos: random failure injected")
	}
	return nil
}

// RandomLatency randomly adds latency
func (ct *ChaosTest) RandomLatency(maxDelay time.Duration) {
	delay := time.Duration(rand.Float64() * float64(maxDelay))
	time.Sleep(delay)
}

// RandomErrorResponse randomly returns error response
func (ct *ChaosTest) RandomErrorResponse(errorRate float64) (map[string]interface{}, int, error) {
	if rand.Float64() < errorRate {
		return map[string]interface{}{
			"error": "Service unavailable",
		}, 503, fmt.Errorf("chaos error")
	}
	return nil, 0, nil
}

// Apply chaos to service calls
func CallPaymentServiceWithChaos(chaosTest *ChaosTest, userID int, amount float64) (map[string]interface{}, error) {
	// Inject random failures (10% of the time)
	if err := chaosTest.RandomFailure(0.1); err != nil {
		return nil, err
	}

	// Inject random latency
	chaosTest.RandomLatency(2 * time.Second)

	// Make actual call
	result, err := CallPaymentService(userID, amount)
	if err != nil {
		return nil, err
	}

	return result, nil
}

// Test resiliency
func TestOrderCreationWithChaos(t *testing.T) {
	// Test order creation under chaos conditions
	successCount := 0
	failureCount := 0

	chaosTest := &ChaosTest{}

	for i := 0; i < 100; i++ {
		_, err := createOrderWithRetriesAndChaos(chaosTest, 123, 456)
		if err != nil {
			failureCount++
		} else {
			successCount++
		}
	}

	t.Logf("Success: %d, Failures: %d", successCount, failureCount)

	if successCount < 90 {
		t.Errorf("Too many failures under chaos: %d/%d", failureCount, 100)
	}
}

func createOrderWithRetriesAndChaos(chaosTest *ChaosTest, userID, productID int) (*Order, error) {
	config := RetryConfig{
		MaxRetries:      3,
		BaseDelay:       500 * time.Millisecond,
		MaxDelay:        5 * time.Second,
		ExponentialBase: 2.0,
		Jitter:          true,
	}

	var order *Order
	err := RetryWithExponentialBackoff(config, func() error {
		// Try to create order with chaos
		var err error
		order, err = createOrder(userID, productID, "")
		return err
	})

	return order, err
}
```

## Putting It All Together

Complete resilient service implementation:

```go
// resilient_service.go
package main

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"log"
	"math"
	"math/rand"
	"net/http"
	"time"

	"github.com/google/uuid"
	"github.com/gorilla/mux"
	"github.com/sony/gobreaker"
)

// Create bulkheads for different services
var (
	paymentBulkhead   = NewBulkhead("payment", 10)
	inventoryBulkhead = NewBulkhead("inventory", 20)
)

// Create circuit breakers
var (
	paymentCircuitBreaker = gobreaker.NewCircuitBreaker(gobreaker.Settings{
		Name:        "PaymentService",
		MaxRequests: 3,
		Timeout:     60 * time.Second,
		ReadyToTrip: func(counts gobreaker.Counts) bool {
			return counts.ConsecutiveFailures >= 5
		},
	})

	inventoryCircuitBreaker = gobreaker.NewCircuitBreaker(gobreaker.Settings{
		Name:        "InventoryService",
		MaxRequests: 5,
		Timeout:     30 * time.Second,
		ReadyToTrip: func(counts gobreaker.Counts) bool {
			return counts.ConsecutiveFailures >= 10
		},
	})
)

// Request/Response types
type OrderRequest struct {
	UserID    int     `json:"user_id"`
	ProductID int     `json:"product_id"`
	Amount    float64 `json:"amount"`
}

type PaymentResponse struct {
	ID     string  `json:"id"`
	Status string  `json:"status"`
	Amount float64 `json:"amount"`
}

type InventoryResponse struct {
	ProductID int `json:"product_id"`
	Quantity  int `json:"quantity"`
}

type Order struct {
	ID               string  `json:"id"`
	UserID           int     `json:"user_id"`
	ProductID        int     `json:"product_id"`
	Amount           float64 `json:"amount"`
	PaymentID        string  `json:"payment_id"`
	InventoryChecked bool    `json:"inventory_checked"`
	Status           string  `json:"status"`
}

// CallPaymentServiceResilient calls payment service with full resiliency
// (circuit breaker + retry + bulkhead + timeout)
func CallPaymentServiceResilient(userID int, amount float64) (*PaymentResponse, error) {
	var result *PaymentResponse

	// Wrap with circuit breaker
	data, err := paymentCircuitBreaker.Execute(func() (interface{}, error) {
		// Wrap with bulkhead
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()

		bulkheadResult, err := paymentBulkhead.Execute(ctx, func() (interface{}, error) {
			// Wrap with retry
			config := RetryConfig{
				MaxRetries:      3,
				BaseDelay:       500 * time.Millisecond,
				MaxDelay:        10 * time.Second,
				ExponentialBase: 2.0,
				Jitter:          true,
			}

			var paymentResp *PaymentResponse
			err := RetryWithExponentialBackoff(config, func() error {
				// Actual HTTP call with timeout
				ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
				defer cancel()

				payload := map[string]interface{}{
					"user_id": userID,
					"amount":  amount,
				}
				jsonData, _ := json.Marshal(payload)

				req, err := http.NewRequestWithContext(ctx, "POST",
					"http://payment-service/api/charges",
					bytes.NewBuffer(jsonData))
				if err != nil {
					return err
				}
				req.Header.Set("Content-Type", "application/json")

				resp, err := http.DefaultClient.Do(req)
				if err != nil {
					return err
				}
				defer resp.Body.Close()

				if resp.StatusCode != http.StatusOK {
					return fmt.Errorf("payment failed with status: %d", resp.StatusCode)
				}

				if err := json.NewDecoder(resp.Body).Decode(&paymentResp); err != nil {
					return err
				}

				return nil
			})

			if err != nil {
				return nil, err
			}

			return paymentResp, nil
		})

		if err != nil {
			return nil, err
		}

		return bulkheadResult, nil
	})

	if err != nil {
		return nil, err
	}

	result = data.(*PaymentResponse)
	return result, nil
}

// CallInventoryServiceResilient calls inventory service with full resiliency
func CallInventoryServiceResilient(productID int) (*InventoryResponse, error) {
	var result *InventoryResponse

	// Wrap with circuit breaker
	data, err := inventoryCircuitBreaker.Execute(func() (interface{}, error) {
		// Wrap with bulkhead
		ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
		defer cancel()

		bulkheadResult, err := inventoryBulkhead.Execute(ctx, func() (interface{}, error) {
			// Wrap with retry
			config := RetryConfig{
				MaxRetries:      2,
				BaseDelay:       300 * time.Millisecond,
				MaxDelay:        5 * time.Second,
				ExponentialBase: 2.0,
				Jitter:          true,
			}

			var inventoryResp *InventoryResponse
			err := RetryWithExponentialBackoff(config, func() error {
				// Actual HTTP call with timeout
				ctx, cancel := context.WithTimeout(context.Background(), 1*time.Second)
				defer cancel()

				url := fmt.Sprintf("http://inventory-service/api/products/%d/stock", productID)
				req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
				if err != nil {
					return err
				}

				resp, err := http.DefaultClient.Do(req)
				if err != nil {
					return err
				}
				defer resp.Body.Close()

				if resp.StatusCode != http.StatusOK {
					return fmt.Errorf("inventory check failed with status: %d", resp.StatusCode)
				}

				if err := json.NewDecoder(resp.Body).Decode(&inventoryResp); err != nil {
					return err
				}

				return nil
			})

			if err != nil {
				return nil, err
			}

			return inventoryResp, nil
		})

		if err != nil {
			return nil, err
		}

		return bulkheadResult, nil
	})

	if err != nil {
		return nil, err
	}

	result = data.(*InventoryResponse)
	return result, nil
}

// createOrderHandler handles order creation with full resiliency
func createOrderHandler(w http.ResponseWriter, r *http.Request) {
	var req OrderRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		http.Error(w, "Invalid request", http.StatusBadRequest)
		return
	}

	// Check inventory (with graceful degradation)
	var inventory *InventoryResponse
	inventoryChecked := false

	inv, err := CallInventoryServiceResilient(req.ProductID)
	if err != nil {
		log.Printf("WARNING: Inventory check failed: %v", err)
		// Graceful degradation: Proceed without inventory check
		inventory = nil
	} else {
		inventory = inv
		inventoryChecked = true

		// If we have inventory data, validate it
		if inventory.Quantity < 1 {
			w.Header().Set("Content-Type", "application/json")
			w.WriteHeader(http.StatusBadRequest)
			json.NewEncoder(w).Encode(map[string]string{
				"error": "Out of stock",
			})
			return
		}
	}

	// Process payment (critical, must succeed)
	payment, err := CallPaymentServiceResilient(req.UserID, req.Amount)
	if err != nil {
		log.Printf("ERROR: Payment failed: %v", err)
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusInternalServerError)
		json.NewEncoder(w).Encode(map[string]string{
			"error": "Payment failed",
		})
		return
	}

	// Create order
	order := &Order{
		ID:               uuid.New().String(),
		UserID:           req.UserID,
		ProductID:        req.ProductID,
		Amount:           req.Amount,
		PaymentID:        payment.ID,
		InventoryChecked: inventoryChecked,
		Status:           "created",
	}

	// Save order to database
	if err := saveOrderToDB(order); err != nil {
		log.Printf("ERROR: Failed to save order: %v", err)
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusInternalServerError)
		json.NewEncoder(w).Encode(map[string]string{
			"error": "Internal server error",
		})
		return
	}

	// Return success
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(map[string]interface{}{
		"order_id": order.ID,
		"status":   order.Status,
	})
}

func saveOrderToDB(order *Order) error {
	// Placeholder for database save
	log.Printf("Saving order to database: %+v", order)
	return nil
}

func main() {
	r := mux.NewRouter()
	r.HandleFunc("/api/orders", createOrderHandler).Methods("POST")

	log.Println("Resilient service starting on :8000")
	log.Fatal(http.ListenAndServe(":8000", r))
}
```

## Summary and Key Takeaways

### Core Patterns

```
1. Circuit Breaker
   • Prevents cascading failures
   • States: CLOSED, OPEN, HALF-OPEN
   • Fail fast when service is down

2. Retry with Exponential Backoff
   • Handle transient failures
   • Exponential backoff + jitter
   • Only retry idempotent operations

3. Timeouts
   • Never wait indefinitely
   • Set at every service call
   • Propagate shorter timeouts down the stack

4. Bulkheads
   • Isolate resources
   • Prevent one failure from affecting all
   • Separate thread pools per dependency

5. Graceful Degradation
   • Provide reduced functionality
   • Distinguish critical vs non-critical
   • Better than total failure

6. Health Checks
   • Liveness: Is service alive?
   • Readiness: Can service accept traffic?
   • Enable automatic recovery
```

### Resiliency Checklist

```
□ Implement circuit breakers for external calls
□ Add retry logic with exponential backoff
□ Set timeouts on all network calls
□ Use bulkheads to isolate dependencies
□ Implement graceful degradation
□ Add health check endpoints (liveness & readiness)
□ Use idempotency keys for non-idempotent operations
□ Implement load shedding
□ Monitor and alert on failures
□ Practice chaos engineering
```

### Best Practices

```
1. Fail fast
   • Don't wait for inevitable failures
   • Use timeouts and circuit breakers

2. Fail gracefully
   • Provide partial functionality
   • Return sensible defaults

3. Test for failures
   • Inject failures in test environment
   • Chaos engineering in production

4. Monitor everything
   • Track circuit breaker states
   • Monitor retry rates
   • Alert on unusual patterns

5. Design for failure
   • Assume failures will happen
   • Build resilience from the start
```

### The Path Forward

```
Chapter 12: Resiliency ✓
    ↓
Chapter 13: Scaling
    → Horizontal vs vertical scaling
    → Caching strategies
    → Load balancing
```

## Practical Exercise

**Scenario**: Build a resilient microservice

**Tasks**:

1. **Implement Circuit Breaker**:
   - Add circuit breaker to external service calls
   - Test with failing service
   - Verify fast fail behavior

2. **Add Retry Logic**:
   - Implement exponential backoff with jitter
   - Test with transient failures
   - Verify retry count

3. **Set Timeouts**:
   - Add timeouts to all HTTP calls
   - Test with slow service
   - Verify timeout behavior

4. **Implement Bulkheads**:
   - Create separate thread pools
   - Test with one slow dependency
   - Verify other dependencies unaffected

5. **Add Graceful Degradation**:
   - Identify critical vs non-critical dependencies
   - Implement fallbacks
   - Test with failed dependencies

**Bonus**:
- Add health check endpoints
- Implement load shedding
- Run chaos tests
- Monitor circuit breaker metrics

---

**Congratulations!** You now understand how to build resilient microservices. Next, we'll explore scaling—handling increased load.
