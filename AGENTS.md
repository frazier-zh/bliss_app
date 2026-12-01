# Agent guide: publishing the BLISS app

This repository hosts signed release APKs of the BLISS Android app. The app
reads `manifest.json` on `main` and offers what it lists. Anything you commit
to `manifest.json` reaches test users within minutes, so follow this guide
exactly and stop to ask the user when a check fails. The format and the
release checklist are in `README.md`.

## Rules that must hold

1. **APKs are release assets, never commits.** The branch holds only
   `manifest.json` and docs. `.gitignore` keeps `*.apk` out.
2. **A published version is immutable.** Never replace or delete the asset of
   an existing release `vX.Y.Z`. A wrong build gets a new version with a higher
   `versionCode`.
3. **The manifest is the offer switch.** A release not in `manifest.json` is
   offered to nobody. Adding an entry is the step that reaches users; get the
   user's go-ahead for it unless they already asked you to publish that
   version.
4. **The entry must match the APK.** `version` is the APK's `versionName`,
   `version_code` its `versionCode`, and the code is higher than every entry
   already listed. Read both from the APK, not from the source:
   `aapt2 dump badging bliss-X.Y.Z.apk` (Android SDK `build-tools`) prints
   `versionCode` and `versionName`.
5. **The APK is signed with the release key** the installed apps carry.
   `apksigner verify --print-certs bliss-X.Y.Z.apk` (same `build-tools`) must
   show the same certificate digest as the previous release. A debug-signed
   APK is never published. The release certificate (since v0.3.1) has
   SHA-256 digest
   `482dcc7c65b4198ccf3fad2bea9d767c7568d62e23cf3f2eaea607f6945e1d4b`.
6. **`url` is the release page** (`https://github.com/frazier-zh/bliss_app/releases/tag/vX.Y.Z`),
   `https` only. Keep the JSON valid and the format in `README.md`; the app
   ignores the whole file if `schema` is not 1.

## Authentication

Git uses the github.com login stored in git's credential manager (the account
`frazier-zh`). Creating releases and uploading assets needs a token with
permission for this repository, or the user does it on github.com. Never
print, log or commit a token.
