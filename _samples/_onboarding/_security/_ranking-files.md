# Security Research — Scanned Files

This document lists the files analysed during the static security review. Findings in `_ranking.md` reference files from this list.

---

## Scanned File Manifest

| File | Project | Notes |
|------|---------|-------|
| `src/BookStore.Files/Controllers/FileDownloadController.cs` | BookStore.Files | File download endpoint; access control reviewed |
| `src/BookStore.Files/Services/FileService.cs` | BookStore.Files | Ownership check logic |
| `src/BookStore.Files/Storage/LocalDiskFileStorage.cs` | BookStore.Files | Path construction from caller-supplied input |
| `src/BookStore.Persistence/Repositories/OrderRepository.cs` | BookStore.Persistence | Contains raw SQL pattern |
| `src/BookStore.API/Controllers/ConnectionController.cs` | BookStore.API | Exception message returned in response body |
| `src/BookStore.API/Controllers/OrderController.cs` | BookStore.API | Exception message returned in response body |
| `src/BookStore.Auth/JwtTokenService.cs` | BookStore.Auth | Token issuance and validation |
| `src/BookStore.Auth/RefreshTokenRepository.cs` | BookStore.Auth | Refresh token storage and rotation |
| `src/BookStore.Core/Domain/User.cs` | BookStore.Core | User domain model |
| `src/BookStore.Core/Domain/Order.cs` | BookStore.Core | Order domain model |
| `src/BookStore.Core/Domain/Book.cs` | BookStore.Core | Book domain model |
| `src/BookStore.Core/Domain/UploadedFile.cs` | BookStore.Core | File metadata domain model |
| `src/BookStore.API/Middleware/ExceptionHandlingMiddleware.cs` | BookStore.API | Global exception handler |
| `src/BookStore.API/Program.cs` | BookStore.API | DI registration, middleware pipeline |

---

## Analysis Tools

| Tool | Version | Notes |
|------|---------|-------|
| CodeQL | 2.17.x | C# queries: security-extended suite |
| dotnet-security-scan | 3.x | Roslyn-based OWASP checks |
| Manual review | — | Auth flow, file access control, raw SQL |

---

## Exclusions

The following paths were excluded from analysis:

- `tests/` — test code, not production-facing
- `scripts/` — build tooling, not deployed
- `dashboard/` — frontend, covered by separate JS/TS scan
- `**/Migrations/` — generated EF Core migration files
