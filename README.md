# Nova AI — Desktop & Mobile App Package

This folder wraps **Nova AI** (with Copilot-style workspace features, Gemini reasoning modes, a **Dictate (`Alt+D`)** button, and real-time **Gemini Live WebSocket** audio streaming) across every platform:

## Direct Downloads & Installation

| Platform | File / Method | Notes |
| --- | --- | --- |
| **Web App (All Devices)** | [Open Live Web App](https://sadeedraakin9-png.github.io/nova-ai-app/) | Works immediately on desktop, iOS, iPadOS, and Android |
| **Windows (10/11)** | [`Nova-AI-Windows-Setup.exe`](https://github.com/sadeedraakin9-png/nova-ai-app/releases/download/v1.0.0/Nova-AI-Windows-Setup.exe) | Unsigned preview installer (*More info → Run anyway*) |
| **macOS (Apple Silicon M1–M4)** | [`Nova-AI-macOS-arm64.dmg`](https://github.com/sadeedraakin9-png/nova-ai-app/releases/download/v1.0.0/Nova-AI-macOS-arm64.dmg) | Unsigned preview (*Right-click → Open*) |
| **macOS (Intel)** | [`Nova-AI-macOS-Intel.dmg`](https://github.com/sadeedraakin9-png/nova-ai-app/releases/download/v1.0.0/Nova-AI-macOS-Intel.dmg) | Unsigned preview (*Right-click → Open*) |
| **Linux (x64)** | [`Nova-AI-Linux-x64.AppImage`](https://github.com/sadeedraakin9-png/nova-ai-app/releases/download/v1.0.0/Nova-AI-Linux-x64.AppImage) | `chmod +x` and run |
| **Android (Phones & Tablets)** | [`Nova-AI-Android.apk`](https://github.com/sadeedraakin9-png/nova-ai-app/releases/download/v1.0.0/Nova-AI-Android.apk) | Enable *Install unknown apps* if prompted (or Chrome → *Install app*) |
| **iOS & iPadOS (iPhone & iPad)** | Open [Live Web App](https://sadeedraakin9-png.github.io/nova-ai-app/) in **Safari** | Tap **Share → Add to Home Screen** (full-screen, all orientations & iPad Split View) |

*(Native Apple App Store submission guide for universal iPhone + iPad: [`APP_STORE_CHECKLIST.md`](./APP_STORE_CHECKLIST.md).)*

## Quick Start

```bash
cd nova-ai-app
npm install
npm run web:dev      # Serve the web app/PWA locally at http://localhost:8080
npm start            # Launch Nova AI desktop preview via Electron
```

## Publish the Web App (GitHub Pages)

The included `.github/workflows/deploy-web.yml` workflow publishes `./www` as a live HTTPS **Web App & installable PWA** (enabling 1-tap mobile install and direct Gemini Live WebSocket streaming):

1. Push this repo to GitHub.
2. In your repository settings, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main` (or trigger **Actions → Deploy Nova AI Web App**).

## Build Installers

### Windows (`.exe`)
```bash
npm run build:win
```
Outputs installer to `dist/`.

### macOS (`.dmg`)
Run on a Mac (or via the included GitHub Actions workflow):
```bash
npm run build:mac
```
Outputs `.dmg` to `dist/`.

### Linux (`.AppImage`)
```bash
npm run build:linux
```

### Mobile App (Android & iOS)
- **Instant PWA:** Host `www/` over HTTPS (GitHub Pages, Netlify, Vercel) and open it on iOS Safari (*Share → Add to Home Screen*) or Android Chrome (*Install app*).
- **Native Android `.apk` / iOS:**
  ```bash
  npm install @capacitor/android @capacitor/ios
  npm run cap:android    # Opens Android Studio to build signed APK/AAB
  npm run cap:ios        # Opens Xcode on macOS to build & run on iPhone
  ```

## Automated Cloud Builds (`.exe` + `.dmg` + `.apk`)

Push this folder to GitHub and push a version tag (e.g. `git tag v1.0.0 && git push --tags`) or run **Actions → Build Nova AI Apps**. GitHub runs Windows, macOS, and Android builders in parallel and uploads downloadable installers.

Once published to GitHub Releases, paste the real download URLs into `RELEASE_URLS` in `www/index.html` so the **Download** button inside Nova AI links straight to each binary.

> **Security tip:** For browser/mobile distribution, use **Ephemeral Tokens** in Voice Live Settings (`BidiGenerateContentConstrained`) issued by your own backend rather than shipping a permanent Gemini API key.
