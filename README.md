<p align="center">
  <img src=".github/readme/cover.svg" width="100%" alt="TG Manager — unofficial Telegram client for Android, up to 100 accounts in one app">
</p>

<p align="center">
  <a href="https://github.com/mahadi8e/telegram-multi-account/releases/latest/download/TG-Manager.apk"><img src=".github/readme/download.svg" width="310" alt="Download the signed TG Manager APK"></a>
</p>

<p align="center">
  <strong>v13.2.1</strong> · Android 6+ · Signed APK
</p>

<p align="center">
  <a href="https://github.com/mahadi8e/telegram-multi-account/releases/latest/download/TG-Manager.apk" title="Download the APK"><img src=".github/readme/link-download.svg" alt="Download" width="28%" height="40"></a><a href="#install-or-update" title="Install guide"><img src=".github/readme/link-guide.svg" alt="Guide" width="20%" height="40"></a><a href="https://github.com/mahadi8e/telegram-multi-account/releases/latest" title="Release notes"><img src=".github/readme/link-release.svg" alt="Release" width="25%" height="40"></a><a href="https://github.com/mahadi8e/telegram-multi-account/releases/latest/download/TG-Manager.apk.sha256" title="Download the SHA-256 checksum"><img src=".github/readme/link-checksum.svg" alt="SHA-256" width="26%" height="40"></a>
</p>

TG Manager is an unofficial fork of [Telegram for Android](https://github.com/DrKLO/Telegram) built for people who juggle many accounts. Sign in with up to **100 accounts** in one app — only the account you are using stays live, the rest stay silent and sync quietly when you switch to them, so battery and RAM stay under control.

## Features

- **Up to 100 accounts** — far beyond the stock limit, with a scrollable account switcher.
- **One active account** — only the selected account connects and posts notifications; dormant accounts never wake the phone, and their backlog syncs silently on switch.
- **Local folders & pins** — organise chats into your own on-device folders and pin chats locally, per account.
- **Translation** — translate messages and captions with the offline ML Kit engine, or add your own Google Cloud / DeepL key. Per-chat auto-translate included; cloud translation is refused in secret chats.
- **Voice-to-text** — transcribe voice messages on-device with Whisper (Tiny / Base / Small models, downloaded once), no API key needed. Optional cloud engines with your own key.
- **Compression presets** — Original / Medium / Small photo quality presets before sending.
- **Deleted-messages vault** — opt-in, per chat, stored only on your device. Never active in secret chats or for self-destructing messages.
- **Download tuning** — per-account download speed log with gentle backoff on repeated failures.

Every fork feature has its own on/off switch in settings. Nothing is sent anywhere without your consent: translation and transcription run on-device by default, and cloud engines only work with API keys you provide.

## Install or update

**New here?** [Download the APK](https://github.com/mahadi8e/telegram-multi-account/releases/latest/download/TG-Manager.apk) and open it on Android. One file covers ARM64, ARMv7, x86 and x86_64. You can download it without a GitHub account.

**Already using TG Manager?** Download the new APK and open it — Android offers **Update** and keeps your accounts and data, because every release is signed with the same key.

> [!NOTE]
> TG Manager installs alongside the official Telegram app (different package name, `com.tg.messenger`), so you can keep both. To create a brand-new Telegram account, use the official app first, then add the account here — Telegram may restrict sign-ups from third-party clients.

## Unofficial app

TG Manager is **not** affiliated with Telegram. It is a fork of the official open-source [Telegram for Android](https://github.com/DrKLO/Telegram) client and follows the [Telegram API Terms](https://core.telegram.org/api/terms): it uses its own name and icon, does not unlock or fake any server-side Premium feature (the raised account limit is client-side only), and does not weaken rate limits, user-data protection or Telegram encryption.

If you build from source, you must [obtain your own api_id and api_hash](https://core.telegram.org/api/obtaining_api_id) and put them in `TMessagesProj/src/main/java/org/telegram/messenger/BuildVars.java` — the values committed here are placeholders. You also need your own release keystore and, for background push notifications, your own Firebase `google-services.json`. See the upstream [compilation guide](https://github.com/DrKLO/Telegram#compilation-guide) for the full steps (Android Studio, NDK 27.2.12479018, SDK 36).

## Source & licence

The full source code is published in this repository under the GNU General Public License v2.0 or later, same as upstream — see [LICENSE](LICENSE). Protocol and API documentation: https://core.telegram.org/api
