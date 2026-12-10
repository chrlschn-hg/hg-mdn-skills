# Data Templates (step 6, when a database was chosen)

EF Core data access, shared test fixtures, and one fixture-backed test.  Templates target Postgres.

Placeholders (`<PROJECT>`, `<project>`, `<BACKEND_API_PORT>`, `<GUID>`, ...): see `SKILL.md`.
Versions are a snapshot: replace each with the latest stable at scaffold time.

**No database chosen:** skip this file and remove the rest of the data wiring: the `<PROJECT>.Data`,
`.Data.Tests`, `.Testing`, and `.Testing.Tests` projects (and their `.slnx` entries); the `Add<PROJECT>Data` call in
`Program.cs`, the migration line in `Setup/StartupSetup.cs`, and the `<PROJECT>.Data` reference in the runtime csproj; `AddNpgsqlInstrumentation` and the
Npgsql and EF Core packages in `<PROJECT>.Telemetry` and `Directory.Packages.props`; the Postgres, database, and
LibreDB resources in the AppHost; `postgres` in `mise.toml`; the `Migrations` line in `.csharpierignore`.

Swapping the database flavor:

| Concern | Postgres (template) | Other providers |
|---|---|---|
| EF Core provider | `Npgsql.EntityFrameworkCore.PostgreSQL`, `UseNpgsql` | `Microsoft.EntityFrameworkCore.SqlServer`, `UseSqlServer`, etc. (in `ConfigureDb` only) |
| Aspire hosting | `Aspire.Hosting.PostgreSQL`, `AddPostgres` | `Aspire.Hosting.SqlServer`, `AddSqlServer`, etc. |
| Testcontainers | `Testcontainers.PostgreSql`, `PostgreSqlBuilder` | `Testcontainers.MsSql`, etc. |
| Telemetry | `Npgsql.OpenTelemetry`, `AddNpgsqlInstrumentation` | provider instrumentation package |
| CLI in `mise.toml` | `postgres` (provides `psql`) | `github:microsoft/go-sqlcmd` (`sqlcmd`), `redis` (`redis-cli`), `usql` (universal) |

After creating the projects: add `<PROJECT>.Data` to the runtime (already in the runtime template),
add all three projects to the solution, then create the first migration when the first entity exists:

```shell
dotnet ef migrations add Initial --project src/backend/packages/<PROJECT>.Data
```

The design-time factory means no startup project is needed.  Migrations are applied at app startup
(`Use<PROJECT>DataAsync`, called from `Setup/StartupSetup.cs`); `.csharpierignore` already skips the generated `Migrations` folder.

## Data package

### `src/backend/packages/<PROJECT>.Data/<PROJECT>.Data.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <InternalsVisibleTo Include="<PROJECT>.Data.Tests" />
  </ItemGroup>
  <ItemGroup>
    <PackageReference Include="EFCore.NamingConventions" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Relational" />
    <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" />
    <!-- Required for the EF Core CLI (`dotnet ef migrations add`, etc.) -->
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" />
  </ItemGroup>
</Project>
```

### `src/backend/packages/<PROJECT>.Data/AppDbContext.cs`

```csharp
using Microsoft.EntityFrameworkCore;

namespace <PROJECT>.Data;

/// <summary>
/// The EF Core `DbContext`.  Entity types live in their feature slice's project; each is
/// configured by an `IEntityTypeConfiguration&lt;T&gt;` in `Configurations/` (applied below).
/// Reach entities via `Set&lt;T&gt;()`.
/// </summary>
public class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Picks up every IEntityTypeConfiguration<T> in this assembly.
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}
```

### `src/backend/packages/<PROJECT>.Data/DataSetup.cs`

`Configure<PROJECT>Db` is the one place provider options are set; the runtime, the design-time factory, and the test fixture all call it so the model is built identically.

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace <PROJECT>.Data;

public static class DataSetup
{
    /// <summary>
    /// Name of the Aspire database resource (see `host/AppHost.cs`); Aspire injects the connection
    /// string as `ConnectionStrings:<project>`.
    /// </summary>
    public const string ConnectionStringName = "<project>";

    /// <summary>
    /// Applies the shared EF Core options.  Used by the runtime, the design-time factory, and
    /// the test fixture so all three build the model the same way.
    /// </summary>
    public static DbContextOptionsBuilder Configure<PROJECT>Db(
        this DbContextOptionsBuilder options,
        string connectionString
    ) => options.UseNpgsql(connectionString).UseSnakeCaseNamingConvention();

    extension(IServiceCollection services)
    {
        /// <summary>
        /// Registers <see cref="AppDbContext"/> using the Aspire-provided connection string.
        /// </summary>
        /// <remarks>
        /// The connection string is read when the first context is built, not here: the build-time
        /// OpenAPI generator runs the host with no database and still has to register everything.
        /// A missing string fails at startup, in the migration step (`Use<PROJECT>DataAsync`).
        /// </remarks>
        public IServiceCollection Add<PROJECT>Data(IConfiguration configuration) =>
            services.AddDbContext<AppDbContext>(options =>
                options.Configure<PROJECT>Db(
                    configuration.GetConnectionString(ConnectionStringName)
                        ?? throw new InvalidOperationException(
                            $"Connection string '{ConnectionStringName}' is missing; run the app via Aspire (`mise run up`)."
                        )
                )
            );
    }

    extension(IServiceProvider services)
    {
        /// <summary>
        /// Applies pending EF Core migrations.  Called once at startup after the host is built.
        /// EF Core / Npgsql acquires an internal migration lock, so no custom advisory lock is needed.
        /// </summary>
        public async Task Use<PROJECT>DataAsync()
        {
            using var scope = services.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();

            await db.Database.MigrateAsync();
        }
    }
}
```

### `src/backend/packages/<PROJECT>.Data/DesignTimeDbContextFactory.cs`

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Design;

namespace <PROJECT>.Data;

/// <summary>
/// Lets the EF Core CLI build <see cref="AppDbContext"/> without starting the app:
/// `dotnet ef migrations add Name --project src/backend/packages/<PROJECT>.Data`.
/// </summary>
/// <remarks>
/// Connection string priority: Aspire-injected `ConnectionStrings__<project>`, then a local fallback.
/// Migrations only need the model, so the fallback never has to be reachable.
/// </remarks>
public sealed class DesignTimeDbContextFactory : IDesignTimeDbContextFactory<AppDbContext>
{
    private const string FallbackConnectionString =
        "Host=localhost;Port=5432;Database=<project>;Username=postgres;Password=postgres";

    public AppDbContext CreateDbContext(string[] args)
    {
        var connectionString = Environment.GetEnvironmentVariable(
            $"ConnectionStrings__{DataSetup.ConnectionStringName}"
        ) ?? FallbackConnectionString;

        var options = new DbContextOptionsBuilder<AppDbContext>();
        options.Configure<PROJECT>Db(connectionString);

        return new AppDbContext(options.Options);
    }
}
```

### `src/backend/packages/<PROJECT>.Data/Configurations/README.md`

```markdown
# Entity configurations

One `IEntityTypeConfiguration<T>` per entity; `AppDbContext` applies them automatically.
See the `hg-mdn-backend` skill: `references/data-efcore.md`.
```

## Shared test fixtures

### `src/backend/packages/<PROJECT>.Testing/<PROJECT>.Testing.csproj`

The Zeeq Biome packages and the references to the slices it builds are added with the first entity (the backend skill, `references/zeeq-biome.md`).

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <PackageReference Include="Testcontainers.PostgreSql" />
    <PackageReference Include="TUnit.Core" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\<PROJECT>.Data\<PROJECT>.Data.csproj" />
  </ItemGroup>
</Project>
```

### `src/backend/packages/<PROJECT>.Testing/PgDatabaseFixture.cs`

`SharedType.PerTestSession` is **per test assembly**, not across the whole solution.  With many database test projects, spawning a Testcontainer in each assembly multiplies container boot and schema setup time.  This fixture reuses one shared Postgres server when available (`<PROJECT>_TEST_POSTGRES` in CI, or Aspire's persistent `postgres-test` on `127.0.0.1:5433` locally) and clones a once-created template database per assembly (`CREATE DATABASE ... TEMPLATE ...`, ~15ms).  When neither is running, it falls back to Testcontainers automatically.

```csharp
using <PROJECT>.Data;
using DotNet.Testcontainers.Builders;
using Microsoft.EntityFrameworkCore;
using Npgsql;
using Testcontainers.PostgreSql;
using TUnit.Core.Interfaces;

namespace <PROJECT>.Testing;

/// <summary>
/// One Postgres database per test assembly, backed by a shared server when available
/// (<see cref="EnvVar"/> in CI, or Aspire's <c>postgres-test</c> on port 5433 locally) and
/// Testcontainers otherwise.  Share it with
/// `[ClassDataSource&lt;PgDatabaseFixture&gt;(Shared = SharedType.PerTestSession)]`.
/// </summary>
/// <remarks>
/// Prefer <see cref="PgTransactionalTestBase"/> for per-test rollback isolation.  Use
/// <see cref="CreateDatabaseAsync"/> only when a test genuinely needs multi-connection or
/// host-level isolation (clones the once-created template database in ~15ms instead of
/// re-running migrations or booting another container).
/// </remarks>
public class PgDatabaseFixture : IAsyncInitializer, IAsyncDisposable
{
    public const string EnvVar = "<PROJECT>_TEST_POSTGRES";

    public const string DefaultLocalConnectionString =
        "Host=127.0.0.1;Port=5433;Username=postgres;Password=postgres;Database=postgres";

    private const string TemplateDatabase = "<project>_test_template";
    private const long TemplateLockKey = 73849202;

    private PostgreSqlContainer? _container;
    private DbContextOptions<AppDbContext>? _options;
    private string? _adminConnectionString;
    private string? _connectionString;
    private bool _ownsAssemblyDatabase;
    private int _templateReady;

    public string ConnectionString =>
        _connectionString ?? throw new InvalidOperationException("Fixture not initialized.");

    /// <summary>
    /// Creates a new context against the test database (caller disposes).
    /// </summary>
    public AppDbContext CreateContext() => new(_options!);

    public async Task InitializeAsync()
    {
        var external = await ResolveSharedServerAsync();
        if (!string.IsNullOrWhiteSpace(external))
        {
            // Cap each assembly's pool so concurrent test processes do not exhaust the shared server.
            var csb = new NpgsqlConnectionStringBuilder(external);
            if (csb.MaxPoolSize == 100)
            {
                csb.MaxPoolSize = 16;
            }

            _adminConnectionString = csb.ConnectionString;
            _connectionString = await CreateDatabaseAsync("<project>_asm", csb.MaxPoolSize);
            _ownsAssemblyDatabase = true;
            _options = BuildOptions(_connectionString);
            return;
        }

        _container = new PostgreSqlBuilder("postgres:18")
            .WithPortBinding(5432, true)
            // Postgres 18's init phase logs "ready to accept connections" on a throwaway unix-socket
            // server before restarting; `-h localhost` probes TCP, which only the final server opens.
            .WithWaitStrategy(
                Wait.ForUnixContainer()
                    .UntilCommandIsCompleted("pg_isready", "-h", "localhost", "-p", "5432")
            )
            .WithAutoRemove(true)
            .Build();

        await _container.StartAsync();
        _adminConnectionString = _container.GetConnectionString();
        _connectionString = _adminConnectionString;
        _options = BuildOptions(_connectionString);

        await using var context = CreateContext();
        await context.Database.EnsureCreatedAsync();
    }

    /// <summary>
    /// Clones a fresh database from <see cref="TemplateDatabase"/> in ~15ms for tests that need
    /// database-level isolation (drop it in cleanup with <see cref="DropDatabaseAsync"/>).
    /// </summary>
    public async Task<string> CreateDatabaseAsync(string prefix, int maxPoolSize = 16)
    {
        var databaseName = $"{prefix}_{Guid.NewGuid():N}";
        if (Volatile.Read(ref _templateReady) == 0)
        {
            await WithAdvisoryLockAsync(TemplateLockKey, EnsureTemplateDatabaseAsync);
            Volatile.Write(ref _templateReady, 1);
        }

        await WithAdvisoryLockAsync(
            TemplateLockKey,
            () =>
                ExecuteAdminSqlAsync(
                    $"CREATE DATABASE \"{databaseName}\" TEMPLATE \"{TemplateDatabase}\""
                )
        );

        return WithDatabase(_adminConnectionString!, databaseName, maxPoolSize);
    }

    public async Task DropDatabaseAsync(string databaseConnectionString)
    {
        var database = new NpgsqlConnectionStringBuilder(databaseConnectionString).Database;
        if (string.IsNullOrWhiteSpace(database))
        {
            return;
        }

        using (var conn = new NpgsqlConnection(databaseConnectionString))
        {
            NpgsqlConnection.ClearPool(conn);
        }

        await ExecuteAdminSqlAsync($"DROP DATABASE IF EXISTS \"{database}\" WITH (FORCE)");
    }

    public async ValueTask DisposeAsync()
    {
        if (_ownsAssemblyDatabase && _connectionString is not null)
        {
            await DropDatabaseAsync(_connectionString);
        }

        if (_container is not null)
        {
            await _container.DisposeAsync();
        }

        GC.SuppressFinalize(this);
    }

    private static DbContextOptions<AppDbContext> BuildOptions(string connectionString) =>
        new DbContextOptionsBuilder<AppDbContext>()
            .Configure<PROJECT>Db(connectionString)
            .EnableDetailedErrors()
            .EnableSensitiveDataLogging()
            .Options;

    private static async Task<string?> ResolveSharedServerAsync()
    {
        var configured = Environment.GetEnvironmentVariable(EnvVar);
        if (!string.IsNullOrWhiteSpace(configured))
        {
            return configured;
        }

        var probe = new NpgsqlConnectionStringBuilder(DefaultLocalConnectionString)
        {
            Timeout = 1,
            Pooling = false,
        }.ConnectionString;
        try
        {
            await using var conn = new NpgsqlConnection(probe);
            await conn.OpenAsync();
            return DefaultLocalConnectionString;
        }
        catch
        {
            return null;
        }
    }

    private async Task EnsureTemplateDatabaseAsync()
    {
        await using var conn = new NpgsqlConnection(_adminConnectionString);
        await conn.OpenAsync();
        await using var check = new NpgsqlCommand(
            "SELECT 1 FROM pg_database WHERE datname = @name",
            conn
        );
        check.Parameters.AddWithValue("name", TemplateDatabase);
        if (await check.ExecuteScalarAsync() is not null)
        {
            return;
        }

        await ExecuteAdminSqlAsync($"CREATE DATABASE \"{TemplateDatabase}\"");
        var templateCs = WithDatabase(_adminConnectionString!, TemplateDatabase, maxPoolSize: 4);
        await using (var context = new AppDbContext(BuildOptions(templateCs)))
        {
            await context.Database.EnsureCreatedAsync();
        }

        using var templateConn = new NpgsqlConnection(templateCs);
        NpgsqlConnection.ClearPool(templateConn);
    }

    private async Task WithAdvisoryLockAsync(long key, Func<Task> action)
    {
        await using var conn = new NpgsqlConnection(_adminConnectionString);
        await conn.OpenAsync();
        await using (var lockCmd = new NpgsqlCommand($"SELECT pg_advisory_lock({key})", conn))
        {
            await lockCmd.ExecuteNonQueryAsync();
        }

        try
        {
            await action();
        }
        finally
        {
            await using var unlockCmd = new NpgsqlCommand(
                $"SELECT pg_advisory_unlock({key})",
                conn
            );
            await unlockCmd.ExecuteNonQueryAsync();
        }
    }

    private async Task ExecuteAdminSqlAsync(string sql)
    {
        await using var conn = new NpgsqlConnection(_adminConnectionString);
        await conn.OpenAsync();
        await using var cmd = new NpgsqlCommand(sql, conn);
        await cmd.ExecuteNonQueryAsync();
    }

    private static string WithDatabase(string baseConnectionString, string database, int maxPoolSize)
    {
        var csb = new NpgsqlConnectionStringBuilder(baseConnectionString)
        {
            Database = database,
            MaxPoolSize = maxPoolSize,
        };
        return csb.ConnectionString;
    }
}
```

### `src/backend/packages/<PROJECT>.Testing/PgTransactionalTestBase.cs`

```csharp
using System.Data;
using <PROJECT>.Data;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage;

namespace <PROJECT>.Testing;

/// <summary>
/// Base class for database tests.  Each test gets its own <see cref="AppDbContext"/> inside an
/// explicit transaction that is always rolled back, so nothing a test writes is ever committed.
/// </summary>
public abstract class PgTransactionalTestBase(PgDatabaseFixture postgres)
{
    private IDbContextTransaction? _transaction;

    /// <summary>
    /// The context for the current test; write test bodies against this.
    /// </summary>
    protected AppDbContext _context = postgres.CreateContext();

    /// <remarks>
    /// `RepeatableRead` keeps parallel tests from observing each other's committed rows
    /// between assertions.
    /// </remarks>
    [Before(Test)]
    public async Task Before() =>
        _transaction = await _context.Database.BeginTransactionAsync(IsolationLevel.RepeatableRead);

    [After(Test)]
    public async Task Cleanup()
    {
        if (_transaction is not null)
        {
            await _transaction.RollbackAsync();
            await _transaction.DisposeAsync();
        }

        await _context.DisposeAsync();
    }
}
```

### `src/backend/packages/<PROJECT>.Testing/DateTimeOffsetExtensions.cs`

Apply to the *expected* value when asserting a timestamp that round-tripped through Postgres (microsecond precision; Linux `UtcNow` has 100 ns ticks, so a raw comparison passes on macOS and fails on Linux CI).

```csharp
namespace <PROJECT>.Testing;

/// <summary>
/// Test helpers for timestamps persisted through PostgreSQL.
/// </summary>
public static class DateTimeOffsetExtensions
{
    /// <summary>
    /// Truncates to PostgreSQL `timestamp with time zone` microsecond precision (a .NET tick is
    /// 100 ns), so an equality assertion survives a database round-trip.
    /// </summary>
    public static DateTimeOffset TruncateToPostgresPrecision(this DateTimeOffset value) =>
        new(value.Ticks - (value.Ticks % 10), value.Offset);
}
```

### `src/backend/packages/<PROJECT>.Testing.Tests/<PROJECT>.Testing.Tests.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="TUnit" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\<PROJECT>.Testing\<PROJECT>.Testing.csproj" />
  </ItemGroup>
</Project>
```

### `src/backend/packages/<PROJECT>.Testing.Tests/DateTimeOffsetExtensionsTests.cs`

Test the test helpers.  The Zeeq Biome setup needs no tests here: its blueprints are checked against the database in `<PROJECT>.Data.Tests` (the backend skill, `references/zeeq-biome.md`).

```csharp
namespace <PROJECT>.Testing.Tests;

/// <summary>
/// Tests for the shared test helpers.  Run: dotnet run --project src/backend/packages/<PROJECT>.Testing.Tests
/// </summary>
public sealed class DateTimeOffsetExtensionsTests
{
    private const long MicrosecondAlignedTicks = 638_000_000_000_000_000L;

    [Test]
    [Arguments(0L)]
    [Arguments(1L)]
    [Arguments(9L)]
    public async Task TruncateToPostgresPrecision_SubMicrosecondTicks_ReturnsAlignedTicks(
        long extraTicks
    )
    {
        var value = new DateTimeOffset(MicrosecondAlignedTicks + extraTicks, TimeSpan.Zero);

        var truncated = value.TruncateToPostgresPrecision();

        await truncated.Ticks.Should().BeEqualTo(MicrosecondAlignedTicks);
    }
}
```

## Fixture-backed test

### `src/backend/packages/<PROJECT>.Data.Tests/<PROJECT>.Data.Tests.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="TUnit" />
  </ItemGroup>
  <ItemGroup>
    <ProjectReference Include="..\<PROJECT>.Testing\<PROJECT>.Testing.csproj" />
  </ItemGroup>
</Project>
```

### `src/backend/packages/<PROJECT>.Data.Tests/DatabaseFixtureTests.cs`

Requires Docker.  Run with `dotnet run --project src/backend/packages/<PROJECT>.Data.Tests`.

```csharp
using <PROJECT>.Testing;

namespace <PROJECT>.Data.Tests;

[Property("integration", "true")]
[Property("testcontainer", "true")]
[ClassDataSource<PgDatabaseFixture>(Shared = SharedType.PerTestSession)]
public sealed class DatabaseFixtureTests(PgDatabaseFixture pg) : PgTransactionalTestBase(pg)
{
    [Test]
    public async Task DatabaseFixture_StartedPostgres_Connects()
    {
        var canConnect = await _context.Database.CanConnectAsync();

        await canConnect.Should().BeTrue();
    }
}
```
