# Column 2: Pipeline Stages

Column 2 is the center column. It shows the full CI/CD pipeline as a vertical sequence of stage cards connected by animated connectors.

---

## Stage 1 — Developer Push

**Icon:** 👨‍💻
**Status badge:** Pending → Running → Complete

Steps:
1. Write feature code & commit locally
2. `git push origin feature/my-change`

---

## Stage 2 — Open Pull Request

**Icon:** 📋
**Status badge:** Pending → Running → Complete

Steps:
1. Open PR with description & linked issue
2. GitHub Actions `ci.yml` triggered
3. Ask for reviewers
---

## Stage 2.5 — Reviewers Review

**Icon:** 👥
**Status badge:** Pending → Running → Complete

Steps:
1. Reviewers review the PR
2. Reviewers approve the PR
3. Pipeline continues to Deploy stage

---

## Stage 3 — Build Stage

**Icon:** 🔨
**Status badge:** Pending → Running → Passed

Steps:
1. Install dependencies — `npm ci` (backend & frontend)
2. Lint & type-check — `eslint` + `tsc --noEmit`
3. Run unit tests — Jest / Vitest with coverage thresholds
4. Build Docker images & push to staging registry

---

## Gate 1 — Manual Approval #1: Deploy to Develop

**Type:** Gate card (amber border when active)

- Reviewer: Team Lead / DevOps
- Reviews: build logs, image sizes & dependency audit
- Actions: Approve button / Reject button (enabled only when gate is active)
- On approve: pipeline continues to Deploy stage
- On reject: pipeline halts

---

## Stage 4 — Deploy to Develop Environment

**Icon:** 🚀
**Status badge:** Pending → Deploying → Deployed

Steps:
1. Pull approved Docker images from registry
2. Deploy backend API to `develop` Kubernetes namespace
3. Deploy frontend app to `develop` cluster
4. Run DB migrations against develop database

---

## Stage 5 — Automation Tests

**Icon:** 🤖
**Status badge:** Pending → Testing → All Pass

Steps:
1. Integration tests — API contract validated against develop DB
2. End-to-end tests — full user journeys via Playwright
3. Smoke tests — health-check endpoints confirm availability
4. Performance tests — response-time baselines checked

---

## Gate 2 — Manual Approval #2: Merge PR

**Type:** Gate card (amber border when active)

- Reviewer: Product Owner / QA Lead
- Reviews: test reports, visual diffs & feature acceptance
- Actions: Approve & Merge button / Reject button (enabled only when gate is active)
- On approve: pipeline continues to merge
- On reject: pipeline halts

---

## Final — Merged into main!

**Type:** Merge card (green glow, fades in on completion)

- Heading: "Merged into main!"
- Message: Release tag created & changelog updated. Code is now in production.
