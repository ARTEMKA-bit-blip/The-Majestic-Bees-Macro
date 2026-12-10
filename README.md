[README(2).md](https://github.com/user-attachments/files/36155160/README.2.md)

# AURORA · MAJESTIC

### The Majestic Bees Macro · v2.0.0

A unified Luau dashboard for farming, field controls, inventory, session stats and diagnostics.

<p align="center">
  <img src="https://img.shields.io/badge/Version-2.0.0-FFAC26?style=for-the-badge&labelColor=10131B" alt="Version 2.0.0" />
  <img src="https://img.shields.io/badge/Language-Luau-FFAC26?style=for-the-badge&labelColor=10131B" alt="Luau" />
  <img src="https://img.shields.io/badge/Roblox-The%20Majestic%20Bees-FFAC26?style=for-the-badge&labelColor=10131B" alt="The Majestic Bees" />
</p>

**[Quick Start](#quick-start) · [Screenshots](#screenshots) · [Features](#features) · [Compatibility](#compatibility) · [Русский](#русский)**

---

## Overview

**AURORA Majestic 2.0** is a client-side Luau interface for **The Majestic Bees** on Roblox. It brings farming controls, field configuration, item shortcuts, session statistics and diagnostics into one compact dashboard with a dark interface and orange accents.

- **Unified dashboard** — manage farming, movement, items, statistics and settings from one window.
- **Configurable farming** — select a detected field or define a custom area, then adjust its radius and collection options.
- **Session monitoring** — view backpack progress, pollen, honey and other available session metrics.
- **Diagnostics** — inspect detected capabilities,# AURORA Majestic

**The Majestic Bees Macro · v2.0.0**

A Luau dashboard for The Majestic Bees on Roblox. Manage farming, field settings, movement, items, session statistics and diagnostics from one interface.

## Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Quick start](#quick-start)
- [Controls](#controls)
- [Features](#features)
- [Compatibility](#compatibility)
- [Disclaimer](#disclaimer)
- [Русский](#русский)

---

## Overview

AURORA Majestic brings the macro's main controls together in a single dashboard with a dark interface and orange accents.

- **Farming** — choose a detected field or configure a custom farming area.
- **Movement** — configure movement and field navigation options.
- **Items** — manage item slots, activations and sprinkler options.
- **Statistics** — monitor available session and honey information.
- **Diagnostics** — check detected fields, hive information and available runtime capabilities.
- **Settings** — configure the interface and save supported local preferences.
- **Discord** — optional webhook reports; disabled unless configured.

## Screenshots

<details>
<summary>Dashboard</summary>

![AURORA dashboard](assets/readme/dashboard.png)

</details>

<details>
<summary>Farming status</summary>

![Farming status](assets/readme/status-farming.png)

</details>

<details>
<summary>Idle status</summary>

![Idle status](assets/readme/status-idle.png)

</details>

<details>
<summary>Items and toys</summary>

![Items and toys](assets/readme/toys.png)

</details>

All screenshots above are stored in this repository under `assets/readme/`.

## Quick start

1. Open **The Majestic Bees** in Roblox.
2. Use a Luau environment that supports `loadstring` and `game:HttpGet`.
3. Run the loader:

```lua
loadstring(game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true))()
```

4. Open the **Farm** section.
5. Select a detected field or configure a custom one, review the settings, then use **START**.

The loader retrieves the script from the URL embedded in the code above. The loader URL is intentionally preserved; previous external links have been removed.

## Controls

| Key / Control | Action |
| --- | --- |
| `Right Shift` | Show or hide the interface. |
| `F6` | Start or stop farming. |
| **START** / **Pause** | Start or pause farming from the interface. |

## Features

| Section | Purpose |
| --- | --- |
| **Home** | Main controls and session overview. |
| **Farm** | Field selection, custom field area and gathering options. |
| **Movement** | Movement and navigation settings. |
| **Items** | Item slots, activations and sprinkler options. |
| **Stats** | Available session and honey statistics. |
| **Discord** | Optional webhook reporting. |
| **Settings** | Interface preferences and supported local settings storage. |
| **Diagnostics** | Runtime capability checks and detection information. |

## Compatibility

- **Game:** The Majestic Bees on Roblox.
- **Language:** Roblox Luau.
- **Loader requirements:** The execution environment must support `loadstring` and `game:HttpGet`.
- **Optional capabilities:** Some features, including local JSON settings and backups, depend on APIs provided by the execution environment. Check **Diagnostics** if a feature is unavailable.
- **Discord reports:** Optional; requires the user to configure a webhook.

Compatibility can vary between execution environments and game updates.

## Disclaimer

AURORA Majestic is an unofficial community project. It is not affiliated with, endorsed by, or supported by Roblox or the creators of The Majestic Bees. Use it at your own discretion.

---

<a id="русский"></a>

## Русский

**AURORA Majestic 2.0** — Luau-панель для The Majestic Bees в Roblox. В ней собраны управление фармом, настройка поля и передвижения, предметы, статистика и диагностика.

### Запуск

1. Откройте The Majestic Bees.
2. Используйте среду с поддержкой `loadstring` и `game:HttpGet`.
3. Запустите код лоадера из раздела [Quick start](#quick-start).

### Управление

- **Right Shift** — показать или скрыть окно.
- **F6** — запустить или остановить фарм.
- **Farm** — выбор и настройка поля.
- **Items / Stats** — предметы и статистика.
- **Settings / Diagnostics** — настройки и проверка доступных функций.
 field and hive detection, meter readings and event information.
- **Local settings** — save supported preferences as JSON and create backups when the runtime provides file APIs.
- **Optional Discord reports** — webhook reporting is disabled by default and only used when configured.

## Video Review

[Watch the AURORA Majestic 2.0 video review on YouTube](https://www.youtube.com/watch?v=9xGmmwJEcL8).

## Screenshots

<div align="center">

**Home dashboard — backpack progress and session overview**

<img src="assets/02-home.png" width="88%" alt="AURORA home dashboard with backpack progress and session statistics" />

**Items and sprinkler controls · Discord webhook reports**

<table>
<tr>
<td width="50%" align="center"><img src="assets/03-items.png" width="100%" alt="Item slots and sprinkler configuration" /></td>
<td width="50%" align="center"><img src="assets/04-discord.png" width="100%" alt="Optional Discord webhook report settings" /></td>
</tr>
</table>

**Movement and interface settings**

<img src="assets/05-settings.png" width="78%" alt="Movement settings including speed, height and arrival precision" />

**Compact status overlay**

<img src="assets/01-compact.png" width="272" alt="Compact AURORA status overlay" />

</div>

## Quick Start

1. Open **The Majestic Bees** in Roblox.
2. Use a Luau execution environment that supports `loadstring` and `game:HttpGet`.
3. Run the loader below.
4. Open **Farm**, select a detected field or mark a custom one, configure your options and press **START**.

### Loader

The loader fetches the current script from the hosted Gist:

```lua
loadstring(game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true))()
```

[View the raw loader source](https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK).

The loader source is hosted separately from this repository, so it can be updated without changing the README.

## Features

| Section | Description |
| :--- | :--- |
| **Home** | Quick start/stop controls, backpack progress and session overview. |
| **Farm** | Field selection, custom field center, radius, edge measurement, gathering and token settings. |
| **Movement** | Configurable movement and travel behavior. |
| **Items** | Configurable item slots, timed activations and sprinkler options. |
| **Stats** | Session time, honey tracking and conversion statistics. |
| **Discord** | Optional webhook reports, enabled and configured by the user. |
| **Settings** | Interface preferences, JSON settings and local backups when supported. |
| **Diagnostics** | Capability checks, field and hive detection, meter readings and event information. |

### Field Configuration

Choose a detected field or use **Set field here** to define a custom farming area. Adjust the maximum radius, re-measure the field edges and toggle the visual boundary when needed.

### Live Monitoring

AURORA displays detected pollen, backpack capacity and honey values alongside session progress. Availability and accuracy depend on the information exposed by the current game version and runtime.

### Diagnostics

If a feature is not detected, check **Diagnostics** first. It reports available input methods, field scanner status, current hive, tokens and meter readings. Detection methods may behave differently across game and runtime updates.

## Controls

| Shortcut / Control | Action |
| :--- | :--- |
| `Right Shift` | Show or hide the window. |
| `F6` | Start or stop farming. |
| **START** / **Pause** | Main farming controls in the interface. |

## Compatibility

- **Language:** Roblox Luau (not standard Lua 5.1).
- **Target experience:** The Majestic Bees — Place ID `124804364143816`.
- **Runtime:** Requires support for `loadstring` and `game:HttpGet`. Other capabilities depend on the environment; check **Diagnostics**.
- **Settings storage:** JSON file saving and backups require the runtime to provide file APIs.
- **Discord:** Webhook reporting is optional and disabled by default.

## Disclaimer

AURORA Majestic is an unofficial community project. It is not affiliated with, endorsed by, or supported by Roblox or the creators of The Majestic Bees. Use it at your own discretion.

---

## Русский

**AURORA Majestic 2.0** — клиентская Luau-панель для The Majestic Bees в Roblox. Объединяет управление фармом и полями, предметы, статистику сессии и диагностику.

### Запуск

1. Откройте The Majestic Bees.
2. Используйте среду с поддержкой `loadstring` и `game:HttpGet`.
3. Запустите лоадер из раздела [Quick Start](#quick-start).

### Основные разделы

- **Farm / Movement** — настройка поля, радиуса и передвижения.
- **Items** — слоты предметов и спринклеры.
- **Stats** — показатели текущей сессии.
- **Discord** — необязательные webhook-отчёты.
- **Settings / Diagnostics** — настройки, проверка доступных функций и обнаружения объектов.

**Right Shift** — показать или скрыть окно. **F6** — запустить или остановить фарм.

[English version ↑](#overview)
