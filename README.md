# Forge.Security.Jwt.Service.Storage.SqlServer

**Persistent JWT refresh token storage for .NET — powered by SQL Server and Entity Framework Core.**

[![NuGet](https://img.shields.io/nuget/v/Forge.Security.Jwt.Service.Storage.SqlServer?logo=nuget)](https://www.nuget.org/packages/Forge.Security.Jwt.Service.Storage.SqlServer)
[![NuGet Downloads](https://img.shields.io/nuget/dt/Forge.Security.Jwt.Service.Storage.SqlServer?logo=nuget)](https://www.nuget.org/packages/Forge.Security.Jwt.Service.Storage.SqlServer)
[![GitHub Stars](https://img.shields.io/github/stars/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer?logo=github)](https://github.com/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer/stargazers)
[![.NET](https://img.shields.io/badge/.NET-8%20%7C%209%20%7C%2010%20%7C%2011-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![C%23](https://img.shields.io/badge/C%23-512BD4)](https://learn.microsoft.com/dotnet/csharp/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?logo=dotnet)](https://learn.microsoft.com/aspnet/core/)
[![EF Core](https://img.shields.io/badge/Entity%20Framework%20Core-512BD4)](https://learn.microsoft.com/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927)](https://www.microsoft.com/sql-server/)
[![JWT](https://img.shields.io/badge/JWT-Authentication-000000?logo=jsonwebtokens)](https://jwt.io/)
[![License: MIT](https://img.shields.io/github/license/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer)](https://github.com/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer/blob/main/LICENSE)

Forge.Security.Jwt.Service.Storage.SqlServer is a server-side storage provider for [Forge.Security.Jwt.Service](https://github.com/JZO001/Forge.Security.Jwt.Service). It persists JWT refresh tokens in Microsoft SQL Server using Entity Framework Core and integrates with the Forge JWT authentication and authorization ecosystem through .NET dependency injection.

## Features

- Persistent, database-backed JWT refresh token storage.
- Microsoft SQL Server integration through Entity Framework Core.
- Replaces the default `IStorage<JwtRefreshToken>` registration with a SQL Server-backed implementation.
- Simple registration through `AddForgeJwtServiceSqlServerStorage`.
- Automatic database migrations when the storage options are initialized.
- SQL Server transient-failure retries configured through EF Core.
- System.Text.Json serialization provider integration.
- Multi-targeted project for .NET 8, 9, 10 and 11 (`net8.0`, `net9.0`, `net10.0`, `net11.0`). Check the selected NuGet release for its available target frameworks.

## Installing

Install the package using the .NET CLI:

```bash
dotnet add package Forge.Security.Jwt.Service.Storage.SqlServer
```

Alternatively, add the following reference to your `.csproj` file, replacing `x.x.x` with the desired package version:

```xml
<PackageReference Include="Forge.Security.Jwt.Service.Storage.SqlServer" Version="x.x.x" />
```

You can also install the package using the built-in NuGet Package Manager in Visual Studio.

[View the package on NuGet](https://www.nuget.org/packages/Forge.Security.Jwt.Service.Storage.SqlServer).

## Setup

This provider extends the Forge JWT server authentication library. Make sure [Forge.Security.Jwt.Service](https://github.com/JZO001/Forge.Security.Jwt.Service) is installed and configured in your ASP.NET Core application.

### 1. Configure the connection string

Add a SQL Server connection string to your `appsettings.json` file:

```json
{
  "ConnectionStrings": {
    "ServiceStorageConnection": "Server=localhost;Database=ForgeJwtStorage;Integrated Security=True;Encrypt=True;TrustServerCertificate=False;"
  }
}
```

Adjust the server, database and authentication settings for your environment. The example uses Windows integrated authentication and requires a trusted SQL Server TLS certificate. Do not commit database passwords to source control; use environment variables, .NET user secrets or a secret manager as appropriate.

### 2. Register the storage provider

#### Modern ASP.NET Core (`Program.cs`)

Add the following registrations to your existing application setup:

```csharp
// Register Forge JWT server authentication first.
builder.Services.AddForgeJwtServerAuthenticationCore(builder.Configuration);

// Then replace the default refresh token storage with SQL Server storage.
builder.Services.AddForgeJwtServiceSqlServerStorage(config =>
{
    config.ConnectionString = builder.Configuration
        .GetConnectionString("ServiceStorageConnection")
        ?? throw new InvalidOperationException("Missing ServiceStorageConnection.");
});
```

Import `Forge.Security.Jwt.Service.Storage.SqlServer` and the namespace required by your existing Forge JWT server authentication setup.

#### Traditional ASP.NET Core (`Startup.cs`)

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Existing initialization steps.
    services.AddForgeJwtServerAuthenticationCore(Configuration);

    services.AddForgeJwtServiceSqlServerStorage(config =>
    {
        config.ConnectionString = Configuration
            .GetConnectionString("ServiceStorageConnection")
            ?? throw new InvalidOperationException("Missing ServiceStorageConnection.");
    });
}
```

> **Important:** Register the SQL Server storage provider **after** `AddForgeJwtServerAuthenticationCore`, so that it replaces the default refresh token storage registration.

The provider applies EF Core database migrations when its options are initialized. Ensure SQL Server is reachable and that the configured database identity has the permissions required to apply these migrations. Review migration permissions and deployment practices before using the provider in production.

## Related Projects

| Project | Description |
| --- | --- |
| [Forge.Security.Jwt.Service](https://github.com/JZO001/Forge.Security.Jwt.Service) | Server-side JWT authentication and authorization. |
| [Forge.Security.Jwt.Shared](https://github.com/JZO001/Forge.Security.Jwt.Shared) | Shared JWT models and abstractions. |
| [Forge.Security.Jwt.Client](https://github.com/JZO001/Forge.Security.Jwt.Client) | Client-side JWT authentication integration. |
| [Forge.Security.Jwt.Client.Storage.Browser](https://github.com/JZO001/Forge.Security.Jwt.Client.Storage.Browser) | Browser-based JWT client token storage. |
| [Forge.Wasm.BrowserStorages](https://github.com/JZO001/Forge.Wasm.BrowserStorages) | Browser storage integration for .NET WebAssembly applications. |
| [Forge.Wasm.BrowserStorages.NewtonSoft.Json](https://github.com/JZO001/Forge.Wasm.BrowserStorages.NewtonSoft.Json) | Newtonsoft.Json integration for Forge browser storage. |
| [Forge.Yoda](https://github.com/JZO001/Forge.Yoda) | Related Forge project. |

## Support the Project

**Forge.Security.Jwt.Service.Storage.SqlServer** is developed and maintained independently and provided free of charge.

If this library saves you development time, helps your business, or makes your daily work easier, please consider giving the repository a ⭐ on GitHub.

- ⭐ [Star the repository on GitHub](https://github.com/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer)
- 💬 Share your feedback and experiences
- 🐛 [Report bugs and suggest improvements](https://github.com/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer/issues)
- 📢 Recommend the library to other developers
- ☕ Consider sponsoring its continued development using the Sponsor option on GitHub

Even a simple GitHub star is a meaningful way to say thank you.

**Open source is free to use, but it is not free to create and maintain.**

## License

This project is licensed under the [MIT License](https://github.com/JZO001/Forge.Security.Jwt.Service.Storage.SqlServer/blob/main/LICENSE).

## Keywords

JWT, JSON Web Token, JWT authentication, authentication, authorization, refresh token, refresh token storage, token persistence, server-side token storage, Microsoft SQL Server, MSSQL, Entity Framework Core, EF Core, ASP.NET Core, .NET, .NET 8, .NET 9, .NET 10, .NET 11, C#, dependency injection, storage provider, database migrations, Forge.
