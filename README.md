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
