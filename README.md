# Articulate – mobile app

Files: index.html (the app), manifest.webmanifest + sw.js + icons (installable, offline), package.json + capacitor.config.json (native wrapper).

## Option A – Install as an app (PWA, quickest, Android + iOS)
1. Upload this folder's files to any HTTPS host (Netlify Drop, GitHub Pages, Cloudflare Pages, Vercel).
2. Open the URL on your phone.
   - Android (Chrome): menu > Install app.
   - iPhone (Safari): Share > Add to Home Screen.
It then opens full-screen and works offline. Automatic scoring needs speech recognition: Chrome on Android works; iOS Safari support is limited, so use Option B there or the self-rating fallback.

## Option B – Native app (APK / iOS), speech recognition included
Needs Node 18+. Android needs Android Studio; iOS needs a Mac with Xcode.
    npm install
    npm run prep
    npx cap add android      # and/or: npx cap add ios
    npm run sync
    npx cap open android     # build > Build APK(s), or run on a device

Permissions to add:
- Android, android/app/src/main/AndroidManifest.xml:
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
- iOS, ios/App/App/Info.plist:
    NSMicrophoneUsageDescription = "Record your practice."
    NSSpeechRecognitionUsageDescription = "Score your articulation."

index.html detects Capacitor's speech-recognition plugin and uses it automatically when the browser has none.
After editing index.html, run `npm run sync` again.
