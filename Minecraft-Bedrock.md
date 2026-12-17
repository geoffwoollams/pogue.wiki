# Minecraft Bedrock

Pogue plays Minecraft for Windows (Bedrock Edition): the UWP versions, up to 1.21.114, from their `.appx` packages, and the newer GDK versions (1.21.120 on) from a copy installed on Windows. You can keep several versions side by side, play LAN games, and chat with a controller.

## Getting the game

The easiest way to get a version of Minecraft is [Bedrock Downloader](https://github.com/geoffwoollams/bedrock-downloader/releases) (it used to be called Bedrock UWP Downloader). It runs on Linux and lists every UWP release from 0.14 to 1.21.114, plus the newer GDK ones.

1. Download `bedrock-downloader-x86_64` from its releases, make it executable and start it.
2. Click **Download** beside the version you want. UWP versions download into your Downloads folder as, for example, `Minecraft-UWP-1.21.114.1-x64.appx`.

When Pogue is installed, Bedrock Downloader can hand a finished UWP download straight to it.

## Installing it in Pogue

1. If you haven't yet, [get Pogue](Getting-started) and start it once.
2. **Drop the `.appx` file on Pogue's window** (or double-click it in your file manager, or use **+ Install**, **From a package file (.appx, .msix, bundles)…**).
3. In the **Install** window, click **Install**. Pogue unpacks it and sets it up; the progress shows at the top of the library.
4. Select Minecraft and press **Play**.

Before the first start, set your name: **Settings**, **Xbox Live**, **Gamertag**. Minecraft uses it as your player name in LAN games. (Left empty, it's your first name.) Minecraft keeps the name it gets on its first start, so changing the gamertag later doesn't rename you in a world you've already played; Minecraft's own settings can.

Minecraft starts full screen. Its own `.mcpack` and `.mcworld` files, and `minecraft://` links, open in it from your file manager and browser.

## Several versions side by side

Want 1.21 and 1.19, or an old 1.0 for nostalgia? Drop another version's `.appx` on Pogue. The **Install** window sees Minecraft is set up already and offers:

- **Update … to this one, keeping its saves**: replaces that version, or
- **Add it as a new version, …, ready beside the others: its own prefix, saves, settings and logs**: keeps both.

Choose the second to keep both. Each version is its own entry in the library, with **its own worlds, settings and logs**, so an old version never sees (or upgrades) a newer version's worlds. You can also use **Add a version…** in Minecraft's sidebar. More on this in [Saves and versions](Saves-and-versions).

In the UWP versions, your worlds are in Minecraft's saves folder: click **Saves** in its sidebar, then open `LocalState/games/com.mojang/minecraftWorlds`.

## LAN play

LAN games work, as on Windows:

1. One player opens a world, and in its settings turns on **Visible to LAN Players** (Minecraft's own option).
2. The others go to **Play**, **Friends**, where the LAN game appears.

The computers need to be on the same network. Don't tick **Block all network access** in Minecraft's options: that cuts LAN games off too.

Realms and the Marketplace need Microsoft's servers, which aren't contacted: Minecraft is signed in as an offline Xbox player.

## Chatting with a controller

Press **View** and **B** together (or **Shift+Esc**) for the in-game menu and choose **Keyboard**. Type with the D-pad or stick and **A**; **X** deletes, **Y** is a space, **Start** is done.

Minecraft keeps running behind the menu (its **Pause Game** is Off from the start), so a LAN or online world doesn't stop for everyone else while you type, and your chat line appears in the game as you write it. If you'd rather have it pause, switch **Pause Game** to On in the menu: Pogue remembers that for Minecraft.

The same menu has **Screenshot**, **Volume** and **Quit Game**. See [Controllers and the in-game menu](Controllers-and-the-in-game-menu).

## Newer versions (GDK, 1.21.120 and later)

From 1.21.120, Minecraft for Windows ships as an encrypted GDK package (`.msixvc`) that only Windows can unpack. To play one with Pogue:

1. Download it with Bedrock Downloader and install it on a Windows PC (in PowerShell: `Add-AppxPackage -Path <file>.msixvc`).
2. Disconnect that PC from the network (otherwise the Xbox app updates the game to the newest version), and start the game once.
3. Copy it out with Bedrock Downloader's [`gdk-export.ps1`](https://github.com/geoffwoollams/bedrock-downloader/blob/main/scripts/gdk-export.ps1), which writes a zip.
4. Drop that zip on Pogue.

Bedrock Downloader's [README](https://github.com/geoffwoollams/bedrock-downloader#playing-a-gdk-version) walks through it step by step. A copy made with Explorer, or from Linux, stays encrypted; Pogue says so if you try.

## From a terminal

### With Pogue

Pogue's own commands do the same as the window (Pogue is installed as `~/.local/share/pogue/bin/pogue`):

```bash
~/.local/share/pogue/bin/pogue ~/Downloads/Minecraft-UWP-1.21.114.1-x64.appx   # opens the Install window for it
~/.local/share/pogue/bin/pogue --run Microsoft.MinecraftUWP                    # plays it, keeping its play time
```

### With wine-pogue alone

wine-pogue's runner can play Minecraft without Pogue, as any Wine runner can (Lutris and Heroic too). You do the setup yourself, and versions and launchers are up to you.

1. Download the runner and unpack it:

   ```bash
   mkdir -p ~/Games/wine-pogue && cd ~/Games/wine-pogue
   curl -L https://github.com/geoffwoollams/wine-pogue/releases/latest/download/wine-pogue-runner-x86_64.tar.xz | tar -xJ
   ```

   This makes one folder, `wine-<version>` (for example `wine-12.0-rc2-pogue18`).

2. Unpack the `.appx` with the runner's own helper. It prints the folder it unpacked into:

   ```bash
   python3 ~/Games/wine-pogue/wine-*/share/wine/uwp/uwptool.py extract-package \
       ~/Downloads/Minecraft-UWP-1.21.114.1-x64.appx ~/Games/UWP/1.21.114
   ```

3. Start it in a Wine prefix of its own:

   ```bash
   WINEPREFIX=~/Games/prefixes/minecraft-1.21.114 WINE_UWP_GAMERTAG=YourName \
       ~/Games/wine-pogue/wine-*/bin/wine ~/Games/UWP/1.21.114/Microsoft.MinecraftUWP/Minecraft.Windows.exe
   ```

The first start downloads the Microsoft frameworks Minecraft needs into `~/.local/share/wine-pogue/frameworks` (shared with Pogue). `WINE_UWP_GAMERTAG` is your player name; the in-game menu works here too.

For another version, unpack it into a different folder and give it a different `WINEPREFIX`: its worlds and settings live in the prefix, so each version keeps its own. `extract-package` replaces an older version unpacked into the same folder.

To update the runner later, unpack the new release beside the old one and use its `bin/wine`.
