# quran-karim-releases

Public update channel for the **القرآن الكريم** Android app (package `com.ahmed.qurankarim`). This repository holds no source code and nothing private: only the installable APK and the small JSON file the app reads to find a newer version.

- `latest.json` is the update feed the app fetches when it opens.
- Each release carries the signed APK for that version.

The app only installs a download that is signed by the same certificate as the copy already on the phone, so a file from anywhere else will be refused.
