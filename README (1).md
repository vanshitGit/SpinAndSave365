# Spin & Save 365 — Android MVP

A native Android starter app for a personal 365-day savings challenge.

## Included
- Cream / beige / orange visual theme
- Personal UPI ID setup
- Daily spin (one spin per local calendar day)
- Unique amount sequence: ₹1 through ₹365, shuffled once per challenge
- QR code generated for the user's own UPI ID and selected amount
- UPI deep link to open an installed UPI payment app
- Manual "I HAVE PAID" confirmation
- Local progress persistence using SharedPreferences

## Important payment limitation
This MVP does **not** verify bank settlement. The "I HAVE PAID" button is a user assertion, not proof of payment. For production, integrate a payment provider / PSP flow that supports payment status callbacks or another compliant verification mechanism. Do not treat screenshots or client-side callbacks as authoritative payment proof.

## Build in Android Studio
1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open this folder as an existing Gradle project.
3. Allow Gradle sync to complete.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Press Run.

To create an APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Current MVP notes
- The app stores the UPI ID and progress locally on the device.
- No account login, cloud backup, admin panel, or payment-provider verification is included.
- The wheel is a visual wheel; the random amount selection uses a shuffled amount list and never repeats a completed amount.
- The challenge uses 365 sequential daily opportunities from the date the user starts. The UI header currently displays 2027 as the planned campaign year.
- Before publishing, add a privacy policy, account/data deletion flow if accounts are introduced, production payment integration, accessibility testing, and Play Store compliance review.

## Build an APK using only your phone (GitHub Actions)
A cloud build workflow is included at `.github/workflows/android-apk.yml`.

1. Create a GitHub account or sign in using your phone browser.
2. Create a new **public** repository named `SpinAndSave365` (public repositories allow GitHub Actions on the free plan; check current GitHub limits).
3. Upload the project files and folders from this ZIP into the repository root. Make sure `.github/workflows/android-apk.yml` is included.
4. Open the repository's **Actions** tab and run **Build Android APK** (or wait for the push build).
5. Open the successful workflow run, scroll to **Artifacts**, and download `Spin-and-Save-365-debug`.
6. Extract the artifact ZIP on your phone, tap `app-debug.apk`, and allow installation from your browser/files app if Android asks.

This is a debug APK for personal testing, not a Play Store release. Keep the repository free of secrets. If GitHub's mobile upload interface makes folder upload difficult, use the GitHub website's browser desktop mode or a mobile Git client that supports pushing folders.
