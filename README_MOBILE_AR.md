# Staff Scheduler - build APK from your phone

This is an Android Studio project with a GitHub Actions workflow that builds a debug APK in the cloud.

## Steps using an Android phone
1. Download this ZIP and extract it with your phone's Files app or ZArchiver.
2. Sign in to GitHub and create a new **public or private** repository named `Staff-Scheduler`.
3. Open the repository in Chrome. Use **Add file -> Upload files** and upload the *contents* of this folder (including the hidden `.github` folder and its `workflows/build-apk.yml` file). If the GitHub mobile page hides upload options, enable **Desktop site** in Chrome.
4. Commit the files to the `main` branch.
5. Open the repository's **Actions** tab. Select **Build Staff Scheduler APK**, tap **Run workflow**, then **Run workflow** again.
6. Wait for the run to finish with a green check. Open the completed run, scroll to **Artifacts**, and download `Staff-Scheduler-APK`.
7. Extract the downloaded artifact ZIP and install `app-debug.apk`. Android may ask you to allow Chrome or Files to install unknown apps.

## Notes
- This is a local prototype. Data is stored on this device only; there is no cloud sync, employee login, or permission system yet.
- The app is English-only and supports branches, employees, manual weekly shifts (AM/PM/OFF/AL), copying the previous week, and CSV export.
- APK is built by GitHub Actions; this ZIP itself is not an APK.
