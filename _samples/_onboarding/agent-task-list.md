# Agent Task List — BookStore.API Onboarding Documentation

This file is consumed by the orchestrating agent. Each entry describes a domain/subsystem requiring dedicated documentation, the expected output file, and the task brief for the sub-agent responsible.

---

## Domains & Tasks

### 1. Architecture
**Output:** `_onboarding/architecture.md`
**Task:** Document the overall system architecture of BookStore.API. Cover the layered project structure (`API → Core → Persistence → Auth → Files`), request lifecycle through middleware, dependency injection setup, and how the domain model relates to the persistence layer. Include a text-based diagram of the main components and their relationships.

---

### 2. API
**Output:** `_onboarding/api.md`
**Task:** Document the REST API surface. Cover all resource groups (Books, Authors, Orders, Users, Files), HTTP verbs and route conventions, authentication and authorisation (JWT bearer, role claims), request/response models, pagination, error response shapes, and versioning strategy. Include example `curl` requests for common operations.

---

### 3. Database
**Output:** `_onboarding/database.md`
**Task:** Document the database schema, EF Core DbContext setup, migration workflow, repository pattern, and query patterns. Cover the main entities (`Book`, `Author`, `Order`, `OrderLine`, `User`, `UploadedFile`), relationships, indexes, and any raw SQL usage. Include guidance on creating and applying new migrations.

---

### 4. Authentication & Authorisation
**Output:** `_onboarding/auth.md`
**Task:** Document the JWT issuance and validation flow, refresh token lifecycle, role definitions (`Admin`, `Customer`, `Staff`), claims structure, and how policy-based authorisation is applied to endpoints. Include sequence diagrams (as text/ASCII) for login and token refresh. Note any known security considerations.

---

### 5. File Handling
**Output:** `_onboarding/files.md`
**Task:** Document the file upload and download subsystem (`BookStore.Files`). Cover supported file types, storage backend configuration (local disk vs. cloud blob), how files are associated with domain entities, access control on download endpoints, and any virus-scanning or content-validation steps.

---

### 6. Security
**Output:** `_onboarding/security.md`
**Task:** Provide a security-focused overview of the codebase. Cover input validation and sanitisation patterns, authentication and authorisation hardening, secrets management, data encryption at rest and in transit, known sensitive code areas, and OWASP Top 10 relevance. Flag any areas that historically have attracted vulnerabilities.

---

### 7. Operations & CI/CD
**Output:** `_onboarding/ops.md`
**Task:** Document the CI/CD pipeline (GitHub Actions), build and publish process, environment promotion strategy (dev → staging → production), database migration deployment, secrets management in CI, and monitoring/alerting setup. Include the release checklist.

---

### 8. Security Research Tasks
**Output:** `_onboarding/_security/_ranking.md` and `_onboarding/_security/tasks/task-N.md`
**Task:** Run static analysis (CodeQL or equivalent) against the repository. Rank the top findings by severity and exploitability. For each finding, produce a dedicated task file describing the vulnerability, its call chain, blast radius, a validation strategy (read-only — no exploit code), and a minimal proposed fix.

---

## Completion Checklist

| Domain | File | Status |
|--------|------|--------|
| Architecture | `architecture.md` | pending |
| API | `api.md` | pending |
| Database | `database.md` | pending |
| Auth | `auth.md` | pending |
| Files | `files.md` | pending |
| Security | `security.md` | pending |
| Ops | `ops.md` | pending |
| Security Research | `_security/_ranking.md` + tasks | pending |
