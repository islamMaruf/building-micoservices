# Chapter 7: Build - CI/CD for Microservices

## Introduction

In a monolithic application, the build process is straightforward: compile everything, run tests, and deploy one artifact. But with microservices, you might have **dozens or hundreds of services**, each with their own code, dependencies, and deployment cycles.

Consider these questions:
- Should all microservices live in one repository or many?
- How do you ensure code quality across 50 services?
- Can Service A deploy independently of Service B?
- How do you handle shared libraries?
- What happens when Service X breaks the build?

This chapter explores:
- **Repository Strategies**: Monorepo vs. polyrepo
- **Build Pipelines**: Automating compilation, testing, packaging
- **Continuous Integration**: Merge code frequently, detect issues early
- **Continuous Deployment**: Automate deployments to production
- **Artifact Management**: Versioning, storage, distribution
- **Best Practices**: Proven patterns from industry

By the end, you'll understand how to build robust, scalable CI/CD pipelines for microservices that enable **fast, safe, independent deployments**.

## Repository Strategies

### The Fundamental Question

**Where should microservice code live?**

```
Option 1: MONOREPO (One repository)
┌──────────────────────────────────────────┐
│         company-microservices            │
├──────────────────────────────────────────┤
│ /services/                               │
│   /user-service/                         │
│   /product-service/                      │
│   /order-service/                        │
│   /payment-service/                      │
│   /notification-service/                 │
│ /shared/                                 │
│   /common-lib/                           │
│   /proto-definitions/                    │
└──────────────────────────────────────────┘


Option 2: POLYREPO (Many repositories)
┌──────────────────┐  ┌──────────────────┐
│ user-service     │  │ product-service  │
└──────────────────┘  └──────────────────┘
┌──────────────────┐  ┌──────────────────┐
│ order-service    │  │ payment-service  │
└──────────────────┘  └──────────────────┘
┌──────────────────┐
│ notification-svc │
└──────────────────┘
```

Let's explore each approach.

### Monorepo: All Code in One Repository

**Definition**: All microservices code lives in a single version control repository.

**Structure Example:**

```
company-monorepo/
├── services/
│   ├── user-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── package.json
│   ├── product-service/
│   │   ├── src/
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── package.json
│   └── order-service/
│       ├── src/
│       ├── tests/
│       ├── Dockerfile
│       └── requirements.txt
├── shared/
│   ├── common-lib/
│   │   └── src/
│   └── proto-definitions/
│       └── *.proto
├── infrastructure/
│   ├── kubernetes/
│   └── terraform/
├── tools/
│   ├── build-scripts/
│   └── deployment-scripts/
└── .github/
    └── workflows/
        └── ci.yml
```

**Monorepo Pros:**

```
✓ Code Sharing: Easy to share libraries
✓ Atomic Changes: Can change multiple services in one commit
✓ Refactoring: Can refactor across services
✓ Unified Versioning: Single source of truth
✓ Consistent Tooling: Same build tools everywhere
✓ Easier Onboarding: One repo to clone
✓ Cross-Service Changes: Update API contract + all consumers in one PR
```

**Example: Google's Monorepo**

```
Google stores billions of lines of code in one repository:
• ~2 billion lines of code
• ~86 TB repository size
• ~40,000 commits per day
• Used by ~25,000 engineers

Tools:
• Custom VCS (Piper) - not Git
• Bazel build system
• Custom search/code navigation tools
```

**Monorepo Cons:**

```
✗ Repository Size: Can become huge (Git performance issues)
✗ CI/CD Complexity: Must determine what changed
✗ Access Control: Hard to restrict access to specific services
✗ Build Times: Must build only changed services
✗ Coupling Risk: Teams might create tight coupling
✗ Checkout Time: Cloning massive repo is slow
✗ Tooling: May need custom tools (Bazel, NX)
```

**Monorepo CI/CD Strategy:**

```yaml
# .github/workflows/ci.yml
name: Monorepo CI

on: [push, pull_request]

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      user-service: ${{ steps.filter.outputs.user-service }}
      product-service: ${{ steps.filter.outputs.product-service }}
      order-service: ${{ steps.filter.outputs.order-service }}
    steps:
      - uses: actions/checkout@v2
      - uses: dorny/paths-filter@v2
        id: filter
        with:
          filters: |
            user-service:
              - 'services/user-service/**'
              - 'shared/**'
            product-service:
              - 'services/product-service/**'
              - 'shared/**'
            order-service:
              - 'services/order-service/**'
              - 'shared/**'

  build-user-service:
    needs: detect-changes
    if: needs.detect-changes.outputs.user-service == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Build user-service
        run: |
          cd services/user-service
          npm install
          npm run build
          npm test
      - name: Build Docker image
        run: |
          cd services/user-service
          docker build -t user-service:${{ github.sha }} .

  build-product-service:
    needs: detect-changes
    if: needs.detect-changes.outputs.product-service == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Build product-service
        run: |
          cd services/product-service
          npm install
          npm run build
          npm test

  # Similar jobs for other services...
```

**Key Pattern**: Only build services that changed (or depend on changed code).

### Polyrepo: Each Service in Its Own Repository

**Definition**: Each microservice has its own dedicated repository.

**Structure:**

```
Organization: mycompany
├── Repo: user-service
│   ├── src/
│   ├── tests/
│   ├── Dockerfile
│   ├── .github/workflows/ci.yml
│   └── package.json
│
├── Repo: product-service
│   ├── src/
│   ├── tests/
│   ├── Dockerfile
│   ├── .github/workflows/ci.yml
│   └── requirements.txt
│
├── Repo: order-service
│   ├── src/
│   ├── tests/
│   ├── Dockerfile
│   ├── .github/workflows/ci.yml
│   └── pom.xml
│
└── Repo: shared-common-lib
    ├── src/
    ├── tests/
    └── package.json
```

**Polyrepo Pros:**

```
✓ Clear Ownership: Each team owns their repo
✓ Independent Deployment: No coupling with other services
✓ Access Control: Easy to restrict access per service
✓ Smaller Repos: Fast clone, fast builds
✓ Technology Freedom: Each service can use different languages/tools
✓ Clear Boundaries: Enforces loose coupling
✓ Standard Git: No need for special tooling
```

**Example: Netflix**

```
Netflix uses polyrepo approach:
• Hundreds of microservices
• Each service in own repo
• Teams own their repos
• Deploy independently (~4,000 deployments/day)
• Shared libraries distributed as packages
```

**Polyrepo Cons:**

```
✗ Code Sharing: Harder to share code (must publish libraries)
✗ Cross-Repo Changes: Need multiple PRs for API changes
✗ Versioning Complexity: Must manage library versions
✗ Tooling Duplication: CI/CD config repeated across repos
✗ Discoverability: Hard to find all services
✗ Refactoring: Can't refactor across services atomically
✗ Onboarding: New developers must clone many repos
```

**Polyrepo CI/CD Strategy:**

```yaml
# user-service/.github/workflows/ci.yml
name: User Service CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Set up Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run unit tests
        run: npm test
      
      - name: Run integration tests
        run: npm run test:integration
      
      - name: Build application
        run: npm run build
      
      - name: Build Docker image
        run: |
          docker build -t user-service:${{ github.sha }} .
          docker tag user-service:${{ github.sha }} user-service:latest
      
      - name: Push to registry
        if: github.ref == 'refs/heads/main'
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
          docker push user-service:${{ github.sha }}
          docker push user-service:latest
      
      - name: Deploy to staging
        if: github.ref == 'refs/heads/develop'
        run: |
          kubectl set image deployment/user-service user-service=user-service:${{ github.sha }} -n staging
      
      - name: Deploy to production
        if: github.ref == 'refs/heads/main'
        run: |
          kubectl set image deployment/user-service user-service=user-service:${{ github.sha }} -n production
```

**Key Pattern**: Each service has its own complete CI/CD pipeline.

### Hybrid Approach

Many organizations use a **hybrid** strategy:

```
Domain-based repositories:
┌────────────────────────────┐
│ customer-domain-services   │
├────────────────────────────┤
│ /user-service/             │
│ /profile-service/          │
│ /auth-service/             │
└────────────────────────────┘

┌────────────────────────────┐
│ product-domain-services    │
├────────────────────────────┤
│ /catalog-service/          │
│ /inventory-service/        │
│ /pricing-service/          │
└────────────────────────────┘

┌────────────────────────────┐
│ order-domain-services      │
├────────────────────────────┤
│ /order-service/            │
│ /payment-service/          │
│ /fulfillment-service/      │
└────────────────────────────┘

Benefits:
✓ Related services grouped together
✓ Smaller than full monorepo
✓ Independent domain deployments
✓ Easier code sharing within domain
```

### Decision Framework

**Choose Monorepo when:**
- Small-to-medium number of services (< 50)
- Strong DevOps culture
- Need frequent cross-service refactoring
- Want to enforce consistent tooling
- Have good build caching (Bazel, NX)
- Team willing to invest in tooling

**Choose Polyrepo when:**
- Large number of services (> 50)
- Multiple autonomous teams
- Different technology stacks per service
- Want clear service ownership
- Standard Git workflows sufficient
- Independent deployment cadences

**Real-World Examples:**

```
Monorepo:
• Google: Entire company in one repo
• Facebook: Most code in one repo
• Twitter: Migrated to monorepo
• Uber: Uses monorepo for backend services

Polyrepo:
• Netflix: ~700 services, separate repos
• Amazon: Thousands of services, separate repos
• Spotify: Squad-owned repos
• LinkedIn: Separate repos per service
```

## Continuous Integration (CI)

**Continuous Integration** means developers merge code into a shared repository frequently (multiple times per day), with automated builds and tests on each merge.

### Core Principles

```
1. Maintain a Single Source Repository
   ✓ One source of truth (Git)
   
2. Automate the Build
   ✓ No manual steps
   ✓ One command to build
   
3. Make Builds Self-Testing
   ✓ Tests run automatically
   ✓ Build fails if tests fail
   
4. Everyone Commits Daily
   ✓ Small, incremental changes
   ✓ Reduce merge conflicts
   
5. Every Commit Builds on Integration Server
   ✓ Catch issues early
   ✓ Don't rely on "works on my machine"
   
6. Keep the Build Fast
   ✓ < 10 minutes ideal
   ✓ Fast feedback loop
   
7. Test in Clone of Production
   ✓ Same environment
   ✓ Reduce "works in test but not prod"
   
8. Make It Easy to Get Latest Deliverables
   ✓ Artifact repository
   ✓ Always know what's deployable
   
9. Everyone Can See Build Results
   ✓ Transparency
   ✓ Shared responsibility
   
10. Automate Deployment
    ✓ Deploy with confidence
    ✓ Reduce manual errors
```

### Microservices CI Pipeline

```
┌─────────────┐
│ Developer   │
│ Pushes Code │
└──────┬──────┘
       │
       ↓
┌──────────────────────────────────────────────────┐
│            CI Pipeline Triggered                 │
└──────┬───────────────────────────────────────────┘
       │
       ├─→ 1. Checkout Code
       │
       ├─→ 2. Install Dependencies
       │
       ├─→ 3. Run Linter (code style)
       │      ├─ ESLint
       │      ├─ Pylint
       │      └─ Checkstyle
       │
       ├─→ 4. Run Unit Tests
       │      └─ Fast, isolated tests
       │
       ├─→ 5. Run Integration Tests
       │      └─ Test with real dependencies
       │
       ├─→ 6. Run Security Scans
       │      ├─ Dependency vulnerabilities (Snyk)
       │      ├─ Code vulnerabilities (SonarQube)
       │      └─ Secrets detection (GitGuardian)
       │
       ├─→ 7. Build Application
       │      └─ Compile, bundle, optimize
       │
       ├─→ 8. Build Docker Image
       │      └─ Dockerfile → Container image
       │
       ├─→ 9. Scan Docker Image
       │      └─ Trivy, Clair (vulnerability scanning)
       │
       ├─→ 10. Push to Artifact Registry
       │       ├─ Docker Registry
       │       ├─ Tag with version
       │       └─ Tag with 'latest'
       │
       └─→ 11. Trigger Deployment (CD)
              └─ Deploy to staging/production
```

### Example: Complete CI Pipeline

```yaml
# .github/workflows/microservice-ci.yml
name: Microservice CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  SERVICE_NAME: user-service
  DOCKER_REGISTRY: docker.io/mycompany

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    
    steps:
      # 1. Checkout code
      - name: Checkout code
        uses: actions/checkout@v3
      
      # 2. Set up language runtime
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      # 3. Install dependencies
      - name: Install dependencies
        run: npm ci
      
      # 4. Run linter
      - name: Run linter
        run: npm run lint
      
      # 5. Run unit tests
      - name: Run unit tests
        run: npm run test:unit
      
      # 6. Run integration tests
      - name: Run integration tests
        run: |
          docker-compose -f docker-compose.test.yml up -d
          npm run test:integration
          docker-compose -f docker-compose.test.yml down
      
      # 7. Code coverage
      - name: Generate coverage report
        run: npm run test:coverage
      
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json
      
      # 8. Security scan - dependencies
      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
      
      # 9. Build application
      - name: Build application
        run: npm run build
      
      # 10. Build Docker image
      - name: Build Docker image
        run: |
          docker build \
            -t ${{ env.DOCKER_REGISTRY }}/${{ env.SERVICE_NAME }}:${{ github.sha }} \
            -t ${{ env.DOCKER_REGISTRY }}/${{ env.SERVICE_NAME }}:latest \
            .
      
      # 11. Scan Docker image
      - name: Scan Docker image with Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.DOCKER_REGISTRY }}/${{ env.SERVICE_NAME }}:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
      
      # 12. Push Docker image (only on main branch)
      - name: Login to Docker Registry
        if: github.ref == 'refs/heads/main'
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Push Docker image
        if: github.ref == 'refs/heads/main'
        run: |
          docker push ${{ env.DOCKER_REGISTRY }}/${{ env.SERVICE_NAME }}:${{ github.sha }}
          docker push ${{ env.DOCKER_REGISTRY }}/${{ env.SERVICE_NAME }}:latest
      
      # 13. Create deployment artifact
      - name: Create deployment manifest
        if: github.ref == 'refs/heads/main'
        run: |
          cat > deployment.json <<EOF
          {
            "service": "${{ env.SERVICE_NAME }}",
            "version": "${{ github.sha }}",
            "image": "${{ env.DOCKER_REGISTRY }}/${{ env.SERVICE_NAME }}:${{ github.sha }}",
            "commit": "${{ github.sha }}",
            "author": "${{ github.actor }}",
            "timestamp": "$(date -u +%Y-%m-%dT%H:%M:%SZ)"
          }
          EOF
      
      - name: Upload deployment artifact
        if: github.ref == 'refs/heads/main'
        uses: actions/upload-artifact@v3
        with:
          name: deployment-manifest
          path: deployment.json
```

### Multi-Stage Docker Build

Optimize Docker images with multi-stage builds:

```dockerfile
# Dockerfile (Multi-stage build)

# Stage 1: Build stage
FROM node:18-alpine AS builder

WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install ALL dependencies (including devDependencies)
RUN npm ci

# Copy source code
COPY . .

# Run build (TypeScript compilation, bundling, etc.)
RUN npm run build

# Run tests in build stage
RUN npm run test


# Stage 2: Production stage
FROM node:18-alpine AS production

# Install dumb-init (proper signal handling)
RUN apk add --no-cache dumb-init

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install ONLY production dependencies
RUN npm ci --only=production && \
    npm cache clean --force

# Copy built application from builder stage
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist

# Switch to non-root user
USER nodejs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s \
  CMD node healthcheck.js

# Use dumb-init to handle signals properly
ENTRYPOINT ["dumb-init", "--"]

# Start application
CMD ["node", "dist/main.js"]
```

**Benefits of Multi-Stage Build:**

```
✓ Smaller images (production dependencies only)
✓ Faster builds (layer caching)
✓ More secure (no build tools in production image)
✓ Tests run during build

Example sizes:
• Single-stage: 1.2 GB
• Multi-stage:  150 MB
• Savings:      87% smaller!
```

### Optimizing Build Times

**1. Dependency Caching:**

```yaml
# Cache npm dependencies
- name: Cache Node modules
  uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

**2. Docker Layer Caching:**

```yaml
# Use BuildKit for better caching
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v2

- name: Build with cache
  uses: docker/build-push-action@v4
  with:
    context: .
    push: false
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

**3. Parallel Testing:**

```yaml
# Run tests in parallel
test:
  strategy:
    matrix:
      test-suite: [unit, integration, e2e]
  steps:
    - name: Run ${{ matrix.test-suite }} tests
      run: npm run test:${{ matrix.test-suite }}
```

**4. Fail Fast:**

```yaml
# Stop on first failure
strategy:
  fail-fast: true
```

### Build Metrics to Track

```go
// Example metrics collection
package main

import (
	"fmt"
)

type BuildMetrics struct {
	BuildDuration        int     `json:"build_duration"`
	TestDuration         int     `json:"test_duration"`
	TotalDuration        int     `json:"total_duration"`
	TestsPassed          int     `json:"tests_passed"`
	TestsFailed          int     `json:"tests_failed"`
	CoveragePercentage   float64 `json:"coverage_percentage"`
	VulnerabilitiesFound int     `json:"vulnerabilities_found"`
	BuildStatus          string  `json:"build_status"`
}

func NewBuildMetrics() *BuildMetrics {
	return &BuildMetrics{
		BuildDuration:        0,
		TestDuration:         0,
		TotalDuration:        0,
		TestsPassed:          0,
		TestsFailed:          0,
		CoveragePercentage:   0.0,
		VulnerabilitiesFound: 0,
		BuildStatus:          "success",
	}
}

func (bm *BuildMetrics) RecordBuild() {
	// Send to monitoring system
	sendMetric("ci.build.duration", float64(bm.BuildDuration))
	sendMetric("ci.test.duration", float64(bm.TestDuration))
	
	// Calculate pass rate
	totalTests := bm.TestsPassed + bm.TestsFailed
	var passRate float64
	if totalTests > 0 {
		passRate = float64(bm.TestsPassed) / float64(totalTests)
	}
	sendMetric("ci.test.pass_rate", passRate)
	sendMetric("ci.coverage", bm.CoveragePercentage)
	
	// Alert if build is slow
	if bm.TotalDuration > 600 { // 10 minutes
		alert("Build taking too long", bm)
	}
}

func sendMetric(name string, value float64) {
	// Send to monitoring system (Prometheus, DataDog, etc.)
	fmt.Printf("Metric %s: %.2f\n", name, value)
}

func alert(message string, metrics *BuildMetrics) {
	// Send alert to monitoring system
	fmt.Printf("ALERT: %s - Duration: %d seconds\n", message, metrics.TotalDuration)
}
```

## Continuous Deployment (CD)

**Continuous Deployment** automates the release of validated changes to production.

### Deployment Pipeline

```
┌──────────────┐
│ CI Pipeline  │
│   Complete   │
└──────┬───────┘
       │
       ↓
┌──────────────────────────────────────┐
│   Deployment Pipeline                │
└──────┬───────────────────────────────┘
       │
       ├─→ 1. Deploy to Dev Environment
       │      └─ Smoke tests
       │
       ├─→ 2. Deploy to Staging Environment
       │      ├─ Integration tests
       │      ├─ Performance tests
       │      └─ Security tests
       │
       ├─→ 3. Manual Approval (optional)
       │      └─ Human verification
       │
       ├─→ 4. Deploy to Production (Canary)
       │      ├─ 5% traffic
       │      ├─ Monitor metrics
       │      └─ Rollback if issues
       │
       └─→ 5. Deploy to Production (Full)
              ├─ 100% traffic
              └─ Monitor continuously
```

### Example: GitHub Actions CD

```yaml
# .github/workflows/cd.yml
name: Continuous Deployment

on:
  workflow_run:
    workflows: ["Microservice CI Pipeline"]
    types: [completed]
    branches: [main]

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Deploy to Staging
        run: |
          kubectl set image deployment/user-service \
            user-service=mycompany/user-service:${{ github.sha }} \
            -n staging
      
      - name: Wait for rollout
        run: |
          kubectl rollout status deployment/user-service -n staging
      
      - name: Run smoke tests
        run: |
          npm run test:smoke -- --env=staging
      
      - name: Notify Slack
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Deployed to staging: user-service:${{ github.sha }}'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}

  deploy-production:
    runs-on: ubuntu-latest
    needs: deploy-staging
    environment:
      name: production
      url: https://api.mycompany.com
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Deploy canary (10% traffic)
        run: |
          # Deploy canary version
          kubectl apply -f k8s/canary-deployment.yaml
          
          # Update canary image
          kubectl set image deployment/user-service-canary \
            user-service=mycompany/user-service:${{ github.sha }} \
            -n production
      
      - name: Monitor canary metrics
        run: |
          python scripts/monitor-canary.py \
            --duration=300 \
            --error-threshold=0.01 \
            --latency-threshold=500
      
      - name: Promote to full deployment
        run: |
          # Update main deployment
          kubectl set image deployment/user-service \
            user-service=mycompany/user-service:${{ github.sha }} \
            -n production
          
          # Remove canary
          kubectl delete deployment user-service-canary -n production
      
      - name: Verify deployment
        run: |
          kubectl rollout status deployment/user-service -n production
          
          # Health check
          curl -f https://api.mycompany.com/health || exit 1
      
      - name: Notify team
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: '🚀 Deployed to production: user-service:${{ github.sha }}'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Deployment Strategies (Preview for Chapter 8)

```
1. Rolling Deployment
   v1 → v2 one instance at a time
   
2. Blue-Green Deployment
   Switch traffic from v1 (blue) to v2 (green)
   
3. Canary Deployment
   Send small % traffic to new version
   Gradually increase if metrics good
   
4. Feature Flags
   Deploy code but enable feature gradually

(Detailed in Chapter 8: Deployment)
```

## Artifact Management

### Versioning Strategy

**Semantic Versioning (SemVer):**

```
Format: MAJOR.MINOR.PATCH

Example: 2.4.7

MAJOR version (2):
• Incompatible API changes
• Breaking changes

MINOR version (4):
• Add functionality (backward-compatible)
• New features

PATCH version (7):
• Bug fixes (backward-compatible)
• No new features


Real Examples:
1.0.0  → Initial release
1.0.1  → Bug fix (patch)
1.1.0  → New feature (minor)
2.0.0  → Breaking change (major)
```

**For Microservices, Consider:**

```
CalVer (Calendar Versioning):
Format: YYYY.MM.DD or YYYY.MM.MICRO

Example: 2024.03.15

Benefits:
✓ Know when it was released
✓ Good for frequently deployed services

Example: Ubuntu 24.04 (April 2024)


Git SHA Versioning:
Format: <branch>-<git-sha>

Example: main-a3f8c92

Benefits:
✓ Traceable to exact commit
✓ Unique per build
✓ No version conflicts

Docker tag: user-service:main-a3f8c92
```

### Docker Image Tagging Strategy

```bash
# Tag with multiple identifiers

# 1. Git SHA (unique, traceable)
docker tag user-service:latest user-service:a3f8c92

# 2. Semantic version
docker tag user-service:latest user-service:1.4.2

# 3. Branch name
docker tag user-service:latest user-service:main

# 4. Latest (mutable, for convenience)
docker tag user-service:latest user-service:latest

# 5. Environment (if needed)
docker tag user-service:latest user-service:staging


# Push all tags
docker push user-service:a3f8c92
docker push user-service:1.4.2
docker push user-service:main
docker push user-service:latest
docker push user-service:staging
```

**Best Practice:**

```
Production deployments should use:
✓ Immutable tags (git SHA or semantic version)
✗ NOT 'latest' (changes over time)

Bad:
  kubectl set image deployment/user-service \
    user-service=user-service:latest

Good:
  kubectl set image deployment/user-service \
    user-service=user-service:a3f8c92
```

### Artifact Registry

**Store built artifacts in registries:**

```
Docker Images:
• Docker Hub
• Amazon ECR
• Google Container Registry (GCR)
• Azure Container Registry (ACR)
• Harbor (self-hosted)
• GitLab Container Registry

Package Managers:
• npm (JavaScript)
• PyPI (Python)
• Maven Central (Java)
• NuGet (.NET)

General Artifact Repositories:
• JFrog Artifactory
• Sonatype Nexus
```

**Example: Pushing to ECR**

```bash
# Authenticate to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag image
docker tag user-service:latest \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/user-service:a3f8c92

# Push
docker push \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/user-service:a3f8c92
```

## Shared Libraries

**Challenge**: How do microservices share common code?

### Option 1: Shared Library (Package)

```
Publish shared code as a library:

┌─────────────────┐
│ common-lib      │
│ (npm package)   │
└────────┬────────┘
         │ Published to npm
         │
    ┌────┴────┬──────────┐
    │         │          │
    ↓         ↓          ↓
┌────────┐ ┌────────┐ ┌────────┐
│User Svc│ │Prod Svc│ │Ord Svc │
│v1.2.0  │ │v1.2.0  │ │v1.1.0  │
└────────┘ └────────┘ └────────┘

Each service declares dependency:
package.json:
  "dependencies": {
    "@mycompany/common-lib": "^1.2.0"
  }
```

**Shared Library Workflow:**

```
1. Develop shared-lib:
   └─ Add logging utility

2. Version and publish:
   └─ npm version minor  # 1.1.0 → 1.2.0
   └─ npm publish

3. Update services:
   └─ npm install @mycompany/common-lib@1.2.0
   └─ Test with new version
   └─ Deploy

Benefits:
✓ Clear versioning
✓ Services can update independently
✓ Stable, tested releases

Drawbacks:
✗ Publish/update overhead
✗ Version management complexity
✗ Delayed propagation of changes
```

### Option 2: Shared Code in Monorepo

```
In monorepo, share directly:

company-monorepo/
├── services/
│   ├── user-service/
│   │   └── src/
│   │       └── index.js (imports from /shared)
│   └── product-service/
│       └── src/
│           └── index.js (imports from /shared)
└── shared/
    └── common-lib/
        ├── logger.js
        ├── validation.js
        └── errors.js

// user-service/src/index.js
const { createLogger } = require('../../shared/common-lib/logger');

Benefits:
✓ Instant updates (no publish needed)
✓ Refactor across services atomically
✓ Simpler workflow

Drawbacks:
✗ Tight coupling risk
✗ Services must update together
✗ Harder to version independently
```

### Best Practices for Shared Code

```
1. Share Sparingly
   • Only share truly common code
   • Prefer duplication over wrong abstraction
   • "A little copying is better than a little dependency"

2. Avoid Business Logic in Shared Libraries
   • Share infrastructure code (logging, auth)
   • Don't share domain logic
   • Services should own their business logic

3. Version Carefully
   • Use semantic versioning
   • Test breaking changes thoroughly
   • Provide migration guides

4. Deprecate Gradually
   • Mark deprecated features clearly
   • Give time for migration
   • Monitor usage before removal

Good to share:
✓ Logging utilities
✓ Authentication helpers
✓ API client SDKs
✓ Validation schemas
✓ Error handling

Avoid sharing:
✗ Business logic
✗ Domain models
✗ Database access (each service owns its data)
```

## Best Practices

### 1. Build Once, Deploy Many

```
Build artifact once, promote through environments:

┌──────┐    ┌────────┐    ┌───────────┐    ┌────────────┐
│ Build│ ─→ │  Dev   │ ─→ │  Staging  │ ─→ │ Production │
└──────┘    └────────┘    └───────────┘    └────────────┘
    │            ↑              ↑                 ↑
    │            │              │                 │
    └────────────┴──────────────┴─────────────────┘
         Same artifact (Docker image)
         Only configuration changes
```

**Don't rebuild for each environment!**

```yaml
# Bad: Different builds
- build-for-dev
- build-for-staging
- build-for-production

# Good: One build, different configs
- build-once
- deploy-to-dev (with dev config)
- deploy-to-staging (with staging config)
- deploy-to-production (with prod config)
```

### 2. Use Environment Variables for Configuration

```dockerfile
# Dockerfile
FROM node:18-alpine
COPY . /app
WORKDIR /app

# Don't hardcode config!
# ENV DATABASE_URL=postgres://localhost/db  ❌

CMD ["node", "server.js"]
```

```yaml
# Kubernetes deployment (inject config)
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
      - name: user-service
        image: user-service:a3f8c92
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        - name: LOG_LEVEL
          value: "info"
        - name: ENVIRONMENT
          value: "production"
```

### 3. Trunk-Based Development

```
Main/Trunk branch is always deployable:

┌────────────────────────────────────────┐
│              main branch               │
│  (Always green, always deployable)     │
└────────────────────────────────────────┘
     ↑         ↑          ↑          ↑
     │         │          │          │
  Feature   Feature   Feature   Feature
  branch    branch    branch    branch
  (short-   (short-   (short-   (short-
   lived)    lived)    lived)    lived)

Guidelines:
• Feature branches live < 1 day
• Merge to main frequently
• Use feature flags for incomplete features
• Main always passes all tests
```

### 4. Automated Rollback

```yaml
# Rollback on failure
- name: Deploy to production
  run: kubectl apply -f k8s/deployment.yaml

- name: Wait for healthy rollout
  run: |
    kubectl rollout status deployment/user-service || \
    kubectl rollout undo deployment/user-service
```

### 5. Build Notifications

```go
// Send notifications on build events
package main

import "fmt"

func notifyBuildStatus(serviceName, status, commit, author string) {
	message := fmt.Sprintf(`
Build %s for %s
Commit: %s
Author: %s
`, status, serviceName, commit, author)
	
	switch status {
	case "failed":
		sendSlackAlert(message, "#build-failures")
		sendEmail(author, fmt.Sprintf("Build failed: %s", serviceName), message)
	case "success":
		sendSlackMessage(message, "#deployments")
	}
}

func sendSlackAlert(message, channel string) {
	// Send to Slack webhook
	fmt.Printf("Slack Alert to %s: %s\n", channel, message)
}

func sendSlackMessage(message, channel string) {
	// Send to Slack webhook
	fmt.Printf("Slack Message to %s: %s\n", channel, message)
}

func sendEmail(recipient, subject, body string) {
	// Send email notification
	fmt.Printf("Email to %s: %s\n", recipient, subject)
}
```

### 6. Keep Build History

```
Store build metadata:

builds/
├── user-service-a3f8c92.json
│   {
│     "service": "user-service",
│     "commit": "a3f8c92",
│     "timestamp": "2024-03-15T10:30:00Z",
│     "author": "alice@example.com",
│     "tests_passed": 142,
│     "coverage": 87.3,
│     "image": "user-service:a3f8c92",
│     "status": "success"
│   }
```

## Summary and Key Takeaways

### Repository Strategies

```
Monorepo:
✓ Easier refactoring
✓ Consistent tooling
✗ Scale challenges

Polyrepo:
✓ Clear ownership
✓ Independent deployment
✗ Code sharing harder

Choose based on:
• Team size
• Number of services
• Tooling investment
• Organizational structure
```

### CI/CD Principles

```
Continuous Integration:
□ Automate builds
□ Run tests on every commit
□ Keep builds fast (< 10 min)
□ Make main branch always deployable

Continuous Deployment:
□ Automate deployments
□ Deploy to staging first
□ Use canary/blue-green for production
□ Monitor after deployment
□ Enable quick rollback
```

### Build Pipeline Checklist

```
□ Checkout code
□ Install dependencies (cached)
□ Run linter
□ Run tests (unit, integration)
□ Security scanning
□ Build application
□ Build Docker image
□ Scan Docker image
□ Push to registry
□ Tag properly (git SHA + version)
□ Deploy to environments
□ Verify deployment
□ Notify team
```

### Key Practices

```
1. Build once, deploy many
2. Use immutable artifact tags
3. Automate everything
4. Keep builds fast
5. Make failures visible
6. Enable quick rollback
7. Store build metadata
```

### The Path Forward

```
Chapter 7: Build ✓
    ↓
Chapter 8: Deployment
    → Kubernetes orchestration
    → Deployment strategies
    → Infrastructure as code
```

## Practical Exercise

**Scenario**: Set up CI/CD for a simple microservice.

**Given**: A Node.js REST API service

**Tasks**:

1. **Create CI Pipeline**:
   - Install dependencies
   - Run ESLint
   - Run tests with coverage
   - Build Docker image

2. **Create Multi-Stage Dockerfile**:
   - Build stage with dev dependencies
   - Production stage with only runtime dependencies

3. **Add Deployment Step**:
   - Push Docker image to registry
   - Deploy to Kubernetes
   - Run smoke test

4. **Bonus Challenges**:
   - Add security scanning (Snyk, Trivy)
   - Implement canary deployment
   - Set up automatic rollback on high error rate

**Starter Code**:

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      # TODO: Add your steps here
      # 1. Set up Node.js
      # 2. Install dependencies
      # 3. Run linter
      # 4. Run tests
      # 5. Build Docker image
      # 6. Push to registry
      # 7. Deploy to Kubernetes
```

```dockerfile
# Dockerfile
# TODO: Create multi-stage build
# Stage 1: Builder
# Stage 2: Production
```

**Solution Hints** available in chapter resources!

---

**Congratulations!** You now understand how to build robust CI/CD pipelines for microservices. Next, we'll explore deployment strategies and infrastructure management.
