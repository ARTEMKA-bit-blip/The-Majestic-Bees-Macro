[README(3).md](https://github.com/user-attachments/files/36155347/README.3.md)
# AURORA Majestic

**The Majestic Bees Macro | v2.0.0**

A Luau dashboard for The Majestic Bees on Roblox.

## Contents

- [Overview](#overview)
- [Quick start](#quick-start)
- [Farm](#farm)
- [Items](#items)
- [Controls](#controls)
- [Compatibility](#compatibility)
- [Disclaimer](#disclaimer)
- [Русский](#русский)

## Overview

AURORA Majestic combines the macro's main controls in one interface.

**Video review:** [Watch on YouTube](https://www.youtube.com/watch?v=9xGmmwJEcL8)

![Dashboard](assets/readme/dashboard.png)

## Quick start

1. Open **The Majestic Bees** in Roblox.
2. Use a Luau environment that supports `loadstring` and `game:HttpGet`.
3. Run:

```lua
loadstring(game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true))()
```

4. Open **Farm**, select a field and configure the options.
5. Press **START**.

## Farm

Choose a detected field or configure a custom farming area. Set up gathering and movement options from the dashboard.

![Farming status](assets/readme/status-farming.png)

## Items

Manage item slots, activations and sprinkler options.

![Items and toys](assets/readme/toys.png)

## Controls

| Key | Action |
| --- | --- |
| `Right Shift` | Show or hide the interface |
| `F6` | Start or stop farming |

## Other sections

| Section | Purpose |
| --- | --- |
| **Home** | Main controls and session overview |
| **Movement** | Movement and navigation settings |
| **Stats** | Session and honey statistics |
| **Discord** | Optional webhook reports |
| **Settings** | Interface preferences |
| **Diagnostics** | Runtime checks and detection information |

![Idle status](assets/readme/status-idle.png)

## Compatibility

- **Game:** The Majestic Bees
- **Language:** Roblox Luau
- **Requirements:** `loadstring` and `game:HttpGet`
- Some options depend on APIs provided by the execution environment.

## Disclaimer

AURORA Majestic is an unofficial community project. It is not affiliated with Roblox or the creators of The Majestic Bees.

---

<a id="русский"></a>

## Русский

**AURORA Majestic 2.0** это панель управления макросом для The Majestic Bees.

### Запуск

1. Откройте The Majestic Bees.
2. Используйте среду с поддержкой `loadstring` и `game:HttpGet`.
3. Запустите код из раздела [Quick start](#quick-start).
4. Выберите поле в **Farm** и нажмите **START**.

### Управление

- **Right Shift**: показать или скрыть интерфейс.
- **F6**: запустить или остановить фарм.
