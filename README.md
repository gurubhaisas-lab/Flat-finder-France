# Flat Finder France

Flat Finder France is a free, five-language guide for students, workers and newcomers looking for a safe home anywhere in France. It includes a city-based rental search, a five-step guide, official-service links, a rental-file readiness checklist, document and scam checklists, saved listings, a French landlord message generator, and a guide to Visale and guarantors.

The app is informational only, not legal advice. It does not replace DossierFacile, Visale, Service-Public.fr or CAF. There are no accounts, ads, analytics, paid services or API keys. Your language choice, city, checklists and saved listings are stored only in local storage on your device. Do not enter sensitive personal documents into the app. A scam checklist cannot verify that a listing is legitimate. Never pay an agent for a free form or appointment.

## Get the app

- **Android APK:** after the `Build Android debug APK` GitHub Actions workflow completes, open its run and download the `flat-finder-france-debug-apk` artifact. It is a debug build for testing, not a Play Store release.
- **iPhone:** open the published web app in Safari, tap **Share**, then **Add to Home Screen**. This installs the web app experience; this repository does not produce an iOS App Store build.
- **Web:** the `Deploy web app to GitHub Pages` workflow publishes the contents of `www/` to the repository's Pages site (enable GitHub Pages with GitHub Actions as the source in repository settings).

Apple requires a paid Apple Developer Program account to distribute an iOS app through the App Store. This project has no store listing, and the iOS Capacitor project is provided as a starting point only.

## Build locally

Requirements: Node.js 20, Java 17 and Android SDK command-line/build tools.

```sh
npm ci
npx cap sync android
cd android
./gradlew assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`. To open the iOS project, run `npx cap sync ios` and open `ios/App/App.xcworkspace` in Xcode on macOS.