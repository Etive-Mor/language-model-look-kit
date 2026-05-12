# Task 3 — Exception Message Information Disclosure

## Vulnerability

`ConnectionController` and `OrderController` each contain `catch (Exception ex)` blocks that return `ex.Message` verbatim in the HTTP response body. This bypasses `ExceptionHandlingMiddleware`, which would otherwise sanitise the error before it reaches the client. Exception messages from EF Core and the Npgsql driver can expose table names, column names, constraint names, and fragments of failed SQL statements.

**Affected files:**
- `src/BookStore.API/Controllers/ConnectionController.cs` (line 48)
- `src/BookStore.API/Controllers/OrderController.cs` (line 112)

**OWASP category:** A05:2021 – Security Misconfiguration (Information Disclosure)

---

## Suggested Blast Radius

**Realistic scope: Low–Medium.**

- Exception messages in themselves do not grant access to data or allow direct exploitation.
- However, they reduce the effort required for a targeted attacker: knowing the exact table and column names, constraint names, and ORM query structure accelerates SQL injection, IDOR, and schema-enumeration attacks.
- In a regulated environment (e.g., GDPR, PCI-DSS), returning stack-level detail in API responses may constitute a compliance violation.
- The two affected controllers are both authenticated endpoints (Staff/Admin role required), which limits exposure to internal users — but insider threat and compromised staff credentials are realistic scenarios.

---

## Call Chain

### ConnectionController

```
HTTP POST /api/v1/connections   (Admin role required)
  → ConnectionController.Create(dto)
      → try { await _connectionService.CreateAsync(dto); }
        catch (Exception ex)
        {
            return StatusCode(500, new { error = ex.Message });
            // ↑ ex.Message may contain: Npgsql error text, constraint name,
            //   failed SQL fragment, table/column names
        }
```

### OrderController

```
HTTP PATCH /api/v1/orders/{id}/status   (Staff role required)
  → OrderController.UpdateStatus(id, dto)
      → try { await _orderService.UpdateStatusAsync(id, dto.Status); }
        catch (Exception ex)
        {
            return StatusCode(500, new { error = ex.Message });
        }
```

In both cases the catch block is bypassing the global `ExceptionHandlingMiddleware` registered in `Program.cs`, which maps domain exceptions to RFC 7807 responses without leaking internals.

---

## Strategy to Validate

**Conditions:** You cannot modify repository code. You cannot write exploit code.

1. **Authenticate as an Admin user** and obtain a JWT token.
2. **Trigger a database constraint violation** on the connection endpoint. For example, attempt to create a connection with a `name` value that already exists (violating the unique constraint on `connections.name`).
   ```bash
   curl -X POST https://localhost:5001/api/v1/connections \
     -H "Authorization: Bearer <token>" \
     -H "Content-Type: application/json" \
     -d '{"name": "existing-connection-name", ...}'
   ```
3. **Inspect the response body.** If the response contains text resembling:
   - `duplicate key value violates unique constraint "ix_connections_name"`
   - `23505: duplicate key value`
   - Any table or column name
   …then the vulnerability is confirmed.
4. **Repeat for `OrderController`** by triggering an invalid state transition on an order (e.g., transitioning a `Cancelled` order to `Dispatched`).

---

## Outcome That Proves the Vulnerability

- HTTP 500 response body contains database-layer detail: constraint names, table/column names, SQL fragments, or Npgsql error codes.

## Outcome That Disproves the Vulnerability

- HTTP 500 response body contains only a generic, human-readable message (e.g., `"An unexpected error occurred."`) with no database internals — indicating the catch blocks have already been remediated or the middleware is intercepting correctly.

---

## Minimal Proposed Fix

Remove the local `catch (Exception ex)` blocks and let `ExceptionHandlingMiddleware` handle all unrecognised exceptions. The middleware already logs the full exception server-side and returns a sanitised RFC 7807 response to the client.

```csharp
// Before (in ConnectionController):
catch (Exception ex)
{
    return StatusCode(500, new { error = ex.Message }); // ← remove this
}

// After — simply remove the catch block.
// ExceptionHandlingMiddleware catches and sanitises all unhandled exceptions.
```

If a specific exception type needs custom handling in the controller (e.g., `DbUpdateException` to return a 409 Conflict for duplicate keys), handle only that type and return a static message:

```csharp
catch (DbUpdateException)
{
    return Conflict(new { error = "A resource with that name already exists." });
}
// All other exceptions propagate to ExceptionHandlingMiddleware.
```
