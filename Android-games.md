# Android games

This needs Pogue 0.9.0 or later.

Android games run on a small Android 13 of their own, [waydroid-pogue](https://github.com/geoffwoollams/waydroid-pogue/wiki). You only see the game: Android starts with it, shows nothing of itself, and stops when the game ends.

Games are played with the mouse, the keyboard or a touch screen, and with a controller in games that support one.

## Your first game

1. Start Pogue and wait for **Android games** on the download card, if it is still there.
2. Drop the game's file (`.apk`, `.xapk`, `.apks` or `.apkm`) on Pogue's window.
3. If Pogue shows **One more step for Android games**, click **Continue** and type your password in your desktop's window.
4. Wait for the game to be installed, select it and click **▶  Play**.
5. To stop, move the mouse to the top of the screen and close the game, or open the in-game menu and quit.

## Adding a game

You bring the game's file. Drop it on Pogue's window, or use **+ Install**, **An Android game (.apk, .xapk, .apks, .apkm)…**. You can drop several at once.

An `.apk` that is only a part of a game can't be installed by itself. Pogue says so: use the game's `.xapk`, `.apks` or `.apkm`, which has all the parts.

Android and what goes with it are downloaded ahead of time, and take about 2 GB on the disk. If you add a game before that, Pogue asks in **Your first Android game**, with how much there is to download: click **Download and install**.

Android games are installed, so Pogue doesn't need your file any more afterwards. In [Folders with games](Folders-with-games) they are listed for you to install.

### One step, once

Some computers need a change that only an administrator can make. Pogue then shows **One more step for Android games**, with what is needed and why. Click **Continue**, and your desktop asks for your password. Pogue never sees it.

## What it needs

- **A Wayland or X11 desktop.**
- **A graphics card**: AMD, Intel or NVIDIA. For NVIDIA's cards: GeForce GTX 900 or newer, with NVIDIA's driver 535 or newer.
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
- **View** and **B**, or **Shift+Esc**, or the menu button in the title bar, open the [in-game menu](Controllers-and-the-in-game-menu#in-console-and-android-games): pause, volume, screenshot and quit.

**Options** in the sidebar:

| Option | What it does |
|---|---|
| **Start in a window** | Instead of full screen |
| **Block internet** | The game starts without any network: no ads, no online play and nothing sent |

## Saves

A game's saves stay inside Android. Pogue doesn't copy them, so they aren't among its earlier saves.

## Updating a game

Drop the newer version's file on Pogue, and it is installed over the old one, saves kept. An older version can't be put over a newer one.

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
| "it crashed" | Try again. Not every game runs |

More: [waydroid-pogue's troubleshooting](https://github.com/geoffwoollams/waydroid-pogue/wiki/Troubleshooting).

Android games can't be exported as standalone, put in a .pogue bundle or sent to another Pogue.
