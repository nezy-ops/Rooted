<div align="center">

<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />

  <h1>Built with AI Studio</h2>

  <p>The fastest path from prompt to production with Gemini.</p>

  <a href="https://aistudio.google.com/apps">Start building</a>

</div>

# Rooted — Bible app for teens

Grow closer to God, one verse at a time. Short readings for teenagers:
daily verse, 5-minute devotional and small habits to stay rooted.

## Download the APK

1. Open [Releases v1.0](../../releases/tag/v1.0)
2. Download `Rooted-v1.0.apk` (or the `.apk` in Assets)
3. Open the file on your phone and tap Install.
   If Android asks to allow installs from your browser/files app, allow it for this file — that's normal.

**Package:** `com.nezyops.rooted` · **Version:** 1.0 (versionCode 1) · **Built:** GitHub Actions (debug signing)

## What the app does

- Opens offline with daily verse, devotional and Advent roots checklist
- Tap verse refs to switch the day's verse
- No ads, no paywalls, no internet needed

## Build it yourself (optional)

```bash
./gradlew assembleDebug
# APK is at:
# app/build/outputs/apk/debug/app-debug.apk
```

CI: `.github/workflows/build-apk.yml` builds `assembleDebug` and publishes a Release asset on every push to `main`.
