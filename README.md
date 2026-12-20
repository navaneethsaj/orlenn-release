# Orlenn releases

Public **GitHub Releases only** for Orlenn desktop installers. Application source lives in the private `orlenn` repo.

## Download URLs (latest)

Install links in the app resolve to:

- `https://github.com/navaneethsaj/orlenn-release/releases/latest/download/orlenn-macos.dmg`
- `https://github.com/navaneethsaj/orlenn-release/releases/latest/download/orlenn-windows.exe`
- `https://github.com/navaneethsaj/orlenn-release/releases/latest/download/orlenn-linux.AppImage`

## How releases are published

1. In the **private** Orlenn repo, push a version tag: `git tag v0.1.0 && git push origin v0.1.0`
2. The **Desktop release** workflow builds macOS / Windows / Linux artifacts and creates a release **in this repository** with the same tag.

### One-time setup (private `orlenn` repo)

Add a GitHub Actions secret:

| Secret | Value |
|--------|--------|
| `RELEASES_GITHUB_TOKEN` | Personal access token with **Contents: Read and write** on **`orlenn-release`** (fine-grained PAT recommended; classic `repo` scope also works if this repo is under the same account). |

Without this secret, CI can build installers but cannot upload to this public repo.

## Manual release

Build locally in `orlenn` (`npm run release:desktop:mac`, etc.), then create a release here on GitHub and attach the files from `orlenn/web/release/`.