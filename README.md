# zeepkist-build

The build and release pipeline shared by the Zeepkist mods, kept here so a change to it is one
edit rather than six.

A mod repo does not copy these workflows, it calls them. What stays in the mod repo is the part
that is actually about that mod: which assembly, which mod.io entry, what ships beside the DLL.

## Using it

`.github/workflows/ci.yml` in the mod repo:

```yaml
name: CI
on:
  push:
    branches: [ main, 'release/**' ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    uses: YoloDevDE/zeepkist-build/.github/workflows/ci.yml@v1
```

`.github/workflows/release.yml` in the mod repo:

```yaml
name: Release
on:
  push:
    branches: [ release ]
  workflow_dispatch:

jobs:
  release:
    permissions:
      contents: write
    uses: YoloDevDE/zeepkist-build/.github/workflows/release.yml@v1
    with:
      project: VertexSnapper
      modio-mod-id: ${{ vars.MODIO_MOD_ID }}
      # Only for a mod that reads something at runtime beside its DLL.
      extra-paths: assets
    secrets: inherit
```

`.github/workflows/thumbnail.yml` and `.github/workflows/media.yml` in the mod repo, for the
mod.io page rather than the build. Both are driven by a folder: change a picture, push, and the
page matches.

```yaml
name: Thumbnail
on:
  push:
    branches: [ main ]
    paths: [ 'assets/thumbnail/**' ]
  workflow_dispatch:

jobs:
  thumbnail:
    uses: YoloDevDE/zeepkist-build/.github/workflows/thumbnail.yml@v1
    with:
      modio-mod-id: ${{ vars.MODIO_MOD_ID }}
    secrets: inherit
```

```yaml
name: Media
on:
  push:
    branches: [ main ]
    paths: [ 'assets/media/**' ]
  workflow_dispatch:

jobs:
  media:
    uses: YoloDevDE/zeepkist-build/.github/workflows/media.yml@v1
    with:
      modio-mod-id: ${{ vars.MODIO_MOD_ID }}
    secrets: inherit
```

`assets/thumbnail` holds exactly one image and becomes the mod's logo. `assets/media` holds the
gallery and is synced, so what is in the folder is what the page shows, in filename order - and
a picture deleted there is deleted on mod.io. An empty folder is treated as a mistake and stops
the run rather than clearing the gallery. Both take jpg, jpeg or png up to 8MB; the logo also
has to be at least 512x288 and 16 / 9.

Neither runs on release, and neither ships anything in the zip. A new picture is not a new
version.

`@v1` is a tag in this repo, not a branch. A mod repo picks up a change here when that tag
moves - which is the point of the whole arrangement, and also the reason to move it
deliberately rather than pointing everything at `main`.

## What the mod repo still needs

| | Where | What |
| --- | --- | --- |
| `MODIO_TOKEN` | Secret | An OAuth2 token with the **write** scope. The read-only API key on your account page cannot upload - the version guard would pass and the upload would fail. |
| `MODIO_MOD_ID` | Variable | The mod's id on mod.io, from *Edit → Settings* on the mod page. |

Plus a `CHANGELOG.md` with a `## <version>` section for the version being released, and a
`Directory.Build.props` carrying the MinVer setup. No section, no release - the workflow stops
before it uploads anything.

## Releasing

```
git tag v1.2.3
git push origin main --tags
git checkout release && git merge --ff-only main && git push origin release
```

The push to `release` is what publishes. Everything before it is reversible.

The upload does not go live on its own. It lands on mod.io as an inactive file, so the changelog
and the zip can be read back before anyone gets it - and no update notification is sent until
the file is made live under *Files* on the mod page. Pass `activate: true` from the caller to
skip that step.
