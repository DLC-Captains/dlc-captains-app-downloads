# DLC Riders — Official Android Downloads

Download the latest Android installer from the **Releases** page:

https://github.com/dlc-hunger-riders-live/dlc-rider-app-downloads/releases/latest

The APK is published automatically after the build workflow completes successfully.

## Maintainer setup

The app source repository is private. Add a GitHub Actions repository secret named `SOURCE_REPO_TOKEN` to this downloads repository. The token must have read-only Contents access to `dlc-hunger-riders-live/dlc-rider-app`.

Then open **Actions → Build and publish DLC Riders APK → Run workflow**. After the run succeeds, the APK will appear in Releases as `DLC-Riders.apk`.

<!-- Release build trigger: rider app v1.0.28 with compact selected dates and automatic booking/saved-shift durations. -->


<!-- Rebuild signed APK with corrected 24-hour shift times and visible date selectors: source commit 46de4b7bddf6d3755f0f30329c762ddcca15650a -->
