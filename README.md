# uabc-android

Android student app for **[UABC.app](https://uabc.app)**. Not an official UABC product.

App Android estudiantil de **UABC.app**. No es un producto oficial de la UABC.

This is a Capacitor 9 shell. It opens the live campus web app at `https://uabc.app` in a native WebView, with the student-app splash, icon, and an offline page if the site cannot load. Sessions stay on uabc.app (same login as the website). It does not impersonate the university: the application id is `app.uabc.android`.

## Requirements

- Node.js 20+
- Android Studio (Ladybug or newer) with:
  - Android SDK 36 or 37 (`compileSdk` is 37)
  - JDK 17 or 21 (Studio’s bundled JDK is fine). If `java -version` prints 8, point `JAVA_HOME` at Temurin 21, for example `C:\Program Files\Eclipse Adoptium\jdk-21.0.12.8-hotspot`
- An emulator or a USB-debuggable phone

You cannot upload to Google Play until Diane has a Play Console developer account (one-time registration fee) and an app listing for `app.uabc.android`.

## Run

```powershell
npm install
npx cap sync android
npx cap open android
```

In Android Studio, wait for Gradle sync, pick an emulator or device, and press Run.

To assemble a debug APK from the command line after Studio has installed the SDK:

```powershell
cd android
.\gradlew.bat assembleDebug
```

The APK lands in `android/app/build/outputs/apk/debug/`.

## Branding

- App name: `UABC.app`
- Application id: `app.uabc.android`
- Accent / splash: `#00723f` (same green as the website)
- Offline copy states this is a student app, not an official UABC product

Replace `resources/icon.png` (1024×1024) and `resources/splash.png` if the mark changes, then copy into `android/app/src/main/res/` mipmap / drawable folders.

## What this does not do

- It does not rewrite UABC.app into React Native
- It does not talk to Cloudflare or change [uabc-web](https://github.com/UABCapp/uabc-web)
- Play signing, store listing, and upload wait on Diane’s Google Play developer account
