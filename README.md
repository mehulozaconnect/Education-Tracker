# Home Classroom

Home study tracker for Freya (Std 5) and Viom (Std 1), SSC board, English medium.

- Daily log: what was taught at home and in tuition, homework, worksheet photos (AI reads them)
- Question papers built from logged topics, weak topics weighted; Viom's maths and handwriting sheets
- Viom's skill ladder (from his Sr KG report), kid mode with screen time earned per mission
- Freya's grade trend and careless vs didn't-know marks
- Sunday review

## Install on Android

Open the latest release on your phone (Releases, "Home Classroom for Android"), download `home-classroom.apk`, open it and allow installing from this source. Later builds install over it and keep your data.

## AI

Settings, Gemini API key (free from https://aistudio.google.com/apikey). The key stays on the phone.

## Where things are

- The app itself: `android/app/src/main/assets/www/index.html`
- The Android shell (WebView, read-aloud, print, camera, backup to Downloads): `android/app/src/main/java/com/mehul/homeclassroom/MainActivity.java`
- Every push to the `home-classroom` branch that touches `android/` builds a signed APK and publishes it as a release.
