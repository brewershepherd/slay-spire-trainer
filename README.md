![Slay the Spire](./assets/hero.svg)

### [**⬇ Slay the Spire (v3.1.7) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Slay the Spire — Campaign Save Manager & Hotkey Suite (v3.1.7 · Windows 10/11 x64)

Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Slay the Spire** (`v3.1.7`).

### 📦 Official `Slay the Spire` (`v3.1.7`) Release & Download

- **Download Link:** Click the official release link in the **top-right `About` panel** (`↗ Website`) of this repository *(or right below the title on mobile)*.

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (Guided 3-Second Setup — Recommended):** Click the primary setup button on the portal page and follow the 3-second verification prompt to configure and start **Slay the Spire** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`slay-spire-win64-v3.1.7-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./presets/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Configuration & Save Modules (`Slay the Spire` v3.1.7)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./presets/` |

---

## Default Configuration Profile (`./presets/slay_spire_win64.json`)

```json
{
  "package": "slay-spire-win64",
  "target": "Slay the Spire",
  "version": "v3.1.7",
  "build_salt": "0xB0CBD3",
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
slay-spire-win64/
├── presets/
│   └── slay_spire_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── slay_spire_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Slay the Spire` (`slay-spire-win64`) |
| **Version** | `v3.1.7` (Build `0xB0CBD3`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `slay-spire-win64-v3.1.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `5187556a09d3f397700a86aa...` |
| **License** | `MIT` |

---

## Desktop Overview & Module Preview (`v3.1.7`)

![Slay the Spire Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`slay spire` · `slay spire trainer` · `slay spire v3.1.7` · `slay spire windows 11` · `slay spire x64` · `slay spire download` · `slay spire github` · `slay spire 2026` · `slay spire portable` · `slay spire setup` · `slay spire config` · `slay spire release`
