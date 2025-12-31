# Chapter 9: Testing - Ensuring Microservice Quality

## Introduction

In a monolithic application, testing is straightforward: run all tests against one codebase. But with microservices, testing becomes significantly more complex:

- **Unit tests** for each service
- **Integration tests** across service boundaries
- **Contract tests** to ensure API compatibility
- **End-to-end tests** through the entire system
- **Performance tests** under realistic load
- **Chaos tests** to verify resilience

Consider these challenges:
- How do you test interactions between 50 services?
- What if Service A changes its API? How do you know Service B won't break?
- How do you test the entire order flow without deploying everything?
- How do you verify the system works under production conditions?

This chapter explores:
- **The Test Pyramid**: Balancing different test types
- **Unit Testing**: Fast, isolated tests
- **Integration Testing**: Testing service interactions
- **Contract Testing**: Ensuring API compatibility
- **End-to-End Testing**: Full system tests
- **Testing in Production**: Observability-driven testing
- **Chaos Engineering**: Breaking things on purpose

By the end, you'll understand how to build a comprehensive testing strategy for microservices.

## The Test Pyramid for Microservices

### Traditional Test Pyramid

```
        ┌──────────┐
        │    E2E   │ ← Few (slow, brittle, expensive)
        └──────────┘
     ┌──────────────┐
     │ Integration  │ ← Some (moderate speed/cost)
     └──────────────┘
  ┌──────────────────┐
  │   Unit Tests     │ ← Many (fast, cheap, reliable)
  └──────────────────┘

Principles:
• More unit tests (fast feedback)
• Fewer integration tests (test interactions)
• Very few E2E tests (critical paths only)
```

### Microservices Test Pyramid

```
           ┌──────────┐
           │Production│ ← Monitoring, observability
           │ Testing  │   Feature flags, canary
           └──────────┘
        ┌──────────────┐
        │  End-to-End  │ ← Critical user journeys only
        └──────────────┘
     ┌──────────────────┐
     │  Contract Tests  │ ← Verify API contracts
     └──────────────────┘
  ┌───────────────────────┐
  │ Integration Tests     │ ← Service interactions
  │ (Component Tests)     │   with test doubles
  └───────────────────────┘
┌─────────────────────────────┐
│      Unit Tests             │ ← Business logic
│   (per microservice)        │   Fast, isolated
└─────────────────────────────┘

Key Addition: Contract Tests
• Prevent breaking changes
• Test consumer expectations
• Enable independent deployment
```

### Test Distribution Guidelines

```
Unit Tests:        70% of tests
Integration Tests: 20% of tests
Contract Tests:    5% of tests
E2E Tests:         5% of tests
Production Tests:  Ongoing monitoring

Why this distribution?
• Unit tests: Fast feedback (milliseconds)
• Integration tests: Catch interaction bugs
• Contract tests: Prevent breaking changes
• E2E tests: Verify critical paths only
• Production: Real user behavior
```

## Unit Testing

Test individual components in isolation.

### Characteristics

```
✓ Fast (milliseconds)
✓ Isolated (no external dependencies)
✓ Deterministic (same input → same output)
✓ Easy to write
✓ Easy to debug
✓ High coverage possible
```

### Example: Testing Business Logic

```go
// user_service/domain/user.go
package domain

import (
	"strings"
)

type User struct {
	Email string
	Name  string
	Age   int
}

// IsAdult checks if user is 18 or older
func (u *User) IsAdult() bool {
	return u.Age >= 18
}

// Validate validates user data, returns error message if invalid
func (u *User) Validate() *string {
	if u.Email == "" || !strings.Contains(u.Email, "@") {
		msg := "Invalid email address"
		return &msg
	}
	
	if u.Name == "" || len(u.Name) < 2 {
		msg := "Name must be at least 2 characters"
		return &msg
	}
	
	if u.Age < 0 || u.Age > 150 {
		msg := "Invalid age"
		return &msg
	}
	
	return nil
}

// tests/user_test.go
package domain_test

import (
	"testing"
	"user_service/domain"
)

func TestIsAdultReturnsTrueFor18AndOlder(t *testing.T) {
	user := domain.User{Email: "alice@example.com", Name: "Alice", Age: 18}
	if !user.IsAdult() {
		t.Error("Expected IsAdult() to return true for age 18")
	}
}

func TestIsAdultReturnsFalseForUnder18(t *testing.T) {
	user := domain.User{Email: "bob@example.com", Name: "Bob", Age: 17}
	if user.IsAdult() {
		t.Error("Expected IsAdult() to return false for age 17")
	}
}

func TestValidateRejectsInvalidEmail(t *testing.T) {
	user := domain.User{Email: "invalid-email", Name: "Alice", Age: 25}
	err := user.Validate()
	if err == nil || *err != "Invalid email address" {
		t.Errorf("Expected 'Invalid email address', got %v", err)
	}
}

func TestValidateRejectsShortName(t *testing.T) {
	user := domain.User{Email: "alice@example.com", Name: "A", Age: 25}
	err := user.Validate()
	if err == nil || *err != "Name must be at least 2 characters" {
		t.Errorf("Expected 'Name must be at least 2 characters', got %v", err)
	}
}

func TestValidateRejectsNegativeAge(t *testing.T) {
	user := domain.User{Email: "alice@example.com", Name: "Alice", Age: -5}
	err := user.Validate()
	if err == nil || *err != "Invalid age" {
		t.Errorf("Expected 'Invalid age', got %v", err)
	}
}

func TestValidateAcceptsValidUser(t *testing.T) {
	user := domain.User{Email: "alice@example.com", Name: "Alice", Age: 25}
	err := user.Validate()
	if err != nil {
		t.Errorf("Expected no error, got %v", err)
	}
}
```

```bash
# Run tests
go test ./tests/... -v

# With coverage
go test ./tests/... -cover -coverprofile=coverage.out
go tool cover -html=coverage.out
```

### Mocking External Dependencies

```go
// user_service/service.go
package service

import (
	"errors"
	"user_service/domain"
)

type Database interface {
	FindByEmail(email string) (*domain.User, error)
	Save(user *domain.User) (int, error)
}

type EmailService interface {
	SendWelcomeEmail(email, name string) error
}

type UserService struct {
	database     Database
	emailService EmailService
}

func NewUserService(db Database, emailSvc EmailService) *UserService {
	return &UserService{
		database:     db,
		emailService: emailSvc,
	}
}

// RegisterUser registers a new user
func (s *UserService) RegisterUser(email, name string, age int) (int, error) {
	// Create user
	user := &domain.User{Email: email, Name: name, Age: age}
	
	// Validate
	if err := user.Validate(); err != nil {
		return 0, errors.New(*err)
	}
	
	// Check if already exists
	existing, _ := s.database.FindByEmail(email)
	if existing != nil {
		return 0, errors.New("User already exists")
	}
	
	// Save to database
	userID, err := s.database.Save(user)
	if err != nil {
		return 0, err
	}
	
	// Send welcome email
	s.emailService.SendWelcomeEmail(email, name)
	
	return userID, nil
}

// tests/service_test.go
package service_test

import (
	"errors"
	"testing"
	"user_service/domain"
	"user_service/service"
)

// Mock Database
type MockDatabase struct {
	findByEmailFunc func(email string) (*domain.User, error)
	saveFunc        func(user *domain.User) (int, error)
	saveCalled      bool
	savedUser       *domain.User
}

func (m *MockDatabase) FindByEmail(email string) (*domain.User, error) {
	if m.findByEmailFunc != nil {
		return m.findByEmailFunc(email)
	}
	return nil, nil
}

func (m *MockDatabase) Save(user *domain.User) (int, error) {
	m.saveCalled = true
	m.savedUser = user
	if m.saveFunc != nil {
		return m.saveFunc(user)
	}
	return 0, nil
}

// Mock EmailService
type MockEmailService struct {
	sendWelcomeEmailFunc func(email, name string) error
	sendCalled           bool
	sentEmail            string
	sentName             string
}

func (m *MockEmailService) SendWelcomeEmail(email, name string) error {
	m.sendCalled = true
	m.sentEmail = email
	m.sentName = name
	if m.sendWelcomeEmailFunc != nil {
		return m.sendWelcomeEmailFunc(email, name)
	}
	return nil
}

func TestRegisterUserSavesToDatabase(t *testing.T) {
	// Arrange
	mockDB := &MockDatabase{
		findByEmailFunc: func(email string) (*domain.User, error) { return nil, nil },
		saveFunc:        func(user *domain.User) (int, error) { return 123, nil },
	}
	mockEmail := &MockEmailService{}
	svc := service.NewUserService(mockDB, mockEmail)
	
	// Act
	userID, err := svc.RegisterUser("alice@example.com", "Alice", 25)
	
	// Assert
	if err != nil {
		t.Errorf("Expected no error, got %v", err)
	}
	if userID != 123 {
		t.Errorf("Expected userID 123, got %d", userID)
	}
	if !mockDB.saveCalled {
		t.Error("Expected Save to be called")
	}
	if mockDB.savedUser.Email != "alice@example.com" {
		t.Errorf("Expected email alice@example.com, got %s", mockDB.savedUser.Email)
	}
}

func TestRegisterUserSendsWelcomeEmail(t *testing.T) {
	// Arrange
	mockDB := &MockDatabase{
		findByEmailFunc: func(email string) (*domain.User, error) { return nil, nil },
		saveFunc:        func(user *domain.User) (int, error) { return 123, nil },
	}
	mockEmail := &MockEmailService{}
	svc := service.NewUserService(mockDB, mockEmail)
	
	// Act
	svc.RegisterUser("alice@example.com", "Alice", 25)
	
	// Assert
	if !mockEmail.sendCalled {
		t.Error("Expected SendWelcomeEmail to be called")
	}
	if mockEmail.sentEmail != "alice@example.com" || mockEmail.sentName != "Alice" {
		t.Errorf("Expected email to alice@example.com/Alice, got %s/%s", 
			mockEmail.sentEmail, mockEmail.sentName)
	}
}

func TestRegisterUserRejectsDuplicateEmail(t *testing.T) {
	// Arrange
	existingUser := &domain.User{Email: "alice@example.com", Name: "Alice", Age: 25}
	mockDB := &MockDatabase{
		findByEmailFunc: func(email string) (*domain.User, error) { return existingUser, nil },
	}
	mockEmail := &MockEmailService{}
	svc := service.NewUserService(mockDB, mockEmail)
	
	// Act
	_, err := svc.RegisterUser("alice@example.com", "Alice", 25)
	
	// Assert
	if err == nil || err.Error() != "User already exists" {
		t.Errorf("Expected 'User already exists' error, got %v", err)
	}
	if mockDB.saveCalled {
		t.Error("Expected Save not to be called")
	}
	if mockEmail.sendCalled {
		t.Error("Expected SendWelcomeEmail not to be called")
	}
}

func TestRegisterUserRejectsInvalidData(t *testing.T) {
	// Arrange
	mockDB := &MockDatabase{}
	mockEmail := &MockEmailService{}
	svc := service.NewUserService(mockDB, mockEmail)
	
	// Act
	_, err := svc.RegisterUser("invalid-email", "Alice", 25)
	
	// Assert
	if err == nil || err.Error() != "Invalid email address" {
		t.Errorf("Expected 'Invalid email address' error, got %v", err)
	}
}
```

### Best Practices for Unit Tests

```
1. Test One Thing at a Time
   ✓ One assertion per test (ideally)
   ✓ Clear test name describes what's being tested

2. Arrange-Act-Assert Pattern
   # Arrange: Set up test data
   user = User(email="test@example.com", name="Test", age=25)
   
   # Act: Execute the code under test
   result = user.is_adult()
   
   # Assert: Verify the result
   assert result is True

3. Use Descriptive Test Names
   ✓ test_user_is_adult_when_age_18_or_older()
   ✗ test_user_age()

4. Mock External Dependencies
   • Database calls
   • External APIs
   • Email services
   • File system operations

5. Test Edge Cases
   • Boundary values (0, -1, maximum)
   • Empty inputs
   • Null/None values
   • Invalid data

6. Keep Tests Fast
   • Unit tests should run in milliseconds
   • No I/O operations
   • No network calls
   • No database access
```

## Integration Testing

Test interactions between services or components.

### Component Testing (In-Process Integration)

Test a service with real dependencies (database, cache) but in isolation from other services.

```go
// tests/integration/user_api_test.go
package integration_test

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"
	"net/http/httptest"
	"testing"
	"user_service/api"
	"user_service/database"
)

func setupTestApp(t *testing.T) (*api.App, func()) {
	// Create test app with test database
	app := api.NewApp("testing")
	
	// Initialize test database
	if err := database.InitDB(); err != nil {
		t.Fatalf("Failed to init test database: %v", err)
	}
	
	// Return cleanup function
	cleanup := func() {
		database.ClearDB()
	}
	
	return app, cleanup
}

func TestCreateUserReturns201(t *testing.T) {
	app, cleanup := setupTestApp(t)
	defer cleanup()
	
	// Arrange
	payload := map[string]interface{}{
		"email": "alice@example.com",
		"name":  "Alice",
		"age":   25,
	}
	body, _ := json.Marshal(payload)
	
	// Act
	req := httptest.NewRequest("POST", "/users", bytes.NewBuffer(body))
	req.Header.Set("Content-Type", "application/json")
	w := httptest.NewRecorder()
	app.ServeHTTP(w, req)
	
	// Assert
	if w.Code != http.StatusCreated {
		t.Errorf("Expected status 201, got %d", w.Code)
	}
	
	var result map[string]interface{}
	json.Unmarshal(w.Body.Bytes(), &result)
	
	if _, ok := result["id"]; !ok {
		t.Error("Expected 'id' in response")
	}
	if result["email"] != "alice@example.com" {
		t.Errorf("Expected email alice@example.com, got %v", result["email"])
	}
}

func TestCreateUserPersistsToDatabase(t *testing.T) {
	app, cleanup := setupTestApp(t)
	defer cleanup()
	
	// Arrange
	payload := map[string]interface{}{
		"email": "bob@example.com",
		"name":  "Bob",
		"age":   30,
	}
	body, _ := json.Marshal(payload)
	
	// Act
	req := httptest.NewRequest("POST", "/users", bytes.NewBuffer(body))
	req.Header.Set("Content-Type", "application/json")
	w := httptest.NewRecorder()
	app.ServeHTTP(w, req)
	
	// Assert - Verify in database
	var result map[string]interface{}
	json.Unmarshal(w.Body.Bytes(), &result)
	userID := int(result["id"].(float64))
	
	user, err := database.GetUser(userID)
	if err != nil {
		t.Errorf("Expected user in database, got error: %v", err)
	}
	if user.Email != "bob@example.com" {
		t.Errorf("Expected email bob@example.com, got %s", user.Email)
	}
}

func TestGetUserReturns404ForNonexistent(t *testing.T) {
	app, cleanup := setupTestApp(t)
	defer cleanup()
	
	// Act
	req := httptest.NewRequest("GET", "/users/99999", nil)
	w := httptest.NewRecorder()
	app.ServeHTTP(w, req)
	
	// Assert
	if w.Code != http.StatusNotFound {
		t.Errorf("Expected status 404, got %d", w.Code)
	}
}

func TestListUsersReturnsCreatedUsers(t *testing.T) {
	app, cleanup := setupTestApp(t)
	defer cleanup()
	
	// Arrange - Create users
	users := []map[string]interface{}{
		{"email": "alice@example.com", "name": "Alice", "age": 25},
		{"email": "bob@example.com", "name": "Bob", "age": 30},
	}
	
	for _, user := range users {
		body, _ := json.Marshal(user)
		req := httptest.NewRequest("POST", "/users", bytes.NewBuffer(body))
		req.Header.Set("Content-Type", "application/json")
		w := httptest.NewRecorder()
		app.ServeHTTP(w, req)
	}
	
	// Act
	req := httptest.NewRequest("GET", "/users", nil)
	w := httptest.NewRecorder()
	app.ServeHTTP(w, req)
	
	// Assert
	if w.Code != http.StatusOK {
		t.Errorf("Expected status 200, got %d", w.Code)
	}
	
	var result []map[string]interface{}
	json.Unmarshal(w.Body.Bytes(), &result)
	
	if len(result) != 2 {
		t.Errorf("Expected 2 users, got %d", len(result))
	}
	
	// Check emails exist
	emails := make(map[string]bool)
	for _, u := range result {
		emails[u["email"].(string)] = true
	}
	if !emails["alice@example.com"] || !emails["bob@example.com"] {
		t.Error("Expected both alice and bob emails in result")
	}
}
```

### Testing with Docker Compose

```yaml
# docker-compose.test.yml
version: '3.8'

services:
  user-service:
    build: .
    environment:
      - DATABASE_URL=postgres://test:test@test-db:5432/test
      - REDIS_URL=redis://test-redis:6379
    depends_on:
      - test-db
      - test-redis
    command: pytest tests/integration

  test-db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=test
      - POSTGRES_PASSWORD=test
      - POSTGRES_DB=test

  test-redis:
    image: redis:7-alpine
```

```bash
# Run integration tests
docker-compose -f docker-compose.test.yml up --abort-on-container-exit

# Or use testcontainers in go
```

### Testcontainers Example

```go
// tests/integration/testcontainers_test.go
package integration_test

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"net/http/httptest"
	"testing"
	"time"
	"user_service/api"
	"user_service/database"

	"github.com/testcontainers/testcontainers-go"
	"github.com/testcontainers/testcontainers-go/modules/postgres"
	"github.com/testcontainers/testcontainers-go/modules/redis"
)

func TestUserCreationWithRealDatabase(t *testing.T) {
	ctx := context.Background()
	
	// Start PostgreSQL container
	postgresContainer, err := postgres.RunContainer(ctx,
		testcontainers.WithImage("postgres:15-alpine"),
		postgres.WithDatabase("test"),
		postgres.WithUsername("test"),
		postgres.WithPassword("test"),
	)
	if err != nil {
		t.Fatalf("Failed to start postgres container: %v", err)
	}
	defer postgresContainer.Terminate(ctx)
	
	// Start Redis container
	redisContainer, err := redis.RunContainer(ctx,
		testcontainers.WithImage("redis:7-alpine"),
	)
	if err != nil {
		t.Fatalf("Failed to start redis container: %v", err)
	}
	defer redisContainer.Terminate(ctx)
	
	// Get connection strings
	postgresConn, err := postgresContainer.ConnectionString(ctx)
	if err != nil {
		t.Fatalf("Failed to get postgres connection: %v", err)
	}
	
	redisHost, err := redisContainer.Host(ctx)
	if err != nil {
		t.Fatalf("Failed to get redis host: %v", err)
	}
	redisPort, err := redisContainer.MappedPort(ctx, "6379")
	if err != nil {
		t.Fatalf("Failed to get redis port: %v", err)
	}
	redisURL := fmt.Sprintf("redis://%s:%s", redisHost, redisPort.Port())
	
	// Create app with test containers
	config := map[string]string{
		"DATABASE_URL": postgresConn,
		"REDIS_URL":    redisURL,
	}
	app := api.NewAppWithConfig(config)
	
	// Initialize database
	if err := database.InitDB(); err != nil {
		t.Fatalf("Failed to init database: %v", err)
	}
	defer database.ClearDB()
	
	// Wait for containers to be ready
	time.Sleep(2 * time.Second)
	
	// Test user creation
	payload := map[string]interface{}{
		"email": "test@example.com",
		"name":  "Test",
		"age":   25,
	}
	body, _ := json.Marshal(payload)
	
	req := httptest.NewRequest("POST", "/users", bytes.NewBuffer(body))
	req.Header.Set("Content-Type", "application/json")
	w := httptest.NewRecorder()
	app.ServeHTTP(w, req)
	
	if w.Code != http.StatusCreated {
		t.Errorf("Expected status 201, got %d", w.Code)
	}
}
```

## Contract Testing

**Contract testing** ensures that services meet the expectations of their consumers.

### The Problem

```
Producer-Consumer Scenario:

┌─────────────────┐          ┌─────────────────┐
│  User Service   │          │ Order Service   │
│  (Producer)     │          │  (Consumer)     │
└────────┬────────┘          └────────┬────────┘
         │                            │
         │  GET /users/{id}           │
         │  Response: {               │
         │    "id": 123,              │
         │    "email": "...",         │
         │    "name": "..."           │
         │  }                         │
         │◄───────────────────────────┘

Problem:
User Service changes response (adds field, removes field)
Order Service breaks in production!

How do we prevent this?
→ Contract Testing!
```

### Consumer-Driven Contracts (Pact)

**Pact** is a popular contract testing framework.

#### Consumer Side (Order Service)

```go
// order-service/tests/contract/user_service_contract_test.go
package contract_test

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"testing"

	"github.com/pact-foundation/pact-go/v2/consumer"
	"github.com/pact-foundation/pact-go/v2/matchers"
)

func TestGetUserContract(t *testing.T) {
	// Define expected response
	expectedUser := map[string]interface{}{
		"id":    123,
		"email": "alice@example.com",
		"name":  "Alice",
	}
	
	// Create Pact
	mockProvider, err := consumer.NewV2Pact(consumer.MockHTTPProviderConfig{
		Consumer: "OrderService",
		Provider: "UserService",
		Host:     "127.0.0.1",
	})
	if err != nil {
		t.Fatalf("Failed to create pact: %v", err)
	}
	
	// Define interaction
	err = mockProvider.AddInteraction().
		Given("user 123 exists").
		UponReceiving("a request for user 123").
		WithRequest("GET", "/users/123").
		WillRespondWith(200).
		WithJSONBody(expectedUser).
		ExecuteTest(t, func(config consumer.MockServerConfig) error {
			// Call User Service through Pact mock
			url := fmt.Sprintf("http://%s:%d/users/123", config.Host, config.Port)
			resp, err := http.Get(url)
			if err != nil {
				return fmt.Errorf("failed to call mock service: %v", err)
			}
			defer resp.Body.Close()
			
			// Verify status code
			if resp.StatusCode != 200 {
				return fmt.Errorf("expected status 200, got %d", resp.StatusCode)
			}
			
			// Parse response
			body, _ := io.ReadAll(resp.Body)
			var user map[string]interface{}
			if err := json.Unmarshal(body, &user); err != nil {
				return fmt.Errorf("failed to parse response: %v", err)
			}
			
			// Verify response content
			if user["id"].(float64) != 123 {
				return fmt.Errorf("expected id 123, got %v", user["id"])
			}
			if user["email"] != "alice@example.com" {
				return fmt.Errorf("expected email alice@example.com, got %v", user["email"])
			}
			if user["name"] != "Alice" {
				return fmt.Errorf("expected name Alice, got %v", user["name"])
			}
			
			return nil
		})
	
	if err != nil {
		t.Fatalf("Test failed: %v", err)
	}
	
	// Write pact file
	if err := mockProvider.WritePactFiles(); err != nil {
		t.Fatalf("Failed to write pact file: %v", err)
	}
}

// This generates a contract file: pacts/OrderService-UserService.json
```

**Generated Contract:**

```json
{
  "consumer": {
    "name": "OrderService"
  },
  "provider": {
    "name": "UserService"
  },
  "interactions": [
    {
      "description": "a request for user 123",
      "providerState": "user 123 exists",
      "request": {
        "method": "GET",
        "path": "/users/123"
      },
      "response": {
        "status": 200,
        "body": {
          "id": 123,
          "email": "alice@example.com",
          "name": "Alice"
        }
      }
    }
  ]
}
```

#### Provider Side (User Service)

```go
// user-service/tests/contract/verify_contracts_test.go
package contract_test

import (
	"fmt"
	"net/http"
	"testing"
	"user_service/api"
	"user_service/database"

	"github.com/pact-foundation/pact-go/v2/provider"
)

func TestUserServiceHonorsContracts(t *testing.T) {
	// Start the user service
	app := api.NewApp("testing")
	server := &http.Server{
		Addr:    ":8000",
		Handler: app,
	}
	
	// Start server in background
	go func() {
		server.ListenAndServe()
	}()
	defer server.Close()
	
	// Verify contracts
	verifier := provider.NewVerifier()
	
	err := verifier.VerifyProvider(t, provider.VerifyRequest{
		ProviderBaseURL:            "http://localhost:8000",
		Provider:                   "UserService",
		PactFiles:                  []string{"./pacts/OrderService-UserService.json"},
		StateHandlers:              stateHandlers,
		BeforeEach:                 func() error { return database.ClearDB() },
	})
	
	if err != nil {
		t.Fatalf("Contract verification failed: %v", err)
	}
}

// State handlers for setting up test data
var stateHandlers = provider.StateHandlers{
	"user 123 exists": func(setup bool, state provider.State) (provider.StateResponse, error) {
		if setup {
			// Create test user
			user := &database.User{
				ID:    123,
				Email: "alice@example.com",
				Name:  "Alice",
			}
			if err := database.CreateTestUser(user); err != nil {
				return nil, fmt.Errorf("failed to create test user: %v", err)
			}
			return provider.StateResponse{"result": "success"}, nil
		}
		// Teardown
		return provider.StateResponse{"result": "teardown"}, nil
	},
}
```

**Provider States Setup (HTTP endpoint):**

```go
// user-service/api/pact_states.go
package api

import (
	"encoding/json"
	"net/http"
	"user_service/database"
)

type StateRequest struct {
	State  string                 `json:"state"`
	Params map[string]interface{} `json:"params"`
}

type StateResponse struct {
	Result string `json:"result"`
}

// ProviderStatesHandler sets up provider state for contract testing
func (a *App) ProviderStatesHandler(w http.ResponseWriter, r *http.Request) {
	var req StateRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		http.Error(w, "Invalid request", http.StatusBadRequest)
		return
	}
	
	switch req.State {
	case "user 123 exists":
		// Create test data
		user := &database.User{
			ID:    123,
			Email: "alice@example.com",
			Name:  "Alice",
		}
		if err := database.CreateTestUser(user); err != nil {
			http.Error(w, "Failed to create test user", http.StatusInternalServerError)
			return
		}
		
		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(StateResponse{Result: "success"})
		
	default:
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(StateResponse{Result: "unknown state"})
	}
}

// Register route in app initialization:
// app.HandleFunc("/_pact/provider_states", app.ProviderStatesHandler).Methods("POST")
```

### Contract Testing Workflow

```
1. Consumer defines expectations (Pact tests)
   └─ Generates contract file

2. Contract published to Pact Broker
   └─ Centralized contract registry

3. Provider verifies contracts
   ├─ Downloads contracts from broker
   ├─ Runs provider against contracts
   └─ Publishes verification results

4. CI/CD checks contracts
   ├─ Consumer can't deploy if contracts invalid
   └─ Provider can't deploy if breaks existing contracts

┌──────────────────────────────────────────────────┐
│           Pact Broker                            │
│  (Central contract registry)                     │
└────────┬────────────────────────────┬────────────┘
         │                            │
    Publish                      Download
    Contract                     Contract
         │                            │
┌────────▼─────────┐        ┌─────────▼──────────┐
│ Order Service    │        │  User Service      │
│ (Consumer)       │        │  (Provider)        │
│                  │        │                    │
│ Defines contract │        │ Verifies contract  │
└──────────────────┘        └────────────────────┘
```

### Benefits of Contract Testing

```
✓ Catch breaking changes early
✓ Enable independent deployment
✓ Documentation (contracts show API usage)
✓ Faster than E2E tests
✓ Test consumer's actual needs
✓ Prevent producer-consumer mismatch

Without Contract Tests:
• Producer changes API
• Consumers break in production
• Requires coordinated deployments

With Contract Tests:
• Producer can't break contracts
• Consumers verify their expectations
• Safe, independent deployments
```

## End-to-End (E2E) Testing

Test entire system from user perspective.

### When to Use E2E Tests

```
Use E2E tests for:
✓ Critical user journeys (checkout, registration)
✓ Cross-service workflows
✓ Key business processes

Don't use E2E tests for:
✗ Every feature
✗ Edge cases (use unit tests)
✗ Error handling (use integration tests)

Why?
• Slow (minutes)
• Brittle (many dependencies)
• Hard to debug
• Expensive to maintain
```

### Example: E2E Test for Order Flow

```go
// tests/e2e/order_flow_test.go
package e2e_test

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"testing"
	"time"
)

const BASE_URL = "http://localhost:8080" // API Gateway

func TestCompleteOrderFlow(t *testing.T) {
	/*
		Test: User registers → Adds product to cart → Places order

		Services involved:
		- User Service
		- Product Service
		- Cart Service
		- Order Service
		- Payment Service
		- Notification Service
	*/

	client := &http.Client{Timeout: 30 * time.Second}

	// Step 1: Register user
	registerPayload := map[string]string{
		"email":    "test@example.com",
		"name":     "Test User",
		"password": "password123",
	}
	registerBody, _ := json.Marshal(registerPayload)
	registerResp, err := client.Post(BASE_URL+"/users/register", "application/json", bytes.NewBuffer(registerBody))
	if err != nil {
		t.Fatalf("Failed to register user: %v", err)
	}
	defer registerResp.Body.Close()

	if registerResp.StatusCode != http.StatusCreated {
		t.Fatalf("Expected status 201, got %d", registerResp.StatusCode)
	}

	var registerResult map[string]interface{}
	json.NewDecoder(registerResp.Body).Decode(&registerResult)
	userID := registerResult["id"]

	// Step 2: Login
	loginPayload := map[string]string{
		"email":    "test@example.com",
		"password": "password123",
	}
	loginBody, _ := json.Marshal(loginPayload)
	loginResp, err := client.Post(BASE_URL+"/auth/login", "application/json", bytes.NewBuffer(loginBody))
	if err != nil {
		t.Fatalf("Failed to login: %v", err)
	}
	defer loginResp.Body.Close()

	if loginResp.StatusCode != http.StatusOK {
		t.Fatalf("Expected status 200, got %d", loginResp.StatusCode)
	}

	var loginResult map[string]interface{}
	json.NewDecoder(loginResp.Body).Decode(&loginResult)
	token := loginResult["token"].(string)

	// Step 3: Browse products
	productsReq, _ := http.NewRequest("GET", BASE_URL+"/products", nil)
	productsReq.Header.Set("Authorization", "Bearer "+token)
	productsResp, err := client.Do(productsReq)
	if err != nil {
		t.Fatalf("Failed to get products: %v", err)
	}
	defer productsResp.Body.Close()

	if productsResp.StatusCode != http.StatusOK {
		t.Fatalf("Expected status 200, got %d", productsResp.StatusCode)
	}

	var products []map[string]interface{}
	json.NewDecoder(productsResp.Body).Decode(&products)

	if len(products) == 0 {
		t.Fatal("Expected at least one product")
	}

	productID := products[0]["id"]

	// Step 4: Add product to cart
	cartPayload := map[string]interface{}{
		"product_id": productID,
		"quantity":   2,
	}
	cartBody, _ := json.Marshal(cartPayload)
	cartReq, _ := http.NewRequest("POST", BASE_URL+"/cart/items", bytes.NewBuffer(cartBody))
	cartReq.Header.Set("Authorization", "Bearer "+token)
	cartReq.Header.Set("Content-Type", "application/json")
	cartResp, err := client.Do(cartReq)
	if err != nil {
		t.Fatalf("Failed to add to cart: %v", err)
	}
	defer cartResp.Body.Close()

	if cartResp.StatusCode != http.StatusCreated {
		t.Fatalf("Expected status 201, got %d", cartResp.StatusCode)
	}

	// Step 5: View cart
	cartViewReq, _ := http.NewRequest("GET", BASE_URL+"/cart", nil)
	cartViewReq.Header.Set("Authorization", "Bearer "+token)
	cartViewResp, err := client.Do(cartViewReq)
	if err != nil {
		t.Fatalf("Failed to view cart: %v", err)
	}
	defer cartViewResp.Body.Close()

	if cartViewResp.StatusCode != http.StatusOK {
		t.Fatalf("Expected status 200, got %d", cartViewResp.StatusCode)
	}

	var cart map[string]interface{}
	json.NewDecoder(cartViewResp.Body).Decode(&cart)
	items := cart["items"].([]interface{})

	if len(items) != 1 {
		t.Fatalf("Expected 1 item in cart, got %d", len(items))
	}

	// Step 6: Place order
	orderPayload := map[string]string{
		"payment_method":    "credit_card",
		"shipping_address": "123 Main St",
	}
	orderBody, _ := json.Marshal(orderPayload)
	orderReq, _ := http.NewRequest("POST", BASE_URL+"/orders", bytes.NewBuffer(orderBody))
	orderReq.Header.Set("Authorization", "Bearer "+token)
	orderReq.Header.Set("Content-Type", "application/json")
	orderResp, err := client.Do(orderReq)
	if err != nil {
		t.Fatalf("Failed to place order: %v", err)
	}
	defer orderResp.Body.Close()

	if orderResp.StatusCode != http.StatusCreated {
		t.Fatalf("Expected status 201, got %d", orderResp.StatusCode)
	}

	var orderResult map[string]interface{}
	json.NewDecoder(orderResp.Body).Decode(&orderResult)
	orderID := orderResult["id"]

	// Step 7: Verify order status
	orderStatusReq, _ := http.NewRequest("GET", fmt.Sprintf("%s/orders/%v", BASE_URL, orderID), nil)
	orderStatusReq.Header.Set("Authorization", "Bearer "+token)
	orderStatusResp, err := client.Do(orderStatusReq)
	if err != nil {
		t.Fatalf("Failed to get order status: %v", err)
	}
	defer orderStatusResp.Body.Close()

	if orderStatusResp.StatusCode != http.StatusOK {
		t.Fatalf("Expected status 200, got %d", orderStatusResp.StatusCode)
	}

	var order map[string]interface{}
	json.NewDecoder(orderStatusResp.Body).Decode(&order)
	status := order["status"].(string)

	validStatuses := []string{"pending", "processing", "confirmed"}
	if !contains(validStatuses, status) {
		t.Fatalf("Expected status in %v, got %s", validStatuses, status)
	}

	// Step 8: Wait for order processing (with timeout)
	for i := 0; i < 10; i++ { // Wait up to 10 seconds
		statusReq, _ := http.NewRequest("GET", fmt.Sprintf("%s/orders/%v", BASE_URL, orderID), nil)
		statusReq.Header.Set("Authorization", "Bearer "+token)
		statusResp, err := client.Do(statusReq)
		if err != nil {
			time.Sleep(1 * time.Second)
			continue
		}

		var statusResult map[string]interface{}
		json.NewDecoder(statusResp.Body).Decode(&statusResult)
		statusResp.Body.Close()

		status = statusResult["status"].(string)
		if status == "confirmed" {
			break
		}
		time.Sleep(1 * time.Second)
	}

	if status != "confirmed" {
		t.Fatalf("Order not confirmed after 10s, status: %s", status)
	}

	t.Log("✓ Complete order flow successful!")
}

func contains(slice []string, item string) bool {
	for _, s := range slice {
		if s == item {
			return true
		}
	}
	return false
}
```

### Running E2E Tests

```bash
# 1. Start all services
docker-compose up -d

# 2. Wait for services to be ready
./scripts/wait-for-services.sh

# 3. Run E2E tests
pytest tests/e2e/ -v

# 4. Cleanup
docker-compose down
```

### E2E Test Best Practices

```
1. Keep Them Few
   • 5-10 critical paths
   • Not comprehensive coverage

2. Make Them Fast (as possible)
   • Run in parallel
   • Use data seeding (not UI interaction)
   • Skip unnecessary waits

3. Make Them Reliable
   • Use retries for flaky steps
   • Wait for conditions (not fixed sleeps)
   • Reset state between tests

4. Run on Staging
   • Not on local dev environment
   • Production-like setup

5. Monitor Test Results
   • Track flakiness
   • Alert on failures
   • Keep test environment stable
```

## Testing in Production

**"Testing in production"** doesn't mean skipping tests—it means validating behavior with real users and real data.

### Monitoring as Testing

```go
// Continuous validation in production

package api

import (
	"encoding/json"
	"log"
	"net/http"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var (
	// Metrics
	orderCreated = promauto.NewCounter(prometheus.CounterOpts{
		Name: "orders_created_total",
		Help: "Total orders created",
	})

	orderFailed = promauto.NewCounter(prometheus.CounterOpts{
		Name: "orders_failed_total",
		Help: "Total orders failed",
	})

	orderDuration = promauto.NewHistogram(prometheus.HistogramOpts{
		Name:    "order_duration_seconds",
		Help:    "Order creation duration",
		Buckets: prometheus.DefBuckets,
	})
)

func (a *App) CreateOrderHandler(w http.ResponseWriter, r *http.Request) {
	start := time.Now()
	defer func() {
		duration := time.Since(start).Seconds()
		orderDuration.Observe(duration)
	}()

	var req OrderRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		orderFailed.Inc()
		http.Error(w, "Invalid request", http.StatusBadRequest)
		return
	}

	// Create order logic
	order, err := a.createOrderLogic(&req)
	if err != nil {
		orderFailed.Inc()
		log.Printf("Order creation failed: %v", err)
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusInternalServerError)
		json.NewEncoder(w).Encode(map[string]string{"error": err.Error()})
		return
	}

	orderCreated.Inc()
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(order)
}

// Alert if failure rate > 1%
// Alert if duration p95 > 2 seconds
```

### Synthetic Monitoring

```go
// Automated checks simulating user behavior

package monitoring

import (
	"fmt"
	"log"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var (
	syntheticCheckSuccess = promauto.NewGauge(prometheus.GaugeOpts{
		Name: "synthetic_check_order_flow_success",
		Help: "Synthetic check success (1) or failure (0)",
	})

	syntheticCheckDuration = promauto.NewGauge(prometheus.GaugeOpts{
		Name: "synthetic_check_order_flow_duration",
		Help: "Synthetic check duration in seconds",
	})
)

// SyntheticCheckOrderFlow runs every 5 minutes in production
// Simulates real user creating order
func SyntheticCheckOrderFlow() {
	start := time.Now()

	defer func() {
		if r := recover(); r != nil {
			syntheticCheckSuccess.Set(0)
			alert(fmt.Sprintf("Synthetic check panicked: %v", r))
		}
	}()

	if err := runOrderFlowCheck(); err != nil {
		// Report failure
		syntheticCheckSuccess.Set(0)
		alert(fmt.Sprintf("Synthetic check failed: %v", err))
		return
	}

	// Report success
	duration := time.Since(start).Seconds()
	syntheticCheckSuccess.Set(1)
	syntheticCheckDuration.Set(duration)
}

func runOrderFlowCheck() error {
	// Login
	token, err := loginTestUser()
	if err != nil {
		return fmt.Errorf("login failed: %w", err)
	}

	// Add to cart
	if err := addToCart(token, "test-product"); err != nil {
		return fmt.Errorf("add to cart failed: %w", err)
	}

	// Place order
	order, err := placeOrder(token)
	if err != nil {
		return fmt.Errorf("place order failed: %w", err)
	}

	// Verify order created
	if order.Status != "confirmed" {
		return fmt.Errorf("order not confirmed, status: %s", order.Status)
	}

	return nil
}

func loginTestUser() (string, error) {
	// Implementation for test user login
	return "test-token", nil
}

func addToCart(token, productID string) error {
	// Implementation for adding to cart
	return nil
}

func placeOrder(token string) (*Order, error) {
	// Implementation for placing order
	return &Order{Status: "confirmed"}, nil
}

func alert(message string) {
	log.Printf("ALERT: %s", message)
	// Send to alerting system (PagerDuty, Slack, etc.)
}

// RunSyntheticChecks starts the synthetic check scheduler
func RunSyntheticChecks() {
	ticker := time.NewTicker(5 * time.Minute)
	defer ticker.Stop()

	// Run immediately on start
	SyntheticCheckOrderFlow()

	for range ticker.C {
		SyntheticCheckOrderFlow()
	}
}

type Order struct {
	ID     string
	Status string
}
```

### Feature Flags for Testing

```go
// Gradual rollout with feature flags

package api

import (
	"encoding/json"
	"net/http"
)

type FeatureFlags interface {
	IsEnabled(flagName string, userID string) bool
}

type App struct {
	featureFlags FeatureFlags
	// other fields...
}

func (a *App) ListUsersHandler(w http.ResponseWriter, r *http.Request) {
	currentUser := getCurrentUser(r)

	// New implementation behind feature flag
	if a.featureFlags.IsEnabled("new_user_list", currentUser.ID) {
		a.newUserListImplementation(w, r)
	} else {
		a.oldUserListImplementation(w, r)
	}
}

func (a *App) newUserListImplementation(w http.ResponseWriter, r *http.Request) {
	// New optimized user list implementation
	users := a.getUsersOptimized()
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(users)
}

func (a *App) oldUserListImplementation(w http.ResponseWriter, r *http.Request) {
	// Legacy user list implementation
	users := a.getUsersLegacy()
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(users)
}

func getCurrentUser(r *http.Request) *User {
	// Extract current user from request context
	return &User{ID: "user-123"}
}

func (a *App) getUsersOptimized() []User {
	return []User{} // New implementation
}

func (a *App) getUsersLegacy() []User {
	return []User{} // Old implementation
}

type User struct {
	ID    string
	Email string
	Name  string
}

// Rollout plan:
// Week 1: 1% of users (monitor metrics)
// Week 2: 10% of users
// Week 3: 50% of users
// Week 4: 100% of users
```

### Canary Analysis

```go
// Compare canary vs stable metrics

package deployment

import (
	"fmt"
	"time"
)

type Metrics struct {
	ErrorRate      float64
	P95Latency     float64
	ConversionRate float64
}

// AnalyzeCanary compares metrics between canary and stable versions
func AnalyzeCanary(canaryVersion, stableVersion string, durationMinutes int) bool {
	// Get metrics for both versions
	canaryMetrics := getMetrics(canaryVersion, durationMinutes)
	stableMetrics := getMetrics(stableVersion, durationMinutes)

	// Compare error rates
	if canaryMetrics.ErrorRate > stableMetrics.ErrorRate*1.5 {
		alert("Canary error rate 50% higher than stable!")
		return false
	}

	// Compare latency
	if canaryMetrics.P95Latency > stableMetrics.P95Latency*1.2 {
		alert("Canary latency 20% higher than stable!")
		return false
	}

	// Compare business metrics
	if canaryMetrics.ConversionRate < stableMetrics.ConversionRate*0.95 {
		alert("Canary conversion rate 5% lower than stable!")
		return false
	}

	return true
}

func getMetrics(version string, durationMinutes int) Metrics {
	// Query monitoring system for metrics
	// This would typically query Prometheus, Datadog, etc.
	return Metrics{
		ErrorRate:      0.01,  // 1% error rate
		P95Latency:     0.150, // 150ms
		ConversionRate: 0.25,  // 25% conversion
	}
}

func alert(message string) {
	fmt.Printf("ALERT: %s\n", message)
	// Send to alerting system (PagerDuty, Slack, etc.)
}

func promoteCanaryToProduction(version string) {
	fmt.Printf("Promoting canary %s to production\n", version)
	// Implementation to promote canary
}

func rollbackCanary(version string) {
	fmt.Printf("Rolling back canary %s\n", version)
	// Implementation to rollback canary
}

// DeployWithCanaryAnalysis performs canary deployment with automatic analysis
func DeployWithCanaryAnalysis(newVersion, oldVersion string) error {
	// Deploy canary with 10% traffic
	fmt.Printf("Deploying canary %s with 10%% traffic\n", newVersion)

	// Wait for metrics to stabilize
	time.Sleep(5 * time.Minute)

	// Analyze canary health
	if AnalyzeCanary(newVersion, oldVersion, 30) {
		// Canary healthy, promote to 100%
		promoteCanaryToProduction(newVersion)
		return nil
	}

	// Canary unhealthy, rollback
	rollbackCanary(newVersion)
	return fmt.Errorf("canary deployment failed health checks")
}
```

## Chaos Engineering

**Chaos Engineering**: Deliberately inject failures to verify system resilience.

### Principles

```
1. Build a hypothesis
   "If payment service fails, order creation should gracefully degrade"

2. Inject failure
   Shutdown payment service

3. Observe behavior
   Does system handle it gracefully?

4. Learn and improve
   Add circuit breakers, retries, fallbacks
```

### Example: Chaos Tests

```go
// tests/chaos/service_failure_test.go
package chaos_test

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"
	"os/exec"
	"strings"
	"testing"
	"time"
)

const BASE_URL = "http://localhost:8080"

func TestSystemResilientToPaymentServiceFailure(t *testing.T) {
	/*
		Test: Order creation should fail gracefully when payment service is down
	*/

	client := &http.Client{Timeout: 10 * time.Second}

	// Step 1: Normal operation
	order := createOrderViaAPI(t, client)
	if order["status"] != "confirmed" {
		t.Fatalf("Expected confirmed status, got %v", order["status"])
	}

	// Step 2: Kill payment service
	cmd := exec.Command("docker", "stop", "payment-service")
	if err := cmd.Run(); err != nil {
		t.Fatalf("Failed to stop payment service: %v", err)
	}

	defer func() {
		// Step 6: Restart service
		cmd := exec.Command("docker", "start", "payment-service")
		if err := cmd.Run(); err != nil {
			t.Logf("Failed to restart payment service: %v", err)
		}
		time.Sleep(5 * time.Second) // Wait for service to be ready
	}()

	// Wait for service to be down
	time.Sleep(2 * time.Second)

	// Step 3: Try to create order
	payload := map[string]interface{}{
		"items": []map[string]interface{}{
			{"product_id": 1, "quantity": 1},
		},
		"payment_method": "credit_card",
	}
	body, _ := json.Marshal(payload)

	req, _ := http.NewRequest("POST", BASE_URL+"/orders", bytes.NewBuffer(body))
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", "Bearer "+getAuthToken(t))

	resp, err := client.Do(req)
	if err != nil {
		t.Fatalf("Failed to make request: %v", err)
	}
	defer resp.Body.Close()

	// Step 4: Verify graceful degradation
	if resp.StatusCode != http.StatusServiceUnavailable {
		t.Errorf("Expected status 503, got %d", resp.StatusCode)
	}

	var errorResp map[string]string
	json.NewDecoder(resp.Body).Decode(&errorResp)

	if !strings.Contains(strings.ToLower(errorResp["message"]), "payment service unavailable") {
		t.Errorf("Expected 'payment service unavailable' in message, got: %v", errorResp["message"])
	}

	// Step 5: Verify circuit breaker activated
	cbResp, err := client.Get(BASE_URL + "/health/circuit-breakers")
	if err != nil {
		t.Fatalf("Failed to get circuit breaker status: %v", err)
	}
	defer cbResp.Body.Close()

	var cbStatus map[string]string
	json.NewDecoder(cbResp.Body).Decode(&cbStatus)

	if cbStatus["payment-service"] != "open" {
		t.Errorf("Expected circuit breaker 'open', got %v", cbStatus["payment-service"])
	}
}

func TestSystemHandlesDatabaseLatency(t *testing.T) {
	/*
		Test: System should timeout and fail gracefully on slow database
	*/

	// Inject latency (using toxiproxy or similar)
	injectLatency("user-db", 5000)
	defer removeLatency("user-db")

	client := &http.Client{Timeout: 3 * time.Second}

	resp, err := client.Get(BASE_URL + "/users/123")
	if err != nil {
		// Timeout is expected
		if !strings.Contains(err.Error(), "timeout") {
			t.Fatalf("Expected timeout error, got: %v", err)
		}
		return
	}
	defer resp.Body.Close()

	// Should timeout gracefully with appropriate status
	validStatuses := []int{http.StatusRequestTimeout, http.StatusGatewayTimeout}
	if !containsInt(validStatuses, resp.StatusCode) {
		t.Errorf("Expected status %v, got %d", validStatuses, resp.StatusCode)
	}
}

func createOrderViaAPI(t *testing.T, client *http.Client) map[string]interface{} {
	payload := map[string]interface{}{
		"items": []map[string]interface{}{
			{"product_id": 1, "quantity": 1},
		},
		"payment_method": "credit_card",
	}
	body, _ := json.Marshal(payload)

	req, _ := http.NewRequest("POST", BASE_URL+"/orders", bytes.NewBuffer(body))
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("Authorization", "Bearer "+getAuthToken(t))

	resp, err := client.Do(req)
	if err != nil {
		t.Fatalf("Failed to create order: %v", err)
	}
	defer resp.Body.Close()

	var order map[string]interface{}
	json.NewDecoder(resp.Body).Decode(&order)
	return order
}

func getAuthToken(t *testing.T) string {
	return "test-auth-token"
}

func injectLatency(service string, delayMs int) {
	// Implementation would use toxiproxy or similar
	fmt.Printf("Injecting %dms latency to %s\n", delayMs, service)
}

func removeLatency(service string) {
	fmt.Printf("Removing latency from %s\n", service)
}

func containsInt(slice []int, item int) bool {
	for _, s := range slice {
		if s == item {
			return true
		}
	}
	return false
}
```

### Chaos Tools

```
Netflix Chaos Monkey:
• Randomly terminates instances
• Verifies auto-scaling and failover

Chaos Mesh (Kubernetes):
• Network delays
• Pod failures
• Disk failures
• CPU/Memory stress

Gremlin:
• Managed chaos engineering platform
• Schedule chaos experiments
• Safe rollback mechanisms

Toxiproxy:
• Proxy for simulating network issues
• Latency, timeouts, connection failures
```

### Chaos Engineering in Production

```yaml
# chaos-experiment.yaml (Chaos Mesh)
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: pod-failure-test
spec:
  action: pod-failure
  mode: one
  selector:
    namespaces:
      - production
    labelSelectors:
      app: payment-service
  duration: "30s"
  scheduler:
    cron: "@every 24h"  # Run daily

# This kills one payment-service pod every day
# Verifies system recovers automatically
```

## Performance Testing

Test system behavior under load.

### Load Testing Example

```go
// load_test.go (using vegeta - a Go load testing tool)
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"math/rand"
	"net/http"
	"time"

	vegeta "github.com/tsenart/vegeta/v12/lib"
)

const BASE_URL = "http://localhost:8080"

type LoadTestUser struct {
	token   string
	client  *http.Client
}

// NewLoadTestUser creates a new user and logs in
func NewLoadTestUser() (*LoadTestUser, error) {
	client := &http.Client{Timeout: 30 * time.Second}
	
	// Login to get token
	loginPayload := map[string]string{
		"email":    "test@example.com",
		"password": "password123",
	}
	body, _ := json.Marshal(loginPayload)
	
	resp, err := client.Post(BASE_URL+"/auth/login", "application/json", bytes.NewBuffer(body))
	if err != nil {
		return nil, fmt.Errorf("login failed: %w", err)
	}
	defer resp.Body.Close()
	
	var result map[string]interface{}
	json.NewDecoder(resp.Body).Decode(&result)
	token := result["token"].(string)
	
	return &LoadTestUser{
		token:  token,
		client: client,
	}, nil
}

// OrderFlowTargeter creates weighted targets for load testing
// 3x view_products, 2x view_product_detail, 1x create_order
func OrderFlowTargeter(user *LoadTestUser) vegeta.Targeter {
	return func(t *vegeta.Target) error {
		// Weighted random selection
		r := rand.Intn(6) // 0-5
		
		if r < 3 { // 3/6 = 50% - view products
			t.Method = "GET"
			t.URL = BASE_URL + "/products"
		} else if r < 5 { // 2/6 = 33% - view product detail
			t.Method = "GET"
			t.URL = BASE_URL + "/products/1"
		} else { // 1/6 = 17% - create order
			t.Method = "POST"
			t.URL = BASE_URL + "/orders"
			orderPayload := map[string]interface{}{
				"items": []map[string]interface{}{
					{"product_id": 1, "quantity": 1},
				},
				"payment_method": "credit_card",
			}
			body, _ := json.Marshal(orderPayload)
			t.Body = body
		}
		
		// Add authorization header
		t.Header = http.Header{
			"Authorization": []string{"Bearer " + user.token},
			"Content-Type":  []string{"application/json"},
		}
		
		return nil
	}
}

func main() {
	// Create test user
	user, err := NewLoadTestUser()
	if err != nil {
		fmt.Printf("Failed to create user: %v\n", err)
		return
	}
	
	// Configure attack
	rate := vegeta.Rate{Freq: 10, Per: time.Second} // 10 requests/second
	duration := 5 * time.Minute                      // Run for 5 minutes
	targeter := OrderFlowTargeter(user)
	attacker := vegeta.NewAttacker()
	
	// Run attack
	var metrics vegeta.Metrics
	for res := range attacker.Attack(targeter, rate, duration, "Load Test") {
		metrics.Add(res)
	}
	metrics.Close()
	
	// Print results
	fmt.Printf("Load Test Results:\n")
	fmt.Printf("  Requests:      %d\n", metrics.Requests)
	fmt.Printf("  Success Rate:  %.2f%%\n", metrics.Success*100)
	fmt.Printf("  Duration:      %s\n", metrics.Duration)
	fmt.Printf("  RPS:           %.2f\n", float64(metrics.Requests)/metrics.Duration.Seconds())
	fmt.Printf("  Latency (p50): %s\n", metrics.Latencies.P50)
	fmt.Printf("  Latency (p95): %s\n", metrics.Latencies.P95)
	fmt.Printf("  Latency (p99): %s\n", metrics.Latencies.P99)
	fmt.Printf("  Latency (max): %s\n", metrics.Latencies.Max)
	fmt.Printf("  Error Rate:    %.2f%%\n", (1-metrics.Success)*100)
	
	// Generate report
	reporter := vegeta.NewTextReporter(&metrics)
	reporter.Report(io.Discard)
}
```

```bash
# Install vegeta
go get github.com/tsenart/vegeta/v12

# Run load test
go run load_test.go

# Alternative: Use vegeta CLI for quick tests
echo "GET http://localhost:8080/products" | vegeta attack -duration=5m -rate=10 | vegeta report

# For more complex scenarios with multiple endpoints:
# Create a targets.txt file with weighted requests
echo "GET http://localhost:8080/products
GET http://localhost:8080/products
GET http://localhost:8080/products
GET http://localhost:8080/products/1
GET http://localhost:8080/products/1
POST http://localhost:8080/orders
Content-Type: application/json
{\"items\": [{\"product_id\": 1, \"quantity\": 1}], \"payment_method\": \"credit_card\"}" > targets.txt

vegeta attack -targets=targets.txt -duration=5m -rate=10 | vegeta report -type=text

# Results:
# - Requests per second
# - Response times (p50, p95, p99)
# - Success rate / Error rate
# - Latency distribution
```

### Performance Test Types

```
1. Load Testing
   • Normal load
   • Verify system handles expected traffic

2. Stress Testing
   • Beyond normal load
   • Find breaking point

3. Spike Testing
   • Sudden traffic increase
   • Verify auto-scaling

4. Soak Testing
   • Sustained load over time (hours/days)
   • Find memory leaks, resource exhaustion
```

## Test Automation in CI/CD

```yaml
# .github/workflows/test.yml
name: Test Pipeline

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run unit tests
        run: |
          npm install
          npm run test:unit
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  integration-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    steps:
      - uses: actions/checkout@v3
      - name: Start test containers
        run: docker-compose -f docker-compose.test.yml up -d
      - name: Run integration tests
        run: npm run test:integration
      - name: Stop containers
        run: docker-compose -f docker-compose.test.yml down

  contract-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    steps:
      - uses: actions/checkout@v3
      - name: Run contract tests (consumer)
        run: npm run test:contracts
      - name: Publish contracts to Pact Broker
        run: npm run pact:publish

  e2e-tests:
    runs-on: ubuntu-latest
    needs: [integration-tests, contract-tests]
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to test environment
        run: ./scripts/deploy-test-env.sh
      - name: Run E2E tests
        run: npm run test:e2e
      - name: Cleanup test environment
        if: always()
        run: ./scripts/cleanup-test-env.sh
```

## Summary and Key Takeaways

### Test Types

```
Unit Tests (70%):
✓ Fast, isolated, deterministic
✓ Mock external dependencies
✓ Test business logic

Integration Tests (20%):
✓ Test service interactions
✓ Use real dependencies (in containers)
✓ Component testing

Contract Tests (5%):
✓ Verify API contracts
✓ Enable independent deployment
✓ Consumer-driven (Pact)

E2E Tests (5%):
✓ Critical user journeys only
✓ Full system verification
✓ Slow but high confidence

Production Tests:
✓ Synthetic monitoring
✓ Canary analysis
✓ Chaos engineering
```

### Testing Checklist

```
□ Unit tests for business logic (>70% coverage)
□ Integration tests for API endpoints
□ Contract tests between services
□ E2E tests for critical paths
□ Performance tests (load, stress)
□ Chaos tests for resilience
□ Automated in CI/CD pipeline
□ Test data management
□ Test environment automation
□ Monitoring as testing
```

### Best Practices

```
1. Test Pyramid
   • Many unit tests
   • Some integration tests
   • Few E2E tests

2. Fast Feedback
   • Unit tests in seconds
   • Integration tests in minutes
   • E2E tests in CI/CD only

3. Independent Tests
   • Don't depend on execution order
   • Reset state between tests
   • Use test fixtures

4. Meaningful Assertions
   • Test behavior, not implementation
   • Clear failure messages
   • Test one thing per test

5. Production Testing
   • Synthetic monitoring
   • Feature flags
   • Canary deployments
   • Chaos engineering
```

### The Path Forward

```
Chapter 9: Testing ✓
    ↓
Chapter 10: Monitoring & Observability
    → Metrics, logs, traces
    → Distributed tracing
    → Debugging microservices
```

## Practical Exercise

**Scenario**: Build a test suite for an Order Service

**Given**: Order Service depends on:
- User Service (get user details)
- Product Service (check inventory)
- Payment Service (charge payment)

**Tasks**:

1. **Unit Tests**:
   - Test order validation logic
   - Test business rules (minimum order amount, etc.)
   - Mock external service calls

2. **Integration Tests**:
   - Test Order API endpoints
   - Use testcontainers for database
   - Verify order persistence

3. **Contract Tests**:
   - Define contract: Order Service → User Service
   - Define contract: Order Service → Product Service
   - Verify contracts

4. **E2E Test**:
   - Test complete order flow
   - User registration → Browse products → Place order
   - Verify order confirmed

5. **Chaos Test**:
   - Kill payment service mid-order
   - Verify graceful degradation
   - Verify circuit breaker activates

**Bonus**:
- Add performance tests (Locust)
- Set up contract verification in CI/CD
- Implement synthetic monitoring

**Starter code** available in repository!

---

**Congratulations!** You now understand how to build a comprehensive testing strategy for microservices. Next, we'll explore monitoring and observability to understand system behavior in production.
