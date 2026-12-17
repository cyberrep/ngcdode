# 📝 Version history

[← Back to start](README.md) · **English** · [Português](CHANGELOG.pt.md) · [Español](CHANGELOG.es.md)

Everything that changed in the **menu** (`BOOT.ISO`), the **NGCD firmware** (loader + MCU) and the **tools** (web page and `generate_usb.py`), newest first.

- [Menu 1.3.2](#-menu-boot---132)
- [Menu 1.3.1](#-menu-boot---131)
- [Menu 1.3](#-menu-boot---13)
- [Menu 1.2](#-menu-boot---12)
- [Menu — 1.1](#-menu--11)
- [Menu — 1.0](#-menu--10)
- [Menu — before 1.0 (0.x versions)](#-menu--before-10-0x-versions)
- [NGCD firmware](#-ngcd-firmware)
- [Tools (page, generate_usb.py)](#-tools-page-generate_usbpy)

---

## 🚀 Menu (BOOT) - 1.3.2

*Filter by game type. The firmware is the same as 1.3.*

- **Filter by type**: in the filter (SELECT), the right column now has **TYPE**, with Official, Conversion, Homebrew and Port (and Demo, Hack and Prototype, if any). You can tick more than one. It only shows up when the card has games of more than one type.
- **Where the type comes from**: the gamelist (`Type=`). If the game is not in the gamelist, the tag in the folder name, like (Homebrew), (Port) or (Conversion). With neither, it counts as Official.
- **About**: shows Menu 1.3.2.

### 🌐 Page and generate_usb.py
- **Type of each game**: the page and generate_usb.py write the type to the card list. Write the card again so the type filter uses the gamelist.
- **Gamelist**: type for all 159 games (114 Official, 26 Conversion, 12 Homebrew, 7 Port), new text for The King of Dragons (Teo Tormo port) and the missing region in 8 games.

### 🧩 Firmware
- **No change**: loader NGCD 14, MCU NGCD 00.15, CPLD 00.03 (the same as 1.3).

---

## 🚀 Menu (BOOT) - 1.3.1

*Fixes in the menu, the page and generate_usb.py. The firmware is the same as 1.3.*

- **Covers: page change**: the previous page no longer shows up with the wrong colors, and the change has no more static. Covers swap two at a time.
- **Covers: Favorites**: after removing a game from Favorites, the next pages no longer show covers from the old list.
- **Menu in Spanish or English**: a large preview video could wipe the language texts. Fixed.
- **About**: shows Menu 1.3.1.

### 🌐 Page and generate_usb.py
- **Everything in .ngcd**: the menu always goes to .ngcd/boot (before, the page could create a .boot folder in the root). Old folders in the root (.boot, .config, .media, .wad, .roms, _BOOT) move to .ngcd when writing. Options always go to .ngcd/config. Only the games and the .WAD stay in the root.
- **generate_usb.py**: the missing_*.txt lists go to .ngcd when the media folder is the card itself.
- **Texts for new games**: Cadillacs and Dinosaurs, Final Fight and Street Fighter II Champion Edition (ports by Teo Tormo).
- **Firmware warning**: install the NGCD firmware only when the SD Loader is already on the official 0.11 firmware (MCU 00.11, CPLD 00.03).

### 🧩 Firmware
- **No change**: loader NGCD 14, MCU NGCD 00.15, CPLD 00.03 (same as 1.3).

---

## 🚀 Menu (BOOT) - 1.3

*Changes to the menu itself (the `BOOT.ISO`). The new loader and MCU are under [Firmware](#-ngcd-firmware).*

- **Single .ngcd folder**: everything the menu uses lives in one folder on the card (.ngcd): menu, options, covers, saves, DIPs, BIOS and WADs. At power-on the menu moves the old folders there by itself. Only the games stay in the root.
- **Saves on the card in .ngcd/saves**: the storage manager and the memory backup write there. The .SAV files in the root move there by themselves.
- **Setup assistant**: the first time (and once for those who update) it picks language, game view, music, sound effects and background. Also in Options > General.
- **Device test in plain language**: one line per topic in green, yellow or red, and what to do. C shows the details.
- **Controller test with both controllers**: numbers 1 and 2 under the controller: 1 lights up white, 2 lights up black.
- **Almost-full card warning**: below 100 MB free, at power-on and in the Device test.
- **SD Loader information**: shows the menu version and the card space in one line (free / total).
- **About**: shows Menu 1.3.

### ⚡ Improvements
- **Safe saving**: options, favorites, recent and statistics are written to a temporary file and swapped only at the end. If power goes out in the middle, the old file stays (needs MCU 00.15).
- **Everything is text**: the buttons at the bottom, the windows and the main screen names are no longer images. Translations live in a separate file, which prepares other languages.
- **Page and generate_usb.py**: write everything to .ngcd and move the card's old folders there.

### 🐛 Bug fixes
- **Saved list on an almost-full card**: was not written (ngcdgames.tmp was left behind) and the menu hitched. Now the menu waits for the SD Loader to finish.
- **Cover, screenshot or video missing from the card**: the menu froze when the list said the file existed and it was not on the card.
- **Free space below 1 GB**: was rounded wrong (204 MB as 0.1 GB). Now it shows in MB.

---

## 🚀 Menu (BOOT) - 1.2

*Changes to the menu itself (the `BOOT.ISO`). The new MCU is under [Firmware](#-ngcd-firmware).*

- **New default cover**: a game with no cover shows a dark panel with a gold line and the game's name or initials (AOF3, KOF98), centered, in every view. The CD on a white background is gone.
- **Jump by letter**: Up/Down go to the previous/next letter in Carousel, Carousel FX, Showcase and Strip; in the List, Left goes back one letter.
- **Showcase and Strip**: the description scrolls by itself when it does not fit (after about 3 seconds).
- **About**: shows Menu 1.2.

### ⚡ Improvements
- **Covers**: next and previous page are instant (the previous and the next page are kept ready).
- **Carousel and Carousel FX**: the center cover and its neighbor are prepared in advance; they change at once when you move.
- **Faster saving**: writes only the file that changed (options, favorites or statistics), not all four every time.
- **Back with B**: leaves the list at once; saving happens on the main screen.
- **Options**: close straight to the main menu.
- **Carousel FX**: without the mirror under the cover.

### 🐛 Bug fixes
- **Reset or error screen when opening Options**: after using the Covers view.
- **Last game thumbnail**: showed a piece of another cover underneath.
- **Covers**: the third page came up scrambled.
- **Carousel**: red border cut on the right side and a black rectangle behind the center cover.
- **Carousel FX**: the game name stayed on screen for a moment while sliding.
- **Update WAD**: once installed, it leaves the card root by itself and goes to the .wad folder (the console no longer blinks green at every power-on).
- **LED**: the colors were swapped.

---

## 🚀 Menu (BOOT) — 1.1

*Changes to the menu itself (the `BOOT.ISO`). The in-game menu (Cheats and DIPs) belongs to the **loader** — see [Firmware](#-firmware-ngcd).*

- 🔄 **"Read the SD again" with a progress bar, like the 3DO.** Opens a pop-up with the bar while it reads the games and ends with the list saved and the count.
- 🗂️ **Saved game list.** The menu keeps the list read from the card (`.config/ngcdgames.ode`) and loads fast next time. **Read on power-on**: Yes, Only if there are new ones, or No.
- 🧪 **Device Test, like the 3DO.** Checks versions, the card and the saved list, and writes a `ngcddiag.txt` to the card.
- ⭐ **Empty Favorites, Recent and Stats** show a pop-up notice instead of opening an empty list.
- Singular count (**"1 game"** instead of "1 games"); loading screen without the static.
- **About** shows **Menu 1.1**.

### 🐛 Bugs fixed
- **0-byte saved list.** If "Read the SD again" was interrupted midway (dead controller battery, power loss, card error), `ngcdgames.ode` was left empty and the menu froze on the next boot. Now the list is written to a temp file and only replaces the real one when complete; an empty or corrupted list is deleted and rebuilt on its own.

### 🌐 Page (index.html)
- The header shows the new versions: **menu 1.1** and **loader NGCD 13** ("On the card" now recognizes loader 13 too).
- The page's **What's new** carries the 1.1 list in all 3 languages.

---

## 🚀 Menu — 1.0

First public release. It brings together everything done in the development versions (0.x), described below, and adds:

- 📊 **Redesigned SD and NVRAM bars.** The name in the menu font with a shadow, a dark track with the used part in colour (blue for SD, yellow for NVRAM) and the free space right-aligned, with tighter letters.
- 🌙 **3DO-style screen saver**: our logo and each console, **one at a time**, moving across the dark screen; every 2 bounces off the edge the image changes. The menu texts and bars no longer show on top.
- 📜 **Long names scroll to the end**: with MCU NGCD 00.12 the menu reads the whole folder name (up to 63 letters; it used to stop at the 25th) and the whole gamelist title (it used to stop at the 31st).
- 💿 **Default cover with rounded corners**, like real covers.
- 🎞️ **Smoother Carousel FX**: covers are read ahead in the direction you are moving, 2 steps ahead.
- **CD drive**: the "Boot from the CD drive" option left the Options; the **CD** box on the main menu already does it.
- 🖼️ **Media for games with long folder names**: covers, screenshots, videos and texts also show when the folder has more than 25 letters (like the Redump names). Before, the menu only found media for folders up to 25 letters. Write the card again with the page or `generate_usb.py`.
- 🔧 **Fixes from the console test**: longer SD and NVRAM bars, with more spaced digits and the unit (G, M, K) a bit to the right; controller test with the standard footer (**HOLD Ⓑ TO EXIT**); SD Loader information starting at the top, with the serial number on one line like the other items; **CONSOLE** tab in the storage manager; screen saver no longer loses pieces while the menu was still loading covers or video.
- **About** shows **Menu 1.00**, the loader firmware, the MCU and the CPLD.

What 1.0 has, in short: 6 display modes (List, Covers, Carousel, Carousel FX, Showcase and Strip), video preview, packed covers and screenshots, favorites, recents and stats, genre and country filter, a sheet for each game in 3 languages, save manager, CD box for the CD drive, BIOS dump, firmware update from the console, 10 tracks, 10 backgrounds and a screen saver.

---

## 🧪 Menu — before 1.0 (0.x versions)

The development versions, newest first.

### 📦 0.70 — Packed covers and sliding Carousel FX

**Packed covers and screenshots**
- 📦 **All covers in a single file** (`.media/covers/cover.pak`, with the 5 sizes of each game) and the screenshots in another (`.media/screenshots/screenshots.pak`). The menu opens the pack once and goes straight to the image, instead of looking for each file in a folder with hundreds of them.
- An image outside the pack, or a card without packs: the menu uses the loose files.
- On the page, *Media → Card*: **Cover and screenshot format: PAK or Individual**. When you switch, the page converts what is already on the card.

**Carousel FX**
- 🎞️ **Covers slide when you move**: each one goes from its place to its neighbour's, turning and changing size.
- **Much faster**: the menu's multiply and divide now use the processor's own instructions (the whole menu got lighter), each cover only changes size and position each frame, and the neighbour's large cover is already in memory.
- The default cover (game without a cover) is turned toward the centre too, with a reflection.
- Fixed: a strip of another cover under the reflection (console only) and the top bar and footer cut on the right.

### 📦 0.63 — Fixes from the console test
- Carousel FX no longer freezes on entry without the 96 covers.
- Showcase and Strip without the stray dots in the description; Strip without half a cover over the default cover.
- Footer buttons closer together, to fit on the TV.

### 📦 0.62 — Carousel FX, Showcase and Strip
- 🖼️ **Three new display modes**: **Carousel FX** (side covers turned toward the centre, as trapezoids, with a floor reflection), **Showcase** (large cover, sheet and the whole description with scrolling) and **Strip** (screenshot and data on top, a row of covers below).
- **Carousel with bigger inner covers** (96, between the outer and the centre one), in a new 16-palette cover.
- Games footer with **C FAV**, **D INFO** and the **SELECT FILTER** button; SELECT or START open the filter.

### 📦 0.59 to 0.61 — Filter, BIOS dump and modular menu
- 🔎 **Filter** by genre and country, with `[ ]`/`[X]` boxes, how many games pass and the **A MARK**, **B OK**, **C CLEAR** buttons.
- 💾 **Dump ROM**: the console copies its own BIOS (512 KB) to `.roms/` (e.g. `frontload_japao.bin`), without duplicates.
- 🧩 **Modular menu**: Options, saves, CD drive, filter and the new modes are only read when they open. The menu's fixed memory gained ~68 KB free.
- The loader shortcuts (A+B+C+D with START/SELECT) no longer leave the menu by accident.
- List with Video: a game without video shows "No video".
- CD timing meter in the list info strip.
- The folder for installed firmwares became `.wad`.

### 📦 0.52 to 0.58 — Card in the ODE standard
- 🗂️ **Everything in the ODE standard**: the menu in `.boot`, media in `.media`, options, favorites, recents, stats and the game list in `.config` (`ngcd*.ode`, text, one option per line), saves in `.saves`.
- **Media outside `BOOT.ISO`**: the menu became small and covers are read straight from the card, by game name.
- **List video without stutter**: read bit by bit, it starts as soon as the first frame arrives.
- **Covers kept in memory** and the neighbours read while the controller is idle.
- **3DO-style top bar**: logo in the middle, SD and NVRAM bars, region flag.
- New options: SD bar, NVRAM bar and Flag (show/hide).
- Carousel with the frame outside the cover and stepped sizes (48, 64, 128).
- The firmware already installed is not rewritten at every power-on.

### 📦 0.31 to 0.45 — New game box and Carousel
- 🎠 **Carousel**: a large 128 × 128 cover in the centre and two on each side.
- **Game info**: over the media or below it; screenshot and video in 4:3.
- **No more lines when loading** cover, screenshot and video: colours are only written while the TV is not drawing.
- The previous image stays in the box until the new one is ready.
- **Screen saver** with both consoles and the logo; region flag at the top.
- Play count in the bottom bar.
- **SD card space** with MCU NGCD 00.12.

### 📦 0.21 to 0.30 — CD box, saves and quiet reading
- 💿 **CD box** on the main screen, with a spinning disc: boots the CD in the drive.
- 💾 **Storage manager**: console and SD card, copy, restore and delete saves; backup of the whole memory.
- 🤫 **Quiet reading**: the card is only read while the TV is not drawing (no snow on the picture).
- **No flicker**: each screen is built behind and shows up whole.
- **Official game names** (Title or Folder).
- Translucent bands on the cover (transparency 0 to 100%), last game thumbnail, About and Thanks.

### 📦 0.1 to 0.20 — The base
- **0.20** — Standard window for questions, progress and result; CD drive, developer mode, Debug DIPs and timing meter.
- **0.17** — 🎵 10 background tracks, with volume and Random; video starting faster.
- **0.15 and 0.16** — Covers mode (grid); accordion Options; Letters for the whole menu.
- **0.10 to 0.14** — 🎬 Video in the list; shiny covers; description with margins and game switching.
- **0.7 to 0.9** — Sounds, 9 screen backgrounds, year/country and star/genre bands; 3 languages and each game's data; 16 main screen layouts; star effect when favoriting.
- **0.4 to 0.6** — ⭐ Favorites, recents and stats; controller test, picture adjustment, accents; console and SD Loader info; covers and screenshots.
- **0.1 to 0.3** — The first version: main screen, game list and the ODE-standard font; the loader loads the menu by itself at power-on; options and saves on the card; loader region, logo and LEDs.

---

## 🧩 NGCD firmware

The firmware comes in a `.WAD` with three parts: the **loader** (the console BIOS patch), the **MCU** (the SD Loader microcontroller program) and the **CPLD**. See the explanation in the [README](README.md#-what-is-in-the-firmware-wad-loader-mcu-and-cpld).

### NGCD 14 + MCU 00.15 (loader NGCD 14 · MCU NGCD 00.15 · CPLD 00.03)

**🎮 Loader NGCD 14**, what changed:
- Looks for the menu in **`.ngcd/boot`** (old cards keep working).
- Per-game DIPs go to **`.ngcd/dips`**.

**⚙️ MCU NGCD 00.15**, what changed:
- Recognizes the menu in `.ngcd/boot`.
- Refreshes the game list after a folder is moved or deleted.
- Swapping one file for another in the same folder is fast (this is what the menu's safe saving uses).

**🧩 CPLD 00.03**: no change (the original).

With the old firmware (loader 13 / MCU 00.14) menu 1.3 works: it moves options, media, ROMs, WADs and saves to `.ngcd`; the menu and the DIPs move to `.ngcd` after you update the firmware.

### NGCD 13 + MCU 00.14 (loader NGCD 13 · MCU NGCD 00.14 · CPLD 00.03)

**⚙️ MCU NGCD 00.14**: what changed in this release:
- **Opens files faster**: it remembers the folder in use and no longer walks the card root for every file. Saving the options and reading covers in a row got lighter, mainly on cards with many games.

**🎮 Loader NGCD 13**: no change in 1.2.

**🧩 CPLD 00.03**: no change (the original).

### NGCD 13 (loader NGCD 13 · MCU NGCD 00.12 · CPLD 00.03)

**🎮 Loader NGCD 13** — what changed in this release:
- **In-game menu**: the loader draws, over the paused game, the menu with **Cheats** (toggle on/off the moment you tick them) and that game's **DIP switches**, using the console's text layer, in the ODE visual style and translated into Portuguese, Spanish and English.
- **DIPs saved per game**: the DIP-switch choices are saved to the `.dips` folder (one file per game, by NGH) and come back on their own next time. Saves silently, only what changed.
- The SD Loader screen shows the version as **NGCD 00.13**.

**⚙️ MCU NGCD 00.12** — **no change in 1.1.** It is our **00.12** from the 1.0 release (the file commands, the *seek* and the SD space; furrtek's version is **00.11**). The MCU 00.12 news is in the **1.0** changelog below.

**🧩 CPLD 00.03** — no change (the original).

### NGCD 00.12 (loader NGCD 12 · MCU NGCD 00.12 · CPLD 00.03)

**⚙️ MCU NGCD 00.12 — our MCU.** We started from furrtek's **00.11** and built **00.12**, which adds:
- 📁 **File commands** for the menu: open, read at any point (*seek*), write, list folders, make folders, delete and rename.
- 📊 **SD card space** (total and free).
- It is what allows media in `.media`, cover packs, options in `.config`, the save manager, the BIOS dump and updates from the menu. Compatible with everything MCU 00.11 did.

**Loader NGCD 12**
- ⏳ **Games show the standard Neo Geo CD loading screen again** when opened from the NGCD menu (as in the original firmware). Only the menu itself loads without it.
- 🎮 **"Quit game" in the in-game menu goes back to the NGCD menu** (the `BOOT.ISO`), no longer to the SD Loader folder list. In safe mode it still stays in the SD Loader menu.
- The SD Loader screen shows the version as **NGCD 00.12**.
- 🚀 **Loads the NGCD menu by itself at power-on**, from the `.boot` folder (or `_BOOT`, on older cards).
- 🛟 **Safe mode**: holding A, B, C or D at power-on goes straight to the original SD Loader menu.
- **Warning screen** when the card has no menu: **A** = SD Loader menu, **C** = update from the root `.WAD`.
- **Quiet reading** on request from the menu (no snow while reading the card).
- LED with the **Off** option.
- Region, boot animation and LEDs chosen in the menu apply from the next game.

---

## 🛠️ Tools (page, generate_usb.py)

### 📅 November 2026 (menu 1.0)
- **Page**: the header shows the menu version (1.0) and the firmware version, with this page and the card lined up.
- **Page — Rename**: 5 naming styles (simple, US, original, compact and full Redump), the list split into matched, confirm version and unmatched, version choice by searching Redump, and the `.bat` never overwrites anything that already exists.
- **Page — Media → Texts**: **Copy** (Yes/No) and **Text language** (the menu one or another). Game texts also in English and Spanish, with the Redump names as aliases.
- **Page — Rename**: each folder says in words what happens to it (found on Redump, with what leaves the name letter by letter; several versions to choose from; not on the list; nothing changes).
- **Page**: warning on the home screen when folders were renamed or added since the last write — the menu only shows their covers after you **Write** again.
- **Page — ODE**: boot and WAD that match the card are already set to **No** (others, **Yes**).
- **Page and `generate_usb.py`**: loose files in `.media` use the folder name cut at 31 letters, the same as the pak and the list (the SD Loader only opens paths up to 59 letters).
- **Page and `generate_usb.py`**: **Cover and screenshot format: PAK or Individual**, converting what is already on the card (`--individual` in the generator).

### 📅 November 2026 (menus 0.52 to 0.63)
- **`generate_usb.py` rebuilt on the page's layout** (`.boot`, `.media`, `.config`) and now **fixes the discs** for the SD Loader: `.chd` (chdman), `.nrg`, `.img` + `.ccd`, `.iso`/`.img`/`.bin` without `.cue`, `.iso` + mp3/ogg/flac (tracks become `.wav`), `.zip`/`.7z`, a game loose in the root and a `.cue` with TABs.
- The page **only copies** the menu and the firmware from the kit folder, and only when they changed; writing again does not rewrite what is already on the card.
- The page copies the menu to `.boot` and warns you when the console still has the old loader.
- 16-palette 96 covers for the Carousel, also created for the covers already on the card.

### 📅 November 2026 (menus 0.6 to 0.30)
- **Web page** that writes the whole card: Step by step, How to use, Manual, What's new, Rename folders, Find the game (for a game without a cover), warnings for names longer than 25 letters and for more than 200 games, listen to the menu music.
- **`generate_usb.py`**: covers, screenshots, videos and game texts, with a step-by-step wizard.
