INFINITE NOTES — Android project

The APK must be compiled with Android SDK. This project includes a GitHub Actions workflow that can build it in the cloud.

BUILD THE APK WITHOUT INSTALLING ANDROID STUDIO:
1. Create a GitHub account and sign in.
2. Create a new repository named InfiniteNotes.
3. Unzip this project on your computer.
4. Upload all files and folders from inside InfiniteNotes to the repository (including the hidden .github folder).
5. Open the repository's Actions tab.
6. Select "Build Infinite Notes APK" and press "Run workflow" (or wait for the automatic build after pushing to main).
7. When the workflow finishes successfully, open the run and download the artifact named "InfiniteNotes-APK".
8. Extract the downloaded artifact. It contains app-debug.apk. Transfer it to your Android phone and install it.

ALTERNATIVE:
Open this folder in Android Studio, allow Gradle sync, then choose Build > Build Bundle(s) / APK(s) > Build APK(s).

Features: infinite movable canvas, zoom, text notes, freehand drawing, local autosave, JSON export/import.
