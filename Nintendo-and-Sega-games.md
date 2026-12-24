# Nintendo and Sega games

Pogue 0.8.0 and older don't have this.

Drop a game on Pogue's window, or a folder with many of them, or use **+ Install**, **A console game: its file, disc image or package…**. Pogue tells the consoles apart by what is in the file, not by its name.

| Console | What you can add | The computer needs |
|---|---|---|
| GameCube, Wii | `.iso`, `.gcm`, `.rvz`, `.wia`, `.wbfs`, `.ciso`, `.gcz`, `.wad`, `.dol` | a graphics card with Vulkan or OpenGL |
| Nintendo DS | `.nds` | OpenGL 3.3 |
| Dreamcast | `.gdi`, `.chd`, `.cue`, `.cdi`, `.m3u` | OpenGL 3.3, or better 4.3 |
| Nintendo 64 | `.z64`, `.n64`, `.v64` | Vulkan 1.1 |
| NES, Super NES | `.nes`, `.sfc`, `.smc` | OpenGL 3.3 |
| Game Boy, Game Boy Color, Game Boy Advance | `.gb`, `.gbc`, `.gba` | OpenGL 3.3 |
| Mega Drive, Master System | `.md`, `.gen`, `.bin`, `.sms` | OpenGL 3.3 |

- Games of cartridges and of the Nintendo DS can also be in a `.zip` or `.7z` with one game in it.
- **The game's files stay where they are, and have to stay there.** Pogue never changes them.
- You need no files from a console. Games of the Famicom Disk System, and the few Dreamcast games that need the console's BIOS, can't be played. Nor can games made for the Nintendo DSi alone, or some Super NES games with a chip of their own in the cartridge.

## Options

Select the game and open **Options** in its sidebar. They count from the game's next start, and rarer ones are under **More options**. The ones worth knowing:

| Option | Consoles | What it does |
|---|---|---|
| **Resolution** | GameCube, Wii, Dreamcast, Nintendo DS | Higher is sharper, and more work for the graphics card. **Automatic** suits the display and the graphics card |
| **Widescreen** | GameCube, Wii, Dreamcast | Fills a wide screen. In GameCube and Dreamcast games some things at the edges may be missing or stretched |
| **Wii controller** | Wii | What your controller is to the game: a Wii Remote, one with a Nunchuk, a Classic Controller... **Automatic** goes by the game. The in-game menu changes it too |
| **Real Wii Remotes** | Wii | Looks for them over Bluetooth: press 1 and 2 on them once the game has started |
| **Screens** | Nintendo DS | One above the other, side by side, one large, or a window on each monitor |
| **Picture** | all | Smooth or sharp, and **Scanlines** like an old television on some consoles |
| **Colours** | Game Boy | In the colours a Game Boy Color gives the game, in gray, or in green |
| **Memory card**, **Memory cards** | GameCube, Dreamcast | The game's own, or one shared by all games |

On the Nintendo DS the pen is the mouse, a touch screen, or a controller's right stick with its right trigger.

Every setting is on the runners' wikis: [dolphin-pogue](https://github.com/geoffwoollams/dolphin-pogue/wiki/Settings) (GameCube, Wii), [melonds-pogue](https://github.com/geoffwoollams/melonds-pogue/wiki/Settings) (Nintendo DS), [flycast-pogue](https://github.com/geoffwoollams/flycast-pogue/wiki/Settings) (Dreamcast) and [retro-pogue](https://github.com/geoffwoollams/retro-pogue/wiki/Settings) (the others).

## Controllers and players

Every controller is player 1's at first. For a game where several players share one console, open **Players** in the sidebar and give each controller its player. For players at other computers, see [Playing together](Playing-together).

## Saves

Each console's saves are in `data/` in its folder: see [Runners](Runners#where-they-are-kept). All of them also have **Save State** and **Load State** in the in-game menu. Save in the game itself too: that is what lasts. [Earlier saves](Saves-and-versions#earlier-saves) has copies to go back to.

**Remove…** takes a game out of the library. Its files stay, and its saves are deleted only if you tick that.
