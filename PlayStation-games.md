# PlayStation games

This needs Pogue 0.9.0 or later.

Pogue plays games for the PlayStation, PlayStation 2, PlayStation 3 and [PSP](PSP-games). What plays them is downloaded by Pogue itself.

| Console | You bring | The computer needs |
|---|---|---|
| PlayStation | the game | nearly any computer |
| PlayStation 2 | the game, and [the BIOS of a PlayStation 2](#the-playstation-2-bios) | Vulkan 1.1 or OpenGL 3.3 |
| PlayStation 3 | the game | Vulkan 1.2 or OpenGL 4.3, and a processor with about six fast cores |
| PSP | the game | OpenGL 3.3, which nearly any computer has |

## Your first game

1. Start Pogue and wait for **PlayStation games** on the download card, if it is still there. For the PlayStation 2, add [your BIOS](#the-playstation-2-bios) too.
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
| PlayStation | `.cue` with its `.bin` files, `.bin`, `.img`, `.chd`, `.pbp` |
| PlayStation 2 | `.iso`, `.chd`, `.cso`, `.zso`, `.cue` with `.bin`, `.img`, `.mdf` |
| PlayStation 3 | a disc's folder (with `PS3_GAME` in it), a decrypted `.iso`, an encrypted one with its key beside it, or a `.pkg` |
| PSP | `.iso`, `.cso`, `.chd`, `.pbp`, or a folder with an `EBOOT.PBP` |

- Pogue tells the consoles apart by what is on the disc, not by the file's name.
- **The game's files stay where they are, and have to stay there.** Pogue never changes them.
- If a game has a `.cue` file, drop that one: it names the others.
- **Games on several discs** (PlayStation): drop all of them, together or one by one. They become one game in the library, and the sidebar says which are missing. Change discs in the [in-game menu](Controllers-and-the-in-game-menu#the-in-game-menu).
- **Copy-protected PlayStation games** may need a small `.sbi` file beside the `.cue`, with the same name. The sidebar says so when one does.

## The PlayStation 2 BIOS

PlayStation 2 games need the console's BIOS, a file of about 4 MB that has to come from a PlayStation 2 of your own. Pogue doesn't have one and never downloads one.

1. Drop the file on Pogue's window, or the folder it is in.
2. Pogue checks it and makes a copy of its own. Your file stays as it is.

Pogue also looks beside the first game you add, and in your Downloads folder. Until there is one, the download card says **Needs a file from you**, and **Play** asks for it, with **Choose the file…** and **Choose its folder…**.

One BIOS is enough for every game. If you have several, add them all, and each game gets the one from its own part of the world. **Settings**, **Consoles** lists them, with **Add a BIOS…** and **Remove**, which deletes Pogue's copy and leaves your file.

## PlayStation 3

### The console's own software

Games need the software of the console itself. Pogue downloads it from Sony's server and installs it, so there is nothing for you to do. If a game says it needs newer software than that, and you have a newer `PS3UPDAT.PUP` from Sony, drop it on Pogue.

### The first start takes minutes

A game is made ready for your computer when it first starts, and a bar shows how far that is. **This takes a few minutes, and longer on a slow processor.** Let it finish: later starts take seconds. It happens again after an update of ps3-pogue or of your graphics driver, or when you change the game's patches.

### Updates and extra content (.pkg)

Drop a `.pkg` on Pogue as you would a game. An update or extra content is installed for the game it belongs to, and a whole game becomes a game in the library. If Pogue says "this update is for another version of the game", an earlier update has to be installed first.

The sidebar shows how much a game has installed. **Remove…** offers to delete that as well.

### Encrypted disc images

These need their key beside them: a file with the same name that ends in `.dkey` or `.key`.

## Options

Select the game and open **Options** in its sidebar. They count from the game's next start. Rarer ones are under **More options**. The ones worth knowing:

| Option | Consoles | What it does |
|---|---|---|
| **Right stick** | PSP | The console has only one stick. The right one can press buttons, to turn the camera for example |
| **Resolution** | all | Higher is sharper, and more work for the graphics card. **Automatic** suits the display and the graphics card |
| **Widescreen** | PlayStation, PlayStation 2 | 3D scenes fill a wide screen. On the PlayStation 2 it is only there for games with a patch for it |
| **Steady 3D** | PlayStation | Takes away the wobble the console's 3D had. On unless you untick it |
| **60 Hz** | PlayStation | European games run a fifth faster, as most were slowed down for Europe |
| **Whole pictures** | PlayStation 2 | No flicker, in games with a patch for it. On unless you untick it |
| **Accuracy** | PlayStation 2 | **High** or **Full** if light or see-through things look wrong |
| **Faster loading** | PlayStation, PlayStation 2 | Reads the disc faster than the console could. A few games have trouble with it |
| **Memory card** | PlayStation, PlayStation 2 | **This game's own**, or **Shared** by all games, for those that read another game's saves |
| **Processor** | PlayStation 3 | **Fast** and **Fastest** help some games on a slow processor, and break others |
| **Smooth edges** | PlayStation 3 | Untick it on a slow graphics card |
| **Settings made for this game** | PlayStation 3 | Under **More options**. Testers found that the game needs them. On unless you untick it |

Every setting is on the runners' wikis: [psx-pogue](https://github.com/geoffwoollams/psx-pogue/wiki/Settings), [ps2-pogue](https://github.com/geoffwoollams/ps2-pogue/wiki/Settings), [ps3-pogue](https://github.com/geoffwoollams/ps3-pogue/wiki/Settings) and [ppsspp-pogue](https://github.com/geoffwoollams/ppsspp-pogue/wiki/Settings).

**Settings**, **Consoles** has what counts for every game: which graphics card is used, on a computer with two (for the games of most other consoles too), and **Circle confirms, and cross goes back** for the PlayStation 3.

### Patches

Many PlayStation 2 and PlayStation 3 games have patches made by their players, such as more frames a second. Those for your edition of the game are listed below its options, all off until you tick them. A patch can crash the game or harm its saves, so keep a copy of saves you care about. PlayStation 3 patches are often for a game's last version: the sidebar says which, and the update has to be installed first.

## Controllers and players

Every controller is player 1's at first. For a game where several players share one console, open **Players** in the sidebar and give each controller its player. This counts for every game of that console.

To link consoles over a link cable or LAN, at one computer or several, see [Playing together](Playing-together).

A controller's buttons are where the console's are. The keys of the keyboard are on [Controllers](Controllers-and-the-in-game-menu#who-plays-with-which-controller).

## Saves

| Console | Where they are |
|---|---|
| PlayStation | memory cards in `~/.local/share/pogue/psx/data/cards/`, saved states in `states/` beside it |
| PlayStation 2 | memory cards in `~/.local/share/pogue/ps2/data/cards/`, saved states in `states/` beside it |
| PlayStation 3 | the console's hard disk, `~/.local/share/pogue/ps3/data/rpcs3/dev_hdd0/` |
| PSP | `~/.local/share/pogue/psp/data/memstick/PSP/SAVEDATA/`, saved states in `states/` in `data` |

PlayStation, PlayStation 2 and PSP games also have **Save State** and **Load State** in the in-game menu. PlayStation 3 games don't. Save in the game itself too: that is what lasts.

**Remove…** takes a game out of the library. Its files stay, and its saves are deleted only if you tick that.

## If something goes wrong

See [Troubleshooting](Troubleshooting#console-games), or the runner's own: [psx-pogue](https://github.com/geoffwoollams/psx-pogue/wiki/Troubleshooting), [ps2-pogue](https://github.com/geoffwoollams/ps2-pogue/wiki/Troubleshooting), [ps3-pogue](https://github.com/geoffwoollams/ps3-pogue/wiki/Troubleshooting), [ppsspp-pogue](https://github.com/geoffwoollams/ppsspp-pogue/wiki/Troubleshooting).

Games on a disc or in a file can go in a [.pogue bundle](Standalone-games-and-pogue-files), and be sent to a player you [invite to play](Playing-together#playing-nearby). They can't be exported as standalone.
