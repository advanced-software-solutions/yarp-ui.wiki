The **YA-RP-UI** package can be hosted three ways. All modes use the same settings (`YarpUi:Auth` credentials, `YarpUi:DataDirectory`) and the same UI.

| Mode | Entry point | Who owns the proxy config | Use when |
| --- | --- | --- | --- |
| **Standalone** | run the `YARPUI.Host` project | YARP UI | you want a ready-made reverse proxy with a UI |
| **Embedded** | `builder.AddYarpUi()` | YARP UI | you add the proxy + UI to a plain ASP.NET Core app |
| **Attach** | `builder.AttachYarpUi()` | *your app* | your app already configures YARP (`LoadFromConfig`, custom providers, transforms) |

## 1. Standalone executable

`YARPUI.Host` (in the repository) is a thin host that runs the proxy and the management UI in a single app:

```bash
git clone https://github.com/advanced-software-solutions/yarp-ui.git
cd yarp-ui/AdvancedSoftwareProjects/YARPUI.Host
dotnet run
```

The UI is served on **http://localhost:5080**. The shipped `appsettings.json` seeds three demo routes:

| Route | Methods | Forwards to |
| --- | --- | --- |
| `/echo/{**catch-all}` | any | `https://postman-echo.com/` (prefix removed) |
| `/echo-post/{**catch-all}` | POST, PUT, PATCH | `https://postman-echo.com/` (prefix removed) |
| `/docs/{**catch-all}` | any | `https://example.com/` and `https://www.iana.org/` (round-robin) |

Its entire `Program.cs` is the reference for embedding:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.AddYarpUi();

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseStaticFiles();

app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();

app.UseYarpUiRequestLogging();   // records proxied requests for the Logs page

app.MapYarpUi();                 // management UI pages + /api/yarp/* + /logout

app.MapReverseProxy();           // the proxy itself — intentionally public

app.Run();
```

## 2. Embedded in your own app

Add the package and give YARP UI full ownership of the proxy configuration:

```xml
<PackageReference Include="YA-RP-UI" Version="0.1.1" />
```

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

`AddYarpUi()` registers:

- the reverse proxy, loaded from `yarp-ui.routes.json` when present, otherwise from the `ReverseProxy` section of `appsettings.json` (see [[Configuration]]);
- the config/log services;
- cookie authentication for the UI (credentials from `YarpUi:Auth`);
- the Razor Pages UI.

A complete runnable sample lives at `samples/EmbeddedHost` in the repository.

### Why the middleware order matters

- `UseYarpUiRequestLogging()` must be registered **after routing/authorization** — it observes the proxy's route/cluster/destination selection, which is only known at that point in the pipeline.
- `MapYarpUi()` does **not** map the proxy — always call `app.MapReverseProxy()` separately. The UI pages require sign-in; the proxy endpoints are public.

## 3. Attached to an app that already configures YARP

For gateways with their own `LoadFromConfig`/custom providers, transforms and filters. The UI shows the app's entire live configuration **and can edit it**: saving writes each change back into the `appsettings.json` file the route or cluster came from, and YARP hot-reloads the file — edits go live without a restart while your code (transforms, middleware, custom pipeline) stays untouched.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms(...);            // your custom work stays fully in charge

builder.AttachYarpUi();             // no proxy registration, no config seeding

var app = builder.Build();

app.UseStaticFiles();
app.UseAuthentication();
app.UseAuthorization();
app.UseYarpUiRequestLogging();
app.MapReverseProxy();
app.MapYarpUi();

app.Run();
```

`AttachYarpUi()` registers **no proxy** and seeds nothing — it only adds the UI, its services, and an (initially empty) overlay config source that merges alongside your own sources from YARP's point of view. Nothing from your app's configuration is ever read, seeded, rewritten or replaced except the explicit edits you make in the editor.

How write-back editing behaves:

- **Edits are merged into the existing JSON nodes** — fields the editor doesn't model (e.g. `RateLimiterPolicy` or custom keys) keep their values; unrelated content in the file is preserved; no `"Key": null` noise is introduced for fields the file never had.
- **New routes/clusters** are added to the base `appsettings.json`; **deleted** ones are removed from every appsettings file that defines them (including environment overrides). An item defined in several files is written to the highest-priority file and dropped from the others.
- **Backups**: the first time the UI modifies a file, a `.yarpui.bak` copy is kept next to it; *Restore appsettings backup* (reset) rolls every modified file back.
- Items that come from a **non-file source** (a custom `IProxyConfigProvider` backed by a database, in-code configuration, etc.) are shown locked and read-only — there is no file to write back to. The editor also refuses changes that would shadow or break them (e.g. re-creating an id that belongs to a custom provider, or deleting a cluster a locked route still points at).
- Pre-existing config quirks (e.g. a route referencing a missing cluster) don't block saves; only problems the edit itself introduces are rejected.
- After a save the UI waits (up to ~6 seconds) for .NET's configuration reload + YARP's config swap to land before reporting success.

## Authentication details (all modes)

The UI authenticates with its **own named cookie scheme** and authorization policy:

| | |
| --- | --- |
| Scheme name | `YarpUi.Auth` (`YarpUiDefaults.Scheme`) |
| Policy name | `YarpUi` (`YarpUiDefaults.Policy`) |
| Cookie | `yarpui.auth` — HttpOnly, `SameSite=Lax`, 8-hour sliding expiration |
| Login path | `/login` (anonymous) |
| Logout | `POST /logout` |

Because it registers a *named* scheme and never changes the host's `DefaultScheme`, it is safe to add next to an app's existing JWT/cookie authentication. Unauthenticated `/api/yarp/*` calls receive a plain `401` (no redirect) so scripts can handle it (see [[REST-API]]).

The cookie is not marked `Secure` so sign-in also works over plain HTTP during development — put the app behind HTTPS before exposing it for real.
