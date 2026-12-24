# Runners

A runner is the program a game runs on. Pogue has one for each kind of game. It downloads them, keeps them up to date and picks the right one by itself, and all you see is the game.

Pogue 0.8.0 and older only have wine-pogue, for Windows and DOS games. See [Getting started](Getting-started#the-runners) for the three runners they choose from.

| Runner | Plays | You bring | Its wiki |
|---|---|---|---|
| **wine-pogue** | DOS and Windows games of every age, Microsoft Store apps, Windows Phone games | the game | [wine-pogue](https://github.com/geoffwoollams/wine-pogue/wiki) |
| **xbox-pogue** | the original Xbox | the game | [xbox-pogue](https://github.com/geoffwoollams/xbox-pogue/wiki) |
| **xenia-pogue** | Xbox 360 | the game | [xenia-pogue](https://github.com/geoffwoollams/xenia-pogue/wiki) |
| **psx-pogue** | the first PlayStation | the game | [psx-pogue](https://github.com/geoffwoollams/psx-pogue/wiki) |
| **ps2-pogue** | PlayStation 2 | the game, and the **BIOS of a PlayStation 2** | [ps2-pogue](https://github.com/geoffwoollams/ps2-pogue/wiki) |
| **ps3-pogue** | PlayStation 3 | the game (Pogue gets the console's own software from Sony) | [ps3-pogue](https://github.com/geoffwoollams/ps3-pogue/wiki) |
| **ppsspp-pogue** | PSP | the game | [ppsspp-pogue](https://github.com/geoffwoollams/ppsspp-pogue/wiki) |
| **dolphin-pogue** | GameCube, Wii | the game | [dolphin-pogue](https://github.com/geoffwoollams/dolphin-pogue/wiki) |
| **melonds-pogue** | Nintendo DS | the game | [melonds-pogue](https://github.com/geoffwoollams/melonds-pogue/wiki) |
| **retro-pogue** | NES, Super NES, Nintendo 64, Game Boy, Game Boy Color, Game Boy Advance, Mega Drive, Master System | the game | [retro-pogue](https://github.com/geoffwoollams/retro-pogue/wiki) |
| **flycast-pogue** | Dreamcast | the game | [flycast-pogue](https://github.com/geoffwoollams/flycast-pogue/wiki) |
| **scummvm-pogue** | point-and-click adventures and role-playing games | the game's folder | [scummvm-pogue](https://github.com/geoffwoollams/scummvm-pogue/wiki) |
| **ruffle-pogue** | Flash and Shockwave | the game | [ruffle-pogue](https://github.com/geoffwoollams/ruffle-pogue/wiki) |
| **linux-pogue** | Linux | the game | [linux-pogue](https://github.com/geoffwoollams/linux-pogue/wiki) |
| **waydroid-pogue** | Android | the game | [waydroid-pogue](https://github.com/geoffwoollams/waydroid-pogue/wiki) |

## What the computer needs

They all need 64-bit Linux. Besides that:

| Runner | Needs |
|---|---|
| wine-pogue | glibc 2.35 or newer, and a graphics card with Vulkan |
| xbox-pogue | a graphics card with Vulkan |
| xenia-pogue | glibc 2.35 or newer, a graphics card with Vulkan, and a fast computer for large games |
| psx-pogue | glibc 2.35 or newer. Nearly any computer will do |
| ps2-pogue | glibc 2.35 or newer, Vulkan 1.1 or OpenGL 3.3, and a processor with SSE4.1 (Intel from 2008, AMD from 2011) |
| ps3-pogue | glibc 2.35 or newer, Vulkan 1.2 or OpenGL 4.3, and a processor with about six fast cores |
| ppsspp-pogue, melonds-pogue, scummvm-pogue | glibc 2.35 or newer, and OpenGL 3.3 |
| retro-pogue | the same, and Vulkan 1.1 for Nintendo 64 games |
| flycast-pogue | glibc 2.35 or newer, and OpenGL 3.3. It looks best with 4.3 |
| dolphin-pogue | glibc 2.35 or newer, and a graphics card with Vulkan or OpenGL |
| ruffle-pogue | glibc 2.35 or newer, Vulkan or OpenGL, and Linux 5.13 or newer |
| linux-pogue | glibc 2.35 or newer. Each game may need more |
| waydroid-pogue | systemd, `newuidmap`, and Linux's binder. See [Android games](Android-games#what-it-needs) |

### ARM64 computers

The runners are made for x86-64 (Intel and AMD: most PCs, and the Steam Deck). Some also have one for ARM64, tried under emulation only and not on a real ARM64 computer, so take those as experimental. Pogue never takes a runner made for the other kind of processor, and says so when there is none for yours.

## Where they come from

Pogue downloads everything ahead of time, in the background, and checks each file against its SHA-256 before using it. A card at the foot of the library shows how far **Windows games**, **Xbox games**, **PlayStation games**, **Android games** and the others are. You can play and add games meanwhile. If something couldn't be downloaded, **Try again** does it now, and Pogue tries again by itself at its next start.

Updates come the same way. A new version is put in place once no game that uses it is running. **Settings**, **Updates**, **Check for updates** looks for new versions of Pogue and wine-pogue right away.

## Where they are kept

| Runner | Folder |
|---|---|
| wine-pogue | `~/.local/share/pogue/runners/`, and its data in `~/.local/share/wine-pogue/` |
| xbox-pogue | `~/.local/share/pogue/xbox/` |
| xenia-pogue | `~/.local/share/pogue/xbox360/` |
| psx-pogue, ps2-pogue, ps3-pogue | `~/.local/share/pogue/psx/`, `ps2/` and `ps3/` |
| ppsspp-pogue, melonds-pogue, flycast-pogue | `~/.local/share/pogue/psp/`, `nds/` and `dreamcast/` |
| dolphin-pogue | `~/.local/share/pogue/gamecube/`, Wii games too |
| retro-pogue | `~/.local/share/pogue/cartridge/` |
| scummvm-pogue, ruffle-pogue, linux-pogue | `~/.local/share/pogue/adventure/`, `flash/` and `linux/` |
| waydroid-pogue | `~/.local/share/pogue/android/`, and Android with its games in `~/.local/share/waydroid-pogue/` |

In a console's folder, `runtime/` is the runner itself and `data/` has your saves. Copy `data/` to keep a backup.

## Without Pogue

Each runner is a program of its own that also works without Pogue: from a terminal, a script or another launcher. Its wiki says how. Downloads are on its releases page once there is a release.
