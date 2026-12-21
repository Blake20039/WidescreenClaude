# WidescreenClaude

Widescreen and super-ultrawide fixes for older PC games, made with Claude (Anthropic) in Claude Code.

Each fix is built and tested on a **7680x2160 (32:9)** monitor and also checked at common resolutions such as 1920x1080 and 3440x1440. The goal is the same for every game: fill the whole screen with the correct field of view, with no stretching and no black bars, while menus and text keep their shape.

**Downloads, features and changes for each fix are on the [Releases](https://github.com/Blake20039/WidescreenClaude/releases) page.**

---

## Fixes

| Game | Folder | Status |
|------|--------|--------|
| Rayman Raving Rabbids (Steam) | [`Rayman Raving Rabbids Widescreen Fix`](Rayman%20Raving%20Rabbids%20Widescreen%20Fix/) | Released |
| Bad Day L.A. | *coming soon* | Planned |
| No One Lives Forever 2 | *coming soon* | Planned |

More games will be added over time.

---

## Installing a fix

1. Download the fix's zip from [Releases](https://github.com/Blake20039/WidescreenClaude/releases) and extract it.
2. Open `Drag into game folder` and copy everything inside it next to the game's executable.
3. Start the game as usual.

- Every fix comes with an uninstaller that removes only its own files.
- Each fix has its own `README.txt` with settings and known limits.
- Fixes are made for the versions named in the table. Other releases of the same game may not work.

## Building from source

Source code for each fix is in its `Source code` folder. Most fixes are 32-bit DLLs built with **Visual Studio 2022 Build Tools**. Open an x86 developer command prompt in that folder and run `build.bat`.

## Reporting problems

Open an issue with:
- the game and where you got it (Steam, GOG, disc)
- your resolution and aspect ratio
- what you see, with a screenshot if you can

## Credits

- Made with Claude (Anthropic) in Claude Code
- All games belong to their respective owners. This repository contains only fix files, no game files.
