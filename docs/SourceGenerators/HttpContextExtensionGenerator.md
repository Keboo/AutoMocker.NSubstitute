# HTTP Context Extension Generator

When ASP.NET Core's HTTP context types are available, this generator adds fluent `WithHttpContext` extensions to `AutoMocker` in the `NSubstitute.AutoMock` namespace. Call an extension before resolving the subject under test.

## Features

- Creates one `DefaultHttpContext` per setup, or uses the exact `HttpContext` you supply.
- Shares that instance between direct `HttpContext` injection and calls to `IHttpContextFactory.Create`.
- Optionally sets `HttpContext.User` to a supplied `ClaimsPrincipal`.

## Usage

```csharp
using Microsoft.AspNetCore.Http;
using NSubstitute.AutoMock;

var mocker = new AutoMocker().WithHttpContext();
var context = mocker.Get<HttpContext>();
```

### Set the current user

```csharp
mocker.WithHttpContext(user: testUser);
```

### Supply a configured context

```csharp
var context = new DefaultHttpContext();
context.Request.Path = "/orders";
mocker.WithHttpContext(context);
```

Omit `user` to preserve the supplied context's existing user, or pass `user: testUser` to replace it.

## Generated Extension Methods

```csharp
// Creates a new DefaultHttpContext.
public static AutoMocker WithHttpContext(this AutoMocker mocker, ClaimsPrincipal? user = null);

// Registers an existing HttpContext.
public static AutoMocker WithHttpContext(this AutoMocker mocker, HttpContext httpContext, ClaimsPrincipal? user = null);
```

## How It Works

Both overloads register the context as `HttpContext` and also as `DefaultHttpContext` when applicable. The registered `IHttpContextFactory` always returns that same instance. Its `Create` method does not replace the context's existing features with the supplied feature collection, and its `Dispose` method does not reset the shared context.

## Disabling the Generator

```xml
<PropertyGroup>
  <EnableAutoMockerNSubstituteHttpContextGenerator>false</EnableAutoMockerNSubstituteHttpContextGenerator>
</PropertyGroup>
```

If the extension is missing, verify that the test project references ASP.NET Core (for example, via `<FrameworkReference Include="Microsoft.AspNetCore.App" />`), that the generator is enabled, and that `NSubstitute.AutoMock` is in scope.

## Analyzer: AMA0006

This informational diagnostic flags direct `AutoMocker.Use` instance registrations and `AutoMocker.With` calls that register `HttpContext` or `DefaultHttpContext`. It only reports when `WithHttpContext` is available. Replace `mocker.Use<HttpContext>(context)` with `mocker.WithHttpContext(context)` to preserve the instance and make it available via the factory as well.

Suppress the rule with `dotnet_diagnostic.AMA0006.severity = none` in `.editorconfig`.
