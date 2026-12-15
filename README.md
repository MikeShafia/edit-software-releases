# Auto Reel releases

Public download mirror for **Auto Reel** (the Reel Editor desktop app).

The app's source lives in a private repository. Release assets on a private
repo need authentication to download, and the in-app updater makes anonymous
requests, so every tagged build is copied here by the source repo's `build`
workflow (or by its manual `re-mirror` workflow).

## Download

Get the newest build from the
[latest release](https://github.com/MikeShafia/edit-software-releases/releases/latest).
Builds currently target **macOS on Apple silicon (arm64)** only.

| File | What it is |
|---|---|
| `Auto.Reel_<version>_aarch64.dmg` | Installer for a first install |
| `Auto.Reel_aarch64.app.tar.gz` | Update bundle the in-app updater downloads |
| `Auto.Reel_aarch64.app.tar.gz.sig` | Signature the updater checks before installing |
| `latest.json` | Update manifest the app polls |

Once the app is installed it updates itself. The updater reads
`releases/latest/download/latest.json` from this repo and only offers a build
whose version is higher than the installed one.

## Maintaining this repo

Nothing here is edited by hand. Releases are created by automation using the
`RELEASES_TOKEN` secret in the source repo, and commits to this repo have no
effect on what the app downloads. Do not delete or rename release assets:
installed copies of the app look for them by these exact names.
