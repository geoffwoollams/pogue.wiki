# Minecraft Bedrock

Pogue plays Minecraft for Windows (Bedrock Edition): the UWP versions, up to 1.21.114, from their `.appx` packages, and the newer GDK versions (1.21.120 on) from a copy installed on Windows. You can keep several versions side by side, play LAN games, wear your own skin, and chat with a controller.

## What works

| | UWP (up to 1.21.114) | GDK (1.21.120 on) |
|---|---|---|
| Single player | ✅ | ✅ |
| LAN games, hosting and joining | ✅ | ✅ |
| Servers | ✅ those that don't check Microsoft accounts | ❌ |
| Your name and skin from Pogue | ✅ | ✅ |
| Marketplace, Realms | ❌ | ❌ |

You're signed in with an offline account on your own PC, so all of this works without internet or a Microsoft account. See [LAN play](#lan-play) and [Servers](#servers).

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

Before the first start, set your name and skin (see [Your player](#your-player)). Minecraft keeps the name it gets on its first start, so changing the gamertag later doesn't rename you in a world you've already played; Minecraft's own settings can.

Minecraft starts full screen. Its own `.mcpack` and `.mcworld` files, and `minecraft://` links, open in it from your file manager and browser.

## Your player

Set who you are in Minecraft in Pogue's **Settings**, **Player profile**. It's used by the UWP and GDK versions alike:

- **Gamertag**: your player name, also in LAN games. Left empty, it's your first name.
- **Minecraft skin**: **Choose a skin…** takes a skin PNG (64×64, 64×32 or 128×128), with classic or slim arms. You wear it from the next start, and other players on your network see it.
- **Profile picture**: the picture of your offline Xbox account.

You can also change your look in Minecraft's own Dressing Room, and it's kept. Pogue's skin is only put on again when you choose another one in Pogue.

If someone sees you as Steve or Alex, they need to turn off **Only show trusted skins** in Minecraft's settings on their device.

## Several versions side by side

Want 1.21 and 1.19, or an old 1.0 for nostalgia? Drop another version's `.appx` on Pogue. The **Install** window sees Minecraft is set up already and offers:

- **Update … to this one, keeping its saves**: replaces that version, or
- **Add it as a new version, …, ready beside the others: its own prefix, saves, settings and logs**: keeps both.

Choose the second to keep both. Each version is its own entry in the library, with **its own worlds, settings and logs**, so an old version never sees (or upgrades) a newer version's worlds. You can also use **Add a version…** in Minecraft's sidebar. More on this in [Saves and versions](Saves-and-versions).

In the UWP versions, your worlds are in Minecraft's saves folder: click **Saves** in its sidebar, then open `LocalState/games/com.mojang/minecraftWorlds`.

## LAN play

LAN games work, as on Windows:

1. One player opens a world, with **Multiplayer** and **Visible to LAN Players** on in its settings (Minecraft's own options).
2. The others press **Play**. The game appears among their worlds, marked as a LAN world (older versions list it under **Friends**).

Everyone needs to be on the same network and on the same version of Minecraft. Don't tick **Block all network access** in Minecraft's options: that cuts LAN games off too.

Phones and tablets signed in to a real account can join a world you host. It doesn't work the other way round: their worlds only let in players with a real account.

In the UWP versions, other Pogue players on your network with Minecraft open also show as online friends.

## Servers

**UWP versions** can join servers that don't check Microsoft accounts, such as your own Bedrock server with `online-mode=false`. In **Play**, **Servers**, press **Add server** and give its address and port. The server has to be the same version as your game.

**GDK versions** can't join servers from the **Servers** tab. A Bedrock server on your own network (Mojang's server software, with `online-mode=false`) does show up among your worlds, like a LAN game, and can be joined there.

The big public servers (The Hive, CubeCraft and so on) check for a real Microsoft account, so neither can join them. Realms and the Marketplace need Microsoft's servers, which are never contacted.

## Chatting with a controller

Press **View** and **B** together (or **Shift+Esc**) for the in-game menu and choose **Keyboard**. Type with the D-pad or stick and **A**; **X** deletes, **Y** is a space, **Start** is done.

Minecraft keeps running behind the menu (its **Pause Game** is Off from the start), so a LAN game or server doesn't stop for everyone else while you type, and your chat line appears in the game as you write it. If you'd rather have it pause, switch **Pause Game** to On in the menu: Pogue remembers that for Minecraft.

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
