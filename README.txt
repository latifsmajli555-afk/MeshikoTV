MESHiKO.TV ANDROID APP - ANDROID STUDIO PROJECT

This project creates an Android WebView app that opens https://meshiko.tv/.
Included:
- WebView with JavaScript and local storage
- Back navigation inside Meshiko.tv
- Video playback support through Android WebView
- Web downloads through Android Download Manager
- File chooser support for website upload controls
- External links opened outside the app
- Meshiko-inspired temporary launcher icon

BUILD AN APK WITHOUT INSTALLING ANDROID STUDIO LOCALLY
1. Create/sign in to a GitHub account.
2. Create a new repository and upload the contents of this project.
3. In the repository, open Actions.
4. Select "Build Meshiko.tv Android APK" and press "Run workflow".
5. When the workflow finishes, open the run and download the artifact named
   "MeshikoTV-Android-debug-APK". It contains app-debug.apk.
6. Test the APK on an Android phone before distributing it.

IMPORTANT
- This project ZIP is NOT itself an APK.
- The GitHub workflow builds a DEBUG APK for testing. It is not a signed
  production release and is not Play Store-ready.
- Before distributing publicly, replace the temporary launcher icon with the
  official Meshiko.tv square icon and create a signed release APK/AAB.
- Android WebView video compatibility depends on the site's player, codecs,
  DRM and ad providers. Test playback, subtitles, ads and downloads on devices.
- iPhone cannot install an Android APK. For iPhone use the website PWA or build
  a separate iOS app.
