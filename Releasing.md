# Releasing

A Renzo Shiori release is three things: a version bump in the code, a `vX.Y.Z` git tag, and a GitHub release page with a changelog. Pushing the tag is the only thing that publishes the container image. CI builds and pushes it with the repository's own `GITHUB_TOKEN`.

The app's client, [Renzo Hub](https://github.com/Levitate0/Renzo-Hub), is released from its own repository. Nothing in this repository produces an APK or a Windows installer.

## 1. Bump the version

Set `<Version>` in [`RenzoBackend/RenzoBackend.csproj`](https://github.com/Levitate0/Renzo-Shiori/blob/main/RenzoBackend/RenzoBackend.csproj) to the new version, in the release commit itself:

```xml
<Version>1.6.5</Version>
```

This value is what `GET /api/system/version` reports, and what clients show as the server version. It has drifted a whole release behind the tag before, so make the bump part of the release commit, not an afterthought. By convention the release commit's subject ends with `; release X.Y.Z`.

## 2. Check the build locally (recommended)

CI rebuilds everything from source, so a local build isn't required. It catches problems before a tag is spent, though:

```bash
dotnet test RenzoBackend.Tests/RenzoBackend.Tests.csproj -c Release
```

CI runs the same tests and stops before publishing if they fail. For a full local image build, see [Development](Development#building-the-docker-image).

## 3. Tag and push

```bash
git tag v1.6.5
git push <remote> <branch>
git push <remote> v1.6.5
```

The tag must match `v*.*.*`. Pushing a branch never publishes anything; publishing is always deliberate.

## What CI does

The workflow is [`.github/workflows/docker-publish.yml`](https://github.com/Levitate0/Renzo-Shiori/blob/main/.github/workflows/docker-publish.yml). It runs on a `v*.*.*` tag push, or by hand (`workflow_dispatch`).

1. Builds the web UI with pnpm, then packages it as `RenzoBackend/wwwroot.zip` plus `wwwroot.sha256`.
2. Builds the sidecar fat jar with JDK 21 (`./gradlew :AndroidCompat:shadowJar`) and stages it, along with `enjarify`, into `RenzoBackend/sidecar/`.
3. Runs `dotnet test` on `RenzoBackend.Tests`.
4. Publishes the backend (`linux-x64`, framework-dependent) and the bundled OAuth proxy.
5. Checks that every artefact the Dockerfile copies is present. A missing OAuth proxy would otherwise fail silently.
6. Builds and pushes `ghcr.io/levitate0/renzo-shiori` for **`linux/amd64` only**. See [Docker image: why amd64 only](Installation#why-amd64-only).

The checkout uses Git LFS. The Gradle wrapper jar and some large DLLs are stored in LFS, and the build fails without them.

### Image tags

| Tag | When |
|---|---|
| `X.Y.Z` | Every version tag |
| `X.Y` | Every version tag |
| `sha-<full commit sha>` | Every build |
| `latest` | Only for a tag with no `-` in it (so `v1.7.0` moves `latest`, `v1.7.0-rc1` does not), or a manual run with **tag_latest** ticked |
| any extra tag | A manual run with **extra_tag** set (for example `testing`) |

### Manual runs

**Actions → Publish container image → Run workflow** builds any branch, tag or commit (`ref`). Use `extra_tag: testing` and leave `tag_latest` off to publish a test image without touching `latest`.

## 4. Verify the image

The package is public, so check it as an anonymous user:

```bash
docker logout ghcr.io
docker manifest inspect ghcr.io/levitate0/renzo-shiori:1.6.5
```

If that fails with `denied` or `manifest unknown`, the push didn't happen or the package isn't public.

After pulling and starting the new image, confirm the version:

```bash
curl -s http://localhost:9833/api/system/version
```

## 5. Write the GitHub release page

Create a release for the tag (GitHub web UI → **Releases → Draft a new release**, or `gh release create vX.Y.Z`). Title it with the version and write a changelog for people running the server:

- what changed that users will notice, in plain language
- fixes, and what the symptom was before
- anything an operator has to do: new settings or environment variables, a changed default, a database migration (these apply automatically on start, but say so), a needed restart

Server releases carry no binary assets; the image on GHCR is the deliverable. Point readers to it in the notes:

```
docker pull ghcr.io/levitate0/renzo-shiori:X.Y.Z
```

## Checklist

- [ ] `<Version>` bumped in `RenzoBackend/RenzoBackend.csproj`, in the release commit
- [ ] Tests pass (`dotnet test RenzoBackend.Tests/RenzoBackend.Tests.csproj -c Release`)
- [ ] Branch and `vX.Y.Z` tag pushed
- [ ] CI run green; image visible on GHCR
- [ ] Anonymous `docker manifest inspect` succeeds
- [ ] `/api/system/version` on a running instance reports the new version
- [ ] GitHub release page created, with a changelog
- [ ] If the change is user-facing, check whether Renzo Hub needs the same change and a release of its own
