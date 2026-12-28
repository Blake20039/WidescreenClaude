# WidescreenClaude

Widescreen and super-ultrawide fixes for older PC games, made with Claude (Anthropic) in Claude Code.

Each fix is built and tested on a **7680x2160 (32:9)** monitor and also checked at common resolutions such as 1920x1080 and 3440x1440. The goal is the same for every game: fill the whole screen with the correct field of view, with no stretching and no black bars, while menus and text keep their shape.

**Downloads, features and changes for each fix are on the [Releases](https://github.com/Blake20039/WidescreenClaude/releases) page.**

Some of the fixes are also on PCGamingWiki: [one_nut's profile](https://community.pcgamingwiki.com/profile/13816-one_nut/).

---

## Fixes

| Game | Download | Status |
|------|----------|--------|
| Bad Day L.A. (PC v1.1.0) | [badday-v1.0](https://github.com/Blake20039/WidescreenClaude/releases/tag/badday-v1.0) | Released |
| No One Lives Forever 2 (PC v1.3 + NOLF2 Modernizer Beta 2) | [nolf2-v1.0](https://github.com/Blake20039/WidescreenClaude/releases/tag/nolf2-v1.0) | Released |
| Rayman Raving Rabbids (Steam, GOG) | [rayman-v1.0](https://github.com/Blake20039/WidescreenClaude/releases/tag/rayman-v1.0) | Released |
| Thrillville: Off the Rails (Steam, GOG) | [thrillville-v1.0](https://github.com/Blake20039/WidescreenClaude/releases/tag/thrillville-v1.0) | Released |
| Madagascar (PC, 2005) | [madagascar-v1.0](https://github.com/Blake20039/WidescreenClaude/releases/tag/madagascar-v1.0) | Released |
| Legacy of Kain: Soul Reaver (Steam) | [soulreaver-v1.0](https://github.com/Blake20039/WidescreenClaude/releases/tag/soulreaver-v1.0) | Released |
| Family Guy: Back to the Multiverse (Steam) | [familyguy-v1.0](https://github.com/Blake20039/WidescreenClaude/releases/tag/familyguy-v1.0) | Released |
| Impossible Creatures (Steam) | [impossiblecreatures-v1.1](https://github.com/Blake20039/WidescreenClaude/releases/tag/impossiblecreatures-v1.1) | Released |
| The Lord of the Rings: War in the North – Legacy Edition (Steam) | [warinthenorth-v1.0](https://github.com/Blake20039/WidescreenClaude/releases/tag/warinthenorth-v1.0) | Released |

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

Source code for each fix is in the `Source code` folder inside its release zip. Most fixes are 32-bit DLLs built with **Visual Studio 2022 Build Tools**. Open an x86 developer command prompt in that folder and run `build.bat`.

## Reporting problems

Open an issue with:
- the game and where you got it (Steam, GOG, disc)
- your resolution and aspect ratio
- what you see, with a screenshot if you can

## Credits

- Made with Claude (Anthropic) in Claude Code
- Some fixes include third-party tools such as [dgVoodoo2](http://dege.freeweb.hu/) and [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader); each fix's README credits them.
- All games belong to their respective owners. This repository contains only fix files, no game files.
