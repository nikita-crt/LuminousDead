<div align="center">

<img src="docs/assets/luminous-dead.png" alt="Luminous Dead logo" width="160">

# Luminous Dead

Bring your legal PC copy of **Dead Days** (YU-RIS `YPF v500`) to **PSP**, **PPSSPP**, **Windows**, and **Linux**.

![Platform](https://img.shields.io/badge/platform-PSP%20%7C%20PPSSPP%20%7C%20Windows%20%7C%20Linux-informational)
![Engine](https://img.shields.io/badge/engine-C%2B%2B17%20%2F%20SDL2-00599C)
![Version](https://img.shields.io/badge/version-v0.1.28-blue)
![Assets](https://img.shields.io/badge/game%20files-not%20included-green)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

</div>

> [!CAUTION]
> **18+ / NSFW & Extreme Content Warning**
>
> *Dead Days* is an extreme adult horror visual novel (**18+ / NSFW**) containing sexually explicit scenes, **graphic violence, gore, and deeply disturbing psychological themes**.
>
**Supported PC version:** *Dead Days* — PC MangaGamer Windows edition (YU-RIS `YPF v500`).

> This repository contains **ZERO copyrighted, NSFW, or explicit game content** — only original MIT-licensed engine code, conversion tools, open-source fonts, documentation, and original branding. You must supply your own legally obtained PC copy to build and run it.

---

## Features & Specs

- **210 story scenes** compiled from `bn.ypf` → `scripts/*.lrvn` (`22,474` lines)
- **1,303 backgrounds & CGs** (`480×272`) + **1,749 sprites** from `cg.ypf`
- **31 BGM & 201 SFX** + **8,211 voice lines** packed from `vo.ypf` + `vof.ypf` into `voice.pak` (`LRPK v1`, `~837 MB` total pack)
- **Theme:** *Dead Ash* · **Ash Deck** Music Player · **PC Original** ash-emerald text box
- **Defaults:** `x2` menu scale, *Vera Serif* typography, clean HUD (status pill & quick bar off), crisp vector button icons
- **36 save slots**, exact choice/flag save/load, backlog w/ voice replay, auto/skip/rollback, real-scene flowchart & Digital Museum
- **PSP sleep/resume protection:** `scePowerRegisterCallback` + `PakArchive::reopen()`
- **Converter:** 100% pure Python (zero Mono, zero `ffmpeg`, converts in ~130 seconds)
- **Right-aligned XMB art:** `PIC1.PNG` (`480×272`) keeps the left side clear so the PSP XMB game icon never covers the title or logo.

## Quick Setup

Download the latest release from **[GitHub Releases](https://github.com/nikita-crt/LuminousDead/releases/latest)**:

- **Windows:** extract `LuminousDead-Windows-and-PSP.zip` and run **`LuminousDeadSetup.exe`** (includes PC player + `EBOOT.PBP`).
- **Linux:** download **`LuminousDeadSetup-x86_64.AppImage`**, run `chmod +x LuminousDeadSetup-x86_64.AppImage`, and launch it (bundles **`EBOOT.PBP`** inside!).
- **Update existing PSP install in one click:** use **[Luminous Hub](https://github.com/nikita-crt/LuminousHub/releases/latest)**.

### CLI Conversion

```bash
python3 tools/build_dead_data.py --game-dir "/path/to/Dead Days" --work "/path/to/work_dir"
```

---

## Luminous Series

| Project | Target | Themes | Latest |
| --- | --- | --- | --- |
| **[Luminous Rabbit](https://github.com/nikita-crt/LuminousRabbit)** | *Yosuga no Sora* (KiriKiri 2) | Sora Summer / Twilight Haruka | `v1.9.25` |
| **[Luminous Rabbits](https://github.com/nikita-crt/LuminousRabbits)** | *Haruka na Sora* (Entis GLS) | Sora Summer / Twilight Haruka | `v0.1.21` |
| **[Luminous Song](https://github.com/nikita-crt/LuminousSong)** | *Saya no Uta* (Nitroplus NPA) | Crimson Song / Saya Mist | `v0.1.21` |
| **[Luminous Milk](https://github.com/nikita-crt/LuminousMilk)** | *Milk inside a bag of milk* (Ren'Py) | Milk Void / Milk Static | `v0.1.17` |
| **[Luminous Prohibited](https://github.com/nikita-crt/LuminousProhibited)** | *euphoria* (YU-RIS v474) | Prohibited Slate / Clinical White | `v0.1.20` |
| **[Luminous Black](https://github.com/nikita-crt/LuminousBlack)** | *Bible Black* (ActiveSoft A98) | Obsidian Gold / Crimson Ritual | `v0.1.22` |
| **[Luminous Agape](https://github.com/nikita-crt/LuminousAgape)** | *Maggot Baits* (YU-RIS v481) | Agape Amber / Amber Parchment | `v0.1.21` |
| **[Luminous Dead](https://github.com/nikita-crt/LuminousDead)** | *Dead Days* (YU-RIS v500) | Dead Ash / Overcast Mist | `v0.1.21` |
| **[You Me and Luminous](https://github.com/nikita-crt/YouMeAndLuminous)** | *You and Me and Her* (Nitroplus NPK3) | Miyuki Rose / Sakura Daylight | `v0.3.7` |
| **[Luminous Muramasa](https://github.com/nikita-crt/LuminousMuramasa)** | *Full Metal Daemon Muramasa* (Nitroplus NPK3) | Forged Crimson / Ivory Washi | `v0.1.22` |
| **[Luminous Clown](https://github.com/nikita-crt/LuminousClown)** | *Gore Screaming Show* (Black Cyc GPK/SPT) | Carnival Crimson / Porcelain Big-Top | `v0.1.21` |
| **[Luminous Hub](https://github.com/nikita-crt/LuminousHub)** | All-in-one PSP `EBOOT.PBP` Updater | Detects PSP, update status & self-update | `v0.1.23` |

---

## License & Credits

MIT License (`LICENSE`). *Dead Days* is © CLOCKUP / MangaGamer. MIT-licensed fan engine/preservation project.
