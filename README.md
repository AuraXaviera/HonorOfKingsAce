<div align="center">

<picture>
  <img src="assets/banner.png" alt="Zenith Localization — Honor of Kings Ace" width="100%" />
</picture>

<br />
<br />

[![Latest Release](https://img.shields.io/github/v/release/AuraXaviera/HonorOfKingsAce?style=for-the-badge&logo=github&label=Release&color=38BDF8&labelColor=0F172A)](https://github.com/AuraXaviera/HonorOfKingsAce/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%20%26%20Windows%20PC-818CF8?style=for-the-badge&labelColor=0F172A)](https://github.com/AuraXaviera/HonorOfKingsAce)
[![Languages](https://img.shields.io/badge/Languages-ID%20%7C%20EN-F5B841?style=for-the-badge&labelColor=0F172A)](#supported-platforms)
[![Integrity](https://img.shields.io/badge/Integrity-SHA--256%20%E2%80%A2%20.zbe-34D399?style=for-the-badge&labelColor=0F172A)](#verification--integrity)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-F43F5E?style=for-the-badge&labelColor=0F172A)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=0F172A)](https://discord.com/invite/zmEwHybzv6)

<p align="center">
  <strong>Official Localization Distribution for Honor of Kings Ace (王者万象棋)</strong><br />
  Dual-language translation packages (<strong>Bahasa Indonesia</strong> &amp; <strong>Global English</strong>) for <strong>Zenith Launcher (Android)</strong> and <strong>Zenith Patcher (Windows PC)</strong>.
</p>

[Supported Platforms](#supported-platforms) &nbsp;•&nbsp;
[How to Install](#how-to-install) &nbsp;•&nbsp;
[Verification & Integrity](#verification--integrity) &nbsp;•&nbsp;
[Repository Layout](#repository-layout) &nbsp;•&nbsp;
[Community](#community)

</div>

---

## Overview

This repository serves as the **official manifest and translation package distribution endpoint** for the **Zenith Localization Suite** supporting **Honor of Kings Ace (Season 2: Divine & Demon)**.

Both **Zenith Launcher (Android)** and **Zenith Patcher (Windows PC)** automatically pull versioned manifests from this repository, validate compatibility against your installed game build, verify cryptographic **SHA-256** checksums, and apply dual-language localization cleanly with full restore support.

### Key Highlights
- **Dual-Language Coverage (~99.6% ID / ~99.5% EN)** — Heroes, Skills, Talents, Equipment, Artifacts, Synergies, Ranks, Lobby UI, and 26 localized lobby/room action textures (`MULAI GAME` / `START GAME`, Ready, Confirm, etc.).
- **Clean Terminology & Token Formatting** — Consistent Honor of Kings terminology, English card/skill titles with Indonesian descriptions on ID builds, and resolved in-card resource tokens (`{Energy}`, `{LordExp}`, `{LordHp}`).
- **Data Version Gate (Anti-Rollback)** — Automatically checks your game's live data build before patching so Tencent server hotfixes never trigger unwanted re-downloads or crashes.
- **Bit-Exact & Reversible** — Every package is encrypted (`.zbe`), SHA-256 verified before extraction, and backed by one-click restore to vanilla game state.

---

## Supported Platforms

| Feature | 📱 Zenith Launcher (Android) | 🖥️ Zenith Patcher (Windows PC) |
| :--- | :--- | :--- |
| **Target Client** | Honor of Kings Ace (`com.tencent.tmgp.osgame`) | Honor of Kings Ace PC (WeGame / WXQ) |
| **Requirements** | Android 9+ (Zero-Root via Nanzareth / Shizuku) | Windows 10 / 11 64-bit |
| **Languages** | Bahasa Indonesia (`ID`) & Global English (`EN`) | Bahasa Indonesia (`ID`) & Global English (`EN`) |
| **Data Channel** | `packagesV6` (Encrypted `.zbe`, Manifest `6.0`) | `pc_catalog` (Encrypted `.zbe`, Online + Bundled) |
| **Game Build Support** | Season 2 — APK `2.0.1` / Data `2.0.1.3` (`20261210163213`) | Season 2 — Latest WeGame/WXQ Build (`621,000+` strings) |
| **Extra Capabilities** | Atomic injection, auto-cleanup, DataVersionGate | Built-in PC Patcher + Android USB Bridge mode |

---

## How to Install

> [!NOTE]
> Installer binaries (`.apk` / `.exe`) are distributed through our official **Discord server** (`#📥┃hokace-download`) to keep this repository lightweight and focused on manifests & verified translation releases.

### 📱 Android — Zenith Launcher (`v3.1.2+`)
1. Download and install the latest **Zenith Launcher** from our [Discord Community](https://discord.com/invite/zmEwHybzv6).
2. Open **Honor of Kings Ace** and let the in-game resource download finish until you reach the lobby/login screen.
3. Open **Zenith Launcher** → connect **Nanzareth** → switch to the **PATCH** tab.
4. Tap **Cek Update** to fetch the latest encrypted language pack, pick **Bahasa Indonesia** or **English (Global)**, then tap **Suntik Data**.

### 🖥️ Windows PC — Zenith Patcher (`v3.1+`)
1. Download **Zenith Patcher** from our [Discord Community](https://discord.com/invite/zmEwHybzv6).
2. Launch `ZENITH PATCHER.exe` — your `WXQ` game directory is detected automatically.
3. Click the **Data Update** badge to pull the latest translation catalog, select **Indonesia** or **English**, and click **Patch Game**.
4. To revert to original Chinese files at any time, click **Restore**.

---

## Verification & Integrity

Every translation update published under [GitHub Releases](https://github.com/AuraXaviera/HonorOfKingsAce/releases) goes through strict automated verification before going live:

1. **Checksum Table Guard** — Protected binary tables with row-level integrity checks are preserved byte-for-byte to prevent intro-video freezes or startup crashes.
2. **Data Version Gate** — Each manifest pins the exact Tencent server build ID and package hash baseline (`dataBaseline` & `compat`) so mismatched game builds are blocked safely instead of corrupting local data.
3. **Cryptographic Verification** — Clients validate the full **SHA-256** digest of every downloaded `.zbe` archive before unpacking and applying changes.
4. **Real-Device & Client Verification** — Every release is tested end-to-end on physical Android hardware and a live Windows PC WeGame client with zero runtime errors.

---

## Repository Layout

| Path | Description |
| :--- | :--- |
| `online_shards/shards_manifest.json` | Primary Android release manifest (`v6.0`, `packagesV6` `.zbe` for Launcher `3.1+`; `packagesV5` legacy frozen at `v3.0`) |
| `online_shards/shards_changelog.json` | Machine-readable changelog displayed inside Zenith Launcher |
| `online_shards/pc_catalog_manifest.json` | Online translation catalog manifest for Zenith Patcher PC (`v3.1+`) |
| `assets/` | Official repository branding assets (banner, emblem, social preview) |
| [GitHub Releases](https://github.com/AuraXaviera/HonorOfKingsAce/releases) | Hosted `.zbe` translation packages for Android (`v3.1`) and Windows PC (`pc-data-*`) |

---

## Community

Need help, want to report an untranslated string, or download the latest Launcher / Patcher release?

- **Discord Server:** [discord.com/invite/zmEwHybzv6](https://discord.com/invite/zmEwHybzv6)
- **Latest Releases:** [GitHub Releases](https://github.com/AuraXaviera/HonorOfKingsAce/releases)
- **License:** [All Rights Reserved](LICENSE) — free for personal use via official Zenith Launcher / Patcher; redistribution or extraction into third-party tools is prohibited.

> [!WARNING]
> **Disclaimer** — Zenith is an independent, community-made third-party localization project and is not affiliated with or endorsed by Tencent Games or TiMi Studio Group. Modifying client localization data carries inherent risk; use at your own discretion.

---

<div align="center">
  <img src="assets/logo.png" alt="Zenith Emblem" width="64" />
  <br />
  <sub><strong>ZENITH • Honor of Kings Ace Localization Suite</strong></sub>
</div>
