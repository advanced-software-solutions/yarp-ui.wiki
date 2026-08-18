Everything **YA-RP-UI** can be configured with, and how it resolves and persists proxy configuration.

## Settings

All settings live under the `YarpUi` section (env-var style doubles the underscores, e.g. `YarpUi__DataDirectory`).

```json
{
  "YarpUi": {
    "Auth": {
      "Username": "admin",
      "Password": "yarp-admin"
    },
    "DataDirectory": "C:\\proxy-data"
  }
}
```

| Key | Default | Meaning |
| --- | --- | --- |
| `YarpUi:Auth:Username` | *(none)* | UI sign-in username. If missing, sign-in is disabled and the login page says so. |
| `YarpUi:Auth:Password` | *(none)* | UI sign-in password. Stored and compared in plain text — fine for a local/internal tool; use strong values behind HTTPS. |
| `YarpUi:DataDirectory` | content root | Directory holding mutable configuration: the UI-managed `yarp-ui.routes.json` and, optionally, an overriding `appsettings.json`. Relative paths resolve against the content root; set `YarpUi__DataDirectory=/app/data` for a Docker volume. |

The proxy itself is configured with the standard YARP `ReverseProxy` section (routes, clusters, destinations) — that section is the *seed* the UI starts from.

## How configuration resolution works

```
appsettings.json ("ReverseProxy" section)   ← hand-written seed
                │
                ▼  startup
   yarp-ui.routes.json (if present)         ← takes precedence once it exists
                │
                ▼
   InMemoryConfigProvider (live YARP config)
```

**Standalone / embedded mode** (`AddYarpUi`):

1. On startup the app loads `yarp-ui.routes.json` from the data directory if it exists (and has content); otherwise it reads the `ReverseProxy` section from `appsettings.json`. A corrupt `yarp-ui.routes.json` falls back to the seed rather than taking the proxy down.
2. The first **Save** in the editor writes the full configuration to `yarp-ui.routes.json` (in the data directory). From that point on, that file is the source of truth — `appsettings.json` is left untouched.
3. **Reset to appsettings.json** (editor, bottom-left) deletes the UI-managed file and returns to the seed configuration.
4. Saves are validated with YARP's own config validator; invalid configurations are rejected and the proxy keeps running with the last good config.

`yarp-ui.routes.json` uses the same id-keyed shape as the `ReverseProxy` section:

```json
{
  "Routes": {
    "my-route": { "ClusterId": "my-cluster", "Match": { "Path": "/api/{**catch-all}" } }
  },
  "Clusters": {
    "my-cluster": { "Destinations": { "dest1": { "Address": "https://localhost:5001/" } } }
  }
}
```

**Attach mode** (`AttachYarpUi`) does not use `yarp-ui.routes.json` for new work: saves are written back into the `appsettings.json` files the items came from (see [[Hosting-Modes#3-attached-to-an-app-that-already-configures-yarp]]). A legacy overlay file is still read for compatibility and migrates into `appsettings.json` on the next save.

### Which appsettings files are considered

The seed (and, in attach mode, the write-back targets) are merged from these candidates, lowest to highest priority:

1. `{content root}/appsettings.json`
2. `{content root}/appsettings.{Environment}.json`
3. `{data directory}/appsettings.json`
4. `{data directory}/appsettings.{Environment}.json`

An `appsettings.json` dropped into the data directory therefore overrides the one baked into the app — this is how the Docker volume customizes credentials and seed config without rebuilding the image (see [[Docker]]). Entries under `Clusters` that have no recognized cluster keys (e.g. gateway `HttpClient`/`HttpRequest` settings parked there by the app) are ignored and never touched.

## Backups and restore (attach mode)

- The **first** time the UI modifies an appsettings file, a copy is kept next to it: `appsettings.json` → `appsettings.json.yarpui.bak`.
- *Restore appsettings backup* (reset in the editor) copies every backup over its file, deletes the backups, and removes the UI overlay file — YARP hot-reloads, so the rollback is live without a restart.
- Files are written **in place** (not via rename-replace) on purpose: .NET's config file watcher reliably raises change events for in-place writes, and a missed event would leave the proxy running the previous configuration.

## Validation rules on save

Saves that violate any of these are rejected with `400 { "errors": [...] }` and nothing changes:

- Duplicate route or cluster ids (case-insensitive), and duplicate destination names inside a cluster.
- A route with no cluster assigned.
- A route referencing a cluster that doesn't exist — *unless* that reference already existed in the live config (a pre-existing quirk the editor didn't introduce is allowed through, matching YARP's own lenient behavior).
- Editing an id that comes from a non-file configuration source, or creating a new item that shadows one.
- Deleting an editable cluster that a read-only (non-file) route still points at.
- Anything YARP's own `IConfigValidator` rejects per route/cluster.

## What the Logs page stores

Request logs are an in-memory ring buffer of the **last 1000 proxied requests** (UI/API requests are excluded). They are lost on restart and are not configurable beyond that.

## Security notes

- The management UI requires sign-in; the proxy routes are public.
- Credentials sit in plain text in `appsettings.json`. For anything beyond localhost/internal use: HTTPS, strong credentials, and consider extending the auth with hashed passwords or a real identity provider.
- Serve over HTTP only on a trusted network; the UI cookie is not marked `Secure` so development over plain HTTP works.
