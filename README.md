# CommonWpf

A reusable WPF application framework built on .NET 10.

## Requirements

- Windows
- .NET 10 SDK
- Visual Studio 2026 or a compatible editor with WPF/.NET 10 support

## Target frameworks

| Project | Target framework |
|---|---|
| CommonWpf.Client | `net10.0-windows` |
| CommonWpf.Assets | `net10.0-windows` |
| CommonWpf.Mvvm | `net10.0-windows` |
| CommonWpf.Configuration | `net10.0` (inherited) |
| CommonWpf.Logger | `net10.0` (inherited) |
| CommonWpf.Util | `net10.0` (inherited) |

The shared target framework is configured in `Directory.Build.props`.

## Project structure

- `src/1-PresentationLayer/CommonWpf.Client` — WPF application entry point and client integration.
- `src/6-CommonLayer/CommonWpf.Assets` — shared WPF assets and UI resources.
- `src/6-CommonLayer/CommonWpf.Configuration` — configuration models and helpers.
- `src/6-CommonLayer/CommonWpf.Logger` — logging integration.
- `src/6-CommonLayer/CommonWpf.Mvvm` — MVVM and Prism-related infrastructure.
- `src/6-CommonLayer/CommonWpf.Util` — common utilities.

## Build

Run these commands from the repository root on Windows:

```powershell
dotnet --info
dotnet restore
dotnet build
```

To build the WPF application project directly:

```powershell
dotnet build .\\src\\1-PresentationLayer\\CommonWpf.Client\\CommonWpf.Client.csproj
```

## Configuration

The client project includes `appsettings.json` and `appsettings.Development.json` as output files. Keep environment-specific settings in the corresponding configuration file.

## .NET and dependency versions

The repository targets .NET 10. Direct NuGet dependencies have been updated to the latest stable versions compatible with .NET 10. Packages whose current major version targets .NET 11 remain on the latest compatible .NET 10 release line.

Run `dotnet restore` and `dotnet build` on Windows after updating dependencies. UI framework and logging package major-version changes should also be verified against the application's XAML, runtime behavior, and logging configuration.
