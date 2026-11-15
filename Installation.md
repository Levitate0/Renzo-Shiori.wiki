# Installation (Docker)

Renzo Shiori ships as a single container image:

```
ghcr.io/levitate0/renzo-shiori
```

The image is **`linux/amd64` only**; see [Why amd64 only](#why-amd64-only). It contains the .NET server, the web UI, the JVM extension sidecar with its embedded Chromium, and the bundled OAuth helper used for tracker linking.

## Docker Compose

```yaml
services:
  renzo-shiori:
    image: ghcr.io/levitate0/renzo-shiori:latest
    container_name: renzo-shiori
    restart: unless-stopped
    ports:
      - "9833:9833"
    environment:
      - PUID=1000          # user the app runs as; should own /series
      - PGID=1000
      - TZ=Etc/UTC
    volumes:
      - ./config:/config   # database, settings, extensions, browser runtime, logs
      - ./library:/series  # your manga library
      # - ./import:/import # optional: a folder to import an existing library from
    deploy:
      resources:
        limits:
          memory: 16G
          pids: 6000
```

```bash
docker compose up -d
```

Then open `http://<host>:9833`.

To pin a version, use a version tag (`:1.6.5`, or `:1.6` for the latest patch release) instead of `:latest`. See [Releasing](Releasing#image-tags) for the full tag list.

## Ports

| Port | Bound to | Purpose |
|---|---|---|
| `9833` | all interfaces | Web UI, REST API, OPDS, SignalR. **The only port to publish.** |
| `9834` | `127.0.0.1` inside the container | JVM extension sidecar. Internal only. |
| `9835` | `127.0.0.1` inside the container | Sidecar status listener used by the watchdog. Internal only. |
| `5050` | `127.0.0.1` inside the container | Bundled tracker OAuth helper. Internal only. |

With `network_mode: host`, the three internal ports bind to the host's loopback interface, so they must be free there. The two sidecar ports answer only requests that carry the per-launch sidecar secret; see [Architecture → The sidecar secret](Architecture#the-sidecar-secret).

## Volumes

| Path | Holds | If you don't persist it |
|---|---|---|
| `/config` | The SQLite database (`renzo.db`), `appsettings.json`, installed extensions and their settings, the Chromium runtime the extension engine downloads, cookies, thumbnails, logs | Every recreate loses users, library metadata, read state and installed sources, and the browser runtime downloads again on every start |
| `/series` | The library itself: one folder per series with chapter archives, `cover.jpg` and `renzo.json` | Downloads have nowhere to go |
| `/import` (optional) | An existing library to bring in with the import wizard | Not needed |

Inside a container, the app uses `/config` and `/series` automatically. It detects Docker by `/.dockerenv`. The environment variables `RENZO_DATADIR`, `RENZO_STORAGEDIR` and `RENZO_IMPORTDIR` override those locations; see [Configuration](Configuration).

**Back up `/config` before upgrading.** Database migrations run automatically on start and are not reversible by downgrading the image.

## Users and permissions

| Variable | Default | Meaning |
|---|---|---|
| `PUID` | `99` | UID the app runs as |
| `PGID` | `100` | GID the app runs as |

The entrypoint creates that user and group if needed, makes sure they own `/config` and can read and write it (anything already correct is left alone; set `UMASK` to control the mode of new files), then runs the server as that user. It does not touch `/series`. Make sure `PUID`/`PGID` can write to your library.

The app renames and moves series folders (for example when a title changes, or the library is split per user). If the library lives on a share where directories are not group-writable, those moves fail with `EACCES`. Either run as the user that owns the library, or make its directories group-writable and setgid:

```bash
find /path/to/library -type d -exec chmod 2775 {} +
```

## Memory and process limits, and why they matter

Three things share the container: the .NET server, a JVM running the Mihon extensions, and a few embedded Chromium instances for sites that need a real browser (Cloudflare checks, JavaScript-rendered pages). None of them knows about the others, so the container limits are what keep the total in check.

**Set a memory limit.** The .NET server uses the server garbage collector, which sizes its heap from the container's memory limit. Without a limit, or with a very large one, it keeps growing, collects late, and can push the whole host into swap. On the development host this once took the machine down entirely. The image sets `DOTNET_GCHeapHardLimitPercent` to 50% of the limit, so the .NET heap stops at half and leaves the rest for the JVM and the browsers. A bad moment then becomes one failed request, not an aborted process. `16G` is what the reference deployment runs, mid-catalogue-sweep included. The idle footprint after start is under 3 GB, so a small library can run with less.

**Set a `pids` limit, and don't make it small.** The `pids` limit counts every **thread** in the container, not just processes. Each embedded Chromium instance brings roughly a dozen helper processes and about 30 threads each, on top of the JVM's and .NET's own thread pools. When the container runs out of pids, .NET can't start a thread and the runtime aborts with `Out of memory.` while memory is nowhere near full, and the container exits with code 0. `6000` is what the reference deployment uses. Going below about 4000 risks that abort under load. The limit still matters as a backstop: it stops a leak of browser helper processes from exhausting the host.

**Don't set a tight CPU limit.** Downloads are many concurrent page fetches, some through a real browser, and that is CPU-heavy while a large backlog drains. Leave CPU uncapped, or give it several modern cores.

The image's own defaults, all overridable as environment variables:

| Variable | Image default | What it bounds |
|---|---|---|
| `RENZO_KCEF_MAX_LIVE` | `4` | Embedded Chromium instances kept alive at once |
| `RENZO_SIDECAR_MAX_HELPERS` | `60` | Chromium helper processes before stray ones are reaped |
| `RENZO_SIDECAR_XMX` | `1500m` | The extension JVM's maximum heap |
| `RENZO_SIDECAR_THREADS` | `48` | Worker threads in the sidecar (downloads, reader and background jobs share them) |
| `DOTNET_GCHeapHardLimitPercent` | `0x32` (50%) | The .NET heap's share of the memory limit |

More detail is in [Configuration](Configuration#container-and-sidecar).

## Reverse proxy

The server works behind nginx, Caddy, Traefik or a Cloudflare tunnel. It reads `X-Forwarded-For` and `X-Forwarded-Proto` **only** from a trusted proxy:

- A proxy or tunnel that connects over **loopback** is trusted automatically. That is a proxy on the same machine when the container uses `network_mode: host`.
- Any other proxy must be listed, or every client looks like the proxy and shares its sign-in rate limit and lockouts. That includes a proxy in another container, and a proxy on the host talking to a container with published ports (it arrives from the Docker network's gateway address).
  ```yaml
  environment:
    - ForwardedHeaders__KnownProxies__0=<your proxy's IP>
  ```
  Add `__1`, `__2` and so on for more proxies. Each entry is one IP address.

From any other address the headers are ignored, so a client can't fake its own IP.

Then, in **Settings**:

- set **External Domain** to the public URL (for example `https://manga.example.com`). Invite and password-reset links, and some clients, use it.
- add the public origin to **Allowed Origins** if another site or client calls the API from a browser.

SignalR (live progress at `/progress`) needs WebSocket upgrades to pass through the proxy. The web UI falls back to polling if the socket can't connect.

## First run

1. Start the container and open `http://<host>:9833`.
2. Follow the setup wizard. The first account you create is the **Owner**.
3. Install sources under **Sources**. The default extension repository is set in Settings. New users start with no sources enabled and choose their own.
4. Add series from **Browse** or search, or import an existing library with the import wizard.

## Clients

The web UI works on desktop and mobile browsers. The native client for Android, Android TV and Windows is [Renzo Hub](https://github.com/Levitate0/Renzo-Hub), which connects to this server and to Renzo (anime) from one app. There are no separate Renzo Shiori apps.

## Why amd64 only

The image ships `linux/amd64` only, on purpose:

- The Dockerfile sets `RENZO_SIDECAR_LDPATH=/usr/lib/jvm/java-21-openjdk-amd64/lib`, and the sidecar launcher *replaces* `LD_LIBRARY_PATH` with it. On arm64 that directory doesn't exist, and the embedded Chromium loses `libjawt.so`.
- The Chromium natives the extension engine downloads at run time would need the arm64 build, which has never been tested.

An arm64 image would push fine and then break every source that needs a browser. That is worse than not publishing one. Unblocking it would start with deriving the path from the build argument the Dockerfile already declares:

```dockerfile
ARG TARGETARCH
ENV RENZO_SIDECAR_LDPATH=/usr/lib/jvm/java-21-openjdk-${TARGETARCH}/lib
```

That would then need an end-to-end test on arm64, including a source that needs a browser.

## Unraid

A community template is in [`unraid/renzo-shiori.xml`](https://github.com/Levitate0/Renzo-Shiori/blob/main/unraid/renzo-shiori.xml). It passes `PUID`/`PGID`. Add the memory and pids limits above as **Extra Parameters** (`--memory=16g --pids-limit=6000`).
