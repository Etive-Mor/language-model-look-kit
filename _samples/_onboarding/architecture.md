# Architecture — BookStore.API

## Overview

BookStore.API is a layered ASP.NET Core 8 REST API. Concerns are separated across four class library projects plus the API host, each with a single direction of dependency: the API depends on Core; Persistence and Auth depend on Core; nothing depends on the API host.

```
┌─────────────────────────────────┐
│         BookStore.API           │  ← ASP.NET Core host, controllers, middleware
└────────────┬────────────────────┘
             │ depends on
   ┌──────────┴──────────┐
   │   BookStore.Core    │  ← Domain models, interfaces, business logic
   └──────┬──────┬───────┘
          │      │
  ┌───────┴──┐  ┌┴──────────────┐  ┌─────────────────┐
  │Persistence│  │  BookStore.   │  │ BookStore.Files  │
  │(EF Core) │  │    Auth       │  │ (file handling) │
  └───────────┘  └───────────────┘  └─────────────────┘
```

---

## Projects

### BookStore.API
The entry point. Registers all services, middleware, and routing. Contains no business logic — only composition root configuration, endpoint definitions, and request/response mapping.

Key files:
- `Program.cs` — DI registration, middleware pipeline
- `Controllers/` — thin controllers; delegate immediately to Core services
- `Middleware/ExceptionHandlingMiddleware.cs` — maps domain exceptions to RFC 7807 problem details
- `Filters/ValidationFilter.cs` — model validation response shaping

### BookStore.Core
All domain logic lives here. Contains no infrastructure dependencies — only interfaces that Persistence and Auth implement.

Key namespaces:
- `BookStore.Core.Domain` — `Book`, `Author`, `Order`, `OrderLine`, `User`, `UploadedFile` entities
- `BookStore.Core.Services` — `IBookService`, `IOrderService`, `IUserService`, etc.
- `BookStore.Core.Repositories` — repository interfaces (`IBookRepository`, `IOrderRepository`, etc.)
- `BookStore.Core.Exceptions` — typed domain exceptions (`NotFoundException`, `ConflictException`, `ForbiddenException`)

### BookStore.Persistence
EF Core implementation of the repository interfaces. Contains `BookStoreDbContext`, entity configurations, and migrations.

Key files:
- `BookStoreDbContext.cs` — configures all entities and relationships
- `Migrations/` — EF Core migration history
- `Repositories/` — concrete repository implementations
- `Configurations/` — `IEntityTypeConfiguration<T>` classes for each entity

### BookStore.Auth
JWT issuance, validation, and refresh token management. Implements `ITokenService` and `IAuthService` from Core.

Key files:
- `JwtTokenService.cs` — issues and validates JWT access tokens
- `RefreshTokenRepository.cs` — persists refresh tokens (stored in the same PostgreSQL database)
- `PasswordHasher.cs` — bcrypt wrapper

### BookStore.Files
File upload, storage, and retrieval. Abstracts the storage backend behind `IFileStorage`, with a local-disk implementation for development and a pluggable cloud blob implementation for production.

Key files:
- `IFileStorage.cs` — storage abstraction
- `LocalDiskFileStorage.cs` — development implementation
- `FileMetadataRepository.cs` — persists file metadata (original name, MIME type, owner, path) in the database

---

## Request Lifecycle

```
Client HTTP Request
  → Kestrel
  → ExceptionHandlingMiddleware (wraps all errors in RFC 7807)
  → AuthenticationMiddleware (JWT bearer validation)
  → AuthorisationMiddleware (policy evaluation)
  → RateLimitingMiddleware
  → Controller Action
      → Service (Core)
          → Repository (Persistence)
              → PostgreSQL via EF Core
  → Response (JSON)
```

---

## Dependency Injection

All services are registered in `Program.cs` using extension methods:

```csharp
builder.Services
    .AddPersistence(builder.Configuration)   // DbContext, repositories
    .AddAuth(builder.Configuration)          // JWT, token service
    .AddFiles(builder.Configuration)         // file storage
    .AddCoreServices();                      // domain services
```

Lifetimes:
- `DbContext` — `Scoped` (per HTTP request)
- Domain services — `Scoped`
- `IFileStorage` — `Singleton` (stateless, thread-safe)
- `ITokenService` — `Singleton`

---

## Domain Model

```
Author ──< Book >──< OrderLine >── Order ──< User
                        │
                   UploadedFile (cover image)
```

- An `Author` has many `Book`s.
- A `Book` may have one optional cover `UploadedFile`.
- An `Order` belongs to a `User` and has one or more `OrderLine`s, each referencing a `Book`.

---

## Error Handling

All unhandled exceptions are caught by `ExceptionHandlingMiddleware` and converted to [RFC 7807](https://tools.ietf.org/html/rfc7807) problem detail responses:

| Exception | HTTP Status |
|-----------|-------------|
| `NotFoundException` | 404 |
| `ConflictException` | 409 |
| `ForbiddenException` | 403 |
| `ValidationException` | 422 |
| Unrecognised | 500 (sanitised message — no stack trace) |

Stack traces are **never** included in production responses.

---

## Configuration

The API uses the standard ASP.NET Core configuration hierarchy:

1. `appsettings.json` (committed — non-sensitive defaults)
2. `appsettings.{Environment}.json` (git-ignored — sensitive overrides)
3. Environment variables (CI/CD and production)
4. User secrets (local development alternative to `appsettings.Development.json`)

Sensitive keys (JWT secret, DB password) must never appear in committed files.
