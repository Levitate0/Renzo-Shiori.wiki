# Configuration

Renzo Shiori is configured in three places:

1. **The Settings page** (Owner only). Most day-to-day options live here, stored in the database. See [Server settings](#server-settings-the-settings-page).
2. **`appsettings.json`** in the config directory. Low-level options: ports, paths, logging, tracker OAuth. See [appsettings.json](#appsettingsjson).
3. **Environment variables.** Container paths, the extension sidecar, and overrides for any `appsettings.json` key. See [Environment variables](#environment-variables).

## How the layers combine

- **The config directory** is `RENZO_DATADIR` if set. Otherwise it is `/config` inside Docker, or the OS application-data folder plus `Renzo/` elsewhere (`~/.config/Renzo`, `~/Library/Application Support/Renzo`, `%LOCALAPPDATA%\Renzo`).
- **On first start** the server copies its default `appsettings.json` into the config directory.
- **On every start** it merges in any new keys from the shipped file without touching values you've changed. It also fills in generated values: a JWT signing key, and an instance key for the tracker OAuth helper. Relative paths become absolute under the config directory.
- **Environment variables override `appsettings.json`.** Use the standard .NET mapping, with `__` for each level: `Kestrel__Ports__Release=9833`, `Scrobbling__ProxyUrl=…`, `AllowedOrigins__0=https://…`.
- **Server settings live in the database.** `appsettings.json` → `FirstTimeSettings` only seeds them on the first start, or for a setting the database doesn't have yet. After that, change them in the UI.

`appsettings.json` contains generated secrets (the JWT signing key). Keep the config directory private, and include it in backups.

---

## Server settings (the Settings page)

Only the **Owner** can change these, through **Settings** or `PUT /api/settings`. They're stored in the database's `Settings` table.

### Security

| Setting | Default | Meaning |
|---|---|---|
| Enable Authentication | off | Require users to sign in. With it off, anyone who can reach the server picks a user from a list and has full access. Only leave it off on a network you trust. |
| External Domain | empty | Public base URL including the scheme, for example `https://manga.example.com`. Used for invite, set-password and OPDS links. **Set it.** If it's empty, links fall back to the first public-looking Allowed Origin, then a LAN-address origin, then a localhost origin, then the address of the current request. |
| Allowed Origins (CORS) | from `appsettings.json` | Browser origins allowed to call the API from another site, for example a dev server or a separate front end. Changes apply immediately. **On a new install, check this list and replace any entries you don't recognise with your own.** |
| Session Expiration (hours) | 24 | Lifetime of a sign-in without "remember me". |
| Remember Me Expiration (days) | 90 | Lifetime of a remembered device. |
| SMTP Host, Port, Username, Password, From Address, Use TLS | empty, 587, …, TLS on | Outgoing mail, used for password-reset emails. With no host, email is off. **Send test email** checks the settings. | Stored passwords (SMTP and SOCKS) are never sent back to the browser: the field shows *Saved — leave blank to keep*, and clearing the username removes the password.

### Content Preferences

These three are **per user**. The **Content Preferences** section of Settings, like the setup wizard, saves them for the account you're signed in with (`PUT /api/settings/content-preferences`). Each field a user hasn't set falls back to a server-wide value. That value comes from `FirstTimeSettings` on first start, or from `PUT /api/settings`, and it's also what background work uses for series without an owner preference. Today only the Owner can open the Settings page, so other users keep the server-wide values unless they set their own through the API.

| Setting | Default | Meaning |
|---|---|---|
| Language (preferred languages) | `en` | Source languages offered in search and Add Series. |
| NSFW | Hide by default | Whether extensions flagged NSFW are listed on the Sources page: **Always hide**, **Hide by default**, or **Show**. It doesn't filter series; for that, see [Features → 18+ filter](Features#18-content-filter). |
| Download all chapters | off | Download every chapter of a series, ignoring the starting point chosen when it was added. With a big library this queues a large one-time backlog. |

| Setting | Default | Meaning |
|---|---|---|
| Mihon Repositories | the keiyoushi extension index | Extension repository index URLs. Both the newer and older index formats are read. |

### Downloads

| Setting | Default | Meaning |
|---|---|---|
| Auto-download new chapters | on | Queue new chapters as they're found. With it off, chapter lists still update and chapters can still be read by streaming, but nothing is saved unless you ask, and automatic priority upgrades stop too. |
| Number of Simultaneous Downloads | 10 | How many chapters download at once. |
| Downloads Per Source | 3 | How many of those may come from the same source, so one site is never hammered and one slow site can't block the rest. |
| Pages In Parallel (per chapter) | 5 | Pages fetched at once within one chapter. |
| Download Memory Budget (MB) | 2048 | Total page data held in memory by in-progress downloads. |
| Max Requests Per Host (5–12) | 5 | Concurrent HTTP requests the extension engine sends to one host. Applies immediately. |
| Number of Simultaneous Searches | 10 | Sources searched at once. |
| Chapter Download Retry Time | 30 min | Wait between retries of a failed chapter. |
| Chapter Download Max Retries | 144 | Retries on one source before the chapter moves to the next source. When no source is left, the chapter is given up for a while (6 hours, doubling up to a week) and shows as failed; **Queue → Retry all** puts it back. |

### Schedules

| Setting | Default | Meaning |
|---|---|---|
| Per Title Update Schedule | 2 h | How often each series' chapter list is refreshed. |
| Library Rolling Scan (3–12 h) | 6 h | A rolling scan of the whole library for new chapters. |
| Per Source Update Schedule | 30 min | How often each source's "latest" list (the Browse catalogue) is fetched. |
| Extensions Update Check Schedule | 1 h | How often installed extensions are checked for updates. |

### Storage

| Setting | Default | Meaning |
|---|---|---|
| Storage folder | `/series` in Docker | Library root. Read-only in the UI; set it with `RENZO_STORAGEDIR` or the volume mount. |
| Enable Categorized Folders | on | File each series under a category folder: `<library>/<user>/<Category>/<Series>/`. |
| Categories | Manga, Manhwa, Manhua, Comic, Other | Category names, in display order. Drag to reorder. |

### FlareSolverr

An optional external [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) instance for Cloudflare challenges. The built-in solver handles most sites without it; see [Features → Cloudflare](Features#cloudflare-protected-sources).

| Setting | Default | Meaning |
|---|---|---|
| Enable FlareSolverr | off | Use the external solver. |
| FlareSolverr URL | `http://127.0.0.1:8191` | Its address, as seen from inside the container. |
| FlareSolverr Timeout | 30 s on a new install | How long to wait for a solve. |
| Session TTL | 15 min | How long a solver session is reused. |
| Use as Response Fallback | off | Use the HTML FlareSolverr returns as the page itself when a direct request still fails. |

### SOCKS proxy

| Setting | Default | Meaning |
|---|---|---|
| Enable SOCKS Proxy | off | Send extension traffic (source requests made by the sidecar) through a SOCKS proxy. Requests the server makes itself, such as cover downloads and site-login calls, don't use it. |
| SOCKS Version | 5 | 4 or 5. |
| Host, Port, Username, Password | empty | The proxy's address and optional credentials. |

### Settings without a UI control

These exist in the database with the defaults below. They can only be changed through the API (`PUT /api/settings`) or by seeding them in `FirstTimeSettings` before the first start.

| Setting | Default | Meaning |
|---|---|---|
| `ReleaseCadenceDefaultDays` | 7 | Release cadence assumed for a series when it isn't known. |
| `ReleaseCadenceMultiplierYellow` / `Red` | 2.0 / 5.0 | A series turns yellow or red on the Status page when no chapter has appeared for this many times its cadence. |
| `ProviderErrorYellowHours` / `RedHours` | 48 / 168 | A source turns yellow or red after failing for this many hours. |

### Per-user settings

Some options belong to each user, not the server:

- **Stored with the account:** content preferences (above), the default source priority order, per-series priority, tracker accounts, and theme and accent colour.
- **Owner only:** site logins and the auto-buy switch, extension settings, and the ComicVine API key. These are shared by the whole server.
- **Stored in the browser only:** reader settings (mode, page fit, keys and so on) and the 18+ Hidden/Shown toggle.

See [Features](Features).

---

## appsettings.json

The file lives in the config directory. Edit it while the container is stopped, or override keys with environment variables.

| Key | Default | Meaning |
|---|---|---|
| `Kestrel:Ports:Release` | `9833` | Port the server listens on, on all interfaces. (`Kestrel:Ports:Debug` is used by Debug builds.) If the key is missing, the port is `5005`. `ASPNETCORE_URLS` is ignored. |
| `ConnectionStrings:DefaultConnection` | `Data Source=<config>/renzo.db` | The SQLite database. |
| `StorageFolder` | from `RENZO_STORAGEDIR`, or `/series` in Docker | Library root. |
| `ImportFolder` | from `RENZO_IMPORTDIR`, or `/import` in Docker | Folder the import wizard scans. |
| `BridgeFolder` | `<config>/mihon` | Extension engine data: installed extensions, their settings, the Chromium runtime, cookies. |
| `ThumbCacheFolder` | `<config>/thumbs` | Cover and thumbnail cache. |
| `CacheCheckInDays` | `7` | Age after which cached thumbnails are re-checked. |
| `TempFolder` | empty (system temp) | Scratch space for the extension engine and the OPDS page cache. |
| `AllowedOrigins` | empty | Seeds the Allowed Origins setting on first start only. |
| `Mcp:Enabled` | `true` | `false` turns the MCP endpoint off (it answers 404). Read on every request, so no restart is needed. |
| `Authentication:SessionExpirationHours` / `RememberMeExpirationDays` | `24` / `90` | Seed values for the matching settings. |
| `FirstTimeSettings:*` | see above | Seeds every server setting on first start. |
| `JwtSecret` | generated | Signing key for sign-in tokens. Generated on first start; never share it. Changing it signs everyone out. |
| `Scrobbling:ProxyUrl` | an external auth broker | Where AniList and MyAnimeList sign-in is brokered. Set it to `http://127.0.0.1:5050` to use the helper bundled in the container with your own app credentials; see [Tracker OAuth](#tracker-oauth-anilist-and-myanimelist). |
| `Scrobbling:LocalProxyUrl` | `http://127.0.0.1:5050` | The bundled OAuth helper. Browser callbacks to `/oauth/*` are forwarded here. |
| `Scrobbling:Proxy:InstanceKey` | generated | Identifies this server to the OAuth broker. |
| `Scrobbling:MangaDex:ClientId` / `ClientSecret` / `ApiKey` | none | Optional server-wide MangaDex API client. |
| `SourceIdFollow` | `log` | When an extension update changes a source's internal ID: `log` only reports what would be re-pointed; `apply` re-points library rows to the new ID automatically. See [Features → Source moves](Features#source-domain-and-id-changes). |
| `FallbackReadState` | `false` | OPDS read-state compatibility switch for some readers. |
| `OpdsTempCacheMaxChapters` | `50` | Chapters kept in the OPDS page-streaming cache. |
| `SupportProgressionClients` | empty | OPDS clients, matched by User-Agent, to treat as supporting OPDS Progression. |
| `UseHttpsRedirection` | `false` | Redirect HTTP to HTTPS. Leave off behind a TLS-terminating reverse proxy. |
| `ForwardedHeaders:KnownProxies` | empty | IP addresses of reverse proxies on **other** machines whose `X-Forwarded-For` and `X-Forwarded-Proto` headers are trusted. Loopback is always trusted, so a proxy or tunnel on the same machine needs nothing here. As an environment variable: `ForwardedHeaders__KnownProxies__0=<proxy IP>`. See [Installation → Reverse proxy](Installation#reverse-proxy). |
| `Serilog:*` | file sink | Logging; see [Logs](#logs). |

### Tracker OAuth (AniList and MyAnimeList)

AniList and MyAnimeList sign-in goes through an OAuth broker at `Scrobbling:ProxyUrl`. The container also includes its own helper on `127.0.0.1:5050`. To use it with your own provider apps:

1. Register an API client with each provider:
   - AniList: *Settings → Developer*
   - MyAnimeList: *API config*
2. Set each client's redirect URI to your public address:
   ```
   https://manga.example.com/oauth/anilist/callback
   https://manga.example.com/oauth/myanimelist/callback
   ```
3. Give the container the credentials and point the backend at the bundled helper:
   ```yaml
   environment:
     - Scrobbling__ProxyUrl=http://127.0.0.1:5050
     - ProviderCredentials__AniList__ClientId=<your client id>
     - ProviderCredentials__AniList__ClientSecret=<your client secret>
     - ProviderCredentials__MyAnimeList__ClientId=<your client id>
     - ProviderCredentials__MyAnimeList__ClientSecret=<your client secret>
   ```
   The helper also accepts `PROXY_ANILIST_CLIENT_ID` / `PROXY_ANILIST_CLIENT_SECRET` and the matching `PROXY_MYANIMELIST_*` names. Those take priority over the `ProviderCredentials__*` forms.
4. Open the web UI through that public address when linking. The redirect URI is built from the address the browser is using.

The helper keeps OAuth state in memory only, for 15 minutes, and writes nothing to disk. Kitsu and MangaDex don't use it: users sign in to those directly from **Account → Trackers**.

### Logs

Logs go to `<config>/logs/log-YYYYMMDD.txt`. A new file starts each day, and 30 files are kept. The default level is `Information`, with `Microsoft` and `System` at `Warning`. To get more detail from one area, raise its level in `appsettings.json`:

```json
"Serilog": {
  "MinimumLevel": {
    "Default": "Information",
    "Override": { "Microsoft": "Warning", "System": "Warning" }
  }
}
```

The extension sidecar's own output goes to `renzo-sidecar-jvm.log` in the system temp folder (`/tmp` in the container). The previous run is kept as `.prev`.

---

## Environment variables

### Paths

| Variable | Default | Meaning |
|---|---|---|
| `RENZO_DATADIR` | `/config` in Docker | Config directory. |
| `RENZO_STORAGEDIR` | `/series` in Docker | Library root. Applied on every start, **only if the directory exists**. |
| `RENZO_IMPORTDIR` | `/import` in Docker | Import folder. Applied only if the directory exists. |

### Container

| Variable | Default | Meaning |
|---|---|---|
| `PUID` / `PGID` | `99` / `100` | User and group the server runs as. On start, the entrypoint changes the owner of anything in `/config` not already `PUID:PGID` and makes sure that user can read and write it. It never loosens or narrows other permissions. |
| `UMASK` | unset | Optional umask for files the server creates, for example `002` for group-writable files. |
| `TZ` | container default | Time zone. |

### Container and sidecar

The extension engine runs as a separate JVM process (the *sidecar*), started and watched by the server. These variables tune it. The image defaults are chosen to fit together inside a 16 GB container; see [Installation → Memory and process limits](Installation#memory-and-process-limits-and-why-they-matter).

| Variable | Code default | Image default | Meaning |
|---|---|---|---|
| `RENZO_SIDECAR_THREADS` | 16 | 48 | Sidecar worker threads. Downloads, the reader and background jobs all share them. |
| `RENZO_SIDECAR_PER_SITE` | max(4, threads ÷ 6) | (8) | Concurrent calls to one site, so one slow site can't take every worker. |
| `RENZO_SIDECAR_CALL_TIMEOUT_S` | 110 | | Hard limit on one source call, in seconds. |
| `RENZO_SIDECAR_XMX` | `1500m` | `1500m` | JVM maximum heap. |
| `RENZO_KCEF_MAX_LIVE` | 4 (2–64) | 4 | Embedded Chromium browsers kept alive at once. Each costs about a dozen processes. |
| `RENZO_KCEF_RENDERER_CEILING` | 40 | | Renderer processes at which the oldest idle ones are closed. `0` turns it off. |
| `RENZO_SIDECAR_MAX_HELPERS` | 60 | 60 | Live Chromium helper processes at which the sidecar is recycled. `0` turns it off. |
| `RENZO_SIDECAR_MAX_ZOMBIES` | 1000 | | Exited-but-unreaped helpers at which the sidecar is recycled. `0` turns it off. |
| `RENZO_SIDECAR_WATCHDOG_SECONDS` | 15 | | Health check interval. `0` disables the watchdog. |
| `RENZO_SIDECAR_WATCHDOG_PROBE_SECONDS` | 10 | | Timeout for one health check. |
| `RENZO_SIDECAR_WATCHDOG_FAILURES` | 4 | | Failed health checks in a row before the sidecar is restarted. |
| `RENZO_SIDECAR_WEDGED_SECONDS` | 300 | | How long every worker can be busy with nothing completing before the sidecar counts as stuck. |
| `RENZO_SIDECAR_BROWSER_CANARY_MINUTES` | 10 | | How often the watchdog checks that the embedded browser can still run a script (it opens a blank page and evaluates `1+1`). No answer restarts the sidecar. `0` turns it off. |
| `RENZO_SIDECAR_RECYCLE_HOURS` | 24 | | A sidecar up this long is restarted at the next moment no work is running on it, before its browser can wedge. `0` turns it off. |
| `RENZO_CF_BUILTIN` | on | | Set to `0` to turn off the built-in Cloudflare solver and rely on FlareSolverr only. |
| `RENZO_SIDECAR_NO_JCEF` | off | | Set to `1` to run without the embedded browser. Sources that need one will fail. |
| `RENZO_SIDECAR_PORT` | 9834 | | Sidecar port, on `127.0.0.1`. |
| `RENZO_SIDECAR_STATUS_PORT` | sidecar port + 1 | | Status listener for the watchdog, on `127.0.0.1`. |
| `RENZO_SIDECAR_JAVA` | `java` | `java` | Java 21 executable. |
| `RENZO_SIDECAR_JAR` | `sidecar/AndroidCompat-1.0-all.jar` | `/app/sidecar/AndroidCompat-1.0-all.jar` | Sidecar jar. |
| `RENZO_ENJARIFY_DIR` | none | `/app/sidecar/enjarify` | The APK-to-jar converter used when installing extensions. |
| `RENZO_PYTHON` | `python3` | | Python used to run that converter. |
| `RENZO_SIDECAR_LDPATH` | empty | the JDK 21 amd64 `lib` folder | **Replaces** `LD_LIBRARY_PATH` for the JVM. |
| `RENZO_SIDECAR_SECRET` | set by the server | | Don't set it. The server makes a new one each time it starts the sidecar and passes it to the JVM only. See [Architecture → The sidecar secret](Architecture#the-sidecar-secret). |
| `DOTNET_GCHeapHardLimitPercent` | none | `0x32` (50%) | The .NET heap's share of the container memory limit. |

### Tracker OAuth helper

| Variable | Meaning |
|---|---|
| `ProviderCredentials__AniList__ClientId`, `__ClientSecret` | AniList API client for the bundled helper. |
| `ProviderCredentials__MyAnimeList__ClientId`, `__ClientSecret` | MyAnimeList API client. |
| `PROXY_ANILIST_CLIENT_ID`, `PROXY_ANILIST_CLIENT_SECRET`, `PROXY_MYANIMELIST_CLIENT_ID`, `PROXY_MYANIMELIST_CLIENT_SECRET` | Alternative names, which win over the above. |

Use them together with `Scrobbling__ProxyUrl=http://127.0.0.1:5050`, as described above.

---

## Files in the config directory

```
appsettings.json            low-level settings (contains generated secrets)
renzo.db, -wal, -shm        SQLite database
Backups/backup-<time>.db    weekly copy of the database (the newest one is kept)
logs/                       daily server logs, 30 kept
wwwroot/                    the web UI, unpacked from the server binary when it changes
thumbs/                     cover/thumbnail cache
Downloads/                  work area for chapters being downloaded
site-logins.local.json      users' paid-site logins (sensitive)
source-hosts.local.json     known source domain moves
source-id-follow.*          state and undo log for source ID changes
mihon/                      extension engine
  preferences.json          FlareSolverr and SOCKS settings handed to the engine
  extensions/               installed extensions, each version in its own folder
  android/sidecar/
    settings/               each source's settings (source_<id>.xml) and the cookie store
    jcef/                   the Chromium runtime, downloaded on first use
    diagnostics/            sidecar logs saved when the watchdog restarts it
```

The database backup is a convenience, not a backup strategy. Copy the whole config directory somewhere else as well, ideally with the container stopped.

## Files in the library

```
<library>/<username>/[<Category>/]<Series>/
  renzo.json                 series metadata and each user's read state
  cover.jpg                  cover
  [Source][en] Title 012.cbz chapters (CBZ, with ComicInfo.xml inside)
```

- Each user's series live under their own username folder.
- Chapters are written as `.cbz`. The importer and reader also accept `.zip`, `.cbr`, `.rar`, `.cb7` and `.7z`.
- File names carry the source (and scanlator), the language, the title and a zero-padded chapter number.
- `ComicInfo.xml` records title, number, page count, genres, age rating, language, source and scanlator, and marks manga as right-to-left.
- `renzo.json` is what lets the import wizard rebuild a library, including who read what, after a database loss.
