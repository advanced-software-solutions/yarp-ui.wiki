Running **YARP UI** with Docker.

## docker compose

A template `docker-compose.yml` ships next to the solution in the repository:

```bash
git clone https://github.com/advanced-software-solutions/yarp-ui.git
cd yarp-ui/AdvancedSoftwareProjects
docker compose up -d --build
```

The UI is then served on **http://localhost:8090** (sign in with the credentials in `docker-data/appsettings.json`).

> **Linux hosts:** the container runs as the non-root `app` user (uid 1654), so the bind mount may need permissions once: `sudo chown -R 1654:1654 docker-data`.

### Prebuilt image (no local build)

```bash
docker run -d -p 8090:8080 -v yarp-ui-data:/app/data amrfswalha/yarp-ui:latest
```

All mutable configuration is volume-persisted in `./docker-data` so it survives `docker compose down`:

| File | Purpose |
| --- | --- |
| `docker-data/appsettings.json` | Credentials (`YarpUi:Auth`) and the seed `ReverseProxy` config — edit it on the host, changes apply on next start |
| `docker-data/yarp-ui.routes.json` | Written automatically on every save from the UI editor |

## How it works

The container sets

```
YarpUi__DataDirectory=/app/data
```

and mounts the volume there. An `appsettings.json` found in the data directory is picked up as an extra configuration source that overrides the one baked into the image — that is how `docker-data/appsettings.json` customizes credentials and the seed configuration without a rebuild. `yarp-ui.routes.json` in the same directory is the UI-managed live configuration (see [[Configuration]]).

This also works without Docker — point `YarpUi:DataDirectory` at any directory you like and drop an overriding `appsettings.json` there.

## Building the image manually

From the solution root:

```bash
docker build -t yarp-ui:0.1.1 .
```

The `Dockerfile` builds the `YARPUI.Host` standalone host (see [[Hosting-Modes#1-standalone-executable]]) and configures the data directory as above.
