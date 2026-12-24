# Standalone games and .pogue files

Pogue has three ways to take games somewhere else:

| | What it makes | The other computer needs |
|---|---|---|
| **Export as a .pogue bundle…** | One file holding one or more games, to add to Pogue on another computer | Pogue |
| **Export as standalone…** | A folder that plays one Store app with nothing installed | Nothing but Linux and a Vulkan driver |
| **Export to .appx…** | The Store app packed back into one package file | Pogue (or anything that installs `.appx` files) |

## .pogue bundles

A `.pogue` file carries games from one computer's Pogue to another's, set up just as they were: their names, icons, covers and banners, options and controller layouts, and for Store apps their saves too. It works for Store apps and for the Windows, Windows 3.x and DOS games you've added in Pogue. Console games on a disc or in a file work too, but Pogue 0.8.0 and older can't export those.

### Exporting

- **One game**: open its game menu (right-click it) and choose **Export as a .pogue bundle…**.
- **Several games**: **Ctrl+click** the games in the library to pick them, then right-click one of them and choose **Export as a .pogue bundle…**. **Clear the picks** starts again.

Choose where to save the file. The game must not be running while it's packed.

### What's in a bundle

- each game's folder (games that share a folder share it in the bundle too),
- its name, pictures and settings, options and controller layout,
- for a Store app: its package, options and saves.

What stays behind:

- everything else in the Wine prefix: registry entries, and saves a Windows game keeps in Documents or AppData rather than in its own folder;
- the settings Windows 3.x games keep in `C:\WINDOWS`;
- a console game's saves, a BIOS or a console's own software, and a bought PlayStation 3 game's licence (a game that needs one can't be exported);
- whole Windows installs (see [Old Windows](Old-Windows)): only [Pogue Manager](Arcade-mode#games-and-settings-from-the-desk) can take those, for your own computers.

Pogue 0.8.0 and older leave these out, and newer ones take them along:

- PlayStation 3 games installed on the console's own disk, and the updates and extra content installed for a game there. On the other computer a newer update that is there already stays.
- An Xbox 360 game's updates and extra content.
- How a console game is set up: its options and patches, and the name you gave it.
- Linux games in a folder, if you added the whole folder to Pogue and it is the game's own. Saves in that folder stay behind. Pogue asks on the other computer whether you trust the game.
- What the Microsoft Store says about a Store app's add-ons.

### Importing

On the other computer, drop the `.pogue` file on Pogue's window, or double-click it. The **Add the games in …** window lists every game in it, with its kind, size and where it will go:

1. Untick any you don't want, and change their names if you like.
2. Tick **Add launchers to the applications menu** if you'd like them in the menu.
3. Click **Add … games**.

A game that was installed in Wine (in `C:\Program Files\<game>`) goes back to the same place in Pogue's own prefix. A game in a folder of its own (most DOS and Windows 3.x games, and console games) goes into `~/Games/Pogue`. Nothing already there is replaced: a folder that's taken gets a number, and a Store app that's already set up is left out.

## Export as standalone

**Export as standalone…** copies a Store app (or one version of it), its saves and settings, and Wine itself into one folder. That folder plays the game on any Linux computer with a Vulkan driver and a recent distribution, without Pogue or wine-pogue installed. It's handy for giving a game to a computer that won't have Pogue, or for keeping a copy apart.

### Making one

1. Select the game (close it first if it's running).
2. Choose **Export as standalone…**, in its sidebar or its game menu.
3. Choose the options:
   - **Include its saves and settings**: without them the copy starts as if new.
   - **Block all network access**: nothing beyond the computer is reachable, no internet and no LAN games. It starts as the game's own setting.
4. Click **Choose a folder and export…** and pick where it goes. A folder named after the game is made there.

When it's done, Pogue says **Exported to …: start it with start.sh, options are in game.conf.**

### What's in the folder

- `start.sh`: starts the game.
- `game.conf`: its options, in one file you can edit with any text editor.
- the game's icon, and `gamerpic.png`, the player's picture.
- `prefix/`: a Wine prefix with only this game in it: its files, the frameworks it uses, its saves and settings.
- `wine-pogue/`: the runner the game uses, with its licences.

It holds nothing about your computer: your Documents and the like are empty folders, the Windows user is called `player` whoever runs it, and your home folder's paths and computer name are taken out. A game with no 32-bit programs leaves out Wine's 32-bit side (about 1.5 GB).

### Playing it on the other computer

Copy the folder over, then in a terminal in that folder:

```bash
./start.sh
```

Some file managers can also run `start.sh` directly. Other things `start.sh` does:

```bash
./start.sh --add-launcher      # put it in the applications menu (run it again after moving the folder)
./start.sh --remove-launcher   # take it out again
./start.sh --kill              # stop the game
./start.sh some-file           # start it with a file or link to open
```

Each run is logged in the folder's `logs/` (the last 8 are kept).

### game.conf

`start.sh` reads `game.conf` every time it starts. The useful lines:

| Line | What it does |
|---|---|
| `GAMERTAG=` | The player name games show (Minecraft's LAN name too). Empty: the Windows user's name. |
| `GAMERPIC=` | The player's picture, a PNG or JPEG in the folder. |
| `XBL_DENY=` | Parental controls: Xbox Live privileges taken away (the file lists the numbers). |
| `WINDOWED=1` | Start in a window rather than full screen. |
| `OFFLINE=1` | Tell the game there's no internet connection (it can still connect). |
| `BLOCK_NET=1` | Really cut it off: nothing beyond this computer, LAN games included. |
| `BLOCK_ADS=1` | Ad servers can't be reached, so the game's ads don't load. |
| `POINTER=` | The mouse pointer: `idle` (hidden until the mouse moves), `shown` or `hidden`. |
| `FPS_HUD=1`, `MANGOHUD=1`, `GAMEMODE=1` | The frame rate counter, MangoHud, GameMode. |

Leave the "About this game" lines at the end as they are.

### Copying it on again

The first start makes a `prefix/dosdevices/` folder (Wine's drive letters, as links into the computer it ran on). Delete that folder before copying the game anywhere else; Wine makes it again on the next start.

Play time isn't counted outside Pogue.

## Export to .appx

**Export to .appx…** (Store apps only) packs the game's package folder back into one unsigned `.appx` file, to keep or install on another computer. **Include the frameworks it uses** puts the VC++ runtime, .NET Native and WinUI packages inside it, so it sets up again with no downloads. Pogue and wine-pogue install it as it is.

## From a terminal

The same exports can be made without the window, with Pogue's program (installed as `~/.local/share/pogue/bin/pogue`):

```bash
pogue --bundle FILE.pogue GAME...
pogue --export PACKAGE-NAME FOLDER [--no-saves] [--block-net | --allow-net]
pogue --export-appx PACKAGE-NAME FILE.appx [--no-frameworks]
```

A Store app is named by its package name (shown in its sidebar), a Windows game as `win:<id>`.
