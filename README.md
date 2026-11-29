# AgentLedger iOS build

Capacitor 8 wrapper for https://agentledger-app.vercel.app (bundle id `io.voxarc.agentledger`, team AUG8R47M63).

- `ios/App` – Xcode project (Swift Package Manager, iPhone only, version 1.0.0 build 1, ITSAppUsesNonExemptEncryption=false, push entitlement).
- `mobile/www` – bundled offline screen (server.errorPath) that lists plans saved on the device.
- `.github/workflows/ios-appstore.yml` – macOS runner: cap sync, archive, export (manual signing with the "AgentLedger App Store" profile) and upload to App Store Connect with the ASC API key.
- Secrets: `DIST_P12`, `DIST_P12_PASSWORD`, `PROFILE_B64`, `ASC_KEY_P8` (base64). No keys are committed.
- Repo variable `BUILD_NUMBER` bumps CFBundleVersion for later uploads.
