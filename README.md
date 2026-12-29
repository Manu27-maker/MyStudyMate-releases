# MyStudyMate

MyStudyMate is an AI-powered study workspace available as a web app and a
native Android app. Both share the same Firebase project and account, so your
folders, notes, quiz and teach-back history, weekly plans, and activity stay
in sync across devices.

Upload a chapter as text, a PDF, a photo, or a recorded lecture. MyStudyMate
structures it into a clear study note with headings, bullets, a summary,
highlights, key terms, and a concept map; renders math formulas as real LaTeX;
then helps you study with practice quizzes, teach-back feedback, weak-topic
analysis, a weekly planner, and a note-grounded chat tutor.

This repository hosts the Android release APKs and the in-app update manifest.

## Download

- **Latest release (v1.9):**
  [MyStudyMate-1.9.apk](https://github.com/Manu27-maker/MyStudyMate-releases/releases/download/v1.9/MyStudyMate-1.9.apk)
  (Android 8.0+)
- **All releases:**
  <https://github.com/Manu27-maker/MyStudyMate-releases/releases>
- **Update manifest:**
  <https://raw.githubusercontent.com/Manu27-maker/MyStudyMate-releases/main/update.json>

The APK is signed with a debug key, so install updates over the existing app
rather than uninstalling it (uninstalling clears local app data).

## Features

### Study desk and notes

- Firebase sign-in with email/password and Google; editable profile and
  profile photo on Android.
- Folders and notes synced between web and Android; deleting a folder moves
  its notes to Uncategorized.
- Create notes from typed text, PDFs, images (vision), and recorded lectures
  (transcription), structured into headings, bullets, a summary, highlights,
  key terms, and a concept map.
- Full, short, and summary note views, concept map, highlight color, text
  size, font, and Listen mode to read notes aloud.

### Math and formula rendering

- Real LaTeX for inline and display formulas on both web (KaTeX) and Android
  (Compose LaTeX renderer).
- Supports `$...$`, `$$...$$`, `\(...\)`, and `\[...\]`, escaped `\$`, and
  Unicode fallbacks for malformed formulas.
- Older plain-text math such as `x^2`, `a_0`, `a_nx^n`, and `ax^2+bx+c` is
  recognized and rendered, including in section headings.
- Multi-step math solutions in notes, quiz explanations, and chat are written
  as numbered steps on separate lines instead of a single paragraph.

### Practice, guidance, and planning

- Stored five-question multiple-choice quiz decks with scoring.
- AI teach-back feedback with covered / missing / incorrect points and an
  "I disagree" flag.
- Per-note analysis and a dashboard showing average score, trend, weak topics,
  review count, and a study streak.
- Weekly study plan with per-session checkboxes, auto-planning pinboard, and
  a note-grounded chat tutor.
- Study loop on Android: an Up next queue derived from existing mastery and
  attempts, direct actions between quiz, teach-back, analysis, and notes,
  per-attempt-signature analysis caching with Analyze again, and read-only
  quiz and teach-back history in Analysis.
- Progress on the Android Pinboard: weekly goal progress from the current
  plan, daily study status beside the streak, a zero-filled 7-day UTC
  activity strip with totals, and a tap-to-open mastery-by-note list.

### Personalization, AI, and exports

- Light and dark themes, accent colors, and reduce motion.
- Bring your own Groq API key: tested before saving, encrypted on Android,
  and synced to your account so it restores on another device. Each device
  allows 20 AI actions per hour.
- Word (`.docx`) and PDF exports on web and Android.

### Android extras and updates

- Native Jetpack Compose UI with Material 3.
- Full offline support: read cached desk and notes, keep editing notes, rough
  notes, appearance, folders, quizzes, teach-back, weekly plans, and profile,
  and sync automatically on reconnect with a global sync banner. Cached figures
  render offline when available. AI and update checks show a clear offline
  message.
- Optional device-local daily study reminder per account on Android, with
  a chosen reminder time, notification permission guidance, and generic
  notification copy. Reminder settings stay on the device and are not synced.
- Camera/gallery image upload and PDF figure extraction (figures use Firebase
  Storage when available; notes still work without it).
- Profile photos are stored inline in the signed-in user's Firestore profile,
  so no Cloud Storage bucket is needed.
- **Account ΓåÆ App update** reads `update.json`. When `versionCode` is greater
  than the installed build, the app shows the version and release notes and
  opens the APK download in the browser. It never silently installs an APK.
