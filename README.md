# Argon Browser

Argon is a privacy-focused, fully-featured **Chromium fork for Android**, built on top of Cromite's Chromium 153 engine. It keeps the full desktop-class Chromium browser engine (not Android System WebView), adds first-party Chrome Web Store extension support, and ships with a complete dark theme and Argon branding throughout.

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

Prebuilt, signed APKs are available in the [Releases](../../releases) section.

- **Latest:** `v19.3.8` — `Argon-v19.3.8.apk`
- Package: `com.argon.browser`
- Minimum Android: Android 10+ (API 29)

### Install

1. Download `Argon-v19.3.8.apk` from Releases.
2. Enable **Install unknown apps** for your file manager.
3. Tap the APK and press **Install**.

If you have an older Argon/Cromite build with the same package name, uninstall it first.

## Source & build

Argon is distributed as a patched and rebranded Chromium APK. The build pipeline is based on decompiling the upstream Cromite release APK, applying branding/theme/feature patches, and repackaging with `apktool`, `zipalign`, and `apksigner`.

```
apktool d -p framework base.apk -o decoded
# apply branding, theme, and feature patches
apktool b -p framework decoded -o Argon-unsigned.apk
zipalign -p -f 4 Argon-unsigned.apk Argon-aligned.apk
apksigner sign --ks <keystore> ... --out Argon.apk Argon-aligned.apk
```

## Credits & licensing

Argon is a fork of **Cromite**, which is itself a fork of **Chromium**. This project is not affiliated with or endorsed by Google or the Cromite project. Chromium and Cromite are licensed under BSD-style licenses; see the upstream projects for full license texts and third-party notices. All original branding and product changes are by Abhinav Raj Singh.
