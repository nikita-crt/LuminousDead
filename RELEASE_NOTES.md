## v0.1.28

- **Real YU-RIS choice branching via `ysl.ybn` (`tools/ystb_compile.py`, `tools/build_dead_data.py`):** parses `YSLB` label tables inside `bn.ypf` so all 9 `ES.SEL.SET` / `ES.SEL.GO` choices emit real `OP_IF ChkSelect(k)` branches, inline `OP_JUMP` skips (`GOTO` op=42), and cross-file `OP_CHANGE` targets (`0` invalid jumps across all 210 scenarios). Also preserves voice cues when `known_voices` is empty during script rebuilds.
- **Native `OP_SHAKE` engine support + bytecode FX (`src/vn_engine.hpp`, `src/vn_vm.cpp`, `src/vn_render.cpp`, `tools/ystb_compile.py`):** wired decaying deferred-clock `OP_SHAKE = 33` into the C++ VM/renderer and compiled `es.SP.QX/QY.SET` -> `OP_SHAKE` (94 shakes), `es.SP.X/Y.SET` -> `OP_CAMERA` (1,389 cameras), and `es.SP.Z.SET` -> `OP_ZOOM` (2,868 zooms).
- **Converter sprite width cap (`tools/build_dead_data.py`):** `resize_char()` now scales by `min(272/h, 480/w)` so wide sprites never exceed PSP GU bounds.
- **Authentic em-dash rendering (`src/vn_engine.cpp`):** `to_ascii_safe()` now preserves `U+2014` (`—`) and `U+2015` (`―`) as UTF-8 em-dashes.
- **Upgrade tip:** Update **`EBOOT.PBP`** and run **Rebuild Scripts** in Luminous Hub (`v0.2.5+`) to apply real choices, shakes, camera pans, and preserved voices.

---

## v0.1.27

- **Deferred FX clocks & responsive transitions (`src/vn_engine.cpp`, `src/vn_vm.cpp`, `src/vn_render.cpp`):** defers `bg_fade`, `flash`, `camera`, `zoom`, `shake`, `char_fade`, `move_char`, and `trans_start` until the first rendered frame (`-1.f`/`-2.f`) so Memory Stick I/O never eats animations; pauses typewriter/Auto Mode during active transitions and lets Confirm (`X`) finish transitions immediately without skipping unread dialogue.
- **`SoftText` VRAM halving & `wrap_px` LRU cache (`src/soft_ui.hpp`, `src/soft_ui.cpp`):** renders pure-white glyph textures once and tints via hardware `SDL_SetTextureColorMod`/`AlphaMod` (cuts outlined/shadowed dialogue VRAM in half and stops fading alpha from thrashing cache), lowers PSP glyph cap to `48`, and caches the last 16 `wrap_px()` layouts to eliminate per-frame `TTF_SizeUTF8()` storms on 333 MHz MIPS.
- **Reduced Memory Stick FAT32 wear (`src/vn_vm.cpp`, `src/vn_render.cpp`):** raised periodic autosave interval from every `10` to every `25` lines (scenario transitions, choices, and pause/exit still save immediately).
- No script rebuild required — just update **`EBOOT.PBP`** (via Luminous Hub or GitHub Releases).
- Synced `kVersion` and `APP_VERSION` to **`0.1.27`**.

---

## v0.1.26

- **Instant memory-only Save/Load replay (`src/vn_engine.hpp`, `src/vn_saves.cpp`):** rewritten `load_state_file()` replays `0..saved.pc` in RAM with zero intermediate Memory Stick I/O, saves/restores `C <last_select>` (backward-compatible) for `OP_IF`/`OP_JUMP`, clears sprites on `OP_BLACKOUT`, and restores camera, `OP_ZOOM` (`29`), and tone state.
- No script rebuild required — just update **`EBOOT.PBP`** (via Luminous Hub or GitHub Releases).
- Synced `kVersion` and `APP_VERSION` to **`0.1.26`**.

---

## v0.1.25

- **Fixed `char_slot_key()` character collisions (`src/vn_engine.cpp`):** parses YU-RIS `st_*` character identifiers cleanly (`st_man` vs `st_mao`, `st_air` vs `st_ano`, `st_jip` vs `st_jur`) so distinct characters no longer overwrite each other on stage.
- **PSP GU safety (`src/vn_engine.cpp`):** added `clamp_char_surface()` width guard (`<= 480 px`) and `std::stable_sort` for deterministic sprite Z-order.
- No script rebuild required — just update **`EBOOT.PBP`** (via Luminous Hub or GitHub Releases).
- Synced `kVersion` and `APP_VERSION` to **`0.1.25`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.24

- **Setup Launcher reliability & Windows/Linux polish (`tools/setup_gui.py`, `tools/setup_base.py`):**
  - Fixed Python 3 `NameError` closure bug in conversion error dialogs.
  - Fixed **Play on PC** inside Linux AppImages (auto-injects bundled `usr/lib/player` into `LD_LIBRARY_PATH`) and Windows `pc_bin` DLL lookup, plus checks for `data/scripts` before launch.
  - Enabled **Windows HiDPI awareness** (`SetProcessDpiAwareness`), safe Windows PSP drive detection (`GetLogicalDrives` + `GetDriveTypeW` + `SetErrorMode`, zero "No Disk" popups), silent `CREATE_NO_WINDOW` `ffmpeg` calls, window icon (`iconphoto`), cross-platform fonts (`Segoe UI` / `Noto Sans`), remembered source/output folders, and `--version` CLI flag.
- Fixed `tests/test_ystb_compile.py` em-dash (`—`) assertion so CI compiler unit tests pass cleanly.
- Synced `kVersion` and `APP_VERSION` to **`0.1.24`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.23

- **Performance optimization (`src/vn_engine.cpp`):** added early-return in `VnEngine::set_char()` when the same sprite is already active at the slot (eliminating redundant `IMG_Load()`, RGBA conversion, CPU pixel scans, and VRAM uploads) plus in-memory `s_bottom_pad_cache` per sprite stem.
- Synced `kVersion` and `APP_VERSION` to **`0.1.23`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.22

- **Fixed long-paragraph truncation & unbroken token overflow:** `SoftText::wrap_px()` now breaks long unbroken tokens safely (UTF-8), and the `Original` textbox wraps once before sizing, raises the line cap to `7`, and auto-expands height cleanly.
- Synced `kVersion` and `APP_VERSION` to **`0.1.22`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.21

- **Fixed eyelid mask dome artifact:** excluded YU-RIS transparent curved overlay masks (`cg/tip/xxx*`, such as `tip/xxx01` and `tip/xxx02`) from opaque BG extraction and `OP_CG` compilation in `build_dead_data.py` and `ystb_compile.py`.
- **Added `OP_ZOOM` & `OP_FADE_IN`:** mapped `es.SP.Z.SET` → smooth clamped `OP_ZOOM` (`100%–160%`, baseline `z=200`) and `MAC.FIN` → `OP_FADE_IN` in the VM and renderer.
- **Added `Screen Mode` (`Original 16:10` / `Cropped` / `Stretched`):** new setting in `Settings → Display` (persisted as `aspect_mode` in `ui.cfg`, default **`Original 16:10`** = `435×272` centered pillarbox matching native `1152×720` PC proportions).
- Synced `kVersion` and `APP_VERSION` to `0.1.21`.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.20

- **Restored all 9 real interactive choices** (`ES.SEL.SET` / `ES.SEL.GO`) across `yst00206`–`yst00295`, emitting `OP_ADD_SELECT` / `OP_START_SELECT` so branching routes work properly.
- **Fixed spoiler-free speaker parsing** (`DisplayName／InternalName:dialogue` → displays only the PC display name such as `???`, `Fashion Disaster`, `Big Tits`, `Sketchy Bastard`, `Teru` without leaking internal names).
- **Authentic *Dead Days* PC textbox & cursor (`Original` style):** replaced the heavy full-width dark bottom strip with frameless floating white outlined text + tight dark halo glow behind each line, and replaced the inherited *Totono* horizontal bars with the **glowing cyan ring (`◯`)** advance cursor.
- **Camera & typography:** mapped `MAC.BG.CMXYZ` → `OP_CAMERA` and preserved native UTF-8 `em-dash` (`—`) across `136` dialogue lines.
- **UI & version sync:** synced `kVersion` (`0.1.8` → `0.1.20`) and `APP_VERSION` (`0.1.20`), and fixed `Optional Add-Ons` scene count (`453` → **`210 Scenes`**).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.19

- Fixed Windows self-updater asset lookup to download and extract `<Game>-Windows-and-PSP.zip` (replacing `<Game>Setup.exe` + `EBOOT.PBP` in place and relaunching automatically).
- Synced launcher `APP_VERSION` to `0.1.19`.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.18

- Customized **Backlog** overlay palette (dark pine/emerald & light `Overcast Mist`), replacing the inherited `euphoria` blue.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.17

- Windows Setup launcher now self-updates in place (downloads `.exe.new`, swaps via `.bat`, and relaunches automatically instead of downloading side-by-side or opening GitHub).
- Synced launcher `APP_VERSION` to `0.1.17`.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.16

- Replaced the inherited `Clinical White` light theme with **`Overcast Mist`** (*Rainy pine & frost*).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.15

- Included `cg/tip/` (`622` chat-bubble screen frames and tip overlays, e.g., `cg/tip/チャット画面/106_001.png`..) in `build_dead_data.py` so Dead Days' in-game chat screens convert and display cleanly on PSP/PC.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.14

- Updated the **Original** textbox style to match the real **Dead Days PC** release: full-width (`480px`) frameless smoky-black strip with soft top gradient fade, no colored border, frameless outlined speaker name, and crisp white outlined dialogue text.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.13

- Added a `<= 320 KB` file-size guard before `Mix_LoadWAV()` in `play_se()` and `play_env_se()` to prevent PSP stalls and memory spikes from the 6 oversized SE files (`351–562 KB`) in `Dead Days` (`se.ypf`).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.12

- Fixed the 1-frame Auto Mode text flicker when advancing to the next line.
- Added **`Auto: Wait for Voice`** option in Settings (`Display, Fonts & Audio`).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.11

- Fixed `Display Font` override so dialogue fonts work independently of `GUI Font`.
- Dynamic `line_h` scaling and auto-sized choice hint pill for `480×272` PSP fit.
- Customized choice selector palette (emerald / pine).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

# Luminous Prohibited Release Notes

## v0.1.3

### Improved
- **Custom Music & SFX player:** replaced the inherited summer landscape with a bespoke themed deck, horizon, orb glow, status pill, and footer for this port.
- **Right-aligned XMB `PIC1.PNG`:** moved all title text, divider, and bunny art to the right so the PSP XMB game icon never covers them.
- **Authentic `PC Original` text box:** replaced *Yosuga no Sora*'s sky-blue strip with a game-accurate **stark clinical steel-white** dialogue box (selectable under **Display & Fonts → Style → PC Original**).
- **Custom theme pair:** replaced *Sora Summer* with **Prohibited Slate / Clinical White** themes and matching live backgrounds.

---

## v0.1.2

### Improved
- **Dynamic word-wrapping choice cards**: synced Milk's auto-wrapping `render_choices()` layout (preserving each game's signature dark palette).
- **Exact choice save/load**: saving right on a decision (`OP_START_SELECT`) now restores the exact choice menu and flags on reload.
- **UTF-8 / Latin-1 polish**: synced `utf8_snap_len()` typewriter clipping and printable Latin-1 support across all 6 Luminous engines.
- **Theme-matched backlog & comment cleanup**: matched backlog cards to each game's palette and cleaned up legacy template comments.

---

## v0.1.1

### Fixed
- **Leftover Saya no Uta references**: updated `start()` prologue ID (`sy00_00` → `yst00140`), `character_dialogue_color()` cast (*Nemu, Kanae, Rin, Rika, Natsuki, Keisuke*), `main.cpp` archive/status copy (`.ypf`), and `BoxColorId::Midnight` label (`Prohibited Slate`).
- **Status pill truncation**: long scenario IDs no longer overflow the top-right status pill.

---

## v0.1.0

First public release of **Luminous Prohibited** — bring your legal PC copy of *euphoria* (YU-RIS `YPF v474`) to **PSP**, **PPSSPP**, **Windows**, and **Linux** with zero copyrighted assets included.

### Added

- **100% pure-Python YU-RIS `YPF v474` / `YSTB` pipeline (`ypf_extract.py`, `ystb_compile.py`, `build_euphoria_data.py`):**
  - Parses all 6 `.ypf` archives (`bn.ypf`, `sn.ypf`, `se.ypf`, `cg.ypf`, `cgsys.ypf`, `vo.ypf`) cleanly and builds a **`~1.1 GB`** PSP/PC pack in **~80 seconds** (zero Mono, zero `ffmpeg`).
  - Compiles all **453 story scenes** (**`34,098` English lines**), `1,749` BGs/Event CGs, `765` flush-bottom RGBA sprites, `21` BGM + `211` SFX `.ogg`, `835` BGM cues (`bgm01..14 -> m01..14`), and `9,446` voices in `voice.pak` (`9,929` voiced cues).
- **Prohibited Slate aesthetic & unified *Luminous Series* XMB art:**
  - Deep obsidian & electric ice-cyan UI, matching text box, choice cards, `Log` pill, `PIC1.PNG` (`480×272`), and `ICON0.PNG` (`144×80`).
  - 3-column Route Flowchart (*Common*, *Heroines*, *Finale* — all `12 / 12` nodes verified).
- **GUI installers for Windows & Linux:**
  - **`LuminousProhibited-Windows-and-PSP.zip`**: `LuminousProhibitedSetup.exe`, `LuminousProhibited.exe` PC player, and PSP `EBOOT.PBP`.
  - **`LuminousProhibitedSetup-x86_64.AppImage`**: self-contained Linux GUI installer + PC player **+ bundled `EBOOT.PBP`** inside `usr/bin/EBOOT.PBP`.
  - Hardened `resolve_install_target()` so a drive labeled `PSP` is never mistaken for the inner `PSP/GAME/` directory.
- **Engine stability:**
  - Includes the `SDL_mutex` voice-thread safety fix, exact `kTotalScriptLines = 34098`, and exact save/load dialogue & flag restoration.
  - Verified full 453-scene headless QA: `SC_OK=453/453`, `FLOW_FAIL=0`, `ADV=34,002`, `VOICED=9,929`, `SAVE_LOAD=1`.
