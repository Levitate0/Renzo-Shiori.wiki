# Renzo Shiori

**Renzo Shiori** (連蔵・栞) is a self-hosted, multi-user manga, manhwa and manhua server. Add a series once, and it keeps every chapter downloaded and up to date from the sources you choose, falling back to another source when one fails. It also includes a reader, OPDS and tracker sync.

It is one half of the **Renzo** ecosystem:

| | |
|---|---|
| **Renzo Shiori** | Manga server and web reader (this project) |
| **Renzo** | The anime counterpart |
| **[Renzo Hub](https://github.com/Levitate0/Renzo-Hub)** | The native client for both, on Android, Android TV and Windows. It is the only app; there are no separate per-server apps. |

## Pages

**Running a server**

- **[Installation](Installation)**: Docker Compose, volumes, ports, and why the memory and process limits matter
- **[Configuration](Configuration)**: every setting, `appsettings.json` key and environment variable
- **[Features](Features)**: a user guide to the library, sources, downloads, the reader, paid chapters, trackers, OPDS, users and extensions
- **[Troubleshooting](Troubleshooting)**: real failure modes, and what to check
- **[Security](Security)**: roles, sign-in and lockouts, reverse proxies, and what is protected how

**How it works**

- **[Architecture](Architecture)**: the .NET server, the JVM extension sidecar, the database, background jobs and storage layout
- **[API Reference](API-Reference)**: every HTTP route, with its permission level

**Working on it**

- **[Development](Development)**: building from source, tests, database migrations, custom extensions
- **[Releasing](Releasing)**: versioning, tags and the published image

## Quick start

```yaml
services:
  renzo-shiori:
    image: ghcr.io/levitate0/renzo-shiori:latest
    restart: unless-stopped
    ports: ["9833:9833"]
    environment: [PUID=1000, PGID=1000]
    volumes: ["./config:/config", "./library:/series"]
    deploy:
      resources:
        limits: { memory: 16G, pids: 6000 }
```

Open `http://<host>:9833`; the first account you create is the Owner. Read [Installation](Installation) before you go further, especially the part about resource limits.

## Lineage

Renzo Shiori continues a fork of [maxpiva/Rensaio](https://github.com/maxpiva/Rensaio), itself descended from Kaizoku. Its extension engine's Android compatibility layer derives from [Suwayomi](https://github.com/Suwayomi/Suwayomi-Server). It runs [Mihon](https://mihon.app)/Tachiyomi extensions. Licensed under the GPL-3.0; see [`LICENSE`](https://github.com/Levitate0/Renzo-Shiori/blob/main/LICENSE).
