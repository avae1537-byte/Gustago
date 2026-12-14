# GUSTAGO Android APK

This repository contains the Android wrapper and automated release builds for GUSTAGO.
The app opens the live marketplace at <https://gustago.app> in a secure Android WebView.

## Android APK for testing

Run the **Build and publish GUSTAGO Android APK** workflow manually to create a debug-signed APK for direct Android installation.

## Google Play release

The **Build signed GUSTAGO Play Store bundle** workflow creates a signed Android App Bundle (AAB) for Google Play. It requires these private GitHub Actions secrets:

- `GUSTAGO_UPLOAD_KEYSTORE_BASE64`
- `GUSTAGO_UPLOAD_STORE_PASSWORD`
- `GUSTAGO_UPLOAD_KEY_ALIAS`

The package name is `app.gustago.marketplace`. Keep it unchanged after creating the Play Console listing.
Keep the same upload-key secrets for every future release; replacing the upload key may require a reset in Play Console.

The Android release targets API 36. The APK is for testing; use the signed AAB for Google Play submission.
