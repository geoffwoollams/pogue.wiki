# Dreamcast games

This needs Pogue 0.9.0 or later.

Dreamcast games run on [flycast-pogue](https://github.com/geoffwoollams/flycast-pogue/wiki), which Pogue downloads by itself. Nearly all games need nothing from a console. The computer needs OpenGL 3.3, and looks best with 4.3.

## Your first game

1. Start Pogue and wait for **Sega games** on the download card, if it is still there.
2. Drop the game on Pogue's window: a `.gdi`, `.chd`, `.cue` or `.cdi` file, or a `.m3u` list of discs. A `.gdi` or `.cue` needs the files it names beside it: drop the `.gdi` or `.cue`, or the folder. Or use **+ Install**, **A console game: its file, disc image or package…**.
3. Select the game and click **▶  Play**.
4. To stop, press **View** and **B** together (or **Shift+Esc**) and choose **Quit Game**.

Keep the game's files where they are. More ways to add games: [Console games](Console-games).

A few games need the BIOS of a real Dreamcast, and can't be played in Pogue: Jimmy White's 2: Cueball, Miss Moonlight, Fushigi no Dungeon: Fuurai no Shiren Gaiden, the European Railroad Tycoon II and Slave Zero, and World Series Baseball 2K2.

## Games on several discs

Add all the discs: they become one game. When it asks for another one, open the in-game menu and choose **Change Disc**.

## Options

| Option | What it does |
|---|---|
| **Resolution** | Higher is sharper, and more work for the graphics card |
| **Widescreen** | 3D fills a wide screen. Menus and flat pictures are stretched |
| **Picture** | **Smooth**, **Sharp** or **Scanlines** like an old television |
| **Memory card** | This game's own, or one shared by all games |
| **The memory unit's screen** | The little screen of the console's memory unit, in a corner, in games that draw on it |
| **Keyboard and mouse** | Under **More options**. Some games know the console's keyboard and mouse |

## Controllers, players and saving

The lowest button of your controller is A, and the triggers work as triggers. On a keyboard: arrows for the D-pad, W A S D for the stick, Space, C, R and F for A, B, X and Y, Q and E for the triggers, Enter for Start. Up to four players share one console: give each controller a player under **Players**.

Save in the game. Memory cards are in `~/.local/share/pogue/dreamcast/data/cards/`. The in-game menu also has ten saved states.

The few games with a network mode work with others too: see [Playing together](Playing-together).

## If it doesn't work

See [When a game doesn't start](Console-games#when-a-game-doesnt-start) and [flycast-pogue's troubleshooting](https://github.com/geoffwoollams/flycast-pogue/wiki/Troubleshooting).
