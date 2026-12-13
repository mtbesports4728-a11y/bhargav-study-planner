# Bhargav Study Planner — Android APK build

This repository packages the existing `www/index.html` planner as an Android app using Capacitor and builds an installable debug APK using GitHub Actions.

## Build from a phone using GitHub

1. Create a **public** GitHub repository named `bhargav-study-planner`.
2. Upload the contents of this folder to the repository root (not the ZIP file itself).
3. Make sure the repository contains:
   - `package.json`
   - `capacitor.config.json`
   - `www/index.html`
   - `.github/workflows/build-apk.yml`
4. Open the repository's **Actions** tab.
5. Select **Build Android APK**.
6. Tap **Run workflow** (or wait for the first push build).
7. Open the completed workflow run.
8. Under **Artifacts**, download `bhargav-study-planner-debug-apk`.
9. Extract the downloaded artifact ZIP on Android and tap `app-debug.apk` to install it.
10. If Android asks, allow Chrome or Files to install unknown apps for this one installation.

## Notes

- This workflow builds a **debug APK** for personal installation/testing. It is not a Play Store release.
- GitHub Actions must be enabled for the repository.
- The APK artifact is retained for 14 days by this workflow; download it before expiry.
- The planner stores checked tasks in the app's local WebView storage on that device. Clearing app data or uninstalling the app can erase that progress.
- App ID: `com.bhargav.studyplanner`.
