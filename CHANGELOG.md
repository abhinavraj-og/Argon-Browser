# Changelog

## v19.3.8

- **Welcome screen:** the privacy paragraph, links, and auto-update checkbox are gone. The page now shows the Argon logo, "Welcome to Argon", and a gold serif "Made by Abhinav Raj Singh" credit.
- **New-tab page cards:** disabled by default on first launch while still respecting later changes in Settings.
- **About page:** the application version now displays **Argon 19.3.8**.
- Version bumped to **19.3.8** (`com.argon.browser`, versionCode 801003704).

## v4.6.0

- **Startup stability:** rebuilt from the verified working v1.1 base and removed the first-run layout mutation that could break the welcome screen.
- **Minimal welcome page:** the privacy paragraph, links, and auto-update checkbox are now hidden programmatically, leaving only the Ar dot-matrix logo, "Welcome to Argon", and Continue.
- **Night-sky wallpaper:** bundled wallpaper is installed once on first launch, including a one-time upgrade for existing installs (previously seeded wallpaper is refreshed).
- **Shortcuts off by default:** "My shortcuts" / most-visited tiles remain disabled on the new-tab page.
- **Search-engine icon:** the NTP search box shows the selected engine's icon instead of a magnifier.
- **Crash diagnostics:** a small local log is written to `Android/media/com.argon.browser/argon_logs/` if the app hits an uncaught Java exception.
- Version bumped to **4.6.0** (`com.argon.browser`, versionCode 801003702).

## v4.5.9

- Initial public release: Chromium 153 engine, Chrome Web Store extension support, full dark theme, Argon branding.
