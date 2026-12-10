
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
- **Diagnostics** — inspect detected capabilities, field and hive detection, meter readings and event information.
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
