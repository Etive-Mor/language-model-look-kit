# Database — BookStore.API

## Overview

BookStore.API uses **PostgreSQL 15+** as its primary data store, accessed via **Entity Framework Core 8**. All schema changes are managed through EF Core migrations. Raw SQL is used sparingly and only where EF Core cannot express the required query efficiently.

---

## Schema

### Entity Relationship Diagram

```
users
  id (PK, uuid)
  email (unique)
  password_hash
  role
  created_at

authors
  id (PK, uuid)
  name
  biography
  created_at

books
  id (PK, uuid)
  title
  isbn (unique)
  price (decimal 10,2)
  author_id (FK → authors.id)
  cover_file_id (FK → uploaded_files.id, nullable)
  created_at

orders
  id (PK, uuid)
  user_id (FK → users.id)
  status  (Pending | Confirmed | Dispatched | Cancelled)
  total   (decimal 10,2)
  placed_at

order_lines
  id (PK, uuid)
  order_id  (FK → orders.id)
  book_id   (FK → books.id)
  quantity  (int)
  unit_price (decimal 10,2)

uploaded_files
  id (PK, uuid)
  original_filename
  storage_path
  mime_type
  size_bytes (bigint)
  uploaded_by (FK → users.id)
  uploaded_at
```

---

## EF Core Setup

### DbContext

`BookStoreDbContext` lives in `BookStore.Persistence/BookStoreDbContext.cs` and registers all entity sets:

```csharp
public class BookStoreDbContext : DbContext
{
    public DbSet<Book> Books => Set<Book>();
    public DbSet<Author> Authors => Set<Author>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderLine> OrderLines => Set<OrderLine>();
    public DbSet<User> Users => Set<User>();
    public DbSet<UploadedFile> UploadedFiles => Set<UploadedFile>();

    protected override void OnModelCreating(ModelBuilder builder)
        => builder.ApplyConfigurationsFromAssembly(typeof(BookStoreDbContext).Assembly);
}
```

### Entity Configuration

Each entity has a dedicated `IEntityTypeConfiguration<T>` class in `BookStore.Persistence/Configurations/`:

```csharp
public class BookConfiguration : IEntityTypeConfiguration<Book>
{
    public void Configure(EntityTypeBuilder<Book> builder)
    {
        builder.HasKey(b => b.Id);
        builder.Property(b => b.Title).IsRequired().HasMaxLength(500);
        builder.Property(b => b.Isbn).IsRequired().HasMaxLength(20);
        builder.HasIndex(b => b.Isbn).IsUnique();
        builder.Property(b => b.Price).HasPrecision(10, 2);
        builder.HasOne(b => b.Author)
               .WithMany(a => a.Books)
               .HasForeignKey(b => b.AuthorId)
               .OnDelete(DeleteBehavior.Restrict);
    }
}
```

---

## Migrations

### Creating a new migration

Always scaffold migrations from the solution root so the startup project is found:

```bash
dotnet ef migrations add <MigrationName> \
  --project src/BookStore.Persistence \
  --startup-project src/BookStore.API
```

### Applying migrations

```bash
# Apply all pending migrations
dotnet ef database update \
  --project src/BookStore.Persistence \
  --startup-project src/BookStore.API

# Roll back to a specific migration
dotnet ef database update <MigrationName> \
  --project src/BookStore.Persistence \
  --startup-project src/BookStore.API
```

### Migrations in CI/CD

The deployment pipeline runs `dotnet ef database update` as a pre-deployment step with a dedicated migration user that has `DDL` permissions. The application user has `DML`-only permissions at runtime.

---

## Repository Pattern

All data access is abstracted behind interfaces in `BookStore.Core/Repositories/`. Concrete implementations live in `BookStore.Persistence/Repositories/`.

Example:

```csharp
// Interface (Core)
public interface IBookRepository
{
    Task<Book?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task<PagedResult<Book>> SearchAsync(BookSearchQuery query, CancellationToken ct = default);
    Task AddAsync(Book book, CancellationToken ct = default);
    Task UpdateAsync(Book book, CancellationToken ct = default);
    Task DeleteAsync(Guid id, CancellationToken ct = default);
}

// Implementation (Persistence)
public class BookRepository : IBookRepository
{
    private readonly BookStoreDbContext _db;

    public BookRepository(BookStoreDbContext db) => _db = db;

    public async Task<Book?> GetByIdAsync(Guid id, CancellationToken ct)
        => await _db.Books
                    .Include(b => b.Author)
                    .Include(b => b.CoverFile)
                    .FirstOrDefaultAsync(b => b.Id == id, ct);
}
```

---

## Raw SQL

Raw SQL is used in one location: the order statistics cleanup query in `OrderRepository.cs`. The parameterised value is safe; however, the table name is a hard-coded string literal. Do not modify this query to include caller-supplied values without a security review.

```csharp
// Acceptable — table name is a literal, value is parameterised
await _db.Database.ExecuteSqlRawAsync(
    "DELETE FROM order_lines WHERE order_id = {0} AND quantity = 0",
    orderId);
```

See `_security/tasks/task-2.md` for the full risk assessment of this pattern.

---

## Query Performance

- All foreign key columns have indexes applied in migrations.
- The `books` table has a full-text index on `title` for search queries (PostgreSQL `tsvector`).
- Use `.AsNoTracking()` on read-only queries to avoid change-tracking overhead:

```csharp
var books = await _db.Books
    .AsNoTracking()
    .Where(b => b.AuthorId == authorId)
    .ToListAsync(ct);
```

- Avoid `SELECT *` patterns — use projections (`Select(b => new BookSummaryDto {...})`) for list endpoints.

---

## Transactions

Unit-of-work is handled at the service layer. `BookStoreDbContext.SaveChangesAsync()` wraps all pending changes in a single transaction by default. For multi-step operations spanning multiple repositories, use an explicit transaction:

```csharp
await using var tx = await _db.Database.BeginTransactionAsync(ct);
try
{
    await _orderRepository.AddAsync(order, ct);
    await _db.SaveChangesAsync(ct);
    await _inventoryRepository.DecrementAsync(bookId, quantity, ct);
    await _db.SaveChangesAsync(ct);
    await tx.CommitAsync(ct);
}
catch
{
    await tx.RollbackAsync(ct);
    throw;
}
```
