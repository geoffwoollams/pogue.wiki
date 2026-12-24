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
| waydroid-pogue | systemd, `newuidmap`, and Linux's binder. See [Android games](Android-games#what-it-needs) |

### ARM64 computers

The runners are made for x86-64 (Intel and AMD: most PCs, and the Steam Deck) and for ARM64. The ARM64 ones have only been tried under emulation, not on a real ARM64 computer, so take them as experimental. Pogue never takes a runner made for the other kind of processor, and says so when there is none for yours.

## Where they come from

Pogue downloads everything ahead of time, in the background, and checks each file against its SHA-256 before using it. A card at the foot of the library shows how far **Windows games**, **Xbox games**, **PlayStation games** and **Android games** are. You can play and add games meanwhile. If something couldn't be downloaded, **Try again** does it now, and Pogue tries again by itself at its next start.

Updates come the same way. A new version is put in place once no game that uses it is running. **Settings**, **Updates**, **Check for updates** looks for new versions of Pogue and wine-pogue right away.

## Where they are kept

| Runner | Folder |
|---|---|
| wine-pogue | `~/.local/share/pogue/runners/`, and its data in `~/.local/share/wine-pogue/` |
| xbox-pogue | `~/.local/share/pogue/xbox/` |
| xenia-pogue | `~/.local/share/pogue/xbox360/` |
| psx-pogue, ps2-pogue, ps3-pogue | `~/.local/share/pogue/psx/`, `ps2/` and `ps3/` |
| waydroid-pogue | `~/.local/share/pogue/android/`, and Android with its games in `~/.local/share/waydroid-pogue/` |

In a console's folder, `runtime/` is the runner itself and `data/` has your saves. Copy `data/` to keep a backup.

## Without Pogue

Each runner is a program of its own that also works without Pogue: from a terminal, a script or another launcher. Its wiki says how. Downloads are on its releases page once there is a release.
