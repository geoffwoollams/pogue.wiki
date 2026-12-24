# Android games

Pogue 0.8.0 and older don't have this.

Android games run on a small Android 13 of their own. You only see the game: Android starts with it, shows nothing of itself, and stops when the game ends.

**Controllers only work in the in-game menu so far.** The games themselves are played with the mouse, the keyboard or a touch screen.

## Adding a game

You bring the game's file. Drop it on Pogue's window, or use **+ Install**, **An Android game (.apk, .xapk, .apks, .apkm)…**. You can drop several at once.

An `.apk` that is only a part of a game can't be installed by itself. Pogue says so: use the game's `.xapk`, `.apks` or `.apkm`, which has all the parts.

Android and what goes with it are downloaded ahead of time, and take about 2 GB on the disk.

### One step, once

Some computers need a change that only an administrator can make. Pogue then shows **One more step for Android games**, with what is needed and why. Click **Continue**, and your desktop asks for your password. Pogue never sees it.

## What it needs

- **A Wayland or X11 desktop.** On X11 with NVIDIA's own driver, games are slower, as Android then draws with the processor.
- **`newuidmap`.** If it is missing, Pogue says how to install it:

  | Distribution | Command |
  |---|---|
  | Debian, Ubuntu, Linux Mint | `sudo apt install uidmap` |
  | Fedora | `sudo dnf install shadow-utils` |
  | Arch | `sudo pacman -S --needed shadow` |
  | openSUSE | `sudo zypper install shadow` |

- **systemd**, and **binder** in the Linux kernel. The step above turns binder on where it is only switched off. A few kernels, such as Debian's own, are made without what is needed.

Most games are made for ARM processors. On an Intel or AMD computer Pogue adds the translator they need by itself. More on this is in the [waydroid-pogue wiki](https://github.com/geoffwoollams/waydroid-pogue/wiki/ARM-games).

## Playing

- One Android game runs at a time.
- In full screen, move the mouse to the top of the screen for the game's title bar, with its close button.
- **View** and **B**, or **Shift+Esc**, open the [in-game menu](Controllers-and-the-in-game-menu#the-in-game-menu).

**Options** in the sidebar:

| Option | What it does |
|---|---|
| **Start in a window** | Instead of full screen |
| **Block internet** | The game starts without any network: no ads, no online play and nothing sent |

## Removing a game

**Uninstall…** deletes the game **and its saves**, which can't be undone. This differs from console games, whose files stay.

## If something goes wrong

| What Pogue says | What to do |
|---|---|
| "the version installed is signed by somebody else" | The two files come from different makers. Uninstall the one you have first, which deletes its saves |
| "a newer version is installed" | Uninstall it first, which deletes its saves, or keep the newer one |
| "it isn't made for this kind of processor" | Look for another edition of the game |
| "it needs a newer Android than Android 13" | An older version of the game may work |
| "only one Android game can run at a time" | Close the other one |

More: [waydroid-pogue's troubleshooting](https://github.com/geoffwoollams/waydroid-pogue/wiki/Troubleshooting).

Android games can't be exported as standalone, put in a .pogue bundle or sent to another Pogue.
