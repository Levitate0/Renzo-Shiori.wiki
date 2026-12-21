# API Reference

Renzo Shiori's web UI and [Renzo Hub](https://github.com/Levitate0/Renzo-Hub) both use the same HTTP API, served on port `9833`. This page lists every route the server exposes, grouped by controller, as of version 1.6.9.

The API is internal to the project's clients, not a versioned public API. Routes and payloads can change between releases.

## Conventions

- **JSON field names are PascalCase by default.** The server uses no naming policy. Fields without an explicit `[JsonPropertyName]` go over the wire exactly as declared in C#, for example `Number` on a chapter. Many DTOs do set camelCase names explicitly, so check the model in `RenzoBackend/Models/Dto/` when in doubt.
- **Chapter numbers are decimals** (`22.5`). Keep them as `double` or `decimal` on the client. Never pass them through a 32-bit float.
- **Every `/api/*` response is `Cache-Control: no-store`.**
- **`viewAll=true`** appears on many list endpoints. It only has an effect for an **Owner**, who can then see every user's library. Other users always see their own.
- Request bodies that fail model binding get a standard `400` validation problem, and the server logs which field failed.
- **Page sizes are capped.** A larger `count` or `limit` is cut down to the cap: Browse (`/api/serie/latest`) 200, Updates 1000, History 500, the download queue 5000. A negative `start` counts as 0.
- **A call above your level** answers `403`. Many give a reason, such as `Only the owner can force a reinstall.`
- **Image and page responses** (`/api/image/*`, the reader's page routes) carry `X-Content-Type-Options: nosniff` and `Content-Security-Policy: default-src 'none'; sandbox`. Anything that isn't a real image is served as `application/octet-stream`.

## Authentication

### Permission levels

| Level | Value | Typical use |
|---|---|---|
| User | 0 | Reads, adds to and manages their own library |
| Manager | 1 | Also adds and changes series, installs new extensions, manages extension versions, migration and source health |
| Admin | 2 | Also manages Users and Managers, deletes series, uninstalls extensions |
| Owner | 3 | Everything, including server settings, extension APKs and extension settings, site logins, the ComicVine key and the import wizard. Can view every user's library. Only the Owner manages Admins. |

In the tables below, **Auth** means:

- **public**: no sign-in needed
- **user**: any signed-in user
- **Manager / Admin / Owner**: that level or higher
- **own library**: the endpoint also checks that the series belongs to the caller (Owners can access any)
- **rate limited**: the login rate limit applies, 5 requests per minute per IP

The client IP is the connecting address. `X-Forwarded-For` is only used when the request comes from the same machine (loopback), or from an address listed in `ForwardedHeaders:KnownProxies`. See [Configuration](Configuration#appsettingsjson).

### Authentication on (the normal setup)

1. `POST /api/auth/login` with `username`, `password` and `rememberMe`. It returns an **access token**, a JWT whose lifetime is the *Session expiration* setting (default 24 hours).
2. Send it on every request as `Authorization: Bearer <token>`.
3. With `rememberMe`, the server also sets an HttpOnly `refresh_token` cookie scoped to `/api/auth/refresh`. It lasts *Remember me expiration* (default 90 days). `POST /api/auth/refresh` exchanges it for a new access token and **rotates** the cookie. Each device keeps its own session. A client that presents the token it was just given a moment ago, for example after a crash or a race between two requests, still gets a valid answer. Signing out, or revoking the device under `/api/auth/devices`, ends that session.
   A refresh token that has already been replaced, presented again after that grace, means the token was copied. The server then ends the whole session, and that device has to sign in again.
4. Where a header can't be sent, such as `<img src>` URLs and SignalR WebSocket upgrades, use a short-lived **image token** from `GET /api/auth/image-token` (valid 15 minutes) as `?token=` (images) or `?access_token=` (SignalR). The `?token=` form only works on `GET`/`HEAD` of `/api/image/*`, `/api/reader/page`, `/api/reader/stream/page` and `/api/reader/preview/page`; anywhere else it is ignored.

Repeated wrong passwords lock sign-in (`429` with `Retry-After`):

- **Per name and address:** 10 failures from one address lock that name for that address for 15 minutes. Someone guessing the Owner's password only locks themselves out.
- **Per account:** 50 failures from all addresses lock the account for 15 minutes, but only for addresses it has never been used from. An address where the account signed in since the last restart, or that has a live remembered session, still gets in with the right password.

Lockouts are kept in memory, so a restart clears them.

**Older sign-ins end at once** when your password changes (change, reset or set-password link), when your level changes, or when you are deactivated. Access tokens issued before that stop working straight away, not at expiry. `POST /api/auth/change-password` returns a fresh `token` for the device that made the change.

### Authentication off

When **Settings → Security → Authentication** is off, nobody signs in. A client picks a user with the `X-Renzo-User: <username>` header (the web UI's user picker does this), and requests without a user are treated as a guest with full access. Only run with authentication off on a network you trust completely.

### OPDS and MCP

OPDS and MCP don't use tokens. Each user has a long random **secret path**, shown on their Account page, and requests under it act as that user. The secret is the credential: treat the URL like a password. The API only ever returns it to its own user; for anyone else the `opdsPath` field is blank. An Admin can regenerate it with `POST /api/users/{id}/regenerate-opds`, which revokes the old path without showing the new one. Below it is written `{secretPath}`.

---

## Auth: `/api/auth`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/auth/status` | public | Whether authentication is on and whether any users exist. With authentication off, also returns the user list for the picker (OPDS paths are blank there). | |
| POST | `/api/auth/login` | public, rate limited | Password sign-in. Returns the access token and user. | body `username`, `password`, `rememberMe` |
| POST | `/api/auth/select-user` | public | Pick a user when authentication is off. | body `username` |
| POST | `/api/auth/refresh` | public (cookie) | Rotate the refresh cookie and get a new access token. | cookie `refresh_token` |
| POST | `/api/auth/logout` | user | End this device's session and clear the cookie. | |
| GET | `/api/auth/me` | user | Your profile. | |
| PUT | `/api/auth/me` | user | Update your avatar, email and preferences. The preferences are a JSON string shared by all clients, so keep keys you don't recognise. Changing the email of an account that has a password needs `currentPassword` (400 with `passwordRequired: true` otherwise). | body `avatarBase64`, `avatarContentType`, `removeAvatar`, `email`, `currentPassword`, `preferences` |
| GET | `/api/auth/image-token` | user | A 15-minute token for image URLs and SignalR. | |
| POST | `/api/auth/change-password` | user, rate limited | Change your own password. Signs out your other devices and returns a fresh `token` for this one. | body `currentPassword`, `newPassword` |
| POST | `/api/auth/set-password` | public, rate limited | Set a password from an invite or reset link. Also ends remembered sessions. | body `username`, `token`, `password` |
| POST | `/api/auth/forgot-password` | public, rate limited | Email a one-hour reset link. Always returns the same message, whether or not the address is known. | body `email` |
| POST | `/api/auth/reset-password` | public, rate limited | Set a new password from a reset link. Also ends remembered sessions. | body `token`, `newPassword` |
| GET | `/api/auth/devices` | user | Your remembered devices, with the current one flagged. | |
| DELETE | `/api/auth/devices/{id}` | user | Sign one device out. | |
| POST | `/api/auth/tv/code` | public, rate limited | A TV or other device asks for a pairing code. | body `deviceName` |
| POST | `/api/auth/tv/poll` | public | The device polls. After approval it receives a session. | body `deviceCode` |
| GET | `/api/auth/tv/pending` | user, rate limited | Show which device is asking, before approving. | query `userCode` |
| POST | `/api/auth/tv/approve` | user, rate limited | Approve a pairing. The device signs in as you. | body `userCode` |
| POST | `/api/auth/tv/deny` | user, rate limited | Refuse a pairing. | body `userCode` |

## Users: `/api/users`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/users` | Admin | List users. `opdsPath` is blank except on your own row. | |
| GET | `/api/users/{id}` | Admin | One user. | |
| POST | `/api/users` | Admin | Create a user without a password, then invite them. Only the Owner can create Admins. The name must be a plain folder name (see below). | body `username`, `level` |
| PUT | `/api/users/{id}` | Admin | Change a user's level, active state, avatar or email. Admins can't edit the Owner. Only the Owner can make someone an Admin, or change another Admin's level, active state, email or avatar. A level change cancels the user's pending invite or reset link and ends their older sign-ins. | body `UpdateUserDto` |
| DELETE | `/api/users/{id}` | Admin | Delete a user. You can't delete yourself or the Owner. Only the Owner can delete Admins. | |
| POST | `/api/users/{id}/generate-invite` | Admin | Create an invite (set-password) link. For an account that already has a password, it is a reset link. Only the Owner can invite or reset an Admin. You can't reset your own password this way (`400`); use change-password. | |
| POST | `/api/users/{id}/regenerate-opds` | Admin | Give the user a new OPDS/MCP secret path. The old one stops working. The new path is only returned when it is your own. Only the Owner can do this for an Admin. | |
| POST | `/api/users/first` | public | Create the first account, as Owner. Works only while there are no users. | body `username` |
| PUT | `/api/users/{id}/claim` | public | Claim an automatically created account as Owner. Works only while there is no Owner. | |

**Usernames** are also the user's library folder. A name must be 3 to 32 characters, and can't contain `/ \ : * ? " < > |`, `..` or control characters, start or end with a space, or end with a dot. It can't differ from another user's name only by case (`409`), and can't match a folder at the top of the library that already holds files (`409`).

## Series: `/api/serie`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/serie/library` | user | Your library. | `viewAll` |
| GET | `/api/serie` | user, own library | Series details. | query `id` |
| POST | `/api/serie` | user, own library | Add a series to the caller's library (any level since 1.6.35), from the augmented search result. A storage folder that would leave the library, or belongs to another user, is refused (`400`). | body `AugmentedResponseDto` (`storageFolderPath`, `series[]`, `categories`, `preferredLanguages`, `startChapter`, `disableJobs`, …) |
| PATCH | `/api/serie` | Manager | Update a series: sources and their order, toggles and so on. | body `SeriesExtendedDto` |
| DELETE | `/api/serie` | Admin | Remove a series, and optionally its files. | query `id`, `alsoPhysical` |
| GET | `/api/serie/chapters` | user, own library | The chapter list, merged across all of the series' sources. | query `seriesId` |
| POST | `/api/serie/refresh` | Manager | Refresh metadata and look for new chapters now. | query `id`, `ifStale` |
| POST | `/api/serie/scan` | Manager | Look for new chapters on every active source of one series. | query `id` |
| POST | `/api/serie/scan-all` | Manager | Look for new chapters across the whole library ("Update now"). | |
| GET | `/api/serie/scan-status` | user | Progress of the chapter scan queue. | |
| POST | `/api/serie/update-all` | Manager | Refresh every series. | |
| POST | `/api/serie/download-all` | Manager | Queue every chapter not yet downloaded. | query `seriesId` |
| POST | `/api/serie/chapter/redownload` | Manager | Download one chapter again, optionally from a chosen source. | query `seriesId`, `chapter`, `providerId` |
| POST | `/api/serie/delete-downloads` | Manager | Delete downloaded files (all, or the listed chapters), keeping the series. | query `seriesId`; body `chapterNumbers` |
| POST | `/api/serie/check-purchases` | Manager | Check locked chapters against your site logins in the background. | query `seriesId` |
| GET | `/api/serie/check-purchases` | user | Result of the last purchase check. | query `seriesId` |
| POST | `/api/serie/auto-buy` | Manager | Per-series auto-buy: `true`, `false`, or `null` to follow your account setting. Auto-buy only ever runs on the Owner's series. | query `seriesId`; body `value` |
| POST | `/api/serie/apply-default-priority` | user | Re-order every one of your series' sources to your default source order. | |
| PUT | `/api/serie/{id}/category` | user | Move a series to a category; `null` clears it. | body `category` |
| POST | `/api/serie/recategorize` | Owner | Re-categorise the whole library in the background. | query `dryRun` |
| PATCH | `/api/serie/{id}/cadence` | Manager, own library | Override the expected release cadence, which drives the status alerts. | body `cadenceDays` |
| GET | `/api/serie/verify` | user, own library | Check the series' archives. | query `g` (series id), `force` |
| GET | `/api/serie/cleanup` | Manager, own library | Clean up the series' archives. | query `g` |
| GET | `/api/serie/updates` | user | The Updates feed: new chapters and new series. | `start`, `count`, `viewAll` |
| GET | `/api/serie/history` | user | Reading history. | `start`, `count`, `viewAll` |
| GET | `/api/serie/release-heads` | user | Latest chapter per series since a time, used for new-chapter notifications. | `since` (ISO-8601), `viewAll` |
| GET | `/api/serie/latest` | user | Browse: the cached catalogue of the latest series across sources. | `start`, `count`, `sourceId`, `keyword`, `genre[]`, `excludeGenre[]`, `excludeStatus[]` (status numbers to hide, 1.6.41+), `viewAll` |
| GET | `/api/serie/latest/genres` | user | Genre counts for the Browse filter. | |
| GET | `/api/serie/match/{providerId}` | user, own library | Chapter-matching data for a source link. | |
| POST | `/api/serie/match` | Manager, own library | Save a chapter match. | body `ProviderMatchDto` |

## Reader: `/api/reader`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/reader/chapters` | user, own library | The chapter list as the reader sees it. | query `seriesId` |
| GET | `/api/reader/chapter-info` | user, own library | Details of a downloaded chapter. | `seriesId`, `filename` |
| GET | `/api/reader/page` | user, own library | One page from a downloaded archive. | `seriesId`, `filename`, `page` |
| GET | `/api/reader/stream/pages` | user, own library | Page list for a chapter that isn't downloaded, streamed from a source. | `seriesId`, `chapter`, `refresh`, `refreshChapters`, `nextSource` (try the next source: "Switch source") |
| GET | `/api/reader/stream/page` | user | One streamed page. | `seriesId`, `chapter`, `page` |
| GET | `/api/reader/preview/chapters` | user | Chapters of a series that isn't in the library. | `mihonId` |
| GET | `/api/reader/preview/pages` | user | Pages of a preview chapter. | `mihonId`, `chapter` |
| GET | `/api/reader/preview/page` | user | One preview page. | `mihonId`, `chapter`, `page` |
| POST | `/api/reader/progress` | user, own library | Save reading position. | body `seriesId`, `chapterNumber`, `filename`, `lastReadPage`, `totalPages` |
| POST | `/api/reader/mark` | user, own library | Mark chapters read or unread. | body `seriesId`, `chapterNumbers[]`, `read` |
| POST | `/api/reader/bookmark` | user, own library | Bookmark a chapter, or remove the bookmark. | body `seriesId`, `chapterNumber`, `bookmarked` |
| POST | `/api/reader/auto-buy` | user | Buy the paid chapter on screen, in the background. Only runs for the Owner's series; for anyone else it answers status `off`, reason `not-owner`. `dryRun` (Owner only) goes through the steps without buying. | `seriesId`, `chapter`, `dryRun` |
| GET | `/api/reader/auto-buy` | user | Status of that purchase. | `seriesId`, `chapter` |
| POST | `/api/reader/trim-stream-cache` | user | Drop a series' cached streamed pages, except the listed chapters. Below Owner, only pages your own reads fetched. | body `seriesId`, `keep[]` |
| POST | `/api/reader/clear-stream-cache` | user | Clear the streamed-page cache. Below Owner, only pages your own reads fetched; the Owner clears everything. | |
| POST | `/api/reader/import-backup` | user | Import reading progress and bookmarks from a Tachiyomi/Mihon/Suwayomi `.tachibk` backup into your own library (multipart, see limits below). | form `file` |

**Backup import limits:** the upload is at most 200 MB, and it may expand to at most 64 MB. It may hold at most 20,000 series, 10,000 chapters with read state per series and 500,000 in all. Titles longer than 512 characters are skipped. A backup over a limit gets `400` with the reason. Only one import per account runs at a time, and two across the server; otherwise the answer is `429`.

## Read state: `/api/read-state`

| Method | Route | Auth | Purpose |
|---|---|---|---|
| GET | `/api/read-state/series/{seriesId}` | user, own library | Your read state for each chapter of a series. |

## Downloads: `/api/downloads`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/downloads` | user | The download queue, by status. | `status` (`Waiting`, `Running`, `Completed`, `Failed`), `limit`, `keyword`, `viewAll` |
| GET | `/api/downloads/metrics` | user | Queue counts. | `viewAll` |
| GET | `/api/downloads/series` | user, own library | Downloads for one series. | `seriesId` |
| PATCH | `/api/downloads` | user, own library | Retry or delete one failed download. | `id`, `action` (`Retry` / `Delete`) |
| POST | `/api/downloads/failed/retry` | user | Retry all failed downloads. | `viewAll` |
| DELETE | `/api/downloads/failed` | user | Clear failed downloads from the list. | `viewAll` |
| DELETE | `/api/downloads/completed` | user | Clear completed downloads from the list. Files are kept. | `viewAll` |

## Collections: `/api/favorites`

Collections (formerly "favourites") are per user and can be nested one level, as tabs with sub-lists.

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/favorites` | user | All your collections and their series. | |
| POST | `/api/favorites` | user | Create a collection, or a sub-list when `parentId` is set. | body `name`, `parentId` |
| PUT | `/api/favorites/{id}` | user | Rename a collection. | body `name` |
| PUT | `/api/favorites/order` | user | Re-order one set of siblings. Returns `409` if your copy is out of date. | body `parentId`, `ids[]` |
| DELETE | `/api/favorites/{id}` | user | Delete a collection with its sub-lists. The series stay in the library. | |
| POST | `/api/favorites/{id}/items` | user | Add a series. Adding it twice does nothing. | body `seriesId` |
| DELETE | `/api/favorites/{id}/items/{seriesId}` | user | Remove a series. | |

## Images: `/api/image`

| Method | Route | Auth | Purpose |
|---|---|---|---|
| GET | `/api/image/{key}` | user (Bearer or `?token=`) | A cached cover or thumbnail. Supports `If-None-Match` / `304`. |

## Search: `/api/search`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/search` | user | Search your enabled sources. | `keyword`, `languages` (comma-separated), `searchSources[]`, `altNames` (also match alternative titles) |
| GET | `/api/search/sources` | user | Sources available for your preferred languages. | |
| POST | `/api/search/augment` | user | Turn selected search hits into full series details for the Add Series dialog. | body `LinkedSeriesDto[]` |

## Sources: `/api/provider`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/provider/list` | user | All extensions, installed and available. | |
| POST | `/api/provider/install/{pkgName}` | Manager | Install an extension from a repository. It is enabled for whoever installs it. `force` (re-download and reinstall over the running build) is Owner only. To use an extension that is already installed, a User calls `my-sources/package` instead. | `repoName`, `force` |
| POST | `/api/provider/install/file` | Owner | Install an extension from an uploaded APK. | form `file`, `force` |
| POST | `/api/provider/uninstall/{pkgName}` | Admin | Uninstall an extension. | |
| GET | `/api/provider/preferences/{pkgName}` | Owner | An extension's settings. They can hold a source login or API key. | |
| POST | `/api/provider/preferences` | Owner | Save an extension's settings. They are shared by every user. | body `pkgName`, `preferences[]` |
| GET | `/api/provider/all-sources` | user | Every installed source, with whether you have it enabled. | |
| GET | `/api/provider/my-sources` | user | The sources you have enabled. | |
| POST | `/api/provider/my-sources/{mihonProviderId}` | user | Enable a source for yourself. | |
| DELETE | `/api/provider/my-sources/{mihonProviderId}` | user | Disable a source for yourself. | |
| POST | `/api/provider/my-sources/package/{pkgName}` | user | Enable all of an extension's sources for yourself. | |
| DELETE | `/api/provider/my-sources/package/{pkgName}` | user | Disable all of an extension's sources for yourself. | |

## Extension versions: `/api/extensions`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/extensions` | Manager | Installed extensions and every version kept locally. | |
| POST | `/api/extensions/active` | Manager | Switch to another kept version (roll back or forward). Choosing a version other than the newest pins it. | `name`, `version` |
| POST | `/api/extensions/autoupdate` | Manager | Pin an extension (stop auto-updates) or unpin it. | `name`, `enabled` |
| POST | `/api/extensions/sideload` | Owner | Install your own APK (up to 100 MB). It is pinned, and its sources are enabled for you. Loading an APK runs its code on the server, so this is Owner only. | form `file` |

## Migration: `/api/migrate`

Moves series from one source to another. All routes need **Manager**.

| Method | Route | Purpose | Key parameters |
|---|---|---|---|
| GET | `/api/migrate/sources` | Your sources, candidate targets and their measured download speeds. | |
| POST | `/api/migrate` | Start looking for matches on the target sources. | body `from`, `language`, `targets[]`, `seriesIds[]` |
| GET | `/api/migrate/current` | The most recent migration run (`204` if none). | |
| GET | `/api/migrate/{id}` | Poll a run. | |
| POST | `/api/migrate/{id}/apply` | Apply the chosen matches. | body `items[]`, `oldSource` |
| DELETE | `/api/migrate/{id}` | Discard a finished run. | |

## Source health: `/api/sources/health`

Both routes need **Manager**.

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/sources/health` | Health of each source your series use, worst first. |
| GET | `/api/sources/health/alerts` | Only the dead sources, for the alert in the top bar. |

## Trackers: `/api/scrobbler`

All routes need a signed-in user, and act on that user's own tracker accounts. `{provider}` is one of `AniList`, `MyAnimeList`, `Kitsu`, `MangaDex`, `ComicVine`.

| Method | Route | Purpose | Key parameters |
|---|---|---|---|
| GET | `/api/scrobbler/providers` | Trackers and whether you're connected. | |
| GET | `/api/scrobbler/config` | Your tracker settings (tokens are never returned). | |
| PUT | `/api/scrobbler/config` | Turn a tracker on or off, and turn automatic sync on or off. | `provider`; body `isEnabled`, `autoSync` |
| POST | `/api/scrobbler/config/{provider}/authorize` | Get the OAuth sign-in URL. | |
| GET | `/api/scrobbler/callback/{provider}` | Finish an OAuth sign-in. | `state` |
| POST | `/api/scrobbler/config/{provider}/callback` | Finish an OAuth sign-in with a code (used by native clients). | body `code`, `state`, `codeVerifier` |
| POST | `/api/scrobbler/config/kitsu/direct` | Connect Kitsu with your Kitsu login. | body `email`, `password` |
| POST | `/api/scrobbler/config/mangadex/direct` | Connect MangaDex with your personal API client. | body `username`, `password`, `clientId`, `clientSecret` |
| POST | `/api/scrobbler/config/comicvine/apikey` | Save the ComicVine API key. One key serves every user, so this is **Owner** only. | body `apiKey` |
| DELETE | `/api/scrobbler/config/{provider}` | Disconnect a tracker. | |
| GET | `/api/scrobbler/matches` | Which series are matched on which tracker. | |
| GET | `/api/scrobbler/matches/unmatched` | Series that need matching by hand. | |
| POST | `/api/scrobbler/matches/search` | Search a tracker. | body `provider`, `query` |
| POST | `/api/scrobbler/matches/auto` | Match everything automatically for one tracker. | `provider` |
| POST | `/api/scrobbler/matches/auto/{seriesId}` | Match one series automatically. | |
| POST | `/api/scrobbler/matches/confirm` | Confirm a match. | body `seriesId`, `provider`, `externalSeriesId`, `externalSeriesTitle` |
| POST | `/api/scrobbler/matches/disable` | Never track this series on this tracker. | body `seriesId`, `provider` |
| DELETE | `/api/scrobbler/matches/{seriesId}/{provider}` | Remove a match. | |
| POST | `/api/scrobbler/sync` | Sync everything now. | |
| GET | `/api/scrobbler/sync/status` | When each tracker last synced. | |

## Site logins: `/api/site-auth`

Logins for sites that sell chapters with coins. See [Features → Paid chapters](Features#paid-and-locked-chapters). The server keeps one browser session per site, shared by everyone, so saving, testing and deleting logins is **Owner** only.

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/site-auth/sites` | user | Sites, among your installed sources, that you can sign in to. | |
| GET | `/api/site-auth` | user | Your saved logins. Only metadata; passwords and cookies are never returned. | |
| POST | `/api/site-auth` | Owner | Save a username and password, and sign in. | body `provider`, `username`, `password` |
| POST | `/api/site-auth/cookie` | Owner | Save a session cookie copied from your browser, for sites whose login has a captcha. | body `provider`, `username`, `cookie` |
| POST | `/api/site-auth/{id}/login` | Owner | Sign in again now (test). | |
| DELETE | `/api/site-auth/{id}` | Owner | Delete a login. | |

## Settings: `/api/settings`

| Method | Route | Auth | Purpose | Key parameters |
|---|---|---|---|---|
| GET | `/api/settings` | user | Server settings. Stored passwords come back blank, with `smtpPasswordSet` / `socksProxyPasswordSet` flags. | |
| PUT | `/api/settings` | Owner | Save server settings. A blank password keeps the stored one. | body `SettingsDto` |
| GET | `/api/settings/languages` | user | Languages offered by installed sources. | |
| GET | `/api/settings/content-preferences` | user | Your content preferences. | |
| PUT | `/api/settings/content-preferences` | user | Save your content preferences. Only fields that differ from what is in force are stored; a null field is left as it is. | body `preferredLanguages[]`, `nsfwVisibility` (`AlwaysHide` / `HideByDefault` / `Show`), `downloadAllChapters` |
| PUT | `/api/settings/categories/order` | Owner | Re-order library categories. Returns `409` if the set of categories differs. | body `string[]` |
| POST | `/api/settings/test-email` | Owner | Send a test email with the SMTP settings. | body `to` |

## Setup and import wizard: `/api/setup`

Used by the first-run wizard and the import wizard to bring an existing library on disk into the database. Every route needs **Owner**. On a fresh install this still works: before anyone signs in there is no account to check, and the first account is the Owner.

| Method | Route | Purpose | Key parameters |
|---|---|---|---|
| POST | `/api/setup/scan` | Scan the import folder for series. | `titleOnly` |
| POST | `/api/setup/install-extensions` | Install the extensions the found series need. | |
| POST | `/api/setup/search` | Match the found series against sources. | |
| GET | `/api/setup/imports` | The pending imports. | |
| GET | `/api/setup/imports/totals` | Counts of pending imports. | |
| POST | `/api/setup/update` | Change one pending import. | body `ImportSeriesEntry` |
| POST | `/api/setup/augment` | Fetch full details for one pending import. | `path`; body `LinkedSeriesDto[]` |
| POST | `/api/setup/import` | Run the import. | `disableDownloads` |
| GET | `/api/setup/import/status` | Progress of the import. | |
| GET | `/api/setup/status` | Progress of every wizard job. | |
| GET | `/api/setup/import/users` | Create user accounts for the readers found in imported `renzo.json` files, and list them. | |

## Status and system

| Method | Route | Auth | Purpose |
|---|---|---|---|
| GET | `/api/status/summary` | user | Alert counts for badges. `viewAll` supported. |
| GET | `/api/status/series` | user | Series with yellow or red alerts (overdue releases, failing sources). |
| GET | `/api/status/providers` | user | Sources with alerts, and the series they affect. |
| POST | `/api/status/clear` | Admin | Acknowledge an alert. Body: `targetType` (`Series` / `Provider`), `targetId`. |
| GET | `/api/system/info/public` | public | Server discovery: product name, version, and whether sign-in is required. Clients use it to check an address before logging in. |
| GET | `/api/system/version` | public | `version` and a `build` fingerprint that changes with every UI deploy. Web clients poll it and reload when it changes. |
| GET | `/api/system/health` | Owner | System health report: engine, sidecar and resources. |

## Tracker sign-in return

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/api/scrobbler/oauth/return` | public | Where the sign-in relay page sends the browser after AniList or MyAnimeList. Accepts only a one-time state this server issued from `POST /api/scrobbler/config/{provider}/authorize`, stores the tokens for the user who started it and shows a short "connected" page. The client polls `GET /api/scrobbler/callback/{provider}?state=…` until it answers 200. |

## Tracker OAuth callbacks: `/oauth`

| Method | Route | Auth | Purpose |
|---|---|---|---|
| GET | `/oauth/{provider}/callback` | public | Forwards a tracker's OAuth browser callback to the OAuth helper inside the container. Nothing else under `/oauth` is forwarded, and the caller can't override the redirect address. |

## OPDS: `/{secretPath}`

An OPDS 1.2 catalogue for e-readers and comic apps, scoped to the user who owns the secret path.

| Method | Route | Purpose |
|---|---|---|
| GET | `/{secretPath}` | Root catalogue |
| GET | `/{secretPath}/reading` | Series with unread chapters |
| GET | `/{secretPath}/last-changed` | Recently updated series |
| GET | `/{secretPath}/all-series` | All series |
| GET | `/{secretPath}/categories`, `/tags`, `/sources` | Browse by category, tag or source |
| GET | `/{secretPath}/category/{base64}`, `/tag/{base64}`, `/source/{base64}` | Series in one category, tag or source (the name is base64-encoded) |
| GET | `/{secretPath}/series/{seriesId}` | A series: its chapters, or a language picker when it has several |
| GET | `/{secretPath}/series/{seriesId}/language/{language}` | Chapters in one language |
| GET | `/{secretPath}/series/{seriesId}/chapter/{base64Filename}` | Download a chapter archive. Only that series' own chapter files are served. |
| GET | `/{secretPath}/image/{seriesId}/{base64Filename}/{pageIndex}` | One page, for page streaming (OPDS-PSE) |
| GET | `/{secretPath}/thumb/{seriesId}`, `/{secretPath}/image/{key}` | Covers and thumbnails |
| GET, POST | `/{secretPath}/reading-state/{seriesId}/{base64Filename}` | Read and write reading position |
| GET, POST | `/{secretPath}/progression/{seriesId}/{base64Filename}` | Reading position in OPDS Progression 1.0 format |

## MCP: `/{secretPath}/mcp`

`POST /{secretPath}/mcp` is a [Model Context Protocol](https://modelcontextprotocol.io) server (Streamable HTTP, JSON-RPC: `initialize`, `ping`, `tools/list`, `tools/call`). It lets an AI assistant work with the library as the path's owner. Each tool needs the same level as its REST twin, and only acts on that user's own library (the Owner can reach every library). The endpoint is always available to anyone holding the secret path. To revoke access, regenerate the path.

| Minimum level | Tools |
|---|---|
| User | `list_series`, `add_series` (own library), `get_series`, `get_latest_series`, `search_series`, `list_search_sources`, `list_extensions`, `list_downloads`, `get_download_metrics`, health tools, `list_jobs`, `get_job_status`, `get_settings`, tracker read tools |
| Manager | `update_series`, `update_all_series`, `verify_series`, `match_series`, `install_extension` (without `force`), `pause_series_downloads`, `cancel_job`, `enqueue_job` |
| Admin | `remove_series`, `uninstall_extension` |
| Owner | `update_settings`, `set_extension_preferences` |

Below Owner, `enqueue_job` only accepts `UpdateAllSeries`, `LibraryScan`, or `GetChapters` for one of your own sources, and `cancel_job` only cancels chapter checks of your own series.

## Live progress: SignalR `/progress`

The web UI and Hub subscribe to a SignalR hub at `/progress` for live job and download progress. Authenticate with `?access_token=<image token>`. Clients can't call methods; the server pushes:

| Event | Sent to | Payload |
|---|---|---|
| `ActiveDownloads` | the connecting client, once on connect | What is downloading right now. Clients replace their list with it, so downloads that ended while they were disconnected disappear. |
| `Progress` | the user whose job it is, and every Owner | Progress of a job or download |
| `Jobs` | everyone | Job queue changes |

If the socket can't connect, the web UI falls back to polling the REST endpoints.

## Other routes

- `GET /` redirects to `/library/`.
- Every other path that isn't an API route is the web UI, served from the files extracted at start-up.
- Swagger UI is only enabled when the server runs with `ASPNETCORE_ENVIRONMENT=Development`.
