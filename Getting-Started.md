This page walks you through installing and using the **YA-RP-UI** NuGet package for the first time.

## Requirements

- .NET 10 SDK (`net10.0` target)
- An ASP.NET Core app to host the UI in (for the quickest start: a plain `WebApplication`)
- Internet access only for installing the package — at runtime the UI works fully offline (all client-side libraries are vendored)

## 1. Install the package

```bash
dotnet add package YA-RP-UI
```

or in the `.csproj`:

```xml
<PackageReference Include="YA-RP-UI" Version="0.1.1" />
```

The package pulls in `Yarp.ReverseProxy` 2.3.0 automatically. All public entry points are extension methods on `WebApplicationBuilder` / `IApplicationBuilder` / `IEndpointRouteBuilder` in the standard `Microsoft.Extensions.DependencyInjection` / `Microsoft.AspNetCore.Builder` namespaces, so no extra `using` directives are usually needed.

## 2. Wire it up

Minimal `Program.cs` (this is the *embedded* mode — see [[Hosting-Modes]] for all modes):

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.AddYarpUi();               // proxy config, services, auth, Razor Pages

var app = builder.Build();

app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.UseYarpUiRequestLogging();     // records proxied requests for the Logs page
app.MapYarpUi();                   // the UI pages + /api/yarp/*
app.MapReverseProxy();             // the proxy itself (public)

app.Run();
```

Middleware order matters: `UseYarpUiRequestLogging()` must come after `UseRouting()`/`UseAuthorization()` so it can see which route/cluster/destination the proxy picked, and `MapReverseProxy()` is what actually serves proxied traffic.

## 3. Seed some routes

Put a standard YARP `ReverseProxy` section in `appsettings.json` — this is the seed configuration the UI starts from:

```json
{
  "YarpUi": {
    "Auth": {
      "Username": "admin",
      "Password": "yarp-admin"
    }
  },
  "ReverseProxy": {
    "Routes": {
      "example-route": {
        "ClusterId": "example-cluster",
        "Order": 1,
        "Match": { "Path": "/example/{**catch-all}" },
        "Transforms": [
          { "PathRemovePrefix": "/example" }
        ]
      }
    },
    "Clusters": {
      "example-cluster": {
        "LoadBalancingPolicy": "RoundRobin",
        "Destinations": {
          "example": { "Address": "https://example.com/" }
        }
      }
    }
  }
}
```

## 4. Run and sign in

```bash
dotnet run
```

Open the app in a browser. You'll be redirected to `/login`. The default credentials of the shipped seed are:

| Setting | Value |
| --- | --- |
| Username | `admin` |
| Password | `yarp-admin` |

**Change them** — both values come from `appsettings.json` under `YarpUi:Auth`. If `YarpUi:Auth` is missing, sign-in is disabled and the login page tells you so.

## 5. Use the UI

- **Route map (`/`)** — your routes, clusters and destinations as an interactive graph. Click a node to trace and inspect the full chain; type in the search box to highlight matching nodes.
- **Editor (`/editor`)** — create/edit/delete routes, clusters and destinations. **Save** validates with YARP's own config validator, applies the new configuration to the running proxy *without a restart*, and persists it (see [[Configuration]] for where).
- **Logs (`/logs`)** — send a request through the proxy, e.g. `curl http://localhost:5080/example/`, and watch it appear with method, path, status code, duration and the destination YARP chose. Only proxied requests are logged; UI/API requests are excluded. The last 1000 requests are kept in memory and lost on restart.

## Where to go next

- [[Hosting-Modes]] — standalone executable, embedding in your app, or attaching to an app that already uses YARP
- [[Configuration]] — every setting, how configuration files are resolved, backups and reset
- [[REST-API]] — drive the UI's backend from scripts
- [[Docker]] — volume-backed deployment
