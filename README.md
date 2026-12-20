# Movin — Every penny matters

Official signed Android release downloads for **Movin** (no source code is hosted in this repository).

## Latest Release: v1.0.20

- **Direct Download:** [Movin-v1.0.20.apk](https://github.com/Habib83205/movin-releases/releases/download/v1.0.20/Movin-v1.0.20.apk)
- **Release Notes:** [v1.0.20](https://github.com/Habib83205/movin-releases/releases/tag/v1.0.20)
- **Size:** 55,957,633 bytes
- **SHA-256 (APK):** `3360d5b9f73295b7b1b8301eea09883bde628a8035b5d2784104c34007ff4df6`
- **Minimum Android:** Android 8.0+ (API 26), target Android 16 (API 36), Universal ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`)

## What's New in v1.0.20
- Fixed Firestore Android WebView transport (auto-detect long polling + single-tab persistent cache + network wake) to eliminate false offline errors.
- Replaced `merge: false` overwrites with `merge: true` + `deleteField()` for cleared optional fields so immutable `uid` / `createdAt` fields never trigger `permission-denied`.
- Added strict Firestore rules-safe field sanitizers, tombstone caps (500/bucket), and single-doc batch fault isolation so one bad legacy doc never blocks sync.
- Surfaces real Cloud Sync error codes/reasons directly inside **Settings -> Cloud Sync** and auto-retries when internet returns.

## Install Note
Enable **Install unknown apps** for your browser or file manager if prompted, and choose **Install anyway** if Play Protect shows an unrecognized-developer notice (signed with the same permanent release key for seamless in-place updates).