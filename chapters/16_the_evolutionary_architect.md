# Chapter 16: The Evolutionary Architect

## Introduction

You've learned microservices architecture, implementation patterns, and organizational structures. But who guides these decisions? Who ensures the system evolves correctly over time?

Enter: **The Evolutionary Architect**.

```
Traditional Architect:
┌────────────────────────────┐
│   "The Ivory Tower"        │
│                            │
│  • Designs upfront         │
│  • Detailed specs          │
│  • Command & control       │
│  • "Follow my blueprint"   │
└──────────┬─────────────────┘
           │
           ↓
    ┌──────────────┐
    │   Developers │  "But this doesn't work!"
    └──────────────┘

Evolutionary Architect:
┌────────────────────────────┐
│   "The Town Planner"       │
│                            │
│  • Sets principles         │
│  • Enables teams           │
│  • Evolves with feedback   │
│  • "Here are guardrails"   │
└──────────┬─────────────────┘
           │
           ↓
    ┌──────────────┐
    │   Teams      │  "We can innovate safely!"
    └──────────────┘

The Shift:
From: Dictating solutions
To: Enabling good decisions
```

This chapter explores:
- **Evolutionary Architect Role**: What it means
- **Architectural Decision Records (ADRs)**: Documenting decisions
- **Fitness Functions**: Automated governance
- **Technical Vision**: Setting direction
- **Enabling Teams**: Balancing autonomy with alignment

By the end, you'll know how to guide microservices evolution successfully.

## The Role of the Evolutionary Architect

### From Blueprint to Vision

```
Traditional Architecture:
┌──────────────────────────────────┐
│     Year 0: The Grand Design     │
│                                  │
│  Architect creates:              │
│  • 500-page spec                 │
│  • UML diagrams                  │
│  • Technology choices            │
│  • Implementation details        │
└──────────────┬───────────────────┘
               │
               ↓
        Years 1-3: Build
               ↓
          Reality ≠ Plan
          
Problem:
• Requirements change
• Technology evolves
• Team learns better ways
• Plan becomes obsolete

Evolutionary Architecture:
┌──────────────────────────────────┐
│   Continuous: Vision + Principles│
│                                  │
│  Architect defines:              │
│  • Strategic direction           │
│  • Core principles               │
│  • Quality attributes            │
│  • Constraints (what NOT to do)  │
└──────────────┬───────────────────┘
               │
               ↓
        ┌──────────────┐
        │ Teams decide │ ← Tactical decisions
        │ HOW to build │
        └──────┬───────┘
               │
               ↓ Feedback
        ┌──────────────┐
        │   Architect  │ ← Adjusts vision
        │   Observes   │
        └──────────────┘
```

### Responsibilities

```
┌────────────────────────────────────────────┐
│    Evolutionary Architect Responsibilities │
├────────────────────────────────────────────┤
│                                            │
│ 1. Strategic Direction                     │
│    • Define technical vision               │
│    • Choose architectural style            │
│    • Identify quality attributes           │
│    Example: "Event-driven microservices"   │
│                                            │
│ 2. Principles & Constraints                │
│    • Set guardrails                        │
│    • Define non-negotiables                │
│    • Establish standards                   │
│    Example: "All APIs must be versioned"   │
│                                            │
│ 3. Enable Teams                            │
│    • Provide guidance                      │
│    • Remove blockers                       │
│    • Build platforms                       │
│    Example: "Here's a service template"    │
│                                            │
│ 4. Monitor & Adapt                         │
│    • Track fitness functions               │
│    • Observe system evolution              │
│    • Adjust course                         │
│    Example: "We need better caching"       │
│                                            │
│ 5. Knowledge Sharing                       │
│    • Document decisions                    │
│    • Run architecture reviews              │
│    • Mentor teams                          │
│    Example: "Let's review your design"     │
│                                            │
│ 6. Technical Debt Management               │
│    • Identify debt                         │
│    • Prioritize fixes                      │
│    • Prevent accumulation                  │
│    Example: "Time to refactor auth"        │
│                                            │
└────────────────────────────────────────────┘
```

### Town Planner Analogy

```
City Planner (Architect):
┌────────────────────────────────┐
│   City Planning Decisions      │
├────────────────────────────────┤
│                                │
│ Decides:                       │
│ • Where roads go               │
│ • Zoning (residential/         │
│   commercial/industrial)       │
│ • Building height limits       │
│ • Utility infrastructure       │
│ • Parks and public spaces      │
│                                │
│ Does NOT decide:               │
│ • What color to paint houses   │
│ • Interior house design        │
│ • What business to open        │
│ • Landscaping choices          │
└────────────────────────────────┘

Software Architect:
┌────────────────────────────────┐
│   Architecture Decisions       │
├────────────────────────────────┤
│                                │
│ Decides:                       │
│ • Communication patterns       │
│ • Service boundaries           │
│ • Data storage strategy        │
│ • Security standards           │
│ • Observability approach       │
│                                │
│ Does NOT decide:               │
│ • Variable names               │
│ • Which HTTP library to use    │
│ • Code formatting              │
│ • Local algorithms             │
└────────────────────────────────┘

Balance: Strategic constraints + Tactical freedom
```

## Architectural Decision Records (ADRs)

**ADR**: Document capturing an important architectural decision.

### Why ADRs Matter

```
Without ADRs:
Developer: "Why did we choose Kafka?"
Senior Dev: "I think Bob decided... but he left"
Developer: "Should we switch to RabbitMQ?"
Team: "We don't know the original reasons..."
→ Risk of breaking unknown assumptions

With ADRs:
Developer: "Why did we choose Kafka?"
[Reads ADR-005]
→ "Ah, we need message replay for event sourcing"
→ "RabbitMQ doesn't support that well"
→ "Decision makes sense"
```

### ADR Template

```markdown
# ADR-001: Use Event-Driven Architecture for Order Processing

## Status
Accepted

## Context
We need to build an order processing system that:
- Handles 10,000 orders/hour (peak)
- Integrates with inventory, payment, and shipping
- Provides audit trail for compliance
- Allows future services to react to order events

Current approach (synchronous REST):
- High coupling between services
- Difficult to add new consumers
- No audit trail
- Cascading failures

## Decision
We will use event-driven architecture with Apache Kafka:
- Order service publishes events to Kafka
- Other services subscribe to events
- Events stored in Kafka (audit trail)
- Loose coupling

## Consequences

### Positive
- **Loose coupling**: Services don't know about each other
- **Scalability**: Easy to add new event consumers
- **Audit trail**: All events persisted in Kafka
- **Resilience**: Services can fail independently
- **Replay**: Can replay events for debugging/recovery

### Negative
- **Complexity**: More moving parts (Kafka cluster)
- **Eventual consistency**: No immediate consistency
- **Learning curve**: Team needs to learn event-driven patterns
- **Operational overhead**: Need to operate Kafka
- **Debugging**: Harder to trace flow across services

### Risks
- Kafka outage impacts all services
  - Mitigation: Run Kafka in HA mode (3+ brokers)
- Schema evolution challenges
  - Mitigation: Use schema registry (Confluent Schema Registry)
- Message ordering issues
  - Mitigation: Use partition keys for related events

## Alternatives Considered

### 1. Synchronous REST APIs
- Rejected: High coupling, cascading failures
- Would be simpler but doesn't meet scalability needs

### 2. RabbitMQ
- Rejected: No built-in event replay/audit trail
- Better for task queues, not event streaming

### 3. AWS EventBridge
- Rejected: Vendor lock-in, higher cost
- Good option if already on AWS

## References
- [Martin Fowler: Event-Driven Architecture](https://martinfowler.com/articles/201701-event-driven.html)
- [Jay Kreps: The Log](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)

## Notes
- Revisit in 6 months to evaluate if Kafka meets needs
- Team training scheduled for next sprint
- Proof of concept completed: ADR-001-POC

---
Date: 2026-01-15
Author: Alice (alice@example.com)
Reviewers: Bob, Charlie, Diana
```

### ADR Lifecycle

```
ADR States:
┌──────────┐
│ Proposed │  Initial draft
└────┬─────┘
     │
     ↓ (After review)
┌──────────┐
│ Accepted │  Decision made
└────┬─────┘
     │
     ├─────────┐
     │         │
     ↓         ↓
┌──────────┐ ┌──────────┐
│  Active  │ │Superseded│  Replaced by ADR-042
└──────────┘ └──────────┘
     │
     ↓ (If decision was wrong)
┌──────────┐
│Deprecated│  No longer valid
└──────────┘
```

### ADR Management Tool

```go
// adr.go - Simple ADR management tool
package main

import (
	"fmt"
	"os"
	"path/filepath"
	"sort"
	"strconv"
	"strings"
	"time"
)

type ADR struct {
	Number string
	Title  string
	Status string
	File   string
}

type ADRManager struct {
	adrDir string
}

func NewADRManager(adrDir string) (*ADRManager, error) {
	if adrDir == "" {
		adrDir = "./docs/adrs"
	}
	
	// Create directory if it doesn't exist
	if err := os.MkdirAll(adrDir, 0755); err != nil {
		return nil, err
	}
	
	return &ADRManager{adrDir: adrDir}, nil
}

func (m *ADRManager) CreateADR(title string) (string, error) {
	// Get next ADR number
	files, err := filepath.Glob(filepath.Join(m.adrDir, "ADR-*.md"))
	if err != nil {
		return "", err
	}
	nextNum := len(files) + 1
	
	// Create filename
	slug := strings.ToLower(strings.ReplaceAll(title, " ", "-"))
	filename := fmt.Sprintf("ADR-%03d-%s.md", nextNum, slug)
	filePath := filepath.Join(m.adrDir, filename)
	
	// Create template
	template := fmt.Sprintf(`# ADR-%03d: %s

## Status
Proposed

## Context
What is the issue we're trying to solve?

## Decision
What decision did we make?

## Consequences

### Positive
- What are the benefits?

### Negative
- What are the drawbacks?

### Risks
- What could go wrong?
- How do we mitigate?

## Alternatives Considered

### 1. Alternative A
- Why rejected?

### 2. Alternative B
- Why rejected?

## References
- Links to resources

## Notes
- Additional context

---
Date: %s
Author: 
Reviewers: 
`, nextNum, title, time.Now().Format("2006-01-02"))
	
	// Write file
	if err := os.WriteFile(filePath, []byte(template), 0644); err != nil {
		return "", err
	}
	
	fmt.Printf("Created: %s\n", filePath)
	return filePath, nil
}

func (m *ADRManager) ListADRs() ([]ADR, error) {
	files, err := filepath.Glob(filepath.Join(m.adrDir, "ADR-*.md"))
	if err != nil {
		return nil, err
	}
	sort.Strings(files)
	
	adrs := []ADR{}
	for _, file := range files {
		content, err := os.ReadFile(file)
		if err != nil {
			continue
		}
		
		lines := strings.Split(string(content), "\n")
		
		// Extract title and status
		title := strings.TrimPrefix(lines[0], "# ")
		status := "Unknown"
		
		for i, line := range lines {
			if strings.HasPrefix(line, "## Status") && i+1 < len(lines) {
				status = strings.TrimSpace(lines[i+1])
				break
			}
		}
		
		// Extract number from filename
		base := filepath.Base(file)
		parts := strings.Split(base, "-")
		number := ""
		if len(parts) > 1 {
			number = parts[1]
		}
		
		adrs = append(adrs, ADR{
			Number: number,
			Title:  title,
			Status: status,
			File:   base,
		})
	}
	
	return adrs, nil
}

func (m *ADRManager) SupersedeADR(oldNum, newNum int) error {
	pattern := filepath.Join(m.adrDir, fmt.Sprintf("ADR-%03d-*.md", oldNum))
	matches, err := filepath.Glob(pattern)
	if err != nil {
		return err
	}
	
	if len(matches) == 0 {
		fmt.Printf("ADR-%03d not found\n", oldNum)
		return nil
	}
	
	filePath := matches[0]
	content, err := os.ReadFile(filePath)
	if err != nil {
		return err
	}
	
	// Update status
	newContent := strings.Replace(
		string(content),
		"## Status\nAccepted",
		fmt.Sprintf("## Status\nSuperseded by ADR-%03d", newNum),
		1,
	)
	
	if err := os.WriteFile(filePath, []byte(newContent), 0644); err != nil {
		return err
	}
	
	fmt.Printf("Updated: %s\n", filepath.Base(filePath))
	return nil
}

func (m *ADRManager) GenerateIndex() error {
	adrs, err := m.ListADRs()
	if err != nil {
		return err
	}
	
	index := "# Architectural Decision Records\n\n"
	index += "| Number | Title | Status |\n"
	index += "|--------|-------|--------|\n"
	
	for _, adr := range adrs {
		index += fmt.Sprintf("| %s | [%s](%s) | %s |\n",
			adr.Number, adr.Title, adr.File, adr.Status)
	}
	
	indexPath := filepath.Join(m.adrDir, "README.md")
	if err := os.WriteFile(indexPath, []byte(index), 0644); err != nil {
		return err
	}
	
	return nil
}

func main() {
	if len(os.Args) < 2 {
		fmt.Println("Usage:")
		fmt.Println("  go run adr.go create <title>")
		fmt.Println("  go run adr.go list")
		fmt.Println("  go run adr.go supersede <old_num> <new_num>")
		fmt.Println("  go run adr.go index")
		os.Exit(1)
	}
	
	manager, err := NewADRManager("./docs/adrs")
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error: %v\n", err)
		os.Exit(1)
	}
	
	command := os.Args[1]
	
	switch command {
	case "create":
		if len(os.Args) < 3 {
			fmt.Println("Error: title required")
			os.Exit(1)
		}
		title := strings.Join(os.Args[2:], " ")
		if _, err := manager.CreateADR(title); err != nil {
			fmt.Fprintf(os.Stderr, "Error: %v\n", err)
			os.Exit(1)
		}
		
	case "list":
		adrs, err := manager.ListADRs()
		if err != nil {
			fmt.Fprintf(os.Stderr, "Error: %v\n", err)
			os.Exit(1)
		}
		for _, adr := range adrs {
			fmt.Printf("ADR-%s: %s (%s)\n", adr.Number, adr.Title, adr.Status)
		}
		
	case "supersede":
		if len(os.Args) < 4 {
			fmt.Println("Error: old_num and new_num required")
			os.Exit(1)
		}
		oldNum, _ := strconv.Atoi(os.Args[2])
		newNum, _ := strconv.Atoi(os.Args[3])
		if err := manager.SupersedeADR(oldNum, newNum); err != nil {
			fmt.Fprintf(os.Stderr, "Error: %v\n", err)
			os.Exit(1)
		}
		
	case "index":
		if err := manager.GenerateIndex(); err != nil {
			fmt.Fprintf(os.Stderr, "Error: %v\n", err)
			os.Exit(1)
		}
		fmt.Println("Generated: docs/adrs/README.md")
		
	default:
		fmt.Printf("Unknown command: %s\n", command)
		os.Exit(1)
	}
}

// Usage:
// $ go run adr.go create "Use Kafka for events"
// Created: docs/adrs/ADR-001-use-kafka-for-events.md
//
// $ go run adr.go list
// ADR-001: Use Kafka for events (Proposed)
// ADR-002: Adopt GraphQL (Accepted)
// ADR-003: Choose PostgreSQL (Accepted)
```

## Fitness Functions

**Fitness Function**: Automated test that verifies architectural characteristics.

```
Manual Governance:
┌──────────────┐
│  Architect   │  "All APIs must have auth"
└──────┬───────┘
       │
       ↓ Code review (manual)
┌──────────────┐
│  Developer   │  "Oops, I forgot!"
└──────────────┘

Problem: Humans forget, can't scale

Automated Governance (Fitness Functions):
┌──────────────┐
│  CI/CD       │  Runs fitness functions
└──────┬───────┘
       │
       ↓ Automated test
┌──────────────┐
│ ✗ Build fails│  "API missing auth!"
└──────────────┘

Benefit: Always enforced, scales
```

### Fitness Function Examples

```go
// tests/fitness_functions_test.go
// Fitness functions enforce architectural decisions
package tests

import (
	"bufio"
	"fmt"
	"go/ast"
	"go/parser"
	"go/token"
	"io/fs"
	"os"
	"path/filepath"
	"regexp"
	"strings"
	"testing"
)

// FitnessFunction is the base interface for all fitness functions
type FitnessFunction interface {
	Check() bool
	GetViolations() []string
	Name() string
}

// AllAPIsHaveAuthentication verifies all API endpoints have authentication
type AllAPIsHaveAuthentication struct {
	servicesDir string
}

func NewAllAPIsHaveAuthentication(servicesDir string) *AllAPIsHaveAuthentication {
	if servicesDir == "" {
		servicesDir = "./services"
	}
	return &AllAPIsHaveAuthentication{servicesDir: servicesDir}
}

func (f *AllAPIsHaveAuthentication) Name() string {
	return "AllAPIsHaveAuthentication"
}

func (f *AllAPIsHaveAuthentication) Check() bool {
	return len(f.GetViolations()) == 0
}

func (f *AllAPIsHaveAuthentication) GetViolations() []string {
	violations := []string{}
	
	// Find all Go files with HTTP handlers
	filepath.WalkDir(f.servicesDir, func(path string, d fs.DirEntry, err error) error {
		if err != nil || d.IsDir() || !strings.HasSuffix(path, ".go") {
			return nil
		}
		
		content, err := os.ReadFile(path)
		if err != nil {
			return nil
		}
		
		fset := token.NewFileSet()
		node, err := parser.ParseFile(fset, path, content, parser.ParseComments)
		if err != nil {
			return nil
		}
		
		// Look for handler functions without auth middleware
		ast.Inspect(node, func(n ast.Node) bool {
			funcDecl, ok := n.(*ast.FuncDecl)
			if !ok {
				return true
			}
			
			// Check if it's an HTTP handler (has http.ResponseWriter and *http.Request)
			if f.isHTTPHandler(funcDecl) {
				// Check for auth in function name or comments
				hasAuth := f.hasAuthCheck(funcDecl)
				if !hasAuth {
					pos := fset.Position(funcDecl.Pos())
					violations = append(violations,
						fmt.Sprintf("%s:%d - Handler '%s' missing authentication",
							path, pos.Line, funcDecl.Name.Name))
				}
			}
			return true
		})
		
		return nil
	})
	
	return violations
}

func (f *AllAPIsHaveAuthentication) isHTTPHandler(fn *ast.FuncDecl) bool {
	if fn.Type.Params == nil || len(fn.Type.Params.List) < 2 {
		return false
	}
	
	params := fn.Type.Params.List
	hasResponseWriter := false
	hasRequest := false
	
	for _, param := range params {
		if sel, ok := param.Type.(*ast.SelectorExpr); ok {
			if sel.Sel.Name == "ResponseWriter" {
				hasResponseWriter = true
			}
		}
		if star, ok := param.Type.(*ast.StarExpr); ok {
			if sel, ok := star.X.(*ast.SelectorExpr); ok {
				if sel.Sel.Name == "Request" {
					hasRequest = true
				}
			}
		}
	}
	
	return hasResponseWriter && hasRequest
}

func (f *AllAPIsHaveAuthentication) hasAuthCheck(fn *ast.FuncDecl) bool {
	name := strings.ToLower(fn.Name.Name)
	if strings.Contains(name, "auth") || strings.Contains(name, "login") {
		return true
	}
	
	// Check function comments
	if fn.Doc != nil {
		for _, comment := range fn.Doc.List {
			text := strings.ToLower(comment.Text)
			if strings.Contains(text, "auth") || strings.Contains(text, "public") {
				return true
			}
		}
	}
	
	return false
}

// ServiceDependenciesAreAcyclic verifies no circular dependencies between services
type ServiceDependenciesAreAcyclic struct {
	servicesDir string
}

func NewServiceDependenciesAreAcyclic(servicesDir string) *ServiceDependenciesAreAcyclic {
	if servicesDir == "" {
		servicesDir = "./services"
	}
	return &ServiceDependenciesAreAcyclic{servicesDir: servicesDir}
}

func (f *ServiceDependenciesAreAcyclic) Name() string {
	return "ServiceDependenciesAreAcyclic"
}

func (f *ServiceDependenciesAreAcyclic) Check() bool {
	return len(f.GetViolations()) == 0
}

func (f *ServiceDependenciesAreAcyclic) GetViolations() []string {
	// Build dependency graph
	dependencies := make(map[string][]string)
	
	entries, err := os.ReadDir(f.servicesDir)
	if err != nil {
		return []string{fmt.Sprintf("Error reading services dir: %v", err)}
	}
	
	for _, entry := range entries {
		if !entry.IsDir() {
			continue
		}
		serviceName := entry.Name()
		dependencies[serviceName] = f.getServiceDependencies(
			filepath.Join(f.servicesDir, serviceName))
	}
	
	// Find cycles
	cycles := f.findCycles(dependencies)
	
	violations := []string{}
	for _, cycle := range cycles {
		violations = append(violations,
			fmt.Sprintf("Circular dependency: %s", strings.Join(cycle, " -> ")))
	}
	
	return violations
}

func (f *ServiceDependenciesAreAcyclic) getServiceDependencies(serviceDir string) []string {
	deps := []string{}
	
	// Look for service URLs in config files
	configFile := filepath.Join(serviceDir, "config.go")
	content, err := os.ReadFile(configFile)
	if err != nil {
		return deps
	}
	
	// Find patterns like: UserServiceURL = "http://user-service"
	re := regexp.MustCompile(`(\w+)ServiceURL\s*=\s*"http://(\w+)-service"`)
	matches := re.FindAllStringSubmatch(string(content), -1)
	
	for _, match := range matches {
		if len(match) > 2 {
			deps = append(deps, strings.ToLower(match[2]))
		}
	}
	
	return deps
}

func (f *ServiceDependenciesAreAcyclic) findCycles(graph map[string][]string) [][]string {
	cycles := [][]string{}
	visited := make(map[string]bool)
	path := []string{}
	
	var dfs func(node string)
	dfs = func(node string) {
		// Check if node is in current path (cycle detected)
		for i, p := range path {
			if p == node {
				cycle := append([]string{}, path[i:]...)
				cycle = append(cycle, node)
				cycles = append(cycles, cycle)
				return
			}
		}
		
		if visited[node] {
			return
		}
		
		visited[node] = true
		path = append(path, node)
		
		for _, neighbor := range graph[node] {
			dfs(neighbor)
		}
		
		path = path[:len(path)-1]
	}
	
	for node := range graph {
		dfs(node)
	}
	
	return cycles
}

// ServicesSmallerThan1000Lines verifies services stay small
type ServicesSmallerThan1000Lines struct {
	servicesDir string
	maxLines    int
}

func NewServicesSmallerThan1000Lines(servicesDir string, maxLines int) *ServicesSmallerThan1000Lines {
	if servicesDir == "" {
		servicesDir = "./services"
	}
	if maxLines == 0 {
		maxLines = 1000
	}
	return &ServicesSmallerThan1000Lines{
		servicesDir: servicesDir,
		maxLines:    maxLines,
	}
}

func (f *ServicesSmallerThan1000Lines) Name() string {
	return "ServicesSmallerThan1000Lines"
}

func (f *ServicesSmallerThan1000Lines) Check() bool {
	return len(f.GetViolations()) == 0
}

func (f *ServicesSmallerThan1000Lines) GetViolations() []string {
	violations := []string{}
	
	entries, err := os.ReadDir(f.servicesDir)
	if err != nil {
		return violations
	}
	
	for _, entry := range entries {
		if !entry.IsDir() {
			continue
		}
		
		totalLines := 0
		serviceDir := filepath.Join(f.servicesDir, entry.Name())
		
		filepath.WalkDir(serviceDir, func(path string, d fs.DirEntry, err error) error {
			if err != nil || d.IsDir() || !strings.HasSuffix(path, ".go") {
				return nil
			}
			
			file, err := os.Open(path)
			if err != nil {
				return nil
			}
			defer file.Close()
			
			scanner := bufio.NewScanner(file)
			for scanner.Scan() {
				totalLines++
			}
			
			return nil
		})
		
		if totalLines > f.maxLines {
			violations = append(violations,
				fmt.Sprintf("Service '%s' too large: %d lines (max: %d)",
					entry.Name(), totalLines, f.maxLines))
		}
	}
	
	return violations
}

// AllServicesHaveHealthCheck verifies all services have /health endpoint
type AllServicesHaveHealthCheck struct {
	servicesDir string
}

func NewAllServicesHaveHealthCheck(servicesDir string) *AllServicesHaveHealthCheck {
	if servicesDir == "" {
		servicesDir = "./services"
	}
	return &AllServicesHaveHealthCheck{servicesDir: servicesDir}
}

func (f *AllServicesHaveHealthCheck) Name() string {
	return "AllServicesHaveHealthCheck"
}

func (f *AllServicesHaveHealthCheck) Check() bool {
	return len(f.GetViolations()) == 0
}

func (f *AllServicesHaveHealthCheck) GetViolations() []string {
	violations := []string{}
	
	entries, err := os.ReadDir(f.servicesDir)
	if err != nil {
		return violations
	}
	
	for _, entry := range entries {
		if !entry.IsDir() {
			continue
		}
		
		hasHealth := false
		serviceDir := filepath.Join(f.servicesDir, entry.Name())
		
		filepath.WalkDir(serviceDir, func(path string, d fs.DirEntry, err error) error {
			if err != nil || d.IsDir() || !strings.HasSuffix(path, ".go") {
				return nil
			}
			
			content, err := os.ReadFile(path)
			if err != nil {
				return nil
			}
			
			text := string(content)
			if strings.Contains(text, "/health") && 
			   (strings.Contains(text, "HandleFunc") || strings.Contains(text, "Handle")) {
				hasHealth = true
			}
			
			return nil
		})
		
		if !hasHealth {
			violations = append(violations,
				fmt.Sprintf("Service '%s' missing /health endpoint", entry.Name()))
		}
	}
	
	return violations
}

// RunFitnessFunctions runs all fitness functions
func RunFitnessFunctions() int {
	functions := []FitnessFunction{
		NewAllAPIsHaveAuthentication(""),
		NewServiceDependenciesAreAcyclic(""),
		NewServicesSmallerThan1000Lines("", 1000),
		NewAllServicesHaveHealthCheck(""),
	}
	
	fmt.Println("Running Fitness Functions...")
	fmt.Println(strings.Repeat("=", 60))
	
	allPassed := true
	
	for _, fn := range functions {
		fmt.Printf("\n%s:\n", fn.Name())
		
		if fn.Check() {
			fmt.Println("  ✓ PASSED")
		} else {
			fmt.Println("  ✗ FAILED")
			allPassed = false
			
			violations := fn.GetViolations()
			for _, violation := range violations {
				fmt.Printf("    - %s\n", violation)
			}
		}
	}
	
	fmt.Println("\n" + strings.Repeat("=", 60))
	
	if allPassed {
		fmt.Println("All fitness functions passed!")
		return 0
	} else {
		fmt.Println("Some fitness functions failed!")
		return 1
	}
}

// Test integration
func TestFitnessFunctions(t *testing.T) {
	exitCode := RunFitnessFunctions()
	if exitCode != 0 {
		t.Fatalf("Fitness functions failed with exit code %d", exitCode)
	}
}

// CI/CD Integration:
// .github/workflows/fitness.yml
// name: Fitness Functions
// on: [push, pull_request]
// jobs:
//   fitness:
//     runs-on: ubuntu-latest
//     steps:
//       - uses: actions/checkout@v2
//       - uses: actions/setup-go@v3
//         with:
//           go-version: '1.21'
//       - name: Run Fitness Functions
//         run: go test -v ./tests/fitness_functions_test.go
```

## Technical Vision

### Creating a Vision

```
Technical Vision Document:

┌────────────────────────────────────────────┐
│      E-Commerce Platform Vision           │
│           (2026-2028)                      │
├────────────────────────────────────────────┤
│                                            │
│ Mission:                                   │
│ Build scalable, resilient platform that   │
│ handles 100M users with 99.99% uptime     │
│                                            │
│ Architectural Style:                       │
│ Event-driven microservices                │
│                                            │
│ Core Principles:                           │
│ 1. Services are autonomous                │
│ 2. Communication via events                │
│ 3. Data ownership per service              │
│ 4. API-first design                        │
│ 5. Observable by default                   │
│                                            │
│ Quality Attributes (Priority):             │
│ 1. Availability (99.99%)                   │
│ 2. Scalability (100M users)                │
│ 3. Performance (p95 < 200ms)               │
│ 4. Security (zero trust)                   │
│ 5. Maintainability                         │
│                                            │
│ Technology Standards:                      │
│ • Language: GO (services), TypeScript  │
│ • API: REST + gRPC (internal)              │
│ • Events: Apache Kafka                     │
│ • Databases: PostgreSQL, Redis             │
│ • Containers: Docker + Kubernetes          │
│ • Observability: Prometheus, Jaeger        │
│                                            │
│ Constraints:                               │
│ • No shared databases                      │
│ • All APIs versioned                       │
│ • All services have health checks          │
│ • Max service size: 1000 lines             │
│ • All data encrypted at rest               │
│                                            │
│ Team Structure:                            │
│ • Two-pizza teams (6-8 people)             │
│ • Cross-functional                         │
│ • Full ownership (build + run)             │
│                                            │
└────────────────────────────────────────────┘
```

### From Vision to Implementation

```
Vision → Principles → Practices → Tools

Example: "Services are autonomous"
     ↓
Principle: Loose coupling
     ↓
Practice: Event-driven architecture
     ↓
Tools: Kafka, schema registry
     ↓
Standards:
• Async events for all inter-service comm
• Schemas versioned in registry
• Consumer groups for scalability
• Dead letter queues for errors
     ↓
Fitness Functions:
✓ No direct HTTP calls between services
✓ All events have schemas
✓ Services don't share databases
```

## Balancing Autonomy and Alignment

### The Autonomy Spectrum

```
Too Little Autonomy:
┌─────────────────────────────┐
│      Central Control        │
│                             │
│  Architect approves every   │
│  decision                   │
│                             │
│  Result:                    │
│  • Slow                     │
│  • Teams demotivated        │
│  • Bottleneck               │
└─────────────────────────────┘

Too Much Autonomy:
┌─────────────────────────────┐
│      Total Freedom          │
│                             │
│  Teams choose anything      │
│  No standards               │
│                             │
│  Result:                    │
│  • Chaos                    │
│  • Incompatible systems     │
│  • Can't share knowledge    │
└─────────────────────────────┘

Balanced:
┌─────────────────────────────┐
│   Aligned Autonomy          │
│                             │
│  Clear principles           │
│  Teams decide HOW           │
│  Within guardrails          │
│                             │
│  Result:                    │
│  • Fast                     │
│  • Consistent               │
│  • Innovative               │
└─────────────────────────────┘
```

### The Three Levels of Decisions

```
Level 1: Strategic (Architect decides)
┌────────────────────────────────────┐
│ • Architectural style              │
│ • Core technologies                │
│ • Quality attributes               │
│ • Security model                   │
│                                    │
│ Example:                           │
│ "We use event-driven microservices"│
└────────────────────────────────────┘

Level 2: Tactical (Teams decide with guidance)
┌────────────────────────────────────┐
│ • Service boundaries               │
│ • Data models                      │
│ • API design                       │
│ • Technology within constraints    │
│                                    │
│ Example:                           │
│ "We'll use PostgreSQL for catalog" │
└────────────────────────────────────┘

Level 3: Implementation (Teams decide)
┌────────────────────────────────────┐
│ • Code structure                   │
│ • Algorithms                       │
│ • Variable names                   │
│ • Test approaches                  │
│                                    │
│ Example:                           │
│ "We'll use pytest for tests"       │
└────────────────────────────────────┘
```

### Architecture Review Process

```go
// architecture_review.go
// Architecture Review Checklist
package main

import (
	"bufio"
	"fmt"
	"os"
	"strings"
)

type ArchitectureReview struct {
	serviceName string
	findings    []string
}

func NewArchitectureReview(serviceName string) *ArchitectureReview {
	return &ArchitectureReview{
		serviceName: serviceName,
		findings:    []string{},
	}
}

func (r *ArchitectureReview) askQuestions(category string, questions []string, checkFunc func(string) bool) {
	reader := bufio.NewReader(os.Stdin)
	fmt.Printf("\n%s\n", category)
	
	for _, q := range questions {
		fmt.Printf("  %s ", q)
		answer, _ := reader.ReadString('\n')
		answer = strings.TrimSpace(strings.ToLower(answer))
		
		if checkFunc(answer) {
			r.findings = append(r.findings, fmt.Sprintf("%s: %s", category, q))
		}
	}
}

func (r *ArchitectureReview) ReviewServiceBoundaries() {
	questions := []string{
		"Does service have single responsibility?",
		"Is domain clearly defined?",
		"What are the boundaries?",
		"Could this be split further?",
	}
	
	checkFunc := func(answer string) bool {
		return answer == "no" || answer == "n"
	}
	
	r.askQuestions("📦 Service Boundaries", questions, checkFunc)
}

func (r *ArchitectureReview) ReviewDependencies() {
	questions := []string{
		"What services does this depend on?",
		"Are dependencies minimal?",
		"Any circular dependencies?",
		"Can it run independently?",
	}
	
	checkFunc := func(answer string) bool {
		return answer == "no" || answer == "n" || answer == "many"
	}
	
	r.askQuestions("🔗 Dependencies", questions, checkFunc)
}

func (r *ArchitectureReview) ReviewDataManagement() {
	questions := []string{
		"Does service own its data?",
		"Any shared databases?",
		"Is schema versioned?",
		"How is data migrated?",
	}
	
	checkFunc := func(answer string) bool {
		return strings.Contains(answer, "shared") || answer == "no" || answer == "n"
	}
	
	r.askQuestions("💾 Data Management", questions, checkFunc)
}

func (r *ArchitectureReview) ReviewCommunication() {
	questions := []string{
		"How does it communicate (sync/async)?",
		"Are APIs versioned?",
		"Is contract tested?",
		"Fallback for failures?",
	}
	
	checkFunc := func(answer string) bool {
		return answer == "no" || answer == "n"
	}
	
	r.askQuestions("📡 Communication", questions, checkFunc)
}

func (r *ArchitectureReview) ReviewObservability() {
	questions := []string{
		"Are metrics exposed?",
		"Is structured logging used?",
		"Is tracing implemented?",
		"Are health checks defined?",
	}
	
	checkFunc := func(answer string) bool {
		return answer == "no" || answer == "n"
	}
	
	r.askQuestions("🔍 Observability", questions, checkFunc)
}

func (r *ArchitectureReview) ReviewSecurity() {
	questions := []string{
		"Is authentication implemented?",
		"Is authorization per endpoint?",
		"Are secrets in vault?",
		"Is data encrypted?",
	}
	
	checkFunc := func(answer string) bool {
		return answer == "no" || answer == "n"
	}
	
	r.askQuestions("🔒 Security", questions, checkFunc)
}

func (r *ArchitectureReview) ReviewResilience() {
	questions := []string{
		"Are timeouts configured?",
		"Is circuit breaker used?",
		"Are retries with backoff?",
		"Graceful degradation?",
	}
	
	checkFunc := func(answer string) bool {
		return answer == "no" || answer == "n"
	}
	
	r.askQuestions("💪 Resilience", questions, checkFunc)
}

func (r *ArchitectureReview) GenerateReport() bool {
	fmt.Println("\n" + strings.Repeat("=", 60))
	fmt.Printf("Architecture Review: %s\n", r.serviceName)
	fmt.Println(strings.Repeat("=", 60))
	
	if len(r.findings) == 0 {
		fmt.Println("\n✅ No issues found!")
		fmt.Println("Service approved for implementation.")
		return true
	}
	
	fmt.Printf("\n⚠️  Found %d issues:\n", len(r.findings))
	for i, finding := range r.findings {
		fmt.Printf("%d. %s\n", i+1, finding)
	}
	fmt.Println("\nPlease address these before proceeding.")
	
	return false
}

func main() {
	reader := bufio.NewReader(os.Stdin)
	
	fmt.Print("Service name: ")
	serviceName, _ := reader.ReadString('\n')
	serviceName = strings.TrimSpace(serviceName)
	
	review := NewArchitectureReview(serviceName)
	
	review.ReviewServiceBoundaries()
	review.ReviewDependencies()
	review.ReviewDataManagement()
	review.ReviewCommunication()
	review.ReviewObservability()
	review.ReviewSecurity()
	review.ReviewResilience()
	
	approved := review.GenerateReport()
	
	if !approved {
		os.Exit(1)
	}
}
```

## Managing Technical Debt

```
Technical Debt Quadrant:

        Deliberate
            ↑
            │
   Quadrant 2│Quadrant 1
   "We know │"We need to
    it's    │ship now,
    debt"   │will fix"
────────────┼──────────────
   Quadrant 3│Quadrant 4
   "We didn't│"We didn't
    know    │know better
    better" │and rushed"
            │
            ↓
        Inadvertent

Best: Quadrant 1 (deliberate, aware)
Worst: Quadrant 4 (inadvertent, reckless)
```

### Technical Debt Register

```go
// technical_debt_register.go
package main

import (
	"fmt"
	"strings"
	"time"
)

type DebtSeverity int

const (
	LOW DebtSeverity = iota + 1 // Minor issue, low impact
	MEDIUM                       // Moderate issue
	HIGH                         // Major issue, high impact
	CRITICAL                     // Blocking, must fix soon
)

func (s DebtSeverity) String() string {
	switch s {
	case LOW:
		return "LOW"
	case MEDIUM:
		return "MEDIUM"
	case HIGH:
		return "HIGH"
	case CRITICAL:
		return "CRITICAL"
	default:
		return "UNKNOWN"
	}
}

type TechnicalDebt struct {
	Title            string
	Description      string
	Severity         DebtSeverity
	AffectedServices []string
	CreatedBy        string
	CreatedDate      time.Time
	Resolved         bool
	ResolvedDate     *time.Time
}

func NewTechnicalDebt(
	title string,
	description string,
	severity DebtSeverity,
	affectedServices []string,
	createdBy string,
) *TechnicalDebt {
	return &TechnicalDebt{
		Title:            title,
		Description:      description,
		Severity:         severity,
		AffectedServices: affectedServices,
		CreatedBy:        createdBy,
		CreatedDate:      time.Now(),
		Resolved:         false,
	}
}

func (d *TechnicalDebt) EstimateInterest() string {
	// Interest = time wasted dealing with debt
	interestRates := map[DebtSeverity]string{
		LOW:      "1 hour/month",
		MEDIUM:   "1 day/month",
		HIGH:     "1 week/month",
		CRITICAL: "Blocks work",
	}
	return interestRates[d.Severity]
}

func (d *TechnicalDebt) AgeDays() int {
	return int(time.Since(d.CreatedDate).Hours() / 24)
}

type DebtRegister struct {
	debts []*TechnicalDebt
}

func NewDebtRegister() *DebtRegister {
	return &DebtRegister{
		debts: []*TechnicalDebt{},
	}
}

func (r *DebtRegister) AddDebt(debt *TechnicalDebt) {
	r.debts = append(r.debts, debt)
	fmt.Printf("Added debt: %s\n", debt.Title)
}

func (r *DebtRegister) ResolveDebt(title string) {
	for _, debt := range r.debts {
		if debt.Title == title {
			debt.Resolved = true
			now := time.Now()
			debt.ResolvedDate = &now
			fmt.Printf("Resolved: %s\n", title)
			return
		}
	}
	fmt.Printf("Debt not found: %s\n", title)
}

func (r *DebtRegister) GetCriticalDebts() []*TechnicalDebt {
	critical := []*TechnicalDebt{}
	for _, debt := range r.debts {
		if debt.Severity == CRITICAL && !debt.Resolved {
			critical = append(critical, debt)
		}
	}
	return critical
}

func (r *DebtRegister) GetReport() string {
	active := []*TechnicalDebt{}
	for _, debt := range r.debts {
		if !debt.Resolved {
			active = append(active, debt)
		}
	}
	
	report := "Technical Debt Report\n"
	report += strings.Repeat("=", 60) + "\n\n"
	
	// Group by severity
	bySeverity := map[DebtSeverity][]*TechnicalDebt{
		CRITICAL: {},
		HIGH:     {},
		MEDIUM:   {},
		LOW:      {},
	}
	
	for _, debt := range active {
		bySeverity[debt.Severity] = append(bySeverity[debt.Severity], debt)
	}
	
	// Report
	for _, severity := range []DebtSeverity{CRITICAL, HIGH, MEDIUM, LOW} {
		debts := bySeverity[severity]
		if len(debts) > 0 {
			report += fmt.Sprintf("\n%s (%d items):\n", severity, len(debts))
			report += strings.Repeat("-", 60) + "\n"
			for _, debt := range debts {
				report += fmt.Sprintf("• %s\n", debt.Title)
				report += fmt.Sprintf("  Services: %s\n", strings.Join(debt.AffectedServices, ", "))
				report += fmt.Sprintf("  Interest: %s\n", debt.EstimateInterest())
				report += fmt.Sprintf("  Age: %d days\n\n", debt.AgeDays())
			}
		}
	}
	
	resolved := 0
	for _, debt := range r.debts {
		if debt.Resolved {
			resolved++
		}
	}
	
	report += fmt.Sprintf("\nTotal active debt: %d items\n", len(active))
	report += fmt.Sprintf("Total resolved: %d items\n", resolved)
	
	return report
}

func main() {
	register := NewDebtRegister()
	
	// Add some debts
	register.AddDebt(NewTechnicalDebt(
		"Auth service has no circuit breaker",
		"Auth service calls user-db synchronously without circuit breaker. "+
			"When DB is slow, auth service times out causing cascading failures.",
		CRITICAL,
		[]string{"auth-service"},
		"alice@example.com",
	))
	
	register.AddDebt(NewTechnicalDebt(
		"Order service lacks monitoring",
		"Order service doesn't expose Prometheus metrics. "+
			"Can't track performance or errors.",
		HIGH,
		[]string{"order-service"},
		"bob@example.com",
	))
	
	register.AddDebt(NewTechnicalDebt(
		"Inconsistent logging format",
		"Services use different logging formats. "+
			"Makes centralized logging difficult.",
		MEDIUM,
		[]string{"all"},
		"charlie@example.com",
	))
	
	fmt.Println(register.GetReport())
}
```

## Real-World Example: ThoughtWorks Evolutionary Architecture

```
ThoughtWorks Approach:

1. Fitness Functions First
   • Define measurable qualities
   • Automate checks
   • Run in CI/CD

2. Incremental Change
   • Small steps
   • Continuous delivery
   • Fast feedback

3. Architectural Runway
   • Build ahead of features
   • Just enough architecture
   • Refactor as you go

4. Documentation as Code
   • ADRs in Git
   • Architecture diagrams in code
   • Auto-generated from system

Example Fitness Function:
```go
func TestResponseTimeUnder200ms(t *testing.T) {
	// Performance fitness function
	endpoints := getAllEndpoints()
	
	for _, endpoint := range endpoints {
		start := time.Now()
		resp, err := http.Get(endpoint)
		duration := time.Since(start)
		
		if err != nil {
			t.Fatalf("%s unreachable: %v", endpoint, err)
		}
		resp.Body.Close()
		
		if duration > 200*time.Millisecond {
			t.Errorf("%s too slow: %v", endpoint, duration)
		}
	}
}
```

5. Continuous Architectural Analysis
   • Regular reviews
   • Metrics dashboards
   • Team retrospectives
```

## Summary and Key Takeaways

### Core Concepts

```
1. Evolutionary Architect
   • Sets vision, not blueprints
   • Enables teams
   • Guides through principles
   • Evolves with feedback

2. ADRs
   • Document important decisions
   • Capture context and alternatives
   • Explain trade-offs
   • Prevent repeated discussions

3. Fitness Functions
   • Automated governance
   • Enforce architectural decisions
   • Run in CI/CD
   • Objective, measurable

4. Technical Vision
   • Strategic direction
   • Quality attributes
   • Core principles
   • Constraints

5. Balanced Autonomy
   • Strategic: Architect decides
   • Tactical: Teams decide with guidance
   • Implementation: Teams decide
```

### The Journey

```
Microservices Journey Complete:

Chapter 1-4: Foundation
• What are microservices?
• How to model them?
• How to split monolith?
• Communication styles

Chapter 5-13: Implementation
• Communication patterns
• Workflows and sagas
• Build and deployment
• Testing strategies
• Monitoring and observability
• Security
• Resiliency
• Scaling

Chapter 14-16: People
• User interfaces
• Organizational structures
• Evolutionary architect

You now have:
✓ Technical knowledge
✓ Implementation patterns
✓ Organizational insights
✓ Governance approaches
```

### The Path Forward

```
1. Start Small
   • Begin with 2-3 services
   • Learn patterns
   • Build platform
   • Grow gradually

2. Enable Teams
   • Cross-functional teams
   • Full ownership
   • Self-service tools
   • Clear principles

3. Automate Governance
   • Fitness functions
   • CI/CD checks
   • Metrics dashboards
   • Continuous feedback

4. Document Decisions
   • Write ADRs
   • Maintain vision
   • Share knowledge
   • Review regularly

5. Evolve Continuously
   • Monitor metrics
   • Gather feedback
   • Adjust course
   • Never stop learning
```

### Final Advice

```
From Traditional to Evolutionary:

Before: "I'll design the perfect system"
After: "I'll enable good decisions"

Before: "Teams must follow my blueprint"
After: "Teams choose within guardrails"

Before: "I'll approve every change"
After: "Automated checks ensure quality"

Before: "Architecture is done upfront"
After: "Architecture evolves continuously"

Before: "Documentation in wiki"
After: "ADRs in Git, diagrams in code"

The Architect's New Role:
┌────────────────────────────────┐
│ • Set vision                   │
│ • Define principles            │
│ • Build platforms              │
│ • Enable teams                 │
│ • Monitor health               │
│ • Evolve continuously          │
└────────────────────────────────┘
```

## Practical Exercise

**Scenario**: You're the architect for a new microservices platform

**Tasks**:

1. **Create Technical Vision**:
   - Define architectural style
   - List quality attributes (priority order)
   - Set core principles
   - Define constraints

2. **Write First ADR**:
   - Choose: Event-driven vs Request-driven
   - Document context, decision, consequences
   - List alternatives considered
   - Explain trade-offs

3. **Implement Fitness Functions**:
   - All APIs have authentication
   - Services have health checks
   - No circular dependencies
   - Services under 1000 lines

4. **Define Decision Levels**:
   - Strategic (you decide)
   - Tactical (teams decide with guidance)
   - Implementation (teams decide)

5. **Create Technical Debt Register**:
   - Identify 3 known debts
   - Classify by severity
   - Estimate interest cost
   - Plan remediation

---

**Congratulations!** You've completed the comprehensive microservices journey. You now have the knowledge to build, deploy, and evolve microservices successfully. The real learning begins when you apply these patterns to real systems.

Remember: **Architecture is a journey, not a destination.** Keep learning, keep evolving, and most importantly, keep enabling your teams to do their best work.

**Good luck, and happy architecting!** 🚀
