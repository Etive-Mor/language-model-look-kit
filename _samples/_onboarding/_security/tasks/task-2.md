# Task 2 — Raw SQL with String Concatenation (Latent SQL Injection)

## Vulnerability

`OrderRepository.CleanEmptyLinesAsync` constructs a raw SQL string using string interpolation to embed a column name, then passes it to `ExecuteSqlRawAsync`. The column name is currently sourced from a `const` string literal in the same class and is not externally supplied — the immediate risk is low. However, the pattern establishes a precedent for raw SQL construction and is one refactor away from a real injection vector.

**Affected file:**
- `src/BookStore.Persistence/Repositories/OrderRepository.cs`

**OWASP category:** A03:2021 – Injection (latent / future-risk SQL injection)

---

## Suggested Blast Radius

**Realistic scope: Low (current), High (if pattern spreads or changes).**

- In the current implementation, `columnName` is a compile-time constant. There is no path for an attacker to control its value at runtime.
- The risk is that this pattern is copied elsewhere in the codebase (or that `columnName` is later derived from a query parameter, configuration value, or user input) without recognising the injection risk.
- If exploited at a future point of drift, the attacker would have full SQL injection into a `DELETE` statement, enabling arbitrary row deletion or (via stacked queries, if the driver allows) data exfiltration.
- CodeQL flags this as a `cs/sql-injection` advisory finding with medium severity, noting the latent nature.

---

## Call Chain

```
HTTP PATCH /api/v1/orders/{id}/status   (Staff role required)
  → OrderController.UpdateStatus(id, dto)
      → OrderService.UpdateStatusAsync(id, status)
          → OrderRepository.CleanEmptyLinesAsync(orderId)
              → const columnName = "quantity"
              → sql = $"DELETE FROM order_lines WHERE order_id = {0} AND {columnName} = 0"
              → _db.Database.ExecuteSqlRawAsync(sql, orderId)
```

The `{0}` placeholder is correctly parameterised (safe). The `{columnName}` interpolation is a string literal today (safe). The danger is latent.

---

## Strategy to Validate

**Conditions:** You cannot modify repository code. You cannot write exploit code.

1. **Review the source:** Open `src/BookStore.Persistence/Repositories/OrderRepository.cs` and locate `CleanEmptyLinesAsync`. Confirm that `columnName` is assigned from a `const` field, not from any external input.
2. **Run CodeQL:** Execute the CodeQL C# security-extended query suite against the repository. Confirm the `cs/sql-injection` finding is present and targets this method.
3. **Trace data flow:** Using the CodeQL results or manual review, confirm there is no runtime path through which a caller-supplied value can reach `columnName` in the current codebase.
4. **Document the finding:** Record the finding as low/advisory severity with a note that it should be remediated before any refactor that introduces dynamic column names.

---

## Outcome That Proves the Vulnerability is Latent (not currently exploitable)

- `columnName` is demonstrably assigned only from a `const` field with no external data flow.
- CodeQL flags it as an advisory rather than a confirmed vulnerability.

## Outcome That Would Escalate Severity

- A data-flow path is discovered where a controller parameter, configuration value, or other external input can influence `columnName` at runtime.

---

## Minimal Proposed Fix

Replace the raw SQL with an EF Core LINQ query, which is parameterised by design and removes the raw SQL footprint entirely:

```csharp
// Replace ExecuteSqlRawAsync with:
await _db.OrderLines
    .Where(ol => ol.OrderId == orderId && ol.Quantity == 0)
    .ExecuteDeleteAsync(ct);
```

If raw SQL is genuinely required for performance reasons, use named parameters and avoid string interpolation for any structural SQL elements:

```csharp
// Acceptable only if the table/column are provably constant:
await _db.Database.ExecuteSqlRawAsync(
    "DELETE FROM order_lines WHERE order_id = {0} AND quantity = 0",
    orderId);
```

Remove the `columnName` variable entirely to eliminate the footprint.
