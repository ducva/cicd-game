# Architecture & CI/CD Pipeline

## Overview

`cicd-game` is a **monorepo** containing a backend API and a frontend application, managed and deployed through a structured CI/CD pipeline with manual approval gates.

---

## Repository Structure

```
cicd-game/                          # Monorepo root
├── backend/                        # Backend API service
│   ├── src/                        # Application source code
│   │   ├── controllers/            # Route handlers / controllers
│   │   ├── services/               # Business logic layer
│   │   ├── models/                 # Data models / schemas
│   │   ├── middleware/             # Auth, logging, error handling
│   │   └── main.ts                 # Application entry point
│   ├── tests/                      # Backend test suites
│   │   ├── unit/                   # Unit tests
│   │   └── integration/            # Integration tests
│   ├── Dockerfile                  # Container image definition
│   ├── package.json                # Dependencies & scripts
│   └── tsconfig.json               # TypeScript configuration
│
├── frontend/                       # Frontend application
│   ├── src/                        # Application source code
│   │   ├── components/             # Reusable UI components
│   │   ├── pages/                  # Page-level components / routes
│   │   ├── services/               # API client / data fetching
│   │   ├── store/                  # State management
│   │   └── main.ts                 # Application entry point
│   ├── tests/                      # Frontend test suites
│   │   ├── unit/                   # Unit tests
│   │   └── e2e/                    # End-to-end tests
│   ├── Dockerfile                  # Container image definition
│   ├── package.json                # Dependencies & scripts
│   └── tsconfig.json               # TypeScript configuration
│
├── .github/
│   └── workflows/                  # GitHub Actions CI/CD pipelines
│       ├── ci.yml                  # Build & test on PR
│       └── cd.yml                  # Deploy on approval
│
├── docker-compose.yml              # Local development environment
├── ARCHITECTURE.md                 # This document
└── README.md                       # Project overview & quick start
```

---

## Codebase Architecture

```mermaid
graph TB
    subgraph Monorepo["cicd-game (Monorepo)"]
        subgraph BE["Backend API  (/backend)"]
            BE_Entry["main.ts\nEntry Point"]
            BE_MW["Middleware\n(Auth / Logging)"]
            BE_CTRL["Controllers\n(Route Handlers)"]
            BE_SVC["Services\n(Business Logic)"]
            BE_MODEL["Models\n(Data Layer)"]

            BE_Entry --> BE_MW --> BE_CTRL --> BE_SVC --> BE_MODEL
        end

        subgraph FE["Frontend App  (/frontend)"]
            FE_Entry["main.ts\nEntry Point"]
            FE_Pages["Pages\n(Routes)"]
            FE_Comp["Components\n(UI)"]
            FE_Store["Store\n(State)"]
            FE_API["API Service\n(HTTP Client)"]

            FE_Entry --> FE_Pages --> FE_Comp
            FE_Pages --> FE_Store
            FE_Pages --> FE_API
        end

        subgraph Infra["Infrastructure"]
            DB[("Database")]
            CACHE[("Cache")]
        end

        FE_API -- "REST / GraphQL" --> BE_CTRL
        BE_MODEL --> DB
        BE_SVC --> CACHE
    end

    USER["👤 User / Browser"] --> FE_Entry
```

---

## CI/CD Pipeline

The pipeline is triggered on every Pull Request and enforces two manual approval gates before code lands in the main branch.

```mermaid
flowchart TD
    DEV["👨‍💻 Developer\npushes branch"] --> PR["📋 Open Pull Request"]

    PR --> BUILD

    subgraph BUILD["🔨 Build Stage (Automated)"]
        direction TB
        B1["Install dependencies\n(backend & frontend)"]
        B2["Lint & type-check"]
        B3["Run unit tests"]
        B4["Build artifacts\n(Docker images)"]
        B1 --> B2 --> B3 --> B4
    end

    BUILD -->|"✅ Build passes"| GATE1{"🔐 Manual Approval\n#1\n(Team Lead / DevOps)"}
    BUILD -->|"❌ Build fails"| NOTIFY_FAIL["🔔 Notify author\nPR blocked"]
    NOTIFY_FAIL --> DEV

    GATE1 -->|"✅ Approved"| DEPLOY_DEV

    subgraph DEPLOY_DEV["🚀 Deploy to Develop Env (Automated)"]
        direction TB
        D1["Pull approved\nDocker images"]
        D2["Deploy backend API\nto develop cluster"]
        D3["Deploy frontend app\nto develop cluster"]
        D4["Run DB migrations"]
        D1 --> D2 --> D3 --> D4
    end

    DEPLOY_DEV -->|"✅ Deploy success"| AUTO_TESTS

    subgraph AUTO_TESTS["🤖 Automation Tests (Automated)"]
        direction TB
        T1["Integration tests\n(API contract)"]
        T2["End-to-end tests\n(UI flows)"]
        T3["Smoke tests\n(health checks)"]
        T4["Performance tests\n(baseline check)"]
        T1 --> T2 --> T3 --> T4
    end

    AUTO_TESTS -->|"✅ All tests pass"| GATE2{"🔐 Manual Approval\n#2\n(Product Owner / QA Lead)"}
    AUTO_TESTS -->|"❌ Tests fail"| NOTIFY_TEST["🔔 Notify author\nTest results attached"]
    NOTIFY_TEST --> DEV

    GATE2 -->|"✅ Approved"| MERGE["🎉 Merge PR\ninto main branch"]
    GATE2 -->|"❌ Rejected"| NOTIFY_REJ["🔔 Notify author\nFeedback provided"]
    NOTIFY_REJ --> DEV

    MERGE --> TAG["🏷️ Tag release\n& update changelog"]

    style PR fill:#4A90D9,color:#fff
    style GATE1 fill:#E8A838,color:#fff
    style GATE2 fill:#E8A838,color:#fff
    style MERGE fill:#27AE60,color:#fff
    style NOTIFY_FAIL fill:#E74C3C,color:#fff
    style NOTIFY_TEST fill:#E74C3C,color:#fff
    style NOTIFY_REJ fill:#E74C3C,color:#fff
```

---

## Pipeline Stages — Detail

### 1. Open Pull Request
- Developer creates a branch from `main` and opens a PR.
- PR description includes a summary of changes, linked issue, and test notes.
- GitHub Actions workflow triggers automatically.

### 2. Build Stage
| Step | What happens |
|------|-------------|
| **Install** | `npm ci` (or equivalent) for both `backend/` and `frontend/` |
| **Lint** | ESLint / Prettier checks; TypeScript type-check (`tsc --noEmit`) |
| **Unit tests** | Jest / Vitest test suites; coverage thresholds enforced |
| **Build artifacts** | Docker images built and pushed to a staging container registry |

> **Gate:** If any step fails the PR is blocked and the author is notified. No manual action is needed to re-trigger — a new push re-runs the workflow automatically.

### 3. Manual Approval #1 — Deploy to Develop
- **Who approves:** Team Lead or DevOps engineer.
- **What they check:** Build logs, image sizes, dependency audit results.
- **Tooling:** GitHub Environments protection rule or equivalent approval workflow.

### 4. Deploy to Develop Environment
| Step | What happens |
|------|-------------|
| **Pull images** | Approved images pulled from container registry |
| **Deploy API** | Backend service rolled out to `develop` Kubernetes namespace (or equivalent) |
| **Deploy Frontend** | Frontend static assets / container deployed |
| **Migrations** | DB migration scripts run against the develop database |

### 5. Automation Tests
| Suite | Scope |
|-------|-------|
| **Integration tests** | API endpoints exercised against real develop DB; contract validated |
| **End-to-end tests** | Full user journeys via headless browser (Playwright / Cypress) |
| **Smoke tests** | Health-check endpoints confirm service availability |
| **Performance tests** | Response-time baselines checked; alert on regression |

> **Gate:** All suites must pass. Detailed reports (HTML, JUnit XML) are attached to the PR as artifacts.

### 6. Manual Approval #2 — Merge PR
- **Who approves:** Product Owner and/or QA Lead.
- **What they check:** Automation test reports, visual diffs, feature acceptance.
- **Outcome (approved):** PR is merged into `main`; a release tag is created.
- **Outcome (rejected):** Feedback is left on the PR; author iterates and re-pushes.

---

## Environment Overview

```mermaid
graph LR
    LOCAL["💻 Local\n(docker-compose)"]
    DEV["🧪 Develop\n(auto-deployed on PR approval)"]
    PROD["🚀 Production\n(deployed from main)"]

    LOCAL -- "git push + PR" --> DEV
    DEV -- "merge to main" --> PROD
```

| Environment | Trigger | Approval required |
|-------------|---------|-------------------|
| **Local** | Manual (`docker-compose up`) | — |
| **Develop** | PR opened + Manual Approval #1 | ✅ Yes (Approval #1) |
| **Production** | Merge to `main` | ✅ Yes (Approval #2 = merge gate) |

---

## Key Principles

- **Trunk-based development** — short-lived feature branches, frequent small PRs.
- **Shift-left testing** — unit tests run before any deployment happens.
- **Two approval gates** — one technical gate (deploy) and one business gate (merge), preventing untested or unreviewed code from reaching `main`.
- **Immutable artifacts** — Docker images are built once, promoted through environments; never rebuilt per environment.
- **Fail fast** — linting and unit tests run in parallel and block early, reducing wasted time on broken builds.
