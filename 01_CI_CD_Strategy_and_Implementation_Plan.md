# CI/CD Strategy and Implementation Plan for RepsMate SAA Platform

**Document Version:** 1.0
**Date:** February 14, 2026
**Author:** Platform Team
**Status:** Approved for Implementation

---

## Executive Summary

This document outlines the comprehensive CI/CD modernization strategy for the RepsMate SAA platform's 40+ microservices. The proposed solution addresses current challenges with branch management, versioning inconsistency, and manual deployment processes by implementing industry-standard practices validated by DORA research and 2026 DevOps best practices.

### Key Objectives

1. **Standardize CI/CD across all 40+ services** using GitHub Actions
2. **Implement trunk-based development** with feature flags
3. **Automate build, test, security scan, and deployment** pipelines
4. **Establish semantic versioning** driven by Git tags
5. **Reduce deployment time** from hours to minutes
6. **Enable multiple deployments per day** (elite performer metric)

### Expected Outcomes

| Metric | Current State | Target State | Timeline |
|--------|---------------|--------------|----------|
| **Deployment Frequency** | Manual, weekly | Multiple/day | 3 months |
| **Lead Time for Changes** | Days to weeks | Hours | 3 months |
| **Change Failure Rate** | Unknown (~15-20%) | <5% | 6 months |
| **Mean Time to Recovery** | Hours | <30 minutes | 6 months |
| **Branch Count per Service** | 5-10 | 1-2 | 1 month |
| **Services with CI/CD** | 0/40 | 40/40 | 6 months |

---

## Table of Contents

1. [Current State Analysis](#current-state-analysis)
2. [Proposed Solution](#proposed-solution)
3. [Technical Architecture](#technical-architecture)
4. [Implementation Roadmap](#implementation-roadmap)
5. [Per-Service Rollout Plan](#per-service-rollout-plan)
6. [Team Responsibilities](#team-responsibilities)
7. [Success Metrics](#success-metrics)
8. [Risks and Mitigations](#risks-and-mitigations)
9. [Next Steps](#next-steps)
10. [Appendices](#appendices)

---

## Current State Analysis

### Repository Structure

```
01_Kubernetes/
├── Services/
│   ├── saa-tenants-management/     (Java/Spring Boot, Maven)
│   ├── saa-call-importer/          (Java/Spring Boot, Maven)
│   ├── saa-asr-service/            (Python, Poetry)
│   ├── ... (37+ more services)
│   └── [TOTAL: 40+ microservices]
│
└── saa-deployment-k8s/
    ├── charts/                      (Helm charts)
    ├── environments/
    │   ├── staging/
    │   └── production/
    └── argocd/
```

### Problems Identified

#### 1. **Branch Chaos**

| Service | Active Branches | Source of Truth | Latest Version | Last Update |
|---------|-----------------|-----------------|----------------|-------------|
| saa-tenants-management | 8+ | Unclear (main outdated) | v3.0.0 on v8 branch | Feb 2026 |
| Average across services | 5-10 | Inconsistent | Varies | Varies |

**Issues:**
- ❌ `main` branch is 5 months behind
- ❌ `v8` branch contains v3.0.0 (confusing naming)
- ❌ `dev` has v2.0.0, production versions unknown
- ❌ No standardized branching strategy
- ❌ Accumulated dead branches (staging, improvements, keycloak-audit, etc.)

#### 2. **Versioning Inconsistency**

```
saa-tenants-management:
  - main:    v1.1.1 (Spring Boot 3.3.4) ← 5 months old
  - dev:     v2.0.0 (Spring Boot 4.0.0)
  - v8:      v3.0.0 (Spring Boot 4.0.0) ← Most recent
  - staging: v1.0.x (Abandoned)
```

**Issues:**
- ❌ No correlation between branch names and versions
- ❌ Platform-level versions don't exist (no v8 platform)
- ❌ Services version independently but inconsistently
- ❌ No Git tags for releases
- ❌ pom.xml versions drift from reality

#### 3. **Manual Deployment Process**

**Current flow:**
```
Developer changes code
  ↓
Manual: ./mvnw clean install
  ↓
Manual: ./build.sh (builds Docker image)
  ↓
Manual: docker push to ACR
  ↓
Manual: Update Helm chart version
  ↓
Manual: ArgoCD sync or kubectl apply
  ↓
30-120 minutes total
```

**Issues:**
- ❌ No automated testing in CI
- ❌ No security scanning
- ❌ No consistency checks
- ❌ Human error prone
- ❌ No deployment history tracking
- ❌ Cannot rollback easily

#### 4. **No CI/CD Pipelines**

| Service Type | Count | CI/CD Status |
|--------------|-------|--------------|
| Java/Spring Boot | 15 | ❌ No pipelines |
| Python/Poetry | 21 | ❌ No pipelines |
| Frontend/Nginx | 4 | ❌ No pipelines |
| **TOTAL** | **40** | **0/40 have CI/CD** |

---

## Proposed Solution

### Evidence-Backed Strategy (DORA Research + 2026 Best Practices)

Based on extensive research of:
- ✅ DORA metrics research (Google)
- ✅ 2025-2026 State of DevOps reports
- ✅ Trunk-based development guides (Atlassian, GitLab, CloudBees)
- ✅ Microservices architecture patterns (Martin Fowler)
- ✅ GitHub Actions best practices
- ✅ Docker/Kubernetes deployment standards

### Core Components

#### 1. **Trunk-Based Development**

```
┌─────────────────────────────────────────────────────────────┐
│                        main (trunk)                         │
│  Always deployable, source of truth, protected              │
└─────────────────────────────────────────────────────────────┘
     ↑ merge           ↑ merge           ↑ merge
     │ (< 2 days)      │ (< 2 days)      │ (< 1 day)
     │                 │                 │
┌────────────┐    ┌────────────┐    ┌────────────┐
│ feature/   │    │ feature/   │    │ bugfix/    │
│ TICKET-123 │    │ TICKET-456 │    │ TICKET-789 │
└────────────┘    └────────────┘    └────────────┘
```

**Principles:**
- **One long-lived branch:** `main` (always deployable)
- **Short-lived feature branches:** Max 2 days, merge frequently
- **No environment branches:** Replaced by automated deployments
- **Feature flags:** Hide incomplete features in production

#### 2. **Git Tags Drive Releases**

```
main branch timeline:
────────●─────────●─────────●─────────●─────────●────────►
        │         │         │         │         │
     commit    commit   v3.1.0    commit    v3.1.1
                          TAG                  TAG
                          │                    │
                          ├─ Build Docker      ├─ Build Docker
                          ├─ Multi-tag         ├─ Multi-tag
                          ├─ Push to ACR       ├─ Push to ACR
                          └─ Update Helm       └─ Update Helm
```

**Tag format:** `v{MAJOR}.{MINOR}.{PATCH}` (semantic versioning)

**Generated Docker tags from `v3.1.0`:**
```
drepsmate.azurecr.io/saa-tenants-management:3.1.0       ← Immutable, precise
drepsmate.azurecr.io/saa-tenants-management:3.1         ← Rolling minor
drepsmate.azurecr.io/saa-tenants-management:3           ← Rolling major
drepsmate.azurecr.io/saa-tenants-management:sha-abc123f ← Traceable to code
drepsmate.azurecr.io/saa-tenants-management:latest      ← Latest on main
```

#### 3. **Automated CI/CD Pipeline**

```mermaid
graph LR
    A[Push to feature branch] --> B[Build & Test]
    B --> C[Security Scan]
    C --> D[Create PR]
    D --> E[Code Review]
    E --> F[Merge to main]
    F --> G[Build Docker]
    G --> H[Push to ACR]
    H --> I[Update Helm staging]
    I --> J[ArgoCD deploys to staging]

    K[Tag v3.1.0] --> L[Build Docker multi-tag]
    L --> M[Push to ACR]
    M --> N[Update Helm staging]
    N --> O[Manual approval]
    O --> P[ArgoCD deploys to production]
```

**Pipeline Stages:**

| Stage | Trigger | Actions | Duration | Output |
|-------|---------|---------|----------|--------|
| **Build & Test** | PR, push to main | Maven/Poetry build, unit tests | 2-3 min | Test reports |
| **Security Scan** | PR, push to main | Trivy filesystem scan | 1 min | SARIF report |
| **Docker Build** | Push to main | Build, tag, push to ACR | 3-5 min | Docker image |
| **Helm Update** | Push to main | Update staging values | 10 sec | Git commit |
| **ArgoCD Sync** | Helm change | Deploy to staging | 2-5 min | Kubernetes pods |
| **Production Deploy** | Git tag v* | Same as above + manual approval | Variable | Production pods |

#### 4. **Independent Service Versioning**

Each service versions independently:

```
Service Versions (Example):
─────────────────────────────
saa-tenants-management:  v3.1.0
saa-call-importer:       v2.5.3
saa-orgstructure:        v1.8.2
saa-asr-service:         v4.2.1
saa-llm-gateway:         v2.0.0
```

**No platform-level versioning** (artificial coupling, slows deployment)

**Semantic Version Bumping:**

| Change Type | Version Bump | Example | When |
|-------------|--------------|---------|------|
| **Breaking Change** | MAJOR | 3.1.0 → 4.0.0 | API breaking, Spring Boot upgrade |
| **New Feature** | MINOR | 3.1.0 → 3.2.0 | New endpoint, backward compatible |
| **Bug Fix** | PATCH | 3.1.0 → 3.1.1 | Bug fix, security patch |

---

## Technical Architecture

### GitHub Actions Workflow Structure

**File:** `.github/workflows/ci-cd.yaml`

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

jobs:
  # Job 1: Build & Test
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Setup Java 17 / Python 3.11
      - Configure Azure Artifacts auth
      - Build & run tests
      - Upload test results

  # Job 2: Security Scan
  security-scan:
    needs: build-and-test
    steps:
      - Trivy filesystem scan
      - Generate SARIF report
      - Upload to GitHub Security (optional)

  # Job 3: Docker Build & Push (only on main/tags)
  docker-build-push:
    needs: security-scan
    if: github.event_name == 'push'
    steps:
      - Extract version from pom.xml/pyproject.toml
      - Build Docker image
      - Login to ACR
      - Push with multiple tags
      - Generate summary

  # Job 4: Update Helm Chart (only on main/tags)
  update-helm-chart:
    needs: docker-build-push
    if: github.ref == 'refs/heads/main'
    steps:
      - Checkout deployment repo
      - Update staging values
      - Commit & push
      - Notify ArgoCD
```

### Workflow Triggers

| Event | Branches/Tags | Jobs Run | Deploys To |
|-------|---------------|----------|------------|
| **Pull Request** | → main | Build, Test, Security | None |
| **Push to main** | main | All 4 jobs | Staging (auto) |
| **Push Git tag** | v* | All 4 jobs | Staging (auto) + Prod (manual) |
| **Push to feature** | feature/* | None (optional: basic checks) | None |

### Docker Multi-Tagging Strategy

**Using `docker/metadata-action@v5`:**

```yaml
- name: Extract metadata
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: drepsmate.azurecr.io/saa-tenants-management
    tags: |
      type=semver,pattern={{version}}
      type=semver,pattern={{major}}.{{minor}}
      type=semver,pattern={{major}}
      type=sha,prefix=sha-
      type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

**Result for tag `v3.1.2` at commit `abc123f`:**

```
drepsmate.azurecr.io/saa-tenants-management:3.1.2       (immutable)
drepsmate.azurecr.io/saa-tenants-management:3.1         (rolling)
drepsmate.azurecr.io/saa-tenants-management:3           (rolling)
drepsmate.azurecr.io/saa-tenants-management:sha-abc123f (immutable)
drepsmate.azurecr.io/saa-tenants-management:latest      (rolling)
```

### Required GitHub Secrets

**Per Repository:**

| Secret Name | Value | Purpose | Scope |
|-------------|-------|---------|-------|
| `AZURE_DEVOPS_TOKEN` | Azure DevOps PAT | Maven/Poetry private packages | All services |
| `ACR_USERNAME` | ACR username | Docker registry auth | All services |
| `ACR_PASSWORD` | ACR password | Docker registry auth | All services |
| `DEPLOYMENT_REPO_TOKEN` | GitHub PAT | Update Helm charts | All services |

**Note:** Secrets can be set at **organization level** to avoid duplication across 40+ repos.

### Helm Chart Update Automation

**File:** `saa-deployment-k8s/environments/staging/values-{service}.yaml`

```yaml
# Auto-updated by CI/CD
image:
  tag: "3.1.2"  ← Updated automatically
```

**Update mechanism:**

```bash
# In workflow
git clone https://${DEPLOYMENT_REPO_TOKEN}@github.com/repsmate/saa-deployment-k8s.git
cd saa-deployment-k8s
yq eval ".image.tag = \"${VERSION}\"" -i environments/staging/values-saa-tenants-management.yaml
git add .
git commit -m "ci: update saa-tenants-management to ${VERSION}"
git push
```

ArgoCD detects change → auto-syncs → deploys new version to staging.

---

## Implementation Roadmap

### Phase 1: Foundation (Weeks 1-2)

**Objective:** Establish clean Git structure and pilot CI/CD

#### Week 1: Git Cleanup

**Tasks:**

- [ ] **Audit all services** - Document current branch structure, versions
- [ ] **Merge v8 → dev → main** (saa-tenants-management first)
- [ ] **Tag current state** as v3.0.0
- [ ] **Delete obsolete branches** (staging, improvements, etc.)
- [ ] **Update branch protection rules** on main
- [ ] **Document new Git workflow** for team

**Deliverables:**
- ✅ Clean `main` branch as source of truth
- ✅ Git tag v3.0.0 exists
- ✅ Branch count reduced from 8+ to 1-2
- ✅ Team Git workflow guide

#### Week 2: Pilot CI/CD (saa-tenants-management)

**Tasks:**

- [ ] **Complete CI/CD workflow** (all 4 steps working)
- [ ] **Test on feature branch** → PR → merge
- [ ] **Test Git tag** → production build
- [ ] **Validate Helm auto-update**
- [ ] **Document lessons learned**
- [ ] **Create reusable workflow template**

**Deliverables:**
- ✅ Working CI/CD for saa-tenants-management
- ✅ Test deployments to staging successful
- ✅ Workflow template for other services
- ✅ Documentation updated

**Success Criteria:**
```
✓ Feature branch merged to main in < 2 hours
✓ All tests pass automatically
✓ Security scan completed (no blockers)
✓ Docker image pushed to ACR with 5 tags
✓ Helm chart updated automatically
✓ ArgoCD deployed to staging in < 5 minutes
```

---

### Phase 2: Java Services (Weeks 3-6)

**Objective:** Roll out CI/CD to all 15 Java/Spring Boot services

#### Service Grouping Strategy

**Group 1: Core Services (Week 3)**
- saa-tenants-management ✅ (pilot)
- saa-call-importer
- saa-orgstructure
- saa-audit

**Group 2: Processing Services (Week 4)**
- saa-call-scoring
- saa-email-service
- saa-email-sender
- saa-reporter

**Group 3: Integration Services (Week 5)**
- saa-storage-service
- saa-file-uploader
- saa-fs-syncer
- saa-kafka-events

**Group 4: Remaining Java Services (Week 6)**
- saa-commons
- saa-multitenancy
- saa-keycloak-mgmt (library, special handling)

#### Weekly Process (per group)

**Monday:**
- [ ] Create feature branch for each service
- [ ] Copy workflow template from pilot
- [ ] Adjust for service-specific needs (ports, dependencies)
- [ ] Add Dockerfile if missing
- [ ] Update pom.xml (add repositories if needed)

**Tuesday-Wednesday:**
- [ ] Test workflow on feature branch
- [ ] Fix any build issues
- [ ] Validate security scans pass
- [ ] Merge to main

**Thursday:**
- [ ] Clean up Git branches
- [ ] Tag current version (e.g., v2.1.0)
- [ ] Validate production build
- [ ] Test Helm update automation

**Friday:**
- [ ] Document any service-specific quirks
- [ ] Update team wiki
- [ ] Demo to team
- [ ] Retrospective

**Deliverables (per week):**
- ✅ 3-4 services with working CI/CD
- ✅ All services deployed to staging successfully
- ✅ Documentation for special cases

---

### Phase 3: Python Services (Weeks 7-11)

**Objective:** Roll out CI/CD to all 21 Python/Poetry services

#### Differences from Java Services

| Aspect | Java Services | Python Services |
|--------|---------------|-----------------|
| **Build tool** | Maven (`./mvnw`) | Poetry (`poetry install`) |
| **Test command** | `./mvnw test` | `make test` or `poetry run duty test` |
| **Dependency resolution** | Azure Artifacts (Maven) | Azure Artifacts (Poetry) + PyPI |
| **Dockerfile** | Standard JRE base | Python 3.9-3.11, GPU vs CPU variants |
| **Build time** | 2-3 min | 3-5 min (AI models) |

#### Python Workflow Template Adjustments

```yaml
- name: Set up Python
  uses: actions/setup-python@v5
  with:
    python-version: '3.11'

- name: Install Poetry
  run: curl -sSL https://install.python-poetry.org | python3 -

- name: Configure Poetry for Azure Artifacts
  run: |
    poetry config http-basic.repsmate AzureDevOps ${{ secrets.AZURE_DEVOPS_TOKEN }}

- name: Install dependencies
  run: poetry install --with cpu

- name: Run tests
  run: poetry run duty test
```

#### Service Grouping

**Group 1: ASR Services (Week 7)**
- saa-asr-service
- saa-asr-api-service
- saa-anonymization-api-service

**Group 2: AI/ML Services (Week 8)**
- saa-llm-gateway
- saa-flags-detector
- saa-ner-service (if exists)

**Group 3-5: Remaining Python Services (Weeks 9-11)**
- 15+ additional Python services
- Group by dependency complexity
- Special handling for GPU services

**Deliverables:**
- ✅ Python workflow template
- ✅ 21/21 Python services with CI/CD
- ✅ GPU vs CPU build variants documented

---

### Phase 4: Platform Services & Monitoring (Week 12)

**Objective:** Complete rollout, add observability

#### Remaining Services

- Frontend services (Nginx-based)
- Kafka
- Keycloak
- Redis
- Observability stack

#### Add Monitoring

**Implement:**

- [ ] **GitHub Actions dashboard** - Track pipeline success rates
- [ ] **Deployment metrics** - Track DORA metrics
- [ ] **Alert on failures** - Slack/Teams notifications
- [ ] **Weekly reports** - Deployment frequency, success rate

**Deliverables:**
- ✅ 40/40 services with CI/CD
- ✅ Deployment dashboard operational
- ✅ Team trained on new workflows
- ✅ Documentation complete

---

## Per-Service Rollout Plan

### Checklist for Each Service

Use this checklist for rolling out CI/CD to each of the 40 services:

#### Pre-Implementation (15 minutes)

- [ ] **Audit current state**
  - [ ] List all active branches
  - [ ] Identify latest version
  - [ ] Check if Dockerfile exists
  - [ ] Verify dependencies (Azure Artifacts, etc.)
  - [ ] Check Helm chart exists in saa-deployment-k8s

#### Git Cleanup (30 minutes)

- [ ] **Merge branches to main**
  - [ ] Merge feature branches to main
  - [ ] Resolve conflicts
  - [ ] Ensure main builds successfully locally

- [ ] **Tag current version**
  - [ ] Determine version from pom.xml/pyproject.toml
  - [ ] Create Git tag: `git tag v{X.Y.Z}`
  - [ ] Push tag: `git push --tags`

- [ ] **Delete obsolete branches**
  - [ ] List branches: `git branch -a`
  - [ ] Delete locally: `git branch -d branch-name`
  - [ ] Delete remotely: `git push origin --delete branch-name`

#### CI/CD Implementation (1-2 hours)

- [ ] **Create workflow file**
  - [ ] Copy template to `.github/workflows/ci-cd.yaml`
  - [ ] Adjust service name
  - [ ] Adjust ports (if needed)
  - [ ] Adjust build commands (Maven vs Poetry)

- [ ] **Add Dockerfile** (if missing)
  - [ ] Copy template Dockerfile
  - [ ] Adjust base image
  - [ ] Adjust exposed ports
  - [ ] Test build locally

- [ ] **Configure dependencies**
  - [ ] Add Azure Artifacts to pom.xml/pyproject.toml
  - [ ] Test dependency resolution locally

- [ ] **Add GitHub Secrets** (if not at org level)
  - [ ] AZURE_DEVOPS_TOKEN
  - [ ] ACR_USERNAME, ACR_PASSWORD
  - [ ] DEPLOYMENT_REPO_TOKEN

#### Testing (30 minutes)

- [ ] **Test on feature branch**
  - [ ] Create branch: `git checkout -b feature/TEST-ci-cd-setup`
  - [ ] Push: `git push origin feature/TEST-ci-cd-setup`
  - [ ] Verify Build & Test job passes
  - [ ] Verify Security Scan job passes
  - [ ] Docker build should be skipped (not on main)

- [ ] **Test on main**
  - [ ] Merge feature branch to main
  - [ ] Verify all 4 jobs execute
  - [ ] Verify Docker image pushed to ACR
  - [ ] Verify Helm chart updated in saa-deployment-k8s
  - [ ] Verify ArgoCD deployed to staging

- [ ] **Test Git tag release**
  - [ ] Tag: `git tag v{X.Y.Z+1}`
  - [ ] Push: `git push --tags`
  - [ ] Verify 5 Docker tags created
  - [ ] Verify production build successful

#### Documentation (15 minutes)

- [ ] **Update service README**
  - [ ] Add CI/CD status badge
  - [ ] Document workflow triggers
  - [ ] Document versioning strategy

- [ ] **Update team wiki**
  - [ ] Mark service as "CI/CD enabled"
  - [ ] Note any special considerations

#### Total Time: **3-4 hours per service**

---

## Team Responsibilities

### Platform Team

**Responsibilities:**

- ✅ Design and implement CI/CD workflows
- ✅ Create reusable templates
- ✅ Set up GitHub Secrets (organization level)
- ✅ Configure Azure Artifacts authentication
- ✅ Maintain Helm charts and ArgoCD configuration
- ✅ Train development teams
- ✅ Monitor deployment metrics
- ✅ Support teams during rollout

**Team Members:** 2-3 people

**Time Commitment:** Full-time for Phases 1-2, part-time for Phases 3-4

---

### Service Owners (Development Teams)

**Responsibilities:**

- ✅ Understand new Git workflow (trunk-based development)
- ✅ Merge feature branches frequently (< 2 days)
- ✅ Write tests for new features
- ✅ Review and approve PRs
- ✅ Create Git tags for releases
- ✅ Monitor deployment pipelines
- ✅ Fix failing builds promptly

**Training Required:**

- [ ] Git workflow training (1 hour)
- [ ] Trunk-based development principles (30 min)
- [ ] Semantic versioning (30 min)
- [ ] CI/CD pipeline overview (1 hour)
- [ ] Troubleshooting failed builds (30 min)

**Time Commitment:** 1 day for training + onboarding per service

---

### DevOps/SRE Team

**Responsibilities:**

- ✅ Manage Azure Container Registry
- ✅ Configure ArgoCD synchronization
- ✅ Monitor Kubernetes clusters
- ✅ Handle production deployments
- ✅ Incident response

**Time Commitment:** Ongoing operational support

---

## Success Metrics

### DORA Metrics (Track Monthly)

| Metric | Baseline (Current) | Target (6 months) | Measurement |
|--------|-------------------|-------------------|-------------|
| **Deployment Frequency** | Manual, weekly | Multiple/day | GitHub Actions logs |
| **Lead Time for Changes** | Days | Hours | Git commit → production time |
| **Change Failure Rate** | ~15-20% (estimated) | <5% | Failed deployments / total |
| **Mean Time to Recovery** | Hours | <30 min | Incident start → resolution |

### CI/CD Adoption Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Services with CI/CD | 40/40 (100%) | Count of workflows |
| Pipeline success rate | >95% | Passed builds / total |
| Average build time | <5 minutes | Workflow duration |
| Security scan coverage | 100% | Services scanned / total |
| Deployment automation | 100% | Auto-deploy / manual |

### Team Productivity Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| PRs merged per week | >50 | GitHub API |
| Average PR merge time | <4 hours | PR open → merge |
| Branch lifetime | <2 days | Branch creation → merge |
| Developer satisfaction | >8/10 | Quarterly survey |

### Quality Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Test coverage | >70% | JaCoCo/Coverage.py reports |
| Critical vulnerabilities | 0 | Trivy scan results |
| High vulnerabilities | <5 per service | Trivy scan results |
| Code review coverage | 100% | All PRs reviewed |

---

## Risks and Mitigations

### High-Risk Items

#### 1. **Service Dependencies Break During Migration**

**Risk:** Services depend on each other, migrating one service might break others

**Likelihood:** Medium | **Impact:** High

**Mitigation:**
- ✅ Maintain backward compatibility during migration
- ✅ Test in staging environment first
- ✅ Keep old manual process available as fallback
- ✅ Migrate core services first (tenants-management, orgstructure)
- ✅ Document service dependencies

**Rollback Plan:**
1. Revert Helm chart to previous version
2. ArgoCD sync to previous state
3. Investigate issue offline
4. Fix and re-deploy

---

#### 2. **Azure Artifacts Authentication Failures**

**Risk:** CI/CD fails to download private packages (saa-keycloak-mgmt, etc.)

**Likelihood:** Medium | **Impact:** High

**Mitigation:**
- ✅ Test PAT token permissions before rollout
- ✅ Set tokens at organization level (not per-repo)
- ✅ Document token renewal process (tokens expire)
- ✅ Create backup tokens
- ✅ Monitor for 401 errors in pipelines

**Rollback Plan:**
1. Generate new PAT with correct scopes
2. Update GitHub Secret
3. Re-run failed workflow

---

#### 3. **ACR Storage Limits Exceeded**

**Risk:** 40 services × 5 tags × frequent deployments = storage explosion

**Likelihood:** Medium | **Impact:** Medium

**Mitigation:**
- ✅ Implement image retention policy (keep last 10 versions)
- ✅ Clean up old images weekly
- ✅ Monitor ACR storage usage
- ✅ Use Azure cost alerts

**ACR Cleanup Script:**
```bash
# Keep only last 10 tags per service
az acr repository show-tags --name drepsmate --repository saa-tenants-management \
  --orderby time_desc --output tsv | tail -n +11 | \
  xargs -I {} az acr repository delete --name drepsmate --image saa-tenants-management:{} --yes
```

---

#### 4. **Team Resistance to New Workflow**

**Risk:** Developers continue using old manual process, CI/CD adoption fails

**Likelihood:** Medium | **Impact:** High

**Mitigation:**
- ✅ Involve team early in design phase
- ✅ Provide comprehensive training
- ✅ Create clear documentation
- ✅ Offer hands-on support during rollout
- ✅ Demonstrate time savings and benefits
- ✅ Make old process impossible (remove manual deploy access)

---

#### 5. **GitHub Actions Costs Exceed Budget**

**Risk:** 40 services × multiple builds/day = high runner costs

**Likelihood:** Low | **Impact:** Medium

**Mitigation:**
- ✅ Use caching aggressively (Maven, Docker layers)
- ✅ Monitor usage monthly
- ✅ Optimize build times
- ✅ Consider self-hosted runners (Azure VMs) if costs >$500/month

**Estimated Cost:**
```
40 services × 5 builds/day × 5 minutes × $0.008/minute = $80/month
+ Storage, artifacts = ~$100-150/month total
```

---

### Medium-Risk Items

| Risk | Mitigation |
|------|------------|
| **Helm chart conflicts** | Use ArgoCD auto-sync with pruning enabled |
| **Secrets exposure** | Regular secret rotation, audit logs enabled |
| **Pipeline bottlenecks** | Parallel job execution, optimize build times |
| **Rollback failures** | Test rollback procedures quarterly |

---

## Next Steps

### Immediate Actions (This Week)

**Day 1-2: Planning**

- [ ] **Review and approve this document** (Team meeting)
- [ ] **Assign roles** (Platform Team, Service Owners)
- [ ] **Set up project tracking** (Jira/GitHub Projects)
- [ ] **Schedule kickoff meeting** (All stakeholders)

**Day 3-5: Preparation**

- [ ] **Create GitHub organization secrets**
  - [ ] AZURE_DEVOPS_TOKEN (verify permissions)
  - [ ] ACR_USERNAME, ACR_PASSWORD
  - [ ] DEPLOYMENT_REPO_TOKEN

- [ ] **Set up monitoring**
  - [ ] GitHub Actions dashboard
  - [ ] Slack notifications channel
  - [ ] Weekly metrics report automation

- [ ] **Prepare training materials**
  - [ ] Git workflow guide
  - [ ] CI/CD pipeline overview
  - [ ] Troubleshooting guide
  - [ ] Video walkthrough

### Week 1: Git Cleanup (saa-tenants-management)

- [ ] Monday: Audit current branches
- [ ] Tuesday: Merge v8 → dev → main
- [ ] Wednesday: Tag v3.0.0, delete old branches
- [ ] Thursday: Update branch protection rules
- [ ] Friday: Document and review

### Week 2: Pilot CI/CD (saa-tenants-management)

- [ ] Monday: Finalize workflow (all 4 steps)
- [ ] Tuesday: Test on feature branch
- [ ] Wednesday: Test on main branch
- [ ] Thursday: Test Git tag release
- [ ] Friday: Create template, document lessons learned

### Weeks 3-12: Rollout to All Services

Follow the phased roadmap outlined in [Implementation Roadmap](#implementation-roadmap).

---

## Appendices

### Appendix A: Service Inventory

| # | Service Name | Type | Language | Build Tool | Priority |
|---|--------------|------|----------|------------|----------|
| 1 | saa-tenants-management | Core | Java | Maven | P0 (Pilot) |
| 2 | saa-call-importer | Core | Java | Maven | P1 |
| 3 | saa-orgstructure | Core | Java | Maven | P1 |
| 4 | saa-audit | Core | Java | Maven | P1 |
| 5 | saa-call-scoring | Processing | Java | Maven | P1 |
| 6 | saa-email-service | Integration | Java | Maven | P2 |
| 7 | saa-email-sender | Integration | Java | Maven | P2 |
| 8 | saa-reporter | Processing | Java | Maven | P2 |
| 9 | saa-storage-service | Core | Java | Maven | P1 |
| 10 | saa-file-uploader | Integration | Java | Maven | P2 |
| 11 | saa-fs-syncer | Integration | Java | Maven | P2 |
| 12 | saa-kafka-events | Library | Java | Maven | P2 |
| 13 | saa-commons | Library | Java | Maven | P2 |
| 14 | saa-multitenancy | Library | Java | Maven | P2 |
| 15 | saa-keycloak-mgmt | Library | Java | Maven | P2 |
| 16 | saa-asr-service | AI/ML | Python | Poetry | P1 |
| 17 | saa-asr-api-service | AI/ML | Python | Poetry | P1 |
| 18 | saa-anonymization-api-service | AI/ML | Python | Poetry | P2 |
| 19 | saa-llm-gateway | AI/ML | Python | Poetry | P1 |
| 20 | saa-flags-detector | AI/ML | Python | Poetry | P2 |
| 21-40 | (Additional services) | Various | Various | Various | P2-P3 |

**Total: 40+ services**

---

### Appendix B: Workflow Template (Java/Maven)

**File:** `.github/workflows/ci-cd.yaml`

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

env:
  SERVICE_NAME: saa-tenants-management
  ACR_REGISTRY: drepsmate.azurecr.io

jobs:
  build-and-test:
    name: Build & Test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: 'maven'

      - name: Configure Maven for Azure Artifacts
        run: |
          mkdir -p ~/.m2
          cat > ~/.m2/settings.xml << EOF
          <settings>
            <servers>
              <server>
                <id>repsmate</id>
                <username>AzureDevOps</username>
                <password>\${{ secrets.AZURE_DEVOPS_TOKEN }}</password>
              </server>
            </servers>
          </settings>
          EOF

      - name: Build and run tests
        run: ./mvnw clean verify --batch-mode

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: target/surefire-reports/
          retention-days: 7

  security-scan:
    name: Security Scan
    runs-on: ubuntu-latest
    needs: build-and-test
    permissions:
      contents: read
      security-events: write
      actions: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Trivy (table output)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'table'
          severity: 'CRITICAL,HIGH'
          ignore-unfixed: true

      - name: Run Trivy (SARIF output)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          ignore-unfixed: true

      - name: Upload to GitHub Security
        uses: github/codeql-action/upload-sarif@v4
        if: always()
        continue-on-error: true
        with:
          sarif_file: 'trivy-results.sarif'

  docker-build-push:
    name: Docker Build & Push
    runs-on: ubuntu-latest
    needs: security-scan
    if: github.event_name == 'push'
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: 'maven'

      - name: Configure Maven for Azure Artifacts
        run: |
          mkdir -p ~/.m2
          cat > ~/.m2/settings.xml << EOF
          <settings>
            <servers>
              <server>
                <id>repsmate</id>
                <username>AzureDevOps</username>
                <password>\${{ secrets.AZURE_DEVOPS_TOKEN }}</password>
              </server>
            </servers>
          </settings>
          EOF

      - name: Extract version from pom.xml
        id: version
        run: |
          VERSION=$(./mvnw help:evaluate -Dexpression=project.version -q -DforceStdout)
          echo "version=${VERSION}" >> $GITHUB_OUTPUT
          echo "Building version: ${VERSION}"

      - name: Build JAR
        run: ./mvnw package --batch-mode -DskipTests

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Azure Container Registry
        uses: docker/login-action@v3
        with:
          registry: \${{ env.ACR_REGISTRY }}
          username: \${{ secrets.ACR_USERNAME }}
          password: \${{ secrets.ACR_PASSWORD }}

      - name: Extract metadata (tags, labels)
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: \${{ env.ACR_REGISTRY }}/\${{ env.SERVICE_NAME }}
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=semver,pattern={{major}}
            type=sha,prefix=sha-
            type=raw,value=latest,enable=\${{ github.ref == 'refs/heads/main' }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: \${{ steps.meta.outputs.tags }}
          labels: \${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Summary
        run: |
          echo "### Docker Image Published :rocket:" >> $GITHUB_STEP_SUMMARY
          echo "**Tags:**" >> $GITHUB_STEP_SUMMARY
          echo "\`\`\`" >> $GITHUB_STEP_SUMMARY
          echo "\${{ steps.meta.outputs.tags }}" >> $GITHUB_STEP_SUMMARY
          echo "\`\`\`" >> $GITHUB_STEP_SUMMARY

  update-helm-chart:
    name: Update Helm Chart
    runs-on: ubuntu-latest
    needs: docker-build-push
    if: github.ref == 'refs/heads/main' || startsWith(github.ref, 'refs/tags/v')
    steps:
      - name: Extract version
        id: version
        run: |
          if [[ "${{ github.ref }}" == refs/tags/* ]]; then
            VERSION=${GITHUB_REF#refs/tags/v}
          else
            VERSION=$(git rev-parse --short HEAD)
          fi
          echo "version=${VERSION}" >> $GITHUB_OUTPUT

      - name: Checkout deployment repo
        uses: actions/checkout@v4
        with:
          repository: repsmate/saa-deployment-k8s
          token: \${{ secrets.DEPLOYMENT_REPO_TOKEN }}
          path: deployment

      - name: Update staging values
        run: |
          cd deployment
          yq eval ".image.tag = \"\${{ steps.version.outputs.version }}\"" \
            -i environments/staging/values-\${{ env.SERVICE_NAME }}.yaml

      - name: Commit and push
        run: |
          cd deployment
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add .
          git commit -m "ci: update \${{ env.SERVICE_NAME }} to \${{ steps.version.outputs.version }}"
          git push
```

---

### Appendix C: Workflow Template (Python/Poetry)

Key differences from Java template:

```yaml
- name: Set up Python
  uses: actions/setup-python@v5
  with:
    python-version: '3.11'

- name: Install Poetry
  run: |
    curl -sSL https://install.python-poetry.org | python3 -
    echo "$HOME/.local/bin" >> $GITHUB_PATH

- name: Configure Poetry for Azure Artifacts
  run: |
    poetry config http-basic.repsmate AzureDevOps ${{ secrets.AZURE_DEVOPS_TOKEN }}

- name: Install dependencies
  run: poetry install --with cpu

- name: Run tests
  run: poetry run duty test

- name: Extract version from pyproject.toml
  id: version
  run: |
    VERSION=$(poetry version -s)
    echo "version=${VERSION}" >> $GITHUB_OUTPUT
```

---

### Appendix D: Dockerfile Templates

**Java/Spring Boot:**

```dockerfile
FROM eclipse-temurin:17-jre-jammy
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 7000 6000 9000
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

**Python (CPU):**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY pyproject.toml poetry.lock ./
RUN pip install poetry && poetry install --without dev --no-root
COPY . .
CMD ["poetry", "run", "python", "-m", "service_name"]
```

**Python (GPU):**

```dockerfile
FROM nvidia/cuda:12.1.0-runtime-ubuntu22.04
RUN apt-get update && apt-get install -y python3.11 python3-pip
WORKDIR /app
COPY pyproject.toml poetry.lock ./
RUN pip install poetry && poetry install --with gpu --without dev --no-root
COPY . .
CMD ["poetry", "run", "python", "-m", "service_name"]
```

---

### Appendix E: Git Workflow Guide

**Daily Development Flow:**

```bash
# 1. Start new feature
git checkout main
git pull
git checkout -b feature/TICKET-123-add-webhooks

# 2. Make changes, commit frequently
git add .
git commit -m "feat: add webhook endpoint"
git push origin feature/TICKET-123-add-webhooks

# 3. Create Pull Request (GitHub UI)
# - CI/CD runs automatically
# - Request code review
# - Address feedback

# 4. Merge to main (GitHub UI)
# - CI/CD deploys to staging automatically

# 5. Tag for release (when ready for production)
git checkout main
git pull
./mvnw versions:set -DnewVersion=3.2.0
git commit -am "bump version to 3.2.0"
git tag v3.2.0
git push origin main --tags
# - CI/CD builds production image with multi-tags
```

**Branch Naming Convention:**

```
feature/TICKET-123-short-description   → New feature
bugfix/TICKET-456-fix-description      → Bug fix
hotfix/TICKET-789-critical-fix         → Critical production fix
chore/update-dependencies              → Maintenance work
docs/update-readme                     → Documentation only
```

---

### Appendix F: Troubleshooting Guide

**Common Issues:**

#### 1. **Build fails with "Could not resolve dependencies"**

**Cause:** Azure Artifacts authentication failed

**Solution:**
```bash
# Check GitHub Secret is set
# Verify PAT has "Packaging: Read" permission
# Verify pom.xml has <repositories> block
# Re-run workflow
```

#### 2. **Docker build fails with "permission denied"**

**Cause:** ACR credentials expired or incorrect

**Solution:**
```bash
# Verify ACR_USERNAME and ACR_PASSWORD secrets
# Test locally:
docker login drepsmate.azurecr.io -u $ACR_USERNAME -p $ACR_PASSWORD
```

#### 3. **Helm chart not updating**

**Cause:** DEPLOYMENT_REPO_TOKEN lacks permissions

**Solution:**
```bash
# Create new GitHub PAT with "repo" scope
# Update DEPLOYMENT_REPO_TOKEN secret
```

#### 4. **Security scan blocks deployment**

**Cause:** Critical vulnerabilities found

**Solution:**
```bash
# Review Trivy output in workflow logs
# Update dependencies in pom.xml/pyproject.toml
# If false positive, add to .trivyignore
```

---

### Appendix G: Training Resources

**Required Training (3 hours total):**

1. **Git Workflow** (1 hour)
   - Trunk-based development principles
   - Branch naming conventions
   - PR creation and review process
   - Git tagging for releases

2. **CI/CD Pipeline** (1 hour)
   - Workflow triggers
   - Job execution flow
   - Reading pipeline logs
   - Troubleshooting failures

3. **Hands-On Workshop** (1 hour)
   - Create feature branch
   - Make a change, push, create PR
   - Review CI/CD execution
   - Merge to main, observe deployment
   - Create Git tag, observe production build

**Self-Paced Resources:**

- 📖 Internal Wiki: Git Workflow Guide
- 📖 Internal Wiki: CI/CD Pipeline Documentation
- 🎥 Video: 15-minute CI/CD walkthrough
- 🎥 Video: Troubleshooting common issues
- 💬 Slack: #platform-team-support channel

---

### Appendix H: Decision Log

| Date | Decision | Rationale | Alternatives Considered |
|------|----------|-----------|------------------------|
| 2026-02-14 | Use trunk-based development | DORA research, industry consensus | GitFlow, GitHub Flow |
| 2026-02-14 | Git tags drive releases | Semantic versioning best practice | Branch-based releases |
| 2026-02-14 | Independent service versioning | Microservices architecture | Platform-level versioning |
| 2026-02-14 | GitHub Actions for CI/CD | Native integration, cost-effective | Azure Pipelines, Jenkins |
| 2026-02-14 | Multi-tag Docker images | Flexibility + traceability | Single tag per image |
| 2026-02-14 | Automated Helm updates | Reduce manual errors | Manual PR creation |

---

### Appendix I: Success Stories (To Be Updated)

**Template for documenting wins:**

```markdown
### Service: saa-tenants-management
**Date:** 2026-02-XX
**Metric:** Deployment time reduced from 45 minutes to 7 minutes
**Details:**
- Before: Manual build, test, Docker push, Helm update
- After: Automated pipeline, push to main, ArgoCD sync
- Impact: Team can deploy 6x more frequently
```

---

## Document Approval

| Role | Name | Date | Signature |
|------|------|------|-----------|
| **Platform Team Lead** | ________________ | __________ | __________ |
| **Engineering Manager** | ________________ | __________ | __________ |
| **DevOps Lead** | ________________ | __________ | __________ |
| **CTO** | ________________ | __________ | __________ |

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-14 | Platform Team | Initial document |
| | | | |

---

**Next Review Date:** 2026-03-14 (monthly reviews during implementation)

**Document Owner:** Platform Team Lead

**Feedback:** platform-team@repsmate.com or #platform-team Slack channel

---

*End of Document*
