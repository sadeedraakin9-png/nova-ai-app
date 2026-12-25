# Apple App Store Submission Guide — Nova AI

I cannot publish directly to the Apple App Store from this Linux environment because Apple requires an **Apple Developer Program** account ($99 USD/year), **macOS + Xcode** code signing, and **App Store Connect** review approval.

Everything in this folder is prepared so you can generate, sign, and submit the iOS app cleanly.

## 1. Prerequisites
- Apple Developer Program membership (`developer.apple.com/programs`)
- A Mac with the latest **Xcode** installed (or a macOS runner such as GitHub Actions / Codemagic)
- A unique Bundle ID (currently set in `capacitor.config.json`: `com.novaai.assistant` — change this if already taken)
- A hosted **Privacy Policy URL** (required by Apple for all apps, especially apps using the microphone or third-party AI APIs)

## 2. Generate & Open the iOS Xcode Project
```bash
cd nova-ai-app
npm install
npm install @capacitor/ios
npx cap add ios
npx cap sync ios
```

Before archiving:
1. Open `ios/App/App.xcworkspace` in Xcode.
2. Merge the keys from `ios-config/Info.plist.additions.xml` into `ios/App/App/Info.plist` (adds required `NSMicrophoneUsageDescription`, `NSSpeechRecognitionUsageDescription`, and `ITSAppUsesNonExemptEncryption`).
3. Set your app icon to `assets/AppStoreIcon-1024.png` (exact `1024×1024` RGB PNG, no alpha channel).
4. Under **Signing & Capabilities**, select your Apple Developer **Team** and enable **Automatically manage signing**.
5. Under **Build Settings → Supported Destinations / Targeted Device Family**, keep **`iPhone, iPad` (`TARGETED_DEVICE_FAMILY = "1,2"`)** enabled so the app runs natively on both **iOS** and **iPadOS**.

## 3. Archive & Upload to TestFlight / App Store Connect
1. In Xcode, choose **Any iOS Device (arm64)** as the run destination.
2. Click **Product → Archive**.
3. When Organizer opens, click **Distribute App → App Store Connect → Upload**.
4. Finish metadata in **App Store Connect** (`appstoreconnect.apple.com`), attach iPhone (6.9" / 6.5") **and iPad (13")** screenshots, test in **TestFlight**, and click **Submit for Review**.

## 4. App Store Review Checklist (Important!)
- **Guideline 4.2 (Minimum Functionality):** Apple can reject simple web wrappers. Make sure Nova AI feels truly native in iOS (safe-area insets, smooth keyboard resize, native Voice Live experience, haptics/offline support).
- **Guideline 5.1.1 (Privacy & AI Data Sharing):** Clearly disclose in your App Privacy labels if users connect Gemini API / Live WebSocket (audio/text sent to Google only when enabled by the user). **Do not ship a permanent Gemini API key inside the app binary** — use a backend proxy or **ephemeral tokens** (`BidiGenerateContentConstrained`).
- **App Privacy Labels:** Declare *Audio Data* (only when Voice Live is used) and *User Content* (messages sent to Gemini API).
- **Suggested Metadata:**
  - **Name:** Nova AI — Chat & Voice Live
  - **Subtitle:** Smart assistant & live voice
  - **Primary Category:** Productivity
  - **Keywords:** ai assistant,voice chat,chatbot,gemini live,coding helper,productivity,speech
  - **Age Rating:** 4+ (or 12+ depending on unrestricted AI chat output disclosure in App Store Connect)
