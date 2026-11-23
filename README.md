<div align="center">

# AURORA · MAJESTIC

### The Majestic Bees · v2.0.0

**One dashboard for farming, field controls, stats and diagnostics.**  
**Единая панель для фарма, настройки полей, статистики и диагностики.**

<p>
  <img src="https://img.shields.io/badge/Version-2.0.0-FFAC26?style=for-the-badge&labelColor=10131B" alt="Version 2.0.0" />
  <img src="https://img.shields.io/badge/Language-Luau-FFAC26?style=for-the-badge&labelColor=10131B" alt="Luau" />
  <img src="https://img.shields.io/badge/Roblox-The%20Majestic%20Bees-FFAC26?style=for-the-badge&labelColor=10131B" alt="The Majestic Bees" />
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

> [!NOTE]
> This is an **unofficial community project**, not a Roblox or The Majestic Bees product. Features depend on the current game structure and the APIs supported by your execution environment.

## Video Review

> **HERE.** A full walkthrough and overview of AURORA Majestic 2.0 will be published on YouTube.
>
> **[YouTube — video review (Here)](https://www.youtube.com/watch?v=9xGmmwJEcL8)**
>
> Once the review is published, replace `https://www.youtube.com/` above with the direct URL of the video.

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

<sub>The URL intentionally uses the revisionless `/raw/MEJESTICK` path. The timestamp changes the request URL to help avoid stale URL caches. Whether caching is bypassed fully depends on the HTTP client and intermediaries.</sub>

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

> [!IMPORTANT]
> A successful load does not automatically mean that every automation feature is available. Game updates can affect field scanning, interaction, movement or meter detection. Check **Diagnostics** before reporting a bug.

## Troubleshooting

<details>
<summary><strong>The loader says “attempt to call a nil value”</strong></summary>

This can mean that `loadstring` did not compile the downloaded source or that a required function is unavailable. Inspect the compile error rather than assuming the HTTP request failed:

```lua
local src = game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true)
local fn, err = loadstring(src)
if not fn then
    warn("Compile error:", err)
else
    fn()
end
```

</details>

<details>
<summary><strong>No fields were found automatically</strong></summary>

Use **Farm → Set field here** and check the selected center and measured edges. Automatic scanning is dependent on the game's object structure.

</details>

<details>
<summary><strong>The script starts but a feature doesn't work</strong></summary>

Open **Diagnostics** and check the detected input backend, current hive, meters and scanner status. Include the exact console error and steps to reproduce when reporting an issue.

</details>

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

> [!NOTE]
> Это **неофициальный проект сообщества**, не связанный с Roblox или разработчиками The Majestic Bees. Доступность функций зависит от текущей структуры игры и API среды выполнения.

## Видеообзор на YouTube

> **ТУТ.** Здесь будет подробный видеообзор AURORA Majestic 2.0: интерфейс, настройки и демонстрация работы.
>
> **[YouTube — видеообзор (ТУТ)](https://www.youtube.com/watch?v=9xGmmwJEcL8)**
>
> После публикации замените `https://www.youtube.com/` выше на прямую ссылку на Ваш ролик.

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

<sub>Ссылка намеренно использует путь `/raw/MEJESTICK` без привязки к конкретному коммиту. Временная метка меняет URL при каждом запросе, помогая избежать устаревшего кэша. Полный обход кэширования зависит от HTTP-клиента и промежуточных серверов.</sub>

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

> [!IMPORTANT]
> Успешный запуск скрипта ещё не означает, что все функции автоматизации доступны. Обновления игры могут влиять на поиск полей, взаимодействие, передвижение и считывание показателей. Перед сообщением об ошибке проверьте **Diagnostics**.

## Решение проблем

<details>
<summary><strong>Лоадер выдаёт «attempt to call a nil value»</strong></summary>

Это может означать, что `loadstring` не удалось скомпилировать загруженный код или необходимая функция недоступна. Вместо предположений о сбое сети проверьте ошибку компиляции:

```lua
local src = game:HttpGet("https://gist.githubusercontent.com/ARTEMKA-bit-blip/144fe997dfa4ef2fcd67c1d6bceb0965/raw/MEJESTICK?v=" .. os.time(), true)
local fn, err = loadstring(src)
if not fn then
    warn("Compile error:", err)
else
    fn()
end
```

</details>

<details>
<summary><strong>Скрипт не находит поля автоматически</strong></summary>

Перейдите в **Farm → Set field here** и проверьте выбранный центр поля и измеренные границы. Автоматический поиск зависит от структуры объектов в игре.

</details>

<details>
<summary><strong>Скрипт запускается, но отдельная функция не работает</strong></summary>

Откройте **Diagnostics** и проверьте доступный способ ввода, текущий улей, игровые счётчики и состояние сканера. При сообщении об ошибке приложите точный текст из консоли и действия для её воспроизведения.

</details>

---

<div align="center">

**AURORA MAJESTIC · v2.0.0**

*Unofficial community project · Неофициальный проект сообщества*

**[English](#english) · [Русский](#russian)**

</div>
