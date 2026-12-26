# GameCube and Wii games

This needs Pogue 0.9.0 or later.

GameCube and Wii games run on [dolphin-pogue](https://github.com/geoffwoollams/dolphin-pogue/wiki), which Pogue downloads by itself. You need no files from a console. The computer needs a graphics card with Vulkan or OpenGL.

## Your first game

1. Start Pogue and wait for **Nintendo games** on the download card, if it is still there.
2. Drop the game on Pogue's window: `.iso`, `.gcm`, `.rvz`, `.wia`, `.wbfs`, `.ciso`, `.gcz` or `.wad`. Or use **+ Install**, **A console game: its file, disc image or package…**.
3. Select the game and click **▶  Play**.
4. To stop, press **View** and **B** together (or **Shift+Esc**) and choose **Quit Game**.

Keep the game's file where it is. More ways to add games, and everything that is the same for all consoles: [Console games](Console-games).

## Playing a Wii game without a Wii Remote

Your controller or mouse stands in for it. **Wii controller** in the game's **Options** says what your controller is to the game, and the in-game menu changes it while you play. **Automatic** goes by the game. If a game doesn't react, try another choice.

With a Wii Remote and Nunchuk:

| Your controller | Wii |
|---|---|
| Lowest button | A |
| Right button or right trigger | B |
| Left and upper button | 1 and 2 |
| View, Menu | − and + |
| Left stick | the Nunchuk's stick |
| Right stick, or the mouse | pointing at the screen |
| Right shoulder button | shaking |
| Left shoulder button, left trigger | C and Z |

A controller that feels how it is moved swings and tilts the Wii Remote (**Motion controls**). The [dolphin-pogue wiki](https://github.com/geoffwoollams/dolphin-pogue/wiki/Using-it-without-Pogue#the-wiis-controllers) has the other kinds of controller.

**Real Wii Remotes** can be used over your computer's Bluetooth: tick the option, start the game, then press 1 and 2 on the remote. This is experimental.

## Options

| Option | What it does |
|---|---|
| **Resolution** | Higher is sharper, and more work for the graphics card |
| **Widescreen** | Fills a wide screen. In GameCube games some things at the edges may be missing |
| **Smooth edges** | Softens the edges of 3D |
| **Memory card** | GameCube: this game's own card, or one shared by all games |

## Games on two discs

Keep the discs beside each other and add them. When the game asks for the other disc, it is put in by itself. **Change Disc** in the in-game menu does it by hand.

## Several players

Up to four controllers on one console: give each a player under **Players** in the sidebar. Over a network, only three GameCube games have a mode for it: Mario Kart: Double Dash!!, Kirby Air Ride and 1080° Avalanche. See [Playing together](Playing-together).

## Saving

Save in the game. GameCube cards are in `~/.local/share/pogue/gamecube/data/cards/` and Wii saves in `data/nand/` beside them. The in-game menu also has ten saved states; loading one takes the memory card back to what it was then.

## If it doesn't work

For a slow game, set **Resolution** to **1x** and leave **Smooth edges** unticked. The first minutes can stutter. See [When a game doesn't start](Console-games#when-a-game-doesnt-start) and [dolphin-pogue's troubleshooting](https://github.com/geoffwoollams/dolphin-pogue/wiki/Troubleshooting).
