# CommonWpf

基于 .NET 10 构建的可复用 WPF 应用程序框架。

## 环境要求

- Windows
- .NET 10 SDK
- Visual Studio 2026，或支持 WPF 和 .NET 10 的兼容编辑器

## 目标框架

| 项目 | 目标框架 |
|---|---|
| CommonWpf.Client | `net10.0-windows` |
| CommonWpf.Assets | `net10.0-windows` |
| CommonWpf.Mvvm | `net10.0-windows` |
| CommonWpf.Configuration | `net10.0`（继承公共配置） |
| CommonWpf.Logger | `net10.0`（继承公共配置） |
| CommonWpf.Util | `net10.0`（继承公共配置） |

公共目标框架配置在仓库根目录的 `Directory.Build.props` 文件中。

## 项目结构

- `src/1-PresentationLayer/CommonWpf.Client`：WPF 应用程序入口及客户端集成。
- `src/6-CommonLayer/CommonWpf.Assets`：共享 WPF 资源和 UI 资源。
- `src/6-CommonLayer/CommonWpf.Configuration`：配置模型及辅助功能。
- `src/6-CommonLayer/CommonWpf.Logger`：日志集成。
- `src/6-CommonLayer/CommonWpf.Mvvm`：MVVM 和 Prism 相关基础设施。
- `src/6-CommonLayer/CommonWpf.Util`：通用工具类。

## 构建项目

请在 Windows 环境下，从仓库根目录执行以下命令：

```powershell
dotnet --info
dotnet restore
dotnet build
```

如需单独构建 WPF 客户端项目：

```powershell
dotnet build .\\src\\1-PresentationLayer\\CommonWpf.Client\\CommonWpf.Client.csproj
```

## 配置说明

客户端项目会将 `appsettings.json` 和 `appsettings.Development.json` 作为输出文件。请将不同运行环境对应的配置放在相应文件中。

## .NET 版本升级说明

当前项目目标框架为 .NET 10。本次目标框架迁移保留了现有 NuGet 包版本；NuGet 包升级以及运行时、构建兼容性应另行验证。
