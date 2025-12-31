# Chapter 11: Security

## Introduction

In a monolithic application, security is relatively straightforward—you have a single perimeter to protect, one authentication system, and direct method calls within the same process. But with microservices, every service boundary becomes a potential security vulnerability. A single compromised service can become a stepping stone to attack the entire system.

Consider this scenario:
```
Monolithic Security:
┌──────────────────────┐
│    Load Balancer     │ ← Single entry point
├──────────────────────┤
│   Authentication     │ ← One auth system
├──────────────────────┤
│   Application Code   │ ← Trusted internal calls
└──────────────────────┘

Microservices Security:
┌────┐  ┌────┐  ┌────┐  ┌────┐
│Svc1│──│Svc2│──│Svc3│──│Svc4│
└────┘  └────┘  └────┘  └────┘
   ↓       ↓       ↓       ↓
 Auth?  Auth?  Auth?  Auth?   ← Multiple entry points
 HTTPS? HTTPS? HTTPS? HTTPS?  ← Multiple channels
 Trust? Trust? Trust? Trust?  ← Trust boundaries?

Questions:
• How does Service 2 know Service 1 is legitimate?
• What if Service 3 is compromised?
• How do we manage secrets across services?
• How do we secure service-to-service communication?
```

This chapter explores:
- **Authentication & Authorization**: Who are you? What can you do?
- **Service-to-Service Security**: Mutual TLS, service mesh
- **API Security**: Rate limiting, input validation, API gateways
- **Secrets Management**: Handling credentials safely
- **Security Scanning**: Finding vulnerabilities early
- **Zero Trust Architecture**: Never trust, always verify

By the end, you'll understand how to build secure microservices systems with defense in depth.

## Defense in Depth

Security requires multiple layers—if one fails, others provide protection.

```
Security Layers:

┌────────────────────────────────────────┐
│  7. Audit & Monitoring                 │ ← Track everything
├────────────────────────────────────────┤
│  6. Secrets Management                 │ ← Secure credentials
├────────────────────────────────────────┤
│  5. Service-to-Service Auth            │ ← mTLS, service mesh
├────────────────────────────────────────┤
│  4. Authorization (RBAC/ABAC)          │ ← Fine-grained access
├────────────────────────────────────────┤
│  3. Authentication (OAuth2/JWT)        │ ← Verify identity
├────────────────────────────────────────┤
│  2. API Gateway (Rate limit, WAF)      │ ← First defense
├────────────────────────────────────────┤
│  1. Network Security (Firewall, VPC)   │ ← Perimeter
└────────────────────────────────────────┘

Each layer adds protection
Compromise of one doesn't mean total breach
```

## Authentication: Who Are You?

### OAuth 2.0 and OpenID Connect

**OAuth 2.0** is the industry-standard protocol for authorization. **OpenID Connect (OIDC)** extends OAuth 2.0 to add authentication.

```
OAuth 2.0 Flow (Authorization Code):

1. User clicks "Login"
   Client → Authorization Server
   "I need to access user's profile"

2. Authorization Server shows login page
   User enters credentials
   User grants permissions

3. Authorization Server redirects back
   Authorization Server → Client
   "Here's an authorization code"

4. Client exchanges code for tokens
   Client → Authorization Server
   "Exchange this code for tokens"

5. Authorization Server returns tokens
   Authorization Server → Client
   "Here's access_token + refresh_token"

6. Client accesses protected resources
   Client → Resource Server (API)
   "Here's my access_token"

Timeline:
User → Auth Server → Client → Auth Server → Client → API
  │        │         │         │            │       │
 Login  Authorize  Code    Token Exchange  Access  Verify
```

**Implementation Example:**

```go
// auth_service/main.go
package main

import (
	"context"
	"crypto/rand"
	"encoding/hex"
	"encoding/json"
	"net/http"

	"github.com/coreos/go-oidc/v3/oidc"
	"github.com/gorilla/sessions"
	"golang.org/x/oauth2"
)

var (
	store        *sessions.CookieStore
	oauth2Config *oauth2.Config
	verifier     *oidc.IDTokenVerifier
)

func init() {
	secretKey := make([]byte, 32)
	rand.Read(secretKey)
	store = sessions.NewCookieStore(secretKey)

	// Configure OAuth
	provider, _ := oidc.NewProvider(context.Background(), "https://YOUR_DOMAIN")
	verifier = provider.Verifier(&oidc.Config{ClientID: "YOUR_CLIENT_ID"})

	oauth2Config = &oauth2.Config{
		ClientID:     "YOUR_CLIENT_ID",
		ClientSecret: "YOUR_CLIENT_SECRET",
		RedirectURL:  "http://localhost:8000/callback",
		Endpoint:     provider.Endpoint(),
		Scopes:       []string{oidc.ScopeOpenID, "profile", "email"},
	}
}

func login(w http.ResponseWriter, r *http.Request) {
	// Initiate OAuth flow
	state := generateRandomState()
	session, _ := store.Get(r, "auth-session")
	session.Values["state"] = state
	session.Save(r, w)

	url := oauth2Config.AuthCodeURL(state)
	http.Redirect(w, r, url, http.StatusFound)
}

func callback(w http.ResponseWriter, r *http.Request) {
	// Handle OAuth callback
	session, _ := store.Get(r, "auth-session")
	state := session.Values["state"].(string)

	if r.URL.Query().Get("state") != state {
		http.Error(w, "Invalid state", http.StatusBadRequest)
		return
	}

	// Exchange authorization code for tokens
	token, err := oauth2Config.Exchange(r.Context(), r.URL.Query().Get("code"))
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	// Extract ID token
	rawIDToken, ok := token.Extra("id_token").(string)
	if !ok {
		http.Error(w, "No id_token", http.StatusInternalServerError)
		return
	}

	// Verify ID token
	idToken, err := verifier.Verify(r.Context(), rawIDToken)
	if err != nil {
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}

	// Extract claims
	var claims struct {
		Email string `json:"email"`
		Name  string `json:"name"`
	}
	idToken.Claims(&claims)

	// Store in session
	session.Values["user"] = claims
	session.Values["access_token"] = token.AccessToken
	session.Save(r, w)

	http.Redirect(w, r, "/dashboard", http.StatusFound)
}

func logout(w http.ResponseWriter, r *http.Request) {
	// Logout user
	session, _ := store.Get(r, "auth-session")
	session.Options.MaxAge = -1
	session.Save(r, w)
	http.Redirect(w, r, "/", http.StatusFound)
}

func getProfile(w http.ResponseWriter, r *http.Request) {
	// Protected endpoint
	session, _ := store.Get(r, "auth-session")
	user, ok := session.Values["user"]
	if !ok {
		http.Error(w, "Unauthorized", http.StatusUnauthorized)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(user)
}

func generateRandomState() string {
	b := make([]byte, 16)
	rand.Read(b)
	return hex.EncodeToString(b)
}

func main() {
	http.HandleFunc("/login", login)
	http.HandleFunc("/callback", callback)
	http.HandleFunc("/logout", logout)
	http.HandleFunc("/api/profile", getProfile)
	http.ListenAndServe(":8000", nil)
}
```

### JSON Web Tokens (JWT)

**JWT** is a compact, URL-safe token format containing claims about a user.

```
JWT Structure:

Header.Payload.Signature

Example:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

Decoded:

Header:
{
  "alg": "HS256",    ← Signing algorithm
  "typ": "JWT"       ← Token type
}

Payload (Claims):
{
  "sub": "1234567890",           ← Subject (user ID)
  "name": "John Doe",            ← Custom claim
  "email": "john@example.com",   ← Custom claim
  "iat": 1516239022,             ← Issued at
  "exp": 1516242622,             ← Expires at
  "roles": ["user", "admin"]     ← Custom claim
}

Signature:
HMACSHA256(
  base64UrlEncode(header) + "." + 
  base64UrlEncode(payload),
  secret
)

Verification:
1. Check signature (ensure token not tampered)
2. Check expiration (ensure token not expired)
3. Check issuer (ensure from trusted source)
```

**JWT Implementation:**

```go
// auth/jwt_manager.go
package auth

import (
	"errors"
	"net/http"
	"strings"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

const (
	SecretKey = "your-secret-key-keep-it-safe"
	Algorithm = "HS256"
)

type Claims struct {
	Email string   `json:"email"`
	Roles []string `json:"roles"`
	jwt.RegisteredClaims
}

func CreateAccessToken(userID, email string, roles []string) (string, error) {
	// Create JWT access token
	claims := Claims{
		Email: email,
		Roles: roles,
		RegisteredClaims: jwt.RegisteredClaims{
			Subject:   userID,
			IssuedAt:  jwt.NewNumericDate(time.Now()),
			ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
			Issuer:    "auth-service",
			Audience:  []string{"api-services"},
		},
	}

	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString([]byte(SecretKey))
}

func CreateRefreshToken(userID string) (string, error) {
	// Create JWT refresh token (longer expiry)
	claims := jwt.RegisteredClaims{
		Subject:   userID,
		IssuedAt:  jwt.NewNumericDate(time.Now()),
		ExpiresAt: jwt.NewNumericDate(time.Now().Add(30 * 24 * time.Hour)),
		Issuer:    "auth-service",
	}

	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString([]byte(SecretKey))
}

func VerifyToken(tokenString string) (*Claims, error) {
	// Verify and decode JWT token
	token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
		return []byte(SecretKey), nil
	})

	if err != nil {
		return nil, err
	}

	if claims, ok := token.Claims.(*Claims); ok && token.Valid {
		return claims, nil
	}

	return nil, errors.New("invalid token")
}

func RequireAuth(next http.HandlerFunc) http.HandlerFunc {
	// Middleware to require authentication
	return func(w http.ResponseWriter, r *http.Request) {
		// Get token from Authorization header
		authHeader := r.Header.Get("Authorization")
		if authHeader == "" {
			http.Error(w, "No authorization header", http.StatusUnauthorized)
			return
		}

		// Extract token (format: "Bearer <token>")
		parts := strings.Split(authHeader, " ")
		if len(parts) != 2 || parts[0] != "Bearer" {
			http.Error(w, "Invalid authorization header", http.StatusUnauthorized)
			return
		}

		claims, err := VerifyToken(parts[1])
		if err != nil {
			http.Error(w, err.Error(), http.StatusUnauthorized)
			return
		}

		// Add user info to request context
		ctx := context.WithValue(r.Context(), "user", map[string]interface{}{
			"id":    claims.Subject,
			"email": claims.Email,
			"roles": claims.Roles,
		})

		next(w, r.WithContext(ctx))
	}
}

func RequireRole(role string) func(http.HandlerFunc) http.HandlerFunc {
	// Middleware to require specific role
	return func(next http.HandlerFunc) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			user := r.Context().Value("user").(map[string]interface{})
			roles := user["roles"].([]string)

			hasRole := false
			for _, r := range roles {
				if r == role {
					hasRole = true
					break
				}
			}

			if !hasRole {
				http.Error(w, "Insufficient permissions", http.StatusForbidden)
				return
			}

			next(w, r)
		}
	}
}

// Usage in application
func main() {
	http.HandleFunc("/api/profile", RequireAuth(getProfile))
	http.HandleFunc("/api/admin/users", RequireAuth(RequireRole("admin")(listUsers)))
	http.HandleFunc("/auth/token", login)
	http.HandleFunc("/auth/refresh", refresh)
	http.ListenAndServe(":8000", nil)
}

func getProfile(w http.ResponseWriter, r *http.Request) {
	user := r.Context().Value("user").(map[string]interface{})
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(user)
}

func listUsers(w http.ResponseWriter, r *http.Request) {
	users := fetchAllUsers()
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(users)
}

func login(w http.ResponseWriter, r *http.Request) {
	var req struct {
		Email    string `json:"email"`
		Password string `json:"password"`
	}
	json.NewDecoder(r.Body).Decode(&req)

	// Verify credentials
	user, err := authenticateUser(req.Email, req.Password)
	if err != nil {
		http.Error(w, "Invalid credentials", http.StatusUnauthorized)
		return
	}

	// Create tokens
	accessToken, _ := CreateAccessToken(user.ID, user.Email, user.Roles)
	refreshToken, _ := CreateRefreshToken(user.ID)

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"access_token":  accessToken,
		"refresh_token": refreshToken,
		"token_type":    "Bearer",
		"expires_in":    3600,
	})
}
```

## Authorization: What Can You Do?

### Role-Based Access Control (RBAC)

```
RBAC Model:

Users → Roles → Permissions

Example:
┌──────────────────────────────────────┐
│ Users                                │
│  • alice@example.com → Admin         │
│  • bob@example.com   → User          │
│  • carol@example.com → User          │
└──────────────────────────────────────┘
            ↓
┌──────────────────────────────────────┐
│ Roles                                │
│  • Admin  → [read, write, delete]    │
│  • User   → [read]                   │
└──────────────────────────────────────┘
            ↓
┌──────────────────────────────────────┐
│ Resources                            │
│  • /api/users         → read         │
│  • /api/users/:id     → read         │
│  • /api/admin/users   → write,delete │
└──────────────────────────────────────┘
```

**Implementation:**

```go
// authorization/rbac.go
package authorization

import (
	"encoding/json"
	"net/http"
)

type Permission string

const (
	ReadUsers      Permission = "read:users"
	WriteUsers     Permission = "write:users"
	DeleteUsers    Permission = "delete:users"
	ReadProducts   Permission = "read:products"
	WriteProducts  Permission = "write:products"
	DeleteProducts Permission = "delete:products"
)

type Role struct {
	Name        string
	Permissions map[Permission]bool
}

var Roles = map[string]*Role{
	"admin": {
		Name: "admin",
		Permissions: map[Permission]bool{
			ReadUsers:      true,
			WriteUsers:     true,
			DeleteUsers:    true,
			ReadProducts:   true,
			WriteProducts:  true,
			DeleteProducts: true,
		},
	},
	"user": {
		Name: "user",
		Permissions: map[Permission]bool{
			ReadUsers:    true,
			ReadProducts: true,
		},
	},
	"product_manager": {
		Name: "product_manager",
		Permissions: map[Permission]bool{
			ReadUsers:     true,
			ReadProducts:  true,
			WriteProducts: true,
		},
	},
}

func HasPermission(userRoles []string, requiredPermission Permission) bool {
	// Check if user has required permission
	for _, roleName := range userRoles {
		role, exists := Roles[roleName]
		if exists && role.Permissions[requiredPermission] {
			return true
		}
	}
	return false
}

func RequirePermission(permission Permission) func(http.HandlerFunc) http.HandlerFunc {
	// Middleware to require specific permission
	return func(next http.HandlerFunc) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			user := r.Context().Value("user").(map[string]interface{})
			userRoles := user["roles"].([]string)

			if !HasPermission(userRoles, permission) {
				w.Header().Set("Content-Type", "application/json")
				w.WriteHeader(http.StatusForbidden)
				json.NewEncoder(w).Encode(map[string]string{
					"error":    "Insufficient permissions",
					"required": string(permission),
				})
				return
			}

			next(w, r)
		}
	}
}

// Usage
func deleteUser(w http.ResponseWriter, r *http.Request) {
	userID := r.URL.Query().Get("user_id")
	deleteUserFromDB(userID)
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]string{"status": "deleted"})
}

func main() {
	http.HandleFunc("/api/users",
		RequireAuth(
			RequirePermission(DeleteUsers)(deleteUser),
		),
	)
	http.ListenAndServe(":8000", nil)
}
```

### Attribute-Based Access Control (ABAC)

**ABAC** provides fine-grained access control based on attributes.

```
ABAC Model:

Decision = Policy(
  User Attributes,
  Resource Attributes,
  Action,
  Environment Attributes
)

Example:
User wants to: DELETE /api/documents/123

User Attributes:
  • role: "user"
  • department: "engineering"
  • employee_id: 456

Resource Attributes:
  • document_id: 123
  • owner_id: 456
  • department: "engineering"
  • classification: "internal"

Action: DELETE

Environment:
  • time: 10:00 AM
  • ip: 192.168.1.1
  • location: "office"

Policy:
  Allow DELETE if:
    - user.employee_id == document.owner_id
    OR
    - user.role == "admin"
    AND
    - environment.location == "office"

Result: ALLOW (user is document owner)
```

**Implementation:**

```go
// authorization/abac.go
package authorization

import (
	"encoding/json"
	"net/http"
	"time"

	"github.com/gorilla/mux"
)

type User struct {
	ID         string
	Role       string
	Department string
}

type Resource struct {
	ID             int
	OwnerID        string
	Department     string
	Classification string
}

type Environment struct {
	Time     time.Time
	IP       string
	Location string
}

type Policy struct{}

// CanDeleteDocument checks if user can delete document
func (p *Policy) CanDeleteDocument(user User, document Resource, env Environment) bool {
	// Owner can always delete
	if user.ID == document.OwnerID {
		return true
	}

	// Admin can delete within same department
	if user.Role == "admin" && user.Department == document.Department {
		return true
	}

	// Sensitive documents can only be deleted from office
	if document.Classification == "confidential" {
		if env.Location != "office" {
			return false
		}
	}

	return false
}

// CanReadDocument checks if user can read document
func (p *Policy) CanReadDocument(user User, document Resource, env Environment) bool {
	// Same department can read
	if user.Department == document.Department {
		return true
	}

	// Public documents can be read by anyone
	if document.Classification == "public" {
		return true
	}

	return false
}

// Usage
func deleteDocument(w http.ResponseWriter, r *http.Request) {
	// Get user from context (set by auth middleware)
	claims := r.Context().Value("user").(map[string]interface{})

	user := User{
		ID:         claims["id"].(string),
		Role:       claims["role"].(string),
		Department: claims["department"].(string),
	}

	// Get document
	vars := mux.Vars(r)
	docID := vars["doc_id"]
	document := getDocumentFromDB(docID)

	resource := Resource{
		ID:             document.ID,
		OwnerID:        document.OwnerID,
		Department:     document.Department,
		Classification: document.Classification,
	}

	env := Environment{
		Time:     time.Now(),
		IP:       r.RemoteAddr,
		Location: getLocationFromIP(r.RemoteAddr),
	}

	// Check policy
	policy := &Policy{}
	if !policy.CanDeleteDocument(user, resource, env) {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusForbidden)
		json.NewEncoder(w).Encode(map[string]string{"error": "Access denied"})
		return
	}

	deleteDocumentFromDB(docID)
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]string{"status": "deleted"})
}
```

```go
// authorization/abac.go
package authorization

import (
	"encoding/json"
	"net/http"
	"time"

	"github.com/gorilla/mux"
)

type User struct {
	ID         string
	Role       string
	Department string
}

type Resource struct {
	ID             int
	OwnerID        string
	Department     string
	Classification string
}

type Environment struct {
	Time     time.Time
	IP       string
	Location string
}

type Policy struct{}

// CanDeleteDocument checks if user can delete document
func (p *Policy) CanDeleteDocument(user User, document Resource, env Environment) bool {
	// Owner can always delete
	if user.ID == document.OwnerID {
		return true
	}

	// Admin can delete within same department
	if user.Role == "admin" && user.Department == document.Department {
		return true
	}

	// Sensitive documents can only be deleted from office
	if document.Classification == "confidential" {
		if env.Location != "office" {
			return false
		}
	}

	return false
}

// CanReadDocument checks if user can read document
func (p *Policy) CanReadDocument(user User, document Resource, env Environment) bool {
	// Same department can read
	if user.Department == document.Department {
		return true
	}

	// Public documents can be read by anyone
	if document.Classification == "public" {
		return true
	}

	return false
}

// Usage
func deleteDocument(w http.ResponseWriter, r *http.Request) {
	// Get user from context (set by auth middleware)
	claims := r.Context().Value("user").(map[string]interface{})

	user := User{
		ID:         claims["id"].(string),
		Role:       claims["role"].(string),
		Department: claims["department"].(string),
	}

	// Get document
	vars := mux.Vars(r)
	docID := vars["doc_id"]
	document := getDocumentFromDB(docID)

	resource := Resource{
		ID:             document.ID,
		OwnerID:        document.OwnerID,
		Department:     document.Department,
		Classification: document.Classification,
	}

	env := Environment{
		Time:     time.Now(),
		IP:       r.RemoteAddr,
		Location: getLocationFromIP(r.RemoteAddr),
	}

	// Check policy
	policy := &Policy{}
	if !policy.CanDeleteDocument(user, resource, env) {
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusForbidden)
		json.NewEncoder(w).Encode(map[string]string{"error": "Access denied"})
		return
	}

	deleteDocumentFromDB(docID)
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]string{"status": "deleted"})
}
```

## Service-to-Service Security

### Problem: Trust Between Services

```
Question: How does Order Service know the request is really from User Service?

Without security:
┌──────────────┐      Request     ┌──────────────┐
│ User Service │ ──────────────→  │Order Service │
└──────────────┘                  └──────────────┘

What if attacker impersonates User Service?
┌──────────────┐      Request     ┌──────────────┐
│   Attacker   │ ──────────────→  │Order Service │
└──────────────┘                  └──────────────┘
                                  "Looks legit to me!"

Order Service has no way to verify identity!
```

### Solution 1: Mutual TLS (mTLS)

**mTLS** requires both client and server to present certificates.

```
Regular TLS (HTTPS):
Client verifies server's identity
Server does NOT verify client's identity

┌────────┐           ┌────────┐
│ Client │ ←────────→│ Server │
└────────┘ Encrypted └────────┘
    │                     ↑
    │    Server Cert      │
    └─────────────────────┘
    "Server is legitimate"


Mutual TLS (mTLS):
Both client and server verify each other

┌────────┐           ┌────────┐
│ Client │ ←────────→│ Server │
└────────┘ Encrypted └────────┘
    │↑                   ↑│
    ││   Server Cert     ││
    │└───────────────────┘│
    │   Client Cert       │
    └─────────────────────┘
"Both are legitimate"
```

**Certificate Structure:**

```
Certificate Authority (CA)
    │
    ├── User Service Certificate
    │   • Common Name: user-service
    │   • Valid: 2026-01-01 to 2027-01-01
    │   • Signed by: CA
    │
    └── Order Service Certificate
        • Common Name: order-service
        • Valid: 2026-01-01 to 2027-01-01
        • Signed by: CA

Each service has:
1. Certificate (public key)
2. Private key
3. CA certificate (to verify others)
```

**mTLS Configuration (Go):**

```go
// client_service.go
package main

import (
	"crypto/tls"
	"crypto/x509"
	"encoding/json"
	"fmt"
	"io/ioutil"
	"log"
	"net/http"
)

// Load certificates
const (
	CERT_FILE = "/certs/client-cert.pem" // Client certificate
	KEY_FILE  = "/certs/client-key.pem"  // Client private key
	CA_FILE   = "/certs/ca-cert.pem"     // CA certificate
)

type Order struct {
	ID     string  `json:"id"`
	UserID string  `json:"user_id"`
	Total  float64 `json:"total"`
}

// CallDownstreamService makes mTLS request to downstream service
func CallDownstreamService() ([]Order, error) {
	// Load client certificate and key
	cert, err := tls.LoadX509KeyPair(CERT_FILE, KEY_FILE)
	if err != nil {
		return nil, fmt.Errorf("failed to load client cert: %w", err)
	}

	// Load CA certificate
	caCert, err := ioutil.ReadFile(CA_FILE)
	if err != nil {
		return nil, fmt.Errorf("failed to load CA cert: %w", err)
	}
	caCertPool := x509.NewCertPool()
	caCertPool.AppendCertsFromPEM(caCert)

	// Configure TLS
	tlsConfig := &tls.Config{
		Certificates: []tls.Certificate{cert},
		RootCAs:      caCertPool,
		MinVersion:   tls.VersionTLS12,
	}

	// Create HTTP client with mTLS
	client := &http.Client{
		Transport: &http.Transport{
			TLSClientConfig: tlsConfig,
		},
	}

	// Make request
	resp, err := client.Get("https://order-service:443/api/orders")
	if err != nil {
		return nil, fmt.Errorf("request failed: %w", err)
	}
	defer resp.Body.Close()

	var orders []Order
	if err := json.NewDecoder(resp.Body).Decode(&orders); err != nil {
		return nil, fmt.Errorf("failed to decode response: %w", err)
	}

	return orders, nil
}

// server_service.go
package main

import (
	"crypto/tls"
	"crypto/x509"
	"encoding/json"
	"io/ioutil"
	"log"
	"net/http"
)

var orders = []Order{
	{ID: "1", UserID: "user123", Total: 99.99},
	{ID: "2", UserID: "user456", Total: 149.50},
}

func getOrders(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(orders)
}

func main() {
	// Load CA certificate
	caCert, err := ioutil.ReadFile("/certs/ca-cert.pem")
	if err != nil {
		log.Fatal(err)
	}
	caCertPool := x509.NewCertPool()
	caCertPool.AppendCertsFromPEM(caCert)

	// Configure TLS - require client certificate
	tlsConfig := &tls.Config{
		ClientAuth: tls.RequireAndVerifyClientCert,
		ClientCAs:  caCertPool,
		MinVersion: tls.VersionTLS12,
	}

	// Create server
	server := &http.Server{
		Addr:      ":443",
		TLSConfig: tlsConfig,
	}

	http.HandleFunc("/api/orders", getOrders)

	log.Println("Starting mTLS server on :443")
	log.Fatal(server.ListenAndServeTLS("/certs/server-cert.pem", "/certs/server-key.pem"))
}
```

```go
// mTLS server in Go
package main

import (
	"crypto/tls"
	"crypto/x509"
	"encoding/json"
	"io/ioutil"
	"log"
	"net/http"
)

type Order struct {
	ID     string `json:"id"`
	UserID string `json:"user_id"`
	Total  float64 `json:"total"`
}

var orders = []Order{
	{ID: "1", UserID: "user123", Total: 99.99},
	{ID: "2", UserID: "user456", Total: 149.50},
}

func getOrders(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(orders)
}

func main() {
	// Load CA cert
	caCert, err := ioutil.ReadFile("/certs/ca-cert.pem")
	if err != nil {
		log.Fatal(err)
	}
	caCertPool := x509.NewCertPool()
	caCertPool.AppendCertsFromPEM(caCert)

	// Setup TLS config
	tlsConfig := &tls.Config{
		ClientAuth: tls.RequireAndVerifyClientCert,
		ClientCAs:  caCertPool,
		MinVersion: tls.VersionTLS12,
	}

	server := &http.Server{
		Addr:      ":443",
		TLSConfig: tlsConfig,
	}

	http.HandleFunc("/api/orders", getOrders)

	log.Println("Starting mTLS server on :443")
	log.Fatal(server.ListenAndServeTLS("/certs/server-cert.pem", "/certs/server-key.pem"))
}
```

**Kubernetes with mTLS:**

```yaml
# Certificate management with cert-manager
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: user-service-cert
  namespace: default
spec:
  secretName: user-service-tls
  issuerRef:
    name: ca-issuer
    kind: Issuer
  commonName: user-service
  dnsNames:
    - user-service
    - user-service.default.svc.cluster.local
  usages:
    - digital signature
    - key encipherment
    - server auth
    - client auth

---
# Pod using certificate
apiVersion: v1
kind: Pod
metadata:
  name: user-service
spec:
  containers:
    - name: app
      image: user-service:latest
      volumeMounts:
        - name: tls
          mountPath: /certs
          readOnly: true
  volumes:
    - name: tls
      secret:
        secretName: user-service-tls
```

### Solution 2: Service Mesh (Istio)

**Service Mesh** automatically handles mTLS without code changes.

```
Without Service Mesh:
┌──────────────┐         ┌──────────────┐
│ User Service │ ──────→ │Order Service │
│  (mTLS code) │         │  (mTLS code) │
└──────────────┘         └──────────────┘

With Service Mesh (Istio):
┌──────────────┐         ┌──────────────┐
│ User Service │         │Order Service │
│  (no change) │         │  (no change) │
└──────┬───────┘         └──────┬───────┘
       │                        │
┌──────▼───────┐         ┌──────▼───────┐
│ Envoy Proxy  │ ──────→ │ Envoy Proxy  │
│   (mTLS)     │  mTLS   │   (mTLS)     │
└──────────────┘         └──────────────┘

Istio automatically:
• Injects sidecar proxy
• Manages certificates
• Enforces mTLS
• Rotates certificates
```

**Istio Configuration:**

```yaml
# Enable mTLS for entire mesh
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT  # Require mTLS for all services

---
# Authorization policy
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: order-service-policy
  namespace: default
spec:
  selector:
    matchLabels:
      app: order-service
  action: ALLOW
  rules:
    # Only user-service can call order-service
    - from:
        - source:
            principals:
              - "cluster.local/ns/default/sa/user-service"
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/orders*"]
```

## API Security

### API Gateway

**API Gateway** provides centralized security control.

```
┌─────────────────────────────────────────────┐
│            API Gateway                      │
├─────────────────────────────────────────────┤
│  • Authentication                           │
│  • Rate Limiting                            │
│  • Input Validation                         │
│  • IP Whitelisting                          │
│  • WAF (Web Application Firewall)           │
│  • TLS Termination                          │
└─────────────┬───────────────────────────────┘
              │
      ┌───────┼───────┐
      ↓       ↓       ↓
  ┌────────┐ │ ┌────────┐
  │User Svc│ │ │Prod Svc│
  └────────┘ │ └────────┘
  (no auth)  ↓  (no auth)
          ┌────────┐
          │Ord Svc │
          └────────┘
          (no auth)

Security enforced once at gateway
Services focus on business logic
```

**Kong API Gateway Configuration:**

```yaml
# kong.yml
_format_version: "2.1"

services:
  - name: user-service
    url: http://user-service:8000
    routes:
      - name: user-routes
        paths:
          - /api/users
    plugins:
      # JWT authentication
      - name: jwt
        config:
          key_claim_name: iss
          secret_is_base64: false
      
      # Rate limiting
      - name: rate-limiting
        config:
          minute: 100
          hour: 1000
          policy: local
      
      # Request validation
      - name: request-validator
        config:
          body_schema: |
            {
              "type": "object",
              "properties": {
                "email": {"type": "string", "format": "email"},
                "name": {"type": "string", "minLength": 1}
              },
              "required": ["email", "name"]
            }
      
      # IP restriction
      - name: ip-restriction
        config:
          allow:
            - 192.168.1.0/24
            - 10.0.0.0/8
      
      # CORS
      - name: cors
        config:
          origins:
            - https://example.com
          methods:
            - GET
            - POST
          headers:
            - Authorization
            - Content-Type
          credentials: true
```

### Rate Limiting

```
Rate Limiting Strategies:

1. Fixed Window:
   100 requests per minute
   ┌────────┬────────┬────────┐
   │  100   │  100   │  100   │
   │requests│requests│requests│
   └────────┴────────┴────────┘
   0:00    1:00    2:00    3:00
   
   Problem: Burst at window boundaries

2. Sliding Window:
   100 requests per rolling minute
   ────────────────────────────
          │←─ 1 minute ─→│
          └──────────────┘
          Counts requests in this window
   
   Better distribution

3. Token Bucket:
   Bucket capacity: 100 tokens
   Refill rate: 10 tokens/second
   Request consumes 1 token
   
   Allows bursts while limiting average rate
```

**Implementation:**

```go
// rate_limiter.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"strconv"
	"time"

	"github.com/go-redis/redis/v8"
)

var rdb *redis.Client

func init() {
	rdb = redis.NewClient(&redis.Options{
		Addr: "redis:6379",
		DB:   0,
	})
}

func RateLimit(maxRequests int, windowSeconds int) func(http.HandlerFunc) http.HandlerFunc {
	// Rate limiting middleware using sliding window
	return func(next http.HandlerFunc) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			// Get client identifier (user ID or IP)
			clientID := getClientID(r)
			key := fmt.Sprintf("rate_limit:%s:%s", r.URL.Path, clientID)

			ctx := context.Background()
			now := time.Now().Unix()
			windowStart := now - int64(windowSeconds)

			// Use Redis sorted set (score = timestamp)
			pipe := rdb.Pipeline()

			// Remove old requests outside window
			pipe.ZRemRangeByScore(ctx, key, "0", strconv.FormatInt(windowStart, 10))

			// Count requests in window
			countCmd := pipe.ZCard(ctx, key)

			// Add current request
			pipe.ZAdd(ctx, key, &redis.Z{
				Score:  float64(now),
				Member: now,
			})

			// Set expiry
			pipe.Expire(ctx, key, time.Duration(windowSeconds)*time.Second)

			// Execute pipeline
			_, err := pipe.Exec(ctx)
			if err != nil {
				http.Error(w, "Internal error", http.StatusInternalServerError)
				return
			}

			requestCount := countCmd.Val()

			// Check if limit exceeded
			if requestCount >= int64(maxRequests) {
				w.Header().Set("Content-Type", "application/json")
				w.WriteHeader(http.StatusTooManyRequests)
				json.NewEncoder(w).Encode(map[string]interface{}{
					"error":       "Rate limit exceeded",
					"retry_after": windowSeconds,
				})
				return
			}

			// Add rate limit headers
			w.Header().Set("X-RateLimit-Limit", strconv.Itoa(maxRequests))
			w.Header().Set("X-RateLimit-Remaining", strconv.FormatInt(int64(maxRequests)-requestCount-1, 10))
			w.Header().Set("X-RateLimit-Reset", strconv.FormatInt(now+int64(windowSeconds), 10))

			next(w, r)
		}
	}
}

func getClientID(r *http.Request) string {
	// Get client identifier (user ID or IP)
	user, ok := r.Context().Value("user").(map[string]interface{})
	if ok {
		if id, ok := user["id"].(string); ok {
			return id
		}
	}
	return r.RemoteAddr
}

// Usage
func listUsers(w http.ResponseWriter, r *http.Request) {
	users := getUsersFromDB()
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(users)
}

func main() {
	http.HandleFunc("/api/users",
		RequireAuth(
			RateLimit(100, 60)(listUsers), // 100 requests per minute
		),
	)
	http.ListenAndServe(":8000", nil)
}
```

### Input Validation

```go
// validation.go
package main

import (
	"encoding/json"
	"net/http"

	"github.com/xeipuuv/gojsonschema"
)

// ValidateJSON middleware to validate JSON request body against schema
func ValidateJSON(schemaJSON string) func(http.HandlerFunc) http.HandlerFunc {
	return func(next http.HandlerFunc) http.HandlerFunc {
		return func(w http.ResponseWriter, r *http.Request) {
			var body interface{}
			if err := json.NewDecoder(r.Body).Decode(&body); err != nil {
				http.Error(w, "Invalid JSON", http.StatusBadRequest)
				return
			}

			// Validate against schema
			schemaLoader := gojsonschema.NewStringLoader(schemaJSON)
			documentLoader := gojsonschema.NewGoLoader(body)

			result, err := gojsonschema.Validate(schemaLoader, documentLoader)
			if err != nil {
				http.Error(w, err.Error(), http.StatusInternalServerError)
				return
			}

			if !result.Valid() {
				errors := make([]string, len(result.Errors()))
				for i, err := range result.Errors() {
					errors[i] = err.String()
				}
				w.Header().Set("Content-Type", "application/json")
				w.WriteHeader(http.StatusBadRequest)
				json.NewEncoder(w).Encode(map[string]interface{}{
					"error":   "Invalid request",
					"message": errors,
				})
				return
			}

			next(w, r)
		}
	}
}

// Define schemas
const USER_SCHEMA = `{
	"type": "object",
	"properties": {
		"email": {
			"type": "string",
			"format": "email",
			"maxLength": 255
		},
		"name": {
			"type": "string",
			"minLength": 1,
			"maxLength": 100
		},
		"age": {
			"type": "integer",
			"minimum": 0,
			"maximum": 150
		}
	},
	"required": ["email", "name"],
	"additionalProperties": false
}`

// Usage
func createUser(w http.ResponseWriter, r *http.Request) {
	var user map[string]interface{}
	json.NewDecoder(r.Body).Decode(&user)

	createdUser := createUserInDB(user)
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(createdUser)
}

func main() {
	http.HandleFunc("/api/users",
		RequireAuth(
			ValidateJSON(USER_SCHEMA)(createUser),
		),
	)
	http.ListenAndServe(":8000", nil)
}
```

### SQL Injection Prevention

```go
// BAD: SQL Injection vulnerability
func getUser(db *sql.DB, userID string) (*User, error) {
	// NEVER DO THIS!
	query := fmt.Sprintf("SELECT * FROM users WHERE id = %s", userID)
	result, err := db.Query(query)
	if err != nil {
		return nil, err
	}
	defer result.Close()
	// Vulnerable to injection!
	return parseUser(result), nil
}

// Attacker sends: userID = "1 OR 1=1"
// Query becomes: SELECT * FROM users WHERE id = 1 OR 1=1
// Returns all users!

// GOOD: Use parameterized queries
func getUser(db *sql.DB, userID string) (*User, error) {
	query := "SELECT id, email, name FROM users WHERE id = ?"
	var user User
	err := db.QueryRow(query, userID).Scan(&user.ID, &user.Email, &user.Name)
	if err != nil {
		return nil, err
	}
	return &user, nil
}

// Or use ORM (GORM)
import (
	"gorm.io/gorm"
	"gorm.io/driver/postgres"
)

type User struct {
	ID    uint   `gorm:"primaryKey"`
	Email string `gorm:"size:255"`
	Name  string `gorm:"size:100"`
}

func getUser(db *gorm.DB, userID uint) (*User, error) {
	var user User
	result := db.First(&user, userID)
	// Automatically parameterized and safe
	return &user, result.Error
}
```

## Secrets Management

**Never** hardcode secrets in code!

```go
// ❌ BAD: Hardcoded secrets
const (
	DATABASE_URL = "postgresql://admin:password123@db:5432/mydb"
	API_KEY      = "sk_live_abc123def456"
)

// ✓ GOOD: Environment variables
import "os"

var (
	DATABASE_URL = os.Getenv("DATABASE_URL")
	API_KEY      = os.Getenv("API_KEY")
)

// ✓ BETTER: Secret management service
import "yourapp/vault"

var (
	DATABASE_URL = vault.GetSecret("database/url")
	API_KEY      = vault.GetSecret("api/key")
)
```

### HashiCorp Vault

```
┌──────────────────────────────────────┐
│         HashiCorp Vault              │
│  ┌────────────────────────────────┐  │
│  │ Secrets Engine                 │  │
│  │  • database/url                │  │
│  │  • database/password           │  │
│  │  • api/key                     │  │
│  │  • encryption-keys             │  │
│  └────────────────────────────────┘  │
│  ┌────────────────────────────────┐  │
│  │ Authentication                 │  │
│  │  • Kubernetes                  │  │
│  │  • JWT                         │  │
│  │  • AppRole                     │  │
│  └────────────────────────────────┘  │
│  ┌────────────────────────────────┐  │
│  │ Encryption                     │  │
│  │  • At rest                     │  │
│  │  • In transit                  │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
```

**Implementation:**

```go
// vault_client.go
package vault

import (
	"fmt"
	"io/ioutil"
	"os"

	vault "github.com/hashicorp/vault/api"
)

var client *vault.Client

func init() {
	config := vault.DefaultConfig()
	config.Address = "https://vault:8200"

	var err error
	client, err = vault.NewClient(config)
	if err != nil {
		panic(err)
	}

	// Set token from environment
	token := os.Getenv("VAULT_TOKEN")
	if token != "" {
		client.SetToken(token)
	}
}

// GetSecret retrieves secret from Vault
func GetSecret(path string) (string, error) {
	secret, err := client.Logical().Read(fmt.Sprintf("secret/data/%s", path))
	if err != nil {
		return "", fmt.Errorf("failed to retrieve secret %s: %w", path, err)
	}

	if secret == nil || secret.Data == nil {
		return "", fmt.Errorf("secret %s not found", path)
	}

	data, ok := secret.Data["data"].(map[string]interface{})
	if !ok {
		return "", fmt.Errorf("invalid secret format for %s", path)
	}

	value, ok := data["value"].(string)
	if !ok {
		return "", fmt.Errorf("value not found in secret %s", path)
	}

	return value, nil
}

// RotateSecret updates secret in Vault
func RotateSecret(path string, newValue string) error {
	data := map[string]interface{}{
		"data": map[string]interface{}{
			"value": newValue,
		},
	}

	_, err := client.Logical().Write(fmt.Sprintf("secret/data/%s", path), data)
	if err != nil {
		return fmt.Errorf("failed to update secret %s: %w", path, err)
	}

	return nil
}

// AuthenticateKubernetes authenticates using Kubernetes service account
func AuthenticateKubernetes(role string) error {
	// Read JWT token from service account
	jwt, err := ioutil.ReadFile("/var/run/secrets/kubernetes.io/serviceaccount/token")
	if err != nil {
		return fmt.Errorf("failed to read service account token: %w", err)
	}

	// Login to Vault using Kubernetes auth
	data := map[string]interface{}{
		"role": role,
		"jwt":  string(jwt),
	}

	secret, err := client.Logical().Write("auth/kubernetes/login", data)
	if err != nil {
		return fmt.Errorf("kubernetes auth failed: %w", err)
	}

	// Set token from response
	client.SetToken(secret.Auth.ClientToken)
	return nil
}

// Usage
func main() {
	// Authenticate with Kubernetes
	if err := AuthenticateKubernetes("my-role"); err != nil {
		panic(err)
	}

	// Get secrets
	dbPassword, err := GetSecret("database/password")
	if err != nil {
		panic(err)
	}

	apiKey, err := GetSecret("api/key")
	if err != nil {
		panic(err)
	}

	fmt.Printf("Retrieved secrets successfully\n")
}
```

```go
// vault_client.go
package vault

import (
	"fmt"
	"io/ioutil"
	"os"

	vault "github.com/hashicorp/vault/api"
)

var client *vault.Client

func init() {
	config := vault.DefaultConfig()
	config.Address = "https://vault:8200"

	var err error
	client, err = vault.NewClient(config)
	if err != nil {
		panic(err)
	}

	// Set token from environment
	token := os.Getenv("VAULT_TOKEN")
	if token != "" {
		client.SetToken(token)
	}
}

// GetSecret retrieves secret from Vault
func GetSecret(path string) (string, error) {
	secret, err := client.Logical().Read(fmt.Sprintf("secret/data/%s", path))
	if err != nil {
		return "", fmt.Errorf("failed to retrieve secret %s: %w", path, err)
	}

	if secret == nil || secret.Data == nil {
		return "", fmt.Errorf("secret %s not found", path)
	}

	data, ok := secret.Data["data"].(map[string]interface{})
	if !ok {
		return "", fmt.Errorf("invalid secret format for %s", path)
	}

	value, ok := data["value"].(string)
	if !ok {
		return "", fmt.Errorf("value not found in secret %s", path)
	}

	return value, nil
}

// RotateSecret updates secret in Vault
func RotateSecret(path string, newValue string) error {
	data := map[string]interface{}{
		"data": map[string]interface{}{
			"value": newValue,
		},
	}

	_, err := client.Logical().Write(fmt.Sprintf("secret/data/%s", path), data)
	if err != nil {
		return fmt.Errorf("failed to update secret %s: %w", path, err)
	}

	return nil
}

// AuthenticateKubernetes authenticates using Kubernetes service account
func AuthenticateKubernetes(role string) error {
	// Read JWT token from service account
	jwt, err := ioutil.ReadFile("/var/run/secrets/kubernetes.io/serviceaccount/token")
	if err != nil {
		return fmt.Errorf("failed to read service account token: %w", err)
	}

	// Login to Vault using Kubernetes auth
	data := map[string]interface{}{
		"role": role,
		"jwt":  string(jwt),
	}

	secret, err := client.Logical().Write("auth/kubernetes/login", data)
	if err != nil {
		return fmt.Errorf("kubernetes auth failed: %w", err)
	}

	// Set token from response
	client.SetToken(secret.Auth.ClientToken)
	return nil
}

// Usage
func main() {
	// Authenticate with Kubernetes
	if err := AuthenticateKubernetes("my-role"); err != nil {
		panic(err)
	}

	// Get secrets
	dbPassword, err := GetSecret("database/password")
	if err != nil {
		panic(err)
	}

	apiKey, err := GetSecret("api/key")
	if err != nil {
		panic(err)
	}

	fmt.Printf("Retrieved secrets successfully\n")
}
```

**Kubernetes with Vault:**

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
spec:
  template:
    metadata:
      annotations:
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/role: "user-service"
        vault.hashicorp.com/agent-inject-secret-db: "database/creds"
        vault.hashicorp.com/agent-inject-template-db: |
          {{- with secret "database/creds" -}}
          export DATABASE_URL="postgresql://{{ .Data.username }}:{{ .Data.password }}@db:5432/mydb"
          {{- end }}
    spec:
      serviceAccountName: user-service
      containers:
        - name: app
          image: user-service:latest
          command: ["/bin/sh"]
          args:
            - -c
            - source /vault/secrets/db && ./user-service
```

## Security Scanning

### Container Scanning

```bash
# Scan Docker image for vulnerabilities
docker scan user-service:latest

# Output:
Testing user-service:latest...

✗ High severity vulnerability found in curl/libcurl
  Upgrade curl from 7.68.0 to 7.72.0

✗ Critical severity vulnerability found in openssl
  Upgrade openssl from 1.1.1d to 1.1.1k

Recommendations:
  • Update base image
  • Rebuild application
  • Review dependencies
```

**CI/CD Integration:**

```yaml
# .github/workflows/security.yml
name: Security Scan

on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      
      - name: Build Docker image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'myapp:${{ github.sha }}'
          format: 'table'
          exit-code: '1'  # Fail build if vulnerabilities found
          severity: 'CRITICAL,HIGH'
      
      - name: Run OWASP Dependency Check
        run: |
          wget https://github.com/jeremylong/DependencyCheck/releases/download/v6.5.3/dependency-check-6.5.3-release.zip
          unzip dependency-check-6.5.3-release.zip
          ./dependency-check/bin/dependency-check.sh --project "MyApp" --scan ./ --format "HTML"
      
      - name: Upload results
        uses: actions/upload-artifact@v2
        with:
          name: security-report
          path: dependency-check-report.html
```

### SAST (Static Application Security Testing)

```yaml
# .github/workflows/sast.yml
name: SAST

on: [push, pull_request]

jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      
      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: '1.21'
      
      - name: Run gosec (Go security scanner)
        run: |
          go install github.com/securego/gosec/v2/cmd/gosec@latest
          gosec -fmt=json -out=gosec-report.json ./...
      
      - name: Run staticcheck
        run: |
          go install honnef.co/go/tools/cmd/staticcheck@latest
          staticcheck ./...
      
      - name: Run go vet
        run: go vet ./...
      
      - name: Run SonarQube scan
        uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
      
      - name: Upload security reports
        uses: actions/upload-artifact@v2
        with:
          name: security-reports
          path: gosec-report.json
```

## Zero Trust Architecture

**Zero Trust**: Never trust, always verify.

```
Traditional Security (Perimeter-based):
┌─────────────────────────────────┐
│      Firewall (Trusted)         │
│  ┌────┐  ┌────┐  ┌────┐        │
│  │Svc1│──│Svc2│──│Svc3│        │
│  └────┘  └────┘  └────┘        │
│  All services trust each other  │
└─────────────────────────────────┘
        ↑
   Single breach → Full access


Zero Trust:
┌────┐       ┌────┐       ┌────┐
│Svc1│──Auth→│Svc2│──Auth→│Svc3│
└────┘       └────┘       └────┘
   ↓            ↓            ↓
 Verify      Verify      Verify
 
Every request authenticated & authorized
Breach of one service doesn't compromise others
```

**Zero Trust Principles:**

```
1. Verify explicitly
   • Authenticate every request
   • Use all available data (identity, location, device, etc.)

2. Least privilege access
   • Grant minimum necessary permissions
   • Just-in-time access

3. Assume breach
   • Segment access
   • Verify end-to-end
   • Monitor everything

4. Never trust, always verify
   • No "trusted" network zones
   • Verify inside and outside
```

**Implementation with Istio:**

```yaml
# Zero Trust with Istio
---
# Require mTLS for all services
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
spec:
  mtls:
    mode: STRICT

---
# Default deny all
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: deny-all
spec:
  {}

---
# Explicit allow: User Service → Order Service
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: user-to-order
spec:
  selector:
    matchLabels:
      app: order-service
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/default/sa/user-service"]
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/orders"]

---
# Explicit allow: Order Service → Payment Service
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: order-to-payment
spec:
  selector:
    matchLabels:
      app: payment-service
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/default/sa/order-service"]
      to:
        - operation:
            methods: ["POST"]
            paths: ["/api/charges"]
```

## Real-World Example: Secure E-Commerce System

```
┌──────────────────────────────────────────────┐
│              Internet                        │
└────────────────┬─────────────────────────────┘
                 │
                 ↓
┌────────────────────────────────────────────┐
│         API Gateway (Kong)                 │
│  • TLS Termination                         │
│  • JWT Verification                        │
│  • Rate Limiting (100 req/min)             │
│  • WAF (OWASP rules)                       │
└────────────┬───────────────────────────────┘
             │
        ┌────┼────┐
        ↓    ↓    ↓
   ┌────────────────────────────────────────┐
   │    Service Mesh (Istio)                │
   │  • mTLS between all services           │
   │  • Authorization policies              │
   │  • Zero trust enforcement              │
   └──┬─────────┬─────────┬─────────────────┘
      ↓         ↓         ↓
  ┌───────┐ ┌───────┐ ┌───────┐
  │ User  │ │Product│ │ Order │
  │Service│ │Service│ │Service│
  └───┬───┘ └───────┘ └───┬───┘
      │                   │
      ↓                   ↓
  ┌────────┐         ┌────────┐
  │Vault   │         │Vault   │
  │(Secrets)│         │(Secrets)│
  └────────┘         └────────┘

Security layers:
1. TLS encryption (internet → gateway)
2. JWT authentication (gateway)
3. Rate limiting (gateway)
4. mTLS (service → service)
5. Authorization (service mesh)
6. Secrets management (Vault)
7. Input validation (each service)
8. Audit logging (all layers)
```

## Summary and Key Takeaways

### Core Concepts

```
Authentication: Who are you?
• OAuth 2.0 / OpenID Connect
• JWT tokens
• Session management

Authorization: What can you do?
• RBAC (Role-Based Access Control)
• ABAC (Attribute-Based Access Control)
• Least privilege

Service-to-Service Security:
• Mutual TLS (mTLS)
• Service mesh (Istio)
• Certificate management

API Security:
• API Gateway
• Rate limiting
• Input validation
• SQL injection prevention

Secrets Management:
• Never hardcode secrets
• Use Vault or similar
• Rotate regularly

Zero Trust:
• Never trust, always verify
• Authenticate every request
• Least privilege access
```

### Security Checklist

```
□ Use HTTPS/TLS everywhere
□ Implement authentication (OAuth2/JWT)
□ Enforce authorization (RBAC/ABAC)
□ Secure service-to-service communication (mTLS)
□ Use API Gateway for centralized security
□ Implement rate limiting
□ Validate all input
□ Use parameterized queries (prevent SQL injection)
□ Manage secrets with Vault
□ Scan containers for vulnerabilities
□ Run SAST/DAST in CI/CD
□ Implement Zero Trust architecture
□ Enable audit logging
□ Monitor for security events
□ Have incident response plan
```

### Best Practices

```
1. Defense in depth
   Multiple security layers

2. Least privilege
   Grant minimum necessary access

3. Fail securely
   Deny by default

4. Keep it simple
   Complexity is the enemy of security

5. Assume breach
   Plan for compromise

6. Automate security
   Integrate into CI/CD

7. Monitor everything
   Detect threats early

8. Regular updates
   Patch vulnerabilities quickly
```

### The Path Forward

```
Chapter 11: Security ✓
    ↓
Chapter 12: Resiliency
    → Circuit breakers
    → Retry policies
    → Graceful degradation
```

## Practical Exercise

**Scenario**: Secure a microservices system

**Tasks**:

1. **Implement Authentication**:
   - Add JWT-based authentication
   - Create login endpoint
   - Add `@require_auth` decorator

2. **Implement Authorization**:
   - Define roles and permissions
   - Add `@require_permission` decorator
   - Test access control

3. **Secure Service-to-Service**:
   - Generate certificates
   - Configure mTLS
   - Test mutual authentication

4. **Add API Gateway**:
   - Set up Kong
   - Configure rate limiting
   - Add input validation

5. **Manage Secrets**:
   - Set up Vault
   - Store database credentials
   - Retrieve secrets in application

**Bonus**:
- Implement RBAC
- Add container scanning to CI/CD
- Configure Istio for Zero Trust
- Add audit logging

---

**Congratulations!** You now understand how to secure microservices. Next, we'll explore resiliency—handling failures gracefully.
