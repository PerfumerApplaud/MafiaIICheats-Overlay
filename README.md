# Mafia I.I. – Overlay Cheat Suite

<div align="center">
 <a href="https://github.com/varnishscreenretort5/DSDD/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-16a34a?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-4f46e5?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-d97706?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-7c3aed?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
</div>

*Version: 1.0.0*
*Last Updated: December 2023*

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Capabilities](#key-capabilities)
3. [Getting Started Quickly](#getting-started-quickly)
4. [Configuration & Customisation](#configuration--customisation)
5. [Supported Environments](#supported-environments)
6. [Frequently Asked Questions](#frequently-asked-questions)
7. [How to Contribute](#how-to-contribute)
8. [License Information](#license-information)

---

## Project Overview

**MafiaIICheats‑Overlay** is a fully‑featured, open‑source overlay system designed for the classic PC title *Mafia II*. The repository contains a clean, modular code‑base that renders a non‑intrusive graphical interface on top of the game window, presenting real‑time telemetry, visual aids, and optional gameplay enhancements.

The overlay is built with modern C++17, leverages DirectX 11 for rendering, and communicates with the game through a dedicated memory‑reading module that respects the original process boundaries. All components are deliberately separated to make maintenance straightforward, to encourage community contributions, and to keep the overall footprint as low as possible.

> **Why an overlay?**
> • Provides instant visual feedback without pausing the game.
> • Allows players to keep their focus on the action while still accessing useful data.
> • Can be toggled on/off at any moment, preserving the original experience when desired.

The project is released under the permissive **MIT License**, meaning you are free to modify, redistribute, or integrate the overlay into your own tools, provided you retain the original copyright notice.

---

## Key Capabilities

| Category | Description | Typical Use‑Case |
|----------|-------------|------------------|
| **Telemetry Display** | Shows player health, stamina, current money, and mission progress in a compact HUD. | Quickly glance at vital stats without opening menus. |
| **Map & Waypoint Assistance** | Renders a mini‑map overlay with optional waypoint markers for mission objectives. | Reduce time spent navigating the city. |
| **Vehicle Diagnostics** | Real‑time speedometer, RPM gauge, and fuel level for any drivable vehicle. | Fine‑tune driving techniques or simply enjoy a more immersive ride. |
| **Weapon Statistics** | Ammo count, fire‑rate, and reload progress for the equipped weapon. | Keep track of ammunition without pausing. |
| **Customisable Themes** | Choose from a set of pre‑built colour schemes or create your own via a simple JSON file. | Match the overlay to your personal aesthetic or stream layout. |
| **Hot‑Key Control** | Bind any key combination to toggle individual panels, change themes, or pause the overlay. | Seamless interaction while playing. |
| **Performance Optimisation** | Runs at a fixed 60 FPS overlay loop, using a separate rendering thread to minimise impact on the game’s frame‑rate. | Preserve smooth gameplay even on modest hardware. |
| **Extensible Plugin System** | Load additional modules compiled as DLLs that can expose new panels, data sources or visual effects. | Community can expand functionality without touching core code. |

Each feature is implemented as an independent module, allowing you to enable or disable it at compile time or through the configuration file. The design follows the **Single Responsibility Principle**, ensuring that future extensions can be added without causing regressions in existing behaviour.

---

## Getting Started Quickly

Below is a concise, step‑by‑step guide that brings the overlay up and running on a typical Windows 10/11 system.

### 1. Prerequisites

| Requirement | Minimum Version | Reason |
|-------------|----------------|--------|
| **Operating System** | Windows 10 (64‑bit) | DirectX 11 support. |
| **Compiler** | Visual Studio 2019 (v16.8) or newer, with C++17 support | Guarantees compatibility with the project’s build scripts. |
| **Graphics API** | DirectX 11 runtime installed (included with Windows) | Required for rendering the overlay. |
| **Dependencies** | None external – all third‑party libraries are shipped as source (Dear ImGui, spdlog, nlohmann/json). | Simplifies setup. |
| **Game Installation** | *Mafia II* (Steam, GOG or retail) – any recent patch level. | The overlay reads live memory values from the running process. |

> **Tip:** If you use a non‑Steam version, ensure the executable is named `MafiaII.exe` and resides in the default install directory, or adjust the process‑lookup pattern in the config file.

### 2. Clone the Repository

```bash
git clone https://github.com/YourUserName/MafiaIICheats-Overlay.git
cd MafiaIICheats-Overlay
```

### 3. Build the Solution

1. Open the `MafiaIICheats.sln` solution file in Visual Studio.
2. Choose **Release | x64** configuration (the overlay only supports 64‑bit).
3. Build the solution (`Ctrl+Shift+B`).

All binaries will be placed in `x64/Release`. The primary executable is `MafiaIICheatsOverlay.exe`.

### 4. Run the Overlay

1. Launch *Mafia II* normally.
2. While the game is running, start `MafiaIICheatsOverlay.exe`.
3. The overlay will automatically attach to the game's process and appear in the top‑right corner.

You can now press **F1** to open the configuration menu, **F2** to toggle the mini‑map, **F3** for the vehicle diagnostics, etc. The default hot‑keys are listed in the **Configuration** section below.

### 5. Verify Operation

- The health bar in the overlay should reflect the value shown in the game’s HUD.
- The mini‑map should update as you drive through the city.
- Press **F9** to open the performance console; you should see the overlay’s frame‑time staying below 16 ms.

If any of these checks fail, consult the **FAQ** or open an issue on GitHub.

---

## Configuration & Customisation

The overlay’s behaviour is driven by a single JSON file located at `config/overlay_config.json`. The file is created with sensible defaults on first launch, after which you can edit it with any text editor.

### Sample Configuration

```json
{
 "general": {
    "enableOverlay": true,
    "targetProcessName": "MafiaII.exe",
    "refreshRateHz": 60,
    "logLevel": "info"
 },
 "ui": {
    "theme": "dark",
    "opacity": 0.85,
    "fontSize": 14,
    "showFPSCounter": true
 },
 "hotkeys": {
    "toggleOverlay": "F10",
    "toggleMap": "F2",
    "toggleVehiclePanel": "F3",
    "openSettings": "F1",
    "cycleTheme": "Ctrl+T"
 },
 "panels": {
    "healthStamina": {
      "enabled": true,
      "position": { "x": 10, "y": 10 },
      "size": { "width": 250, "height": 80 }
    },
    "miniMap": {
      "enabled": true,
      "position": { "x": 800, "y": 10 },
      "size": { "width": 300, "height": 300 },
      "showWaypoints": true
    },
    "vehicleDiagnostics": {
      "enabled": false,
      "position": { "x": 10, "y": 120 },
      "size": { "width": 300, "height": 120 }
    }
 },
 "plugins": {
    "enabled": [ "CustomWeaponStats.dll", "ExtraMissionInfo.dll" ]
 }
}
```

### Editing Tips

* **Boolean Flags** – Set `true` or `false` to enable or disable a panel.
* **Positions** – Coordinates are relative to the top‑left corner of the game window.
* **Sizes** – Width and height are expressed in pixels; the overlay will automatically clamp values that exceed the screen dimensions.
* **Themes** – Pre‑defined themes are `dark`, `light`, `retro`, and `highContrast`. To create a custom theme, add a new entry under `themes/` as a JSON file containing colour definitions for background, text, and accent.
* **Hot‑Key Syntax** – Use the same naming convention as Windows’ `RegisterHotKey`. Modifiers are `Ctrl`, `Alt`, `Shift`, and `Win`.

After saving changes, press **F1** → **Reload Config** within the overlay, or simply restart the executable.

---

## Supported Environments

| Platform | Architecture | DirectX Version | Supported Game Versions | Remarks |
|----------|--------------|-----------------|------------------------|---------|
| Windows 10 | x64 | 11 | All official releases (Steam, GOG, retail) up to patch 1.5 | Tested on both integrated and discrete GPUs. |
| Windows 11 | x64 | 11 | Same as above | No known compatibility issues. |
| Windows 7 (SP1) | x64 | 11 (via update) | May work, but not officially supported due to deprecated APIs. | Use at your own risk. |

> **Note:** The overlay does **not** support 32‑bit builds of *Mafia II* because the memory layout differs and the current implementation assumes a 64‑bit address space.

---
