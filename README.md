# Movin — Every penny matters

Official signed Android release downloads for **Movin** (no source code is hosted in this repository).

## Latest Release: v1.0.17

- **Direct Download:** [Movin-v1.0.17.apk](https://github.com/Habib83205/movin-releases/releases/download/v1.0.17/Movin-v1.0.17.apk)
- **Release Notes:** [v1.0.17](https://github.com/Habib83205/movin-releases/releases/tag/v1.0.17)
- **Size:** 55,915,243 bytes
- **SHA-256 (APK):** `da3f0aece734bbebbc3b42436d1e6f19847477dfe2d4e50d2194a243eb0e796f`
- **Minimum Android:** Android 8.0+ (API 26), target Android 16 (API 36), Universal ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`)

## What's New in v1.0.17
- Fixed Refresh / Re-Sync balance inflation with strict Android SMS `_ID` deduplication and locked 5-wallet sender-first mapping (`bKash`, `Nagad`, `Rocket`, `Bank`, `Cash`).
- Fixed 6-month-old SMS appearing as recent with strict `dd/MM/yyyy` `Asia/Dhaka` (`+06:00`) timestamps.
- Stopped bKash/MFS SMS mentioning another bank from leaking into the Bank wallet or creating phantom wallets.
- Improved loan/fee/Bengali parsing, `proof_only` bill status accuracy, and safer atomic cloud reset/sync ordering.

## Install Note
Enable **Install unknown apps** for your browser or file manager if prompted, and choose **Install anyway** if Play Protect shows an unrecognized-developer notice (signed with the same permanent release key for seamless in-place updates).