The UI is backed by a small REST API under `/api/yarp/*`. Everything the pages do can be scripted.

## Authentication

All endpoints require the UI's authentication cookie (`yarpui.auth`, obtained by signing in at `/login`). Unauthenticated API calls receive a plain **401** (not a redirect to the login page), so scripts can handle it themselves.

The login form is antiforgery-protected, so a scripted sign-in fetches the token first:

```bash
BASE=http://localhost:5080

# 1. Grab the antiforgery token + cookie jar from the login page
curl -s -c cookies.txt "$BASE/login" -o login.html
TOKEN=$(grep -o 'name="__RequestVerificationToken"[^>]*value="[^"]*"' login.html \
        | sed 's/.*value="//;s/"$//')

# 2. Sign in (credentials from YarpUi:Auth in appsettings.json)
curl -s -b cookies.txt -c cookies.txt -X POST "$BASE/login" \
     --data-urlencode "Username=admin" \
     --data-urlencode "Password=yarp-admin" \
     --data-urlencode "__RequestVerificationToken=$TOKEN" \
     -o /dev/null

# 3. Call the API
curl -s -b cookies.txt "$BASE/api/yarp/config"
```

## Endpoints

### `GET /api/yarp/config`

Returns the live configuration plus what the UI can edit.

```json
{
  "Routes": [ { "RouteId": "example-route", "ClusterId": "example-cluster", "Order": 1,
                "Match": { "Path": "/example/{**catch-all}" },
                "Transforms": [ { "PathRemovePrefix": "/example" } ] } ],
  "Clusters": [ { "ClusterId": "example-cluster",
                  "LoadBalancingPolicy": "RoundRobin",
                  "Destinations": { "example": { "Address": "https://example.com/" } } } ],
  "EditableRouteIds": [ "example-route" ],
  "EditableClusterIds": [ "example-cluster" ],
  "AttachMode": false,
  "ManagedByUi": false
}
```

| Field | Meaning |
| --- | --- |
| `Routes` / `Clusters` | Everything currently live in the proxy (in attach mode: from **all** config sources). |
| `EditableRouteIds` / `EditableClusterIds` | Ids the editor may change. In attach mode only items that come from an appsettings file are editable; the rest render read-only. |
| `AttachMode` | `true` when hosted with `AttachYarpUi()`. |
| `ManagedByUi` | `true` once `yarp-ui.routes.json` exists and therefore overrides the `appsettings.json` seed (standalone/embedded mode). |

### `PUT /api/yarp/config`

Applies a full configuration (routes + clusters together). The body uses YARP's PascalCase `RouteConfig`/`ClusterConfig` shape — the same one `GET` returns, so a typical edit is *GET → modify → PUT*:

```bash
curl -s -b cookies.txt -X PUT "$BASE/api/yarp/config" \
     -H "Content-Type: application/json" \
     -d '{
           "Routes": [
             { "RouteId": "example-route", "ClusterId": "example-cluster", "Order": 1,
               "Match": { "Path": "/example/{**catch-all}" },
               "Transforms": [ { "PathRemovePrefix": "/example" } ] }
           ],
           "Clusters": [
             { "ClusterId": "example-cluster", "LoadBalancingPolicy": "RoundRobin",
               "Destinations": { "example": { "Address": "https://example.com/" } } }
           ]
         }'
```

Behavior:

- The configuration is validated first (YARP's own validator plus the UI's rules — see [[Configuration#validation-rules-on-save]]). On failure: `400 { "errors": [ "..." ] }` and the proxy keeps the last good config.
- On success the new configuration is applied to the running proxy **without a restart** and persisted:
  - standalone/embedded mode → written to `yarp-ui.routes.json` in the data directory;
  - attach mode → written back into the `appsettings.json` files the edited items came from (hot-reloaded by YARP).
- Responds `200` with the refreshed `GET` payload.
- Send **all** routes/clusters you want to exist — items present live but missing from the request are deleted (that is how the editor deletes things). Read-only items (non-file sources in attach mode) are an exception: they are never sent by the editor and stay untouched.

### `POST /api/yarp/config/reset`

Resets the configuration:

- standalone/embedded mode: returns to the `appsettings.json` seed (deletes `yarp-ui.routes.json`);
- attach mode: restores every modified appsettings file from its `.yarpui.bak` backup and removes the legacy overlay file.

Responds `200` with the refreshed `GET` payload, or `400 { "errors": [...] }` if the resulting seed is invalid.

### `GET /api/yarp/logs?after=<seq>`

Returns log entries with `Seq` greater than `after` (poll with the last seen `Seq` for incremental updates); omit it to get everything.

```json
{
  "entries": [
    { "Seq": 42, "TimestampUtc": "2026-08-18T12:00:00Z", "Method": "GET",
      "Path": "/example/", "StatusCode": 200, "DurationMs": 245.6,
      "RouteId": "example-route", "ClusterId": "example-cluster",
      "DestinationId": "example", "DestinationAddress": "https://example.com/",
      "Error": null }
  ]
}
```

Only proxied requests are recorded; the ring buffer keeps the last 1000 entries in memory.

### `DELETE /api/yarp/logs`

Clears all request log entries. Responds `204 No Content`.

### `POST /logout`

Signs out of the UI (clears the `yarpui.auth` cookie) and redirects to `/login`.
