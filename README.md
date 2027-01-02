# Rast iOS starter project

This project wraps the supplied Rast HTML game as a local Capacitor app. The game page is stored at `www/index.html`, so the app does not need to load the game website at runtime.

## Build prerequisites

An iOS build must run on macOS with Xcode. Since you only have an iPhone, use a cloud macOS build service (for example Codemagic or a macOS GitHub Actions runner).

## Commands on a macOS build machine

```bash
npm install
npx cap add ios
npx cap sync ios
```

Then open the generated `ios` project in Xcode, set the signing team and bundle identifier (`com.rast.game`), and archive for a real device. Export an IPA using a development/ad hoc provisioning profile appropriate for the target iPhone.

## Offline note

The supplied HTML contains the game code and embedded media. The Google Fonts stylesheet reference was removed so the app can use its local system-font fallbacks without fetching that stylesheet. Test the finished app in airplane mode; if the game makes any additional runtime network requests, those will need to be removed or bundled too.

This starter project does not contain an IPA yet. IPA creation and device installation require Apple code signing.
