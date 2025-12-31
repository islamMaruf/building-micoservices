# Chapter 2: How to Model Microservices

## Introduction

In Chapter 1, we learned *what* microservices are. Now comes the hard part: *how* do we actually divide our application into microservices? Where do we draw the boundaries?

This is one of the most challenging and important questions in microservices architecture. Get it right, and you'll have independent, maintainable services. Get it wrong, and you'll create a tangled mess that's worse than a monolith.

In this chapter, we'll explore:
- **Information Hiding**: The foundational principle of good service design
- **Coupling and Cohesion**: How to measure the quality of your service boundaries
- **Domain-Driven Design (DDD)**: A powerful methodology for finding natural boundaries
- **Practical Strategies**: Step-by-step approaches to defining microservices

By the end, you'll have concrete tools to answer: "What should be a microservice?"

## The Core Challenge: Where to Draw Boundaries?

Imagine you're building an e-commerce system. You could split it into microservices in many different ways:

**Option 1: By Data Entity**
```
├── Customer Service
├── Product Service
├── Order Service
├── Invoice Service
├── Shipment Service
└── Review Service
```

**Option 2: By User Interface Page**
```
├── Homepage Service
├── Product Listing Service
├── Product Detail Service
├── Checkout Service
└── Account Service
```

**Option 3: By Technical Function**
```
├── Authentication Service
├── Database Service
├── Email Service
└── Payment Service
```

**Which is correct?** 

The answer isn't obvious! The key is understanding the *principles* that guide these decisions.

## Information Hiding: The Foundation

**Information hiding** is the most important principle in software design, introduced by David Parnas in 1972. It's the foundation for good microservice boundaries.

### What is Information Hiding?

**Definition**: Each module (or microservice) should hide design decisions from other modules. Implementation details should be kept private, with only a stable interface exposed.

**Simple Analogy**: Think of a car.

```
┌─────────────────────────────────────────┐
│              Car (Your View)            │
│                                         │
│  Interface (What You See):              │
│  • Steering Wheel                       │
│  • Gas Pedal                            │
│  • Brake Pedal                          │
│  • Gear Shifter                         │
│                                         │
│  Hidden (What You Don't See):           │
│  • Engine internals                     │
│  • Fuel injection system                │
│  • Transmission gears                   │
│  • Brake hydraulics                     │
└─────────────────────────────────────────┘
```

**Benefits:**
- You can drive any car with these basic controls
- Car manufacturers can change engine design without teaching you new controls
- Complexity is hidden behind a simple interface

### Information Hiding in Microservices

**Example: Order Service**

```
┌───────────────────────────────────────────────┐
│            Order Service                      │
│                                               │
│  PUBLIC API (Interface):                      │
│  ────────────────────────────                 │
│  POST   /orders          (Create order)       │
│  GET    /orders/{id}     (Get order details)  │
│  PUT    /orders/{id}     (Update order)       │
│  DELETE /orders/{id}     (Cancel order)       │
│                                               │
│  HIDDEN IMPLEMENTATION:                       │
│  ──────────────────────────                   │
│  • Database schema                            │
│  • Order state machine logic                  │
│  • Inventory checking algorithm               │
│  • Pricing calculation rules                  │
│  • Validation rules                           │
│  • How orders are stored                      │
│                                               │
└───────────────────────────────────────────────┘
```

**What Other Services See:**
```javascript
// Payment Service calling Order Service
const response = await fetch('https://order-service/orders/12345');
const order = await response.json();
// Response: { orderId: "12345", total: 99.99, status: "pending" }
```

**What Other Services DON'T See:**
```sql
-- Order Service's internal database schema (hidden)
CREATE TABLE orders (
    order_id VARCHAR(50) PRIMARY KEY,
    user_id VARCHAR(50),
    status_code INT,  -- Internal: 1=pending, 2=confirmed, 3=shipped
    subtotal DECIMAL(10,2),
    tax DECIMAL(10,2),
    shipping DECIMAL(10,2),
    discount_applied DECIMAL(10,2),
    created_timestamp BIGINT,
    updated_timestamp BIGINT,
    -- ... 20 more internal fields
);
```

### Why Information Hiding Matters for Microservices

**Scenario: Changing Order Status Logic**

**With Information Hiding:**
```
Week 1: Order Service stores status as: "pending" → "confirmed" → "shipped"
        Other services call: GET /orders/{id}
        Response: { "status": "confirmed" }

Week 2: Order Service wants more granular statuses:
        "pending" → "payment_processing" → "confirmed" → 
        "fulfillment" → "shipped" → "delivered"

Change Required:
✓ Update Order Service internal code
✓ Update Order Service database
✗ NO changes needed in other services!
  (They still get "confirmed" status for backward compatibility,
   or can opt into new granular statuses via API version)
```

**Without Information Hiding (Shared Database):**
```
Week 1: All services read from orders.status_code directly
        1 = pending, 2 = confirmed, 3 = shipped

Week 2: Order team wants more granular statuses (1-8)

Change Required:
✓ Update Order Service
✓ Update orders table
✗ MUST update Payment Service (reads status_code)
✗ MUST update Shipping Service (reads status_code)
✗ MUST update Notification Service (reads status_code)
✗ MUST update Analytics Service (reads status_code)
✗ All services must deploy together!

Result: Lost independent deployability!
```

### Parnas's Key Insight

> "The connections between modules are the assumptions which the modules make about each other."
>
> — David Parnas

**Translation**: The more assumptions services make about each other's internals, the more coupled they are.

**Example of Hidden vs. Exposed Assumptions:**

```
❌ BAD: Exposed Implementation

// Shipping Service assumes Order Service database structure
const order = await database.query(
  "SELECT * FROM order_service.orders WHERE order_id = ?", 
  [orderId]
);
// Assumptions:
// - Table named "orders"
// - Column named "order_id"
// - Database accessible
// - Schema structure

✅ GOOD: Hidden Implementation

// Shipping Service calls public API
const response = await fetch(`https://order-service/api/orders/${orderId}`);
const order = await response.json();
// Assumptions:
// - API endpoint exists
// - Returns JSON
// - That's it!
```

The second approach makes far fewer assumptions, giving Order Service freedom to change.

## Coupling and Cohesion: Measuring Service Quality

**Coupling** and **cohesion** are two metrics that help evaluate how well you've designed your service boundaries.

### Understanding Cohesion

**Cohesion**: How strongly related the responsibilities within a service are.

**High Cohesion (Good)**: Everything in the service is strongly related
**Low Cohesion (Bad)**: Service contains unrelated responsibilities

**Visual Analogy:**

```
HIGH COHESION (Good)
┌─────────────────────────┐
│   Product Service       │
│                         │
│  All about products:    │
│  • Create product       │
│  • Update product       │
│  • Delete product       │
│  • Search products      │
│  • Get product details  │
│  • Manage categories    │
│                         │
│  Everything relates to  │
│  product management     │
└─────────────────────────┘

LOW COHESION (Bad)
┌─────────────────────────┐
│   Utility Service       │
│                         │
│  Unrelated functions:   │
│  • Send email           │
│  • Process payment      │
│  • Calculate shipping   │
│  • Generate reports     │
│  • User authentication  │
│                         │
│  Nothing in common!     │
└─────────────────────────┘
```

**Real-World Example:**

```
HIGH COHESION: Music Playlist Service (Spotify)
────────────────────────────────────────────
• Create playlist
• Add song to playlist
• Remove song from playlist
• Reorder songs
• Rename playlist
• Share playlist
• Get playlist details

All operations relate to "managing playlists"

LOW COHESION: Random Service
────────────────────────────────────────────
• Create playlist
• Process payment
• Send notification
• Resize image
• Calculate tax

These have nothing to do with each other!
```

**Why High Cohesion Matters:**

1. **Easier to Understand**: All code in service serves related purpose
2. **Easier to Change**: Changes typically affect one service
3. **Easier to Test**: Test related functionality together
4. **Better Team Ownership**: Team becomes expert in one domain

### Understanding Coupling

**Coupling**: How dependent services are on each other.

**Low Coupling (Good)**: Services can change independently
**High Coupling (Bad)**: Changes ripple across many services

**Types of Coupling (Worst to Best):**

#### 1. Content Coupling (Worst) ❌

One service directly accesses another service's internal data.

```
❌ EXAMPLE: Content Coupling

// Payment Service directly queries Order Service's database
const orderDB = connectTo('order-service-database');
const result = await orderDB.query(
  'SELECT total, status FROM orders WHERE order_id = ?',
  [orderId]
);

Problem: Payment Service knows:
• Order Service database location
• Table names
• Column names
• Database type
If any of these change, Payment Service breaks!
```

#### 2. Common Coupling ❌

Multiple services share access to the same global data.

```
❌ EXAMPLE: Common Coupling

// Shared database between services
┌──────────────┐     ┌──────────────┐
│ Order Service│     │ Billing Svc  │
└──────┬───────┘     └──────┬───────┘
       │                    │
       └────────┬───────────┘
                │
        ┌───────▼────────┐
        │ Shared Database│
        │ • orders       │
        │ • invoices     │
        │ • customers    │
        └────────────────┘

Problem: Both services affected by schema changes
```

#### 3. External Coupling ⚠️

Services depend on externally imposed data formats.

```
⚠️ EXAMPLE: External Coupling

// All services must use specific date format
{
  "orderId": "12345",
  "createdAt": "20231215T143022Z"  // ISO 8601 required
}

Problem: Changing date format requires updating all services
Better: Each service can accept multiple formats internally
```

#### 4. Control Coupling ⚠️

One service controls the behavior of another by passing control information.

```
⚠️ EXAMPLE: Control Coupling

// Caller controls what Order Service does
POST /orders
{
  "orderId": "12345",
  "action": "validate_inventory_then_process_payment_then_ship"
}

Problem: Caller knows Order Service's internal workflow
Better: Order Service decides its own workflow
```

#### 5. Data Coupling (Best) ✅

Services share only necessary data through well-defined interfaces.

```
✅ EXAMPLE: Data Coupling

// Payment Service gets only needed data
GET /orders/12345
Response:
{
  "orderId": "12345",
  "total": 99.99,
  "currency": "USD"
}

Good: Minimal, stable interface
```

### The Coupling-Cohesion Balance

**Goal**: High cohesion within services, low coupling between services.

```
┌─────────────────┐          ┌─────────────────┐
│  Order Service  │          │ Payment Service │
│  ┌───────────┐  │          │  ┌───────────┐  │
│  │ Create    │  │          │  │ Process   │  │
│  │ Update    │◄─┼──────────┼──┤ Payment   │  │
│  │ Cancel    │  │          │  │ Refund    │  │
│  │ Track     │  │  Thin    │  │ Validate  │  │
│  └───────────┘  │  API     │  └───────────┘  │
│                 │  Call    │                 │
│ High Cohesion   │          │ High Cohesion   │
│ (related logic) │          │ (related logic) │
└─────────────────┘          └─────────────────┘
         Low Coupling
    (minimal dependencies)
```

**Real-World Example: Netflix**

```
✅ GOOD DESIGN

┌─────────────────────────┐  ┌─────────────────────────┐
│ Recommendation Service  │  │  Video Playback Service │
│                         │  │                         │
│ HIGH COHESION:          │  │ HIGH COHESION:          │
│ • Analyze viewing       │  │ • Stream video          │
│ • Build user profile    │  │ • Handle buffering      │
│ • Generate suggestions  │  │ • Adjust quality        │
│ • Rank content          │  │ • Track progress        │
└────────┬────────────────┘  └────────┬────────────────┘
         │                            │
         └──────── LOW COUPLING ──────┘
              (Just need videoId)
```

## Domain-Driven Design (DDD) for Finding Boundaries

**Domain-Driven Design** is a methodology created by Eric Evans that provides powerful tools for identifying service boundaries.

### What is a Domain?

**Domain**: A sphere of knowledge or activity. The subject area your software relates to.

**Example Domains:**
- **E-Commerce**: Buying and selling products online
- **Healthcare**: Patient care, medical records, appointments
- **Banking**: Accounts, transactions, loans, investments

### Key DDD Concepts

#### 1. Ubiquitous Language

**Definition**: A common, shared language used by both developers and domain experts (business people).

**Why It Matters**: Eliminates translation between "business speak" and "tech speak".

**Example: E-Commerce**

```
❌ WITHOUT Ubiquitous Language:

Business Person: "When a customer reserves items..."
Developer: "Oh, you mean when they PUT to the cart endpoint..."
Business: "No, I mean before checkout..."
Developer: "So the shopping cart object in memory?"
Business: "I don't know what that means..."

✅ WITH Ubiquitous Language:

Agreed Terms:
• Shopping Cart: Temporary collection of items before purchase
• Order: Confirmed purchase after payment
• Checkout: Process of converting cart to order
• Reservation: Temporarily holding inventory for a cart

Everyone uses these exact terms in:
• Meetings
• Code (class names, method names)
• Database tables
• API endpoints
```

**Code Example:**

```javascript
// Code reflects ubiquitous language
class ShoppingCart {
  addItem(productId, quantity) { }
  removeItem(productId) { }
  checkout() { 
    return new Order(this.items);
  }
}

class Order {
  constructor(items) {
    this.items = items;
    this.status = 'pending';
  }
  confirmPayment() { }
  ship() { }
}
```

#### 2. Bounded Contexts: The Key to Service Boundaries

**Bounded Context**: A boundary within which a particular model is defined and applicable.

**This is the most important concept for microservice boundaries!**

**Key Insight**: The same word can mean different things in different contexts.

**Example: "Customer" in Different Contexts**

```
SALES CONTEXT:
┌─────────────────────────────────┐
│ Customer:                       │
│ • Name                          │
│ • Contact info                  │
│ • Sales history                 │
│ • Preferred products            │
│ • Credit limit                  │
│ • Assigned sales rep            │
└─────────────────────────────────┘

SUPPORT CONTEXT:
┌─────────────────────────────────┐
│ Customer:                       │
│ • Name                          │
│ • Contact info                  │
│ • Open tickets                  │
│ • Issue history                 │
│ • Support tier (basic/premium)  │
│ • Assigned support agent        │
└─────────────────────────────────┘

SHIPPING CONTEXT:
┌─────────────────────────────────┐
│ Customer:                       │
│ • Name                          │
│ • Shipping addresses            │
│ • Delivery preferences          │
│ • Package tracking history      │
└─────────────────────────────────┘
```

**Different Contexts, Different Models!** Each context needs different customer information.

**Anti-Pattern: One "God" Customer Model**

```
❌ TRYING TO UNIFY ALL CONTEXTS:

class Customer {
  // Sales fields
  name;
  salesHistory;
  creditLimit;
  salesRep;
  
  // Support fields
  openTickets;
  supportTier;
  supportAgent;
  
  // Shipping fields
  shippingAddresses;
  deliveryPreferences;
  
  // ... 50 more fields
}

Problems:
• Impossible to maintain
• Changes affect everyone
• Nobody understands the whole thing
• Most fields unused in each context
```

**Solution: Separate Bounded Contexts**

```
✅ SEPARATE MODELS PER CONTEXT:

// Sales Context
class SalesCustomer {
  customerId;
  name;
  salesHistory;
  creditLimit;
}

// Support Context
class SupportCustomer {
  customerId;
  name;
  openTickets;
  supportTier;
}

// Shipping Context
class ShipmentRecipient {
  customerId;
  name;
  addresses;
}

Each context has its own model!
Contexts communicate via customerId reference.
```

#### 3. Context Mapping

**Context Map**: Visual representation of how bounded contexts relate and communicate.

**Real-World Example: Online Bookstore**

```
┌─────────────────────┐
│  Catalog Context    │
│  (Product Service)  │
│                     │
│  • Books            │
│  • Authors          │
│  • Categories       │
│  • Reviews          │
│  • Inventory        │
└──────────┬──────────┘
           │
           │ productId
           │
           ▼
┌─────────────────────┐         ┌─────────────────────┐
│  Shopping Context   │─────────▶│  Payment Context    │
│  (Cart Service)     │ orderId │  (Payment Service)  │
│                     │         │                     │
│  • Shopping Cart    │         │  • Credit Cards     │
│  • Cart Items       │         │  • Transactions     │
│  • Checkout         │         │  • Refunds          │
└──────────┬──────────┘         └─────────────────────┘
           │
           │ customerId
           │
           ▼
┌─────────────────────┐
│  Account Context    │
│  (User Service)     │
│                     │
│  • User Accounts    │
│  • Preferences      │
│  • Authentication   │
└─────────────────────┘
```

**Each box = One Bounded Context = One Microservice**

### Applying DDD to Find Service Boundaries

**Step-by-Step Process:**

#### Step 1: Identify Domains and Subdomains

Start by talking to domain experts (business people) and identifying major areas.

**Example: E-Commerce Platform**

```
MAIN DOMAIN: E-Commerce

SUBDOMAINS:
1. Product Management
   • Catalog management
   • Inventory tracking
   • Pricing

2. Customer Management
   • User accounts
   • Preferences
   • Authentication

3. Order Management
   • Cart
   • Checkout
   • Order processing
   • Order tracking

4. Payment Processing
   • Payment methods
   • Transactions
   • Refunds

5. Shipping & Fulfillment
   • Shipping options
   • Tracking
   • Returns

6. Marketing
   • Campaigns
   • Discounts
   • Analytics
```

#### Step 2: Identify Core, Supporting, and Generic Subdomains

**Core Domain**: Your competitive advantage (what makes your business unique)
**Supporting Domain**: Necessary but not differentiating
**Generic Domain**: Common functionality (buy off the shelf)

**Example:**

```
CORE DOMAINS (Build yourself, invest heavily):
├── Product Recommendation Engine
│   → Your secret sauce, unique algorithms
├── Dynamic Pricing
│   → Real-time price optimization
└── Personalized Shopping Experience
    → Custom UI, ML-driven

SUPPORTING DOMAINS (Build, but simple):
├── Product Catalog
├── Shopping Cart
└── Order Management

GENERIC DOMAINS (Use existing solutions):
├── Payment Processing → Use Stripe, PayPal
├── Email Sending → Use SendGrid, Mailgun
└── Authentication → Use Auth0, Okta
```

**Strategic Decision:**

```
Core Domain = Microservice with best engineers, most resources
Supporting = Standard microservice
Generic = Don't build, integrate 3rd party
```

#### Step 3: Define Bounded Contexts

For each subdomain, define what concepts exist and what they mean.

**Example: "Product" in Different Contexts**

```
CATALOG CONTEXT (Product Service):
────────────────────────────────────
Product:
  • productId
  • name
  • description
  • images
  • category
  • manufacturer
  • specifications

Focus: Product information for browsing


INVENTORY CONTEXT (Warehouse Service):
──────────────────────────────────────
Product:
  • sku (Stock Keeping Unit)
  • quantityOnHand
  • warehouseLocation
  • reorderLevel
  • supplierId

Focus: Physical stock management


PRICING CONTEXT (Pricing Service):
──────────────────────────────────
Product:
  • productId
  • basePrice
  • currentPrice (after discounts)
  • pricingHistory
  • competitorPrices
  • priceElasticity

Focus: Dynamic pricing and optimization
```

**Each context = Candidate for a microservice!**

#### Step 4: Identify Aggregates

**Aggregate**: A cluster of domain objects that are treated as a single unit.

**Rules:**
- One aggregate = one transaction boundary
- Only aggregate roots are referenced from outside
- Internal objects can only be accessed through the root

**Example: Order Aggregate**

```
ORDER AGGREGATE:
┌────────────────────────────────────────┐
│ Order (Aggregate Root)                 │
│ ├── orderId (ID)                       │
│ ├── customerId (reference)             │
│ ├── status                             │
│ ├── createdDate                        │
│ │                                      │
│ ├─► OrderItems (collection)            │
│ │   ├── OrderItem                      │
│ │   │   ├── productId (reference)      │
│ │   │   ├── quantity                   │
│ │   │   ├── price                      │
│ │   │                                  │
│ │   └── OrderItem                      │
│ │       ├── productId                  │
│ │       ├── quantity                   │
│ │       ├── price                      │
│ │                                      │
│ └─► ShippingAddress                    │
│     ├── street                         │
│     ├── city                           │
│     ├── zipCode                        │
└────────────────────────────────────────┘

External services can only reference Order by orderId
They cannot directly access OrderItems or ShippingAddress
Everything accessed through Order aggregate root
```

**Code Example:**

```javascript
// ✅ CORRECT: Access through aggregate root
class Order {
  constructor(orderId) {
    this.orderId = orderId;
    this.items = [];
    this.shippingAddress = null;
  }
  
  // Only way to add items
  addItem(productId, quantity, price) {
    // Validation logic here
    if (quantity <= 0) {
      throw new Error("Quantity must be positive");
    }
    this.items.push(new OrderItem(productId, quantity, price));
  }
  
  // Only way to set address
  setShippingAddress(address) {
    this.shippingAddress = address;
  }
  
  // Calculate total through aggregate
  calculateTotal() {
    return this.items.reduce((sum, item) => 
      sum + (item.price * item.quantity), 0
    );
  }
}

// ❌ WRONG: External code creating OrderItems directly
const item = new OrderItem(productId, quantity, price);
order.items.push(item);  // Bypasses validation!
```

**Why Aggregates Matter for Microservices:**

```
One Aggregate = One Transaction = One Microservice Operation

Example:
POST /orders
{
  "customerId": "C123",
  "items": [
    {"productId": "P1", "quantity": 2, "price": 29.99},
    {"productId": "P2", "quantity": 1, "price": 49.99}
  ],
  "shippingAddress": {
    "street": "123 Main St",
    "city": "Springfield"
  }
}

→ Creates entire Order aggregate in one transaction
→ All or nothing (atomic)
→ Maintains consistency
```

#### Step 5: Map Relationships Between Contexts

**Types of Relationships:**

1. **Partnership**: Two contexts work together closely
2. **Shared Kernel**: Two contexts share a small common model
3. **Customer-Supplier**: Downstream depends on upstream
4. **Conformist**: Downstream conforms to upstream's model
5. **Anti-Corruption Layer**: Translate between contexts

**Example: Context Relationships**

```
┌──────────────────┐
│  Order Context   │ ← Customer
│  (Order Service) │
└────────┬─────────┘
         │ depends on
         │
         ▼ Supplier
┌──────────────────┐
│ Product Context  │
│(Product Service) │
└──────────────────┘

Order Service is customer of Product Service
Product Service must provide stable API for Order Service
```

**Anti-Corruption Layer Example:**

```
// Order Service needs product info
// But Product Service has complex, changing API
// Solution: Anti-Corruption Layer

class ProductAPIAdapter {
  // Shields Order Service from Product Service changes
  async getProductInfo(productId) {
    // Call external Product Service API
    const externalProduct = await fetch(
      `https://product-service/api/v1/products/${productId}`
    );
    
    // Transform to Order Service's internal model
    return {
      id: externalProduct.product_id,
      name: externalProduct.product_name,
      price: externalProduct.current_price.amount
    };
  }
}

// Order Service uses simple, stable interface
const product = await productAdapter.getProductInfo("P123");
order.addItem(product.id, product.name, product.price);
```

## Practical Strategies for Defining Service Boundaries

Now let's apply everything we've learned with practical strategies.

### Strategy 1: Start with Business Capabilities

**Approach**: Each service owns a complete business capability.

**Example: Airline System**

```
Business Capabilities:
├── Flight Search & Booking
├── Customer Management
├── Loyalty Program
├── Check-in
├── Baggage Handling
└── Flight Operations

Microservices:
├── Flight Service (search, book, manage flights)
├── Customer Service (accounts, profiles)
├── Loyalty Service (points, rewards, tiers)
├── Check-in Service (online/airport check-in)
├── Baggage Service (track bags, handle issues)
└── Operations Service (crew, aircraft, scheduling)
```

Each service maps directly to a business capability.

### Strategy 2: Event Storming

**Event Storming**: Collaborative workshop technique to discover domain events and boundaries.

**Process:**

```
1. Gather domain experts and developers
2. Use sticky notes to map out:
   ┌──────────┐  ┌──────────┐  ┌──────────┐
   │  Domain  │  │ Commands │  │ External │
   │  Events  │  │ (Actions)│  │ Systems  │
   └──────────┘  └──────────┘  └──────────┘
   (Orange)      (Blue)        (Pink)

3. Place events in chronological order
4. Identify aggregates that handle events
5. Group related events/aggregates into bounded contexts
```

**Example: Order Processing Event Storm**

```
Timeline of Events:
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ Item Added      │ ──▶ │ Cart Viewed     │ ──▶ │ Checkout        │
│ to Cart         │     │                 │     │ Started         │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                                                │
        ▼                                                ▼
┌─────────────────┐                              ┌─────────────────┐
│ Item Removed    │                              │ Order Created   │
│ from Cart       │                              │                 │
└─────────────────┘                              └─────────────────┘
                                                         │
                                                         ▼
                                                  ┌─────────────────┐
                                                  │ Payment         │
                                                  │ Processed       │
                                                  └─────────────────┘
                                                         │
                                                         ▼
                                                  ┌─────────────────┐
                                                  │ Order           │
                                                  │ Confirmed       │
                                                  └─────────────────┘

Bounded Contexts Identified:
─────────────────────────────
Shopping Context: Item Added to Cart, Item Removed, Cart Viewed
Order Context: Checkout Started, Order Created, Order Confirmed
Payment Context: Payment Processed
```

### Strategy 3: Look for Volatility

**Principle**: Things that change for different reasons should be separate services.

**Example: Product Catalog**

```
SCENARIO:
Product information changes rarely (descriptions, specs)
Product pricing changes frequently (promotions, demand)
Product inventory changes constantly (sales, restocking)

SOLUTION: Three Services
┌────────────────────┐
│ Product Service    │  ← Changes: Rarely
│ • Names            │
│ • Descriptions     │
│ • Specifications   │
└────────────────────┘

┌────────────────────┐
│ Pricing Service    │  ← Changes: Frequently
│ • Base prices      │
│ • Discounts        │
│ • Promotions       │
└────────────────────┘

┌────────────────────┐
│ Inventory Service  │  ← Changes: Constantly
│ • Stock levels     │
│ • Warehouse info   │
│ • Reservations     │
└────────────────────┘
```

**Benefit**: Can update/deploy each at different rates without affecting others.

### Strategy 4: Look for Different Scalability Needs

**Principle**: Services with different load characteristics should be separate.

**Example: Video Streaming Platform**

```
SERVICE CHARACTERISTICS:

┌─────────────────────────┐
│ Video Streaming Service │
│ • Requests: 10M/second  │  ← Needs massive scale
│ • Data: Heavy bandwidth │  ← Expensive operations
│ • Stateless             │  ← Easy to scale
└─────────────────────────┘

┌─────────────────────────┐
│ User Profile Service    │
│ • Requests: 1k/second   │  ← Lower scale
│ • Data: Light           │  ← Cheap operations
│ • Stateful (auth)       │  ← Harder to scale
└─────────────────────────┘

STRATEGY:
• Deploy 1000 instances of Streaming Service
• Deploy 10 instances of Profile Service
• Cost-efficient, right-sized
```

### Strategy 5: The "Team Size" Rule

**Conway's Law Application**: One microservice per team.

**Guideline**: If a team can own it end-to-end, it's probably the right size.

```
TEAM: E-Commerce Product Team (8 people)

Can Own:
├── Product Catalog Service
├── Product Search Service  
└── Product Review Service

Cannot Own:
├── All of E-Commerce (too big)
└── Single REST endpoint (too small)

Sweet Spot: 2-5 related services per team
```

## Common Mistakes and Anti-Patterns

### Mistake 1: Microservices Based on Technical Layers

```
❌ WRONG: Technical Decomposition

├── UI Service (all web pages)
├── Business Logic Service (all business rules)
├── Data Service (all database access)

Why it's bad:
• Every feature touches all three services
• Tight coupling, no independence
• This is a distributed monolith!
```

### Mistake 2: Too Fine-Grained (Nanoservices)

```
❌ WRONG: Too Many Tiny Services

├── GetUserService
├── UpdateUserService  
├── DeleteUserService
├── CreateUserService
├── ValidateUserEmailService
├── HashUserPasswordService

Why it's bad:
• Excessive network overhead
• Hard to maintain
• No cohesion
• Operational nightmare (100s of services)
```

### Mistake 3: God Services

```
❌ WRONG: One Service Does Everything

├── UserService
    • User registration
    • Authentication
    • Password reset
    • User preferences
    • Order history
    • Payment methods
    • Shipping addresses
    • Reviews written
    • Friend connections
    • Messages sent
    • ... 50 more features

Why it's bad:
• Large, hard to change
• Team bottleneck
• Can't scale specific features
• Defeats microservices purpose
```

### Mistake 4: Shared Databases

```
❌ WRONG: Services Share Database

┌─────────────┐    ┌─────────────┐
│ OrderService│    │BillingService│
└──────┬──────┘    └──────┬──────┘
       │                  │
       └────────┬─────────┘
                │
         ┌──────▼──────┐
         │   Database  │
         │  • orders   │
         │  • invoices │
         └─────────────┘

Why it's bad:
• Tight coupling at data level
• Schema changes affect both
• Can't deploy independently
• Lost information hiding
```

## Summary and Key Takeaways

### Core Principles

1. **Information Hiding**: Each service exposes only a stable interface, hiding implementation details

2. **High Cohesion**: Related functionality grouped together within a service

3. **Low Coupling**: Minimal dependencies between services

4. **Bounded Contexts**: Clear boundaries where specific models apply

5. **Business Alignment**: Services organized around business capabilities, not technical layers

### DDD Tools for Finding Boundaries

```
1. Ubiquitous Language → Common vocabulary
2. Bounded Contexts → Service boundaries
3. Aggregates → Transaction boundaries
4. Context Maps → Service relationships
5. Domain Events → Integration points
```

### Practical Strategies

```
✓ Start with business capabilities
✓ Use event storming
✓ Separate by volatility (change frequency)
✓ Separate by scalability needs
✓ One service per team (Conway's Law)
✓ Core domains get most investment
```

### Quality Checklist

**Is this a good service boundary?**

✅ **Yes if:**
- Service has high cohesion (related features)
- Service has low coupling (few dependencies)
- Service models one bounded context
- Service can be owned by one team
- Service can be deployed independently
- Service has a clear business purpose

❌ **No if:**
- Service is just a technical layer
- Service shares a database
- Service is too small (function-level)
- Service requires coordinated deployment
- Service has unclear purpose

### The Path Forward

```
Chapter 2: How to Model Microservices ✓
    ↓
Chapter 3: Splitting the Monolith
    → Apply these principles to existing systems
    → Learn migration strategies
    ↓
Chapter 4: Microservice Communication Styles
    → How services interact
```

## Practical Exercise

**Scenario**: You're designing a food delivery platform (like Uber Eats).

**Task**: Identify microservices using DDD principles.

**Steps:**

1. **List Business Capabilities:**
   - Restaurant management
   - Menu management
   - Customer ordering
   - Delivery management
   - Payment processing
   - Reviews and ratings

2. **Identify Bounded Contexts:**
   - What does "order" mean in each context?
   - What does "customer" mean in each context?

3. **Draw Service Boundaries:**
   - One service per bounded context
   - Show how they communicate

**Try it yourself before looking at the answer!**

**Example Solution:**

```
┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│ Restaurant Service  │  │   Order Service     │  │  Delivery Service   │
│                     │  │                     │  │                     │
│ • Restaurant info   │  │ • Place order       │  │ • Assign driver     │
│ • Operating hours   │  │ • Order status      │  │ • Track delivery    │
│ • Menus & items     │  │ • Order history     │  │ • ETA calculation   │
│ • Menu updates      │  │                     │  │ • Route optimization│
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘

┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│  Customer Service   │  │  Payment Service    │  │   Review Service    │
│                     │  │                     │  │                     │
│ • User accounts     │  │ • Process payment   │  │ • Rate restaurant   │
│ • Preferences       │  │ • Store cards       │  │ • Rate driver       │
│ • Addresses         │  │ • Refunds           │  │ • View reviews      │
│ • Authentication    │  │                     │  │ • Moderate content  │
└─────────────────────┘  └─────────────────────┘  └─────────────────────┘
```

Each service:
- Models one bounded context
- Has high cohesion
- Can be deployed independently
- Owned by one team

---

**Congratulations!** You now have the tools to model effective microservice boundaries. Next, we'll learn how to split an existing monolithic application using these principles.
