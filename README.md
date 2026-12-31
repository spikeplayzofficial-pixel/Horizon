# Horizon Vale — Android APK Builder

This project packages the supplied Horizon Vale Phase 10 HTML game into an Android app using Capacitor. GitHub Actions builds a **debug APK** automatically.

## Upload from an Android phone

1. Create a new GitHub repository named `horizon-vale-apk` (Public or Private).
2. Upload **all files and folders inside this ZIP** to the repository root. Make sure the `.github/workflows/build-apk.yml` workflow is included. The `www` folder must contain `index.html`.
3. Open the repository's **Actions** tab. If GitHub asks, enable Actions for the repository.
4. Select **Build Horizon Vale APK** and tap **Run workflow**. A push to `main` or `master` also starts the workflow automatically.
5. Wait for the workflow to finish successfully. Open the completed run and download the `Horizon-Vale-debug-APK` artifact.
6. Extract the downloaded artifact ZIP to get `app-debug.apk`, then install it on your Android device.

## Notes

- This produces a **debug APK for testing**, not a signed Play Store release.
- The game currently loads Three.js from a CDN, so the first launch and 3D game content require an internet connection.
- Build success depends on GitHub Actions and Android/Gradle dependency availability. The workflow has been prepared, but it has not been run against your GitHub account.
- If the build fails, open the failed workflow run and share its error log so it can be fixed.
