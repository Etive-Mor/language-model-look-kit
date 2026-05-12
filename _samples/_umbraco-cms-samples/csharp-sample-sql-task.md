# Task 1 — SQL Injection in SqlServerSyntaxProvider.DoesPrimaryKeyExist

## Vulnerability

`SqlServerSyntaxProvider.DoesPrimaryKeyExist` constructs a SQL query using C# string interpolation with an unsanitised `tableName` parameter. The query is executed directly against the SQL Server database via NPoco without parameterisation.

**File**: `src/Umbraco.Cms.Persistence.SqlServer/Services/SqlServerSyntaxProvider.cs`, line 283

```csharp
public override bool DoesPrimaryKeyExist(IDatabase db, string tableName, string primaryKeyName)
{
    IEnumerable<SqlPrimaryKey>? keys = db.Fetch<SqlPrimaryKey>(
        $"select * from sysobjects where xtype='pk' and  parent_obj in (select id from sysobjects where name='{tableName}')")
        .Where(x => x.Name == primaryKeyName);
    return keys.FirstOrDefault() is not null;
}
```

This is the only unparameterised SQL statement in the persistence layer. Every other query in the same file (e.g. `DoesColumnExist`, `DoesTableExist`) uses NPoco's `@0` placeholder syntax or ANSI parameterised queries.

## Blast Radius

- **Who can trigger it**: Any party that can register an Umbraco migration — including third-party packages installed by a site administrator. The attack does NOT require direct database access or admin-level HTTP requests.
- **Conditions**: The method is called during schema operations: fresh installation, Umbraco version upgrades, and package migrations. It is not reachable during normal content-editor HTTP requests.
- **What data is at risk**: If a crafted `tableName` is passed (e.g. from a malicious package's `TableDefinition`), an attacker could perform classic SQL injection against the `sysobjects` system table scope. Because the query runs under the application's database user, the realistic impact depends on the SQL Server permission set — typically `db_owner` for Umbraco installs, which allows reads across all user tables.
- **Not** a direct user-input vector. Exploitation requires code execution via a registered migration or a crafted `TableDefinition` object reaching this call path.

## Call Chain

```
Package migration class (inherits AsyncMigrationBase)
  └─ AsyncMigrationBase.PrimaryKeyExists(tableName, primaryKeyName)
       [src/Umbraco.Infrastructure/Migrations/AsyncMigrationBase.Database.cs, line 147]
       └─ SqlSyntax.DoesPrimaryKeyExist(Context.Database, tableName, primaryKeyName)
            [ISqlSyntaxProvider dispatch → SqlServerSyntaxProvider at runtime]
            └─ SqlServerSyntaxProvider.DoesPrimaryKeyExist(db, tableName, primaryKeyName)
                 [src/Umbraco.Cms.Persistence.SqlServer/Services/SqlServerSyntaxProvider.cs, line 283]
                 └─ db.Fetch<SqlPrimaryKey>($"... name='{tableName}'")  ← INJECTION POINT
```

The `tableName` originates from a `TableDefinition` object controlled by the migration author. A malicious package can supply any string as a table name.

## Validation Strategy

Create a small Umbraco package (a `.nupkg` deployed to a local NuGet feed) that registers a migration with a crafted table name. The package must NOT modify any CMS repository code.

**Step-by-step**:

1. Create a new class library targeting `net10.0` that references `Umbraco.Cms.Core` and `Umbraco.Cms.Infrastructure` as package references.
2. Implement a migration class inheriting `AsyncMigrationBase`. In its `MigrateAsync` body, call `PrimaryKeyExists` with a `tableName` value containing a SQL injection payload, e.g.:
   ```csharp
   string injected = "x' OR '1'='1";
   bool exists = PrimaryKeyExists(injected, "PK_umbracoNode");
   ```
   Also try a payload that causes a deliberate SQL error to confirm execution: `"x'; SELECT 1/0 --"`.
3. Register the migration via a `IComposer` using `builder.WithCollectionBuilder<MigrationPlanCollectionBuilder>()`.
4. Install this package into a local Umbraco 17+ site running against SQL Server LocalDB.
5. Trigger the migration by bumping the migration plan state key so Umbraco re-runs it.
6. Attach SQL Server Profiler (or use Extended Events) to capture the raw SQL sent to the database.

The package does nothing other than call `PrimaryKeyExists` with a controlled string value and log the result. No content is modified.

## Expected Outcome

**If the vulnerability exists**: SQL Server Profiler shows the raw interpolated string reaching the server, e.g.:
```sql
select * from sysobjects where xtype='pk' and  parent_obj in
    (select id from sysobjects where name='x' OR '1'='1')
```
The `OR '1'='1'` clause alters query semantics without raising an error. An error-inducing payload (e.g. `1/0`) should produce a SQL Server exception visible in the Umbraco logs.

**If the vulnerability does NOT exist**: The payload string would be passed as a bound parameter, so injected SQL syntax is treated as a literal string value. No alteration of query semantics occurs. SQL Profiler shows `@P1 = N'x'' OR ''1''=''1'` (escaped literal), not bare SQL tokens.

## Proposed Fix

Replace string interpolation with NPoco's positional parameter syntax, consistent with how every other method in the same class handles parameterisation.

**Before**:
```csharp
public override bool DoesPrimaryKeyExist(IDatabase db, string tableName, string primaryKeyName)
{
    IEnumerable<SqlPrimaryKey>? keys = db.Fetch<SqlPrimaryKey>(
        $"select * from sysobjects where xtype='pk' and  parent_obj in (select id from sysobjects where name='{tableName}')")
        .Where(x => x.Name == primaryKeyName);
    return keys.FirstOrDefault() is not null;
}
```

**After**:
```csharp
public override bool DoesPrimaryKeyExist(IDatabase db, string tableName, string primaryKeyName)
{
    IEnumerable<SqlPrimaryKey>? keys = db.Fetch<SqlPrimaryKey>(
        "select * from sysobjects where xtype='pk' and  parent_obj in (select id from sysobjects where name=@0)",
        tableName)
        .Where(x => x.Name == primaryKeyName);
    return keys.FirstOrDefault() is not null;
}
```

This matches the parameterisation style used by `DoesColumnExist` immediately above it in the same file (`where tbl.[name]=@0 and col.[name]=@1`).

