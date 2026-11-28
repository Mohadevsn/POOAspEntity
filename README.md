# POOAspEntity

Two .NET 11 exercises:

| Folder | What it is |
|---|---|
| `PizzaStore/` | ASP.NET Core minimal API + EF Core (SQLite) with Swagger |
| `Phoneword/` | .NET MAUI app that turns letters in a phone number into digits |

## Prerequisites (Windows)

- Windows 10 1809+ or Windows 11
- **Visual Studio 2026** with the workloads *ASP.NET and web development* and *.NET Multi-platform App UI development*
  — or the **.NET 11 SDK** plus `dotnet workload install maui`

## PizzaStore

```powershell
cd PizzaStore
dotnet run
```

- API: http://localhost:5186
- Swagger UI: http://localhost:5186/swagger
- `Pizzas.db` is created automatically from `Migrations/` on first start (no `dotnet ef` needed).

## Phoneword

In Visual Studio: open `Phoneword\Phoneword.csproj`, choose **Windows Machine** as the target, press F5.

From the command line:

```powershell
cd Phoneword
dotnet build -t:Run -f net11.0-windows10.0.19041.0
```

Note: **Translate** works on Windows, but **Call** only shows a "not supported" message —
Windows has no phone dialer. Use an Android emulator/device to test calling.
