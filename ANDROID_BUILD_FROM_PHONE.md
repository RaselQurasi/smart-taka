# Build Smart Taka APK using only your Android phone

This project includes a GitHub Actions workflow that builds a debug APK in the cloud. You do not need Android Studio or a computer.

## A. Upload the source to GitHub (using Chrome on your phone)
1. Download `Smart_Taka_Project.zip` and extract it with your phone's Files app.
2. Open https://github.com and sign in or create a GitHub account. This is only for building/downloading the APK; Smart Taka itself does not require an account.
3. Create a new repository named `smart-taka`. You can make it Private.
4. Open the repository, choose **Add file → Upload files**.
5. Upload the *contents* of the `smart-taka` folder (not the enclosing folder): `index.html`, `app.js`, `styles.css`, `manifest.webmanifest`, `sw.js`, `assets/`, `capacitor.config.json`, `package.json`, and `.github/workflows/android-apk.yml`.
6. Make sure the `.github/workflows/android-apk.yml` workflow file is included. If the mobile upload page hides dot-folders, use GitHub's web editor to create that path and paste the workflow content from this project.
7. Commit the files to the repository's default branch.

## B. Run the APK build
1. In the repository, open the **Actions** tab.
2. Select **Build Smart Taka Android APK**.
3. Tap **Run workflow**, then tap the green **Run workflow** button.
4. Wait for the run to finish successfully.
5. Open the completed run and scroll to **Artifacts**.
6. Download `Smart-Taka-debug-APK`, extract the downloaded ZIP, and find `app-debug.apk`.
7. Open the APK on your phone and allow installation from your browser/files app if Android asks.

## C. Important notes
- This produces a debug APK for personal testing, not a Play Store release APK.
- Android may show a warning because this APK is not signed with a Play Store release key. Install only APKs you built from your own repository.
- The app works offline after installation and does not ask for sign-up/login.
- Android app data is stored locally inside the app. Export a backup before uninstalling or changing phones.
- A web preview opened from `content://` cannot install itself. The install prompt works only when served from a secure HTTPS site or inside a native APK.
- Android will always ask the user to confirm APK installation. An app cannot silently install itself by tapping its own plus button.

## D. If GitHub's mobile upload cannot upload folders
Use the repository's **Add file → Create new file** option to create each folder/file path, or use GitHub Codespaces from the browser. The workflow file path must be exactly `.github/workflows/android-apk.yml`.
