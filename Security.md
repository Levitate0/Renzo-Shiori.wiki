# Security

This page sums up how Renzo Shiori protects a server and its users, as of 1.6.9. The details live on the pages linked from each section.

## Before you expose a server

- **Turn on authentication.** It is off on a fresh install, and then anyone who can reach the server has full access. See [Features → Signing in](Features#signing-in).
- **Put it behind HTTPS.** Use a reverse proxy or tunnel, and set **External Domain**. See [Installation → Reverse proxy](Installation#reverse-proxy).
- **Trust only your own proxy.** `X-Forwarded-For` is only read from loopback and from `ForwardedHeaders:KnownProxies`. A proxy on another address must be listed there.
- **Keep the config directory private.** It holds the database, the JWT signing key, site logins and extension settings.
- **Publish only port 9833.** The sidecar and OAuth helper ports are internal.

## Who can do what

There are four levels: User, Manager, Admin and Owner. The full list is in [Features → Users and roles](Features#users-and-roles), and every route's level is in the [API Reference](API-Reference).

Since 1.6.9:

- **Owner only:** installing an extension from an APK file or sideloading one, forced reinstalls, opening or saving extension settings, the ComicVine API key, Site Logins (and with them auto-buy), and Import Series.
- **Manager and up:** installing an extension nobody has installed yet. Everyone can still turn on an extension that's already installed.
- **Everyone** can add series, always to their own library (1.6.35+). Libraries, read progress, collections and trackers are separate per account.
- **Admins** manage Users and Managers. Only the Owner can invite, reset or promote an Admin.
- **MCP tools** need the same level as their REST twins, and only reach the caller's own library.
- **Auto-buy** only runs on the Owner's series.
- The web UI and Hub hide controls you can't use. The server refuses them anyway (`403`).

## Secrets you hold

- **Your password.** At least 8 characters.
- **Your OPDS address.** It signs an OPDS app or an MCP client in as you, so treat it like a password. Only you can see it. If it leaks, ask an Admin to regenerate it.
- **Remembered devices.** Each one has its own session under **Account → Devices**. Sign out any you don't recognise.

## Sign-in and sessions

- **Lockouts** are per name and address: 10 wrong passwords lock that pairing for 15 minutes, so a stranger can't lock you out. Failures from many addresses also lock the account, but only for addresses it has never signed in from.
- **Rate limit:** 5 sign-in attempts per minute per address.
- **Copied tokens:** a refresh token that has already been replaced, presented again, ends that whole session.
- **Older sign-ins end at once** when your password or level changes, or when you are deactivated.
- **Invite and reset links** are single use. Changing someone's level cancels a pending one.

## Files and paths

- Every stored folder and chapter file name is checked to stay inside the library before anything is read, written, renamed or deleted.
- OPDS chapter downloads only serve that series' own chapter files.
- Usernames are plain folder names. They can't differ from another user's only by case, and can't match a library folder that already holds files.

## Images

- Covers are only fetched from public internet addresses. Every connection and redirect is checked, and the limit is 20 MB.
- Covers are never solved in the server's built-in browser.
- Only real image bytes are cached or served. Image and page responses carry `nosniff` and a sandbox content security policy, so nothing stored can run as the app.

## Limits

- Page sizes on list endpoints are capped.
- Backup imports are capped in size, series, chapters and title length, and run one per account.
- Clearing the reader cache only drops pages your own reads fetched. The Owner can still clear everything.

## The extension sidecar

The sidecar only answers requests carrying a secret that the server makes each time it starts it, and only takes `POST` with JSON. See [Architecture → The sidecar secret](Architecture#the-sidecar-secret), and [Troubleshooting → Calling the sidecar by hand](Troubleshooting#calling-the-sidecar-by-hand).

## Reporting a problem

Report problems at [github.com/Levitate0/Renzo-Shiori/issues](https://github.com/Levitate0/Renzo-Shiori/issues). Leave cookies, tokens, passwords and OPDS addresses out of anything you post.
