# Luminous Dead

[![Latest Release](https://img.shields.io/github/v/release/nikita-crt/LuminousDead?color=56b89a&style=flat-square)](https://github.com/nikita-crt/LuminousDead/releases/latest)
[![Platform](https://img.shields.io/badge/platform-PSP%20%7C%20PPSSPP%20%7C%20Linux%20%7C%20Windows-0d1816?style=flat-square)](https://github.com/nikita-crt/LuminousDead/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-3f8f76?style=flat-square)](LICENSE)

> [!CAUTION]
> **18+ ADULT / HORROR & VIOLENCE CONTENT WARNING:** *Dead Days* (CLOCKUP) contains explicit sexual content, graphic violence, gore, and disturbing psychological themes. This repository contains **zero copyrighted game assets** — only the open-source runtime and a converter for your own legally obtained PC copy.

Native **PSP (`480×272`), PPSSPP, Linux & Windows** port and Digital Museum for ***Dead Days*** (CLOCKUP), powered by a pure-Python **YU-RIS `YPF v500` / `YSTB v555`** converter and the shared **Luminous Series** C++17 / SDL2 engine.

## Features
- **Pure-Python converter** (`tools/build_dead_data.py`) — zero Mono, zero external unpackers needed.
- **Full game support:** `210` compiled scenarios, `22,474` dialogue lines, `7,953` voice cues (`vo.ypf` + `vof.ypf` → `voice.pak`), `1,303` BGs/CGs, `1,749` sprites, `31` BGM tracks, and `201` SFX.
- **PSP sleep/resume protection** (`scePowerRegisterCallback` + `PakArchive::reopen()`).
- **Luminous defaults:** `x2` menu scale, `Vera Serif` typography, `PC Original` textbox, clean HUD (`status pill` and `quick bar` off by default), and crisp vector button icons.
- **Digital Museum:** CG gallery, personal collection export (including PSP Photos), music player (with PSP Music export), 36 save slots, backlog, and rollback.

## Quick Start
1. Download the latest release (`LuminousDead-Setup.exe` or `LuminousDead-x86_64.AppImage`) from [**Releases**](https://github.com/nikita-crt/LuminousDead/releases/latest).
2. Point it at your legal PC install of *Dead Days* (the folder containing `pac/bn.ypf`, `pac/cg.ypf`, `pac/sn.ypf`, `pac/se.ypf`, `pac/vo.ypf`, and `pac/vof.ypf`).
3. Choose your PSP drive or a local output folder and click **Build & Install**.

## Luminous Series
| Project | Game | Engine / Archive |
| :--- | :--- | :--- |
| [LuminousRabbit](https://github.com/nikita-crt/LuminousRabbit) | *Yosuga no Sora* | KiriKiri 2 (`.xp3`) |
| [LuminousRabbits](https://github.com/nikita-crt/LuminousRabbits) | *Haruka na Sora* | Entis GLS (`.noa`) |
| [LuminousSong](https://github.com/nikita-crt/LuminousSong) | *Saya no Uta* | Nitroplus (`NPA\x01`) |
| [LuminousMilk](https://github.com/nikita-crt/LuminousMilk) | *Milk inside a bag of milk* | Ren'Py (`RPA-3.0`) |
| [LuminousProhibited](https://github.com/nikita-crt/LuminousProhibited) | *euphoria* | YU-RIS (`YPF v474`) |
| [LuminousBlack](https://github.com/nikita-crt/LuminousBlack) | *Bible Black* | ActiveSoft (`A98SYS`) |
| [LuminousAgape](https://github.com/nikita-crt/LuminousAgape) | *Maggot Baits* | YU-RIS (`YPF v481`) |
| **LuminousDead** | ***Dead Days*** | **YU-RIS (`YPF v500`)** |
| [LuminousHub](https://github.com/nikita-crt/LuminousHub) | All-in-one PSP updater | Python / `tkinter` |

## License
MIT — see [LICENSE](LICENSE).
