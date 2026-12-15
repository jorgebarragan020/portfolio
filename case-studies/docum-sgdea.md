# Docum (SGDEA) — Enterprise document & records management

**Context:** built at LinkTIC for a large Colombian insurance company (Feb 2026 – present).
**Role:** Senior Full Stack Developer in a team of 10–14 developers; Pull Request approver for 6 microservices in DEV
and deployment approver in QA.

> Source code belongs to the client and is private. This page describes the architecture and my contributions at a
> high level, with no confidential configuration or data.

## The problem

The company handles a very large volume of documents across correspondence, citizen requests (PQRS), legal actions,
occupational medicine, case files and electronic invoicing. Each area needs traceable workflows, digital signatures,
long-term archiving and integration with existing internal and government systems.

## Architecture

```mermaid
flowchart LR
  U[Users / Web app<br/>Vue 3 + TypeScript] --> GW[API layer<br/>Spring Security · JWT/OAuth2]
  GW --> M[Modular monolith<br/>core domains]
  GW --> MS[18 microservices<br/>hexagonal + DDD]
  M --> DB[(PostgreSQL)]
  MS --> DB
  MS --> C[(Redis + Caffeine cache)]
  MS --> EXT[12+ external integrations<br/>ECM, postal, notifications,<br/>e-invoicing, internal systems]
  SCH[Cloud Scheduler] -->|HTTP trigger, once| MS
  subgraph GKE[Google Kubernetes Engine]
    GW
    M
    MS
  end
```

- **Backend:** Java 17+ and Spring Boot 3, a modular monolith for the core domains plus 18 microservices, each built
  with hexagonal architecture (ports and adapters) and DDD.
- **Frontend:** Vue 3, TypeScript, Pinia, Quasar and PrimeVue.
- **Platform:** Google Cloud (GKE), Docker, Azure DevOps pipelines, promotion branches DEV → QA → UAT → PROD.
- **Resilience:** Resilience4j circuit breakers, Bucket4j rate limiting, Redis and Caffeine caching, ShedLock for
  distributed jobs.

## Key decisions I drove

### 1. Cloud Scheduler instead of `@Scheduled`
With several replicas per service, Spring's `@Scheduled` runs the job once **per pod**, which can duplicate work and
side effects. I proposed and implemented moving the triggers to Cloud Scheduler, which calls a secured endpoint, so
each job runs **exactly once** regardless of the number of replicas.

### 2. Caching rules enforced by ArchUnit
Caching spans several services. I wrote ArchUnit rules that fail the build when the
caching implementation does not follow the agreed design, turning an architectural convention into an automated
check.

### 3. Audit log module
Designed and built the audit log module, with filters and server-side export to PDF,
XLSX and ODS so large exports do not depend on the browser.

## Application security

- Role- and endpoint-based **authorization matrix** validated by automated tests.
- Remediated **access control and authentication findings** from security assessments.
- **Allowlist-based CORS** across 13 microservices, **Content Security Policy**, HTTP security headers.
- Rate limiting and progressive login blocking against brute force.
- **Dependency CVE remediation** as part of the regular release flow.

## Quality

- Unit and integration tests with JUnit and **Testcontainers** (real PostgreSQL in tests).
- Contract tests on the frontend with **Vitest**.
- Per-PR changelogs and reviewed promotion between environments.

## Technical leadership

- Review and approve pull requests for 6 microservices; approve deployments in QA.
- Coordinate release promotion across four environments.
- Onboard new developers on repository organization, branching and project processes.
