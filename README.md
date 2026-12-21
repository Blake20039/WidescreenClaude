# WidescreenClaude

Widescreen and super-ultrawide fixes for older PC games, made with Claude (Anthropic) in Claude Code.

Each fix is built and tested on a **7680x2160 (32:9)** monitor and also checked at common resolutions such as 1920x1080 and 3440x1440. The goal is the same for every game: fill the whole screen with the correct field of view, with no stretching and no black bars, while menus and text keep their shape.

---

## Fixes

| Game | Folder | Status |
|------|--------|--------|
| Rayman Raving Rabbids (Steam) | [`Rayman Raving Rabbids Widescreen Fix`](Rayman%20Raving%20Rabbids%20Widescreen%20Fix/) | Released |
| Bad Day L.A. | *coming soon* | Planned |
| No One Lives Forever 2 | *coming soon* | Planned |

More games will be added over time.

---

## Rayman Raving Rabbids

A `d3d9.dll` proxy. No game files are replaced and saves are not touched.

**Features**
- Correct field of view at any aspect ratio, with scenery drawn out to the screen edges
- Menus, text and dialogs keep their shape and size; menu backdrop and pause screen cover the whole screen
- Display mode choice: Windowed, Fullscreen or Borderless, with every resolution your monitor supports
- New **Options > Controls > Key Bindings** screen (two keys per action, mouse buttons supported)
- Minigame instructions always fit in their panel, drawn slightly bolder for readability
- Repairs a settings fault that can leave the picture almost black and the mouse dead
- Frame rate limited to your monitor's refresh rate

**Install**
1. Open `Drag into game folder`.
2. Copy everything inside it into your Rayman Raving Rabbids folder (the one with `CheckApplication.exe`).
3. Start the game as usual and click **Play**.

**Uninstall:** close the game and run `RRRWidescreen_Uninstall.bat` in the game folder.

Settings are in `RRRWidescreen.ini`. See the fix's own `README.txt` for the full list of options and known limits.

---

## General install notes

- Every fix comes with a `Drag into game folder` folder: copy its contents next to the game's executable.
- Every fix comes with an uninstaller that removes only its own files.
- Source code for each fix is in its `Source code` folder, with a `build.bat`.
- Fixes are made for the versions named in the table. Other releases of the same game may not work.

## Building from source

Most fixes are 32-bit DLLs built with **Visual Studio 2022 Build Tools**. Open an x86 developer command prompt in the fix's `Source code` folder and run `build.bat`.

## Reporting problems

Open an issue with:
- the game and where you got it (Steam, GOG, disc)
- your resolution and aspect ratio
- what you see, with a screenshot if you can

## Credits

- Made with Claude (Anthropic) in Claude Code
- All games belong to their respective owners. This repository contains only fix files, no game files.
