# buckme Android project — Cloud APK build

This project includes a GitHub Actions workflow that builds the debug APK in GitHub's cloud. No Android Studio is required on your PC.

## Build in the cloud
1. Sign in to GitHub and create a new **private** repository.
2. Upload the contents of this folder to the repository (the `.github` folder must be included).
3. Open the repository's **Actions** tab.
4. Select **Build buckme APK** and click **Run workflow** (or wait for the first push build).
5. When the run finishes, open it and download the `buckme-debug-apk` artifact.
6. Extract the downloaded artifact ZIP; it contains `app-debug.apk`. Transfer it to your Android phone and install it.

## Notes
- This is a virtual-money demo only. It does not connect to real banks or payment networks.
- This is a debug APK, not a Play Store release build.
- The app's demo balances are stored locally in WebView storage.
