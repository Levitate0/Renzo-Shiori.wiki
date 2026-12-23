# Features

A guide to what Renzo Shiori does and where to find it in the web UI. [Renzo Hub](https://github.com/Levitate0/Renzo-Hub) offers the same features in its own screens.

The top bar has these sections: **Library**, **Updates**, **History**, **Browse**, **Queue**, **Status** and **Sources**. Your account menu (top right) holds **Account**, **Appearance**, **Import Series**, **Users** and **Settings**, depending on your role.

Some actions need a role above **User**; this is noted as *(Manager+)*, *(Admin+)* or *(Owner)*. See [Users and roles](#users-and-roles). The web UI and Hub hide controls your role can't use.

---

## Library

Each user has their **own library**. Series added by one user don't appear in anyone else's. Owners get a **My library / All libraries** switch on Library, Updates, History, Queue and Status.

The Library page is a grid with filters:

- **Status:** All, Active, Paused, Unassigned, Completed
- **Category**, when categorised folders are on
- **Collections**, once you've made one
- **Genres** and **Sources**
- **18+ Hidden / Shown**
- **Sort** by Alphabetical or Last Change, and card size XS–XL
- a search box, **Track all** (tracker matching) and **Add Series**

### Categories

Series are filed into category folders on disk: **Manga, Manhwa, Manhua, Comic, Other** by default. The category is chosen automatically when a series is added, using the strongest available signal:

1. the media type from a linked tracker (AniList or MyAnimeList)
2. the original language from MangaDex (Japanese → Manga, Korean → Manhwa, Chinese → Manhua, English → Comic)
3. format tags such as "manhua", "webtoon" or "long strip"

A series is only moved automatically on a confident signal. To change one by hand, open the series, then **⋯ → Category**. This moves its folder. The Owner can drag categories into any order, either in the same picker or under **Settings → Storage**. The library uses that order too.

### Selecting chapters

On a series page, **Select** turns on multi-select for bulk actions: download, mark read or unread, delete downloads. You can also **press and hold a chapter** for about half a second (touch or mouse) to turn select mode on with that chapter selected (1.6.49+). While selecting, tap a chapter, or hold it, to add or remove it. Shift-click selects a range.

### Collections

Collections are your own named lists, independent of categories. On a series page, press **Collect** to tick the collections it belongs to, or create a new one. A collection can have one level of sub-collections, for example for alternative names. Reorder collections by dragging or with the arrow keys.

### Per-series switches *(Manager+)*

On a series page:

| Button | What it does |
|---|---|
| **Pause Downloads / Resume Downloads** | Stop or restart downloading this series. |
| **Prioritize Free** | Take each chapter from the best source that has it **free**, then upgrade to your preferred source once that source has it free too. |
| **Hide Decimals** | Hide `.5`-style chapters from the list, the reader and downloads. |
| **Auto-buy** | See [Auto-buy](#auto-buy). |
| **Download all (N)** | Queue every chapter not downloaded yet, ignoring the starting point and any back-off. |
| **⋯ → Mark as 18+** | Override the automatic 18+ label. |

---

## Adding series

### Browse

**Browse** shows the latest titles across all your enabled sources:

- Pick one source, or all.
- Filter by **Tags**. Click a tag once to require it, again to exclude it, and a third time to clear it.
- Filter by **Status** *(1.6.41+)*. Untick a status, for example Cancelled or Completed, to hide series with it. The badge shows how many are hidden, and **Show all** brings them back.
- **Save as default** *(1.6.37+)*, at the bottom of the Tags list, saves the current source, tags and hidden statuses as your account's default filters. Each new session starts from them, and **Use default** brings them back. Saving with nothing selected clears the default. Renzo Hub uses the same default.
- Search the full catalogue. Results from the cache appear at once, and a live search across your sources fills in the rest.

Sources without a "latest" listing show their "popular" list instead. Opening a title shows **View Source**, **Read** (a preview that stores nothing) and **Add to Library**.

### Add Series *(every account, 1.6.35+)*

Every account adds to **its own library**: the series goes in that account's folder, and an add never merges into a series in someone else's library. (Before 1.6.35, Manager and up.)

**Same series, several accounts (1.6.36+).** Each account has its own copy of the series: its own sources and source order, categories, collections and read progress. Downloads are shared. When another account already has the exact chapter from the same source, it is hard-linked into this account's folder rather than downloaded again. It is stored once on disk, and deleting it for one account leaves the other's copy. A chapter is shared only once this account's own source lists its pages, so a paid chapter one account bought never unlocks for another. Since 1.6.43 a copy only comes from an account at the same level or higher (the owner never takes a regular account's file), and only when it has the number of pages the source lists for that chapter.

**Add Series** (Library page) is a two-step wizard:

1. **Search:** type at least three characters and choose which sources to search. After the first results arrive, the search also tries the series' **alternative names**, where a source lists them in its description ("Also searching other names…"). Matches found that way are labelled *found as "…"*.
2. **Confirm:** tick the sources to track the series from. Each shows how many chapters it has, its highest chapter, and how many are decimals. Then, per source, choose:
   - **Permanent Source:** see [Permanent and temporary sources](#permanent-and-temporary-sources)
   - **Use as Cover / Title / Status:** which source supplies that metadata

   The folder and category are picked automatically (the category comes from the title source's type).

A starting chapter (**After Ch.**) on each source sets where downloading begins. Earlier chapters are not downloaded unless you use **Download all**.

### Import an existing library *(Owner)*

**Account menu → Import Series** scans the import folder (`/import` in Docker), recognises series and chapters from file names, matches them to sources, and adds them. If the folders contain `renzo.json` files from a previous install, their metadata and every user's **read state** come back too. The wizard can create the matching user accounts.

### Import reading progress

**Account menu → Import Suwayomi Backup…** reads a Tachiyomi/Mihon/Suwayomi backup (`.tachibk`, up to 200 MB). It imports **reading progress and bookmarks** for series already in your library, matched by title and chapter number. It doesn't add series, and it never moves progress backwards.

Limits: the backup may expand to at most 64 MB and hold at most 20,000 series and 500,000 read chapters. One import per account runs at a time. See [Troubleshooting → Backup import is refused](Troubleshooting#backup-import-is-refused).

---

## Updates and History

- **Updates** lists newly found chapters and newly added series, grouped into Today, Yesterday, Earlier this week and Earlier. Five or more new chapters of one series are stacked. **Update now** scans every source for new chapters immediately *(Manager+)*.
- **History** lists what you've read, with the same grouping and a percentage on partly read chapters. It is built from your read state, so it also covers reading done before the page existed.

---

## Sources and priority

The **Sources** page has four tabs: **Sources**, **Default priority order**, **Health** and **Migrate**.

### Enabling sources

Sources come from extensions (see [Extensions](#extensions)). **Each user chooses their own sources.** A new account starts with none enabled. Installing an extension that's already on the server simply enables its sources for you. Only enabled sources appear in your search, Browse and Add Series.

### Priority order for a series

A series can have several sources. Their order on the series page (**Sources** section) is its **priority**: the top source is preferred for reading, previews and downloads.

- Reorder by dragging, or with ▲/▼.
- Press **Apply** to save, or **Revert to Default** to use your default order.

*(Manager+)*

Each chapter is downloaded from exactly one source, ranked as follows:

1. sources currently stepped down for failing come last
2. then priority order
3. then permanent before temporary

### Default priority order

The **Default priority order** tab holds your personal ranking of all your sources. New series follow it, and **Revert to Default** uses it.

- **Apply** saves the ranking.
- **Apply to All Series** also:
  - re-orders every series in your library to match;
    - adopts any series on the server that has no owner into your library.

### Upgrades: re-downloading from a better source

**Re-download from the top source** is on by default (1.6.47+). The server owner can turn it off for everyone under **Server Settings → Downloads**, because it uses the server's storage and bandwidth. While the owner's switch is on, each user can turn it off for their own series on this tab.

With it on (or **Prioritize Free** on a series), when a higher-priority source has a chapter you already downloaded from a lower one, the chapter is downloaded again from the better source. The old file stays until the new one has landed, and then the better copy is kept. Upgrades are considered:

- when you change a series' order
- when you add a source to a series
- when a scan finds a chapter on a higher source
- when a scan sees a paid chapter on a higher source become free
- once a day, for any upgrade the scans missed (low priority, at most 50 per source per day)
- when you press **Apply to All Series**

Paid chapters are skipped unless you have a login on that site. Chapters recently found paid or given up on wait out their backoff. A copy held by a **permanent** source is never replaced by a temporary source's copy.

### Permanent and temporary sources

A **permanent** source always keeps its own copy of each chapter. A **temporary** (non-permanent) source only fills gaps: it downloads chapters nobody else has a file for. Its copy is cleaned up once a better copy exists.

By default a permanent copy is never replaced by a temporary source, even one higher in the priority order. The owner can change that with **Let the top source replace permanent copies** in Server Settings (1.6.50+, off by default). While it is on, every user, the owner included, gets a **Replace permanent copies** switch under Sources › Default Priority Order. It starts off for everyone (1.6.51+). A user who turns it on lets a higher temporary source's copy replace the permanent file for their own series. Series with no owner (sign-in off) follow the server setting alone.

### Source health and alerts *(Manager+)*

The **Health** tab rates every source your series use as **Working**, **Struggling**, **Not working** or **No activity**. For each source it shows:

- how many of your series use it, and on how many it is currently stepped down, and why
- today's failures, when it last worked
- its success rate and average seconds per chapter this week

**Not working** means the source has failed on your series all day without serving a chapter *and* without answering a single chapter check, so the site itself looks gone. A site that still answers but has failed downloads is **Struggling**. Failure counts start over when the server restarts. Sources that are struggling or not working get a **Migrate** button.

When a source stops working, a **red plug icon** appears in the top bar with links to migrate or open the health tab. **Hide for a day** silences it in that browser until another source dies.

**Step-down:** a source that fails is temporarily ranked below every healthy source, for downloads and for the reader:

- **How long:** 30 minutes at first, doubling up to 24 hours. Any success clears it.
- **Triggers:**
  - two plain errors on different chapters;
  - a captcha, a timeout or a backlog, which trigger it immediately.
- **Scope:** captchas apply to every series on that site; everything else is per series.
- **Not counted:** failures inside the server's own plumbing, such as a sidecar restart.

### Source migration

*(Manager+)* **Sources → Migrate** moves every series on a broken source to other sources. Downloads and read progress stay.

1. **Migrate from:** pick the source.
2. **Look for them on:** tick the target sources, in order. They're ranked by measured speed, and fast, reliable ones are pre-ticked. The first target that lists at least nine in ten of a series' chapters is used.
3. **Find matches:** each series is searched by title and alternative names.
4. **Review:** check each match, choose another from **Other matches**, and decide whether to switch the old source off.
5. **Migrate N series.**

The new source is added to each series just below the old one, with the same starting chapter, and a chapter scan follows. A migration run is kept for 6 hours, so you can navigate away and come back.

### Source domain and ID changes

Sites move domains, and extension updates sometimes change a source's internal ID. Both are handled in the background, every 6 hours:

- **Domain moves** are followed automatically when the extension and the live site agree on the new host. Library links, covers and site logins move with it. A login with a saved password signs in again; a pasted-cookie login is marked as needing a new cookie. A mirror you chose yourself in an extension's settings is never overridden.
- **ID changes** are only logged by default. With `SourceIdFollow=apply` (see [Configuration](Configuration#appsettingsjson)), library entries are re-pointed to the new ID in place, keeping files, order and settings. This happens only when the match is unambiguous: the same title, listing at least 90% of the chapters. An undo log is written to `source-id-follow.undo.jsonl` in the config folder.

---

## Downloads

### The queue

**Queue** shows the last 7 days of downloads. Filter by **All**, **Completed**, **Failed** or **Queued**.

| Button | What it does |
|---|---|
| **Clear completed** | Remove finished downloads from the list. The chapters stay downloaded. |
| **Retry all** (Failed view) | Put every failed download back in the queue. |
| **Clear failed** (Failed view) | Remove failed downloads from the list. A later series refresh queues them again. |
| **Jobs** | Show the background jobs. |

Each row can be cancelled, retried, opened on the source, or removed from the list. A badge shows how many times it has been retried. The top bar shows active, queued and failed counts at all times.

### How downloading works

- **Fair.** At most *Downloads Per Source* chapters (default 3) download from any one source at once, sources take turns, and within a series chapters go lowest first. One slow site can't block the others.
- **Retries.** A failing chapter is retried on its source, then moves down to the next source. When every source has failed, it waits 6 hours, then 12, doubling up to a week, before trying again. Use **Retry all** after fixing the cause.
- **Stalled sources.** If a source delivers nothing for an hour, its waiting chapters are moved to sources that are delivering.
- **Quality checks.** A chapter whose "pages" turn out to be an ad banner, or contain no images at all, is rejected and taken from another source. A chapter listing far fewer pages than **that same source** usually gives this series is treated as incomplete. Page counts are never compared across sources, because sites slice chapters differently (one may stitch a chapter into ten long images where another lists ninety pages).
- **Starting point.** Only chapters after each source's **After Ch.** value are downloaded. **Download all chapters** (a content preference) ignores it everywhere; **Download all** on a series ignores it once.
- **Auto-download new chapters** can be turned off server-wide (for metered connections). Chapters can still be read by streaming.

Download speed and width are set in [Configuration → Downloads](Configuration#downloads).

### Files

Chapters are saved as `.cbz` with a `ComicInfo.xml` inside, in the series folder, next to `cover.jpg` and `renzo.json`. A name that would be longer than the 255-byte limit for one file or folder name is shortened on disk (series title first, then chapter title; the chapter number is never cut). The database, the app and `ComicInfo.xml` keep the full title. See [Configuration → Files in the library](Configuration#files-in-the-library).

---

## Reader

Open a chapter with **Read** or **Continue** on a series page, or a chapter row. Chapters that are downloaded are read from disk. Those that aren't are **streamed** from the best available source, trying sources in priority order and skipping failing ones.

### Reading modes

The reader settings offer:

- **Auto (smart detect)**
- **Paged** (left to right, or right to left)
- **Double page**
- **Webtoon** (no gaps)
- **Long strip** (width-matched)
- **Vertical** (with gaps)

Auto measures the page shapes and picks long strip for tall pages. Otherwise it picks paged, right to left for manga.

The mode is remembered per series in your browser, and so are the other reader settings:

- page fit
- page width
- gap between pages
- background
- how many pages to preload
- tap zones
- infinite scroll
- page number
- the chapter transition screen
- marking a chapter read on its last page (only once you have read up to it: arriving straight on the last page, by scrolling up into the previous chapter or opening at the end, does not count; 1.6.28)
- **rebindable keyboard shortcuts**

The default shortcuts are ←/→ for pages, `[` / `]` for chapters, `L` for the chapter list, `S` for settings, `B` for bookmark and `Esc` for the controls.

### Chapter breaks

In continuous modes, the end of a chapter is a **Finished / Up next** band as wide as the pages, with long chapter names wrapping inside it. With **Stop flicks at chapter breaks** (on by default), a fast finger flick stops at the break instead of flying into the next chapter. Dragging, the mouse wheel and keys are never stopped. A small pill names the new chapter as you cross into it.

### Switch source

When a chapter is streamed and more than one source has it, **Switch source** in the top bar loads it from the next source in priority order, which helps with a bad or missing upload. Each press moves on one source and wraps around.

### Progress, bookmarks and offline

- **Reading progress** is saved as you read. It is stored per user in the series' `renzo.json`, not in the database, so it survives a database loss and travels with the files. A series with nothing downloaded yet gets its folder created for this, as long as the library storage is mounted; while it isn't, progress is not saved rather than written to the wrong place.
- **Bookmarks** are per chapter.
- If a page fails, tap it to retry; continuous mode retries three times on its own.
- For offline reading on a phone, tablet, TV or PC, use [Renzo Hub](https://github.com/Levitate0/Renzo-Hub).

---

## Paid and locked chapters

Some sites sell chapters for coins. A chapter is **locked** only if it isn't downloaded and **every** source that has it says it's paid. A chapter that simply failed to load is never shown as paid.

### The locked screen

The reader shows **Locked chapter** with:

- **Buy / unlock on source**, which opens the site;
- **I bought it — check again**.

It re-checks on its own every minute and when you come back to the tab. As soon as the pages load, the chapter unlocks on every source of the series and is queued for download.

### Check purchases *(Manager+)*

When a series has locked chapters, its page shows **Check purchases (N)**. It re-checks them on the sites where the server has a login, and unlocks and queues the ones you own. With a login, locked chapters are also re-checked automatically every 12 hours.

### Site logins

*(Owner)* Under **Account → Site Logins**, add a login for a site. The server keeps one browser session per site, shared by everyone, so only the Owner can add, test or delete logins. Other users don't see the section.

- **Username & password (auto-login):** the server signs in for you. If the site's sign-in can't be done with plain requests, the server fills in the site's own form in its embedded browser. Saved passwords are encrypted.
- **Paste session cookie:** for sites whose sign-in has a captcha. Sign in with your own browser, copy the site's cookies (`name=value; …`) and paste them. The cookie is checked before it is saved. Cloudflare's own cookies are stripped, because they don't carry over between browsers.

If a site's address starts redirecting somewhere else, the login only moves with it when the source's own installed extension uses the new address. A redirect to a parking page or an unrelated site is ignored, and a sign-in is never resent to another site on a redirect (1.6.16+).

If a site says the saved password is wrong, it isn't tried again in the background, from the reader or by auto-buy until you save or test the login, so the site doesn't lock the account for repeated attempts (1.6.18+).

**Test / re-login now** checks a login. In the background, logins older than 8 hours are renewed, so an expired session doesn't silently look like "no new chapters". A site that needs a captcha is never sent your password in the background.

Which sites are offered is not hard-coded. The list is built from your installed sources.

### Auto-buy

Auto-buy uses the Owner's site login and coins to buy a paid chapter **when the Owner opens it in the reader**. It only runs on the Owner's series. It never buys chapters ahead of time or in the background.

- Turn it on for your account under **Account → Site Logins → Auto-buy paid chapters**.
- Override it per series with the **Auto-buy** button on the series page *(Manager+)*: one click turns it on or off for that series. Clicking it back to match your account setting makes the series follow the account again.

How it buys:

- It works on any site, with no site-specific code. It finds the buy button, checks the price against your balance, confirms, and then checks the pages actually load. A site can take a few seconds to hand over a chapter it has just sold, so after pressing buy it keeps checking for about 30 seconds before reporting a failure (1.6.29+).
- It doesn't need a saved site login (1.6.14+). It uses whatever session the built-in browser already has on that site, such as a pasted cookie or a sign-in made in the source's web view. A saved login is preferred when there is one, and is only used to sign in again when the site shows you signed out.
- It never presses buttons for **real money** (any currency, or a price with cents such as "4,99"), coin packs ("Buy 100 coins"), more than one chapter ("Unlock 10 chapters"), the whole series, bundles, seasons, volumes, subscriptions, plans, premium plans, VIP or passes ("premium chapter" is fine, 1.6.33+). It won't confirm a dialog that mentions any of those, and it skips the purchase if your balance is too low (1.6.16+).
- When it has to sign in with your saved login, it types the password only on the site itself or one of its subdomains. It never follows "Sign in with Google/Discord" or a sign-in link to another site (1.6.16+).
- It only buys a chapter that a source lists as paid, and on a page with several buy buttons it presses only the one for that chapter (1.6.18+).
- **Limits** (1.6.18+), under **Account → Site Logins**: **Most coins per chapter** (default 100) and **Most chapters per day** (default 20, over the last 24 hours). A chapter over the limit, or whose price can't be read, is left for you to buy. Every press of a buy button counts toward the daily limit, even when the site didn't confirm the purchase.
- It waits until the buy button has stayed on the page for about 3 seconds before pressing it, and waits for a confirm button the site still has greyed out. Sites that draw the page on the server show a buy button before it works, then briefly swap it for a loading view; a press during that time did nothing (1.6.31+).
- If a press didn't buy the chapter, it tries again the next time you open it (1.6.32+).
- Purchases happen one at a time.

---

## Trackers

Connect trackers under **Account → Scrobbler** (Trackers). Each user connects their own accounts.

| Tracker | How you connect |
|---|---|
| AniList | Sign in with OAuth (**Connect**) |
| MyAnimeList | Sign in with OAuth (**Connect**) |
| Kitsu | Kitsu email and password |
| MangaDex | MangaDex username and password, plus your personal API client ID and secret |
| ComicVine | An API key. One key serves every user, so only the Owner sets it. |

AniList and MyAnimeList sign-in goes through an OAuth broker. A server admin can use their own provider apps instead; see [Configuration → Tracker OAuth](Configuration#tracker-oauth-anilist-and-myanimelist).

Each tracker card has:

- **Enabled:** the tracker can be used at all, and **Sync All** and backfills work.
- **Auto Sync:** progress is pushed as you read. Changes are batched for a minute.
- **Last sync**.

**Matching series:** **Track all series** / **Auto-Match All** match everything automatically. On a series page, **Track** lets you match one series per tracker, choose another match, **Disable Link** (never track it) or **Remove Mapping**. Confirming a match pushes your current progress straight away.

---

## OPDS and MCP

Every user has a private **OPDS** address: the server's address plus a long random path, such as `https://manga.example.com/<random>`. Find it in the account menu with **Copy OPDS URL**. Anyone who has the address can read your library, so treat it like a password. Only you can see your address; it isn't shown to Admins or the Owner. An Admin can **Regenerate** it on the Users page, which makes the old one stop working without showing the new one. Only the Owner can regenerate an Admin's address. OPDS feeds follow your 18+ setting: unless Content Preferences say Show, adult series are left out, since OPDS readers can't reveal them (1.6.23+). With sign-in on, only the long random form works: an account still on an older short address gets a new one when the server starts (1.6.19+), so copy it again into your apps.

OPDS chapter downloads only serve the series' own chapter files.

The OPDS feed offers:

- your series by reading status, recently changed, all, category, tag, source and language
- chapter downloads and covers
- **page streaming** (OPDS-PSE)
- reading progress sync (including OPDS Progression), for apps that support it

Images in formats a reader app can't show (such as AVIF or JPEG XL) are converted on the fly, based on what the app says it accepts.

Adding `/mcp` to the same address gives an **MCP** (Model Context Protocol) endpoint, so an AI assistant can work with your library as you. Its tools need the same role as the matching action in the app, and only reach your own library: Users can read, Managers can add and change series and install extensions, Admins can remove series, and only the Owner can change server or extension settings. See [API Reference → MCP](API-Reference#mcp-secretpathmcp).

The 18+ filter doesn't apply to OPDS or MCP.

---

## Users and roles

| Role | Can |
|---|---|
| **User** | Read and manage their own library: progress, collections, own sources, own trackers. Turn on extensions that are already installed. |
| **Manager** | Also add, change and download series; install new extensions; manage extension versions; migration; source health |
| **Admin** | Also manage Users and Managers and their invites; delete series; uninstall extensions; clear status alerts |
| **Owner** | Everything, including server **Settings** and viewing every user's library. Only the Owner can: install an extension from an APK or sideload one, force a reinstall, open or save extension settings, set the ComicVine key, manage site logins and auto-buy, run **Import Series**, and invite, reset or promote Admins. The first account created is the Owner. |

### Signing in

**Settings → Security → Enable Authentication** turns sign-in on. It is **off on a fresh install**: everyone on the network picks a user from a list and has full access, so turn it on before exposing the server.

With authentication on:

- **Invites:** an Admin adds a user on the **Users** page, then **Invite…** produces a single-use set-password link, valid 7 days. For an account that already has a password, the link is a reset. Only the Owner can invite or reset an Admin. Changing someone's level cancels their pending link. Set **External Domain** in Settings so links point to the right address.
- **Usernames** are also library folder names: 3 to 32 characters, none of `/ \ : * ? " < > |`, no `..`, no leading or trailing space and no trailing dot. A name can't differ from another user's only by case, or match a library folder that already holds files.
- **Passwords:** at least 8 characters.
  - **Forgot password?** emails a one-hour reset link. This needs SMTP set up in Settings and an email address on the account.
  - Changing your password signs out your other devices.
  - Changing your own email asks for your current password, because reset links go there. It also cancels a reset link already sent to the old address (1.6.28).
  - Changing your password or level, or being deactivated, ends older sign-ins straight away.
- **Lockout:** 10 failed sign-ins from one address lock that name for that address for 15 minutes, so nobody can lock the Owner out from elsewhere. Failures spread over many addresses also lock the account, but only for addresses it has never signed in from. Sign-in attempts are also rate-limited per IP.
- **Remember me** keeps a device signed in (90 days by default). **Account → Devices** lists every signed-in browser and TV, each with **Sign out**.
- **TVs and other devices** can pair without typing a password. The device shows a code; you enter it at `/tv` (**Approve a TV**) while signed in, then **Approve** or **Deny**. Codes expire after 10 minutes.

### First-time tour

Each account gets a guided tour on first sign-in. It opens every page in turn (Library, a series, the reader, Updates, History, Browse, Queue, Status, Sources, Users, Account, Appearance, Server settings) and spotlights each page's buttons with a short explanation. Pages an account can't open are skipped.

While the tour runs, every page shows **placeholder data**: example series, sources, chapters, covers and users. Your real library is hidden and nothing you click is saved. It is put back when the tour ends. Replay it from the account menu with **Take a tour**. Raising the tour version (`ONBOARDING_VERSION` in `lib/utils/onboarding.ts`) shows it to every account again.

---

## Appearance

**Account menu → Appearance** lets each user pick a **theme**: Renzo, AMOLED, Midnight, Sakura, Matcha, Ember or Ocean. You can also choose an **accent colour**. The choice is saved to your account and follows you to other devices. The interface is dark-only.

---

## 18+ content filter

Series are labelled **18+** automatically from their tags and their sources' tags. The tag list is deliberately narrow; ecchi, mature, yaoi/yuri and doujinshi alone don't count. A Manager can override the label per series (**⋯ → Mark as 18+ / Unmark as 18+**).

The **18+ Hidden / 18+ Shown** toggle, in the account menu and on the Library and Browse pages, hides labelled series in:

- the Library, including its filters and counts
- Browse, including the spotlight, tags and details. Adult tags you picked are also not applied or shown until 18+ is shown again (1.6.37+).

It is **on (hidden) by default**, and remembered **per browser**, not per account. It does not filter Updates, History, the series page, the reader, search results in Add Series, OPDS or MCP.

The separate **NSFW** content preference controls whether NSFW-flagged **extensions** are listed on the Sources page.

---

## Extensions

Renzo Shiori runs [Mihon](https://mihon.app)/Tachiyomi extensions: the same APKs Mihon uses, run on the server.

### Installing

The **Sources** tab lists **Installed** and **Available** extensions, with search, language and NSFW filters. **Install** adds an extension from the configured repositories, and enables its sources for you. Installing an extension nobody has installed yet needs *(Manager+)*; anyone can turn on one that is already installed. **Install from APK…** installs one from a file *(Owner)*. Removing an extension from your list only disables it for you; uninstalling it from the server needs *(Admin+)*.

Repositories are set by the Owner in **Settings → Mihon Repositories**; the keiyoushi repository is the default. Installed extensions are checked for updates on a schedule (hourly by default) and update automatically. When a repository publishes its signing key (keiyoushi does), every extension downloaded from it must be signed with that key, or it is refused and the installed version stays (1.6.30+). Sideloaded APKs are not checked.

### Versions: pin, roll back, sideload *(Manager+)*

The **Extension versions** panel (rollback · pin · sideload) on the Sources tab manages each installed extension:

- **Version:** switch to any version kept on the server. Choosing an older one **pins** it.
- **Auto-update on / Pinned:** stop or resume automatic updates.
- **Install APK** *(Owner)*: sideload your own build, for example a patched extension. It is installed in a scratch area, swapped in only if it loads, then pinned and enabled for you. Loading an APK runs its code on the server, which is why only the Owner can do it.

### Extension settings

Many extensions have their own settings: a mirror, image quality, a login and so on. *(Owner)* Open them with **Settings…** on a source. They can hold a login and apply to the whole server, so only the Owner can see or change them. They're stored by the extension engine in the config folder and survive restarts.

### Custom extensions

This repository includes extensions maintained alongside the server in `extensions/`. See [Development → Custom extensions](Development#custom-extensions) for how to build one into an APK you can sideload.

---

## Cloudflare-protected sources

Many sites sit behind Cloudflare checks. Renzo Shiori handles them in layers:

1. **Built-in solver (always on).** The extension engine opens the site in its embedded Chromium and waits for the check to clear. It then reuses the clearance cookie with the same browser identity. If a site keeps refusing plain requests, its traffic is carried through the browser itself.
2. **FlareSolverr (optional).** If you run [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr), enable it under **Settings → FlareSolverr** as a fallback. It is also used for site logins and for **cover images** from protected sites, which the server fetches itself. Covers are never solved in the built-in browser.

Some checks need a real person (an interactive Turnstile) or block the server's IP outright. Those sources are re-tried every 30 minutes, and downloads use other sources meanwhile. For a **site login** behind a captcha, paste a session cookie instead (see [Site logins](#site-logins)). See [Troubleshooting → Cloudflare](Troubleshooting#cloudflare-wants-a-person-or-blocks-this-server).

---

## SOCKS proxy

**Settings → Socks Settings** sends extension traffic through a SOCKS proxy, with an optional username and password. This covers requests made by sources. It doesn't cover requests the server makes itself, such as cover downloads and site sign-ins. There is no HTTP proxy option.

---

## Status

The **Status** page lists:

- **series** that are overdue for a new chapter, judged against their usual release rhythm
- **sources** that keep failing, with the series they affect

Each is shown as a warning or critical alert. An Admin can **Clear** an alert. Owners also see an **engine panel** with:

- whether the extension engine is running and answering
- busy workers and browser processes
- download slots and what's waiting, per source
- restarts and background jobs

The server sends no push notifications or new-chapter emails; email is only used for password resets. New-chapter notifications are available in [Renzo Hub](https://github.com/Levitate0/Renzo-Hub) on Android.

---

## Self-repair

The server fixes several problems on its own:

- **Missing chapter files.** If a chapter is recorded as downloaded but its file is gone, the reader streams it instead, and the whole series is checked against the disk. Missing chapters are queued again, and read state is kept.
- **Folder names Windows can't open.** At start-up, series folders with characters Windows forbids are renamed.
- **Library not mounted.** If the library folder is empty but the database has series, the server stops instead of treating everything as deleted. See [Troubleshooting](Troubleshooting#after-a-reboot-the-server-stops-at-start-up-or-the-library-looks-empty).
- **Database backups.** A copy of the database is made weekly, in `Backups/` in the config folder.
