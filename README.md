# Cinema Vocal Studio — Native Android APK (Fifine USB-C Direct)

This Android project builds a **100% Native USB-C Vocal Recording & Cinema Mastering APK** using **GitHub Actions** (free, no Android Studio required).

## Key Features
- **Direct Native Kotlin `AudioRecord` Engine (`MainActivity.kt`):** Bypasses Android Chrome/WebRTC completely, prioritizing your **Fifine USB-C Condenser Mic** via `setPreferredDevice(TYPE_USB_DEVICE)` and `AudioSource.UNPROCESSED` (48kHz 16-bit PCM).
- **Zero-Settings Cinema Playback Master (`index.html`):** Neve 1073 EQ (`+3.5 dB` Chest Richness, `+1.8 dB` Presence, `-1.6 dB` Jeera Tamer), 1176 + LA-2A Dual Compression, Velvet Hall Reverb (`22% / 2.2s`), Tight Echo (`6% / 15%`).
- **One-Tap Save to `Downloads/CinemaVocalStudio` + Share WAV** via Android `MediaStore.Downloads`.

## How to Build the `.apk` on GitHub (3 Minutes)
1. Create a new GitHub repository named `Cinema-Vocal-APK`.
2. Upload all files from this ZIP (keeping the folder structure intact — easiest via GitHub Codespaces or PC).
3. Open the **Actions** tab in your repository → wait ~3 minutes for the green checkmark (✅).
4. Scroll to **Artifacts** → download **`Cinema-Vocal-Studio-APK`**, unzip, and install `app-debug.apk` on your Vivo V29 Pro!
