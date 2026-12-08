# LightConsole

A boilerplate .NET 11 console app with Dependency Injection, Configuration and Serilog, built on `Microsoft.Extensions.Hosting`.

## Features

- **Generic Host**: `Host.CreateHostBuilder(args)` (`HostBuilder.cs`) sets up configuration, DI and logging, the same way as ASP.NET Core.
- **Dependency Injection**
  - Manual registration in `DependencyInjection.cs` (`AddServices`).
  - Automatic registration: every class that implements `Abstracts/IService` is registered as **Scoped**. If it has an interface named `I{ClassName}`, it is registered by that interface; otherwise it is registered by the class itself.
- **Configuration**: loaded in this order (later sources override earlier ones):
  1. `appsettings.json`
  2. `appsettings.{ASPNETCORE_ENVIRONMENT}.json` (defaults to `Staging`)
  3. Every `*.json` file in the `Configurations/` folder (for example `mail.json`)
  4. Environment variables
- **Logging**: Serilog through the `Lightsoft.Serilog` package (`host.ConfigureSerilog()`).

## Project layout

```
src/LightConsole
├── Abstracts/        IService: marker interface for automatic DI registration
├── Configurations/   extra *.json config files, loaded automatically
├── Extensions/       AutoAddServices()
├── Features/         use cases (ViewData, ViewDateTime)
├── Services/         shared services (DateTimeService, ConfigurationService)
├── HostBuilder.cs    builds the Host and Configuration
├── DependencyInjection.cs
└── Program.cs        entry point
```

## Requirements

- .NET 11 SDK

## Run

```bash
dotnet run --project src/LightConsole
```

To change the environment, set `ASPNETCORE_ENVIRONMENT` (for example `Live` or `Staging`) before running.

## Add a new service

```csharp
public interface IMyFeature : IService { Task Run(); }

public class MyFeature(IDateTimeService dateTime) : IMyFeature
{
    public Task Run() { /* ... */ return Task.CompletedTask; }
}
```

There is no need to register it by hand. Resolve it in `Program.cs`:

```csharp
await serviceProvider.GetRequiredService<IMyFeature>().Run();
```
