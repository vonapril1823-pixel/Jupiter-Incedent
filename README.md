# Jupiter Incident 2011

A first-person survival horror game. Sneak through the Odyssey Nine, shoot the keys with a minigun, and survive the endless fight on Europa.

The whole game is one file: `www/index.html`. You can open it in any browser.

## Get an Android app (APK) with GitHub

1. Create a new repository on GitHub.
2. Upload everything in this folder to it (drag and drop the files, including the hidden `.github` folder), then commit to the `main` branch.
3. Open the **Actions** tab. The **Build Android APK** workflow runs by itself. If it doesn't, choose it and press **Run workflow**.
4. When it finishes (about 5 to 10 minutes), open the run and download **jupiter-incident-apk** from the Artifacts section. Unzip it.
5. Copy `app-debug.apk` to your phone and install it. Android will ask you to allow installs from unknown sources.

## Build it on your own computer

```bash
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
npx cap open android      # opens Android Studio, then press Run
```

Requires Node 20 and Java 17 (or Android Studio).

## Update the game

Replace `www/index.html` with a new version and push. GitHub builds a fresh APK.

## What works in the app

Works offline: the whole singleplayer game, including the intro, the ship, the Europa gate, the minigun, the jump and joystick controls, the death replay and the black box recording. Your best times and stats save on the device.

Needs claude.ai and does not work in the app: sign-in accounts, the shared leaderboard and multiplayer. The menu buttons stay, but they show "not available" and use device-only stats.

Might not work in the Android app: some phones' WebView has no text-to-speech voices or microphone speech recognition, so the voices, the V Talk button and the whispers may stay silent. The game still plays. The Google fonts are not bundled, so the app uses the system font.

## Releasing to the Play Store

The workflow builds a debug APK, which is fine for sharing and testing. A Play Store release needs a signed release build (`./gradlew bundleRelease`) with your own keystore. Keep that keystore private and never commit it.
