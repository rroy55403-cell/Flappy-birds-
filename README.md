# Rich Birds Android APK project

This project packages the supplied `Rich Birds` HTML5 canvas game in a native Android WebView shell. The original game HTML is preserved at `app/src/main/assets/index.html`.

## Build APK using GitHub Actions (phone-friendly)
1. Create a GitHub repository named `rich-birds-android`.
2. Upload all files and folders from this project to the repository root.
3. Ensure the default branch is named `main`.
4. Open the repository's **Actions** tab and select **Build Rich Birds APK**.
5. Tap **Run workflow** (or push a commit to `main` to trigger a build).
6. When the run completes, open it and download the `Rich-Birds-debug-APK` artifact.
7. Extract the ZIP and install `app-debug.apk` on your Android phone. If Android asks, allow installation from that browser/file manager.

## Build locally
Requires JDK 17, Android SDK platform 35, Build Tools 35.0.0, and Gradle 8.9:

```bash
gradle assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`.

This is a debug APK for testing. A release APK for Play Store distribution should be signed with your own private release key.
