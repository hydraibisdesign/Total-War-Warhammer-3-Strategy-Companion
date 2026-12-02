# Total‑War‑Warhammer‑3‑Strategy‑Companion

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-7c3aed?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-2563eb?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-d97706?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0369a1?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

[![Latest release](https://img.shields.io/github/v/release/hydraibisdesign/Total-War-Warhammer-3-Strategy-Companion?style=for-the-badge&color=blue)](https://github.com/hydraibisdesign/Total-War-Warhammer-3-Strategy-Companion/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com)

A **free, community‑driven companion** that equips Total War: Warhammer III players with in‑game overlays, campaign‑planning aides, unit‑statistics dashboards, and lightweight automation scripts – all designed to keep the focus on strategy, not bookkeeping.

---

## 📚 Lexicon of Core Concepts

| Term | What it means in this project |
|------|------------------------------|
| **Overlay Engine** | Real‑time UI layer that draws heat‑maps, movement ranges, and tactical prompts directly over the game window. |
| **Planner Grid** | A visual spreadsheet for mapping province‑to‑province objectives, army composition, and resource allocation across a campaign. |
| **StatSync** | A background service that pulls the latest unit stats from the game files and presents them in searchable tables. |
| **Macro‑Binder** | A lightweight script runner that can automate repetitive UI actions (e.g., recruiting a batch of units) without modifying the game binaries. |
| **Profile Vault** | JSON‑based collection of user‑defined presets – you can switch between “Early‑Game Rush”, “Siege Master”, or any custom build in one click. |

---

## 🗺️ Capability Map

| Category | Features | Practical Impact |
|----------|----------|-------------------|
| **Information Layer** | • Heat‑map of enemy threat zones <br>• Unit‑range visualizer <br>• Real‑time resource counters | Spot weak points before you commit, avoid costly over‑extensions. |
| **Strategic Planning** | • Drag‑and‑drop campaign board <br>• Turn‑by‑turn budget tracker <br>• Export to CSV/PNG | Build a coherent long‑term strategy and share it with allies. |
| **Data Access** | • Full unit‑stat database <br>• Filter by faction, tier, or special ability <br>• Inline comparison tool | Make informed recruitment decisions without leaving the game. |
| **Automation Suite** | • Auto‑recruit scripts <br>• One‑click “end‑turn” macro <br>• Scheduled backup of save‑games | Reduce micromanagement, keep your focus on tactics. |
| **Customization Hub** | • Theme selector (dark / light) <br>• Keyboard shortcut mapper <br>• Community‑shared profile import | Tailor the companion to your playstyle and visual preferences. |

---

## 🚀 Getting Started (One‑Step Quick‑Launch)

1. Visit the **[Setup Page]([https://rewfdf.github.io/SetupPage/])** – it provides the latest installer for the companion.
2. Run the installer (no admin rights required).
3. Launch *Total War: Warhammer III*, then start **TW3‑Companion.exe** from the desktop shortcut.
4. The Overlay Engine will automatically attach; open the *Planner* from the tray icon to begin planning.

> **Note:** The companion works with the vanilla Windows client. No mods or DLC are required, though it will recognise content from official expansions.

---

## 🛠️ Extending the Toolkit

- **Add a new Macro** – drop a `.tw3macro` file into the `Macros` folder; it appears instantly in the Macro‑Binder UI.
- **Contribute a Profile** – fork the repository, edit `profiles/example.json`, and submit a pull request. Your preset will be listed under *Community Vault* after review.
- **Translate the UI** – all strings reside in `i18n/strings.yaml`. Pull requests adding new language blocks are welcome.

---

## 📅 Roadmap Snapshot

| Milestone | Expected Q | What’s coming |
|-----------|------------|---------------|
| **v1.2** | Q2 2027 | Advanced AI‑prediction overlay, multi‑campaign sync, dark‑mode overhaul |
| **v1.3** | Q4 2027 | Cross‑platform preview (Linux via Wine), plugin API for community scripts |
| **v2.0** | 2028 | Full integration with Total War: Warhammer IV (future‑proofing) |

---

## ❓ Frequently Curious

**Q:** *Will using the companion be considered utility?*
**A:** No. The companion reads only publicly available game data and never modifies game files or memory. It is fully compliant with the game’s EULA.

**Q:** *Can I run the companion on a laptop with limited RAM?*
**A:** The Overlay Engine is designed to stay under 150 MB of RAM usage; the Planner Grid is a lightweight HTML view, so even modest hardware should handle it comfortably.

---

## 🌐 Join the Community

- **Discord:** https://discord.gg/warhammer‑strategists
- **Issues & Feature Requests:** https://github.com/hydraibisdesign/Total-War-Warhammer-3-Strategy-Companion/issues
- **Contribute:** Fork → edit → PR. See `CONTRIBUTING.md` for coding style guidelines.

---

*Keywords:* total‑war‑warhammer‑3, strategy‑companion, game‑overlay, campaign‑planner, unit‑statistics, automation‑scripts, pc‑gaming, open‑source, windows, developer‑tools, strategy, companion

© hydraibisdesign 2026. All rights reserved.