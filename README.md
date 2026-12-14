# GUSTAGO Android APK

This repository contains the Android wrapper and automated APK build for GUSTAGO.
The app opens the live marketplace at <https://gustago.app> in a secure Android WebView.

## Download

Open the repository's **Releases** page and download the latest `GUSTAGO-Android.apk`.
The build also appears as a downloadable artifact on the corresponding GitHub Actions run.

## Build

Pushes to `main` build a debug-signed APK and publish it as a GitHub Release.
To build locally, use Android SDK Platform 35, JDK 17, and Gradle 8.11.1:

```sh
gradle -p android-app assembleDebug
```

This APK is for direct Android installation and testing. It is not a Google Play release.
