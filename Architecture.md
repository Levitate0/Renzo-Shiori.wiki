# Architecture

This page explains how Renzo Shiori is put together: what runs inside the container, how a request flows, where data lives, and why it is built this way.

## At a glance

```
                ┌───────────────────────── container ─────────────────────────┐
 browser /      │  tini ─ entrypoint.sh                                        │
 Renzo Hub ──── │   ├─ RenzoOAuthProxy      127.0.0.1:5050   (tracker OAuth)   │
 OPDS app  9833 │   └─ xvfb-run ─ RenzoBackend (.NET 8, Kestrel :9833)         │
                │         │  REST API, SignalR /progress, OPDS, MCP, web UI    │
                │         │  SQLite (renzo.db), job queues, schedulers         │
                │         │                                                    │
                │         └─ JVM sidecar  127.0.0.1:9834 (+ status :9835)      │
                │               Mihon extensions, OkHttp, Cloudflare solver    │
                │               └─ embedded Chromium (JCEF) + helper processes │
                └──────────────────────────────────────────────────────────────┘
                      /config (DB, settings, extensions)    /series (library)
```

## Processes in the container

| Process | What it is |
|---|---|
| `tini` | PID 1. It also reaps orphaned browser helper processes after the JVM exits. |
| `entrypoint.sh` | Creates the `PUID`/`PGID` user, fixes `/config` ownership, starts the OAuth helper, then runs the server as that user under `xvfb-run`. The virtual X display is for the embedded Chromium. |
| **RenzoBackend** | The ASP.NET Core 8 server on port 9833. It holds all of the application logic. |
| **JVM sidecar** | A Java 21 process the server starts and supervises. It runs the extensions. |
| **Chromium (JCEF)** | Embedded in the JVM, for sources that need a real browser. Each instance spawns helper processes. |
| **RenzoOAuthProxy** | A small ASP.NET service on loopback that performs OAuth handshakes for AniList and MyAnimeList (see [Configuration → Tracker OAuth](Configuration#tracker-oauth-anilist-and-myanimelist)). |

## The server (`RenzoBackend`)

The server is a conventional ASP.NET Core app. In request order:

1. **Forwarded headers.** It reads `X-Forwarded-For` and `X-Forwarded-Proto` only from loopback and from the addresses in `ForwardedHeaders:KnownProxies`. A reverse proxy on the same machine, or a tunnel, works as is, and the login rate limit sees the real client IP. From any other address the headers are ignored, so a client can't pick its own IP.
2. **Static files.** It serves the web UI from `<config>/wwwroot`. This runs before routing, because the OPDS controller has a catch-all `/{secretPath}` route that would otherwise swallow `/library`, `/settings` and the rest. The UI is a Next.js static export with trailing-slash routes, and a small rewrite maps `/library` to `/library/index.html` and `<route>.txt` to `<route>/index.txt`.
3. **Security headers.** These include `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` and `Permissions-Policy`. Every `/api` response is also `no-store`. Covers and reader pages also get a sandbox `Content-Security-Policy`, so a stored file can never run as the app.
4. **Rate limiting** on login: 5 attempts per minute per IP.
5. **Auth middleware.** It resolves the user from a Bearer JWT, a short-lived image token, the OPDS/MCP secret path, or (with authentication off) the `X-Renzo-User` header. See [API Reference → Authentication](API-Reference#authentication).
6. **Controllers** (`RenzoBackend/Controllers`) and the **SignalR hub** at `/progress`.

Controllers are thin; the logic lives in `RenzoBackend/Services/`, grouped by area: `Series`, `Downloads`, `Reader`, `ReadState`, `Providers`, `Search`, `Jobs`, `Scrobbling`, `Opds`, `Mcp`, `SiteAuth`, `Settings`, `Import`, `Images`, `Background`.

### The web UI is inside the binary

The Next.js UI is built to static files, zipped, and embedded in the server assembly as `wwwroot.zip`, alongside its SHA-256. At start-up the server compares the embedded hash with `<config>/wwwroot/wwwroot.sha256` and extracts the zip only when they differ. A new image therefore ships its UI automatically. `GET /api/system/version` exposes a `build` fingerprint that includes the UI hash. Open web clients poll it and reload themselves after an upgrade.

## The extension engine: why a JVM sidecar

Sources are [Mihon](https://mihon.app)/Tachiyomi extensions: Android APKs written in Kotlin, which expect an Android runtime. Renzo Shiori runs them in a **separate JVM process** with an Android compatibility layer, derived from Suwayomi's, under `Mihon.ExtensionsBridge.Net/Android.Compatibility.Layer`.

Earlier versions ran extensions in-process through IKVM, which translates Java bytecode to .NET. Current extension builds use language and library features that IKVM can't load, so extensions now always run on a real JVM. The .NET side (`Mihon.ExtensionsBridge.Core`) starts the sidecar, talks to it over HTTP/JSON on `127.0.0.1:9834`, and supervises it.

### The sidecar secret

`127.0.0.1` is not a real boundary: with host networking it is the host's loopback, and the sidecar's own browser runs pages there too. So every call to the sidecar must carry a secret:

- The server makes a new random secret **each time it starts the sidecar**, and hands it over in the JVM's environment as `RENZO_SIDECAR_SECRET`. It is never on the command line.
- Every request (both listeners) must send it in the `X-Renzo-Sidecar-Key` header. Without it the answer is `401`.
- The working endpoints take only `POST` with `Content-Type: application/json` (`405` or `415` otherwise). `/health` and the status listener take only `GET`.
- The sidecar refuses to start without the secret.

A browser page can't send a custom header to another origin without a CORS preflight, and the sidecar refuses the preflight. To call the sidecar by hand, see [Troubleshooting → Calling the sidecar by hand](Troubleshooting#calling-the-sidecar-by-hand).

What the sidecar does:

- **Installs extensions.** An APK is converted to a jar with `enjarify` (Python, bundled), then loaded.
- **Answers source calls:** popular, latest, search, details, chapters, pages, images, and extension preferences. Images are capped at 64 MB.
- **Runs HTTP** with OkHttp. It has its own cookie store, FlareSolverr and SOCKS settings pushed from the server, and a per-host concurrency limit.
- **Hosts an embedded Chromium (JCEF)** for sources that use Android WebView, and for the **built-in Cloudflare solver**. That solver waits in a real browser for a challenge to clear. When a site insists, it carries the requests through Chromium itself. A URL a user supplied, such as a cover, is never opened in this browser.

### Supervision

The server treats the sidecar as something that can fail, and keeps it alive:

- **Watchdog.** Every 15 seconds, the server probes a separate status listener (`:9835`) that answers even when every worker is busy. The sidecar is restarted only when it's truly **wedged**, meaning every worker has been busy with nothing completing for 5 minutes, or the status listener stops answering. Busy alone is not wedged.
- **Thread dump first.** Before killing a wedged sidecar, the server asks the JVM for a thread dump and saves the log to `<config>/mihon/android/sidecar/diagnostics/`.
- **Backoff.** Repeated restarts without a healthy period back off from 15 seconds up to 5 minutes.
- **Browser hygiene.** At most 4 browsers are kept alive. Idle ones close after 5 minutes, and leftover renderer processes are reaped. If helper processes still pile up past 60 (or zombies past 1000), the whole sidecar is recycled.
- **Settings re-push.** After every restart, the server pushes the network settings again: FlareSolverr, SOCKS and the per-host limit. Extension settings are on disk and survive restarts.
- **Generation counter.** Source handles cached against an old sidecar are discarded at the moment of the restart, so calls don't hit a process that's gone.

### Concurrency limits

Several limits stack, so that no single site, and no single kind of work, can starve the rest:

| Limit | Default | Where |
|---|---|---|
| Sidecar worker threads | 48 (image) | `RENZO_SIDECAR_THREADS` |
| Concurrent calls per site | max(4, threads ÷ 6) | `RENZO_SIDECAR_PER_SITE` |
| One source call | 110 s in the sidecar, 120 s in the server | `RENZO_SIDECAR_CALL_TIMEOUT_S` |
| HTTP requests per host | 5 (5–12) | Settings → Max Requests Per Host |
| Image fetches per host | follows the above; the reader goes before downloads | built in |
| Same manga fetched concurrently | never (some extensions throw if you do) | built in |

## Data

### Database

SQLite at `<config>/renzo.db`, in WAL mode, accessed with Entity Framework Core (`RenzoBackend/Data/AppDbContext.cs`). On every start, the server:

1. applies pending **hand-written migrations** from `RenzoBackend/EFMigrations/` (`Database.MigrateAsync()`)
2. runs `PRAGMA optimize` with a sampling limit, so the query planner has current statistics. Without them, Browse on a catalogue of hundreds of thousands of rows slows from milliseconds to seconds.
3. repairs series folder names that Windows can't open, and backfills data for older layouts

Server settings are rows in a `Settings` table. Each series' per-source chapter lists are stored as JSON on its source-link rows. The background job queue is persisted in the database too, so queued work survives a restart.

A weekly `VACUUM INTO` copy goes to `<config>/Backups/`. Only the newest is kept.

### The library on disk

```
/series/<username>/[<Category>/]<Series>/
    renzo.json
    cover.jpg
    [Source][en] Series Title 001.cbz
    …
```

- **Per-user libraries.** Every series belongs to one user and lives under that user's folder. Owners can view all libraries.
- **Paths stay inside the library.** Every stored folder and chapter file name is checked to resolve inside the library before anything is read, written, renamed or deleted. A username is a plain folder name for the same reason.
- **CBZ chapters** with an embedded `ComicInfo.xml`.
- **`renzo.json`** holds a snapshot of the series' metadata and **every user's read state** for it. It is written atomically (through a `.tmp` file) under a per-file lock. A write merges only the chapter that changed, and the server never overwrites a `renzo.json` it can't read. Because read state lives next to the files, a library can be rebuilt from disk by the import wizard, readers included, even if the database is lost.

The server writes nothing into a series folder that isn't there. If the library mount is missing at start-up while the database has series, the server **stops** instead of concluding that every chapter was deleted. Docker's restart policy then retries until the mount is back.

## Background work

### Job queues

Background work runs as jobs in two persisted queues:

| Queue | Width | Fairness |
|---|---|---|
| `Downloads` | *Number of Simultaneous Downloads* (10) | At most *Downloads Per Source* (3) running per source. Sources take turns, and within a series, chapters go lowest first. |
| `Default` | 10 | Everything else: chapter checks, latest lists, extension updates, imports, searches, tracker sync |

- A job that runs past 20 minutes has its slot reclaimed.
- On start-up, jobs left "running" by a crash go back to waiting.
- Each queue logs a health line once a minute: `Queue Downloads: H/M slots held, picker offered N.`

Job types: `GetChapters`, `GetLatest`, `Download`, `UpdateExtensions`, `UpdateAllSeries`, `LibraryScan`, `VerifyAllSeries`, `DailyUpdate`, `StatusCheck`, `ScrobblerSync`, `ScanLocalFiles`, `SearchProviders`, `ImportSeries`, `InstallAdditionalExtensions`.

### Schedules

| What | Default interval |
|---|---|
| Refresh each series' chapter list | 2 h (Per Title Update Schedule) |
| Rolling scan of the whole library | 6 h (3–12) |
| Fetch each source's latest list (Browse) | 30 min |
| Check extensions for updates | 1 h |
| Status check (overdue series, failing sources) | 1 h |
| Verify the library on disk | daily, and once at start-up |
| Daily maintenance (cleanup, statistics, weekly backup, re-queue unlocked chapters) | daily |

### Long-running services

| Service | Job |
|---|---|
| `SidecarHostedService` | Starts, supervises and stops the JVM |
| `StartupHostedService` | Migrations and repairs on start, then starts the job workers and schedules |
| `SiteSessionRefreshService` | Every 30 minutes, renews paid-site logins older than 8 hours, so a lapsed login doesn't silently read as "no new chapters" |
| `SourceMoveService` | Every 6 hours, follows sources that moved to a new domain, or whose extension changed their ID |
| `DownloadRebalanceService` | Every 10 minutes, moves waiting chapters off a source that hasn't delivered anything in an hour, onto sources that have |
| `DebouncedScrobblerSyncHostedService` | Batches tracker updates after reading, with a one-minute debounce |

### Download source selection

Each series has an ordered list of sources (see [Features → Sources and priority](Features#sources-and-priority)). For each chapter:

1. The highest-priority enabled source that lists the chapter is tried first.
2. A source that keeps failing is **stepped down**: it ranks last for that series for 30 minutes, then 1 hour, 2 hours, up to 24 hours. A captcha steps it down for every series at once.
3. When a chapter's retries on one source run out, it moves to the next source.
4. When a source says the chapter must be bought, it moves straight to the next source that can open it (1.6.46+). For 12 hours that paid copy no longer makes lower sources wait, so a free copy elsewhere is downloaded.

Files already downloaded are never deleted because a fallback happened.

## Live updates

The SignalR hub at `/progress` pushes `Progress`, `Jobs` and `ActiveDownloads` events. A user receives their own jobs' progress; Owners receive everyone's. The web UI falls back to polling when the socket drops.

## Renzo Hub

[Renzo Hub](https://github.com/Levitate0/Renzo-Hub) is a native Kotlin/Compose app for Android, Android TV and Windows. It talks to the same REST API and SignalR hub as the web UI; it is not a wrapper around the web UI. Its screens are ported directly from the web components, so behaviour should match on both. Some logic, such as the 18+ tag classifier, is deliberately duplicated in the server, the web UI and Hub, and must be kept identical.
