<p align="center">
  <img src="media/banner.jpg" alt="Parasite Eve II HD Remaster" width="820">
</p>

<p align="center">
  <b>A native PC version of Parasite Eve II, rebuilt from the original PlayStation game and remastered in high definition.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-beta%200.1.1-2ee6d2?style=for-the-badge" alt="Status: beta 0.1.1">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%2F%20Steam%20Deck-1f6feb?style=for-the-badge" alt="Platform: Windows, Linux and Steam Deck">
  <img src="https://img.shields.io/badge/fan%20project-non%20commercial-555?style=for-the-badge" alt="Fan project, non commercial">
</p>

<p align="center">
  <a href="README.es.md">🇪🇸 Leer en español</a>
</p>

---

## About the project

**Parasite Eve II HD Remaster** brings Square's 2000 survival horror classic to modern PCs.

It is a **native PC version** of the game, which lets us enhance it from the inside: sharper 3D, stable geometry, high resolution
pre-rendered backgrounds, HD models and a fully remastered texture pack.

This repository is the **public home of the project**: news, screenshots, releases and bug reports. It does not contain
source code or any game data.

> 🎮 **Public beta 0.1.1** for Windows and Linux / Steam Deck: get it from [Releases](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/latest).
> You need your own original discs (USA version).
>
> ⭐ **Star** and 👁️ **Watch** this repository to follow the development.

---

## Screenshots (version 0.1.1)

<table>
  <tr>
    <td><img src="media/screenshots/v011/09_hd_akropolis_lobby.jpg" alt="Akropolis lobby"></td>
    <td><img src="media/screenshots/v011/11_hd_pierce_douglas.jpg" alt="Pierce and Douglas at the garage"></td>
    <td><img src="media/screenshots/v011/12_hd_shelter_e49.jpg" alt="Shelter, sector E49"></td>
  </tr>
  <tr>
    <td><img src="media/screenshots/v011/13_hd_cafeteria_stranger.jpg" alt="Cafeteria with the Odd Stranger"></td>
    <td><img src="media/screenshots/v011/14_hd_dryfield_junkyard.jpg" alt="Dryfield junkyard"></td>
    <td><img src="media/screenshots/v011/15_hd_shelter_depot.jpg" alt="Shelter depot"></td>
  </tr>
</table>

## New in 0.1.1: before and after

<p align="center">Left 0.1.0, right 0.1.1.</p>

<table>
  <tr>
    <td align="center" width="50%"><img src="media/comparisons/v011/01_bridge_door_before_after.jpg" alt="Akropolis bridge door"><br><b>Akropolis bridge door</b></td>
    <td align="center" width="50%"><img src="media/comparisons/v011/08_inventory_items_before_after.jpg" alt="All 121 inventory items, redone"><br><b>All 121 inventory items, redone</b></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="media/comparisons/v011/05_kyle_face_before_after.jpg" alt="Kyle's face, no more seam"><br><b>Kyle's face, no more seam</b></td>
    <td align="center" width="50%"><img src="media/comparisons/v011/03_stranger_texture_before_after.jpg" alt="Stranger eyes, no more boxes"><br><b>Stranger eyes, no more boxes</b></td>
  </tr>
</table>

## Before and after

<table>
  <tr>
    <td align="center"><img src="media/comparisons/01_background.webp" alt="Background: PS1 original vs HD"><br><b>Backgrounds</b></td>
    <td align="center"><img src="media/comparisons/02_characters.webp" alt="Characters: PS1 original vs HD"><br><b>Characters</b></td>
  </tr>
  <tr>
    <td align="center"><img src="media/comparisons/03_menu.webp" alt="Menu: PS1 original vs HD"><br><b>Menus and HUD</b></td>
    <td align="center"><img src="media/comparisons/04_geometry.webp" alt="Geometry: PS1 wobble vs stable geometry"><br><b>Stable geometry</b></td>
  </tr>
</table>

## In-game menus

The Remaster options are drawn with the game's own panels, frames, font and cursor, so they feel like part of the original game.

<table>
  <tr>
    <td align="center"><img src="media/screenshots/10_extra_options.png" alt="Remaster options menu"><br><b>Remaster options</b><br>Inside the game's own <b>Option</b> menu</td>
  </tr>
</table>

## Widescreen

Optional 16:9 mode: the scene fills the whole screen while text boxes and menus stay exactly where they were, and the HUD
goes to the corners of the screen or stays in its 4:3 place.

<table>
  <tr>
    <td><img src="media/screenshots/12_widescreen1.png" alt="Widescreen: MIST armory"></td>
    <td><img src="media/screenshots/13_widescreen2.png" alt="Widescreen"></td>
    <td><img src="media/screenshots/14_widescreen3.png" alt="Widescreen: Dryfield"></td>
  </tr>
</table>

## HD text

<table>
  <tr>
    <td align="center" width="50%"><img src="media/screenshots/15_hdtext_en.png" alt="HD dialogue lettering in English"><br><b>HD dialogue lettering</b></td>
    <td align="center" width="50%"><img src="media/screenshots/16_hdtext_jap.png" alt="HD Japanese menus"><br><b>Japanese menus and item names in HD</b></td>
  </tr>
</table>

---

## Features

### 🖥️ Native PC version
- **Native PC game** for Windows and Linux / Steam Deck, with one engine for all six languages.
- **Vulkan renderer** (a graphics card with **Vulkan 1.1** is required; if yours lacks it, the game and the launcher
  tell you clearly, in your language).
- **High internal resolution**: the 3D scale goes from x1 to **x12** (3840×2880 internal), and the output resolution
  from 1280×720 to **5120×2880**, with presets for the **Steam Deck (1280×800)** and **ultrawide** monitors.
- **Geometry precision**: no more wobbling polygons or warping textures, and precise polygon culling so distant
  characters no longer lose triangles.
- **Depth buffer and crack filling**: 3D models no longer flicker or show seams between their polygons at high
  resolution.
- **60 FPS** (experimental): the game logic still runs at its original 30 FPS, but every 3D polygon gets an
  intermediate frame halfway between two game frames. Characters and enemies move at 60 FPS with no added input lag;
  text, HUD, videos and camera cuts are untouched.
- **FXAA antialiasing** on the game image, leaving text, menus and videos crisp.
- **Widescreen 16:9** (optional): the 4:3 scene is enlarged to fill the screen, trimming a little at the top and
  bottom, and every camera has its own framing so heads and feet stay in view. Text boxes, the pause menu and item
  examination keep their original 4:3 place and size; the HUD goes to the corners or stays in 4:3, as you prefer.
  The 4:3 mode is untouched.
- **Flicker-free fullscreen** that never switches the monitor's video mode.
- **FPS counter** in the top-left corner (target and real frame rate); it can be turned off in Option → Graphics.
- **Fast loading**: rooms and saves load in a fraction of the time, and the date and place screens can be skipped with
  ✕, ○ or START.
- **Bug reports from the game**: press **F8** (or **L1 + R1 + SELECT**) to pause and save a screenshot with the exact
  place in the game, ready to send as a GitHub issue. If the game ever closes, it prepares the report for you.

### 📦 Installer: your discs, your game
- **PE2Launcher** installs the game from **your own discs** (USA version, .cue/.bin): they are checked against the
  original discs and copied into the game folder.
- It downloads the **HD pack**, which is **encrypted and only opens with your discs**. The game itself is not included
  in the download: it comes from your discs.
- It also checks for updates (updating keeps your discs and pack), verifies or repairs the install and uninstalls. It
  remembers where you installed the game, also on a Steam Deck SD card.

### ⚙️ Remaster options
- Inside the game's own **Option** menu, with three tabs: **Graphics**, **Enhancements** and **Extras**, drawn with
  the game's panels, frames and cursor and translated into six languages.
- **Original mode**: the game exactly as it was on PlayStation, with sharp or smooth texture and video filtering and
  optional scanlines. **HD mode**: every enhancement enabled.
- **Graphics**: language, mode, resolution (15 presets, from 720p to 5K), 3D scale (x1 to x12, showing the internal
  size), fullscreen, FXAA and the FPS counter.
- **Enhancements**: HD textures, HD videos, 60 FPS, widescreen and HUD position, the enemy health bar, and the modern
  mode options (no-pause Parasite Energy wheel and item menu, quick battle results).
- **Extras**: every game mode from the start (Replay, Bounty, Scavenger and Nightmare), cheats, L2 speed, save
  anywhere, keyboard setup and save game.
- Options that can be applied on the fly are applied at once; when a change needs a restart, the game **saves it and
  restarts by itself**.

### 🎮 Modern controls
- **Left stick: modern controls.** Aya walks in the direction you push, relative to the camera, as in the
  *Resident Evil* remake. Turns are instant, pushing the stick all the way makes her run, and when the camera cuts
  the direction is kept until you move the stick, so she never spins round on a scene change.
- **D-pad: classic tank controls**, untouched. Both work at the same time, with no setting to choose.
- **Also in combat**: with the weapon ready, the stick moves Aya instantly; release it and the game's own auto-aim
  turns her back to the locked target, ready to shoot.
- **Your controller, your buttons**: the game follows the last controller you use, and menus show its icons by
  physical position: **PlayStation, Xbox, Nintendo Switch, Steam Deck or keyboard**, in HD.
- **Keyboard setup** inside the game, with a **modern scheme** (WASD to move relative to the camera, right click to
  aim, left click to shoot).

### ⚡ Speed and cheats
Inspired by the boosters Square Enix added to its modern re-releases of classics like **FINAL FANTASY VII**. Every
active one stays on screen as an icon in the top-right corner.

<table>
  <tr>
    <td align="center" width="33%"><img src="media/icons/speed_x4.png" alt="Speed" width="80"><br><b>Speed x2, x4 or x8</b><br>Hold <b>L2</b> (speed chosen in Option → Extras)</td>
    <td align="center" width="33%"><img src="media/icons/hp_infinite.png" alt="Infinite HP" width="80"><br><b>Infinite HP</b><br><b>L3 + ✕</b></td>
    <td align="center" width="33%"><img src="media/icons/mp_infinite.png" alt="Infinite MP" width="80"><br><b>Infinite MP</b><br><b>L3 + □</b></td>
  </tr>
</table>

Cheats are off until you set **Cheats** to Yes in Option → Extras. Then **L3 + △** keeps your BP at the maximum and
**L3 + ○** keeps EXP at 6000 to upgrade Aya; press the same buttons again to turn a cheat off.

### 💾 Saving and single disc
- **Save anywhere**: **L1 + R1 + START** (or the **SAVE** row of the START menu) opens the game's own save screen
  wherever you are, outside combat, events and boss rooms, and the save brings you back to that very spot. It can be
  turned off in Option → Extras.
- **99 save slots** instead of memory cards, 15 per page (L2 / R2 to change page). Saving is safer too: if the game
  closes while saving, the previous save is kept, and a backup copy is made.
- **Single-disc experience**: both discs play as one game. When the story moves on to disc 2, or you continue a disc 2
  save, the disc change screen never appears.
- **Exit** in the pause menu takes you back to the main menu, and the title screen has a **Quit game** option.

### 🌍 One game, six languages
- **English, Spanish, French, German, Italian and Japanese**, all in the same game, chosen from Option → Graphics.
- Every language uses the **official text of its own PlayStation release**: dialogues, item and weapon sheets, memory
  card messages and menu labels. The few labels the original localizations left in English were translated as well,
  including the weapon sheet tags (RATE, RANGE…) and the Parasite Energy names.
- **Translated title screen** and the same publisher screen in every language.
- **Coming next**: the Japanese release's own content (item pictures, maps and voices) from your own Japanese discs,
  and Japanese music.

### 🎨 HD Remaster
- **HD pre-rendered backgrounds** at 1440×1080, including the backgrounds streamed in strips during in-game scenes and
  the animated parts of some backgrounds (escalators, the fountain, signs).
- **HD 3D models** for Aya, characters and enemies, with their HD textures.
- **Text boxes, door transitions, screen shakes and the battle start flash stay in HD.** The original game froze the
  screen at 320×240 in all of them; the remaster keeps the full resolution.
- **HD foreground layers** that match the HD backgrounds, with clean edges.
- **Readable text in the backgrounds**: signs, posters and labels that the upscaling had blurred or invented were
  redone so they read as in the original.
- **Remastered textures** for characters, enemies, weapons, HUD, menus and all 121 inventory items.
- **HD text in all six languages**: dialogues, name tags and menus are written in high resolution as the game draws
  them, keeping the game's own layout and colours (white, green selection, red and blue text).
- **HD menu font** and **pixel-exact menu frames** at any resolution.
- **High resolution cinematics**: every FMV frame is replaced by its high resolution version as the game decodes it,
  so the videos keep the game's own audio and timing and can never go out of sync. The original videos are still
  available from the options.

---

## Roadmap

| Status | Feature |
|:---:|---|
| ✅ | **Public beta** for Windows and Linux / Steam Deck (0.1.0 and 0.1.1) |
| ✅ | **PE2Launcher**: installs from your own discs (checked against the originals), downloads the encrypted HD pack tied to your discs, updates |
| ✅ | One engine for all six languages |
| ✅ | **Vulkan renderer**, high resolution rendering (3D scale up to x12, output up to 5K) and geometry precision |
| ✅ | Depth buffer and crack filling (no flickering models) |
| ✅ | Remaster options inside the game's Option menu, with Original and HD modes |
| ✅ | **60 FPS** by polygon interpolation (experimental) |
| ✅ | **Widescreen 16:9** (optional), with menus in 4:3 and the HUD in the corners or in 4:3 |
| ✅ | **Modern controls** on the stick alongside classic controls on the D-pad |
| ✅ | Button prompts for PlayStation, Xbox, Switch, Steam Deck and keyboard; in-game keyboard setup |
| ✅ | **Save anywhere** and 99 save slots |
| ✅ | **Single-disc experience** (no disc change screen) and fast loading |
| ✅ | L2 speed (x2, x4, x8) and cheats (infinite HP and MP, max BP and EXP) |
| ✅ | Enemy health bar and FPS counter |
| ✅ | **Six languages**: English, Spanish, French, German, Italian and Japanese |
| ✅ | HD backgrounds, HD textures, HD models and HD cinematics |
| ✅ | HD text in all six languages |
| ✅ | In-game bug reports (F8) |
| 🚧 | More rooms at 60 FPS (a few still run at 30 FPS) |
| 🚧 | Polishing the HD pack: remaining textures, the Golems' eyes and some provisional models |
| 🔜 | Japanese content from your own Japanese discs (item pictures, maps, voices) and Japanese music |
| 🔜 | macOS build of 0.1.1 (0.1.0 had an experimental one) |

---

## News

**2026-12-20 — Beta 0.1.1: smoother, more HD and many fixes**
- **Smoother**: heavy battles with HD models drop from ~19 ms to ~13 ms per frame. 30 FPS rooms (Akropolis plaza) no
  longer stutter, and rooms with a clipped foreground (e.g. a shelter corridor) now run at 60 FPS.
- **Fixed the startup crash on older NVIDIA cards** (GTX 700/900/1000).
- **FPS counter** (top-left, can be turned off in Option → Graphics) and a clear message if your PC has no Vulkan 1.1.
- **Controllers**: the game follows the last controller you use; new in-game keyboard setup.
- **Steam Deck / Linux**: the launcher remembers your install folder, languages no longer mix, quitting is instant.
- **More HD**: all 121 inventory items redone, missing backgrounds added, Akropolis pieces no longer drop to low
  resolution, correct enemy variants, HD background after the shelter machine scene, HD Akropolis bridge door, round
  Stranger / Brain Stinger eyes, Kyle's face seam fixed.
- **Save anywhere**: blocked in boss rooms, broken saves repair themselves, and it can be turned off.
- **Fixes**: Flare, Neo Ark bridge brightness, good-ending epilogue text, translations, button labels that follow your
  controller, BRUTE / MOSSBACK names, Japanese combat menu.
- **Windows and Linux / Steam Deck**; the macOS version of 0.1.1 will come later.

**2026-12-17 — First public beta (0.1.0)**
- **PE2Launcher** installs the game from your own USA discs and downloads the HD pack, encrypted and tied to your discs.
- Windows and Linux / Steam Deck, plus an experimental macOS build.
- HD backgrounds, textures, FMVs and 3D models; HD text; widescreen and 60 FPS; fast loading, save anywhere and
  modern controls; Remaster options inside the game's Option menu; L2 speed; **F8** to report a glitch.

**2026-11-15 — Smoother with streaming software, HD faces and a round of fixes from the live streams**
- **Smoother performance**, also while streaming or recording: the Vulkan renderer no longer waits for the graphics
  card every frame, the frame pacer no longer burns a CPU core, HD textures are decoded in the background, render
  passes are shared between batches, and more of the game's code now runs natively instead of being interpreted.
  Full-screen videos no longer copy every frame twice, and the audio has a larger safety margin.
- **HD cinematics**: no more back-and-forth flicker on stretches with repeated frames, and in widescreen the videos now
  fill the 16:9 screen too.
- **HD faces**: Aya and Kyle keep their HD faces during and after dialogues, and Aya's blink now has its own HD
  frames. Kyle's whole texture (face, arms and clothes) is now in HD.
- **Models**: glowing eyes of the monsters no longer get cut or flicker, and the black spikes that appeared on monsters
  transforming or fading in and out are gone.
- **Widescreen**: the map (SELECT) stays in 4:3 like the pause menu, the companion's health bar (Kyle) stays in its 4:3
  corner, and the loading screen text is no longer split.
- **HD pack**: HD textures appear right away when entering a room, closing the map no longer leaves SD pieces in the
  room, surveillance monitors keep their original grey, more speaker name tags are in HD, and several backgrounds and
  textures were added or redone.
- The booster shortcuts (SELECT + face buttons) now also work when the game window is not focused.
- **Save anywhere** was tested and confirmed live on stream.

**2026-10-15 — Vulkan, DLSS and FSR, a new Remaster menu and controller prompts**
- **Vulkan renderer**, now the default, with every enhancement of the project: HD pack, widescreen, 60 FPS, HD text
  and videos. It is also lighter on the processor than the OpenGL one.
- **NVIDIA DLSS 4 / DLAA and AMD FSR 3.1**: temporal antialiasing at the 3D scale, or reconstruction from a lower
  resolution in Quality, Balanced, Performance and Ultra modes. The 60 FPS polygon matching now also produces real
  **motion vectors**, so moving characters no longer leave a trail.
- **New Remaster menu** in three tabs (Graphics, Enhancements, Extras) with 15 resolution presets up to 5K, including
  Steam Deck and ultrawide, a 3D scale slider up to x12 that suggests the right value for each mode, and the choice
  of upscaler.
- **Depth buffer and crack filling**: models no longer flicker or show seams at high resolution.
- **Controller prompts**: the menus show the buttons of the controller you are using (PlayStation, Xbox, Switch,
  Steam Deck or keyboard), in HD, and the keyboard can be set up from the menu.
- **Unlock every game mode** from the Extras tab, without finishing the game first.
- **Exit** in the pause menu now returns to the main menu, and the title screen can close the game.
- **Widescreen**: the title screen stays in 4:3 and the attract demo fills the screen with its logo in the corner.
- **Modern controls**: holding the stick across several camera cuts no longer makes Aya turn back and forth.
- **HD pack**: readable text on signs and posters, foreground pieces drawn straight from the HD backgrounds, an HD
  menu font, pixel-exact menu frames, and characters that keep their HD textures after videos, effects and save
  states.
- **Fullscreen** no longer blinks to black when clicking: the game tells the driver not to switch to exclusive mode.
- **Save anywhere**: press **L1 + R1 + START** (or use the Extras tab) and the game opens its own save screen, as if you
  were at a phone; loading that save puts Aya right where you saved.
- In testing: a **Linux / Steam Deck** build that already runs.

**2026-09-17 — Widescreen, HD text in every language and a single launcher**
- **Widescreen 16:9**, as an option in the Remaster menu. The 4:3 scene is enlarged to fill the screen and each
  camera has its own framing, so characters keep their heads and feet in view. The HUD, text boxes, the pause menu,
  item examination and effects stay in their original 4:3 place and size, and the 60 FPS mode keeps working. With the
  option off, the game looks exactly as before.
- **HD lettering finished** in Spanish, French, German and Italian, and now **Japanese**: every character used in
  the dialogues was identified by reading each sentence in context and then checked against the shape of the
  original letter. Letters that could not be confirmed keep a clean upscale instead of risking a wrong kanji. The
  Japanese speaker tags and the menu, shop and item font are in HD as well.
- **Faster "Now Loading"**: those screens now take about 3 seconds instead of 8.
- **Translations completed**: weapon sheet tags (RATE, RANGE…), Parasite Energy names and a few menu labels that
  were still in English, shortened where the original box is small. The help text of Exit now says it closes the game.
- **One launcher**: only `pe2.exe` needs to be opened; the chosen language decides which engine runs, and the
  Japanese engine now lives in its own `engine` folder.
- **HD textures per language**: the pack can hold a version of any image for each language, used for the translated
  title screen, and every region now shows the same publisher screen before the intro.

**2026-09-16 — HD dialogue lettering**
- The letters of the dialogue boxes and the speaker name tags are now drawn in **high resolution**. Each room
  ships its own small letter atlas; the remaster recognizes every letter as the game draws it and replaces it
  with a sharp version drawn from the **CMU Sans Serif** typeface, fitted to the exact size and position of the
  original so the text keeps its layout. The game's own palettes are applied live, so white, green, red and blue
  text and the name tags all keep their colours.
- Each language has its own set, with its accents and punctuation (¡ ¿ ñ é ß ä ö ü « » …), and only the set
  of the language you are playing is used.
- English is finished; Spanish, French, German and Italian are generated and in testing. Japanese comes next.

**2026-09-16 — Modern controls, Japanese engine and a new Remaster menu**
- **Modern controls**: the left stick moves Aya relative to the camera, as in the *Resident Evil* remake, with
  instant turns and running when pushed all the way; on a camera cut the direction is kept until you move the
  stick. The D-pad keeps the classic tank controls, and both work at once. It also works in combat: the stick moves
  Aya with the weapon ready and, when released, the game's auto-aim brings her back onto the target. The animation
  blends when starting to walk, run or lower the weapon were shortened so she responds right away.
- **Japanese engine**: the Japanese release now runs as a second engine with its native menus, item sheets and
  dialogues, and every enhancement of the project (HD pack, cinematics, 60 FPS, single disc, boosters). Choosing
  Japanese in the options menu switches engine automatically; both share one folder and one save card.
- **Remaster menu redone**: language first, translated on the fly while you pick it, new lettering generated from
  the Teko, Rajdhani, Barlow and Noto Sans JP typefaces, PlayStation button glyphs, plain frames, and sounds for
  opening, moving, choosing and saving. The save states menu and the on-screen messages follow the chosen language.

**2026-09-16 — Six languages in one game**
- The project moved to the **US release as its base**, and every other language is imported on top of it: **Spanish,
  French, German, Italian** and **Japanese**, chosen from the Remaster options menu.
- Each language brings the **official text of its own PlayStation release**: the dialogues, with each language's own
  lettering, the item and weapon sheets, the memory card messages and the menu labels. Where the original localizations
  kept some labels in English, they were translated too. A handful of rooms whose dialogue logic differs between
  regions use the US logic with the localized text, so nothing is left untranslated.
- **Japanese dialogues** did not fit on the US disc (kanji lettering is two to three times larger), so the letter
  images are delivered straight into video memory as the game loads each room. Japanese menus and item sheets use a
  different text engine; a dedicated build on the Japanese executable has started.
- Under the hood: the translation engine now scans each loaded module once instead of once per text, which removes the
  stutter on loading screens; and loading a save game with a translated language, which used to freeze on "Now
  loading", is fixed.

**2026-09-15 — Remaster options menu, game boosters, save states and a single disc**
- **Remaster options menu** inside the game, opened from Options in the main menu and drawn with the game's own style:
  Original or HD mode, resolution up to 4K, HD textures and videos, FXAA, scanlines, 60 FPS and window options. The game
  restarts by itself to apply changes that need it.
- **Game boosters** inspired by Square Enix's re-releases such as FINAL FANTASY VII: hold L2 for speed x4, and toggle
  infinite HP, infinite MP, max BP and EXP with SELECT and the face buttons. Active boosters are shown as icons.
- **Save states menu** redesigned with the game's look: 12 slots with a thumbnail and date.
- **Single-disc experience**: the runtime swaps discs by itself before the game asks for it, so the disc change screen
  is gone, also when continuing a disc 2 save or loading a save state.
- **High resolution cinematics**: FMVs are replaced frame by frame by their high resolution versions while the game
  keeps playing its own audio, so they stay perfectly in sync.
- **HD everywhere**: FXAA antialiasing, the black and white battle start flash and boss screen shakes now keep the full
  resolution, and in-game cutscenes stay in sync with faster door and camera loads.

**2026-09-14 — 60 FPS, precise culling, Spanish menus and tools**
- **60 FPS gameplay** (experimental). Forcing the game to run at 60 doubled its speed, so instead the renderer records
  every polygon of each game frame and composes an intermediate frame with the 3D geometry halfway between two frames.
  It matches polygons by texture coordinates, keeps text and UI still, and switches itself off on camera cuts, loads,
  frozen screens and videos. No extra input latency.
- **Precise culling**: distant characters lost triangles because the PlayStation decides visibility on integer
  coordinates. The GTE now keeps sub-pixel precision through the game's own vertex reloads, and every culling decision
  is made with it.
- **Spanish menus and item sheets**: the last English strings (menu labels, ammo and armor sheets) are translated in
  memory and on the fly when read from the disc, so the game files stay untouched.
- **For artists**: the HD pack is now split into *final*, *in progress* and *missing*, files use the disc's own names,
  and the game reloads any PNG the moment it is saved.

---


## FAQ

**Is it available for download?**
Yes, as a public beta for Windows and Linux / Steam Deck: download it from
[Releases](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/releases/latest) and open `PE2Launcher`. The macOS
version of 0.1.1 is not available yet. It's still a beta: save often, in different slots.

**Will I need the original game?**
Yes. You need your own original discs of *Parasite Eve II* (USA version, both discs) as .cue/.bin images. The launcher
checks them and builds the game from them; no game data is ever distributed.

**What do I need to run it?**
A 64-bit Windows or Linux (SteamOS included) and a graphics card with Vulkan 1.1.

**How do I report a bug?**
Press **F8** (or **L1 + R1 + SELECT**) in the game, or open an
[issue](https://github.com/faligame/Parasite-Eve-2-HD-Remaster/issues/new/choose).

**Is this an emulator?**
No. It is a native PC version of the game.

**Is the source code available?**
Not at this time.

---

## Credits

This project stands on the shoulders of these amazing projects and people:

| Project | Author | Used for | License |
|---|---|---|---|
| [PSXRecomp](https://github.com/mstan/psxrecomp) | Matthew Stan | The PlayStation static recompiler and hardware-accurate runtime this port is built on | PolyForm Noncommercial 1.0.0 |
| [Parasite Eve II Decompilation](https://github.com/GabeRealB/parasite-eve-2-decomp) | GabeRealB and contributors | Game file formats, asset extraction tools, symbols and room names | CC0 1.0 |
| [DuckStation](https://github.com/stenzek/duckstation) | Stenzek | Reference for texture replacement naming and MDEC decoding, so DuckStation texture packs work as-is | CC BY-NC-ND 4.0 |
| [Beetle PSX](https://github.com/libretro/beetle-psx-libretro) | libretro, based on Mednafen | Accuracy reference used by PSXRecomp | GPL-2.0 |
| PGXP | iCatButler | Original geometry precision technique | — |
| FXAA | Timothy Lottes (NVIDIA) | Original fast approximate antialiasing technique | — |
| [Free Controller & Key Prompts](https://thoseawesomeguys.com/prompts/) | Xelu | Button icons for each controller and the keyboard | CC0 1.0 |
| [PlayStation Specifications (psx-spx)](https://psx-spx.consoledev.net/) | Martin "nocash" Korth and contributors | Hardware and file archive documentation | — |
| [Teko](https://github.com/googlefonts/teko), [Rajdhani](https://github.com/itfoundry/rajdhani), [Barlow](https://github.com/jpt/barlow), [Noto Sans JP](https://github.com/notofonts/noto-cjk) | Indian Type Foundry, Jeremy Tribby, Google and Adobe | Lettering of the Remaster menus | SIL OFL 1.1 |
| [Rubik](https://github.com/googlefonts/rubik), [Saira](https://github.com/Omnibus-Type/Saira), [Zen Kaku Gothic New](https://github.com/googlefonts/zen-kakugothic) | The Rubik, Saira and Zen Kaku Gothic Project Authors | HD text of dialogues and menus | SIL OFL 1.1 |
| [CMU Sans Serif](https://cm-unicode.sourceforge.io/) | Donald Knuth (Computer Modern), Andrey V. Panov (CM-Unicode) | First HD dialogue lettering | SIL OFL 1.1 |
| Font replacement tool | u/Over_Transition_8907 | Original HD letter idea and glyph reference used to identify the game's letters | — |
| [Game icon](https://www.steamgriddb.com/) | Ghoulrx (SteamGridDB) | Icon of the game executable | — |

Libraries: [Vulkan](https://www.vulkan.org) (Khronos), [SDL3](https://libsdl.org), [xxHash](https://github.com/Cyan4973/xxHash) (Yann Collet),
[stb_image](https://github.com/nothings/stb) (Sean Barrett), [libchdr](https://github.com/rtissera/libchdr) and [zlib](https://zlib.net).

HD Remaster pack and project: **faligame**.

---

## Legal

This is a non-commercial fan project and is not affiliated with, endorsed by or sponsored by Square Enix.
*Parasite Eve*, *Parasite Eve II* and *FINAL FANTASY VII* are trademarks of Square Enix Co., Ltd. All game content belongs to its respective owners.
PlayStation, Xbox, Nintendo Switch and Steam Deck are trademarks of their respective owners.
This repository does not contain, and will never distribute, game files, BIOS files or copyrighted game assets.
