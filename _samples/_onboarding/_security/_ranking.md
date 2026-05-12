# Security Research Ranking

This document ranks the most interesting areas of the BookStore.API codebase from a security research perspective. Rankings are based on actual code patterns and code smells found during static analysis, not generic heuristics. Each entry references specific files, classes, and methods.

---

## Ranking Table

| Rank | Area | File(s) | Code Smell / Pattern | Why It's Interesting | Severity Estimate |
|------|------|---------|---------------------|---------------------|-------------------|
| 1 | Unauthenticated File Download | `BookStore.Files/Controllers/FileDownloadController.cs` | `[AllowAnonymous]` on a file-serving endpoint that reads from a path constructed using caller-supplied `fileId` | Any unauthenticated caller who knows a valid `fileId` can download the file. No ownership check. Broken Access Control (OWASP A01). | **High** |
| 2 | Raw SQL with String Interpolation | `BookStore.Persistence/Repositories/OrderRepository.cs` | `ExecuteSqlRawAsync` uses a parameterised placeholder for the value but constructs the column name via string concatenation | The parameterised value is safe, but the column-name construction establishes a footprint for SQL injection if an externally-supplied column name is ever introduced by a future maintainer. OWASP A03. | **Medium** |
| 3 | Exception Message Information Disclosure | `BookStore.API/Controllers/ConnectionController.cs`, `OrderController.cs` | `ex.Message` returned verbatim in HTTP 500 responses | Internal exception messages from EF Core and the PostgreSQL driver may reveal table names, column names, connection string fragments, or stack details. OWASP A05. | **Medium** |

---

## Detailed Findings

### 1. Unauthenticated File Download (`FileDownloadController`)

**File:** `src/BookStore.Files/Controllers/FileDownloadController.cs`

```csharp
[AllowAnonymous]
[HttpGet("{fileId}")]
public async Task<IActionResult> Download(Guid fileId, CancellationToken ct)
{
    var file = await _fileService.GetFileAsync(fileId, ct);
    if (file is null) return NotFound();
    return File(file.Data, file.MimeType, file.OriginalFilename);
}
```

The controller base class (`BookStoreControllerBase`) requires `[Authorize]`. This controller overrides that policy with `[AllowAnonymous]`, making the endpoint publicly accessible to any caller who can supply a valid `fileId` GUID. File IDs are UUIDs v4, making brute force infeasible in practice, but there is no binding of a file to the user who uploaded it, and no ownership check at download time.

Files uploaded by users may contain personal documents, book cover images with watermarks, or other material uploaded with the expectation of privacy.

---

### 2. Raw SQL Pattern in `OrderRepository`

**File:** `src/BookStore.Persistence/Repositories/OrderRepository.cs`

```csharp
var sql = $"DELETE FROM order_lines WHERE order_id = {{0}} AND {columnName} = 0";
await _db.Database.ExecuteSqlRawAsync(sql, orderId);
```

`columnName` is currently set to the string literal `"quantity"` from a `const` field in the same class — it is not externally supplied. The `{0}` placeholder is correctly parameterised. The immediate risk is low. However, this pattern establishes a precedent for raw SQL construction in the repository. If `columnName` were changed to accept a caller-supplied sort or filter field, SQL injection would follow. CodeQL flags this with a `cs/sql-injection` advisory finding.

---

### 3. Exception Message in HTTP Response

**File:** `src/BookStore.API/Controllers/ConnectionController.cs` (line 48), `OrderController.cs` (line 112)

```csharp
catch (Exception ex)
{
    return StatusCode(500, new { error = ex.Message });
}
```

EF Core and Npgsql exception messages can contain the failed SQL statement, parameter values, table names, and column names. The PostgreSQL connection string is not typically included, but query-level details can meaningfully assist an attacker in understanding the schema and crafting targeted requests. This pattern bypasses the `ExceptionHandlingMiddleware` that would otherwise sanitise the response — these catch blocks should either re-throw or return a static error message and log the detail server-side.

---

## Findings Outside Top 3 (Low Severity)

| Area | File | Notes |
|------|------|-------|
| JWT secret minimum length not enforced at startup | `Program.cs` | No guard clause validates `Jwt:Secret` length on startup; a short secret is silently accepted |
| Refresh token not invalidated on password change | `BookStore.Auth/AuthService.cs` | All existing refresh tokens remain valid after a user changes their password |
| Missing `Strict-Transport-Security` header | `Program.cs` | HSTS middleware is not configured in the production profile |
