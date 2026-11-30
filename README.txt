PACKRAFT NZ — ANDROID APK PROJECT

This is a native Android WebView wrapper around the Packraft NZ app. It includes:
- App launcher icon and Android app identity
- GPS permission handling for the in-app location feature
- Internet access for maps, weather and live river feeds
- Local trip storage in WebView storage
- External links and the 111 dialler link opened by Android

BUILD THE APK (NO ANDROID STUDIO REQUIRED ON YOUR PHONE)
1. On a computer, sign in to GitHub and create a new empty repository named Packraft-NZ.
2. Extract this ZIP and upload all files and folders inside Packraft_NZ_Android_Project to the repository root.
3. Open the repository's Actions tab.
4. Select "Build Packraft NZ APK" and press "Run workflow" (or push to main).
5. When the workflow finishes, open the run and download the artifact named Packraft-NZ-debug-APK.
6. Extract the artifact ZIP to get app-debug.apk, then transfer it to your Android phone and install it.

IMPORTANT
- This project is configured to build a debug APK for testing, not a Play Store release.
- Android may ask you to allow installation from your browser or file manager.
- Internet is required for online maps, weather and external river services.
- GPS is requested only when the app asks the browser for your location.
- River gauge coverage varies by region; readings are not a safety rating. Always check official sources and call 111 in an emergency.
- A signed release APK / Play Store package needs a private signing key and further release setup.
