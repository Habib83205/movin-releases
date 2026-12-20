# Movin — Every penny matters

Official signed Android release downloads for **Movin** (no source code is hosted in this repository).

## Latest Release: v1.0.18

- **Direct Download:** [Movin-v1.0.18.apk](https://github.com/Habib83205/movin-releases/releases/download/v1.0.18/Movin-v1.0.18.apk)
- **Release Notes:** [v1.0.18](https://github.com/Habib83205/movin-releases/releases/tag/v1.0.18)
- **Size:** 55,918,182 bytes
- **SHA-256 (APK):** `f7409f287d400fb7f62bac7312831a40b72c345ccf72a31d824014410f545442`
- **Minimum Android:** Android 8.0+ (API 26), target Android 16 (API 36), Universal ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`)

## What's New in v1.0.18
- Global cross-wallet deduplication across SMS & notifications (stops duplicates like Teletalk under `Bank` & `TELETALK`).
- Hard-blocked Teletalk, MyTeletalk, 155/158, GP, Robi, Airtel & Banglalink senders/apps while keeping completed bKash/Nagad/Rocket recharges.
- Fixed un-checkpointed `Bank` dropping negative from `0`, added hyphenated Nagad `Cash-Out`/`Send-Money`/`Cash-In` & `Comm:` support, and recognized completed Pathao Pay / marketplace seller payments while rejecting unpaid quotes.
- Fixed Cloud Sync Sign-In showing plain `"Error"` — now displays clear human-readable messages.
- Added **This Month** & **1M** ranges (default **This Month**, `Asia/Dhaka` cutoff) to **Reset & Re-Sync All SMS**, plus **Export Math Audit** inside **Settings -> Cloud Sync**.
- 100% local, unlimited, offline-capable with zero external AI APIs or keys.

## Install Note
Enable **Install unknown apps** for your browser or file manager if prompted, and choose **Install anyway** if Play Protect shows an unrecognized-developer notice (signed with the same permanent release key for seamless in-place updates).