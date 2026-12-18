# <img src="https://raw.githubusercontent.com/Keboo/AutoMocker.NSubstitute/main/AutoMocker.NSubstitute/NuGetIcon.png" alt="NuGet" width="32" height="32" /> AutoMocker.NSubstitute

[![NuGet](https://img.shields.io/nuget/v/AutoMocker.NSubstitute.svg?logo=nuget)](https://www.nuget.org/packages/AutoMocker.NSubstitute)

An auto-mocking container for [NSubstitute](https://nsubstitute.github.io/) — the NSubstitute flavor of [Moq.AutoMocker](https://github.com/moq/Moq.AutoMocker).

Construct the class under test and let the container automatically generate substitutes for any dependencies you have not explicitly supplied.

## Installation

```
dotnet add package AutoMocker.NSubstitute
```

The library types live in the `NSubstitute.AutoMock` namespace.

### Compatibility

The package targets .NET Standard 2.0 and supports NSubstitute 5.3.0 and 6.x.
The bundled analyzers require Roslyn 5.3 or later, including compatible .NET 10 SDKs.
Building this repository and running its tests requires the .NET 11 SDK; all test projects target `net11.0`.

Dependency restore audits direct and transitive packages at every severity level and fails on known vulnerabilities
or unavailable audit data. The centrally pinned dependencies must be updated together when their minimum versions change.

## Usage

```csharp
var mocker = new AutoMocker();

// Creates CarFactory with substitutes for all constructor dependencies
CarFactory carFactory = mocker.CreateInstance<CarFactory>();

// Configure a dependency using regular NSubstitute syntax
mocker.GetSubstitute<IEngineProvider>()
    .GetEngine()
    .Returns(new Engine());

// Provide explicit instances when needed
mocker.Use<IColorPicker>(new RedColorPicker());

Car car = carFactory.Create();

// Verify using regular NSubstitute syntax
mocker.GetSubstitute<IEngineProvider>().Received(1).GetEngine();
```

NSubstitute has no `Mock<T>` wrapper, behaviors, or setup expressions, so this package intentionally omits the Moq-specific APIs
(`Setup`, `Verify`, `MockBehavior`, `DefaultValue`, etc.). Configure and verify substitutes directly using standard NSubstitute syntax
on the objects returned from `GetSubstitute<T>()`.

## HttpClient support

Classes that depend on `HttpClient` are automatically resolved with a substituted `HttpMessageHandler`, returning HTTP 200 OK by default. Verb-specific helpers make setup and verification concise, with matching by URL substring, predicate, or asynchronous predicate (`Func<HttpRequestMessage, Task<bool>>`):

```csharp
mocker.SetupHttpGet("/users")
    .ReturnsHttpResponse(HttpStatusCode.OK, """{"users": []}""");

var service = mocker.CreateInstance<UserService>();
var response = await service.GetUsersAsync();

mocker.VerifyHttpGet("/users", requiredNumberOfCalls: 1);
```

## Documentation

For more detailed documentation, including information about the built-in source generators that can automatically generate test boilerplate code, see the [docs folder](docs/).

- [Public API documentation](docs/README.md) - Concise reference with examples and overloads grouped by method
- [AutoMocker](docs/AutoMocker.md)
- [Resolvers and contexts](docs/Resolvers.md)
- [Diagnostics and constructor tests](docs/Diagnostics.md)
- [HttpClient support](docs/HttpClient.md) - Substitute HTTP dependencies with fluent setup and verification
- [Source generators](docs/SourceGenerators.md) - Learn about automatic code generation for constructor tests, options configuration, logging, and more
