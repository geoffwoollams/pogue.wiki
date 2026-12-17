# DOS games

DOS games run in wine-pogue's own build of DOSBox-X, which Pogue downloads at its first setup. There's nothing to install or configure: drop the game's program on Pogue and press **Play**. The game goes straight in, full screen, under Pogue's title bar, with:

- a 4:3 picture that looks like the CRT monitor of the time,
- Sound Blaster 16 sound and General MIDI music (a synthesizer and its sounds are built in),
- a speed suited to the year the game came out,
- IPX network play, over your LAN or the internet.

DOS games need the standard runner or the one with web views (not **64-bit only**). See [Getting started](Getting-started#the-runners).

## Adding a DOS game

Drop the game's `.exe` (or `.com`) on Pogue's window, or use **+ Install**, **A Windows game: its program (.exe)…**. Pogue sees it's a DOS game and names it after its program, or, if it's in the known games list, gives it its proper name, icon and the settings it plays best with.

If the game is still in its installer, drop the installer's folder: a folder whose only programs are `INSTALL.EXE` or `SETUP.EXE` runs the installer first.

## DOS settings

Select the game and open **DOS settings** in its sidebar. Changes are saved as you make them and used from the game's next start.

### PC speed

How fast the emulated PC runs. Too fast and a game is unplayable; too slow and it stutters.

- **Automatic**: the PC the game was made for, judged from its program's date. The usual choice.
- **8088 PC (4.77 MHz)**: the first IBM PC and XT, for games from before 1986.
- **286 (8 to 12 MHz)**: for games from 1986 to 1988.
- **386 (16 to 33 MHz)**: for games from 1989 to 1991.
- **486 (66 MHz)**: for games from 1992 on, and most DOS/4GW games.
- **Pentium (as fast as it goes)**: for late DOS games such as Quake and Duke Nukem 3D.
- **Custom…**: type DOSBox's own cycles setting, such as `fixed 3000`, `auto 8000 limit 50000` or `max`.

While playing, **Ctrl+F11** and **Ctrl+F12** slow the game down and speed it up.

### Picture

How the picture is drawn:

- **CRT monitor (flat)**: scanlines, shadow mask and glow on a flat screen. The default.
- **Sharp pixels**: no CRT effects, every pixel square and sharp.
- **CRT monitor (curved)**, **CRT monitor (curved, Lottes)**, **CRT (easy mode)**, **CRT (aperture grille)**, **CRT (Hyllian)**, **CRT (fast)** (for slower graphics chips) and **Television**: other CRT and TV looks.
- **Pixel perfect** and **Pixel perfect with scanlines**: sharp pixels in whole-number sizes, with borders.
- **Sharp, smoothed edges**, **Smoothed (xBR)** and **Smoothed (AdvMAME2x)**: pixel art smoothed to taste.
- **Other…**: the name of any other shader DOSBox-X ships.

### Network play (IPX)

For DOS games with network multiplayer: Doom, Warcraft II, Duke Nukem 3D and the like.

1. One player sets **Network play (IPX):** to **Host a game**. The others must be able to reach that computer on UDP port 213.
2. Everyone else chooses **Join a game…** and types the host's name or IP address (add `:port` if it isn't 213), such as `192.168.1.20`.
3. Start the game on every computer and choose its IPX network game.

It works on a LAN, or over the internet if the host's port 213 is reachable.

### Window

- **Start in a window**: instead of full screen. **Alt+Enter** switches while playing.
- **Use DOSBox's own window**: DOSBox-X's window, with its menus, instead of Pogue's title bar.
- **Sync to the display**: on unless you turn it off. Frames are shown in step with the display, without tearing; the game's speed stays the same.

**Reset to defaults** puts everything back: automatic speed, the CRT monitor, full screen, no network play.

## CD games

For a game that came on a CD, choose its image in the game's options under **CD image:**: a `.cue` (with its `.bin` or `.wav` tracks) or an `.iso`. Choose one per disc for a game on several; **Automatic** uses the images in the game's folder. The game finds the CD as drive D:, with its CD music. **Ctrl+F4** changes disc while playing.

## Controller

The controller presses the game's keys, and a game that reads a joystick gets it as its joystick. Hold **View** and press the D-pad for **1** to **4**, for those "press 1 for VGA" questions. Each game's layout can be changed in its **Controller** section. All the details: [Controllers and the in-game menu](Controllers-and-the-in-game-menu#controllers-in-dos-and-windows-3x-games).

## Save states

DOS games have **Save State** and **Load State** in the in-game menu (View and B, or Shift+Esc), with four slots per game. Save anywhere, even in games that never let you.

## Other options

A DOS game's options also have **Choose icon…** for a picture of your own (DOS programs have no icon of their own), and **Environment variables** for DOSBox-X settings that wine-pogue understands (see [wine-pogue's options](https://github.com/geoffwoollams/wine-pogue#options)).
