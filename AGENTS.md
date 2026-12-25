# Agent Instructions — uabc-android

Android student shell for [UABC.app](https://uabc.app). Not an official UABC product. The live web app at `https://uabc.app` is the source of truth; do not rewrite it into React Native, and do not change Cloudflare or uabc-web from this repo.

## Git identity

- GitHub username: **diaaney**
- Author commits as Diane. Never use an agent or service account.
- Never add `Co-authored-by`.
- Conventional Commits: `type(scope): short description` in English, lowercase, no emojis.
- Never force-push to `main`. Never `--no-verify`.
- Push only when Diane asks (or the task explicitly says to push to GitHub).

## Stack

Capacitor 9 WebView wrapping `https://uabc.app`. Application id: `app.uabc.android`.

JDK 17+ is required. System Java 8 is not enough. Open the `android/` folder in Android Studio to install the SDK and run on an emulator.
