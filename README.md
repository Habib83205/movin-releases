# Movin — Every penny matters

Official signed Android release downloads for **Movin** (no source code is hosted in this repository).

## Latest Release: v1.0.19

- **Direct Download:** [Movin-v1.0.19.apk](https://github.com/Habib83205/movin-releases/releases/download/v1.0.19/Movin-v1.0.19.apk)
- **Release Notes:** [v1.0.19](https://github.com/Habib83205/movin-releases/releases/tag/v1.0.19)
- **Size:** 55,954,341 bytes
- **SHA-256 (APK):** `a7af6cddface428ad624879acfece00994feca4bb4a687d891643433db4353da`
- **Minimum Android:** Android 8.0+ (API 26), target Android 16 (API 36), Universal ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`)

## What's New in v1.0.19
- Strictly blocks telecom/SIM offers, daily bundles, unknown-number promos, and unbacked marketplace/order alerts while keeping verified bank, MFS, loan, recharge, and e-receipt transactions.
- Adds calm 6-stage thorough SMS verification with projected balance preview, truncation/undated warnings, and queued-event safety before anything is saved.
- Enforces strict chronological Asia/Dhaka date integrity (Bengali meridiems, seconds, oldest-to-newest replay, undated SMS quarantined).
- Splits duplicates into exact (always skipped) and borderline (explicit Skip / Link Existing / Add Anyway confirmation across Sync, Quick Add, Voice, and Bills).
- Prevents refresh, rebuild, and cloud sync from inflating balances or resurrecting deleted entries, bills, or ignored SMS (with updated Firestore security rules).

## Install Note
Enable **Install unknown apps** for your browser or file manager if prompted, and choose **Install anyway** if Play Protect shows an unrecognized-developer notice (signed with the same permanent release key for seamless in-place updates).