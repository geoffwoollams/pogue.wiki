# Linux games and AppImages

This needs Pogue 0.9.0 or later.

Linux games you have as files of your own, from a shop without a launcher or as a download. [linux-pogue](https://github.com/geoffwoollams/linux-pogue/wiki), which Pogue downloads by itself, starts them and puts a title bar and the in-game menu over them. Nothing in the game is changed.

**A Linux game can do whatever you can do on this computer.** Add only games from places you trust.

## Your first game

1. Start Pogue and wait for **Linux games** on the download card, if it is still there.
2. Drop an AppImage, a program, a start script or the game's folder on Pogue's window. Or use **+ Install**, **Console games: a folder with one or more…** for a folder, or **A console game: its file, disc image or package…** for one file.
3. Select the game and click **▶  Play**.
4. If its file wasn't marked as a program yet, Pogue asks **Do you trust this game?** once. Click **Start it**, or **Not now**.
5. To stop, press **View** and **B** together (or **Shift+Esc**) and choose **Quit Game**. Some games then ask whether you are sure: answer them.

Keep the game where it is. In a folder, Pogue takes the likeliest program. More ways to add games: [Console games](Console-games). Games from Steam, Lutris, Heroic and Bottles [show up without adding them](Adding-games#games-from-other-launchers).

## The title bar and the menu

In full screen, move the mouse to the top of the screen for the title bar. The menu has pause, screenshot and quit. **Pause Game** is off until you turn it on.

Both need X11, which Wayland desktops have as Xwayland. A game that only speaks Wayland starts all the same, without them.

## Options

| Option | What it does |
|---|---|
| **Window** | As the game has it, full screen, or in a window |
| **Saves** | **In your home folder**, as without Pogue, or **In a folder of its own** |

## Saves

By itself a game saves where it always does in your home folder. Pogue leaves those alone: it doesn't copy or delete them.

With **In a folder of its own**, the game gets a home folder of its own in `~/.local/share/pogue/linux/data/home/`, and Pogue keeps [earlier copies](Saves-and-versions#earlier-saves) of its saves. Saves made before aren't seen there; they come back when you change it back. Games that save beside their own files still do.

## If it doesn't start

- A 32-bit game needs your distribution's 32-bit libraries.
- "it needs a library that isn't on this computer": **📄 Last log** in the sidebar names it. Install it with your package manager.
- A Windows program isn't a Linux game: [add it as a Windows game](Adding-games#windows-games-and-programs).

See also [When a game doesn't start](Console-games#when-a-game-doesnt-start) and [linux-pogue's troubleshooting](https://github.com/geoffwoollams/linux-pogue/wiki/Troubleshooting).
