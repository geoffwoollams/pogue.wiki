# Nintendo and Sega games

This needs Pogue 0.9.0 or later.

This page is for the NES, Super NES, Nintendo 64, Game Boy, Game Boy Color, Game Boy Advance, Mega Drive and Master System. These have pages of their own:

- [GameCube and Wii games](GameCube-and-Wii-games)
- [Nintendo DS games](Nintendo-DS-games)
- [Dreamcast games](Dreamcast-games)

They all run on [retro-pogue](https://github.com/geoffwoollams/retro-pogue/wiki), which Pogue downloads by itself. You need no files from a console.

## Your first game

1. Start Pogue and wait for **Nintendo games** or **Sega games** on the download card, if it is still there.
2. Drop the game's file on Pogue's window, or use **+ Install**, **A console game: its file, disc image or package…**. A folder full of games works too.
3. Select the game and click **▶  Play**.
4. To stop, press **View** and **B** together (or **Shift+Esc**) and choose **Quit Game**.

| Console | Files | The computer needs |
|---|---|---|
| NES | `.nes` | OpenGL 3.3 |
| Super NES | `.sfc`, `.smc` | OpenGL 3.3 |
| Nintendo 64 | `.z64`, `.n64`, `.v64` | Vulkan 1.1 |
| Game Boy, Game Boy Color, Game Boy Advance | `.gb`, `.gbc`, `.gba` | OpenGL 3.3 |
| Mega Drive | `.md`, `.gen`, `.smd`, `.bin` | OpenGL 3.3 |
| Master System | `.sms` | OpenGL 3.3 |

A `.zip` or `.7z` with one game in it works too. Keep the files where they are. More ways to add games: [Console games](Console-games).

Games of the Famicom Disk System can't be played in Pogue, nor some Super NES games with a chip of their own in the cartridge.

## Controls

Buttons go by their place on the controller.

| Console | Lowest | Right | Left | Top |
|---|---|---|---|---|
| NES, Game Boys | B | A | B | A |
| Super NES | B | A | Y | X |
| Nintendo 64 | A | C down | B | C up |
| Mega Drive | B | C | A | Y |
| Master System | 1 | 2 | 1 | 2 |

Menu is Start and View is Select. The left stick is the D-pad too, except on the Nintendo 64, where it is the console's stick and the right stick its C buttons. On a keyboard: arrows, Space, C, R and F for the four buttons, Q and E for the shoulders, Enter and Tab for Start and Select.

## Options

| Option | What it does |
|---|---|
| **Picture** | **Sharp**, **Smooth**, **Scanlines** like an old television, or **Handheld** like a handheld's screen |
| **Size** | Even dots, or as large as fits |
| **Colours** | Game Boy: in the colours a Game Boy Color gives the game, in gray, or in green |

## Saving

Save in the game as on the console: saves are in `~/.local/share/pogue/cartridge/data/saves/`, a folder for each game. The in-game menu also has ten saved states, so you can save anywhere, even in games that couldn't. A save from another program can be used: close the game and put it in the game's folder there as `game.sav`.

## Two players

For two or more on one console, give each controller a player under **Players**. Players at other computers, and the link cable of the handhelds, are on [Playing together](Playing-together).

## If it doesn't work

See [When a game doesn't start](Console-games#when-a-game-doesnt-start) and [retro-pogue's troubleshooting](https://github.com/geoffwoollams/retro-pogue/wiki/Troubleshooting).
