# Ajzz Relights — iOS, iPadOS & Android

> **Light it up. Face stays yours.**

Ajzz Relights is available both as a Progressive Web App (PWA) for **iPhone (iOS)**, **iPad (iPadOS)**, and any browser, and as a native **Android APK** (with built-in on-device ML Kit face detection and gallery saving).

---

## Install on iPhone or iPad (from anywhere)

1. Open **[https://ajzz1234.github.io/ajzz-relights/](https://ajzz1234.github.io/ajzz-relights/)** in **Safari** on your iPhone or iPad.
2. Tap the **Share** button (the square with an upward arrow).
3. Scroll down and tap **Add to Home Screen** → **Add**.
4. Launch **Relights** from your Home Screen. It runs full-screen like a native app and caches offline via its service worker (`sw.js`).

> **Note for iPadOS:** On wider screens (`>= 760px`), the layout automatically adapts to a two-column split view with the photo preview on the left and controls on the right.

---

## Download for Android (APK)

1. Download the latest APK directly: **[AjzzRelights-v1.9.apk](https://github.com/ajzz1234/ajzz-relights/releases/latest/download/AjzzRelights-v1.9.apk)** (or view all downloads on the **[Releases page](https://github.com/ajzz1234/ajzz-relights/releases)**).
2. Open the downloaded `.apk` file on your Android phone and allow installing from your browser/files app if prompted.
3. **Compatibility:** Requires **Android 11+ (`arm64-v8a`)** (covers modern 64-bit Android phones). On older or 32-bit Android devices, you can open **[https://ajzz1234.github.io/ajzz-relights/](https://ajzz1234.github.io/ajzz-relights/)** in Chrome and tap **Add to Home screen**.

---

## Features

- **Presets & Instagram Looks:** Choose from curated lighting presets, Instagram / Meta AI lighting trends, or write custom lighting prompts.
- **Adjustments:** Fine-tune Effect Intensity plus Basic & Advanced lighting and tone controls, with live prompt inspection.
- **Two Processing Modes (Settings ⚙️):**
  - **Hand-off Mode (no API key needed):** Tap **ChatGPT ↗** or **Gemini ↗** — the identity-locked prompt is copied to your clipboard and the iOS/iPadOS share sheet opens with your photo. Send it in ChatGPT or Gemini, save the generated image to Photos, then return and tap **⤓ Import**.
  - **Direct API Mode:** Connect your own OpenAI or Google Gemini API key (stored locally on your device only).
- **Identity Protection:**
  - **◎ Face Lock:** Automatically or manually aligns and restores your original face onto the relit result.
  - **✦ Restore:** Paint over any region with an adjustable brush to restore original pixels color-matched to the new lighting.
- **Export:** Save in PNG or JPEG at Original, 2048px, 1024px, or 2× resolution directly to Photos via the iOS share sheet.
- **Appearance:** Auto, Light, and Dark glassmorphic themes.

---

## Files

- `index.html` — Complete single-file application (UI, canvas processing, Face Lock, settings, prompt builder)
- `manifest.webmanifest` — Web App Manifest for iOS/iPadOS Home Screen installation
- `sw.js` — Service worker for offline caching
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — App icons
- `README.txt` — Original quick-start notes
