<p align="center">
  <img src="media/banner.jpg" alt="Parasite Eve II HD Remaster" width="820">
</p>

<p align="center">
  <b>A native PC version of Parasite Eve II, rebuilt from the original PlayStation game and remastered in high definition.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-beta%200.3.6-2ee6d2?style=for-the-badge" alt="beta 0.3.6">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%2F%20Steam%20Deck%20%7C%20macOS%20(experimental)-1f6feb?style=for-the-badge" alt="Windows, Linux / Steam Deck, macOS (experimental)">
  <img src="https://img.shields.io/badge/fan%20project-non%20commercial-555?style=for-the-badge" alt="Fan project, non commercial">
</p>

<p align="center">
  <a href="README.es.md">🇪🇸 Leer en español</a> · <a href="https://faligame.tv/proyectos/parasite-eve-2">🌐 faligame.tv</a>
</p>

> [!WARNING]
> **We will never ask you to paste commands into PowerShell or a terminal.** Fake accounts have posted malware like that in
> our GitHub comments: ignore it and do not run anything. Our downloads are only here on our GitHub and on
> [faligame.tv](https://faligame.tv).

---

## About the project

**Parasite Eve II HD Remaster** brings Square's 2000 survival horror classic to modern PCs, with backgrounds, models,
textures, text and videos in high definition, 60 FPS, widescreen and modern controls.

This repository is the **public home of the project**: news, screenshots, releases and bug reports. It does not contain
source code or any game data.

> 🎮 **Public beta 0.3.6** for Windows and Linux / Steam Deck, plus an experimental macOS version: get it from
> [Releases](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/latest).
> It is free and non-commercial. **The game is not included**: you need your own original discs (USA version).
>
> ⭐ **Star** and 👁️ **Watch** this repository to follow the development.

---

## Screenshots (version 0.3.6)

<table>
  <tr>
    <td align="center" width="33%"><img src="media/v036/01_dryfield_day.jpg" alt="Dryfield by day"><br><b>Dryfield by day</b></td>
    <td align="center" width="33%"><img src="media/v036/02_dryfield_road.jpg" alt="Dryfield, the road"><br><b>Dryfield, the road</b></td>
    <td align="center" width="33%"><img src="media/v036/03_dryfield_night.jpg" alt="Dryfield by night"><br><b>Dryfield by night</b></td>
  </tr>
  <tr>
    <td align="center" width="33%"><img src="media/v036/04_shelter.jpg" alt="Shelter"><br><b>Shelter</b></td>
    <td align="center" width="33%"><img src="media/v036/05_shelter_e49.jpg" alt="Shelter, sector E49"><br><b>Shelter, sector E49</b></td>
    <td align="center" width="33%"><img src="media/v036/06_neo_ark.jpg" alt="Neo Ark"><br><b>Neo Ark</b></td>
  </tr>
</table>

## PlayStation and HD Remaster

<p align="center">Left, the original image. Right, version 0.3.6.</p>

<table>
  <tr>
    <td align="center" width="50%"><img src="media/v036/cmp_01_petrol_pump.jpg" alt="Dryfield gas station"><br><b>Dryfield gas station</b></td>
    <td align="center" width="50%"><img src="media/v036/cmp_02_store.jpg" alt="Dryfield store"><br><b>Dryfield store</b></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="media/v036/cmp_03_weapons.jpg" alt="Weapon wall"><br><b>Weapon wall</b></td>
    <td align="center" width="50%"><img src="media/v036/cmp_04_barrels.jpg" alt="Shelter barrels"><br><b>Shelter barrels</b></td>
  </tr>
</table>

---

## New in 0.3.6

- **New engine**: the same game, saves and options, with about **half the reserved memory** (roughly 2.3 GB instead of
  4.9 GB) and less hitching.
- **60 FPS almost everywhere**: nearly every room that was stuck at 30 now runs at 60.
- **HD backgrounds made again** for most of the game, from the original images: no more smudges or invented stains, and signs that read the
  same from every camera angle.
- **HD frames** for the HUD, menus, inventory, dialogue boxes and shops.
- **Shared item box** (optional): one single box from Dryfield onwards.
- **Many fixes** thanks to your reports, such as the ending with Pierce alive, missing music and widescreen framing.

Full list and known issues in the [release notes](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/tag/v0.3.6).

---

## Requirements

| | |
|---|---|
| **System** | 64-bit Windows, 64-bit Linux (SteamOS included), or macOS 11 or newer (experimental) |
| **Graphics card** | Vulkan 1.1 |
| **Disk space** | About 7.3 GB with the HD pack. Updating the pack temporarily needs about 6 GB more |
| **Game** | Your own two original discs, **USA version**, as .cue/.bin images |

- **Steam Deck and macOS**: players have tried them; we have not been able to test them ourselves. If something fails,
  tell us.
- **Older processors**: it can be slow, as reported with an FX-6350
  ([#113](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/issues/113)).

## How to install

1. Download the version for your system from [Releases](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/latest) and unzip it.
2. Open **PE2Launcher** and choose your two disc images. It checks them against the original discs.
3. Let it download the **HD pack** (about 6 GB). It is encrypted and only opens with your discs.
4. Play.

**Already on 0.1.x?** On Windows, open the launcher: it offers the new version and then the new pack, and keeps your saves
and options. On Linux / Steam Deck, download the new package and open it: it finds your install.

---

## Features

### 🖥️ Image and performance
- **3D scale from x1 to x12** (3840×2880 internal) and output resolutions from 1280×720 to **5120×2880**, with the Steam
  Deck's 1280×800. On cards with little memory the scale limits itself.
- **Stable geometry**: no more wobbling polygons or warping textures.
- **Images per second**: 30, 60, 120 or your monitor's rate. The game logic keeps its original pace and the extra
  images are drawn in between. A few camera angles still run at 30.
- **Widescreen 16:9** (optional), with its own framing for each camera. Menus stay in 4:3 and the HUD can go to the
  corners or stay in its classic place. Ultrawide monitors show the 16:9 image with bars at the sides.
- **FXAA** antialiasing, fullscreen that never changes your monitor's video mode, and an FPS counter you can turn off.
- **Fast loading**: the date and place screens can be skipped with ✕, ○ or START.

### 🎨 HD Remaster
- **HD backgrounds** at 1920×1440. A few, mostly shared rooms, are still smaller.
- **HD 3D models and textures** for Aya, characters and enemies.
- **HD inventory items, menus and text**, with sharp frames at any resolution.
- **HD videos**: the originals can still be chosen in the options.
- **Neo Ark's water** in three styles: Original, HD or Enhanced.

### 🎮 Controls
- **Modern controls on the left stick**: Aya walks where you push, relative to the camera, also in combat with the
  weapon ready.
- **Classic tank controls on the D-pad**. Both work at the same time.
- **Your controller, your buttons**: the menus show the icons of the last device you used: PlayStation, Xbox, Nintendo
  Switch, Steam Deck or keyboard.
- **Keyboard and mouse**: set up inside the game, with a modern scheme (WASD, right click to aim, left click to shoot).

### ⚔️ Modern mode
Optional, and off by default:
- **No-pause combat**: the Parasite Energy wheel slows the fight down instead of stopping it.
- **No-pause item menu** and **quick results** after each battle.
- **Idle breathing**: Aya breathes and blinks while standing still.

### 💾 Saving and single disc
- **Save anywhere** with **L1 + R1 + START** or from the START menu, except in scenes and boss areas.
- **99 save slots**, with a backup copy of each one. Saves from memory cards are copied to the slots.
- **Single disc**: both discs play as one game, with no disc change screen.

### ⚡ Extras
- **Every game mode** from the start: Replay, Bounty, Scavenger and Nightmare (off by default).
- **Shared item box**: what you leave in Aya's car can be taken out of the locker in her motel room. The boxes in
  Akropolis and the shooting range stay separate (off by default).
- **Speed**: hold **L2** to play at x2, x4 or x8.
- **Cheats** (off by default): press again to turn one off.

| Cheat | Buttons |
|---|---|
| Infinite HP | **L3 + ✕** |
| Infinite MP | **L3 + □** |
| Maximum BP | **L3 + △** |
| EXP at 6000 | **L3 + ○** |

### 🌍 Languages
- **English, Spanish, French, German and Italian**, chosen in the game's options. All except English come in the HD pack.
- **Japanese** is also in the list; we are still checking it on the new engine.

### ⚙️ Options
Everything is set in the **Option** screen of the main menu, drawn in the game's own style.

| Section | What you can change |
|---|---|
| **Graphics** | Language, Original or HD mode, resolution, 3D scale, full screen, antialiasing, texture and video filters, scanlines, FPS counter |
| **Enhancements** | HD textures, HD videos, images per second, widescreen, HUD position, water, enemy health |
| **Modern mode** | No-pause combat, wheel speed, no-pause item menu, quick results, idle breathing |
| **Extras** | All modes, cheats, L2 speed, save anywhere, shared item box, keyboard setup |

**Original mode** turns the enhancements off and adds texture and video filters and scanlines.

### 🐞 Bug reports
Press **F8** (or **L1 + R1 + SELECT**) when you see a problem: the game saves a screenshot and the exact place, and opens
a GitHub report already filled in. If the game crashes, it prepares the report too. **Nothing is sent automatically.**

---

## Roadmap

| Status | |
|:---:|---|
| ✅ | Public beta for Windows and Linux / Steam Deck |
| ✅ | New engine: half the reserved memory, less hitching |
| ✅ | 60 FPS in almost the whole game |
| ✅ | HD backgrounds remade from the originals, signs reviewed |
| ✅ | HD models, textures, videos, text and menu frames |
| ✅ | Widescreen, modern controls and modern mode |
| ✅ | Save anywhere, 99 slots, single disc and shared item box |
| ✅ | Tried by players on Steam Deck and Mac |
| 🚧 | The last camera angles still at 30 FPS: underground passages, mine, security room and Dryfield by night |

---

## News

**2026-12-26 — Beta 0.3.6.** New engine, 60 FPS almost everywhere, remade HD backgrounds, HD frames and shared item box.
[Release notes](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/tag/v0.3.6)

**2026-12-20 — Beta 0.1.1.** Smoother battles, a fix for the crash on older NVIDIA cards, redone inventory items and
keyboard setup. [Release notes](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/tag/v0.1.1)

**2026-12-17 — Beta 0.1.0.** First public version. [Release notes](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/tag/v0.1.0)

---

## FAQ

**Is the game included?**
No. You need your own original discs of *Parasite Eve II* (USA version, both discs). No game data is ever distributed.

**Can I use European discs?**
No. The launcher recognises them, but the game can only be installed from the USA version.

**Is this an emulator?**
No. It is a native PC version of the game.

**Will I lose my saves when I update?**
No. Saves and options are kept. It is still a beta, so save often and in different slots.

**How do I report a bug?**
Press **F8** in the game or open an [issue](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/issues/new/choose).

**Is the source code available?**
Not at this time.

---

## Credits

This project stands on the shoulders of these amazing projects and people:

| Project | Author | Used for | License |
|---|---|---|---|
| [PSXRecomp](https://github.com/mstan/psxrecomp) | Matthew Stan | Our engine is derived from its runtime | PolyForm Noncommercial 1.0.0 |
| [Parasite Eve II Decompilation](https://github.com/GabeRealB/parasite-eve-2-decomp) | GabeRealB and contributors | Game file formats, asset extraction tools, symbols and room names | CC0 1.0 |
| PGXP | iCatButler | Original geometry precision technique | — |
| FXAA | Timothy Lottes (NVIDIA) | Original fast approximate antialiasing technique | — |
| [Free Controller & Key Prompts](https://thoseawesomeguys.com/prompts/) | Xelu | Button icons for each controller and the keyboard | CC0 1.0 |
| [PlayStation Specifications (psx-spx)](https://psx-spx.consoledev.net/) | Martin "nocash" Korth and contributors | Hardware and file archive documentation | — |
| [Teko](https://github.com/googlefonts/teko), [Rajdhani](https://github.com/itfoundry/rajdhani), [Barlow](https://github.com/jpt/barlow), [Noto Sans JP](https://github.com/notofonts/noto-cjk) | Indian Type Foundry, Jeremy Tribby, Google and Adobe | Lettering of the Remaster menus | SIL OFL 1.1 |
| [Rubik](https://github.com/googlefonts/rubik), [Saira](https://github.com/Omnibus-Type/Saira), [Zen Kaku Gothic New](https://github.com/googlefonts/zen-kakugothic) | The Rubik, Saira and Zen Kaku Gothic Project Authors | HD text of dialogues and menus | SIL OFL 1.1 |
| [CMU Sans Serif](https://cm-unicode.sourceforge.io/) | Donald Knuth (Computer Modern), Andrey V. Panov (CM-Unicode) | First HD dialogue lettering | SIL OFL 1.1 |
| [Game icon](https://www.steamgriddb.com/) | Ghoulrx (SteamGridDB) | Icon of the game executable | — |
| [gba-recomp](https://github.com/JRickey/gba-recomp) | JRickey | Parts of the audio and colour code, with the author's permission | MIT / Apache-2.0 |

Libraries: [Vulkan](https://www.vulkan.org) (Khronos), [SDL3](https://libsdl.org), [Dear ImGui](https://github.com/ocornut/imgui) (Omar Cornut),
[xxHash](https://github.com/Cyan4973/xxHash) (Yann Collet), [Zstandard](https://github.com/facebook/zstd) (Meta), [Mbed TLS](https://github.com/Mbed-TLS/mbedtls),
[dav1d](https://code.videolan.org/videolan/dav1d) (VideoLAN), [PL_MPEG](https://github.com/phoboslab/pl_mpeg) (Dominic Szablewski), [bcdec](https://github.com/iOrange/bcdec) (Sergii Kudlai),
[stb_image and stb_truetype](https://github.com/nothings/stb) (Sean Barrett), [libchdr](https://github.com/rtissera/libchdr), [zlib](https://zlib.net),
[miniz](https://github.com/richgel999/miniz), [LZMA SDK](https://www.7-zip.org/sdk.html) (Igor Pavlov) and, on macOS, [MoltenVK](https://github.com/KhronosGroup/MoltenVK).

HD Remaster pack and project: **faligame**.

---

## Legal

This is a non-commercial fan project and is not affiliated with, endorsed by or sponsored by Square Enix.
*Parasite Eve*, *Parasite Eve II* and *FINAL FANTASY VII* are trademarks of Square Enix Co., Ltd. All game content belongs to its respective owners.
PlayStation, Xbox, Nintendo Switch and Steam Deck are trademarks of their respective owners.
This repository does not contain, and will never distribute, game files, BIOS files or copyrighted game assets.
