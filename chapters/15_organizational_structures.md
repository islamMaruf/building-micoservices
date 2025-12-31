# Chapter 15: Organizational Structures

## Introduction

You've designed the perfect microservices architecture. Services are well-bounded, independently deployable, and scalable. But there's a problem:

```
Your Architecture:
┌────────┐  ┌────────┐  ┌────────┐
│Service │  │Service │  │Service │
│   A    │  │   B    │  │   C    │
└────────┘  └────────┘  └────────┘
  ↓            ↓            ↓
Independent, loosely coupled

Your Organization:
┌─────────────────────────────────┐
│      Frontend Team              │
├─────────────────────────────────┤
│      Backend Team               │
├─────────────────────────────────┤
│      Database Team              │
├─────────────────────────────────┤
│      DevOps Team                │
└─────────────────────────────────┘
  ↓
Layered, tightly coupled

The Mismatch:
• Architecture: Vertical slices (by feature)
• Organization: Horizontal slices (by technology)
• Result: Coordination nightmare!
```

**Conway's Law** (1967):
> "Any organization that designs a system will produce a design whose structure is a copy of the organization's communication structure."

In other words: **Your architecture mirrors your organization**.

This chapter explores:
- **Team Topologies**: How to structure teams for microservices
- **Conway's Law**: Why organization structure matters
- **Amazon's Two-Pizza Teams**: Small, autonomous teams
- **DevOps Culture**: Breaking down silos
- **Communication Patterns**: How teams interact

By the end, you'll know how to organize teams to build microservices successfully.

## Conway's Law in Action

### The Problem

```
Traditional Organization (Layered):

┌──────────────────────────────┐
│     Frontend Team (10)       │  "We need API changes"
└──────────────┬───────────────┘          ↓
               │                   (Wait 2 weeks)
               ↓                          ↓
┌──────────────────────────────┐
│     Backend Team (15)        │  "We need DB changes"
└──────────────┬───────────────┘          ↓
               │                   (Wait 2 weeks)
               ↓                          ↓
┌──────────────────────────────┐
│     Database Team (5)        │  "We need infra changes"
└──────────────┬───────────────┘          ↓
               │                   (Wait 2 weeks)
               ↓                          ↓
┌──────────────────────────────┐
│     DevOps Team (8)          │  "Done!"
└──────────────────────────────┘          ↓
                              Total: 6-8 weeks for simple change!

The System Architecture Reflects This:
┌──────────────────────────────┐
│     Monolithic Frontend      │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│     Monolithic Backend       │
└──────────────┬───────────────┘
               ↓
┌──────────────────────────────┐
│     Shared Database          │
└──────────────────────────────┘

Layered system because teams are layered!
```

### The Solution

```
Microservices Organization (Feature Teams):

Team A (Checkout)    Team B (Catalog)    Team C (User)
    8 people             8 people           8 people
┌───────────────┐    ┌───────────────┐  ┌───────────────┐
│ Frontend Dev  │    │ Frontend Dev  │  │ Frontend Dev  │
│ Backend Dev   │    │ Backend Dev   │  │ Backend Dev   │
│ Backend Dev   │    │ Backend Dev   │  │ Backend Dev   │
│ QA Engineer   │    │ QA Engineer   │  │ QA Engineer   │
│ DevOps Eng    │    │ DevOps Eng    │  │ DevOps Eng    │
│ Product Owner │    │ Product Owner │  │ Product Owner │
└───────┬───────┘    └───────┬───────┘  └───────┬───────┘
        ↓                    ↓                  ↓
  Owns Checkout       Owns Catalog         Owns User
    Services            Services           Services
        ↓                    ↓                  ↓
┌───────────────┐    ┌───────────────┐  ┌───────────────┐
│  Checkout UI  │    │  Catalog UI   │  │   User UI     │
│  Checkout API │    │  Catalog API  │  │   User API    │
│  Checkout DB  │    │  Catalog DB   │  │   User DB     │
└───────────────┘    └───────────────┘  └───────────────┘

Each team:
• Owns entire vertical slice
• Can deploy independently
• No cross-team dependencies
• Fast iterations (days, not weeks)
```

### Real-World Example: Amazon

```
Amazon's Evolution:

2000: Traditional Organization
┌─────────────────────────────┐
│    Monolithic Team (100s)   │
└──────────────┬──────────────┘
               ↓
        ┌──────────────┐
        │  Monolith    │
        └──────────────┘

Problem:
• Slow deployments
• Coordination overhead
• Can't scale org

2002: Two-Pizza Teams
Jeff Bezos: "No team should be so large that it cannot be fed with two pizzas"

┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│Team │ │Team │ │Team │ │Team │  (6-8 people each)
│  1  │ │  2  │ │  3  │ │  4  │
└──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘
   │       │       │       │
   ↓       ↓       ↓       ↓
┌────┐  ┌────┐  ┌────┐  ┌────┐
│Svc1│  │Svc2│  │Svc3│  │Svc4│
└────┘  └────┘  └────┘  └────┘

Result:
• 1000+ two-pizza teams
• 1000+ microservices
• Independent deployment
• 150M deployments/year
```

## Team Topologies

**Team Topologies** (by Matthew Skelton and Manuel Pais) defines four fundamental team types and three interaction modes.

### The Four Team Types

```
1. Stream-Aligned Team
   ┌─────────────────────────────┐
   │  Stream-Aligned Team        │
   │  (Feature Team)             │
   │                             │
   │  • Aligned to flow of work  │
   │  • Delivers features        │
   │  • Cross-functional         │
   │  • End-to-end ownership     │
   └─────────────────────────────┘
   
   Examples:
   • Checkout Team
   • Search Team
   • Recommendations Team

2. Enabling Team
   ┌─────────────────────────────┐
   │  Enabling Team              │
   │  (Specialists)              │
   │                             │
   │  • Helps other teams        │
   │  • Builds capabilities      │
   │  • Knowledge transfer       │
   │  • Temporary assistance     │
   └─────────────────────────────┘
   
   Examples:
   • Security Guild
   • Architecture Guild
   • Data Science Team

3. Complicated-Subsystem Team
   ┌─────────────────────────────┐
   │  Complicated-Subsystem Team │
   │  (Specialists)              │
   │                             │
   │  • Deep expertise required  │
   │  • Complex domain           │
   │  • Builds subsystems        │
   │  • Used by other teams      │
   └─────────────────────────────┘
   
   Examples:
   • ML Platform Team
   • Video Encoding Team
   • Fraud Detection Team

4. Platform Team
   ┌─────────────────────────────┐
   │  Platform Team              │
   │  (Internal Product)         │
   │                             │
   │  • Provides platform        │
   │  • Self-service             │
   │  • Reduces cognitive load   │
   │  • Enables other teams      │
   └─────────────────────────────┘
   
   Examples:
   • Cloud Platform Team
   • CI/CD Team
   • Observability Team
```

### The Three Interaction Modes

```
1. Collaboration
   ┌─────────┐ ◄──────► ┌─────────┐
   │ Team A  │  Working │ Team B  │
   └─────────┘  Together└─────────┘
   
   • Close cooperation
   • High communication
   • Temporary (weeks/months)
   • For innovation or discovery

2. X-as-a-Service
   ┌─────────┐          ┌─────────┐
   │ Team A  │ ────────►│ Team B  │
   └─────────┘  Consumes└─────────┘
                Service
   
   • Clear API/interface
   • Low communication
   • Self-service
   • Long-term

3. Facilitating
   ┌─────────┐          ┌─────────┐
   │ Enabling│ - - - - ►│ Team A  │
   │  Team   │  Helps   └─────────┘
   └─────────┘
   
   • Knowledge transfer
   • Temporary assistance
   • Build capability
   • Then step away
```

### Example: E-Commerce Architecture with Team Topologies

```
┌───────────────────────────────────────────────────────┐
│              Platform Team                            │
│  ┌──────────────────────────────────────────────┐    │
│  │  Kubernetes, CI/CD, Monitoring, Logging      │    │
│  └──────────────────────────────────────────────┘    │
└──────────────────┬────────────────────────────────────┘
                   │ X-as-a-Service
                   ↓
┌──────────────────────────────────────────────────────┐
│          Stream-Aligned Teams                        │
├─────────────┬─────────────┬─────────────┬───────────┤
│             │             │             │           │
│ Checkout    │  Catalog    │   Search    │   User    │
│   Team      │   Team      │   Team      │   Team    │
│             │             │             │           │
│ ┌─────────┐ │ ┌─────────┐ │ ┌─────────┐ │┌─────────┐│
│ │Frontend │ │ │Frontend │ │ │Frontend │ ││Frontend ││
│ │Backend  │ │ │Backend  │ │ │Backend  │ ││Backend  ││
│ │Database │ │ │Database │ │ │Database │ ││Database ││
│ │DevOps   │ │ │DevOps   │ │ │DevOps   │ ││DevOps   ││
│ └─────────┘ │ └─────────┘ │ └─────────┘ │└─────────┘│
└─────┬───────┴─────┬───────┴──────┬──────┴─────┬─────┘
      │             │              │            │
      │             │  Facilitating│            │
      │             │      ↓       │            │
      │        ┌────────────────┐  │            │
      │        │ Security Guild │  │            │
      │        │(Enabling Team) │  │            │
      │        └────────────────┘  │            │
      │                            │            │
      │                            │            │
      │         X-as-a-Service     │            │
      │                ↓           │            │
      │        ┌──────────────┐    │            │
      │        │   ML Team    │◄───┘            │
      │        │ (Complicated-│                 │
      │        │  Subsystem)  │                 │
      │        └──────────────┘                 │
      └────────────────────────────────────────┘

Team Interactions:
1. All stream-aligned teams consume platform (X-as-a-Service)
2. Search team uses ML recommendations (X-as-a-Service)
3. Security guild facilitates all teams (Facilitating)
4. Teams collaborate when needed (Collaboration)
```

## Spotify's Organizational Model

Spotify pioneered a squad-based model that influenced many companies.

```
┌────────────────────────────────────────────────────┐
│                    Tribe                           │
│              (40-150 people)                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │  Squad   │  │  Squad   │  │  Squad   │        │
│  │  (6-12)  │  │  (6-12)  │  │  (6-12)  │        │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘        │
│       │             │             │               │
└───────┼─────────────┼─────────────┼───────────────┘
        │             │             │
        │             │             │
┌───────┼─────────────┼─────────────┼───────────────┐
│       │    Chapter (Guild)        │               │
│  ┌────▼─────┐  ┌──────────┐  ┌───▼──────┐        │
│  │  Dev     │  │   QA     │  │  Dev     │        │
│  │  (Jane)  │  │  (Bob)   │  │  (Alice) │        │
│  └──────────┘  └──────────┘  └──────────┘        │
│       ↑             ↑             ↑               │
│       └─────────────┴─────────────┘               │
│         Web Dev Chapter                           │
└───────────────────────────────────────────────────┘

Definitions:

Squad:
• 6-12 people (two-pizza size)
• Cross-functional (dev, design, QA, PO)
• Owns a mission (e.g., "Improve search")
• Autonomous
• Long-lived

Tribe:
• Collection of squads (same area)
• 40-150 people
• Shared dependencies
• Common mission

Chapter:
• People with similar skills across squads
• Same discipline (e.g., all frontend devs)
• Knowledge sharing
• Career development
• Meet regularly

Guild:
• Community of interest across tribes
• Voluntary
• Share knowledge (e.g., Security Guild)
• No formal structure
```

### Spotify Autonomy Model

```
┌────────────────────────────────────────────────┐
│         Squad Autonomy Principles              │
├────────────────────────────────────────────────┤
│                                                │
│ 1. Autonomous                                  │
│    • Choose tech stack                         │
│    • Decide how to work                        │
│    • Determine priorities (with PO)            │
│                                                │
│ 2. Aligned                                     │
│    • Company strategy                          │
│    • Product roadmap                           │
│    • Quality standards                         │
│                                                │
│ 3. Loosely Coupled                             │
│    • Minimal dependencies                      │
│    • Well-defined interfaces                   │
│    • Async communication                       │
│                                                │
│ 4. You Build It, You Run It                    │
│    • Full ownership                            │
│    • On-call rotation                          │
│    • Monitor production                        │
│                                                │
└────────────────────────────────────────────────┘

Balance:
        Alignment
            ↑
            │
            │
    ┌───────┼───────┐
    │       │       │
    │   OPTIMAL     │
    │     ZONE      │
    │       │       │
    └───────┼───────┘
            │
            ↓
        Autonomy
```

## The Inverse Conway Maneuver

**Inverse Conway Maneuver**: Restructure your organization to achieve the desired architecture.

```
Step 1: Design Target Architecture
┌────────┐  ┌────────┐  ┌────────┐
│Service │  │Service │  │Service │
│   A    │  │   B    │  │   C    │
└────────┘  └────────┘  └────────┘

Step 2: Create Teams Matching Architecture
┌────────┐  ┌────────┐  ┌────────┐
│ Team A │  │ Team B │  │ Team C │
└────────┘  └────────┘  └────────┘
    │           │           │
    ↓           ↓           ↓
┌────────┐  ┌────────┐  ┌────────┐
│Service │  │Service │  │Service │
│   A    │  │   B    │  │   C    │
└────────┘  └────────┘  └────────┘

Step 3: Teams Build What They Own
Result: Architecture matches organization
```

### Example: Transitioning from Monolith

```
Phase 1: Current State (Layered Teams, Monolith)

Organization:
┌─────────────┐
│   Frontend  │ (10 people)
├─────────────┤
│   Backend   │ (15 people)
├─────────────┤
│   Database  │ (5 people)
└─────────────┘

System:
┌─────────────┐
│  Monolith   │
└─────────────┘

Phase 2: Transition (Create Feature Teams)

Organization:
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Team 1  │  │ Team 2  │  │ Team 3  │
│Checkout │  │ Catalog │  │  User   │
│ 10 ppl  │  │ 10 ppl  │  │ 10 ppl  │
└─────────┘  └─────────┘  └─────────┘

System (Still Monolith):
┌───────────────────────────────┐
│         Monolith              │
│  ┌─────┐  ┌─────┐  ┌─────┐   │
│  │Mod 1│  │Mod 2│  │Mod 3│   │
│  └─────┘  └─────┘  └─────┘   │
└───────────────────────────────┘
• Teams own modules
• Start extracting services

Phase 3: Target State (Feature Teams, Microservices)

Organization:
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Team 1  │  │ Team 2  │  │ Team 3  │
│Checkout │  │ Catalog │  │  User   │
└─────────┘  └─────────┘  └─────────┘
     │            │            │
     ↓            ↓            ↓
System:
┌─────────┐  ┌─────────┐  ┌─────────┐
│Checkout │  │ Catalog │  │  User   │
│ Service │  │ Service │  │ Service │
└─────────┘  └─────────┘  └─────────┘

Perfect alignment!
```

## DevOps Culture: You Build It, You Run It

**Traditional**: Developers throw code "over the wall" to operations.

```
Traditional Model:
┌──────────────┐
│  Developers  │ "Here's the code"
└──────┬───────┘        │
       │                ↓
       │         ┌──────────────┐
       │         │  The Wall    │
       │         └──────────────┘
       │                ↓
       │         "It doesn't work!"
       │                ↓
┌──────────────┐
│  Operations  │
└──────────────┘

Problems:
• Blame game
• Slow feedback
• Knowledge silos
• Poor quality
```

**DevOps**: Developers own the entire lifecycle.

```
DevOps Model:
┌────────────────────────────────┐
│      Single Team               │
│                                │
│  • Developers                  │
│  • Testers                     │
│  • Ops Engineers               │
│                                │
│  Together:                     │
│  1. Design                     │
│  2. Develop                    │
│  3. Test                       │
│  4. Deploy                     │
│  5. Monitor                    │
│  6. Support                    │
└────────────────────────────────┘

Benefits:
• Fast feedback
• Shared responsibility
• Better quality
• Continuous improvement
```

### You Build It, You Run It Implementation

```go
// Implementing "You Build It, You Run It"

package main

import (
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

// 1. Each team has on-call rotation
var TEAM_SCHEDULE = map[string]string{
	"week_1": "Alice",
	"week_2": "Bob",
	"week_3": "Charlie",
	"week_4": "Diana",
}

// 2. Team owns monitoring
// teams/checkout/monitoring.go
var (
	checkoutErrors = promauto.NewCounterVec(
		prometheus.CounterOpts{
			Name: "checkout_errors_total",
			Help: "Total checkout errors",
		},
		[]string{"error_type"},
	)

	checkoutDuration = promauto.NewHistogram(
		prometheus.HistogramOpts{
			Name:    "checkout_duration_seconds",
			Help:    "Checkout duration",
			Buckets: []float64{0.1, 0.5, 1.0, 2.0, 5.0},
		},
	)
)

// 3. Team defines SLOs
type CheckoutSLO struct {
	Availability float64 // 99.9% uptime
	LatencyP95   float64 // 95% requests < 1s
	ErrorRate    float64 // < 0.1% errors
}

var CHECKOUT_SLO = CheckoutSLO{
	Availability: 99.9,
	LatencyP95:   1.0,
	ErrorRate:    0.1,
}

// 4. Team gets paged when SLO violated
// teams/checkout/alerts.yaml
/*
groups:
  - name: checkout
    rules:
      - alert: CheckoutHighErrorRate
        expr: |
          rate(checkout_errors_total[5m]) > 0.01
        for: 5m
        annotations:
          summary: "Checkout error rate high"
          description: "Error rate: {{ $value }}"
        labels:
          severity: page
          team: checkout
*/

// 5. Team has access to production
// teams/checkout/access.yaml
/*
team: checkout
permissions:
  - read_logs
  - read_metrics
  - deploy_production
  - rollback
  - scale_services
*/
```

### Runbooks: Team Knowledge

```markdown
# Checkout Service Runbook

## Team Contacts
- Primary: Alice (alice@example.com)
- Secondary: Bob (bob@example.com)
- Slack: #team-checkout
- PagerDuty: checkout-team

## Service Overview
- Purpose: Handle checkout process
- Dependencies: Payment Service, Inventory Service
- SLO: 99.9% availability, p95 < 1s

## Common Issues

### Issue: High Latency
**Symptoms**: p95 latency > 2s

**Diagnosis**:
```bash
# Check error rate
curl http://grafana/d/checkout/checkout-dashboard

# Check database
kubectl logs -n checkout checkout-db-0 --tail=100

# Check cache hit rate
redis-cli info stats | grep keyspace_hits
```

**Resolution**:
1. Check database connection pool
2. Verify cache is working
3. Check for N+1 queries
4. Scale horizontally if needed:
   ```bash
   kubectl scale deployment/checkout --replicas=10
   ```

### Issue: Payment Service Down
**Symptoms**: Checkout errors, payment timeouts

**Diagnosis**:
```bash
# Check payment service health
curl http://payment-service/health
```

**Resolution**:
1. Enable graceful degradation (save order, process payment later)
2. Contact payment team (#team-payment)
3. Check circuit breaker status
```

## Cognitive Load Management

**Cognitive Load**: The mental effort required to work on a system.

```
┌─────────────────────────────────────────────┐
│         Types of Cognitive Load             │
├─────────────────────────────────────────────┤
│                                             │
│ 1. Intrinsic Load                           │
│    • Inherent complexity of domain          │
│    • Can't be reduced much                  │
│    Example: Fraud detection algorithms      │
│                                             │
│ 2. Extraneous Load                          │
│    • Unnecessary complexity                 │
│    • Can and SHOULD be reduced!             │
│    Example: Poor tooling, unclear docs      │
│                                             │
│ 3. Germane Load                             │
│    • Learning and growth                    │
│    • Beneficial load                        │
│    Example: Learning new patterns           │
│                                             │
└─────────────────────────────────────────────┘

Goal: Minimize extraneous load so teams can focus on intrinsic load
```

### Reducing Cognitive Load

```
Platform Team Provides:

1. Self-Service Platform
   ┌────────────────────────────┐
   │   Developer Portal         │
   │                            │
   │  • Deploy with one click   │
   │  • Auto-provisioned DB     │
   │  • Built-in monitoring     │
   │  • Standard CI/CD          │
   └────────────────────────────┘
   
   Instead of:
   • Learning Kubernetes
   • Setting up monitoring
   • Configuring CI/CD
   • Managing infrastructure

2. Standardized Templates
   ```bash
   # Create new service
   $ create-service my-service
   
   ✓ Created repository
   ✓ Set up CI/CD pipeline
   ✓ Configured monitoring
   ✓ Created database
   ✓ Set up logging
   
   Ready to code!
   ```

3. Thin API Layer
   # Complex Kubernetes API
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   kubectl apply -f ingress.yaml
   kubectl apply -f hpa.yaml
   kubectl apply -f pdb.yaml
   
   vs
   
   # Simple platform API
   platform deploy my-service --replicas=3

4. Documentation
   • Clear architecture docs
   • Decision records (ADRs)
   • How-to guides
   • Troubleshooting runbooks
```

## Communication Patterns

### Team Communication Bandwidth

```
Communication Costs:

Same Room:
┌────┐  ┌────┐
│ A  │  │ B  │  High bandwidth
└────┘  └────┘  Instant feedback
  ↕                 ↕
Verbal            Verbal

Same Building:
┌────┐          ┌────┐
│ A  │ ─ ─ ─ ─ │ B  │  Medium bandwidth
└────┘  Slack   └────┘  Some delay
             ↕
         Async

Different Timezones:
┌────┐                    ┌────┐
│ A  │ ─ ─ ─ ─ ─ ─ ─ ─ ─│ B  │  Low bandwidth
└────┘    Email/Docs     └────┘  Long delays
    (California)     (India)
        ↕                   ↕
   9am PST            9:30pm IST

Design for Communication:
• High-bandwidth needed → Same team
• Low-bandwidth OK → X-as-a-Service interface
```

### API-First Communication

```
Instead of:
┌─────────┐          ┌─────────┐
│ Team A  │ ───────→ │ Team B  │
└─────────┘  "Can you └─────────┘
             add field X?"
                 ↓
         (Meetings, emails,
          back-and-forth)

Use:
┌─────────┐          ┌─────────┐
│ Team A  │          │ Team B  │
└────┬────┘          └────┬────┘
     │                    │
     │   Consumes API     │
     └──────────┬─────────┘
                ↓
         ┌────────────┐
         │  Well-     │
         │  Documented│
         │  Versioned │
         │  API       │
         └────────────┘

Benefits:
• Self-service
• No meetings needed
• Clear contract
• Version negotiation
```

## Real-World Case Study: Netflix

```
Netflix Organizational Evolution:

2008: Monolith Era
┌─────────────────────────────┐
│    Single Engineering Team  │
│         (150 people)        │
└──────────────┬──────────────┘
               ↓
        ┌──────────────┐
        │  Monolithic  │
        │     DVD      │
        │   Rental     │
        └──────────────┘

Problem:
• Slow releases (quarterly)
• Scaling issues
• Single point of failure

2012: Microservices Era
┌───────────────────────────────────────┐
│        Multiple Teams                 │
├────────┬────────┬────────┬───────────┤
│Playback│Recommend│Billing│ Discovery │
│ Team   │  Team  │ Team  │   Team    │
└───┬────┴───┬────┴───┬───┴─────┬─────┘
    │        │        │         │
    ↓        ↓        ↓         ↓
┌────────┬────────┬────────┬─────────┐
│Playback│Recomm- │Billing │Discovery│
│Service │endation│Service │ Service │
└────────┴────────┴────────┴─────────┘

Result:
• 100+ teams
• 700+ services
• 4000+ daily deployments
• Teams own services end-to-end

Team Structure:
┌─────────────────────────────┐
│    Playback Team (8-10)     │
├─────────────────────────────┤
│ • Backend Engineers (4)     │
│ • Frontend Engineers (2)    │
│ • SRE (1)                   │
│ • Product Manager (1)       │
│ • Designer (1)              │
└─────────────────────────────┘

Responsibilities:
• Design features
• Write code
• Test
• Deploy
• Monitor
• On-call support
• Incident response

Freedom and Responsibility:
• Choose tech stack
• Decide architecture
• Set standards
• But: Responsible for uptime!
```

## Metrics for Team Health

```go
// Measure team effectiveness
package main

import (
	"fmt"
	"time"
)

// TeamMetrics tracks team health metrics
type TeamMetrics struct {
	TeamName string
}

// NewTeamMetrics creates a new TeamMetrics instance
func NewTeamMetrics(teamName string) *TeamMetrics {
	return &TeamMetrics{TeamName: teamName}
}

// DeploymentFrequency calculates how often the team deploys
// Elite: Multiple times per day
// High: Once per day to once per week
// Medium: Once per week to once per month
// Low: Less than once per month
func (tm *TeamMetrics) DeploymentFrequency() float64 {
	deployments := countDeploymentsLast30Days(tm.TeamName)
	return float64(deployments) / 30.0
}

// LeadTimeForChanges calculates time from commit to production
// Elite: < 1 hour
// High: 1 day - 1 week
// Medium: 1 week - 1 month
// Low: > 1 month
func (tm *TeamMetrics) LeadTimeForChanges() float64 {
	commits := getCommitsLast30Days(tm.TeamName)
	var totalLeadTime float64

	for _, commit := range commits {
		leadTime := commit.DeployTime.Sub(commit.CommitTime).Hours()
		totalLeadTime += leadTime
	}

	if len(commits) == 0 {
		return 0
	}
	return totalLeadTime / float64(len(commits))
}

// TimeToRestoreService calculates time to recover from failure
// Elite: < 1 hour
// High: < 1 day
// Medium: 1 day - 1 week
// Low: > 1 week
func (tm *TeamMetrics) TimeToRestoreService() float64 {
	incidents := getIncidentsLast30Days(tm.TeamName)
	var totalRestoreTime float64

	for _, incident := range incidents {
		restoreTime := incident.ResolvedTime.Sub(incident.DetectedTime).Hours()
		totalRestoreTime += restoreTime
	}

	if len(incidents) == 0 {
		return 0
	}
	return totalRestoreTime / float64(len(incidents))
}

// ChangeFailureRate calculates % of deployments causing failure
// Elite: 0-15%
// High: 16-30%
// Medium: 31-45%
// Low: > 45%
func (tm *TeamMetrics) ChangeFailureRate() float64 {
	deployments := countDeploymentsLast30Days(tm.TeamName)
	failed := countFailedDeploymentsLast30Days(tm.TeamName)

	if deployments == 0 {
		return 0
	}
	return (float64(failed) / float64(deployments)) * 100
}

// TeamSatisfaction calculates team satisfaction from survey
// Survey: 1-5 scale
// Questions:
// • Can you deploy independently?
// • Do you have the tools you need?
// • Is cognitive load manageable?
// • Are you proud of your work?
func (tm *TeamMetrics) TeamSatisfaction() float64 {
	surveyResults := getLatestSurvey(tm.TeamName)
	var total float64

	for _, score := range surveyResults {
		total += score
	}

	if len(surveyResults) == 0 {
		return 0
	}
	return total / float64(len(surveyResults))
}

// Report contains team health metrics
type Report struct {
	Team                 string  `json:"team"`
	DeploymentFrequency  float64 `json:"deployment_frequency"`
	LeadTimeHours        float64 `json:"lead_time_hours"`
	MTTRHours            float64 `json:"mttr_hours"`
	ChangeFailureRate    float64 `json:"change_failure_rate"`
	Satisfaction         float64 `json:"satisfaction"`
}

// GetReport generates team health report
func (tm *TeamMetrics) GetReport() *Report {
	return &Report{
		Team:                tm.TeamName,
		DeploymentFrequency: tm.DeploymentFrequency(),
		LeadTimeHours:       tm.LeadTimeForChanges(),
		MTTRHours:           tm.TimeToRestoreService(),
		ChangeFailureRate:   tm.ChangeFailureRate(),
		Satisfaction:        tm.TeamSatisfaction(),
	}
}

// Usage
func main() {
	team := NewTeamMetrics("checkout-team")
	report := team.GetReport()

	assessment := "Room for improvement"
	if report.DeploymentFrequency > 1 {
		assessment = "Elite"
	}

	fmt.Printf(`
Team: %s
─────────────────────────────────
Deployment Frequency: %.1f/day
Lead Time: %.1f hours
MTTR: %.1f hours
Change Failure Rate: %.1f%%
Team Satisfaction: %.1f/5

Assessment: %s
`,
		report.Team,
		report.DeploymentFrequency,
		report.LeadTimeHours,
		report.MTTRHours,
		report.ChangeFailureRate,
		report.Satisfaction,
		assessment,
	)
}

// Helper types and functions (implementation details)
type Commit struct {
	CommitTime time.Time
	DeployTime time.Time
}

type Incident struct {
	DetectedTime time.Time
	ResolvedTime time.Time
}

func countDeploymentsLast30Days(teamName string) int {
	// Implementation
	return 0
}

func getCommitsLast30Days(teamName string) []Commit {
	// Implementation
	return []Commit{}
}

func getIncidentsLast30Days(teamName string) []Incident {
	// Implementation
	return []Incident{}
}

func countFailedDeploymentsLast30Days(teamName string) int {
	// Implementation
	return 0
}

func getLatestSurvey(teamName string) map[string]float64 {
	// Implementation
	return map[string]float64{}
}
```

## Summary and Key Takeaways

### Core Principles

```
1. Conway's Law
   "Your architecture mirrors your organization"
   → Design org to match desired architecture

2. Team Topologies
   • Stream-aligned teams (feature teams)
   • Enabling teams (help others)
   • Complicated-subsystem teams (specialists)
   • Platform teams (internal products)

3. Two-Pizza Teams
   • Small (6-8 people)
   • Cross-functional
   • Autonomous
   • Long-lived

4. You Build It, You Run It
   • Full ownership
   • On-call rotation
   • Fast feedback
   • Quality mindset

5. Reduce Cognitive Load
   • Self-service platforms
   • Clear documentation
   • Standard templates
   • Thin abstractions
```

### The Ideal Microservices Organization

```
┌──────────────────────────────────────────────┐
│             Platform Team                    │
│  Provides: CI/CD, Kubernetes, Monitoring     │
└────────────────┬─────────────────────────────┘
                 │ X-as-a-Service
                 ↓
┌────────────────────────────────────────────────┐
│         Stream-Aligned Teams                   │
│  ┌────────┐  ┌────────┐  ┌────────┐           │
│  │Team A  │  │Team B  │  │Team C  │           │
│  │(8 ppl) │  │(8 ppl) │  │(8 ppl) │           │
│  └───┬────┘  └───┬────┘  └───┬────┘           │
│      │           │           │                │
│      ↓           ↓           ↓                │
│  ┌────────┐  ┌────────┐  ┌────────┐           │
│  │Service │  │Service │  │Service │           │
│  │   A    │  │   B    │  │   C    │           │
│  └────────┘  └────────┘  └────────┘           │
└────────────────────────────────────────────────┘
        ↑           ↑           ↑
        │           │           │
   ┌────┴───────────┴───────────┴────┐
   │     Enabling Teams                │
   │  (Security, Architecture)         │
   └───────────────────────────────────┘
```

### Anti-Patterns to Avoid

```
❌ Matrix Organization
   Report to functional manager + project manager
   → Conflicting priorities

❌ Shared Services Team
   All teams depend on one team
   → Bottleneck

❌ Component Teams
   Each team owns one layer (UI/API/DB)
   → Coordination nightmare

❌ Too Many Dependencies
   Team can't deploy without 5 other teams
   → Slow delivery

❌ Large Teams
   20+ people
   → Communication overhead
```

### The Path Forward

```
Chapter 15: Organizational Structures ✓
    ↓
Chapter 16: The Evolutionary Architect
    → ADRs (Architecture Decision Records)
    → Fitness functions
    → Technical vision
    → Enabling team autonomy
```

## Practical Exercise

**Scenario**: Restructure a company from monolith to microservices

**Given**:
- 100 engineers organized in functional teams:
  - Frontend: 30 people
  - Backend: 50 people
  - QA: 15 people
  - DevOps: 5 people

**Tasks**:

1. **Apply Inverse Conway Maneuver**:
   - Design target microservices architecture (8 services)
   - Create 8 feature teams
   - Assign people from functional teams to feature teams

2. **Define Team Responsibilities**:
   - What does each team own?
   - What are the boundaries?
   - How do teams interact?

3. **Create Platform Team**:
   - Who should be on it?
   - What services to provide?
   - How to make it self-service?

4. **Plan the Transition**:
   - Phase 1: Create teams (but keep monolith)
   - Phase 2: Teams extract their services
   - Phase 3: Full autonomy

5. **Define Metrics**:
   - How to measure team health?
   - How to track progress?
   - What's success?

---

**Congratulations!** You now understand how to organize teams for microservices success. The architecture is only half the battle—the organization structure is equally important. Next, we'll explore the role of the evolutionary architect in guiding this journey.
