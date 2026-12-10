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
[README.md](https://github.com/user-attachments/files/36154674/README.md)
<div align="center">

# AURORA · MAJESTIC

### The Majestic Bees · v2.0.0

**One dashboard for farming, field controls, stats and diagnostics.**  
**Единая панель для фарма, настройки полей, статистики и диагностики.**

<p>
  <img src="https://img.shields.io/badge/Version-2.0.0-FFAC26?style=for-the-badge&labelColor=10131B" alt="Version 2.0.0" />
  <img src="https://img.shields.io/badge/Language-Luau-FFAC26?style=for-the-badge&labelColor=10131B" alt="Luau" />
  <img src="https://img.shie# AURORA — The Majestic Bees

Клиентская панель для игры **The Majestic Bees** в Roblox.

[Русский](#русский) · [English](#english)

## Скриншоты

<div align="center">

**Главная панель**

<img src="assets/readme/dashboard.png" width="92%" alt="Главная панель AURORA: состояние фермы, рюкзак и статистика сессии" />

**Сбор разовых предметов**

<img src="assets/readme/toys.png" width="92%" alt="Раздел Toys: сканирование карты и сбор предметов" />

<table>
<tr>
<td align="center"><img src="assets/readme/status-idle.png" alt="Компактная панель AURORA в состоянии Idle" /></td>
<td align="center"><img src="assets/readme/status-farming.png" alt="Компактная панель AURORA во время фарма" /></td>
</tr>
</table>

</div>

---

## Русский

### О проекте

**AURORA** — макрос с графической панелью для **The Majestic Bees**, игры в Roblox. В панели можно запустить или остановить фарм, настроить поле и оборудование, собрать разовые предметы и посмотреть статистику сессии.

В папке проекта находятся README и скриншоты. Исходник загрузчика хранится отдельно — в публичном GitHub Gist.

### Где взять load string

Открой [AURORA Majestic — Raw Gist](https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK) и скопируй актуальную строку:

~~~lua
loadstring(game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true))()
~~~

Запусти **The Majestic Bees** и вставь строку в совместимую среду Luau с поддержкой `loadstring` и `game:HttpGet`. Загрузчик получает код из Gist при запуске, поэтому исходник может обновляться отдельно от README.

### Разделы панели

- **Dashboard** — состояние сессии, заполнение рюкзака и показатели.
- **Farm setup** — настройки поля и фарма.
- **Equipment** — настройки оборудования.
- **Toys** — сканирование карты и сбор разовых предметов.
- **Analytics** — статистика.
- **Preferences** — настройки панели и поведения.

**Right Shift** — показать или скрыть окно. **F6** — запустить или остановить фарм.

Неофициальный проект сообщества; не связан с Roblox или авторами игры.

---

## English

### About

**AURORA** is a graphical macro for **The Majestic Bees**, a Roblox game. The panel lets players start or stop farming, configure a field and equipment, collect one-time pickups, and view session stats.

This folder contains the README and screenshots. The loader source is hosted separately in a public GitHub Gist.

### Get the load string

Open [AURORA Majestic — Raw Gist](https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK) and copy the current loader:

~~~lua
loadstring(game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true))()
~~~

Open **The Majestic Bees** and paste the line into a compatible Luau environment that supports `loadstring` and `game:HttpGet`. The loader fetches its code from the Gist when run, so that source can be updated independently of this README.

### Panel sections

- **Dashboard** — session state, backpack progress, and stats.
- **Farm setup** — field and farming settings.
- **Equipment** — equipment settings.
- **Toys** — map scan and one-time pickups.
- **Analytics** — statistics.
- **Preferences** — interface and behavior settings.

**Right Shift** toggles the window. **F6** starts or stops farming.

This is an unofficial community project and is not affiliated with Roblox or the game creators.
lds.io/badge/Roblox-The%20Majestic%20Bees-FFAC26?style=for-the-badge&labelColor=10131B" alt="The Majestic Bees" />
</p>

### [English](#english) · [Русский](#russian)

</div>

---

<a id="english"></a>

# English

**[Installation](#quick-start) · [Screenshots](#screenshots) · [Video review](#video-review) · [Features](#features) · [Русская версия](#russian)**

## Overview

**AURORA Majestic 2.0** is a single-file Luau client interface for **The Majestic Bees** on Roblox. It brings field controls, farming options, inventory shortcuts, live session statistics and diagnostics into one dark-themed dashboard with orange accents.

- **One interface.** Farm, Items, Stats, Discord, Settings and Diagnostics in a unified window.
- **Configurable.** Adjust your field, movement, token collection, item timing and session preferences.
- **Transparent.** Check detected capabilities, meter values and active state directly in Diagnostics.
- **Persistent.** Save supported settings to local JSON, with backup support when file APIs are available.

## Video Review

**[Watch the AURORA Majestic 2.0 video review on YouTube](https://www.youtube.com/watch?v=9xGmmwJEcL8)**

## Screenshots

<div align="center">

**Home dashboard — overview & backpack progress**

<img src="assets/02-home.png" width="88%" alt="AURORA Majestic home dashboard with backpack progress and session statistics" />

<br />

**Items & sprinkler controls** · **Discord webhook reports**

<table>
<tr>
<td width="50%" align="center"><img src="assets/03-items.png" width="100%" alt="AURORA item slots and sprinkler configuration" /></td>
<td width="50%" align="center"><img src="assets/04-discord.png" width="100%" alt="AURORA optional Discord webhook report settings" /></td>
</tr>
</table>

**Movement & interface settings**

<img src="assets/05-settings.png" width="78%" alt="AURORA movement settings with configurable tween speed, height and arrival precision" />

**Compact status overlay**

<img src="assets/01-compact.png" width="272" alt="AURORA compact overlay showing current status" />

</div>

## Quick Start

1. Open **The Majestic Bees** in Roblox.
2. Use a Luau environment that supports `loadstring` and `game:HttpGet`.
3. Run the loader below.
4. Open **Farm**, select or mark a field, configure your preferences and press **START**.

### Latest-version loader

```lua
loadstring(game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true))()
```

**Source:** [AURORA Majestic — Raw Gist](https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK)

## Features

| Module | What it offers |
| :--- | :--- |
| **Home** | Quick start/stop, backpack progress and session overview |
| **Farm** | Field selection, custom field center, radius, edge measurement, gathering and token settings |
| **Movement** | Configurable movement and travel behavior |
| **Items** | Configurable slots and timed item activations, including sprinkler options |
| **Stats** | Session time, honey tracking and conversion statistics |
| **Discord** | Optional webhook reports when explicitly enabled and configured |
| **Settings** | Interface preferences, JSON settings and local backups where available |
| **Diagnostics** | Capability checks, field/hive detection, meter readings and event information |

### Field customization

Pick a discovered field or use **Set field here** to define your own farming area. Adjust the maximum radius and re-measure its edges. Enable or disable the visual field boundary.

### Live monitoring

AURORA displays observed pollen, capacity and honey values along with session progress. Some statistics require the game UI to expose readable values.

### Diagnostics first

If something isn't detected, open **Diagnostics**. It shows the environment's available inputs, field scanner status, current hive, tokens and meter readings. **Not every detection method is guaranteed to work in every game version.**

## Controls

| Shortcut | Action |
| :--- | :--- |
| `Right Shift` | Show / hide the window |
| `F6` | Start / stop farming |
| **START** / **Pause** | Main window controls |

## Compatibility

- **Script language:** Roblox **Luau** (not standard Lua 5.1).
- **Target place:** `124804364143816` — The Majestic Bees.
- **Input:** Depends on available game/executor APIs; inspect **Diagnostics** for what is detected.
- **Settings:** JSON file storage is available only if the environment provides file functions.
- **Networking:** Discord webhook support is **off by default** and is only used when enabled by the user.

---

<a id="russian"></a>

# Русский

**[Установка](#быстрый-старт) · [Скриншоты](#скриншоты) · [Видеообзор](#видеообзор-на-youtube) · [Возможности](#возможности) · [English](#english)**

## О проекте

**AURORA Majestic 2.0** — клиентский интерфейс на Luau для игры **The Majestic Bees** в Roblox, реализованный в одном файле. Он объединяет настройки полей и фарма, управление предметами, статистику сессии и диагностику в единой тёмной панели с оранжевыми акцентами.

- **Всё в одном месте.** Разделы Farm, Items, Stats, Discord, Settings и Diagnostics в одном окне.
- **Гибкая настройка.** Выбор поля, передвижение, сбор токенов, использование предметов по таймеру и параметры сессии.
- **Понятная диагностика.** Просмотр доступных функций окружения, показаний счётчиков и текущего состояния скрипта.
- **Сохранение настроек.** Локальные JSON-конфигурации и резервные копии при наличии файлового API.

## Видеообзор на YouTube

**[Смотреть видеообзор AURORA Majestic 2.0 на YouTube](https://www.youtube.com/watch?v=9xGmmwJEcL8)**

## Скриншоты

<div align="center">

**Главная панель — рюкзак и статистика**

<img src="assets/02-home.png" width="88%" alt="Главная панель AURORA с заполнением рюкзака и статистикой сессии" />

<br />

**Предметы и спринклеры** · **Отчёты через Discord**

<table>
<tr>
<td width="50%" align="center"><img src="assets/03-items.png" width="100%" alt="Управление предметами и спринклерами AURORA" /></td>
<td width="50%" align="center"><img src="assets/04-discord.png" width="100%" alt="Настройки необязательных Discord webhook-отчётов AURORA" /></td>
</tr>
</table>

**Настройки передвижения и интерфейса**

<img src="assets/05-settings.png" width="78%" alt="Настройки передвижения AURORA: скорость, высота и точность прибытия" />

**Компактная панель состояния**

<img src="assets/01-compact.png" width="272" alt="Компактная панель AURORA с текущим состоянием" />

</div>

## Быстрый старт

1. Откройте **The Majestic Bees** в Roblox.
2. Используйте среду Luau с поддержкой `loadstring` и `game:HttpGet`.
3. Запустите лоадер ниже.
4. Перейдите в раздел **Farm**, выберите поле или установите его вручную, настройте параметры и нажмите **START**.

### Лоадер последней версии

```lua
loadstring(game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true))()
```

**Исходный код:** [AURORA Majestic — Raw Gist](https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK)

## Возможности

| Раздел | Функции |
| :--- | :--- |
| **Home** | Быстрый запуск и остановка, заполнение рюкзака и обзор сессии |
| **Farm** | Выбор поля, собственный центр, радиус, измерение границ, настройки сбора и токенов |
| **Movement** | Настройка способа передвижения и перемещения к целям |
| **Items** | Настраиваемые слоты, использование предметов по таймеру и параметры спринклеров |
| **Stats** | Время сессии, отслеживание мёда и статистика конвертации |
| **Discord** | Необязательные отчёты через webhook, включаемые и настраиваемые вручную |
| **Settings** | Параметры интерфейса, JSON-настройки и локальные резервные копии при поддержке |
| **Diagnostics** | Проверка API, поиск полей и улья, показания счётчиков и журнал событий |

### Настройка полей

Выберите найденное поле или нажмите **Set field here**, чтобы задать область фарма вручную. Установите максимальный радиус, повторно измерьте границы и при необходимости включите их отображение.

### Мониторинг в реальном времени

AURORA отображает обнаруженные значения пыльцы, вместимости рюкзака и мёда, а также прогресс текущей сессии. Некоторые показатели доступны только тогда, когда игровой интерфейс предоставляет данные в читаемом виде.

### Диагностика

Если что-то не определяется, откройте **Diagnostics**. В этом разделе показаны доступные способы ввода, состояние сканирования полей, текущий улей, токены и игровые счётчики. **Работа каждого способа обнаружения не гарантируется во всех версиях игры.**

## Управление

| Клавиша / кнопка | Действие |
| :--- | :--- |
| `Right Shift` | Показать / скрыть окно |
| `F6` | Запустить / остановить фарм |
| **START** / **Pause** | Основные кнопки управления в интерфейсе |

## Совместимость

- **Язык:** Roblox **Luau** (не обычный Lua 5.1).
- **Игра:** The Majestic Bees, Place ID `124804364143816`.
- **Ввод:** Зависит от доступных API игры и среды выполнения. Проверяйте обнаруженные функции в разделе **Diagnostics**.
- **Настройки:** Сохранение JSON в файл доступно только при поддержке файловых функций.
- **Сеть:** Discord webhook **отключён по умолчанию** и используется только после включения пользователем.

---

<div align="center">

**AURORA MAJESTIC · v2.0.0**

*Unofficial community project · Неофициальный проект сообщества*

**[English](#english) · [Русский](#russian)**

</div>
