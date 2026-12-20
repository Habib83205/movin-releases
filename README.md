# Movin — Every penny matters

Official signed Android release downloads for **Movin** (no source code is hosted in this repository).

## Latest Release: v1.0.21

- **Direct Download:** [Movin-v1.0.21.apk](https://github.com/Habib83205/movin-releases/releases/download/v1.0.21/Movin-v1.0.21.apk)
- **Release Notes:** [v1.0.21](https://github.com/Habib83205/movin-releases/releases/tag/v1.0.21)
- **Size:** 55,960,521 bytes
- **SHA-256 (APK):** `db5657e24ed979f285e751632621604d3fbda8847416b13889f44976296fca9e`
- **Minimum Android:** Android 8.0+ (API 26), target Android 16 (API 36), Universal ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`)

## What's New in v1.0.21
- Auto-recognizes real Bangladesh bank salary SMS & notifications (Meghna, MGBL, TBL-ALERT, Sonali, Pubali, BRAC, City, IBBL, BEFTN/EFT, Bengali, Eid/Festival bonus, narration-only salary) directly as incoming Salary instead of leaving them in Manual Review.
- Fixes outgoing Pathao Pay & PalmPay deductions being misclassified as "Add Money" transfers; now accurately recorded as outgoing Expense/Payment while preserving real bank-to-bKash Add Money transfers.
- Protects Trust Bank `TBL-ALERT` without loosening `TBL_COMBO` / `TBL_DATA` telecom spam blocks.
- Remembers manual direction & Monthly Salary corrections safely as keyword-scoped rules synced across Firestore and Kotlin.

## Install Note
Enable **Install unknown apps** for your browser or file manager if prompted, and choose **Install anyway** if Play Protect shows an unrecognized-developer notice (signed with the same permanent release key for seamless in-place updates).