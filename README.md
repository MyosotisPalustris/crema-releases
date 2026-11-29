# Crema

**Local-first specialty coffee dialing-in app for Android** (Android 7.0+ / API 24+).

This repository hosts official signed APK releases for **Crema** and powers the app's built-in updater. Source code is maintained in a private repository.

---

## Download

- **Latest Stable (`Production` — recommended):** [Download latest release](https://github.com/MyosotisPalustris/crema-releases/releases/latest)
  Open **Assets** on the release page and tap `crema-<version>-prod.apk`.
- **All Releases (`Production` + `Development` pre-releases):** [Browse all releases](https://github.com/MyosotisPalustris/crema-releases/releases)

---

## Features

- **Brew Logging & Bean Inventory:** Track beans, grinders (with built-in grinder presets), and recipes across **V60**, **Espresso**, **AeroPress**, and **Cold Brew**.
- **Style-Conditioned Optimizer:** Tag brews with cup goals (`Balanced`, `Tea-like`, `High Body`, `Bright & Juicy`, `Sweet & Round`), recipe styles, or custom tags to guide a **6-channel hierarchical Bayesian optimizer** toward the cup profile you actually want.
- **On-Device Coffee Bed Analysis:** Passive computer-vision bed inspection right from your phone camera.
- **Bag OCR & Flavor Taxonomy:** Scan coffee bags and map tasting notes against a 120+ flavor taxonomy.
- **Optional BYOK AI Assistant:** Bring your own OpenAI-compatible API key for recipe help and tasting analysis.
- **Local-First Storage & Backups:** Offline SQLite database on device with one-tap JSON export/import and optional Google Drive sync.
- **6 UI Languages:** English (`EN`), Turkish (`TR`), German (`DE`), French (`FR`), Italian (`IT`), and Spanish (`ES`).

---

## Release Channels & In-App Updates

Crema checks this repository automatically every **12 hours** (or on demand in **Settings → App updates → Check for updates**) and verifies the downloaded APK's **SHA-256 checksum** before opening Android's package installer.

| Channel | GitHub Release Type | Update Behavior | Best For |
| --- | --- | --- | --- |
| **Production (`prod`)** | **Latest** (stable release) | Follows tested stable releases only | Everyday brewing |
| **Development (`dev`)** | **Pre-release** (`-dev.<N>`) | Follows iterative test builds ahead of stable | Testing new features early |

Both channels share the same app ID and signing key, so you can switch **`Production ↔ Development`** in **Settings → App updates** without losing your brews, beans, grinders, or settings.

---

## Installation Notes

1. Download an `.apk` from [Latest Release](https://github.com/MyosotisPalustris/crema-releases/releases/latest) and open it on Android.
2. When prompted, grant **Install unknown apps** permission for your browser/file manager (and for Crema itself on your first in-app update).
3. Every release post includes the APK's **SHA-256** digest if you want to verify the download manually; the in-app updater checks this automatically before installing.
