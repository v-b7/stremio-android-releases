# stremio-android-releases

Release channel for the private family build of Stremio Android, a Stremio-compatible Android app
based on an MIT-licensed upstream project (see `LICENSE`).

This repository holds **release artifacts only** — there is no source code here.

- `stremio-android-<version>-arm64-v8a.apk` — signed release APK (signed with the family release key).
- `SHA256SUMS.txt` — SHA-256 checksums of the release assets; the in-app updater checks the APK
  against it and refuses anything not signed with the same key as the installed app.
- `CHANGELOG.md` — notes for each release.

The app's in-app updater ("Settings → App updates") reads the latest release from this repository.
