# Chapter 14: User Interfaces

## Introduction

You've built a beautiful microservices backend—services are deployed, scaled, monitored, and secure. But how do users interact with your system? The frontend is where the rubber meets the road, where all your backend complexity must present a simple, unified experience.

Consider this challenge:
```
Traditional Frontend:
┌──────────────────────┐
│   Monolithic UI      │ ← Single codebase
└──────────┬───────────┘
           ↓
    ┌──────────────┐
    │  Monolith    │
    └──────────────┘

Simple! UI talks to one backend.

Microservices Backend:
┌──────────────────────┐
│   Monolithic UI      │
└──────────┬───────────┘
           ↓
    How to talk to?
           ↓
┌────┬────┬────┬────┬────┐
│Svc1│Svc2│Svc3│Svc4│Svc5│ ← 50+ services!
└────┴────┴────┴────┴────┘

Problems:
• UI needs to call 50+ services
• Different APIs, protocols
• Authentication 50 times?
• Network overhead
• Tight coupling
```

This chapter explores:
- **Backend-for-Frontend (BFF)**: Dedicated backend per client type
- **API Composition**: Aggregating multiple services
- **Micro-Frontends**: Extending microservices to the UI
- **GraphQL Federation**: Unified graph across services
- **Mobile Considerations**: Bandwidth, offline, push notifications

By the end, you'll know how to build frontends that elegantly consume microservices.

## The Problem: UI and Microservices

### Challenge 1: Too Many API Calls

```
User visits product page:

Without aggregation:
1. GET /user-service/users/me
2. GET /product-service/products/123
3. GET /inventory-service/products/123/stock
4. GET /review-service/products/123/reviews
5. GET /recommendation-service/products/123/similar
6. GET /pricing-service/products/123/price

6 API calls! (from browser)
Total latency: 6 × 100ms = 600ms
Plus network overhead

With aggregation:
1. GET /bff/products/123

1 API call! (from browser)
BFF makes internal calls (fast network)
Total latency: 150ms
```

### Challenge 2: Different Client Needs

```
Same data, different formats:

Web App needs:
{
  "user": {
    "id": 123,
    "name": "Alice",
    "email": "alice@example.com",
    "profile_picture": "https://...",
    "bio": "...",
    "location": "...",
    "joined_date": "..."
  }
}

Mobile App needs:
{
  "user": {
    "id": 123,
    "name": "Alice",
    "avatar": "https://cdn.../small.jpg"  // Smaller image!
  }
}

Smart Watch needs:
{
  "user": {
    "id": 123,
    "name": "Alice"
  }
}

One size does NOT fit all
```

### Challenge 3: API Versioning

```
Mobile app lifecycle:

Day 1: Release v1.0 (API v1)
       100% users on API v1

Day 30: Release v2.0 (API v2)
        70% users upgrade
        30% still on API v1

Day 90: Release v3.0 (API v3)
        50% on API v3
        30% on API v2
        20% on API v1

Backend must support 3 API versions!
For years (users don't upgrade)
```

## Backend-for-Frontend (BFF) Pattern

**BFF**: Create dedicated backend for each client type.

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Web App  │  │Mobile App│  │Smart Watch│
└─────┬────┘  └─────┬────┘  └─────┬────┘
      │             │              │
      ↓             ↓              ↓
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Web BFF  │  │Mobile BFF│  │Watch BFF │
└─────┬────┘  └─────┬────┘  └─────┬────┘
      │             │              │
      └─────────────┼──────────────┘
                    ↓
        ┌───────────────────────┐
        │  Microservices        │
        │  ┌────┬────┬────┬────┐│
        │  │Svc1│Svc2│Svc3│Svc4││
        │  └────┴────┴────┴────┘│
        └───────────────────────┘

Each BFF:
• Optimized for its client
• Aggregates data
• Handles authentication
• Formats responses
```

### BFF Responsibilities

```
┌─────────────────────────────────────────┐
│          BFF Responsibilities           │
├─────────────────────────────────────────┤
│                                         │
│ 1. API Aggregation                      │
│    • Call multiple services             │
│    • Combine responses                  │
│    • Return single response             │
│                                         │
│ 2. Data Transformation                  │
│    • Convert formats                    │
│    • Filter unnecessary fields          │
│    • Optimize for client                │
│                                         │
│ 3. Authentication                       │
│    • Verify user tokens                 │
│    • Add auth headers to backend calls  │
│    • Handle token refresh               │
│                                         │
│ 4. Caching                              │
│    • Cache frequent queries             │
│    • Reduce backend load                │
│                                         │
│ 5. Error Handling                       │
│    • Graceful degradation               │
│    • Retry logic                        │
│    • Fallback responses                 │
│                                         │
│ 6. Rate Limiting                        │
│    • Protect backends                   │
│    • Per-client limits                  │
│                                         │
└─────────────────────────────────────────┘
```

### BFF Implementation

```go
// web_bff/main.go
package main

import (
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"strconv"
	"strings"
	"sync"

	"github.com/gorilla/mux"
)

// Service URLs
const (
	USER_SERVICE           = "http://user-service:8000"
	PRODUCT_SERVICE        = "http://product-service:8000"
	REVIEW_SERVICE         = "http://review-service:8000"
	INVENTORY_SERVICE      = "http://inventory-service:8000"
	RECOMMENDATION_SERVICE = "http://recommendation-service:8000"
)

type Product struct {
	ID             int      `json:"id"`
	Name           string   `json:"name"`
	Description    string   `json:"description"`
	Price          float64  `json:"price"`
	Images         []string `json:"images"`
	Specifications map[string]string `json:"specifications"`
}

type Inventory struct {
	Quantity int `json:"quantity"`
}

type Reviews struct {
	AverageRating float64       `json:"average_rating"`
	TotalCount    int           `json:"total_count"`
	Items         []interface{} `json:"items"`
}

type Recommendations struct {
	Items []interface{} `json:"items"`
}

// fetchJSON makes HTTP GET request and decodes JSON response
func fetchJSON(url string, headers map[string]string, result interface{}) error {
	req, err := http.NewRequest("GET", url, nil)
	if err != nil {
		return err
	}

	for k, v := range headers {
		req.Header.Set(k, v)
	}

	client := &http.Client{}
	resp, err := client.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()

	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("status code: %d", resp.StatusCode)
	}

	return json.NewDecoder(resp.Body).Decode(result)
}

func getProductPage(w http.ResponseWriter, r *http.Request) {
	// Aggregate data from multiple services for product page
	// Web BFF: Returns full data
	vars := mux.Vars(r)
	productID := vars["product_id"]

	// Get auth token from request
	authToken := r.Header.Get("Authorization")
	headers := map[string]string{"Authorization": authToken}

	// Make parallel requests to all services
	var wg sync.WaitGroup
	var product Product
	var inventory Inventory
	var reviews Reviews
	var recommendations Recommendations

	var productErr, inventoryErr, reviewsErr, recommendationsErr error

	wg.Add(4)

	// Fetch product
	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/products/%s", PRODUCT_SERVICE, productID)
		productErr = fetchJSON(url, headers, &product)
	}()

	// Fetch inventory
	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/products/%s/stock", INVENTORY_SERVICE, productID)
		inventoryErr = fetchJSON(url, headers, &inventory)
	}()

	// Fetch reviews
	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/products/%s/reviews", REVIEW_SERVICE, productID)
		reviewsErr = fetchJSON(url, headers, &reviews)
	}()

	// Fetch recommendations
	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/products/%s/similar", RECOMMENDATION_SERVICE, productID)
		recommendationsErr = fetchJSON(url, headers, &recommendations)
	}()

	wg.Wait()

	// Handle errors gracefully
	if productErr != nil {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusNotFound)
		json.NewEncoder(w).Encode(map[string]string{"error": "Product not found"})
		return
	}

	// Aggregate response
	response := map[string]interface{}{
		"product": map[string]interface{}{
			"id":             product.ID,
			"name":           product.Name,
			"description":    product.Description,
			"price":          product.Price,
			"images":         product.Images,
			"specifications": product.Specifications,
		},
		"inventory": map[string]interface{}{
			"in_stock": inventoryErr == nil && inventory.Quantity > 0,
			"quantity": func() interface{} {
				if inventoryErr == nil {
					return inventory.Quantity
				}
				return nil
			}(),
		},
		"reviews": map[string]interface{}{
			"average_rating": func() interface{} {
				if reviewsErr == nil {
					return reviews.AverageRating
				}
				return nil
			}(),
			"total_count": func() int {
				if reviewsErr == nil {
					return reviews.TotalCount
				}
				return 0
			}(),
			"recent": func() []interface{} {
				if reviewsErr == nil && len(reviews.Items) > 5 {
					return reviews.Items[:5]
				}
				if reviewsErr == nil {
					return reviews.Items
				}
				return []interface{}{}
			}(),
		},
		"recommendations": func() []interface{} {
			if recommendationsErr == nil && len(recommendations.Items) > 6 {
				return recommendations.Items[:6]
			}
			if recommendationsErr == nil {
				return recommendations.Items
			}
			return []interface{}{}
		}(),
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(response)
}

func getProductPageMobile(w http.ResponseWriter, r *http.Request) {
	// Mobile BFF: Optimized for mobile
	// - Smaller images
	// - Less data
	// - Faster response
	vars := mux.Vars(r)
	productID := vars["product_id"]

	authToken := r.Header.Get("Authorization")
	headers := map[string]string{"Authorization": authToken}

	// Make parallel requests
	var wg sync.WaitGroup
	var product Product
	var inventory Inventory
	var reviewSummary struct {
		AverageRating float64 `json:"average_rating"`
		TotalCount    int     `json:"total_count"`
	}

	var productErr, inventoryErr, reviewSummaryErr error

	wg.Add(3)

	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/products/%s", PRODUCT_SERVICE, productID)
		productErr = fetchJSON(url, headers, &product)
	}()

	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/products/%s/stock", INVENTORY_SERVICE, productID)
		inventoryErr = fetchJSON(url, headers, &inventory)
	}()

	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/products/%s/summary", REVIEW_SERVICE, productID)
		reviewSummaryErr = fetchJSON(url, headers, &reviewSummary)
	}()

	wg.Wait()

	if productErr != nil {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusNotFound)
		json.NewEncoder(w).Encode(map[string]string{"error": "Product not found"})
		return
	}

	// Mobile-optimized response
	response := map[string]interface{}{
		"id":    product.ID,
		"name":  product.Name,
		"price": product.Price,
		"image": strings.Replace(product.Images[0], "/full/", "/thumb/", 1),
		"in_stock": func() interface{} {
			if inventoryErr == nil {
				return inventory.Quantity > 0
			}
			return nil
		}(),
		"rating": func() interface{} {
			if reviewSummaryErr == nil {
				return reviewSummary.AverageRating
			}
			return nil
		}(),
		"review_count": func() int {
			if reviewSummaryErr == nil {
				return reviewSummary.TotalCount
			}
			return 0
		}(),
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(response)
}

func getCart(w http.ResponseWriter, r *http.Request) {
	// Get user's cart with product details
	authToken := r.Header.Get("Authorization")
	headers := map[string]string{"Authorization": authToken}

	// Get cart items
	var cartResponse struct {
		Items []struct {
			ProductID int `json:"product_id"`
			Quantity  int `json:"quantity"`
		} `json:"items"`
	}

	url := fmt.Sprintf("%s/cart", USER_SERVICE)
	if err := fetchJSON(url, headers, &cartResponse); err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	// Enrich with product details (parallel requests)
	products := make([]Product, len(cartResponse.Items))
	var wg sync.WaitGroup

	for i, item := range cartResponse.Items {
		wg.Add(1)
		go func(index, productID int) {
			defer wg.Done()
			url := fmt.Sprintf("%s/products/%d", PRODUCT_SERVICE, productID)
			fetchJSON(url, headers, &products[index])
		}(i, item.ProductID)
	}

	wg.Wait()

	// Combine cart items with product details
	enrichedCart := make([]map[string]interface{}, 0)
	var total float64

	for i, cartItem := range cartResponse.Items {
		product := products[i]
		if product.ID != 0 {
			subtotal := product.Price * float64(cartItem.Quantity)
			enrichedCart = append(enrichedCart, map[string]interface{}{
				"product_id": product.ID,
				"name":       product.Name,
				"price":      product.Price,
				"image":      product.Images[0],
				"quantity":   cartItem.Quantity,
				"subtotal":   subtotal,
			})
			total += subtotal
		}
	}

	response := map[string]interface{}{
		"items":      enrichedCart,
		"total":      total,
		"item_count": len(enrichedCart),
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(response)
}

func main() {
	r := mux.NewRouter()
	r.HandleFunc("/api/products/{product_id}", getProductPage).Methods("GET")
	r.HandleFunc("/mobile/api/products/{product_id}", getProductPageMobile).Methods("GET")
	r.HandleFunc("/api/cart", getCart).Methods("GET")

	log.Println("BFF server starting on :8000")
	log.Fatal(http.ListenAndServe(":8000", r))
}
```

### BFF vs API Gateway

```
API Gateway:
• Cross-cutting concerns
• Authentication
• Rate limiting
• Routing
• Generic across all clients

BFF:
• Client-specific logic
• Data aggregation
• Response transformation
• One per client type

Often used together:
┌────────┐
│ Client │
└────┬───┘
     ↓
┌─────────────┐
│ API Gateway │ ← Auth, rate limit
└─────┬───────┘
      ↓
┌──────────┐
│   BFF    │ ← Aggregation, transformation
└─────┬────┘
      ↓
┌───────────┐
│ Services  │
└───────────┘
```

## GraphQL Federation

**GraphQL** provides a unified API across all services.

```
REST (Multiple Endpoints):
GET /users/123
GET /posts?user_id=123
GET /comments?post_id=456

GraphQL (Single Endpoint):
POST /graphql
{
  user(id: 123) {
    name
    email
    posts {
      title
      comments {
        text
        author {
          name
        }
      }
    }
  }
}

Benefits:
• Single endpoint
• Client specifies exactly what it needs
• No over-fetching or under-fetching
• Strongly typed
```

### GraphQL Gateway

```
┌────────────────────────────────────┐
│       GraphQL Gateway              │
│  (Apollo Federation / Hasura)      │
└────────────┬───────────────────────┘
             │
        ┌────┼────┬──────────┐
        ↓    ↓    ↓          ↓
    ┌──────────────────────────────┐
    │  GraphQL Subgraphs           │
    ├──────────────────────────────┤
    │                              │
    │  User Service                │
    │  type User {                 │
    │    id: ID!                   │
    │    name: String!             │
    │    email: String!            │
    │  }                           │
    │                              │
    │  Product Service             │
    │  type Product {              │
    │    id: ID!                   │
    │    name: String!             │
    │    price: Float!             │
    │  }                           │
    │                              │
    │  Order Service               │
    │  type Order {                │
    │    id: ID!                   │
    │    user: User!   ← Join!     │
    │    products: [Product!]!     │
    │  }                           │
    │                              │
    └──────────────────────────────┘
```

### Apollo Federation Example

```go
// user_service/graph/schema.graphqls
type User @key(fields: "id") {
    id: ID!
    name: String!
    email: String!
    profilePicture: String
}

extend type Query {
    user(id: ID!): User
    users: [User!]!
}

// user_service/graph/resolver.go
package graph

import (
	"context"
	"strconv"
)

type Resolver struct{}

type User struct {
	ID             string `json:"id"`
	Name           string `json:"name"`
	Email          string `json:"email"`
	ProfilePicture string `json:"profilePicture"`
}

func (r *queryResolver) User(ctx context.Context, id string) (*User, error) {
	// Fetch from database
	user := getUserFromDB(id)
	return &User{
		ID:             user.ID,
		Name:           user.Name,
		Email:          user.Email,
		ProfilePicture: user.ProfilePicture,
	}, nil
}

func (r *queryResolver) Users(ctx context.Context) ([]*User, error) {
	users := getAllUsersFromDB()
	result := make([]*User, len(users))
	for i, u := range users {
		result[i] = &User{
			ID:             u.ID,
			Name:           u.Name,
			Email:          u.Email,
			ProfilePicture: u.ProfilePicture,
		}
	}
	return result, nil
}

type queryResolver struct{ *Resolver }

func (r *Resolver) Query() QueryResolver { return &queryResolver{r} }

// order_service/graph/schema.graphqls
type User @key(fields: "id") @extends {
    id: ID! @external
    orders: [Order!]!
}

type Product @key(fields: "id") @extends {
    id: ID! @external
}

type Order {
    id: ID!
    user: User!
    products: [Product!]!
    total: Float!
    status: String!
}

extend type Query {
    order(id: ID!): Order
    orders(userId: ID!): [Order!]!
}

// order_service/graph/resolver.go
package graph

import "context"

type Order struct {
	ID       string     `json:"id"`
	User     *User      `json:"user"`
	Products []*Product `json:"products"`
	Total    float64    `json:"total"`
	Status   string     `json:"status"`
}

type Product struct {
	ID string `json:"id"`
}

func (r *queryResolver) Order(ctx context.Context, id string) (*Order, error) {
	order := getOrderFromDB(id)
	
	// Create references for federation
	products := make([]*Product, len(order.ProductIDs))
	for i, pid := range order.ProductIDs {
		products[i] = &Product{ID: pid}
	}
	
	return &Order{
		ID:       order.ID,
		User:     &User{ID: order.UserID}, // Reference
		Products: products,                 // References
		Total:    order.Total,
		Status:   order.Status,
	}, nil
}

// Gateway stitches everything together automatically!
```

### GraphQL Client Query

```graphql
# Client sends single query
query GetOrderDetails($orderId: ID!) {
  order(id: $orderId) {
    id
    total
    status
    user {
      # Resolved from User Service
      name
      email
    }
    products {
      # Resolved from Product Service
      id
      name
      price
      image
    }
  }
}

# Gateway automatically:
# 1. Routes to Order Service for order
# 2. Routes to User Service for user details
# 3. Routes to Product Service for product details
# 4. Combines results
```

## Micro-Frontends

**Micro-frontends**: Extend microservices architecture to the UI.

```
Monolithic Frontend:
┌─────────────────────────────────────┐
│    Single Frontend Application      │
│                                     │
│  ┌───────┐  ┌────────┐  ┌───────┐  │
│  │Header │  │Products│  │Checkout│  │
│  └───────┘  └────────┘  └───────┘  │
│                                     │
│  One repo, one deployment           │
└─────────────────────────────────────┘

Micro-Frontends:
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Header  │  │ Products │  │ Checkout │
│   MFE    │  │   MFE    │  │   MFE    │
└─────┬────┘  └─────┬────┘  └─────┬────┘
      │             │              │
   Team A        Team B         Team C

Separate repos, separate deployments
Independent teams
```

### Benefits of Micro-Frontends

```
1. Independent Development
   • Teams work independently
   • Different tech stacks possible
   • Parallel development

2. Independent Deployment
   • Deploy header without affecting checkout
   • Faster releases
   • Less risk

3. Team Ownership
   • Team owns frontend AND backend
   • End-to-end responsibility
   • Faster iterations

4. Technology Flexibility
   • React for one MFE
   • Vue for another
   • Migrate incrementally
```

### Micro-Frontend Integration Patterns

```
1. Server-Side Composition (SSI):
   Server assembles HTML from multiple MFEs
   
   ┌────────────┐
   │   Server   │
   └─────┬──────┘
         │
    ┌────┼────┬────┐
    ↓    ↓    ↓    ↓
   MFE1 MFE2 MFE3 MFE4
         │
         ↓
   Combined HTML

2. Build-Time Composition:
   MFEs bundled together at build time
   
   Build Process:
   MFE1 + MFE2 + MFE3 → Single Bundle

3. Run-Time Composition (Client-Side):
   Browser loads and assembles MFEs
   
   ┌─────────┐
   │ Browser │
   └────┬────┘
        │
   ┌────┼────┬────┐
   ↓    ↓    ↓    ↓
  Load Load Load Load
  MFE1 MFE2 MFE3 MFE4

4. iFrame-Based:
   Each MFE in separate iframe
   
   ┌──────────────────────┐
   │ <iframe src="mfe1"/> │
   │ <iframe src="mfe2"/> │
   │ <iframe src="mfe3"/> │
   └──────────────────────┘
```

### Micro-Frontend Implementation (Module Federation)

```javascript
// header-mfe/webpack.config.js
const ModuleFederationPlugin = require("webpack/lib/container/ModuleFederationPlugin");

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: "header",
      filename: "remoteEntry.js",
      exposes: {
        "./Header": "./src/Header",  // Expose Header component
      },
      shared: ["react", "react-dom"],  // Share dependencies
    }),
  ],
};

// header-mfe/src/Header.jsx
import React from 'react';

export default function Header({ user }) {
  return (
    <header>
      <nav>
        <a href="/">Home</a>
        <a href="/products">Products</a>
        <a href="/cart">Cart</a>
      </nav>
      <div className="user-info">
        {user ? `Hello, ${user.name}` : <a href="/login">Login</a>}
      </div>
    </header>
  );
}

// products-mfe/webpack.config.js
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: "products",
      filename: "remoteEntry.js",
      exposes: {
        "./ProductList": "./src/ProductList",
        "./ProductDetail": "./src/ProductDetail",
      },
      shared: ["react", "react-dom"],
    }),
  ],
};

// shell-app/webpack.config.js (Container)
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: "container",
      remotes: {
        header: "header@http://localhost:3001/remoteEntry.js",
        products: "products@http://localhost:3002/remoteEntry.js",
        checkout: "checkout@http://localhost:3003/remoteEntry.js",
      },
      shared: ["react", "react-dom"],
    }),
  ],
};

// shell-app/src/App.jsx
import React, { Suspense, lazy } from 'react';

// Lazy load micro-frontends
const Header = lazy(() => import("header/Header"));
const ProductList = lazy(() => import("products/ProductList"));
const Checkout = lazy(() => import("checkout/Checkout"));

function App() {
  const [user, setUser] = React.useState(null);

  return (
    <div className="app">
      <Suspense fallback={<div>Loading header...</div>}>
        <Header user={user} />
      </Suspense>

      <main>
        <Suspense fallback={<div>Loading products...</div>}>
          <ProductList />
        </Suspense>
      </main>
    </div>
  );
}

export default App;
```

### Micro-Frontend Communication

```javascript
// Event Bus for MFE communication
class EventBus {
  constructor() {
    this.events = {};
  }

  subscribe(event, callback) {
    if (!this.events[event]) {
      this.events[event] = [];
    }
    this.events[event].push(callback);
  }

  publish(event, data) {
    if (this.events[event]) {
      this.events[event].forEach(callback => callback(data));
    }
  }
}

// Global event bus
window.eventBus = new EventBus();

// Header MFE (publishes login event)
function Header() {
  const handleLogin = (user) => {
    window.eventBus.publish('user:login', user);
  };

  return <header>...</header>;
}

// Cart MFE (subscribes to login event)
function Cart() {
  const [user, setUser] = React.useState(null);

  React.useEffect(() => {
    window.eventBus.subscribe('user:login', (userData) => {
      setUser(userData);
      // Fetch user's cart
    });
  }, []);

  return <div>Cart for {user?.name}</div>;
}

// Product MFE (publishes add to cart event)
function ProductDetail({ product }) {
  const handleAddToCart = () => {
    window.eventBus.publish('cart:add', { productId: product.id });
  };

  return <button onClick={handleAddToCart}>Add to Cart</button>;
}
```

## Real-World Example: Spotify

```
Spotify's Frontend Architecture:

┌─────────────────────────────────────────┐
│         Spotify Web Player              │
├─────────────────────────────────────────┤
│                                         │
│  ┌────────────┐  ┌────────────┐        │
│  │  Sidebar   │  │   Player   │        │
│  │    MFE     │  │    MFE     │        │
│  └────────────┘  └────────────┘        │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │       Content Area               │  │
│  │  ┌──────┐  ┌──────┐  ┌──────┐   │  │
│  │  │Browse│  │Search│  │Library│   │  │
│  │  │ MFE  │  │ MFE  │  │  MFE │   │  │
│  │  └──────┘  └──────┘  └──────┘   │  │
│  └──────────────────────────────────┘  │
└─────────────────────────────────────────┘

Each MFE:
• Owned by separate squad
• Independent deployment
• Own backend services
• Communicates via events
```

## Mobile Considerations

### Bandwidth Optimization

```
Strategies:

1. Smaller Payloads:
   • Mobile BFF returns less data
   • Compress images
   • Use efficient formats (WebP, AVIF)

2. Pagination:
   • Load data in chunks
   • Infinite scroll
   • Limit: 20 items per page

3. Delta Sync:
   • Only send changed data
   • Client sends last_sync_time
   • Server returns updates since then

4. Compression:
   • Enable GZIP/Brotli
   • Reduces payload by 70-90%

5. Caching:
   • Cache aggressively
   • Long TTL for static data
   • Conditional requests (If-None-Match)
```

**Implementation:**

```go
// mobile_bff/main.go
package main

import (
	"encoding/json"
	"net/http"
	"strconv"
	"strings"
	"time"

	"github.com/gorilla/mux"
)

type Post struct {
	ID            int    `json:"id"`
	Text          string `json:"text"`
	AuthorID      int    `json:"author_id"`
	AuthorName    string `json:"author_name"`
	AuthorAvatar  string `json:"author_avatar"`
	Image         string `json:"image"`
	LikesCount    int    `json:"likes_count"`
	CommentsCount int    `json:"comments_count"`
}

func getFeed(w http.ResponseWriter, r *http.Request) {
	// Mobile-optimized feed
	// Pagination
	pageStr := r.URL.Query().Get("page")
	page, err := strconv.Atoi(pageStr)
	if err != nil || page < 1 {
		page = 1
	}

	limit := 20 // Small pages for mobile
	offset := (page - 1) * limit

	// Get posts
	posts := getPostsFromDB(limit, offset)

	// Optimize images for mobile
	mobilePosts := make([]map[string]interface{}, 0, len(posts))
	for _, post := range posts {
		var imageURL interface{}
		if post.Image != "" {
			imageURL = optimizeImageForMobile(post.Image)
		}

		mobilePosts = append(mobilePosts, map[string]interface{}{
			"id":   post.ID,
			"text": post.Text,
			"author": map[string]interface{}{
				"id":     post.AuthorID,
				"name":   post.AuthorName,
				"avatar": optimizeImageForMobile(post.AuthorAvatar),
			},
			"image":    imageURL,
			"likes":    post.LikesCount,
			"comments": post.CommentsCount,
		})
	}

	response := map[string]interface{}{
		"posts":    mobilePosts,
		"page":     page,
		"has_more": len(posts) == limit,
	}

	// Enable compression and caching headers
	w.Header().Set("Content-Type", "application/json")
	w.Header().Set("Content-Encoding", "gzip")
	w.Header().Set("Cache-Control", "public, max-age=60")

	json.NewEncoder(w).Encode(response)
}

func syncData(w http.ResponseWriter, r *http.Request) {
	// Delta sync for mobile
	lastSync := r.URL.Query().Get("last_sync") // ISO timestamp

	// Get updates since last sync
	updates := map[string]interface{}{
		"new_messages":  getMessagesSince(lastSync),
		"updated_posts": getUpdatedPostsSince(lastSync),
		"deleted_items": getDeletedItemsSince(lastSync),
	}

	response := map[string]interface{}{
		"updates":   updates,
		"sync_time": time.Now().UTC().Format(time.RFC3339),
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(response)
}

func optimizeImageForMobile(imageURL string) string {
	// Convert to smaller format for mobile
	if imageURL == "" {
		return ""
	}

	// Replace full resolution with mobile-optimized
	// /images/full/123.jpg → /images/mobile/123.webp
	optimized := strings.Replace(imageURL, "/full/", "/mobile/", 1)
	optimized = strings.Replace(optimized, ".jpg", ".webp", 1)
	return optimized
}

func main() {
	r := mux.NewRouter()
	r.HandleFunc("/mobile/api/feed", getFeed).Methods("GET")
	r.HandleFunc("/mobile/api/sync", syncData).Methods("GET")
	http.ListenAndServe(":8000", r)
}
```

### Offline Support

```javascript
// Service Worker for offline support
// sw.js

const CACHE_NAME = 'app-v1';
const OFFLINE_PAGE = '/offline.html';

// Install service worker
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll([
        '/',
        '/offline.html',
        '/static/app.js',
        '/static/app.css',
      ]);
    })
  );
});

// Fetch strategy: Network first, fall back to cache
self.addEventListener('fetch', (event) => {
  if (event.request.mode === 'navigate') {
    event.respondWith(
      fetch(event.request)
        .catch(() => {
          return caches.match(OFFLINE_PAGE);
        })
    );
  } else {
    event.respondWith(
      caches.match(event.request).then((cachedResponse) => {
        return cachedResponse || fetch(event.request).then((response) => {
          // Cache new responses
          return caches.open(CACHE_NAME).then((cache) => {
            cache.put(event.request, response.clone());
            return response;
          });
        });
      })
    );
  }
});

// Background sync for offline actions
self.addEventListener('sync', (event) => {
  if (event.tag === 'sync-posts') {
    event.waitUntil(syncPosts());
  }
});

async function syncPosts() {
  // Get pending posts from IndexedDB
  const pendingPosts = await getPendingPosts();
  
  // Upload each post
  for (const post of pendingPosts) {
    try {
      await fetch('/api/posts', {
        method: 'POST',
        body: JSON.stringify(post),
        headers: { 'Content-Type': 'application/json' }
      });
      
      // Remove from pending queue
      await removePendingPost(post.id);
    } catch (error) {
      console.error('Sync failed:', error);
    }
  }
}
```

### Push Notifications

```go
// notification_service/main.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"net/http"

	firebase "firebase.google.com/go"
	"firebase.google.com/go/messaging"
	"github.com/gorilla/mux"
	"google.golang.org/api/option"
)

var messagingClient *messaging.Client

func init() {
	// Initialize Firebase
	opt := option.WithCredentialsFile("serviceAccountKey.json")
	app, err := firebase.NewApp(context.Background(), nil, opt)
	if err != nil {
		log.Fatalf("error initializing app: %v\n", err)
	}

	messagingClient, err = app.Messaging(context.Background())
	if err != nil {
		log.Fatalf("error getting Messaging client: %v\n", err)
	}
}

type Order struct {
	ID     int    `json:"id"`
	UserID int    `json:"user_id"`
	Status string `json:"status"`
	Total  float64 `json:"total"`
}

func sendPushNotification(userID int, title, body string, data map[string]string) error {
	// Send push notification to mobile device
	// Get user's device token
	deviceToken := getDeviceTokenFromDB(userID)

	if deviceToken == "" {
		return nil
	}

	// Create notification
	message := &messaging.Message{
		Notification: &messaging.Notification{
			Title: title,
			Body:  body,
		},
		Data:  data,
		Token: deviceToken,
	}

	// Send
	response, err := messagingClient.Send(context.Background(), message)
	if err != nil {
		return fmt.Errorf("error sending message: %v", err)
	}

	log.Printf("Successfully sent message: %s\n", response)
	return nil
}

func updateOrderStatus(w http.ResponseWriter, r *http.Request) {
	vars := mux.Vars(r)
	orderID := vars["order_id"]

	var req struct {
		Status string `json:"status"`
	}
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		http.Error(w, err.Error(), http.StatusBadRequest)
		return
	}

	order := updateOrderInDB(orderID, req.Status)

	// Send push notification
	err := sendPushNotification(
		order.UserID,
		"Order Update",
		fmt.Sprintf("Your order #%d is now %s", order.ID, req.Status),
		map[string]string{
			"type":     "order_update",
			"order_id": fmt.Sprintf("%d", order.ID),
			"status":   req.Status,
		},
	)

	if err != nil {
		log.Printf("Failed to send push notification: %v\n", err)
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(order)
}

func main() {
	r := mux.NewRouter()
	r.HandleFunc("/orders/{order_id}/status", updateOrderStatus).Methods("PUT")
	log.Fatal(http.ListenAndServe(":8000", r))
}
```

## API Composition Patterns

### Pattern 1: Sequential Calls

```go
// Simple but slow
func getUserDashboard(userID string) (map[string]interface{}, error) {
	// Sequential API calls
	// Call 1
	var user map[string]interface{}
	resp, err := http.Get(fmt.Sprintf("%s/users/%s", USER_SERVICE, userID))
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	json.NewDecoder(resp.Body).Decode(&user)

	// Call 2 (depends on Call 1)
	var orders []map[string]interface{}
	resp, err = http.Get(fmt.Sprintf("%s/orders?user_id=%s", ORDER_SERVICE, userID))
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	json.NewDecoder(resp.Body).Decode(&orders)

	// Call 3 (depends on Call 2)
	products := make([]interface{}, 0)
	for _, order := range orders {
		orderID := order["id"]
		var orderProducts []interface{}
		resp, err := http.Get(fmt.Sprintf("%s/orders/%v/products", PRODUCT_SERVICE, orderID))
		if err != nil {
			continue
		}
		defer resp.Body.Close()
		json.NewDecoder(resp.Body).Decode(&orderProducts)
		products = append(products, orderProducts...)
	}

	return map[string]interface{}{
		"user":     user,
		"orders":   orders,
		"products": products,
	}, nil
}

// Total time: 100ms + 100ms + (N × 100ms) = Very slow!
```

### Pattern 2: Parallel Calls

```go
import (
	"encoding/json"
	"fmt"
	"net/http"
	"sync"
)

func getUserDashboardParallel(userID string) (map[string]interface{}, error) {
	// Parallel API calls
	var wg sync.WaitGroup
	var user, orders, recommendations map[string]interface{}
	var userErr, ordersErr, recommendationsErr error

	wg.Add(3)

	// Make parallel requests
	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/users/%s", USER_SERVICE, userID)
		resp, err := http.Get(url)
		if err != nil {
			userErr = err
			return
		}
		defer resp.Body.Close()
		userErr = json.NewDecoder(resp.Body).Decode(&user)
	}()

	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/orders?user_id=%s", ORDER_SERVICE, userID)
		resp, err := http.Get(url)
		if err != nil {
			ordersErr = err
			return
		}
		defer resp.Body.Close()
		ordersErr = json.NewDecoder(resp.Body).Decode(&orders)
	}()

	go func() {
		defer wg.Done()
		url := fmt.Sprintf("%s/users/%s/recommendations", RECOMMENDATION_SERVICE, userID)
		resp, err := http.Get(url)
		if err != nil {
			recommendationsErr = err
			return
		}
		defer resp.Body.Close()
		recommendationsErr = json.NewDecoder(resp.Body).Decode(&recommendations)
	}()

	// Wait for all to complete
	wg.Wait()

	if userErr != nil {
		return nil, userErr
	}

	return map[string]interface{}{
		"user":            user,
		"orders":          orders,
		"recommendations": recommendations,
	}, nil
}

// Total time: max(100ms, 100ms, 100ms) = 100ms!
```

### Pattern 3: GraphQL (Declarative)

```graphql
# Client declares what it needs
query UserDashboard($userId: ID!) {
  user(id: $userId) {
    name
    email
    orders {
      id
      total
      products {
        name
        price
      }
    }
    recommendations {
      name
      price
    }
  }
}

# Gateway handles aggregation automatically
```

## Summary and Key Takeaways

### Core Concepts

```
Backend-for-Frontend (BFF):
• Dedicated backend per client type
• Aggregates data from multiple services
• Optimizes for specific client needs

GraphQL:
• Unified API across services
• Client specifies exactly what it needs
• Strongly typed schema

Micro-Frontends:
• Microservices extended to UI
• Independent development & deployment
• Team ownership end-to-end

Mobile Optimization:
• Smaller payloads
• Offline support
• Push notifications
• Delta sync
```

### Architecture Decision Matrix

```
┌────────────────┬──────────┬──────────┬───────────┐
│                │   BFF    │ GraphQL  │ Micro-FE  │
├────────────────┼──────────┼──────────┼───────────┤
│ Complexity     │   Low    │  Medium  │   High    │
│ Flexibility    │  Medium  │   High   │   High    │
│ Learning Curve │   Low    │  Medium  │   High    │
│ Team Size      │  Small   │  Medium  │   Large   │
│ Use When       │ Starting │ Complex  │ Multiple  │
│                │   out    │  queries │   teams   │
└────────────────┴──────────┴──────────┴───────────┘
```

### Best Practices

```
1. Start with BFF
   • Simpler than micro-frontends
   • Easier to understand
   • Less infrastructure

2. Use GraphQL for complex queries
   • Many related entities
   • Frequent query changes
   • Strong typing needed

3. Adopt micro-frontends when:
   • Multiple frontend teams
   • Need independent deployment
   • Different tech stacks desired

4. Optimize for mobile
   • Smaller payloads
   • Aggressive caching
   • Offline support
   • Push notifications

5. Cache aggressively
   • BFF level
   • CDN for static assets
   • Client-side caching
```

### The Path Forward

```
Chapter 14: User Interfaces ✓
    ↓
Chapter 15: Organizational Structures
    → Team Topologies
    → Conway's Law
    → DevOps culture
```

## Practical Exercise

**Scenario**: Build a BFF for e-commerce app

**Tasks**:

1. **Create Web BFF**:
   - Aggregate product, inventory, reviews
   - Return full data for web
   - Implement caching

2. **Create Mobile BFF**:
   - Same data, optimized for mobile
   - Smaller images
   - Less data

3. **Add GraphQL (Bonus)**:
   - Define schemas for services
   - Implement federation
   - Test queries

4. **Implement Micro-Frontend (Advanced)**:
   - Split UI into MFEs
   - Use Module Federation
   - Implement communication

5. **Mobile Optimization**:
   - Add pagination
   - Implement delta sync
   - Add offline support

---

**Congratulations!** You now understand how to build frontends that elegantly consume microservices. Next, we'll explore organizational structures—how to organize teams around microservices.
