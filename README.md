# Movin — Every penny matters

Official signed Android release downloads for **Movin** (no source code is hosted in this repository).

## Latest Release: v1.0.22

- **Direct Download:** [Movin-v1.0.22.apk](https://github.com/Habib83205/movin-releases/releases/download/v1.0.22/Movin-v1.0.22.apk)
- **Release Notes:** [v1.0.22](https://github.com/Habib83205/movin-releases/releases/tag/v1.0.22)
- **Size:** 55,965,495 bytes
- **SHA-256 (APK):** `2e4b1ebff23ef163e76740f47350084d3dc2a290eca2d2ed56056a1b73cfb945`
- **Minimum Android:** Android 8.0+ (API 26), target Android 16 (API 36), Universal ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`)

## What's New in v1.0.22
- Fixes frozen/wrong Bank balance: merged Bank → bKash transfers preserve both wallets' closing balances (including `0.00`), track per-leg timestamps & split MFS/Bank fees, and isolate multi-account/card checkpoints cleanly.
- Hardens balance & direction parsing across TS & Kotlin (bare zero, dotted/worded/negative balances, `Remaining balance`, `Avl Limit` / `minimum due` masking, `Fee + VAT` with inclusive VAT guard, `Cr. card`, `received by merchant`, `No refund`, and `transferred to your A/C` fixes).
- Fixes native `readPastSms` telemetry (real blocked counts, honest `READ_SMS` / blank-exception aborts, newest-first truncation order) and Cloud Reset tombstones / delete-before-stamp ordering / persisted retry / phantom wallet filtering.
- Prevents silently hiding borderline cross-account purchases, fixes `calendar_month` vs `salary_to_salary` reset cutoffs, expands bill title stopwords, and upgrades masked **Export Math Audit** diagnostics.

## Install Note
Enable **Install unknown apps** for your browser or file manager if prompted, and choose **Install anyway** if Play Protect shows an unrecognized-developer notice (signed with the same permanent release key for seamless in-place updates).