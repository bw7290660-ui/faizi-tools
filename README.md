# Faizi Tools — Android starter project

This project packages the Faizi Tools dark/lime menu UI in a native Android WebView shell.

## Build an APK from a phone using GitHub Actions
1. Upload this project folder to a new GitHub repository (or upload the ZIP and extract it in the repository).
2. Open the repository's **Actions** tab.
3. Select **Build Faizi Tools APK** and tap **Run workflow**.
4. When the workflow finishes, open the run and download the `Faizi-Tools-debug-apk` artifact.
5. Extract the artifact ZIP; install `app-debug.apk` on your Android phone.

## Current scope
- Includes the five-tab navigation, Home, Tools list, Add sheet, Favorites, Profile, and tool starter forms.
- Kalkulator Untung performs a local profit calculation.
- This is a UI starter build. Firebase email/password + Google sign-in, online database/sync, actual graphic editors, QR generation, live market prices, and nickname provider APIs are not connected yet. They require Firebase project configuration and the relevant service/API credentials. Do not enter real passwords into this prototype.

Application ID: `com.faizitools.app`
Version: `1.0.0`
