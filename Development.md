# Development

How to build Renzo Shiori from source, run it locally, run the tests and change the database schema. For how the pieces fit together, read [Architecture](Architecture) first.

## Repository layout

| Path | What it is |
|---|---|
| `RenzoBackend/` | The server: ASP.NET Core on .NET 8. Serves the REST API, SignalR, OPDS, and the web UI, which is embedded in the binary as `wwwroot.zip`. |
| `RenzoBackend.Tests/` | xUnit tests for the backend. |
| `RenzoFrontend/` | The web UI: Next.js with static export (`output: 'export'`), built into `RenzoFrontend/out/`. |
| `Mihon.ExtensionsBridge.Net/` | The extension engine. `Mihon.ExtensionsBridge.Core` is the .NET side (sidecar process manager and client). `Android.Compatibility.Layer/` is the Gradle project for the JVM sidecar, an Android compatibility layer that runs Mihon/Tachiyomi extensions. `tools/enjarify` converts extension APKs (dex) to jars. |
| `RenzoOAuthProxy/` | A small ASP.NET service bundled in the image on `127.0.0.1:5050`. It does the OAuth handshake for tracker linking. |
| `extensions/` | Custom Mihon extensions maintained here (for example `baiheverse/`), built into sideloadable APKs. |
| `packages/` | Local NuGet packages that aren't on nuget.org. Restore picks them up automatically. |
| `unraid/` | Unraid container template. |
| `RenzoTray/`, `Renzo.Web/`, `RenzoOAuthProxy.CF/` | Inherited auxiliary projects. Not part of a release, and not built by CI. |

The repository uses **Git LFS** for `*.jar` and `*.dll`, including the Gradle wrapper jar and a large prebuilt DLL the backend references. Install `git-lfs` before cloning, or both the Gradle and .NET builds fail on pointer files.

## Prerequisites

| Tool | Version | For |
|---|---|---|
| .NET SDK | 8.x | backend, tests, OAuth proxy |
| Node.js | 20 (what CI uses) | web UI |
| pnpm | 10 | web UI. The project refuses npm and yarn (`preinstall: only-allow pnpm`). |
| JDK | **21** | sidecar. Required: the code uses Java 21 APIs and does not compile on 17. The Gradle wrapper (Gradle 9.2.1) is checked in. |
| Python 3 | any recent | used at run time by `enjarify` to convert extension APKs |
| Docker with buildx | recent | building the image |
| `zip`, `sha256sum` | | packaging the web UI |

## Build order

The Dockerfile in `RenzoBackend/` only **assembles**: it copies prebuilt artefacts and compiles nothing. All of those artefacts are gitignored, so they have to be built first, in this order. [CI](https://github.com/Levitate0/Renzo-Shiori/blob/main/.github/workflows/docker-publish.yml) does exactly this.

Run everything from the repository root.

### 1. Web UI, then `wwwroot.zip`

```bash
cd RenzoFrontend
pnpm install --frozen-lockfile
pnpm run build                    # -> RenzoFrontend/out/
cd ..

rm -f RenzoBackend/wwwroot.zip
(cd RenzoFrontend/out && zip -qr ../../RenzoBackend/wwwroot.zip .)
sha256sum RenzoBackend/wwwroot.zip | awk '{print $1}' > RenzoBackend/wwwroot.sha256
```

Two things to know:

- **Zip before you publish.** `wwwroot.zip` and `wwwroot.sha256` are `<EmbeddedResource>` items in `RenzoBackend.csproj`, so they are baked into the backend binary at `dotnet publish` time. If they're missing, publish fails. If they're stale, the server ships the old UI.
- **Always regenerate the `.sha256`.** At start-up the server extracts the embedded zip into `<config>/wwwroot` only when the embedded hash differs from the one already extracted. Skip this step and the server keeps serving the previous UI. The file must be written into `RenzoBackend/`; anywhere else has no effect.

The build type-checks (`typescript.ignoreBuildErrors` is `false`), so type errors fail it.

### 2. Sidecar jar (only needed when the image is built, or when the Kotlin side changed)

```bash
cd Mihon.ExtensionsBridge.Net/Android.Compatibility.Layer
./gradlew :AndroidCompat:shadowJar --no-daemon       # needs JDK 21 as JAVA_HOME
cd ../..

mkdir -p RenzoBackend/sidecar
cp "$(ls -t Mihon.ExtensionsBridge.Net/Android.Compatibility.Layer/AndroidCompat/build/libs/*-all.jar | head -1)" \
   RenzoBackend/sidecar/AndroidCompat-1.0-all.jar
rm -rf RenzoBackend/sidecar/enjarify
cp -r Mihon.ExtensionsBridge.Net/tools/enjarify RenzoBackend/sidecar/enjarify
```

The file name matters: the Dockerfile points `RENZO_SIDECAR_JAR` at `/app/sidecar/AndroidCompat-1.0-all.jar`. Without this step, `docker build` fails at `COPY ./sidecar/`. If you work around that, the server starts and looks healthy, but supports no sources at all.

`build_sidecar.ps1` does the same in PowerShell.

Ship the backend and the sidecar jar from the same version. Since 1.6.9 the jar refuses to start without the per-launch secret, which an older backend doesn't send. The published image always pairs them.

### 3. Backend

```bash
dotnet publish RenzoBackend/RenzoBackend.csproj -c Release -r linux-x64 \
  --self-contained false -o RenzoBackend/bin/linux/amd64
```

The build is framework-dependent on purpose: the image installs the ASP.NET Core 8 runtime.

### 4. OAuth helper

```bash
dotnet publish RenzoOAuthProxy/RenzoOAuthProxy.csproj -c Release -r linux-x64 \
  --self-contained false -o RenzoBackend/bin/linux/amd64/oauthproxy
```

This step is optional at run time, but **its absence is silent**. The entrypoint starts it only if `/app/oauthproxy/RenzoOAuthProxy.dll` exists and otherwise logs one line, so tracker linking that depends on it is quietly unavailable.

### Building the Docker image

```bash
cd RenzoBackend
docker buildx build --platform linux/amd64 --load -t renzo-shiori:latest .
```

The build context is `RenzoBackend/`, and the Dockerfile copies `./bin/$TARGETPLATFORM/`, so the platform must be `linux/amd64` to match the publish output in step 3. The image is amd64-only; see [Installation](Installation#why-amd64-only).

Then recreate your container from it, for example `docker compose up -d --force-recreate renzo-shiori`.

Check the new build:

```bash
curl -s http://localhost:9833/api/system/info/public
curl -s http://localhost:9833/api/system/version
```

The `build` field of `/api/system/version` includes the web UI hash, so it changes with every UI deploy. Open web clients poll it and reload themselves when it changes.

## Running locally without Docker

The backend runs on a normal Linux, macOS or Windows machine.

- **Config directory:** `RENZO_DATADIR` if set, otherwise `~/.config/Renzo` on Linux, `~/Library/Application Support/Renzo` on macOS, or `%LOCALAPPDATA%\Renzo` on Windows. On first start, the app writes `appsettings.json` there.
- **Library folder:** `RENZO_STORAGEDIR` if set; otherwise the setup wizard asks.
- **Port:** `Kestrel:Ports:Release` (or `Kestrel:Ports:Debug` in a Debug build) from `appsettings.json`. Both are `9833`.
- **Sidecar:** extensions need Java 21 on `PATH` (or `RENZO_SIDECAR_JAVA`), the sidecar jar (`RENZO_SIDECAR_JAR`, default `sidecar/AndroidCompat-1.0-all.jar` relative to the working directory), and `RENZO_ENJARIFY_DIR` pointing at `enjarify`. The embedded Chromium needs a display. In the container that is `xvfb-run`; on a headless Linux box, use `xvfb-run` too, or set `RENZO_SIDECAR_NO_JCEF=1` to run without a browser (sources that need one won't work). The server makes the sidecar's secret itself on each launch. If you start the jar on its own, set `RENZO_SIDECAR_SECRET`, or it refuses to start, and send that value as `X-Renzo-Sidecar-Key` on every call (see [Architecture → The sidecar secret](Architecture#the-sidecar-secret)).

```bash
dotnet run --project RenzoBackend
```

For UI work, run the Next.js dev server next to a running backend:

```bash
cd RenzoFrontend
pnpm dev
```

In development mode the UI calls the API at `http://127.0.0.1:9833`. Add the dev server's origin (for example `http://localhost:3000`) to **Settings → Allowed Origins** so the browser allows the cross-origin calls. Swagger UI is enabled only when the backend runs with `ASPNETCORE_ENVIRONMENT=Development`.

## Tests

```bash
dotnet test RenzoBackend.Tests/RenzoBackend.Tests.csproj -c Release
```

The tests use xUnit and reference the backend project directly; `InternalsVisibleTo` exposes internals to them. They cover, among other things:

- which API routes skip sign-in (`AuthRoutesTests`), so a new route can't become anonymous by accident
- that the 18+ tag list matches the web UI's copy (`AdultFilterParityTests`)
- the security rules: role levels for REST and MCP, library isolation, path containment, safe image fetching, sessions and lockouts, and the sidecar secret
- chapter list grouping and gap labels, source priority step-down, source migration and source-ID follow, favourites and category ordering, and read-state handling

CI runs them before every image publish and stops if any fail.

## Changing the database schema

The database is SQLite, accessed through Entity Framework Core (`RenzoBackend/Data/AppDbContext.cs`). Migrations are **hand-written** classes in [`RenzoBackend/EFMigrations/`](https://github.com/Levitate0/Renzo-Shiori/tree/main/RenzoBackend/EFMigrations). The server applies pending ones on every start (`Database.MigrateAsync()` in `StartupHostedService`).

To add a column:

1. Add the property to the entity in `RenzoBackend/Models/Database/`.
2. Add a migration class to `RenzoBackend/EFMigrations/`, modelled on an existing one:

   ```csharp
   [DbContext(typeof(AppDbContext))]
   [Migration("20261103220000_AddSeriesAutoBuyPaidChapters")]
   public partial class AddSeriesAutoBuyPaidChapters : Microsoft.EntityFrameworkCore.Migrations.Migration
   {
       protected override void Up(MigrationBuilder migrationBuilder) =>
           migrationBuilder.AddColumn<bool>(
               name: "AutoBuyPaidChapters", table: "Series",
               type: "INTEGER", nullable: true);

       protected override void Down(MigrationBuilder migrationBuilder) =>
           migrationBuilder.DropColumn(name: "AutoBuyPaidChapters", table: "Series");
   }
   ```

   The ID in `[Migration("…")]` must sort after every existing migration, so use a `yyyyMMddHHmmss_Name` timestamp later than the newest one.
3. Prefer nullable or defaulted columns, so existing rows stay valid.
4. Start the server against a copy of a real database and check the log for the migration being applied.

The settings stored in the database don't need migrations. They're a key/value table read by `SettingsService`, and missing keys fall back to defaults.

When a feature writes the per-user preferences JSON, it must keep keys it doesn't know about. Other clients store their own keys in the same blob.

## Custom extensions

Extensions maintained in this repository live under `extensions/<name>/`. Each one has a `build-apk.sh` that:

1. compiles the Kotlin against the sidecar jar (`RenzoBackend/sidecar/AndroidCompat-1.0-all.jar`, so build the sidecar first) using the sidecar's Gradle wrapper
2. converts it to dex with `d8`, and packs and signs an APK with `aapt2`, `zipalign` and `apksigner`

This needs the Android SDK with `build-tools/36.0.0` and `platforms/android-34`. Point `ANDROID_SDK` at the SDK and `JAVA_HOME` at a JDK 21. The APK lands in `extensions/<name>/build/`. Install it from **Sources → Extension versions → Install APK**, or with `POST /api/extensions/sideload`. Both need the Owner. See [Features → Extensions](Features#extensions).

## Parity with Renzo Hub

[Renzo Hub](https://github.com/Levitate0/Renzo-Hub) is the only native client, and many of its screens are ported directly from this web UI. When you change user-facing behaviour here, check whether Hub needs the same change. Some logic is deliberately duplicated and must stay identical. The 18+ classifier, for example, exists in the web UI (`RenzoFrontend/src/lib/utils/adult-filter.ts`), in the backend (`RenzoBackend/Services/Helpers/AdultContentClassifier.cs`) and in Hub. A test keeps the first two in step.

Chapter numbers are `decimal` on the server and `double` in clients. Never pass one through a 32-bit float: `22.2` becomes `22.200000762939453`, and every lookup by number misses.
