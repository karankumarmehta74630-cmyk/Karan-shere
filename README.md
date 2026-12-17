# KARAN SHARE — Complete Native Android App (Kotlin + Jetpack Compose + WebRTC)

> **Tagline:** Share Anything. Anywhere. Instantly.

Complete Material Design 3 native Android application combining **PairDrop-style P2P File Sharing** (`NsdManager` Wi-Fi discovery, 64KB chunked streaming LAN transfers, SHA-256 checksum verification, QR code pairing, Clipboard share) and **Live MediaProjection Screen Sharing** (WebRTC hardware video/audio streaming, adaptive bitrate & 480p/720p/1080p presets, viewer consent & kick controls).

---

## Included Screens (All 17 Wired & Interactive)

1. **Splash Screen** — Animated KARAN SHARE intro & theme-aware launch
2. **Onboarding Screen** — 3-step feature walkthrough
3. **Home Dashboard** — Radar status, Wi-Fi IP/Port, quick actions & navigation
4. **Send Files** — Multi-file Storage Access Framework picker, Coil previews, multi-device send & clipboard share
5. **Receive Files** — Incoming file consent cards, SHA-256 verification, clipboard inbox
6. **Nearby Devices** — Automatic Wi-Fi mDNS discovery + hybrid web radar + manual IP/Port pair
7. **QR Scanner** — CameraX + MLKit offline QR scanner + torch + manual link/code entry
8. **QR Generator** — Offline ZXing QR generator for device pairing & live screen broadcasts
9. **Live Screen Sharing** — Fresh session MediaProjection consent, privacy modal, 480p/720p/1080p, 30/60 FPS, Mic audio, viewer approve/kick
10. **Screen Receiver** — WebRTC `SurfaceViewRenderer` live stream viewer with fullscreen, mute & RTT/FPS HUD
11. **Transfer History** — Filtered Sent/Received logs with SHA-256 & `Downloads/KaranShare` paths
12. **Connected Devices** — Paired, Trusted (`Star`) and Blocked device revocation controls
13. **Profile** — Custom device name, avatar icon & transfer counters
14. **App Settings** — Dark/Light/System theme, **English / हिन्दी** runtime language switch, file size & bandwidth limits, Radar URL
15. **Privacy & Security** — Per-transfer confirmation, trusted auto-accept & viewer approval guards
16. **Help & Support** — Wi-Fi isolation, download path, screen-share & adaptive quality guide
17. **About Karan Share** — Engine diagnostics & compatibility overview

---

## Build Your APK Automatically on GitHub (No PC Required!)

1. Extract `Karan-Share-Complete-Android-Project.zip`.
2. Create a new GitHub repository and upload **all extracted files and folders** (make sure the hidden `.github/workflows/build-apk.yml` folder is included!).
3. Open the **Actions** tab on GitHub.
4. Select **"Build KARAN SHARE Android APK"** and click **Run workflow** (or it runs automatically on push to `main`/`master`).
5. Once green, open the completed workflow run and scroll to **Artifacts** -> download **`KaranShare-Complete-Debug-APK`**.
6. Extract the downloaded artifact zip on your Android phone and tap `app-debug.apk` to install!

---

## Local Build in Android Studio

1. Open the extracted folder in **Android Studio Ladybug / Meerkat** with **JDK 17** and **Android SDK 35**.
2. Wait for Gradle Sync (`gradle 8.9`, AGP `8.7.2`, Kotlin `2.0.21`).
3. Click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** or run `gradle assembleDebug`.

---

## Tested vs Device-Verification Scope

- Project Kotlin files, Material 3 UI composables, AndroidManifest permissions, XML resources, and GitHub Actions YAML have been authored for `compileSdk 35` / `minSdk 26` (Android 8.0+).
- Because this web generation container does not include Android SDK or JDK, run the included **GitHub Actions** workflow (or Android Studio) to compile the APK binary and verify MediaProjection/CameraX behavior on physical Android hardware.
