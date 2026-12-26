# Flash and Shockwave games

This needs Pogue 0.9.0 or later.

Games that once ran on web pages. They run on [ruffle-pogue](https://github.com/geoffwoollams/ruffle-pogue/wiki), which Pogue downloads by itself. No Flash or Shockwave player is needed. The computer needs Vulkan or OpenGL, and Linux 5.13 or newer.

## Your first game

1. Give the game a folder of its own, with all its files under their own names: many games load others from their folder.
2. Start Pogue and wait for **Adventures and Flash** on the download card, if it is still there.
3. Drop the `.swf`, `.dcr`, `.dir` or `.dxr` file on Pogue's window, or use **+ Install**, **A console game: its file, disc image or package…**.
4. Select the game and click **▶  Play**.
5. To stop, press **View** and **B** together (or **Shift+Esc**) and choose **Quit Game**.

Keep the files where they are. More ways to add games: [Console games](Console-games).

A game packed into an `.exe` is taken for a Windows program: add the game's own file instead, if you have it.

## Safe with any file

A game is shut in: it has no network, opens no links, and reads only the files in its own folder and the folders in it, and its own saves. So games that need a server, or only run on their maker's web site, don't work.

Shockwave games are experimental. Some work only in part, or not at all.

## With a controller

These games know a keyboard and a mouse, and a controller presses their keys: the D-pad and left stick are the arrow keys, the right stick moves the pointer and pressing it (or the right trigger) clicks. A, B, X and Y are Space, X, Z and C. Menu is Enter and View is Escape.

A second player on the same computer gets other keys (W A S D, and F, G, Q, E): choose who is player 2 under **Players**, in games that have keys for two.

## Options

| Option | What it does |
|---|---|
| **Size** | As large as fits, as it was made, or stretched |
| **Quality** | How smooth edges are. Lower it if a game is slow |
| **Left stick**, **Right stick** | Arrow keys, W A S D, the mouse pointer or nothing |
| **The game's address** | Under **More options**. Change it if a game says that it can't be played here, or waits forever |

## Saving

A game saves as it did on the web, and its saves are kept in `~/.local/share/pogue/flash/data/saves/`. They go by what is in the game's file, so a game you rename or move keeps them.

## If it doesn't work

See [When a game doesn't start](Console-games#when-a-game-doesnt-start) and [ruffle-pogue's troubleshooting](https://github.com/geoffwoollams/ruffle-pogue/wiki/Troubleshooting).
