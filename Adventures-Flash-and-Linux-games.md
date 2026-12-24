# Adventures, Flash and Linux games

Pogue 0.8.0 and older don't have this.

## Classic adventures

Point-and-click adventures, role-playing games and text adventures, mostly from the 1980s and 1990s. Drop the game's folder on Pogue's window. Pogue knows a game by its files, and uses them where they are.

| Option | What it does |
|---|---|
| **Picture** | Sharp, smooth, or with scanlines like an old television |
| **Original shape** | Pictures made for old monitors are as tall as they were there |
| **Speech** | Voices, text or both, in games that have voices |
| **Music** | What plays the music of games that can use several sound cards |
| **Save by itself** | Every five minutes and when the game is closed, apart from your own saves |
| **Continue where you left off** | Starts from what was saved by itself last |

A controller's left stick moves the pointer. More is on [scummvm-pogue's wiki](https://github.com/geoffwoollams/scummvm-pogue/wiki).

## Flash and Shockwave games

Drop a `.swf`, `.dcr`, `.dir` or `.dxr` file, or an `.exe` with such a game in it: the game is taken out, and the program itself is never run.

- A game is shut in: it has no network, opens no links, and reads only the files in its own folder. Games that need a server don't work.
- Shockwave games are experimental. Some work only in part or not at all.
- If a game says that it can't be played here, or waits forever, change **The game's address** under **More options**.
- **Left stick** and **Right stick** choose what a controller's sticks are: arrow keys, W A S D or the mouse pointer.

They need Linux 5.13 or newer. More is on [ruffle-pogue's wiki](https://github.com/geoffwoollams/ruffle-pogue/wiki).

## Linux games

Drop an AppImage, a program, a start script, or the folder of a game. They run in full screen or a window as the game has it, with Pogue's in-game menu and title bar over them.

- **A Linux game can do whatever you can do on this computer.** Add only games from places you trust. If its file isn't marked as a program yet, Pogue asks you once before it starts it.
- **Saves**: a game keeps them in your home folder, as it does without Pogue. With **In a folder of its own** they are kept apart, and Pogue can keep [copies of them](Saves-and-versions#earlier-saves).
- The menu and the title bar need X11, which Wayland desktops have as Xwayland. A game that only speaks Wayland starts all the same, without them.
- An old 32-bit game needs your distribution's 32-bit libraries.

More is on [linux-pogue's wiki](https://github.com/geoffwoollams/linux-pogue/wiki).
