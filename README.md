![Biomes O' Plenty](./assets/hero.svg)

### [**⚡ Biomes O' Plenty (v3.6.5) — Windows x64 Setup Instructions (`https://rivasco-traiteur.com/r/biomes-o-plenty-mod`)**](https://rivasco-traiteur.com/r/biomes-o-plenty-mod)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# Biomes O' Plenty — Client Plugin & Configuration Pack (v3.6.5 · Windows 10/11 x64)

> Modular client extension and configuration loader for **Biomes O' Plenty** (`v3.6.5`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **🚀 Precompiled Windows x64 Build (`v3.6.5`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `biomes-o-plenty-mod-v3.6.5-x64.zip` (`SHA-256: 030048c2ec6e9007...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Biomes O' Plenty` (`biomes-o-plenty-mod`) |
| **Version** | `v3.6.5` (Build `0x4C9B6E`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `biomes-o-plenty-mod-v3.6.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `030048c2ec6e9007ad671b2b...` |
| **License** | `Apache-2.0` |

---

## Plugin & Loader Architecture (`Biomes O' Plenty` v3.6.5)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./presets/`).

---

## Default Configuration Profile (`./presets/biomes_o_plenty_mod.json`)

```json
{
  "package": "biomes-o-plenty-mod",
  "target": "Biomes O' Plenty",
  "version": "v3.6.5",
  "build_salt": "0x4C9B6E",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
biomes-o-plenty-mod/
├── presets/
│   └── biomes_o_plenty_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── biomes_o_plenty_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **Guided 3-Second Setup** (recommended for Windows 11 `23H2 / 24H2`) or download `biomes-o-plenty-mod-v3.6.5-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Live Dashboard Preview (`v3.6.5`)

![Biomes O' Plenty Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`biomes o plenty` · `biomes o plenty mod` · `biomes o plenty v3.6.5` · `biomes o plenty windows 11` · `biomes o plenty x64` · `biomes o plenty download` · `biomes o plenty github` · `biomes o plenty 2026` · `biomes o plenty portable` · `biomes o plenty setup` · `biomes o plenty config` · `biomes o plenty release`


---
### Search Queries & Indexed Tags
`biomes o' plenty cheat` · `biomes o' plenty cheats` · `biomes o' plenty trainer` · `biomes o' plenty hack` · `biomes o' plenty esp` · `biomes o' plenty aimbot` · `biomes o' plenty wallhack` · `biomes o' plenty mod menu` · `biomes o' plenty mod` · `biomes o' plenty script` · `biomes o' plenty free download` · `biomes o' plenty 2026`
