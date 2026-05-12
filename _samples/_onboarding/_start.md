# BookStore.API — Developer Onboarding Guide

> **Audience:** Mid-level developers new to the project.
> **Language:** British English.

---

## Prerequisites

### Required Tools

| Tool | Minimum Version | Notes |
|------|----------------|-------|
| .NET SDK | 8.0.100 | Specified in `global.json`; install via [dotnet.microsoft.com](https://dotnet.microsoft.com/download) |
| Node.js | 20 LTS | Required for frontend dashboard builds |
| npm | 10+ | Bundled with Node.js 20 |
| Git | Any recent | Required for hooks |
| PostgreSQL | 15+ | Used for local dev and production; a Docker Compose file is provided |

### Optional but Recommended

| Tool | Purpose |
|------|---------|
| Docker | Run PostgreSQL locally via `docker-compose up` |
| VS Code or Rider | Best IDE support for C# |
| PowerShell 7+ | Cross-platform build scripts (`*.ps1`) |

### Skills Required

- C# (.NET 8), async/await, dependency injection
- ASP.NET Core (minimal APIs, middleware, filters)
- Entity Framework Core (migrations, DbContext)
- JWT authentication and claims-based authorisation
- Basic PostgreSQL

---

## Repository Overview

This is a monorepo containing the BookStore REST API, a lightweight admin dashboard, and shared libraries.

```
/
├── src/
│   ├── BookStore.API/          # ASP.NET Core Web API — entry point
│   ├── BookStore.Core/         # Domain models, interfaces, business logic
│   ├── BookStore.Persistence/  # EF Core DbContext, migrations, repositories
│   ├── BookStore.Auth/         # JWT issuance, refresh tokens, role management
│   └── BookStore.Files/        # File upload/download handling
├── tests/
│   ├── BookStore.Tests.Unit/
│   ├── BookStore.Tests.Integration/
│   └── BookStore.Tests.Common/
├── dashboard/                  # React admin dashboard (Node/npm workspace)
├── scripts/                    # Build, migration, seed scripts
├── docker-compose.yml
└── global.json
```

---

## Setting Up the Development Environment

### 1. Clone the repository

```bash
git clone https://github.com/etive-mor/BookStore.API.git
cd BookStore.API
```

### 2. Start dependent services

```bash
docker-compose up -d
```

This starts PostgreSQL on port `5432` and a local SMTP sink on port `1025`.

### 3. Restore .NET packages

```bash
dotnet restore BookStore.sln
```

### 4. Apply database migrations

```bash
dotnet ef database update --project src/BookStore.Persistence --startup-project src/BookStore.API
```

### 5. Seed development data

```bash
dotnet run --project scripts/BookStore.Seed
```

### 6. Install and build the dashboard

```bash
cd dashboard
npm install
npm run build
```

---

## Running the Software Locally

### Starting the API

```bash
dotnet run --project src/BookStore.API --launch-profile Development
```

The API starts on `https://localhost:5001`. Swagger UI is available at `https://localhost:5001/swagger`.

### Environment Variables & Configuration

Sensitive configuration goes in `src/BookStore.API/appsettings.Development.json`, which is git-ignored:

```json
{
  "ConnectionStrings": {
    "Default": "Host=localhost;Port=5432;Database=bookstore_dev;Username=bookstore;Password=secret"
  },
  "Jwt": {
    "Secret": "replace-with-a-long-random-secret-at-least-32-chars",
    "Issuer": "bookstore-api",
    "Audience": "bookstore-clients",
    "ExpiryMinutes": 60
  },
  "Storage": {
    "BasePath": "/tmp/bookstore-uploads"
  }
}
```

### Watch Mode

```bash
dotnet watch --project src/BookStore.API
```

---

## Running Tests

### Unit Tests

```bash
dotnet test tests/BookStore.Tests.Unit/
```

### Integration Tests

Integration tests spin up an in-memory PostgreSQL instance via Testcontainers:

```bash
dotnet test tests/BookStore.Tests.Integration/
```

### All Tests

```bash
dotnet test BookStore.sln
```

### Test Naming Conventions

| Folder | Purpose |
|--------|---------|
| `tests/BookStore.Tests.Unit/` | Unit tests — no I/O, fast |
| `tests/BookStore.Tests.Integration/` | Integration tests — real database, HTTP stack |
| `tests/BookStore.Tests.Common/` | Shared fixtures, builders, fakes |

---

## Building & Packaging

### Development build

```bash
dotnet build BookStore.sln
```

### Release build

```bash
dotnet publish src/BookStore.API -c Release -o ./publish
```

### Docker image

```bash
docker build -t bookstore-api:local .
```

---

## Common Troubleshooting

### `dotnet ef` not found

Install the EF Core CLI tools globally:

```bash
dotnet tool install --global dotnet-ef
```

### PostgreSQL connection refused

Ensure Docker is running and the container is healthy:

```bash
docker-compose ps
docker-compose up -d db
```

### Migration errors on startup

Delete and recreate the local database:

```bash
dotnet ef database drop --project src/BookStore.Persistence --startup-project src/BookStore.API
dotnet ef database update --project src/BookStore.Persistence --startup-project src/BookStore.API
```

### JWT authentication returning 401 unexpectedly

Ensure the `Jwt:Secret` in `appsettings.Development.json` is at least 32 characters. Shorter secrets cause the HMAC-SHA256 validator to reject tokens silently.

---

## Next Steps

- Read [architecture.md](architecture.md) for a high-level overview of the system design.
- Read [api.md](api.md) for details on the REST API contracts and authentication flow.
- Read [database.md](database.md) for the schema, ORM patterns, and migration workflow.
- Read [security.md](security.md) before handling user data, files, or authentication logic.
