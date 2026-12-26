# Xbox games

This needs Pogue 0.9.0 or later.

Pogue plays games for the original Xbox and the Xbox 360. Both need a graphics card with Vulkan, and nothing from a console: no BIOS and no system files.

What plays them, [xbox-pogue](https://github.com/geoffwoollams/xbox-pogue/wiki) and [xenia-pogue](https://github.com/geoffwoollams/xenia-pogue/wiki), is downloaded by Pogue itself.

## Your first game

1. Start Pogue and wait for **Xbox games** on the download card, if it is still there.
2. Drop the game on Pogue's window, or use **+ Install**.
3. Select it and click **▶  Play**.
4. To stop, press **View** and **B** together (or **Shift+Esc**) and choose **Quit Game**.

Everything that is the same for all consoles is on [Console games](Console-games).

## Adding a game

Drop it on Pogue's window: a disc image, a game's folder, or a folder with many of them. Or use **+ Install**:

- **A console game: its file, disc image or package…**
- **Console games: a folder with one or more…**

| Console | What you can add |
|---|---|
| Xbox | a disc image (`.iso`, `.xiso`, `.cci` or `.chd`), or a game's folder with `default.xbe` in it |
| Xbox 360 | a disc image (`.iso`), a game's folder with `default.xex` in it, or a Games on Demand or Xbox Live Arcade package |

- Pogue tells the two consoles apart by what is on the disc, not by the file's name, so a folder can have games for both.
- **The game's files stay where they are, and have to stay there.** Pogue never changes them.
- Xbox 360 packages often have no extension, and a folder beside them that ends in `.data`. Keep the two together, and drop the file.
- **Games on several discs** (Xbox 360): drop all of them, together or one by one. They become one game in the library, and the disc changes by itself when the game asks for it. If it asks for one you haven't added, Pogue says so: drop it on Pogue.

## Options

Select the game and open **Options** in its sidebar. They count from the game's next start.

| Option | Consoles | What it does |
|---|---|---|
| **Start in a window** | both | Instead of full screen. **F11** switches while playing |
| **Resolution** | both | Higher is sharper, and more work for the graphics card. Try **1x** if a game is slow or something looks wrong |
| **Widescreen** | Xbox | Tells the game that the television is wide. Some games fill the screen then, and others stay as they are or look stretched |
| **Faster loading** | Xbox | Reads the disc faster than the console could. A few games have trouble with it |
| **Sharper textures** | Xbox 360 | Roads, floors and walls stay sharp into the distance |
| **Unlock full arcade games** | Xbox 360 | For arcade games that start as a trial. On unless you untick it |
| **Show the frame rate** | both | In the top left corner |
| **Controller vibration** | both | On unless you untick it |

### Patches

Some games have patches made by their players: more frames a second, a wide picture, no motion blur. Those that fit your edition of the game are listed below its options. All are off until you tick them, and a patch can have side effects, so turn it off again if the game misbehaves.

For the original Xbox you can add patches and cheats of your own, in `~/.local/share/pogue/xbox/data/patches/`. The [xbox-pogue wiki](https://github.com/geoffwoollams/xbox-pogue/wiki/Settings) says how.

## Controllers and players

Every controller is player 1's at first. For a game where several players share one console, open **Players** in the sidebar and give each controller its player. This counts for every game of that console.

To play System Link with others, at one computer or several, see [Playing together](Playing-together).

## Saves

| Console | Where they are |
|---|---|
| Xbox | `~/.local/share/pogue/xbox/data/hdd/` (the console's hard disk), and saved states in `states/` beside it |
| Xbox 360 | `~/.local/share/pogue/xbox360/data/content/` |

Original Xbox games also have **Save State** and **Load State** in the [in-game menu](Controllers-and-the-in-game-menu#the-in-game-menu), so you can save anywhere.

**Remove…** takes a game out of the library. Its files stay, and its saves are deleted only if you tick that.

## If something goes wrong

- **A game is slow**: set **Resolution** to **1x**, and see [Troubleshooting](Troubleshooting#slow-console-games).
- **It stutters at first**: new effects are made ready the first time they are drawn. It gets better as you play.
- **"no game was found on this disc"** or **"this disc image is damaged or incomplete"**: the image isn't whole. Make it again from your disc.

More: [xbox-pogue's troubleshooting](https://github.com/geoffwoollams/xbox-pogue/wiki/Troubleshooting) and [xenia-pogue's](https://github.com/geoffwoollams/xenia-pogue/wiki/Troubleshooting).

Games on a disc or in a file can go in a [.pogue bundle](Standalone-games-and-pogue-files), and be sent to a player you [invite to play](Playing-together#playing-nearby). They can't be exported as standalone.
