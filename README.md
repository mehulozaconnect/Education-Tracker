# StudyNest

Home learning for Freya and Viom. Logo: two owlets in a nest, a big blue one for Freya and a small orange one for Viom, with a star above (Freya picked it).

Home study tracker for Freya (Std 5) and Viom (Std 1), SSC board, English medium.

- Daily log: what was taught at home and in tuition, homework, worksheet photos (AI reads them)
- Question papers: AI papers from logged topics plus your own requirements; write your own (typed, AI fills answers and marks); from a photo of any paper; blank editor; edit any paper; Viom's maths and handwriting sheets
- Answer-sheet checking: photograph the answers, AI marks each one against the key (careless / didn't know / not attempted, part marks), result card with tap-to-correct, weak topics feed revision; printable result card and progress card
- Viom's skill ladder (from his Sr KG report), kid mode with screen time earned per mission
- Freya's grade trend and careless vs didn't-know marks
- Progress tab with two sections. Freya: exam-ready score, report card journey, subjects vs goal, paper scores, careless vs didn't-know marks, study-day calendar, subject balance, how lessons landed, badges, insights. Viom: skills ring, skill map, missions per day, skills secured over time, practice calendar, stars, badges, insights. Plus This week (Sunday review)
- Today tab: what needs doing for each child and why (spaced revision of weak topics, weakest subject, neglected subjects, practice-paper gaps, careless-mark trend, Viom's stuck or fading skills), plus an AI time-blocked timetable
- Themes: phone / light / dark, five accent colours
- Daily auto-backup to Downloads/Home Classroom, share backup to Drive or WhatsApp, restore
- Storage: data size, clear cache, delete old papers and thumbnails, erase (backs up first)

## Install on Android

Open the latest release on your phone (Releases, "StudyNest for Android"), download `studynest.apk`, open it and allow installing from this source. Later builds install over it and keep your data.

## AI

Settings, Gemini API key (free from https://aistudio.google.com/apikey). The key stays on the phone.

## Where things are

- The app itself: `android/app/src/main/assets/www/index.html`
- The Android shell (WebView, read-aloud, print, camera, backup to Downloads): `android/app/src/main/java/com/mehul/homeclassroom/MainActivity.java`
- Every push to the `home-classroom` branch that touches `android/` builds a signed APK and publishes it as a release.
