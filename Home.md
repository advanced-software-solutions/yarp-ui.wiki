Welcome to the **YARP UI** wiki — the usage documentation for the [YA-RP-UI](https://www.nuget.org/packages/YA-RP-UI) NuGet package.

YARP UI is a management UI for [YARP](https://microsoft.github.io/reverse-proxy/) (Yet Another Reverse Proxy): a single app that is **both** a working reverse proxy and its control room.

## What's in the box

| Page | URL | What it does |
| --- | --- | --- |
| **Route Map** | `/` | Every route → cluster → destination rendered as an interactive graph. Click a node to trace its full chain and inspect its configuration; search to highlight matches. |
| **Editor** | `/editor` | Create, edit and delete routes, clusters and destinations. Saving validates the configuration, applies it to the running proxy **without a restart**, and persists it to disk. |
| **Logs** | `/logs` | A live view of proxied requests (method, path, status, duration, chosen destination), kept in memory. |

Everything is protected by a built-in cookie sign-in (`YarpUi:Auth` credentials), runs fully offline (all JS libraries are vendored — no CDN), and can be hosted three ways:

1. **Standalone** — run the bundled host as a plain reverse proxy + UI.
2. **Embedded** — add the package to any ASP.NET Core app and let it own the proxy configuration.
3. **Attach** — bolt the UI onto an app that already configures YARP; the UI displays the app's live configuration and can edit it by writing back into `appsettings.json` (hot-reloaded, with backups and restore).

## Install

```bash
dotnet add package YA-RP-UI
```

| | |
| --- | --- |
| NuGet package | [`YA-RP-UI`](https://www.nuget.org/packages/YA-RP-UI) (title "YARP UI") |
| Target framework | .NET 10 (`net10.0`) |
| Dependencies | `Yarp.ReverseProxy` 2.3.0, `Microsoft.AspNetCore.App` framework reference |
| License | Apache-2.0 |

## Documentation

- [[Getting-Started]] — install, run, sign in, first steps
- [[Hosting-Modes]] — standalone vs. embedded vs. attach, with full code
- [[Configuration]] — settings, configuration resolution, write-back behavior, backups, validation
- [[REST-API]] — the `/api/yarp/*` endpoints
- [[Docker]] — running with Docker / docker compose

## Quick tour

After [getting started](Getting-Started), open the UI and sign in (defaults: `admin` / `yarp-admin` — change them!).

1. **Route map** — the landing page draws your routes as a graph. Click any node to inspect it; type in the search box to highlight matches.
2. **Editor** — add a route (path pattern, methods, order, transforms), point it at a cluster, add destinations. Hit **Save** — the config is validated and swapped into the running proxy without a restart.
3. **Logs** — send traffic through the proxy and watch requests stream in with the destination YARP picked and how long it took.

## Security model

- The management UI requires sign-in (its own cookie scheme, `YarpUi.Auth` — it never touches the host app's default authentication scheme, so it is safe next to an existing JWT/cookie setup).
- The proxy routes themselves are **public** — that's the point of a proxy.
- Credentials live in plain text in `appsettings.json`, which is fine for a local/internal tool. If you expose the app beyond localhost, put it behind HTTPS and use strong credentials.
