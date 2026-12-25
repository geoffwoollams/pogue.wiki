# Adding games

There are two ways to add anything:

- **Drop it on Pogue's window**: a package file, an installer, a game's program, a game's folder, a disc image, a console, Android or Linux game, or a `.pogue` file. Pogue works out what it is.
- Or use **+ Install** in the top bar, which has an entry for each kind:
  - **From a package file (.appx, .msix, bundles)…**
  - **From a package folder…**
  - **From a disc image (.iso, .cue/.bin, .mdf, .nrg…)…**
  - **A Windows game: run its installer (.exe, .msi)…**
  - **A Windows game: its installed folder…**
  - **A Windows game: its program (.exe)…**
  - **An Android game (.apk, .xapk, .apks, .apkm)…**
  - **A console game: its file, disc image or package…**
  - **Console games: a folder with one or more…**
  - **Old Windows from a folder: setup disk files, a CD's files or an installed Windows…**
  - **Old Windows from an image file: a CD (.iso), floppy (.img) or hard disk image…**
  - **Look for games already on this PC**

Pogue 0.8.0 and older don't have the Android and console entries, and word the ones for old Windows a little differently.

You can drop several things at once. Each becomes a game of its own, and anything Pogue needs to ask about is asked one at a time.

## Microsoft Store apps (UWP)

Pogue installs Store apps and games from:

- a **package file**: `.appx`, `.msix`, `.appxbundle` or `.msixbundle`, or a Windows Phone `.xap`;
- an **unpacked package folder**: the folder with `AppxManifest.xml` in it, such as an app's folder copied from a Windows PC;
- a **folder of package files**, as some downloads come (a package for each kind of PC and a `Dependencies` folder): Pogue picks the right one;
- a **disc image** with a package on it.

Once Pogue is installed, you can also just double-click a package file in your file manager.

The **Install** window shows the app's name and version, and **Add a launcher to the applications menu and the desktop** if you'd like one. A package file is unpacked once into wine-pogue's own folder and the file itself is left alone. A package folder is used where it is, so keep it there.

The frameworks apps depend on (the VC++ runtime, .NET Native, WinUI) are downloaded at Pogue's first setup. If an app needs one that only a Windows PC has, it says so in the sidebar, with buttons to import it from a file or a folder.

Encrypted Store downloads (`.eappx`, `.emsix`) can't be used; Pogue says so if you drop one.

### Already set up?

If you install a version of an app you already have, Pogue asks what to do with it:

- **Update … to this one, keeping its saves**, or
- **Add it as a new version, …, ready beside the others: its own prefix, saves, settings and logs**.

See [Saves and versions](Saves-and-versions).

### GDK games (Minecraft for Windows)

GDK games, such as Minecraft for Windows from version 1.21.120 on, are added from the game's folder as Windows installed it (the one with `MicrosoftGame.config`), or a zip of it. Their `.msixvc` downloads are encrypted and only Windows can unpack them: if you drop one, Pogue explains how to install it on Windows and copy it out with Bedrock Downloader's [`gdk-export.ps1`](https://github.com/geoffwoollams/bedrock-downloader/blob/main/scripts/gdk-export.ps1). See [Minecraft Bedrock](Minecraft-Bedrock).

## Windows games and programs

Drop the game's **installer** (`.exe`, `.msi`), its **program**, or the **folder** it's installed in, or use the **+ Install** entries for each.

When you drop an `.exe`, the **Add a Windows game or app** window asks:

- **It's an installer: run it, then add the game it installs**: the installer opens in its own window. Install to the folder it suggests; when it's done, Pogue finds what it installed from the shortcuts and folders it added, and offers the game's program first. If it can't tell, it asks **Which of these is the game?**
- **It's the game itself: add it as it is**: the game's files stay where they are.

You can also set its **Name**, choose **Run it with** (see below) and **Add a launcher to the applications menu**.

Some useful details:

- Installed games share one Wine prefix, `~/.local/share/pogue/prefixes/default`. A game you add from a folder inside another prefix (a Lutris one, say) runs in that prefix.
- A folder holding several games (all the Windows Entertainment Packs in one folder, for example) adds each game separately, leaving out setup, help and order-form programs.
- A folder whose only programs are installers (`SETUP.EXE`, `INSTALL.EXE`) runs the installer first.
- A folder named the way game archives name them, such as `Doom (1993)(Id Software)`, gives the game a tidy name.

**Run it with** chooses between **wine-pogue's Wine** (with DXVK and vkd3d-proton for Direct3D 10 to 12) and **Proton (umu-run)**, which suits some games better. Proton is only offered when `umu-run` is installed (Lutris has it); it downloads itself the first time.

Each Windows game has options in its sidebar: **Windows version:** for games that refuse to start on a newer Windows, **256-colour screen** for Windows 95-era games with wrong colours, **Program to start:** to start a launcher or another program in its folder instead, **Arguments:**, **Mouse pointer:**, **Choose icon…**, the frame rate counter, MangoHud, GameMode and environment variables.

**Title bar:** says where a Windows game has Pogue's title bar: **Everywhere**, **Only in windows**, **Only over full screen games** or **Off**. In a window, programs have it, while a game that draws with OpenGL, Vulkan or Direct3D keeps your desktop's frame. Over a full screen game, rest the pointer at the top edge, then move it onto the small tab that appears. Pogue 0.8.0 and older don't have this.

## Install discs and disc images

Drop a disc image: `.iso`, `.cue`/`.bin`, `.mdf`/`.mds`, `.ccd`/`.img`, `.nrg` or `.udf`. Pogue reads it itself (no extra tools needed) and shows **Install from …** with what it found:

- a Store package on the disc: **Install … (package file)**;
- an installer: **Run the installer**. It runs with the disc as drive D:, in a prefix of the game's own under `~/Games/Pogue/<game>`. Install to the folder it suggests; Pogue finds the game afterwards.

## DOS games

Drop the game's program (`.exe`, or a DOS `.com`) on the window, as for any Windows game. Pogue recognises it as a DOS game, names it, and runs it in wine-pogue's own DOSBox-X: full screen, a CRT-style picture, sound and music, at a speed suited to the game's year. In Pogue 0.8.0 and older, DOS games need the standard runner or the one with web views, not the 64-bit only one.

Each DOS game has **DOS settings** and **Controller** sections in its sidebar. All about them: [DOS games](DOS-games).

If the game came on a CD, choose its image under **CD image:** in its options: DOS games find it as drive D:, with its CD music.

## Windows 3.x programs

Drop the program's `.exe`. Pogue names it from the name the program gives itself (Ski Free, Chip's Challenge, Kye ...), takes its icon, and runs it full screen and scaled up sharp on the 256-colour display it was made for, with MIDI music.

Windows 3.x games and DOS games share one prefix, `~/.local/share/pogue/prefixes/retro`: one C: drive, as they were made for. Their sidebar has a **Controller** section, and their options **Start in a window**, **Keep its original size when enlarged** and **Scale in full screen:**. Like DOS games, they can't use the 64-bit only runner of Pogue 0.8.0 and older.

## Whole Windows installs

Pogue can also add a whole old Windows: an installed copy's folder, a hard disk image, or its setup floppies or CD to install it from. It boots in DOSBox-X like a PC of its time. This has a page of its own: [Old Windows](Old-Windows).

## Console games

Drop a disc image, a game's folder or a package, or a folder with many of them. Pogue tells the consoles apart by what is on the disc. The files stay where they are, and have to stay there.

| Console | What you can add | More |
|---|---|---|
| Xbox | `.iso`, `.xiso`, `.cci`, `.chd`, or a folder with `default.xbe` | [Xbox games](Xbox-games) |
| Xbox 360 | `.iso`, a folder with `default.xex`, or a Games on Demand or Xbox Live Arcade package | [Xbox games](Xbox-games) |
| PlayStation | `.cue` with its `.bin` files, `.bin`, `.img`, `.chd`, `.pbp` | [PlayStation games](PlayStation-games) |
| PlayStation 2 | `.iso`, `.chd`, `.cso`, `.zso`. **These need [a BIOS](PlayStation-games#the-playstation-2-bios), which you bring** | [PlayStation games](PlayStation-games) |
| PlayStation 3 | a disc's folder, `.iso`, `.pkg` | [PlayStation games](PlayStation-games) |
| PSP | `.iso`, `.cso`, `.chd`, `.pbp`, or a folder with an `EBOOT.PBP` | [PlayStation games](PlayStation-games) |
| GameCube, Wii | `.iso`, `.gcm`, `.rvz`, `.wia`, `.wbfs`, `.ciso`, `.gcz`, `.wad`, `.dol` | [Nintendo and Sega games](Nintendo-and-Sega-games) |
| Nintendo DS | `.nds`, or a `.zip` or `.7z` with one in it | [Nintendo and Sega games](Nintendo-and-Sega-games) |
| Dreamcast | `.gdi`, `.chd`, `.cue`, `.cdi`, `.m3u` | [Nintendo and Sega games](Nintendo-and-Sega-games) |
| Older consoles | `.nes`, `.sfc`, `.smc`, `.z64`, `.n64`, `.v64`, `.gb`, `.gbc`, `.gba`, `.md`, `.gen`, `.bin`, `.sms`, or a `.zip` or `.7z` with one in it | [Nintendo and Sega games](Nintendo-and-Sega-games) |

Drop all the discs of a game on several, and they become one game in the library.

Pogue 0.8.0 and older don't have this.

## Classic adventures, Flash and Linux games

Drop an adventure's folder, a `.swf` or `.dcr` file, or an AppImage, a program or the folder of a Linux game. See [Adventures, Flash and Linux games](Adventures-Flash-and-Linux-games). Pogue 0.8.0 and older don't have this.

## Folders with games

In **Settings**, **Library** you can choose folders that Pogue looks through when it starts and while it is open, also on a USB disk or a network share.

- **Console games are added by themselves** and stay where they are.
- Packages, installers and PC games are listed, for you to install.
- When a folder is away, its games are greyed until it is back. None is lost.
- A game you removed isn't added again until you say so.

Pogue 0.8.0 and older don't have this.

## Android games

Drop an `.apk`, `.xapk`, `.apks` or `.apkm`. See [Android games](Android-games). Pogue 0.8.0 and older don't have this.

## Games already on this PC

**+ Install**, **Look for games already on this PC** looks in `~/Games` and Lutris's prefixes for Store apps that aren't set up yet, and lists them in **Games found on this PC**. Tick the ones to add; their files stay where they are.

## Games from other launchers

Pogue can show what **Steam**, **Lutris**, **Heroic** (Epic, GOG, Amazon and its own) and **Bottles** have installed, right in your library, without importing anything. Tick them in **Settings**, **General**, **Games from other launchers** (or on the first start's page).

- They're kept up to date by themselves: install or uninstall a game there and it appears or disappears here.
- **Play** starts the game through its launcher, without the launcher's window. Play time counts and **Stop** works.
- **Uninstall…** hands over to the launcher. Or use **Hide from the library**.
- The filter's **External** shows only these.

## .pogue files

A `.pogue` file is a bundle of games exported from Pogue on another computer. Drop it on the window (or double-click it) and choose which games to add. See [Standalone games and .pogue files](Standalone-games-and-pogue-files).

## Names, icons and artwork

- **The known games list**: Pogue keeps a list of games it knows, fetched each time the library opens. A game found in it gets its proper name (`GAUNTLET.EXE` becomes *Gauntlet II*), the options it plays best with, notes in its sidebar, and pictures: an icon, a banner for the top of its sidebar, and a cover for Steam's library. Only what you haven't changed is filled in.
- **Store apps** bring their own logos. **Windows games** take the icon from their program.
- **Choose icon…** in a Windows, DOS or Windows 3.x game's options sets a picture of your own (PNG, JPEG, ICO or BMP); **Default icon** puts the original back.
- **Rename…** in the game menu changes the name shown in Pogue.
- **Add to Steam** takes the game's artwork with it.

## Launchers, links and file types

- **Add a menu launcher** (or **Add a menu and desktop launcher** for Store apps) in the game menu puts the game in your applications menu. **Settings**, **General**, **Add new games to the applications menu** sets what the install windows start with.
- Every game has a short **ID** in its sidebar. Click it to copy a `pogue://run/<id>` link that starts the game from a browser, a desktop shortcut or a terminal.
- Store apps that open files or links (Minecraft's `.mcpack` and `.mcworld` files and `minecraft://` links, say) open them from your file manager and browser. **Settings**, **Files and links** lists them and chooses which app opens each.
