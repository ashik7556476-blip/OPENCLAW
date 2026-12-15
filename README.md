<p align="center">
  <img src="docs/media/openclaw-icon.png" alt="OPENCLAW app icon" width="128" height="128">
</p>

<h1 align="center">么 𝙊𝙋𝙀𝙉𝘾𝙇𝘼𝙒 么</h1>

<p align="center"><b>Android AI phone-use assistant · Community-branded source build</b></p>

<p align="center">
  <a href="https://t.me/ASHIKVAILEADER">Telegram Support Group · 24/7</a>
</p>

OPENCLAW is a community-branded version of the open-source **OpenPhoneUse** Android project. It keeps the upstream app's Android implementation and features while adding OPENCLAW identity, a custom launcher icon, and the Telegram community support entry in Settings → About.

## Requirements

- Android 11 (API 30) or newer.
- Internet access for the AI provider you choose.
- The app may request Accessibility, microphone, notifications, battery, files, or location access when the related feature is used. Review each permission before enabling it.

## Build

1. Open this project in a recent Android Studio version with JDK 17 support.
2. Allow Gradle to download the dependencies declared in the version catalog.
3. Build the debug APK with `./gradlew :app:assembleDebug`.
4. Find the APK at `app/build/outputs/apk/debug/app-debug.apk`.

The release signing key is intentionally not included in this source archive. Configure your own signing credentials outside the repository before creating a signed release.

## Branding and support

- App name: **么 𝙊𝙋𝙀𝙉𝘾𝙇𝘼𝙒 么**
- Telegram: https://t.me/ASHIKVAILEADER
- Branding/license notes: [OPENCLAW_BRANDING.md](OPENCLAW_BRANDING.md)

## Original project and attribution

- Upstream source: https://github.com/joungminsung/OpenPhoneUse
- Original project author: joungminsung
- Original license: [MIT](LICENSE)

OPENCLAW is an independent community-branded modification. It is not the upstream author's official release and is not endorsed by the upstream author. The original MIT copyright and permission notice are retained. Third-party libraries keep their own licenses; see **Settings → About → Open-source licenses** in the app.
