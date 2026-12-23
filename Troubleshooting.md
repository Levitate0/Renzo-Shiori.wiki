# Troubleshooting

Each section below is a failure mode that has actually happened, what causes it, what the server now does about it, and what to check. Quoted log lines are the exact messages to search for.

## Where to look first

| What | Where |
|---|---|
| Server log | `<config>/logs/log-YYYYMMDD.txt`, and `docker logs renzo-shiori` |
| Extension sidecar log | `/tmp/renzo-sidecar-jvm.log` inside the container (`.prev` is the previous run). It is lost when the container is recreated. |
| Sidecar thread dumps | `<config>/mihon/android/sidecar/diagnostics/wedged-*.log`, the newest 5 |
| Engine and queue health | **Status** page, or `GET /api/system/health` (Owner). Shows whether the sidecar is responding, busy workers, heap, browser helper counts, restarts and the last restart reason, plus download queue counts. |
| Source health | **Sources → Health** tab |
| Version | `GET /api/system/version` |
| Slow requests | Any `/api` request taking 2 seconds or more is logged as `Slow request GET /api/… -> 200 in 3.4s` (path, status, time; `(client gave up)` when the app stopped waiting). Query strings are never logged. |

To get more detail in the log, set `Serilog:MinimumLevel:Default` to `Debug` in `<config>/appsettings.json`, or pass `Serilog__MinimumLevel__Default=Debug` as an environment variable, then restart. The sidecar's own output also reaches the server log at Debug level, prefixed `[sidecar]`.

---

## The container restarts with "Out of memory." but memory isn't full

**Symptom:** the container restarts in a loop. The log ends with `Out of memory.`, the exit code is 0, `OOMKilled` is false, and memory use is well under the limit.

**Cause:** the container ran out of **pids**, not memory. The `pids` limit counts every thread. When .NET can't create a thread, it aborts with a message that reads like a heap problem. The usual driver is the embedded Chromium: each browser brings about a dozen helper processes with about 30 threads each.

**What the server does:** it keeps at most 4 browsers alive (`RENZO_KCEF_MAX_LIVE`), closes idle ones after 5 minutes, reaps leftover renderer processes, and recycles the whole sidecar if helpers exceed 60 or zombies exceed 1000. The log says `Restarting sidecar: N leaked browser helper processes (limit 60)`.

**What to do:**

- Compare the container cgroup's `pids.current` with `pids.max`. Use the cgroup's `memory.current`, not summed process RSS, which double-counts Chromium's shared memory.
- Give the container a generous `pids` limit. The reference deployment uses `6000`; see [Installation](Installation#memory-and-process-limits-and-why-they-matter).
- Check `browserHelpers` and `zombieHelpers` in `/api/system/health`.

## The host runs out of memory or swaps heavily

**Cause:** the .NET server garbage collector sizes its heap from the container's memory limit. With no limit, or a huge one, it grows into memory the JVM and browsers need.

**What to do:** always set a `memory` limit. The image caps the .NET heap at 50% of it (`DOTNET_GCHeapHardLimitPercent=0x32`), and the JVM at `RENZO_SIDECAR_XMX` (1500 MB). The rest is for the browsers. All three can be overridden without rebuilding.

## Auto-buy and browser-based sources fail, but everything else works

**Symptom:** every auto-buy ends "unavailable", sources that need the embedded browser (Cloudflare checks, browser sign-ins) fail, while plain sources and the reader keep working.

**Cause:** the embedded Chromium has stopped running pages: it no longer launches renderer processes, so every page starts but never finishes. The extension engine itself stays responsive, so the ordinary health check can't see it. The sidecar log shows `A destroyed WebView's browser still hasn't finished creating after 5 min` and `renderers=0`.

**What the server does (1.6.8+):** every 10 minutes it checks that the browser can run a script on a blank page, and restarts the sidecar if it can't. It also restarts a sidecar that has been up 24 hours while idle, which prevents the wedge, and auto-buy checks the browser itself when a purchase attempt comes back empty.

**Manual check:** call the sidecar's `/webview/script` with `{"url":"about:blank","steps":[{"js":"1+1","timeoutMs":"8000","pollMs":"500"}]}`. It should answer `"results":["2"]` within a few seconds. See [Calling the sidecar by hand](#calling-the-sidecar-by-hand) for how.

## Auto-buy says "signed-out" although the site login is fine

**Symptom:** the log reads `Auto-buy <series> ch N on <site>: failed signed-out (browser sign-in: …)` while Site Logins shows the login as OK.

**Cause:** some sites decide "signed in" from their own page storage, which only the embedded browser has, so auto-buy signs in through the site's own form. EZmanga's page asks who you are only while its `auth-hint` flag is `1`. Before 1.6.12 that sign-in could not stick: opening a page pushed the server's own login cookies into the browser as a second copy, and EZmanga sets its cookies with a different scope (`Domain=vapi.ezmanga.org`), so the site could not replace them. EZmanga keeps one session per account: the browser's sign-in ended the server's session, and the browser kept sending the dead copy, so EZmanga answered 401.

**What the server does (1.6.12+):** the browser sign-in first clears the site's cookies in the browser (Cloudflare's are kept). Afterwards it copies the new session into the server's cookie jar, so the purchase check reads with it.

**Also (1.6.13+):** whenever the server's cookies go into the browser, any other copy of the same cookie for that host is removed first, so a site never sees two sessions. Philia Scans showed the same problem without a sign-in step: its unlock button sent the browser to the login page.

**What the log says (1.6.11+):** `browser sign-in: signed in` or `refused, site said "…"` with the site's own message, plus `cleared first: name@domain, …` (cookie names only, never values). A wrong password reads `Invalid email or password` on EZmanga; `Unauthorized` means the login was accepted and the next check failed.

## Sources stop working, searches return nothing, reads fail in bursts

**Symptom:** Add Series finds nothing while Browse still shows titles, because Browse reads cached rows. Source calls hang, or reads and downloads fail together and then recover.

**Cause:** the extension sidecar is restarting, stuck, or failed to start.

**What the server does:** a watchdog probes the sidecar every 15 seconds on a separate status port. After 4 failed probes, or if every worker has been busy with nothing completing for 5 minutes, it saves a thread dump and restarts the sidecar. Repeated restarts back off up to 5 minutes. After each restart, the network settings (FlareSolverr, SOCKS, per-host limit) are pushed again.

**Log lines:**

```
Started sidecar JVM (pid …)
Sidecar ready on 127.0.0.1:…
Sidecar probe failed (…)
Restarting sidecar: …
Saved the sidecar's thread dump to …
Sidecar process exited (code …)
Sidecar has restarted N times without a healthy period
JVM sidecar failed to start
Failed to push network settings … (Cloudflare bypass will be OFF)
```

**What to check:**

- If it **never starts**: the image must contain `/app/sidecar/AndroidCompat-1.0-all.jar`. A home-built image without it boots, but supports no sources (see [Development](Development#2-sidecar-jar-only-needed-when-the-image-is-built-or-when-the-kotlin-side-changed)). On a non-amd64 host, see [Why amd64 only](Installation#why-amd64-only).
- If it **restarts often**: read the newest `diagnostics/wedged-*.log` to see what the workers were doing. A common cause is slow DNS (next section) or one very slow site.

## Calling the sidecar by hand

Since 1.6.9 the sidecar only answers requests that carry its per-launch secret (see [Architecture → The sidecar secret](Architecture#the-sidecar-secret)). A plain request gets `401`. A `GET`, or a body that isn't `application/json`, gets `405` or `415`.

The secret is only in the JVM's environment, and it changes every time the sidecar restarts. To call it from inside the container:

1. Open a shell **as the server's user** (`PUID`, 99 by default). Root in the container can't read another user's process environment.
   ```bash
   docker exec -it -u 99 renzo-shiori sh
   ```
2. Read the secret from the JVM's `/proc/<pid>/environ`:
   ```bash
   pid=$(pgrep -f AndroidCompat-1.0-all.jar | head -n1)
   key=$(tr '\0' '\n' < /proc/$pid/environ | sed -n 's/^RENZO_SIDECAR_SECRET=//p')
   ```
3. Send it as `X-Renzo-Sidecar-Key`, with `POST` and `Content-Type: application/json`. The image has no `curl`, so use `python3`:
   ```bash
   python3 - "$key" <<'PY'
   import sys, urllib.request
   req = urllib.request.Request(
       "http://127.0.0.1:9834/webview/script",
       data=b'{"url":"about:blank","steps":[{"js":"1+1","timeoutMs":"8000","pollMs":"500"}]}',
       headers={"X-Renzo-Sidecar-Key": sys.argv[1], "Content-Type": "application/json"},
       method="POST")
   print(urllib.request.urlopen(req, timeout=30).read().decode())
   PY
   ```

Don't paste the secret anywhere. It stops working at the next sidecar restart anyway.

## Everything is slow, and many sources time out together

**Cause, seen in practice:** the container's DNS resolver is dead or slow, so every host lookup costs several seconds. Source calls stack up, workers stay busy, and the watchdog starts restarting the sidecar.

**What to check:**

- Time a lookup from inside the container: `docker exec renzo-shiori getent hosts example.com`.
- Look at `/etc/resolv.conf` in the container, and any `dns:` entries in your compose file. Remove a dead resolver.
- Log hints: `Sidecar probe failed … all N workers busy, nothing completed for …s`, and `Live catalog fetch for source … still running after …ms`.

## Cloudflare: "wants a person" or "blocks this server"

**What the server does:**

1. The **built-in solver** opens the site in the embedded Chromium and waits for the challenge to clear. It solves once per site, then reuses the clearance cookie with the same browser user agent. If a site keeps challenging, its requests are carried through Chromium itself, for 6 hours at a time.
2. If **FlareSolverr** is enabled in Settings, it is used as a fallback. If it can't be reached, it is skipped for 2 minutes: `External Cloudflare solver unreachable at … skipping it for 2 min`.

**Messages you may see:**

- `Cloudflare on <host> wants a person to pass its check … retrying in 30 min`: the site shows an interactive check (Turnstile) that can't be passed automatically. The source is re-tried every 30 minutes, and downloads step down to other sources meanwhile.
- `Cloudflare blocks this server on <host> ("you have been blocked")`: the site blocks your IP. Try a SOCKS proxy (Settings → SOCKS) or another source.

**Notes:**

- Covers from Cloudflare-protected sites are fetched by the server itself, which needs FlareSolverr enabled for those. Since 1.6.9 a cover is never solved in the built-in browser, so without FlareSolverr such a cover stays blank.
- If a **site login** is behind a captcha, sign in in your own browser and paste the site's session cookie under **Account → Site logins** (Owner only). Cloudflare's own cookies (`cf_clearance`, `__cf_bm`) are deliberately stripped from pasted cookies; pasting them doesn't get past a challenge.
- `RENZO_CF_BUILTIN=0` turns the built-in solver off, if you want to rely on FlareSolverr alone.

## Downloads aren't progressing

Start with the queue's health line, logged once a minute:

```
Queue Downloads: 10/10 slots held, picker offered -1.
```

- **All slots held** (`-1` means the picker wasn't even asked): downloads are running. Check whether they're slow or stuck. A job running past 20 minutes has its slot reclaimed: `Reclaimed N job slot(s) in queue …`.
- **Free slots and `picker offered 0`:** nothing is due. Everything waiting is scheduled for later or backed off.

Common reasons a chapter isn't downloading:

| Reason | What you'll see | What to do |
|---|---|---|
| *Auto-download new chapters* is off | New chapters appear but never queue | Settings → Downloads |
| The source keeps failing | `Stepped <Source> down … until … (<reason>, step-down #n)`, and the chapter moves to the next source | Check **Sources → Health**; consider [migrating](Features#source-migration) |
| Retries exhausted on every source | `Max retries reached for chapter … Giving up; scans leave it alone for …` (backs off from 6 hours to 7 days) | Fix the cause, then **Queue → Retry all** |
| Paid chapter, not owned | `… is locked on <source> (requires purchase) — not retrying.` | Nothing, if another source has it free: it moves there (1.6.46+). Otherwise buy it, then **Check purchases** on the series. With a site login, locked chapters are re-checked every 12 hours. |
| The page list was only an ad banner, or no page was an image | `None of the N pages of chapter … is an image; not saving it` | Nothing; the next source is tried |
| A source has delivered nothing for an hour | The rebalancer moves its waiting chapters to sources that are delivering | Nothing |

Step-downs are kept in memory, so a restart gives every source a fresh chance.

## After a reboot, the server stops at start-up, or the library looks empty

**Cause:** the library is on a network or pooled mount (NFS, SMB, mergerfs…) that wasn't ready when the container started. With no files visible, a verify pass would conclude every chapter had been deleted.

**What the server does:**

- If the database has series but the library has no archives, it **shuts itself down**: `No archive files found in the storage folder. But database has content, shutting down...`. With `restart: unless-stopped`, Docker retries until the mount is there.
- The library verify skips a missing or empty library (`Skipping full integrity verification: storage folder '…' is missing or empty`) and any series whose folder is missing (`Skipping integrity verify for series …`).
- Read state is never written into a series folder that isn't there.

**What to do:** make the container start after the mount, for example with a systemd dependency or a compose `depends_on` on the mount service.

## Renames or moves fail with "Permission denied" (EACCES)

**Cause:** the server runs as `PUID:PGID`, and needs to rename and move series folders: when a category changes, during the Windows-safe name repair, and during migration. Library folders that aren't writable by that user or group fail.

**What to do:** run as the user who owns the library, or make the folders group-writable and setgid:

```bash
find /path/to/library -type d -exec chmod 2775 {} +
```

## All chapters of a series suddenly show as unread

**Cause, fixed in 1.6.4:** a `renzo.json` that couldn't be read once (for example, during a mount hiccup) was remembered as "nothing read", and the next progress save wrote that empty state back.

**What the server does now:**

- A failed read is never cached.
- Every save merges just the one chapter that changed, under a file lock.
- Nothing is written into a missing series folder.
- A `renzo.json` that exists but can't be parsed is **never overwritten**: `renzo.json at … exists but could not be read; refusing to overwrite it.`

**What to do:** search for `Error parsing renzo.json at`. If a file is corrupt, restore it from a backup rather than deleting it: it holds every user's read state for that series.

## The reader shows 404 for a chapter

| Cause | Log line | Fix |
|---|---|---|
| The database says downloaded, but the file is gone | `Reader: "<file>" of "<title>" is recorded as downloaded but is not on disk` | Automatic: the server reconciles the whole series against disk, then streams and re-downloads the missing chapters |
| No source can provide the chapter | `Stream: ch N of "…" 404s — no capable source. X source(s), Y usable remotely, Z listing this chapter.` | Scan the series for new chapters, or add another source |
| A stale file name in the client | `Reader: 404 for "…" — not a chapter file of …` | Reload the series |

A chapter that fails to load because of a timeout, Cloudflare or a sidecar restart is **not** shown as "paid". The buy screen appears only when a source explicitly says the chapter is locked. Use **Switch source** in the reader to try the chapter from another source.

## The web UI didn't change after an upgrade

The UI is embedded in the server and extracted to `<config>/wwwroot` when its hash changes. Open web pages reload by themselves when `/api/system/version` reports a new `build`.

- Hard-refresh the browser. HTML is never cached, but a service worker or proxy might be.
- If you build the image yourself, `wwwroot.zip` must be created **before** `dotnet publish`, together with a fresh `wwwroot.sha256`. See [Development](Development#1-web-ui-then-wwwrootzip).
- To force re-extraction, delete `<config>/wwwroot/wwwroot.sha256` and restart.

## Browse or the library is slow, or Browse returns errors

**Cause:** SQLite's query planner had no statistics, so on a large catalogue it chose a plan that sorted every row for each page: seconds instead of milliseconds.

**What the server does:** it runs `PRAGMA optimize` on every start and daily.

**What to do after restoring or copying a database:** restart once. To check, `SELECT count(*) FROM sqlite_stat1;` should be non-zero.

**Also:** Browse's 18+ check matches titles case-insensitively. Before 1.6.7 that scanned the whole catalogue on every page (20 seconds or more with a cold disk cache). The server now creates the index `IX_LatestSerie_TitleLower` at startup. If Browse is slow, check that it exists: `SELECT name FROM sqlite_master WHERE name='IX_LatestSerie_TitleLower';`. The `Slow request` log lines show which call is slow.

## The library won't open on Windows

**Cause:** a series folder adopted from an existing library contained characters Windows forbids, such as `:`.

**What the server does:** at start-up, it renames such folders, replacing the characters with look-alikes and trimming trailing dots and spaces, and updates the database. It logs `Windows-safe path repair: N series folder(s) renamed, M left alone.` If both the old and new names exist, it leaves them alone and asks you to merge them by hand.

## "Only the owner can …" or 403 after upgrading to 1.6.9

1.6.9 moved several actions up a level. A `403`, or a button that has disappeared, is expected for:

| Action | Now needs |
|---|---|
| Installing an extension from an APK file, sideloading one, forcing a reinstall | Owner |
| Opening or saving an extension's settings | Owner |
| The ComicVine API key | Owner |
| Site logins, and with them auto-buy | Owner |
| Import Series (the setup and import wizard) | Owner |
| Installing an extension nobody has installed yet | Manager |
| Inviting or resetting an Admin, making someone an Admin | Owner |
| MCP `update_settings` and `set_extension_preferences` | Owner |

Everyone can still turn on an extension that is already installed. See [Security](Security).

## "Too many failed attempts" at sign-in

Sign-in locks for 15 minutes after 10 wrong passwords from one address. The lock is per name **and** address, so it only affects the address the failures came from. If many addresses fail together (50 in all), the account is also locked for addresses it has never signed in from; your usual devices still get in. A restart clears every lock.

If every user is locked at once, the server probably sees all clients as one address: your reverse proxy isn't trusted. See [Installation → Reverse proxy](Installation#reverse-proxy).

## A cover never appears

- The server only fetches covers from public internet addresses, at most 20 MB, and checks every redirect. A cover on a LAN or loopback address is refused: `Not fetching the image for … its host is not a public internet address.`
- Only real image bytes are cached. A URL that answers with a web page is refused: `Not caching the image for … the response is not an image`.
- A failed cover is left alone for 30 minutes before it is tried again.
- For Cloudflare-protected covers, see [Cloudflare](#cloudflare-wants-a-person-or-blocks-this-server).

## Backup import is refused

- `That backup is too large to import (…)`: the backup expands past 64 MB, or has more than 20,000 series, 10,000 read chapters in one series, or 500,000 in all.
- `A backup import is already running for your account.` or `Other backup imports are running.`: wait for it to finish. One import per account runs at a time, and two across the server.

## Backups and restores

- A database copy is written weekly to `<config>/Backups/` (newest only). This needs free space about the size of the database.
- To restore: stop the container, copy the backup over `renzo.db`, delete `renzo.db-wal` and `renzo.db-shm`, and start again. Migrations run automatically.
- Keep a real backup of the whole config directory too. It holds extensions, site logins, generated secrets and settings that aren't in the database.

## Reporting a problem

Open an issue at [github.com/Levitate0/Renzo-Shiori/issues](https://github.com/Levitate0/Renzo-Shiori/issues) with:

- the version (`/api/system/version`)
- the relevant lines from the server log, and if it's an extension problem, from `/tmp/renzo-sidecar-jvm.log`
- the source or extension involved

**Remove cookies, tokens, passwords and your OPDS address from anything you paste.**
