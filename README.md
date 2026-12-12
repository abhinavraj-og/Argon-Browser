<p align="center">
  <img src="docs/assets/icon_512.png" width="104" alt="Argon Browser icon">
</p>

<h1 align="center">Argon Browser</h1>

<p align="center">
  <b>A privacy-focused, fully-featured Chromium fork for Android.</b><br>
  Chrome Web Store extensions · complete dark theme · no built-in adblocker or telemetry
</p>

<p align="center">
  <a href="https://github.com/abhinavraj-og/Argon-Browser/releases/latest"><img src="https://img.shields.io/github/v/release/abhinavraj-og/Argon-Browser?label=latest&color=7c5cff" alt="Latest release"></a>
  <a href="https://github.com/abhinavraj-og/Argon-Browser/releases"><img src="https://img.shields.io/github/downloads/abhinavraj-og/Argon-Browser/total?color=7c5cff" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Android-10%2B-3ddc84?logo=android&logoColor=white" alt="Android 10+">
  <a href="https://github.com/abhinavraj-og/Argon-Browser/stargazers"><img src="https://img.shields.io/github/stars/abhinavraj-og/Argon-Browser?style=social" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://abhinavraj-og.github.io/Argon-Browser/"><b>Website</b></a> ·
  <a href="https://github.com/abhinavraj-og/Argon-Browser/releases/latest"><b>Download APK</b></a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/abhinavraj-og/Argon-Browser/issues">Issues</a>
</p>

---

Argon Browser is a privacy-focused, fully-featured **Chromium fork for Android**, built on top of Cromite's Chromium 153 engine. It keeps the full desktop-class Chromium browser engine (not Android System WebView), adds first-party Chrome Web Store extension support, and ships with a complete dark theme and Argon branding throughout.

> **Made by Abhinav Raj Singh**

## What makes Argon different

Argon takes the full Cromite/Chromium stack and reshapes it into a clean, dark, extension-friendly browser with its own identity. Every user-visible Cromite mention is replaced with Argon — including UI strings, first-run screens, dialogs, and translated locale packs.

### Feature highlights

- **Full Chromium engine** — based on Chromium `153.0.8010.37` (via Cromite). Real Chromium, not a WebView wrapper.
- **Chrome Web Store extensions** — full extension engine and Web Store installs enabled (`enable-extensions-android`), manageable from `chrome://extensions`.
- **Complete dark theme** — dark UI enabled by default across browser chrome, menus, settings, and dialogs.
- **Dot-matrix "Ar" identity** — custom dot-matrix Argon logo, launcher icon, first-run welcome icon, and product artwork.
- **Custom home-screen wallpaper** — ships with a bundled default NTP wallpaper (night sky) with automatic first-run seeding.
- **Clean new-tab page** — "My shortcuts" / most-visited tiles and new-tab page cards are **off by default**.
- **Minimal welcome screen** — the first-run page shows only the Argon logo, **"Welcome to Argon"**, and a **"Made by Abhinav Raj Singh"** credit; the privacy paragraph, links, and update checkbox are removed.
- **Search-engine-aware search bar** — the NTP search box shows the icon of the search engine you chose during setup (Google, Yahoo, Brave, etc.) instead of a generic magnifying glass.
- **No built-in adblocker** — Cromite's bundled adblocking engine and entries are removed; `--disable-features=AdblockPlus` is applied at startup.
- **Argon branding everywhere** — every visible "Cromite" string is replaced with "Argon", including all `assets/locales/*.pak` translated string packs. About page credits `Made by Abhinav Raj Singh`.
- **Safe update checks** — updater endpoints repointed so the browser never pulls Cromite builds.
- **Custom user agent** — reports `Linux; Android 10; Argon`.

## Downloads

Prebuilt, signed APKs are available from the official [download page](https://abhinavraj-og.github.io/Argon-Browser/) and the [Releases](../../releases) section.

- **Latest:** `v19.3.8` — `Argon-v19.3.8.apk`
- Package: `com.argon.browser`
- Minimum Android: Android 10+ (API 29)
- Architecture: arm64-v8a

### Install

1. Download `Argon-v19.3.8.apk` from Releases.
2. Enable **Install unknown apps** for your file manager.
3. Tap the APK and press **Install**.

If you have an older Argon/Cromite build with the same package name, uninstall it first.

### Obtainium

[Obtainium](https://github.com/ImranR98/Obtainium) can install new Argon builds straight from the official GitHub releases:

```
obtainium://add/https://github.com/abhinavraj-og/Argon-Browser
```

### F-Droid repository

A signed, self-hosted F-Droid repository is available. Add this URL under **F-Droid → Settings → Repositories → Add repository**:

```
https://github.com/abhinavraj-og/Argon-Browser/releases/download/fdroid
```

Repository signing certificate SHA-256:

```
64:07:3E:71:FC:74:79:31:4A:8F:98:AD:99:91:EC:E7:CF:A6:D8:08:9D:DC:6A:16:A8:C3:FA:CF:5E:F8:3C:C2
```

This is an independent repository hosted on GitHub Releases, not an official F-Droid.org build. The official F-Droid catalogue requires a reproducible source build; Argon is currently distributed as a signed, repackaged Chromium build.

## Source & build

Argon is distributed as a patched and rebranded Chromium APK. The build pipeline is based on decompiling the upstream Cromite release APK, applying branding/theme/feature patches, and repackaging with `apktool`, `zipalign`, and `apksigner`.

```
apktool d -p framework base.apk -o decoded
# apply branding, theme, and feature patches
apktool b -p framework decoded -o Argon-unsigned.apk
zipalign -p -f 4 Argon-unsigned.apk Argon-aligned.apk
apksigner sign --ks <keystore> ... --out Argon.apk Argon-aligned.apk
```

## Support the project

If Argon Browser is useful to you, a ⭐ on GitHub helps other people find it.

## Credits & licensing

Argon is a fork of **Cromite**, which is itself a fork of **Chromium**. This project is not affiliated with or endorsed by Google or the Cromite project. Chromium and Cromite are licensed under BSD-style licenses; see the upstream projects for full license texts and third-party notices. All original branding and product changes are by Abhinav Raj Singh.
