# VFS Global Kiosk — Android Kiosk APK Project

This Android Kotlin WebView project wraps your customized VFS Global Kiosk Portal (including any attached PDFs) inside a native Android application.

## Option A: Build APK Automatically in the Cloud (GitHub Actions — Zero Local Setup)
1. Create a new repository on GitHub and upload all files from this folder.
2. Open the **Actions** tab in your GitHub repository.
3. Click **Build Android APK** and wait ~2 minutes.
4. Download **app-debug.apk** from the Artifacts section and install it on your Android device or kiosk tablet.

## Option B: Build APK Locally with Android Studio
1. Open this folder in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Locate `app/build/outputs/apk/debug/app-debug.apk`.
