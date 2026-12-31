# AutoMocker.NSubstitute Source Generators

See the [documentation index](README.md) for the core API.

AutoMocker.NSubstitute includes built-in source generators that provide compile-time code generation to enhance your testing experience. These generators automatically create boilerplate test code and extension methods, saving you time and reducing repetitive testing code.

## Available Generators

AutoMocker.NSubstitute includes several source generators:

### 1. [Unit Test Generator](SourceGenerators/UnitTestGenerator.md)

Automatically generates constructor null-check tests for your classes.

**Key Features:**
- Generates tests for each nullable constructor parameter
- Supports MSTest, xUnit, NUnit, and TUnit testing frameworks
- Validates `ArgumentNullException` is thrown with correct parameter names
- Provides customization hooks for test setup

**Quick Example:**
```csharp
[TestClass]
[ConstructorTests(TargetType = typeof(MyController))]
public partial class MyControllerTests
{
}
```

[Learn more →](SourceGenerators/UnitTestGenerator.md)

### 2. [Options Extension Generator](SourceGenerators/OptionsExtensionGenerator.md)

Generates `WithOptions<T>()` extension method when `Microsoft.Extensions.Options` is referenced.

**Key Features:**
- Fluent API for configuring options in tests
- Sets up complete options infrastructure (`IOptionsMonitor`, `IOptionsSnapshot`, etc.)
- Simplifies testing of classes that depend on `IOptions<T>`

**Quick Example:**
```csharp
mocker.WithOptions<MySettings>(options =>
{
    options.Number = 42;
    options.Required = "test value";
});
```

[Learn more →](SourceGenerators/OptionsExtensionGenerator.md)

### 3. [Fake Logging Extension Generator](SourceGenerators/FakeLoggingExtensionGenerator.md)

Generates `WithFakeLogging()` extension method when `Microsoft.Extensions.Diagnostics.Testing` is referenced.

**Key Features:**
- Captures log messages for verification
- Uses Microsoft's official testing helpers
- Enables logging behavior validation in tests

**Quick Example:**
```csharp
mocker.WithFakeLogging();
var provider = mocker.Get<FakeLoggerProvider>();

// ... perform actions ...

var logs = provider.Collector.GetSnapshot();
Assert.IsTrue(logs.Any(log => log.Message == "Expected message"));
```

[Learn more →](SourceGenerators/FakeLoggingExtensionGenerator.md)

### 4. [Application Insights Extension Generator](SourceGenerators/ApplicationInsightsExtensionGenerator.md)

Generates `WithApplicationInsights()` and related extension methods when `Microsoft.ApplicationInsights` is referenced. Supports both 2.x and 3.x versions of Application Insights.

**Key Features:**
- **Application Insights 2.x**: Uses a `FakeTelemetryChannel` with `GetSentTelemetry()` to capture `ITelemetry` items
- **Application Insights 3.x**: Uses OpenTelemetry in-memory exporters with `GetApplicationInsightsLogRecords()`, `GetApplicationInsightsMetrics()`, and `GetApplicationInsightsActivities()`

**Quick Example (3.x):**
```csharp
mocker.WithApplicationInsights();
var service = mocker.CreateInstance<MyService>();
service.DoWork();

var logRecords = mocker.GetApplicationInsightsLogRecords();
Assert.HasCount(2, logRecords);
```

[Learn more →](SourceGenerators/ApplicationInsightsExtensionGenerator.md)

### 5. [Keyed Services Extension Generator](SourceGenerators/KeyedServicesExtensionGenerator.md)

Generates `WithKeyedService<T>()` extension methods when `Microsoft.Extensions.DependencyInjection` is referenced.

**Key Features:**
- Enables testing of keyed services via `IKeyedServiceProvider`
- Supports `[FromKeyedServices]` attribute resolution
- Provides both eager and lazy service registration
- Integrates seamlessly with dependency injection

**Quick Example:**
```csharp
mocker.WithKeyedService(Substitute.For<IEmailSender>(), "primary");
mocker.WithKeyedService<ICache, RedisCache>("cache");

var service = mocker.CreateInstance<MyService>();
// Keyed services are automatically resolved
```

[Learn more →](SourceGenerators/KeyedServicesExtensionGenerator.md)

### 6. [Meter Factory Extension Generator](SourceGenerators/MeterFactoryExtensionGenerator.md)

Generates `WithMeterFactory()` extension method when `System.Diagnostics.DiagnosticSource` 10.0+ is referenced.

**Key Features:**
- Provides a real `IMeterFactory` implementation for metrics testing
- Forwards `Create(MeterOptions)` directly to `new Meter(options)`
- Tracks and disposes created meters on cleanup

**Quick Example:**
```csharp
mocker.WithMeterFactory();
var service = mocker.CreateInstance<MetricsService>();
// IMeterFactory is automatically resolved with a working implementation
```

[Learn more →](SourceGenerators/MeterFactoryExtensionGenerator.md)

### 7. [Fake Time Provider Extension Generator](SourceGenerators/FakeTimeProviderExtensionGenerator.md)

Generates `WithFakeTimeProvider()` and `WithFakeTimeProvider(DateTimeOffset)` when `Microsoft.Extensions.TimeProvider.Testing` is referenced, using Microsoft's `FakeTimeProvider`. `WithSystemTimeProvider()` is generated independently when `System.TimeProvider` is available from the .NET 8+ BCL or `Microsoft.Bcl.TimeProvider`. All return the same `AutoMocker` for fluent chaining.

**Key Features:**
- Provides a `FakeTimeProvider` for deterministic time-based testing
- Registers as both `TimeProvider` (for injection) and `FakeTimeProvider` (for test control)
- Allows advancing time with `Advance()` and `SetUtcNow()`

**Quick Example:**
```csharp
mocker.WithFakeTimeProvider(new DateTimeOffset(2025, 1, 1, 0, 0, 0, TimeSpan.Zero));
var fakeTime = mocker.Get<FakeTimeProvider>();

var service = mocker.CreateInstance<MyTimeSensitiveService>();
fakeTime.Advance(TimeSpan.FromHours(1));
// Verify behavior at specific time
```

[Learn more →](SourceGenerators/FakeTimeProviderExtensionGenerator.md)

### 8. [HTTP Client Factory Extension Generator](SourceGenerators/HttpClientFactoryExtensionGenerator.md)

Generates `WithHttpClientFactory()` extension method when `Microsoft.Extensions.Http` is referenced.

**Key Features:**
- Provides a testable `IHttpClientFactory` implementation
- Caches one `HttpClient` per client name — the same name returns the same instance, different names return distinct instances
- All named clients share the same testable handler used by `HttpClientResolver`, so existing `SetupHttp*`/`VerifyHttp*` helpers apply

**Quick Example:**
```csharp
mocker.WithHttpClientFactory();
var factory = mocker.Get<IHttpClientFactory>();
var client = factory.CreateClient("catalog");
// IHttpClientFactory is automatically resolved with testable clients
```

[Learn more →](SourceGenerators/HttpClientFactoryExtensionGenerator.md)

### 9. [HTTP Context Extension Generator](SourceGenerators/HttpContextExtensionGenerator.md)

Generates `WithHttpContext()` when ASP.NET Core's HTTP context types are available. It shares one context between direct injection and `IHttpContextFactory`, and can use a preconfigured context or set the current user.

```csharp
mocker.WithHttpContext(user: testUser);
var context = mocker.Get<HttpContext>();
```

The `AMA0006` analyzer suggests this extension for direct HTTP context registrations.

## Analyzer: Unnecessary Test Double Registration (AMA0003)

The informational diagnostic `AMA0003` flags `Use` calls that register a plain,
unconfigured substitute or re-register a substitute returned by the same AutoMocker.
AutoMocker creates substitutes on demand and retains the substitutes returned by
`GetSubstitute`.
Class targets, including abstract classes, are excluded even when retrieved with
`GetSubstitute`; the diagnostic still applies to interface targets.

```csharp
// Unnecessary registrations:
mocker.Use(Substitute.For<IService>());
mocker.Use(mocker.GetSubstitute<IService>());

// Create and register a fresh substitute in one call instead:
var freshService = mocker.WithSubstitute<IService>();
freshService.GetValue().Returns(42);

// Or retrieve the existing substitute without re-registering it:
var service = mocker.GetSubstitute<IService>();
service.GetValue().Returns(42);
// No mocker.Use(service) is needed, even after configuration.
```

Direct registrations suggest `WithSubstitute<T>()`, which creates and registers a
fresh substitute. For substitutes already returned by `GetSubstitute`, remove the
redundant `Use` instead of creating a replacement.

The analyzer also recognizes simple local variables and the
`Use(typeof(T), instance)` overload. It preserves substitutes with constructor
arguments, partial substitutes, and multi-interface substitutes. For separately
created substitutes stored in locals, it skips the diagnostic if the local is
used elsewhere, including later configuration, verification, or sharing with
other code. Re-registration diagnostics require the same container and service
type; property or method receivers, reassigned locals, and intervening container
accesses are conservatively skipped.

Suppress the diagnostic with `dotnet_diagnostic.AMA0003.severity = none` in an
`.editorconfig`.

## Important: Generated Classes Are Internal Partials

Most extension classes created by these source generators are **internal partial classes**. The HTTP client factory extension class is public. For example, the Keyed Services generator produces:

```csharp
internal static partial class AutoMockerKeyedServicesExtensions
{
    // Generated extension methods...
}
```

### Ambiguous Reference Issues with Multiple Test Projects

This design can cause **ambiguous method call errors** when multiple test projects reference each other and both have the source generators enabled. Since each project generates its own internal partial class with the same name and methods, projects that share visibility (e.g., via `InternalsVisibleTo` or project references) may see duplicate definitions.

**Example error:**
```
The call is ambiguous between the following methods or properties:
'NSubstitute.AutoMock.AutoMockerKeyedServicesExtensions.WithKeyedService(...)' and
'NSubstitute.AutoMock.AutoMockerKeyedServicesExtensions.WithKeyedService(...)'
```

This commonly occurs when:
- An integration test project references a unit test project
- `InternalsVisibleTo` is used between test projects
- Both projects reference `AutoMocker.NSubstitute` and the same packages that trigger generators (e.g., `Microsoft.Extensions.DependencyInjection.Abstractions`)

**Solution:** Disable the source generator in one of the projects (see [Disabling Source Generators](#disabling-source-generators) below).

## Disabling Source Generators

Each source generator can be individually disabled using MSBuild properties in your project's `.csproj` file:

| Generator | MSBuild Property |
|-----------|-----------------|
| Options Extension | `EnableAutoMockerNSubstituteOptionsGenerator` |
| Keyed Services Extension | `EnableAutoMockerNSubstituteKeyedServicesGenerator` |
| Fake Logging Extension | `EnableAutoMockerNSubstituteFakeLoggingGenerator` |
| Application Insights Extension | `EnableAutoMockerNSubstituteApplicationInsightsGenerator` |
| Meter Factory Extension | `EnableAutoMockerNSubstituteMeterFactoryGenerator` |
| Fake Time Provider Extension | `EnableAutoMockerNSubstituteFakeTimeProviderGenerator` |
| HTTP Client Factory Extension | `EnableAutoMockerNSubstituteHttpClientFactoryGenerator` |
| HTTP Context Extension | `EnableAutoMockerNSubstituteHttpContextGenerator` |

**Example: Disabling a generator**
```xml
<PropertyGroup>
  <!-- Disable the Keyed Services generator -->
  <EnableAutoMockerNSubstituteKeyedServicesGenerator>false</EnableAutoMockerNSubstituteKeyedServicesGenerator>
</PropertyGroup>
```

**Example: Disabling multiple generators**
```xml
<PropertyGroup>
  <EnableAutoMockerNSubstituteKeyedServicesGenerator>false</EnableAutoMockerNSubstituteKeyedServicesGenerator>
  <EnableAutoMockerNSubstituteOptionsGenerator>false</EnableAutoMockerNSubstituteOptionsGenerator>
</PropertyGroup>
```

## Tips and Best Practices

### Review Generated Code

To see the generated code, enable source generators output in your `.csproj`:

```xml
<PropertyGroup>
  <EmitCompilerGeneratedFiles>true</EmitCompilerGeneratedFiles>
  <CompilerGeneratedFilesOutputPath>$(BaseIntermediateOutputPath)Generated</CompilerGeneratedFilesOutputPath>
</PropertyGroup>
```

## See Also

- [Project README](../README.md)
- [Moq.AutoMocker Source Generators](https://github.com/moq/Moq.AutoMocker/blob/master/docs/SourceGenerators.md) — the project these generators were ported from
