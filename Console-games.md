# Console, Linux and Android games

This needs Pogue 0.9.0 or later.

Everything that is the same for the games of consoles is here, with Linux, Flash and classic adventure games. Never used an emulator? That is fine: there is nothing to install or set up. You give Pogue your game and click **▶  Play**.

## Pick your games

| Games | Page |
|---|---|
| Xbox, Xbox 360 | [Xbox games](Xbox-games) |
| PlayStation, PlayStation 2, PlayStation 3 | [PlayStation games](PlayStation-games) |
| PSP | [PSP games](PSP-games) |
| GameCube, Wii | [GameCube and Wii games](GameCube-and-Wii-games) |
| Nintendo DS | [Nintendo DS games](Nintendo-DS-games) |
| NES, Super NES, Nintendo 64, Game Boys, Mega Drive, Master System | [Nintendo and Sega games](Nintendo-and-Sega-games) |
| Dreamcast | [Dreamcast games](Dreamcast-games) |
| Point-and-click adventures and the like | [Classic adventures](Classic-adventures) |
| Flash and Shockwave | [Flash and Shockwave games](Flash-and-Shockwave-games) |
| Linux games and AppImages | [Linux games](Linux-games) |
| Android | [Android games](Android-games) (they are installed, and work a little differently) |

## What Pogue downloads, and what you bring

You bring the games. Pogue has none.

What plays them is downloaded by Pogue itself: a [runner](Runners) for each kind of game. A card at the foot of the library, **Getting Pogue ready for every kind of game**, shows how far each kind is. You can add games meanwhile, or make the card smaller. If something fails, **Try again** on it does it now, and Pogue tries again at its next start.

If you add a console's first game before its download is there, Pogue asks in a window headed **Your first … game**. Click **Set it up and add**.

Two consoles need more than the game:

- **PlayStation 2**: the [BIOS of a PlayStation 2](PlayStation-games#the-playstation-2-bios), which you have to bring.
- **PlayStation 3**: the console's own software, which Pogue gets from Sony by itself.

## Adding games

There are three ways.

### Drop them on the window

Drag a game's file, its folder, or a folder with many games, from your file manager onto Pogue's window. You can drop several things at once.

Pogue tells what a game is for by what is in the file, not by its name.

### + Install

Click **+ Install** in the top bar, then one of:

- **A console game: its file, disc image or package…**: pick one file.
- **Console games: a folder with one or more…**: pick a game's folder, or a folder of games.

The button is greyed until Pogue has downloaded what Windows games run on, at the first start.

### Folders with games

Let Pogue watch a folder, and games you put in it appear by themselves. See [Folders with games](Folders-with-games).

### Keep the files where they are

**Pogue doesn't copy or change your games.** The files have to stay where you added them from. If you move them, the game is greyed or won't start: put them back, or add them again from their new place.

## Playing

Select the game and click **▶  Play**. It starts full screen. While it runs, the button becomes **■  Stop**.

- **F11** switches between full screen and a window.
- In full screen, move the mouse to the very top for a title bar with a close button.
- **View** and **B** together on a controller, or **Shift+Esc** on the keyboard, open the [in-game menu](Controllers-and-the-in-game-menu#in-console-and-android-games). **Quit Game** is there.
- **Screenshot** in that menu saves a picture in your desktop's folder for screenshots or pictures.

## Options

Select the game and open **Options** in its sidebar, or right-click it. Changes count from the game's next start. Rarely wanted ones are under **More options**. Each console's page says which are worth knowing.

**Start in a window** is there for every game of these pages but Linux games, which have **Window** instead.

On a computer with two graphics cards, **Settings**, **Consoles**, **Graphics card** chooses **The fast one** or **The one that saves power** for most consoles. Xbox, Xbox 360, GameCube, Wii and Linux games are left out.

## Controllers and players

Plug in a controller and play. Every controller, and the keyboard, is player 1's at first. For two or more people on one console, open **Players** in the game's sidebar and choose a player for each. It counts for every game of that console.

Games that linked several consoles can be played [together](Playing-together): on one computer, on your network, or over a VPN.

## Saves

Save in the game as you would on the console: that is what lasts. Pogue keeps all of it in your home folder, never beside the game's files.

| Games | Saves are in, under `~/.local/share/pogue/` |
|---|---|
| Xbox | `xbox/data/hdd/` |
| Xbox 360 | `xbox360/data/content/` |
| PlayStation, PlayStation 2 | `psx/data/cards/` and `ps2/data/cards/` |
| PlayStation 3 | `ps3/data/rpcs3/dev_hdd0/` |
| PSP | `psp/data/memstick/PSP/SAVEDATA/` |
| GameCube, Wii | `gamecube/data/cards/` and `gamecube/data/nand/` |
| Nintendo DS | `nds/data/saves/` |
| NES to Game Boy Advance, Mega Drive, Master System | `cartridge/data/saves/` |
| Dreamcast | `dreamcast/data/cards/` |
| Classic adventures | `adventure/data/saves/` |
| Flash and Shockwave | `flash/data/saves/` |
| Linux | where each game puts them: see [Linux games](Linux-games#saves) |

Saved states, where a console has them, are in `states/` in the same `data` folder. To back everything up, copy the `data` folders, with Pogue's games closed.

Pogue also copies a game's saves after it closes, when they have changed: **🕘 Earlier saves…** in the sidebar goes [back to one](Saves-and-versions#earlier-saves).

## Removing a game

Click **Remove…** in the sidebar or the game menu. Pogue asks **Remove … from the library?**

- The game's own files stay where they are.
- Its saves are deleted only if you tick **Delete its saves too, and the copies of earlier ones (this can't be undone)**.
- A PlayStation 3 game that installed something also offers **Delete what the game installed too**.

## Updates

Runners are updated like the rest of Pogue: downloaded while you play, and put in place once no game is using them. **Settings**, **Updates** shows them under **What games run on**, and **Check for updates** looks now. With **Install wine-pogue updates automatically** unticked, which counts for the runners too, you are asked first.

## When a game doesn't start

Pogue says why. Then:

1. **Read what it says.** [Troubleshooting](Troubleshooting#console-games) explains the common messages.
2. **Check the file.** Is it still where you added it from, and whole? Is it one of the kinds listed on the console's page?
3. **Check the computer.** [What each runner needs](Runners#what-the-computer-needs).
4. **Look for updates**: **Settings**, **Updates**, **Check for updates**.
5. **Undo your changes**: turn off patches, and set options back.
6. Still stuck: **📋 Copy problem report** in the sidebar, and open an [issue](https://github.com/geoffwoollams/pogue/issues) with it. Not every game works.
