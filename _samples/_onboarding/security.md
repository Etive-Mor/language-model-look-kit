# Security — BookStore.API

## Overview

This document covers the security posture of BookStore.API: how authentication and authorisation are enforced, how sensitive data is handled, known risk areas, and developer responsibilities. Read this before touching authentication logic, file handling, or any endpoint that processes user-supplied input.

---

## Authentication

BookStore.API uses JWT bearer tokens (HMAC-SHA256). Tokens are issued by `BookStore.Auth.JwtTokenService` and validated by the standard ASP.NET Core JWT middleware.

**Token structure:**

| Claim | Value |
|-------|-------|
| `sub` | User GUID |
| `email` | User email address |
| `role` | `Admin`, `Staff`, or `Customer` |
| `jti` | Unique token ID (for revocation) |
| `exp` | Expiry (default: 60 minutes) |

Refresh tokens are random 256-bit values stored as bcrypt hashes in the database. A refresh token is single-use; each use issues a new pair.

**Key risk:** The JWT secret in `appsettings.Development.json` must be at least 32 characters. Shorter secrets will be accepted by the HMAC validator but offer inadequate security. Production secrets are stored in the CI/CD secrets vault and injected via environment variables — never committed to source control.

---

## Authorisation

Role-based authorisation is enforced using ASP.NET Core policies:

| Policy | Roles |
|--------|-------|
| `RequireAdmin` | `Admin` |
| `RequireStaff` | `Admin`, `Staff` |
| `RequireAuthenticated` | Any authenticated user |

Controllers apply policies via `[Authorize(Policy = "...")]`. Anonymous endpoints are explicitly decorated with `[AllowAnonymous]` and are reviewed at each PR.

**Ownership checks:** For user-owned resources (orders, uploaded files), the service layer verifies that `User.Id` from the JWT matches the resource owner before returning or modifying data. Do not rely solely on the authorisation policy for ownership enforcement.

---

## Input Validation

All incoming request models are validated via `FluentValidation` before reaching the service layer. The `ValidationFilter` in `BookStore.API/Filters/` intercepts invalid models and returns a 422 Unprocessable Entity with structured error details.

Rules to follow when adding new endpoints:
- Every request model must have a corresponding `IValidator<T>` registered.
- String inputs that are used in file paths, SQL, or external API calls require explicit length and character-set constraints.
- Do not trust caller-supplied IDs to scope database queries without an ownership check.

---

## Secrets Management

| Secret | Location (dev) | Location (production) |
|--------|---------------|-----------------------|
| DB password | `appsettings.Development.json` | Environment variable |
| JWT secret | `appsettings.Development.json` | Environment variable |
| SMTP credentials | `appsettings.Development.json` | Environment variable |
| Storage account key | `appsettings.Development.json` | Managed identity / secret vault |

Never commit secrets to source control. If you accidentally commit a secret, rotate it immediately and treat the old value as compromised.

---

## Data Protection

- Passwords are hashed with **bcrypt** (work factor 12) via `PasswordHasher.cs`. Plaintext passwords are never stored or logged.
- Refresh tokens are stored as **bcrypt hashes**; the raw token is returned to the client once and never persisted.
- API keys for third-party services (e.g., payment provider) are stored encrypted using ASP.NET Core Data Protection before being written to the database.

---

## File Handling Security

File uploads are handled by `BookStore.Files`. Key controls:

- Uploaded files are stored under a server-controlled base path; the original filename is sanitised and never used as the storage path.
- File downloads are only accessible to the authenticated user who uploaded the file, or to `Admin`/`Staff` users. The download endpoint checks ownership before streaming.
- MIME type is validated server-side against an allowlist — the client-supplied `Content-Type` header is not trusted.
- Maximum upload size is enforced at the Kestrel layer (default: 10 MB).

---

## Known Risk Areas

The following areas have historically attracted vulnerabilities or require extra care:

| Area | Risk | Notes |
|------|------|-------|
| File download endpoint | Broken Access Control | Ensure ownership check is never bypassed — see `_security/tasks/task-1.md` |
| Raw SQL in `OrderRepository` | SQL Injection (latent) | One `ExecuteSqlRawAsync` call uses string templates for column names — see `_security/tasks/task-2.md` |
| Exception messages in API responses | Information Disclosure | `ex.Message` returned verbatim in two controllers — see `_security/tasks/task-3.md` |
| JWT secret length | Weak credentials | Enforce minimum 32-char secret; add a startup guard |
| Refresh token rotation | Token theft | Ensure old tokens are invalidated immediately on rotation |

See `_security/_ranking.md` for the full ranked list of findings.

---

## OWASP Top 10 Relevance

| OWASP Category | Relevance to BookStore.API |
|----------------|---------------------------|
| A01 Broken Access Control | File downloads, order ownership checks |
| A02 Cryptographic Failures | Password hashing, JWT secret strength, Data Protection key management |
| A03 Injection | Raw SQL patterns in repositories |
| A04 Insecure Design | No rate limiting on auth endpoints in early versions |
| A05 Security Misconfiguration | Stack traces / exception messages in error responses |
| A06 Vulnerable Components | Monitor NuGet dependencies via Dependabot |
| A07 Auth Failures | Refresh token single-use enforcement |
| A09 Security Logging | Ensure failed auth attempts and ownership violations are logged |

---

## Developer Responsibilities

- Run `dotnet list package --vulnerable` before raising a PR that adds or updates NuGet packages.
- Never add `[AllowAnonymous]` to a non-public endpoint without a PR comment explaining the rationale and a reviewer sign-off.
- All new file-serving endpoints require an explicit ownership or access-level check, documented in a comment.
- Exception handling must sanitise messages before returning them to clients — use the typed domain exceptions in `BookStore.Core.Exceptions` and let `ExceptionHandlingMiddleware` format the response.
