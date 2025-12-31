# Chapter 13: Scaling

## Introduction

Your microservices system is successful—users are flooding in! But can your architecture handle 10x the traffic? 100x? Building a system that works for 100 users is different from one that serves 100 million.

Consider this scenario:
```
Monday:     100 users → System works great
Tuesday:  1,000 users → Response time increases
Wednesday: 10,000 users → Some requests timing out
Thursday: 100,000 users → System crashes

What happened?
• Database became bottleneck
• Services couldn't handle load
• Cache ineffective
• No horizontal scaling
```

This chapter explores:
- **Horizontal vs Vertical Scaling**: Scale out or scale up?
- **Database Scaling**: Sharding, replication, read replicas
- **Caching Strategies**: Redis, CDN, cache patterns
- **Load Balancing**: Distributing traffic effectively
- **Auto-Scaling**: Automatic capacity adjustment
- **Performance Optimization**: Finding and fixing bottlenecks

By the end, you'll know how to build systems that scale from hundreds to millions of users.

## Horizontal vs Vertical Scaling

### Vertical Scaling (Scale Up)

**Vertical scaling**: Add more resources to existing servers.

```
Before:
┌────────────────┐
│   Server       │
│  2 CPU cores   │
│  4 GB RAM      │
└────────────────┘

After (Scale Up):
┌────────────────┐
│   Server       │
│  16 CPU cores  │
│  64 GB RAM     │
└────────────────┘

Advantages:
✓ Simple (no code changes)
✓ No distributed complexity
✓ Maintains data consistency

Disadvantages:
✗ Hardware limits (can't scale infinitely)
✗ Expensive (exponential cost increase)
✗ Single point of failure
✗ Downtime during upgrades
```

### Horizontal Scaling (Scale Out)

**Horizontal scaling**: Add more servers.

```
Before:
┌────────────────┐
│   Server 1     │
│  2 CPU cores   │
│  4 GB RAM      │
└────────────────┘

After (Scale Out):
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│   Server 1     │  │   Server 2     │  │   Server 3     │
│  2 CPU cores   │  │  2 CPU cores   │  │  2 CPU cores   │
│  4 GB RAM      │  │  4 GB RAM      │  │  4 GB RAM      │
└────────────────┘  └────────────────┘  └────────────────┘

Advantages:
✓ Linear scaling (add more servers)
✓ No single point of failure
✓ Cost-effective (commodity hardware)
✓ No downtime during scaling

Disadvantages:
✗ More complex (distributed system)
✗ Requires stateless services
✗ Data consistency challenges
✗ Network overhead
```

### Which to Choose?

```
Use Vertical Scaling when:
• Quick fix needed
• Application can't be distributed
• Database with complex transactions
• Early stage (small scale)

Use Horizontal Scaling when:
• Need linear scalability
• High availability required
• Cost-effective growth
• Stateless services (microservices!)

Best Practice: Both!
• Start with vertical scaling (easier)
• Design for horizontal scaling (future-proof)
• Use vertical for databases, horizontal for services
```

## The Scale Cube

**The Scale Cube** defines three dimensions of scaling.

```
┌─────────────────────────────────────────┐
│           Scale Cube                    │
├─────────────────────────────────────────┤
│                                         │
│           Z-Axis (Data)                 │
│                ↑                        │
│                │                        │
│                │                        │
│                │                        │
│  Y-Axis ───────┼─────── X-Axis          │
│ (Function)     │        (Cloning)       │
│                │                        │
│                │                        │
└─────────────────────────────────────────┘

X-Axis: Horizontal duplication (cloning)
Y-Axis: Functional decomposition (microservices)
Z-Axis: Data partitioning (sharding)
```

### X-Axis: Horizontal Duplication

```
Clone identical instances

┌─────────────┐
│Load Balancer│
└──────┬──────┘
   ┌───┴───┬────────┬────────┐
   ↓       ↓        ↓        ↓
┌──────┐┌──────┐┌──────┐┌──────┐
│Svc 1 ││Svc 2 ││Svc 3 ││Svc 4 │ ← All identical
└──────┘└──────┘└──────┘└──────┘

Each instance handles any request
Easy to implement
Most common scaling approach
```

### Y-Axis: Functional Decomposition

```
Split by function (microservices!)

┌─────────────┐
│API Gateway  │
└──────┬──────┘
   ┌───┴───┬────────┬────────┐
   ↓       ↓        ↓        ↓
┌──────┐┌──────┐┌──────┐┌──────┐
│User  ││Product││Order││Payment│ ← Different functions
│Svc   ││Svc   ││Svc  ││Svc   │
└──────┘└──────┘└──────┘└──────┘

Each service handles specific domain
Already done with microservices!
```

### Z-Axis: Data Partitioning (Sharding)

```
Split by data

Users A-M                    Users N-Z
┌──────────────┐            ┌──────────────┐
│User Service 1│            │User Service 2│
└──────┬───────┘            └──────┬───────┘
       ↓                           ↓
┌──────────────┐            ┌──────────────┐
│  Database 1  │            │  Database 2  │
│ (Users A-M)  │            │ (Users N-Z)  │
└──────────────┘            └──────────────┘

Each shard handles subset of data
Enables massive scale
Most complex to implement
```

## Database Scaling

### Read Replicas

```
Problem: Read-heavy workload (95% reads, 5% writes)

Solution: Read replicas

       Writes (5%)
           ↓
    ┌──────────────┐
    │Primary (R/W) │
    └──────┬───────┘
           │ Replication
      ┌────┼────┬──────┐
      ↓    ↓    ↓      ↓
  ┌────┐┌────┐┌────┐┌────┐
  │Rep1││Rep2││Rep3││Rep4│ ← Read-only
  └─┬──┘└─┬──┘└─┬──┘└─┬──┘
    │     │     │     │
    └─────┴─────┴─────┘
     Reads (95%)

Benefits:
• Distribute read load across replicas
• Primary handles writes only
• Replicas can be in different regions (lower latency)
```

**Implementation (PostgreSQL):**

```go
// database.go
package main

import (
	"database/sql"
	"fmt"
	"math/rand"

	_ "github.com/lib/pq"
)

// Database URLs
const (
	PRIMARY_DB = "postgres://user:pass@primary:5432/db?sslmode=disable"
)

var REPLICA_DBS = []string{
	"postgres://user:pass@replica1:5432/db?sslmode=disable",
	"postgres://user:pass@replica2:5432/db?sslmode=disable",
	"postgres://user:pass@replica3:5432/db?sslmode=disable",
}

// Database connections
var (
	primaryDB   *sql.DB
	replicaDBs  []*sql.DB
)

func init() {
	// Initialize primary
	var err error
	primaryDB, err = sql.Open("postgres", PRIMARY_DB)
	if err != nil {
		panic(err)
	}

	// Initialize replicas
	for _, replicaURL := range REPLICA_DBS {
		db, err := sql.Open("postgres", replicaURL)
		if err != nil {
			panic(err)
		}
		replicaDBs = append(replicaDBs, db)
	}
}

func getWriteDB() *sql.DB {
	// Get connection for writes (primary)
	return primaryDB
}

func getReadDB() *sql.DB {
	// Get connection for reads (random replica)
	return replicaDBs[rand.Intn(len(replicaDBs))]
}

type User struct {
	ID    int
	Email string
	Name  string
}

// Usage in application

func GetUser(userID int) (*User, error) {
	// Read operation → Use replica
	db := getReadDB()

	var user User
	err := db.QueryRow(
		"SELECT id, email, name FROM users WHERE id = $1",
		userID,
	).Scan(&user.ID, &user.Email, &user.Name)

	if err != nil {
		return nil, err
	}

	return &user, nil
}

func CreateUser(email, name string) (*User, error) {
	// Write operation → Use primary
	db := getWriteDB()

	var user User
	err := db.QueryRow(
		"INSERT INTO users (email, name) VALUES ($1, $2) RETURNING id, email, name",
		email, name,
	).Scan(&user.ID, &user.Email, &user.Name)

	if err != nil {
		return nil, err
	}

	return &user, nil
}

func UpdateUser(userID int, name string) (*User, error) {
	// Write operation → Use primary
	db := getWriteDB()

	var user User
	err := db.QueryRow(
		"UPDATE users SET name = $1 WHERE id = $2 RETURNING id, email, name",
		name, userID,
	).Scan(&user.ID, &user.Email, &user.Name)

	if err != nil {
		return nil, err
	}

	return &user, nil
}
```

### Database Sharding

**Sharding**: Partition data across multiple databases.

```
Sharding Strategies:

1. Range-Based Sharding:
   Users 1-10000    → Shard 1
   Users 10001-20000 → Shard 2
   Users 20001-30000 → Shard 3
   
   Simple but uneven distribution

2. Hash-Based Sharding:
   hash(user_id) % 3
   → 0: Shard 1
   → 1: Shard 2
   → 2: Shard 3
   
   Even distribution, but hard to add shards

3. Geographic Sharding:
   US users      → US Shard
   EU users      → EU Shard
   Asia users    → Asia Shard
   
   Good for compliance, uneven load

4. Directory-Based Sharding:
   Lookup table maps user to shard
   user_id → shard_id
   
   Flexible but lookup overhead
```

**Implementation:**

```go
// sharding.go
package main

import (
	"crypto/md5"
	"database/sql"
	"encoding/hex"
	"fmt"
	"math/big"

	_ "github.com/lib/pq"
)

// ShardManager manages database sharding
type ShardManager struct {
	shards    []*sql.DB
	numShards int
}

// NewShardManager creates a new shard manager
func NewShardManager(shardConfigs []string) (*ShardManager, error) {
	shards := make([]*sql.DB, 0, len(shardConfigs))

	for _, config := range shardConfigs {
		db, err := sql.Open("postgres", config)
		if err != nil {
			return nil, fmt.Errorf("failed to open shard: %w", err)
		}
		shards = append(shards, db)
	}

	return &ShardManager{
		shards:    shards,
		numShards: len(shards),
	}, nil
}

// GetShardID determines which shard for given key (hash-based)
func (sm *ShardManager) GetShardID(shardKey interface{}) int {
	// Hash the key
	keyStr := fmt.Sprintf("%v", shardKey)
	hash := md5.Sum([]byte(keyStr))
	hashStr := hex.EncodeToString(hash[:])

	// Convert to integer
	hashInt := new(big.Int)
	hashInt.SetString(hashStr, 16)

	// Modulo to get shard ID
	shardID := new(big.Int).Mod(hashInt, big.NewInt(int64(sm.numShards)))
	return int(shardID.Int64())
}

// GetShard gets database for given key
func (sm *ShardManager) GetShard(shardKey interface{}) *sql.DB {
	shardID := sm.GetShardID(shardKey)
	return sm.shards[shardID]
}

// Initialize shard manager
var shardManager *ShardManager

func init() {
	var err error
	shardManager, err = NewShardManager([]string{
		"postgres://user:pass@shard1:5432/db?sslmode=disable",
		"postgres://user:pass@shard2:5432/db?sslmode=disable",
		"postgres://user:pass@shard3:5432/db?sslmode=disable",
	})
	if err != nil {
		panic(err)
	}
}

// Usage

func GetUserFromShard(userID int) (*User, error) {
	// Get user from appropriate shard
	db := shardManager.GetShard(userID)

	var user User
	err := db.QueryRow(
		"SELECT id, email, name FROM users WHERE id = $1",
		userID,
	).Scan(&user.ID, &user.Email, &user.Name)

	if err != nil {
		return nil, err
	}

	return &user, nil
}

func CreateUserInShard(userID int, email, name string) (*User, error) {
	// Create user in appropriate shard
	db := shardManager.GetShard(userID)

	var user User
	err := db.QueryRow(
		"INSERT INTO users (id, email, name) VALUES ($1, $2, $3) RETURNING id, email, name",
		userID, email, name,
	).Scan(&user.ID, &user.Email, &user.Name)

	if err != nil {
		return nil, err
	}

	return &user, nil
}

// Cross-shard queries (scatter-gather)
func SearchUsers(namePattern string) ([]User, error) {
	// Search across all shards
	results := make([]User, 0)

	// Query each shard
	for _, shard := range shardManager.shards {
		rows, err := shard.Query(
			"SELECT id, email, name FROM users WHERE name LIKE $1",
			"%"+namePattern+"%",
		)
		if err != nil {
			return nil, err
		}
		defer rows.Close()

		for rows.Next() {
			var user User
			if err := rows.Scan(&user.ID, &user.Email, &user.Name); err != nil {
				return nil, err
			}
			results = append(results, user)
		}

		if err := rows.Err(); err != nil {
			return nil, err
		}
	}

	return results, nil
}
```

**Challenges with Sharding:**

```
Problems:
1. Cross-shard joins
   • Can't join data across shards
   • Need application-level joins

2. Distributed transactions
   • Two-phase commit complex
   • Use sagas instead

3. Rebalancing
   • Adding/removing shards difficult
   • Need consistent hashing

4. Hotspots
   • Popular users create uneven load
   • May need rebalancing

Solutions:
• Consistent hashing (easier rebalancing)
• Denormalization (avoid joins)
• Application-level joins
• Careful shard key selection
```

### Consistent Hashing

**Consistent hashing** enables easier rebalancing when adding/removing shards.

```
Traditional Hashing:
hash(key) % 3 = shard_id

Problem: Add shard (now 4 total)
hash(key) % 4 = different shard_id!
→ All keys need to move!

Consistent Hashing:
Hash ring (0 to 2^32)
┌─────────────────────────────────┐
│         Hash Ring               │
│                                 │
│  Shard1 (position 1000)         │
│     │                           │
│     ↓                           │
│  ◯─────────────────◯────────────│
│  │    Keys        Shard2       │
│  │                (position     │
│  │                 20000)       │
│  │                              │
│  ◯─────────────────────────────┤
│  Shard3 (position 50000)       │
└─────────────────────────────────┘

Key is assigned to next shard clockwise

Add new shard:
Only keys between new shard and previous shard move!
~1/4 of keys (not 100%)
```

## Caching Strategies

**Caching** dramatically improves performance and reduces database load.

```
Without Cache:
Every request → Database
Response time: 100ms
Database load: High

With Cache:
First request → Database → Cache (100ms)
Next requests → Cache (1ms)
Response time: 1ms (99% faster!)
Database load: Low
```

### Cache Layers

```
┌──────────────────────────────────────┐
│          Client                      │
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│       Browser Cache                  │ ← Fastest (0ms)
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│       CDN Cache                      │ ← Fast (10-50ms)
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│     API Gateway Cache                │ ← Fast (1-5ms)
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│   Application Cache (Redis)          │ ← Fast (1-2ms)
└──────────────┬───────────────────────┘
               ↓
┌──────────────────────────────────────┐
│   Database Query Cache               │ ← Slow (10-100ms)
└──────────────────────────────────────┘

Cache at multiple layers for maximum benefit
```

### Redis Caching

```go
// cache.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/go-redis/redis/v8"
)

var (
	ctx         = context.Background()
	redisClient *redis.Client
)

func init() {
	// Redis client
	redisClient = redis.NewClient(&redis.Options{
		Addr:     "redis:6379",
		Password: "", // no password
		DB:       0,  // default DB
	})
}

// CacheGet retrieves value from cache
func CacheGet(key string, result interface{}) error {
	val, err := redisClient.Get(ctx, key).Result()
	if err == redis.Nil {
		return fmt.Errorf("cache miss")
	} else if err != nil {
		return err
	}

	return json.Unmarshal([]byte(val), result)
}

// CacheSet stores value in cache with TTL
func CacheSet(key string, value interface{}, ttl time.Duration) error {
	jsonData, err := json.Marshal(value)
	if err != nil {
		return err
	}

	return redisClient.Set(ctx, key, jsonData, ttl).Err()
}

// CacheDelete removes key from cache
func CacheDelete(key string) error {
	return redisClient.Del(ctx, key).Err()
}

// Usage with manual caching

func GetUserCached(userID int) (map[string]interface{}, error) {
	// Generate cache key
	cacheKey := fmt.Sprintf("user:%d", userID)

	// Try to get from cache
	var cached map[string]interface{}
	err := CacheGet(cacheKey, &cached)
	if err == nil {
		fmt.Printf("Cache HIT: %s\n", cacheKey)
		return cached, nil
	}

	// Cache miss, get from database
	fmt.Printf("Cache MISS: %s\n", cacheKey)
	user, err := GetUser(userID)
	if err != nil {
		return nil, err
	}

	// Convert to map for caching
	result := map[string]interface{}{
		"id":    user.ID,
		"email": user.Email,
		"name":  user.Name,
	}

	// Store in cache (5 minutes TTL)
	if err := CacheSet(cacheKey, result, 5*time.Minute); err != nil {
		fmt.Printf("Failed to cache: %v\n", err)
	}

	return result, nil
}

type Product struct {
	ID    int     `json:"id"`
	Name  string  `json:"name"`
	Price float64 `json:"price"`
}

func GetProductCached(productID int) (*Product, error) {
	// Generate cache key
	cacheKey := fmt.Sprintf("product:%d", productID)

	// Try to get from cache
	var cached Product
	err := CacheGet(cacheKey, &cached)
	if err == nil {
		fmt.Printf("Cache HIT: %s\n", cacheKey)
		return &cached, nil
	}

	// Cache miss, get from database
	fmt.Printf("Cache MISS: %s\n", cacheKey)
	product, err := getProductFromDB(productID)
	if err != nil {
		return nil, err
	}

	// Store in cache (1 hour TTL)
	if err := CacheSet(cacheKey, product, 1*time.Hour); err != nil {
		fmt.Printf("Failed to cache: %v\n", err)
	}

	return product, nil
}

// Cache invalidation
func UpdateUserCached(userID int, name string) (*User, error) {
	// Update user in database
	user, err := UpdateUser(userID, name)
	if err != nil {
		return nil, err
	}

	// Invalidate cache
	cacheKey := fmt.Sprintf("user:%d", userID)
	if err := CacheDelete(cacheKey); err != nil {
		fmt.Printf("Failed to invalidate cache: %v\n", err)
	}

	return user, nil
}

func getProductFromDB(productID int) (*Product, error) {
	// Placeholder - query database
	return &Product{
		ID:    productID,
		Name:  "Sample Product",
		Price: 99.99,
	}, nil
}
```

### Cache Patterns

```
1. Cache-Aside (Lazy Loading):
   Application checks cache first
   ┌─────┐ 1. Get   ┌───────┐
   │ App │ ───────→ │ Cache │
   └──┬──┘          └───┬───┘
      │                 │
      │ 2. Miss         │
      │ ←───────────────┘
      │
      │ 3. Get     ┌────────┐
      └─────────→  │   DB   │
                   └────┬───┘
      4. Return         │
      ←─────────────────┘
      │
      │ 5. Set     ┌───────┐
      └─────────→  │ Cache │
                   └───────┘

2. Write-Through:
   Write to cache and database simultaneously
   ┌─────┐ 1. Write ┌───────┐
   │ App │ ───────→ │ Cache │
   └─────┘          └───┬───┘
                        │
                        │ 2. Write
                        ↓
                   ┌────────┐
                   │   DB   │
                   └────────┘

3. Write-Behind (Write-Back):
   Write to cache, async write to database
   ┌─────┐ 1. Write ┌───────┐
   │ App │ ───────→ │ Cache │
   └─────┘          └───┬───┘
                        │
                        │ 2. Async
                        ↓
                   ┌────────┐
                   │   DB   │
                   └────────┘

4. Refresh-Ahead:
   Proactively refresh cache before expiration
   ┌───────┐ TTL expiring soon ┌────────┐
   │ Cache │ ───────────────→  │ Worker │
   └───────┘                   └────┬───┘
                                    │
                                    │ Refresh
                                    ↓
                               ┌────────┐
                               │   DB   │
                               └────────┘
```

### Cache Invalidation

```
"There are only two hard things in Computer Science:
cache invalidation and naming things."
- Phil Karlton

Strategies:

1. Time-To-Live (TTL):
   • Set expiration time
   • Simple but may serve stale data
   • Good for rarely-changing data

2. Explicit Invalidation:
   • Delete cache on update
   • Always fresh data
   • More complex code

3. Event-Based Invalidation:
   • Listen to update events
   • Invalidate relevant caches
   • Decoupled but complex

4. Version-Based:
   • Include version in cache key
   • Bump version on update
   • No explicit invalidation needed
```

**Implementation:**

```go
// cache_invalidation.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"strconv"
	"time"

	"github.com/go-redis/redis/v8"
)

// 1. TTL-based (simplest)
func GetUserWithTTL(userID int) (map[string]interface{}, error) {
	cacheKey := fmt.Sprintf("user:%d", userID)
	cached, err := redisClient.Get(ctx, cacheKey).Result()

	if err == nil {
		var user map[string]interface{}
		if err := json.Unmarshal([]byte(cached), &user); err == nil {
			return user, nil
		}
	}

	user := fetchUserFromDB(userID)
	jsonData, _ := json.Marshal(user)
	redisClient.SetEX(ctx, cacheKey, jsonData, 5*time.Minute) // 5 min TTL
	return user, nil
}

// 2. Explicit invalidation
func UpdateUserWithInvalidation(userID int, name string) (map[string]interface{}, error) {
	user := updateUserInDB(userID, name)

	// Invalidate cache
	cacheKey := fmt.Sprintf("user:%d", userID)
	redisClient.Del(ctx, cacheKey)

	return user, nil
}

// 3. Event-based invalidation
func SetupCacheInvalidation(eventBus *EventBus) {
	// Listen to user update events and invalidate cache
	eventBus.Subscribe("user.updated", func(event map[string]interface{}) {
		userID := event["user_id"].(int)
		cacheKey := fmt.Sprintf("user:%d", userID)
		redisClient.Del(ctx, cacheKey)
	})
}

// 4. Version-based
func GetUserVersioned(userID int) (map[string]interface{}, error) {
	// Get current version
	versionKey := fmt.Sprintf("user:%d:version", userID)
	version, err := redisClient.Get(ctx, versionKey).Int()
	if err != nil {
		version = 1
	}

	cacheKey := fmt.Sprintf("user:%d:v%d", userID, version)
	cached, err := redisClient.Get(ctx, cacheKey).Result()

	if err == nil {
		var user map[string]interface{}
		if err := json.Unmarshal([]byte(cached), &user); err == nil {
			return user, nil
		}
	}

	user := fetchUserFromDB(userID)
	jsonData, _ := json.Marshal(user)
	redisClient.Set(ctx, cacheKey, jsonData, 0) // No expiration
	return user, nil
}

func UpdateUserVersioned(userID int, name string) (map[string]interface{}, error) {
	user := updateUserInDB(userID, name)

	// Bump version (old cache automatically stale)
	versionKey := fmt.Sprintf("user:%d:version", userID)
	redisClient.Incr(ctx, versionKey)

	return user, nil
}

// Helper functions
func fetchUserFromDB(userID int) map[string]interface{} {
	// Placeholder
	return map[string]interface{}{
		"id":    userID,
		"email": "user@example.com",
		"name":  "User Name",
	}
}

func updateUserInDB(userID int, name string) map[string]interface{} {
	// Placeholder
	return map[string]interface{}{
		"id":    userID,
		"email": "user@example.com",
		"name":  name,
	}
}

type EventBus struct {
	handlers map[string][]func(map[string]interface{})
}

func (eb *EventBus) Subscribe(event string, handler func(map[string]interface{})) {
	if eb.handlers == nil {
		eb.handlers = make(map[string][]func(map[string]interface{}))
	}
	eb.handlers[event] = append(eb.handlers[event], handler)
}
```

### CDN (Content Delivery Network)

```
CDN for Static Assets:

┌──────────────────────────────────────┐
│        Users Worldwide               │
└───┬───────────┬───────────┬──────────┘
    │           │           │
    ↓           ↓           ↓
┌────────┐ ┌────────┐ ┌────────┐
│US Edge │ │EU Edge │ │Asia    │
│Server  │ │Server  │ │Edge Srv│
└───┬────┘ └───┬────┘ └───┬────┘
    │          │          │
    └──────────┼──────────┘
               ↓
        ┌──────────────┐
        │Origin Server │
        └──────────────┘

Benefits:
• Serve users from nearby edge server
• Reduce latency (10-20ms vs 200-300ms)
• Reduce origin server load
• DDoS protection
```

**Configuration (Cloudflare example):**

```nginx
# nginx.conf with CDN-friendly headers

location /static/ {
    # Cache static assets
    expires 1y;
    add_header Cache-Control "public, immutable";
    
    # CORS headers for CDN
    add_header Access-Control-Allow-Origin "*";
}

location /api/ {
    # Don't cache API responses (or use short TTL)
    add_header Cache-Control "private, no-cache, no-store, must-revalidate";
    proxy_pass http://backend;
}
```

## Load Balancing

**Load balancer** distributes traffic across multiple servers.

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ↓
┌─────────────┐
│Load Balancer│
└──────┬──────┘
   ┌───┴───┬────────┐
   ↓       ↓        ↓
┌──────┐┌──────┐┌──────┐
│Srv 1 ││Srv 2 ││Srv 3 │
└──────┘└──────┘└──────┘
```

### Load Balancing Algorithms

```
1. Round Robin:
   Request 1 → Server 1
   Request 2 → Server 2
   Request 3 → Server 3
   Request 4 → Server 1 (repeat)
   
   Simple, equal distribution
   Ignores server load

2. Least Connections:
   Pick server with fewest active connections
   
   Better for long-lived connections
   Requires tracking state

3. Least Response Time:
   Pick server with lowest response time
   
   Best performance
   More complex

4. IP Hash:
   hash(client_ip) % num_servers
   
   Session affinity (same client → same server)
   May cause uneven distribution

5. Weighted:
   Server 1 (weight=3): 60% of traffic
   Server 2 (weight=2): 40% of traffic
   
   Useful for different server capacities
```

### Nginx Load Balancer

```nginx
# nginx.conf
upstream backend {
    # Load balancing method
    least_conn;  # Use least connections algorithm
    
    # Backend servers
    server backend1:8000 weight=3;  # 3x weight
    server backend2:8000 weight=2;  # 2x weight
    server backend3:8000 weight=1;  # 1x weight
    
    # Health checks
    server backend4:8000 max_fails=3 fail_timeout=30s;
    
    # Keepalive connections
    keepalive 32;
}

server {
    listen 80;
    
    location / {
        proxy_pass http://backend;
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
        
        # Retry
        proxy_next_upstream error timeout http_500 http_502 http_503;
    }
}
```

### Kubernetes Load Balancing

```yaml
# Service (built-in load balancing)
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
  ports:
    - port: 80
      targetPort: 8000
  type: LoadBalancer  # External load balancer
  # Or ClusterIP for internal

---
# Deployment with multiple replicas
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  replicas: 5  # 5 instances
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: app
          image: user-service:latest
          ports:
            - containerPort: 8000
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi

---
# Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: user-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

## Auto-Scaling

**Auto-scaling** automatically adjusts capacity based on demand.

### Kubernetes Horizontal Pod Autoscaler (HPA)

```
┌────────────────────────────────────────┐
│  Horizontal Pod Autoscaler             │
│                                        │
│  Current CPU: 80%                      │
│  Target CPU:  70%                      │
│  → Scale up!                           │
└────────────┬───────────────────────────┘
             │
             ↓
┌────────────────────────────────────────┐
│  Deployment: 3 pods → 5 pods           │
└────────────────────────────────────────┘

Metrics:
• CPU utilization
• Memory utilization
• Custom metrics (requests/sec, queue depth)

Algorithm:
desired_replicas = current_replicas * (current_metric / target_metric)
```

**Advanced HPA (Custom Metrics):**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 2
  maxReplicas: 50
  metrics:
    # CPU-based scaling
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    
    # Memory-based scaling
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    
    # Custom metric: requests per second
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "1000"
    
    # Custom metric: queue depth
    - type: Object
      object:
        metric:
          name: queue_depth
        describedObject:
          apiVersion: v1
          kind: Service
          name: message-queue
        target:
          type: Value
          value: "100"
  
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300  # Wait 5 min before scaling down
      policies:
        - type: Percent
          value: 50
          periodSeconds: 60  # Scale down max 50% per minute
    scaleUp:
      stabilizationWindowSeconds: 0  # Scale up immediately
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15  # Scale up max 100% per 15 seconds
        - type: Pods
          value: 4
          periodSeconds: 15  # Or add 4 pods per 15 seconds
      selectPolicy: Max  # Use whichever policy scales faster
```

### Vertical Pod Autoscaler (VPA)

```yaml
# Automatically adjust CPU/memory requests
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: user-service-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-service
  updatePolicy:
    updateMode: "Auto"  # Automatically apply recommendations
  resourcePolicy:
    containerPolicies:
      - containerName: app
        minAllowed:
          cpu: 100m
          memory: 128Mi
        maxAllowed:
          cpu: 2
          memory: 2Gi
```

## Performance Optimization

### Finding Bottlenecks

```
Tools for Performance Analysis:

1. Profiling:
   • Go: pprof (CPU, memory, goroutine profiling)
   • Go: trace (execution tracer)
   • Find slow functions and memory leaks

2. APM (Application Performance Monitoring):
   • New Relic, Datadog, Dynatrace
   • End-to-end tracing

3. Load Testing:
   • vegeta, k6, Apache JMeter
   • Simulate high load

4. Database Query Analysis:
   • EXPLAIN queries
   • Slow query log
   • Find missing indexes
```

**Go Profiling:**

```go
// profile.go
package main

import (
	"encoding/json"
	"log"
	"net/http"
	"net/http/pprof"
	"runtime"
	"runtime/profile"
	"time"

	"github.com/gorilla/mux"
)

// ProfileFunction profiles a function's performance
func ProfileFunction(name string, fn func() interface{}) interface{} {
	// Start CPU profiling
	f, err := os.Create(fmt.Sprintf("%s_cpu.prof", name))
	if err != nil {
		log.Fatal(err)
	}
	defer f.Close()

	if err := profile.StartCPUProfile(f); err != nil {
		log.Fatal(err)
	}
	defer profile.StopCPUProfile()

	// Execute function
	start := time.Now()
	result := fn()
	duration := time.Since(start)

	fmt.Printf("Function %s took %v\n", name, duration)
	return result
}

// Usage with HTTP endpoint profiling
func setupPprofRoutes(r *mux.Router) {
	// Register pprof handlers
	r.HandleFunc("/debug/pprof/", pprof.Index)
	r.HandleFunc("/debug/pprof/cmdline", pprof.Cmdline)
	r.HandleFunc("/debug/pprof/profile", pprof.Profile)
	r.HandleFunc("/debug/pprof/symbol", pprof.Symbol)
	r.HandleFunc("/debug/pprof/trace", pprof.Trace)
}

func listUsersHandler(w http.ResponseWriter, r *http.Request) {
	// Profile this endpoint
	result := ProfileFunction("list_users", func() interface{} {
		return listUsers()
	})

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(result)
}

func listUsers() []User {
	users := getUsersFromDB()
	// ... processing
	return users
}

func getUsersFromDB() []User {
	// Placeholder
	return []User{{ID: 1, Email: "user@example.com", Name: "User"}}
}

// To profile:
// 1. Start server with pprof routes
// 2. Generate profile: curl http://localhost:8000/debug/pprof/profile?seconds=30 > cpu.prof
// 3. Analyze: go tool pprof cpu.prof
```

**Load Testing (Go with vegeta):**

```go
// For load testing in Go, use vegeta (https://github.com/tsenart/vegeta)
// Install: go install github.com/tsenart/vegeta@latest

// targets.txt file:
// GET http://localhost:8000/api/products
// GET http://localhost:8000/api/products/123
// POST http://localhost:8000/api/orders
// Content-Type: application/json
// @orders.json

// orders.json:
// {
//   "user_id": 123,
//   "product_id": 456,
//   "quantity": 1
// }

// Run load test:
// vegeta attack -duration=60s -rate=50 -targets=targets.txt | vegeta report

// Or use custom Go load testing:
// loadtest.go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"
	"sync"
	"time"
)

type LoadTester struct {
	baseURL     string
	concurrency int
	duration    time.Duration
}

type Result struct {
	SuccessCount int
	FailureCount int
	TotalTime    time.Duration
}

func (lt *LoadTester) Run() *Result {
	result := &Result{}
	var wg sync.WaitGroup
	var mu sync.Mutex

	startTime := time.Now()
	stopChan := time.After(lt.duration)

	for i := 0; i < lt.concurrency; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for {
				select {
				case <-stopChan:
					return
				default:
					// Weighted tasks (similar to Locust)
					task := time.Now().UnixNano() % 5
					switch task {
					case 0, 1, 2: // 60% weight
						err := lt.getProducts()
						lt.recordResult(&mu, result, err)
					case 3: // 20% weight
						err := lt.getProductDetail(123)
						lt.recordResult(&mu, result, err)
					case 4: // 20% weight
						err := lt.createOrder(123, 456, 1)
						lt.recordResult(&mu, result, err)
					}
					// Wait between requests
					time.Sleep(time.Second * time.Duration(1+time.Now().UnixNano()%3))
				}
			}
		}()
	}

	wg.Wait()
	result.TotalTime = time.Since(startTime)
	return result
}

func (lt *LoadTester) getProducts() error {
	resp, err := http.Get(lt.baseURL + "/api/products")
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode != 200 {
		return fmt.Errorf("status: %d", resp.StatusCode)
	}
	return nil
}

func (lt *LoadTester) getProductDetail(id int) error {
	url := fmt.Sprintf("%s/api/products/%d", lt.baseURL, id)
	resp, err := http.Get(url)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode != 200 {
		return fmt.Errorf("status: %d", resp.StatusCode)
	}
	return nil
}

func (lt *LoadTester) createOrder(userID, productID, quantity int) error {
	body := map[string]int{
		"user_id":    userID,
		"product_id": productID,
		"quantity":   quantity,
	}
	jsonData, _ := json.Marshal(body)
	resp, err := http.Post(lt.baseURL+"/api/orders", "application/json", bytes.NewBuffer(jsonData))
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode != 200 && resp.StatusCode != 201 {
		return fmt.Errorf("status: %d", resp.StatusCode)
	}
	return nil
}

func (lt *LoadTester) recordResult(mu *sync.Mutex, result *Result, err error) {
	mu.Lock()
	defer mu.Unlock()
	if err != nil {
		result.FailureCount++
	} else {
		result.SuccessCount++
	}
}

func main() {
	lt := &LoadTester{
		baseURL:     "http://localhost:8000",
		concurrency: 10,
		duration:    60 * time.Second,
	}

	fmt.Println("Starting load test...")
	result := lt.Run()

	fmt.Printf("\nResults:\n")
	fmt.Printf("Success: %d\n", result.SuccessCount)
	fmt.Printf("Failure: %d\n", result.FailureCount)
	fmt.Printf("Duration: %v\n", result.TotalTime)
	fmt.Printf("RPS: %.2f\n", float64(result.SuccessCount+result.FailureCount)/result.TotalTime.Seconds())
}
```

### Database Optimization

```sql
-- Find slow queries
SELECT query, mean_time, calls
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Explain query plan
EXPLAIN ANALYZE
SELECT * FROM users
WHERE email = 'alice@example.com';

-- Add index
CREATE INDEX idx_users_email ON users(email);

-- Composite index
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Covering index
CREATE INDEX idx_users_email_name ON users(email, name);
```

### N+1 Query Problem

```go
// n_plus_one.go
package main

import (
	"gorm.io/driver/postgres"
	"gorm.io/gorm"
)

type Order struct {
	ID     int
	UserID int
	User   User // Relationship
}

type User struct {
	ID    int
	Email string
	Name  string
}

// ❌ BAD: N+1 queries
func GetOrdersWithUsersBad(db *gorm.DB) ([]Order, error) {
	var orders []Order
	if err := db.Find(&orders).Error; err != nil { // 1 query
		return nil, err
	}

	// Load users one by one - N queries!
	for i := range orders {
		db.First(&orders[i].User, orders[i].UserID)
	}

	return orders, nil
	// Total queries: 1 + N (if 100 orders = 101 queries!)
}

// ✓ GOOD: Use JOIN or eager loading
func GetOrdersWithUsersGood(db *gorm.DB) ([]Order, error) {
	var orders []Order
	// Use Preload to eager load users with JOIN
	if err := db.Preload("User").Find(&orders).Error; err != nil {
		return nil, err
	}

	return orders, nil
	// Total queries: 1 (always!)
}

// Alternative with explicit joins
func GetOrdersWithUsersExplicitJoin(db *gorm.DB) ([]Order, error) {
	var orders []Order
	err := db.Joins("User").Find(&orders).Error
	return orders, err
}
```

## Real-World Example: Instagram Scaling

```
Instagram's Scaling Journey:

2010: Launch
• 1 server
• Monolithic Django app
• PostgreSQL database

2011: 1 million users
• Multiple web servers (horizontal scaling)
• PostgreSQL primary + read replicas
• Redis caching

2012: 100 million users (Acquired by Facebook)
• Sharded PostgreSQL (by user ID)
• Memcached for caching
• CDN for photos

2015: 400 million users
• Cassandra for some data
• Multiple data centers
• 1000s of servers

2020: 1 billion users
• Microservices architecture
• GraphQL API
• Machine learning for feed ranking
• 10,000s of servers

Key Lessons:
1. Started simple (monolith)
2. Scaled horizontally (add servers)
3. Added caching aggressively
4. Sharded database when needed
5. Evolved to microservices gradually
```

## Summary and Key Takeaways

### Core Concepts

```
Scaling Dimensions:
• X-Axis: Horizontal duplication (clone instances)
• Y-Axis: Functional decomposition (microservices)
• Z-Axis: Data partitioning (sharding)

Database Scaling:
• Read replicas: Distribute read load
• Sharding: Partition data across databases
• Consistent hashing: Easier rebalancing

Caching:
• Multiple layers (browser, CDN, application, database)
• Cache patterns (cache-aside, write-through, write-behind)
• Cache invalidation (TTL, explicit, event-based, version-based)

Load Balancing:
• Distribute traffic across servers
• Algorithms (round robin, least connections, IP hash)
• Health checks

Auto-Scaling:
• HPA: Scale pods horizontally
• VPA: Scale resources vertically
• Custom metrics

Performance:
• Profile to find bottlenecks
• Load testing
• Database optimization (indexes, avoid N+1)
```

### Scaling Checklist

```
□ Design stateless services (enable horizontal scaling)
□ Implement caching at multiple layers
□ Use read replicas for read-heavy workloads
□ Shard database when single instance insufficient
□ Set up load balancing
□ Configure auto-scaling (HPA/VPA)
□ Add CDN for static assets
□ Optimize database queries (indexes, avoid N+1)
□ Profile and load test regularly
□ Monitor performance metrics
```

### Best Practices

```
1. Start simple, scale gradually
   • Don't over-engineer early
   • Add complexity only when needed

2. Measure before optimizing
   • Profile to find real bottlenecks
   • Don't guess

3. Cache aggressively
   • Cache at multiple layers
   • Use appropriate TTLs

4. Design for horizontal scaling
   • Stateless services
   • Share-nothing architecture

5. Monitor everything
   • Track performance metrics
   • Set up alerts
```

### The Path Forward

```
Chapter 13: Scaling ✓

Congratulations! You've completed Part II (Implementation):
✓ Chapter 5: Implementing Microservice Communication
✓ Chapter 6: Workflow (Sagas)
✓ Chapter 7: Build (CI/CD)
✓ Chapter 8: Deployment (Kubernetes)
✓ Chapter 9: Testing
✓ Chapter 10: Monitoring & Observability
✓ Chapter 11: Security
✓ Chapter 12: Resiliency
✓ Chapter 13: Scaling

Next: Part III (People)
    ↓
Chapter 14: User Interfaces
    → Micro-frontends
    → Backend-for-Frontend (BFF)
    → API composition
```

## Practical Exercise

**Scenario**: Scale a microservice from 100 to 10,000 users

**Tasks**:

1. **Horizontal Scaling**:
   - Deploy multiple instances
   - Configure load balancer
   - Test distribution

2. **Add Caching**:
   - Implement Redis caching
   - Cache frequently accessed data
   - Measure cache hit rate

3. **Database Scaling**:
   - Set up read replicas
   - Configure read/write split
   - Measure performance improvement

4. **Auto-Scaling**:
   - Configure Kubernetes HPA
   - Set CPU/memory targets
   - Test auto-scaling behavior

5. **Performance Testing**:
   - Load test with Locust
   - Find bottlenecks with profiling
   - Optimize slow queries

**Bonus**:
- Implement database sharding
- Add CDN for static assets
- Configure consistent hashing
- Set up custom HPA metrics

---

**Congratulations!** You now understand how to scale microservices from hundreds to millions of users. You've completed Part II (Implementation)!
