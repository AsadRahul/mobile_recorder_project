# Expo Audio Recorder - Assignment

This is a starter Expo React Native project for the **Mobile App Developer - Assignment**.
It implements reliable audio recording with Pause / Resume / Stop, saves recordings, and allows playback.

## Features implemented
- Request microphone permission
- Start recording, Pause, Resume, Stop
- Save recording file and show playback controls (play/pause)
- Attempt to keep recording when app goes to background using `staysActiveInBackground`
- Handle AppState changes and interruptions (best-effort)

> Note: Background recording behaviour depends on device, OS version, and Expo/native capabilities. For production-grade background audio recording across all cases you may need a bare React Native app with native background modes configured.

## How to run

1. Install dependencies:
```bash
npm install
# or
yarn
```

2. Start Expo:
```bash
npm start
```

3. Run on device (recommended) or simulator:
- For iOS device: `expo run:ios` or use the Expo Go app (some background features require building a custom dev client)
- For Android: `expo run:android` or open in Expo Go

## Files
- `App.js` — main app with recording & playback logic
- `package.json` — project config
- `.gitignore`

## Demo notes for reviewers
- Grant microphone permission when prompted.
- Press **Record** to start, **Pause** to pause, **Resume** to resume, **Stop** to save.
- After **Stop**, the saved file appears and can be played back.
- Switch apps to test background behavior on a physical device.

## Improvements / Caveats
- Background recording reliability may require ejecting to the bare workflow and enabling platform-specific background modes.
- For robust interruption handling (calls, other apps), implement native session callbacks on iOS and Android.

