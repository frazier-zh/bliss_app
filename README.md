# BLISS app hosting

Signed release builds of the BLISS Android app, and the manifest the app reads
to offer an update (app 0.3.1 and later). The source code lives in a private
repository; this repository only hosts what test users install. It is the
app's counterpart of [`bliss_firmware`](https://github.com/frazier-zh/bliss_firmware).

## What is here

| Path | Purpose |
|---|---|
| `manifest.json` | The only file the app reads from this branch. Lists the app versions the app may offer. |
| Releases `v<version>` | One GitHub Release per app version, with the signed APK `bliss-<version>.apk` as its asset. APKs are never committed. |
| `AGENTS.md` | The same procedure written for automated agents, with the rules it must not break. |

The app fetches
`https://raw.githubusercontent.com/frazier-zh/bliss_app/main/manifest.json`
when it starts and when App settings opens, at most once an hour. When the
manifest lists a version newer than the installed one, App settings shows an
"Update" button beside the version. The button opens that version's `url` in
the browser, where the tester downloads and installs the APK. The app never
downloads or installs anything itself.

## Manifest format (schema 1)

```json
{
  "schema": 1,
  "updated": "2026-12-01",
  "releases": [
    {
      "version": "0.3.1",
      "version_code": 16,
      "url": "https://github.com/frazier-zh/bliss_app/releases/tag/v0.3.1",
      "released": "2026-12-01",
      "min_android": 29,
      "notes": "One line shown in the app"
    }
  ]
}
```

| Field | Required | Meaning |
|---|---|---|
| `version` | yes | The APK's `versionName`, `major.minor.patch`. Shown in the app. |
| `version_code` | yes | The APK's `versionCode`. The app offers the entry with the highest code above its own; Android installs an update only over a lower code. |
| `url` | yes | `https` page the Update button opens: the version's release page. |
| `released` | no | `YYYY-MM-DD`. |
| `min_android` | no | Lowest Android API level the APK installs on (the app's `minSdk`; 29 is Android 10). A phone below it is not offered the version. |
| `notes` | no | One line of release notes. |

Unknown fields are ignored; any `schema` other than 1 makes the app ignore the
whole manifest. A malformed entry is skipped on its own. List the newest
version first.

## Installing an update

- The APK must be signed with the same release key as the installed app.
  Android refuses an update signed with another key, so a debug build installed
  from Android Studio cannot be updated this way: uninstall it first, which
  deletes the app's data on that phone.
- The phone must allow the browser to install apps. Android asks the first
  time.

## Release checklist

1. In the source repository: bump `versionCode` and `versionName` in
   `app/build.gradle.kts`, update `changelog.md`, commit.
2. Build the signed release APK with the BLISS release key (Android Studio:
   Build > Generate Signed App Bundle or APK > APK > release). Name it
   `bliss-X.Y.Z.apk`.
3. Create release `vX.Y.Z` here, tagged on `main`: title `BLISS X.Y.Z`, the
   changelog section as its text, `bliss-X.Y.Z.apk` as its asset.
4. Download the public asset once and install it over the previous release on
   a test phone.
5. Add the entry at the top of `releases` in `manifest.json`, set `updated`,
   commit `Offer app X.Y.Z` and push to `main`. Apps see it within about
   5 minutes (the raw CDN cache) and an hour (the app's own cache).

To stop offering a bad build, remove its entry from `manifest.json` and push;
keep the release. A fixed build gets a new version and a higher
`version_code`.
