[README(2).md](https://github.com/user-attachments/files/36155191/README.2.md)
# AURORA Majestic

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
