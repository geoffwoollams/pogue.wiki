# Getting started

## What you need

- A 64-bit Linux computer: x86-64 (Intel and AMD, which is most PCs), or [ARM64](Runners#arm64-computers), which Pogue 0.8.0 and older don't have. Pogue itself runs on almost any distribution; what the games run on needs glibc 2.35 or newer (Ubuntu 22.04, Linux Mint 21, Debian 12, Fedora 36 or anything newer).
- A graphics card with a Vulkan driver (recent Mesa, or NVIDIA's driver).
- Python 3, which nearly every distribution has already.
- On a Wayland desktop, Xwayland (games draw through X11). Pogue tells you if it's missing.

Nothing needs root, and there's nothing to install from your package manager. Android games are the exception: see [what they need](Android-games#what-it-needs). Some console games need more of the computer: see [Runners](Runners#what-the-computer-needs).

## Download and start Pogue

1. Download **`pogue-x86_64`** from the [releases page](https://github.com/geoffwoollams/pogue/releases). On an ARM64 computer (`uname -m` says `aarch64`), take **`pogue-aarch64`** if the release has it.
2. Make it executable: in most file managers, right-click it, open **Properties** and tick "Allow executing file as program" (or similar). Or in a terminal:

   ```bash
   chmod +x ~/Downloads/pogue-x86_64
   ```

3. Double-click it (or run `~/Downloads/pogue-x86_64`).

Pogue installs itself the first time, into `~/.local/share/pogue/bin`, and puts itself in your applications menu under **Games**, beside Lutris and Heroic. From then on, start it from the menu. You can delete the file you downloaded. Pogue also becomes the app that opens `.appx`, `.msix`, bundle and `.pogue` files.

## The first start

### The tutorial

First, **Two things worth knowing**, in two short steps:

- **Closing a game**: games fill the whole screen without a title bar. Move the pointer to the very top of the screen and a title bar slides down, with a close button.
- **The in-game menu**: press **Shift+Esc**, or **View** and **B** together on a controller, to pause the game and open its menu. See [Controllers and the in-game menu](Controllers-and-the-in-game-menu).

Use **Next**, **Back** or **Skip**. With **Don't show this again** ticked (it is at first) you won't see it again; you can bring it back from **Settings**, **About**, **Show the tutorial again**.

### Welcome to Pogue

Then a few choices before your library opens. While you read them, Pogue is already downloading wine-pogue in the background, with its progress shown at the bottom.

- **Your library**
  - **Show games from**: Steam, Lutris, Heroic and Bottles, if Pogue found games in them. Ticked ones show up in your library (see [Adding games](Adding-games#games-from-other-launchers)).
  - **Open .exe and .msi files with wine-pogue**: double-clicking a Windows program in your file manager runs it with wine-pogue. Off unless you tick it.
- **Playing**
  - **Controller and TV mode**: Pogue and its games start fullscreen, for a Steam Deck or a TV. It's ticked for you on a Steam Deck or in Steam's Gaming Mode. **F11** switches back.
- **Updates and reports**
  - **Keep Pogue and wine-pogue up to date**, and **Include pre-releases** if you'd like test versions too.
  - **Send problem reports automatically**: crash reports go to the developer without asking each time. Off unless you tick it.
  - **Send analytics**: off unless you tick it. **Show what's sent** opens exactly what would be sent. What's in them is described on [Troubleshooting](Troubleshooting#analytics).

Click **Start**. Everything here can be changed later in **Settings**.

### First setup

Once wine-pogue is in place, Pogue prepares everything games need, in the background: its Wine prefixes, the Microsoft frameworks Store apps use, the Windows 3.x runtimes, wine-pogue's DOSBox-X for DOS games, and a few other pieces. Each download is checked before it's used. You can add games meanwhile; they start once setup has finished.

Versions after 0.8.0 also download what Xbox, PlayStation and Android games run on. A card at the foot of the library shows how far each kind is, and goes once everything is there. You can fold it to a small button. If it says **Needs a file from you**, that is the [PlayStation 2 BIOS](PlayStation-games#the-playstation-2-bios), which only PlayStation 2 games need.

## The runners

A runner is what a game runs on. Pogue has one for each kind of game, and picks it by itself: wine-pogue for Windows and DOS games, and others for consoles and Android. [Runners](Runners) lists them all, with what they need and where they are kept.

### Pogue 0.8.0 and older: three wine-pogue runners

These versions have a choice of three wine-pogue runners, in **Settings**, **Runner**. Later ones have a single runner that does everything, web pages included, and no such choice. Your games, saves and settings stay as they are when you update.

| In Settings | Download | For |
|---|---|---|
| **Standard** | `wine-pogue-runner` | 64-bit and 32-bit games. In-game web pages (web views, some casual games' ads) stay empty. The usual choice, and the one a new install downloads. |
| **With web views (Wine Gecko)** | `wine-pogue-runner-gecko` | The standard runner plus Wine Gecko, for games that show web pages inside them. About 210 MB more. |
| **64-bit only** | `wine-pogue-runner-64only` | 64-bit games only, without web views. The smallest. It can't run 32-bit, DOS or Windows 3.x games. |

- The one ticked is the default. **Download** fetches another; **Remove** deletes one you don't use (games set to it go back to the default).
- Each game can use a different runner: its **Options** in the sidebar, **Runner:**.
- When you add a game that shows web pages, Pogue offers the runner with web views once (**Web views for …?**), and can download it and set it for that game.

If you build wine-pogue yourself, **Settings**, **Runner**, **A folder of my own …** points every game at your own copy. Pogue never updates that one.

## Updates

On each start Pogue checks for new versions of itself, of wine-pogue and of the other [runners](Runners).

- A new wine-pogue downloads in the background while you keep playing, and is put in place once no game is running. A notice at the top shows its progress.
- A new Pogue downloads, then Pogue restarts into it.
- Games started from a menu launcher or from Steam update the same way first (at most once an hour).

In **Settings**, **Updates**:

- **Install new versions of Pogue and restart into them**, and **Install wine-pogue updates automatically**: untick either to be asked first.
- **After wine-pogue is updated, update every game's prefix at once**: otherwise each game's prefix is updated when it next starts, which makes that one start slower.
- **Update to pre-releases of Pogue and wine-pogue too**: test versions, newer but less tried.
- **Check for updates**: looks right away and says what it found, with a button to install a new version.

## Steam Deck and Steam's Gaming Mode

On a Steam Deck, or in a gamescope session such as Steam's Gaming Mode, Pogue opens fullscreen and **Controller and TV mode** is ticked for you. Everything in Pogue works with the controller (see [Controllers and the in-game menu](Controllers-and-the-in-game-menu)).

To play your Pogue games from Steam's library in Gaming Mode:

1. In Desktop Mode, close Steam completely (Steam rewrites its shortcuts when it exits, so Pogue only changes them while it's closed).
2. In Pogue, select a game and choose **Add to Steam** (in its sidebar under **Launchers**, or in its game menu).
3. Start Steam again: the game is in your library as a non-Steam game, with its artwork.

Games started this way still count play time, update first when needed, and have the in-game menu (View and B). If a game doesn't start, a small window says why; it closes by itself after 20 seconds, so you're never stuck on it with a controller.

**Add to Steam** works with the normal Steam, not the Flatpak one.

## Moving around the library

- The top bar has **+ Install**, the search box, the filter (**All**, **Windows**, **Xbox**, **PlayStation**, **Android**, **External**; in Pogue 0.8.0, **All**, **UWP**, **16-bit**, **Win32**, **External**), **List** or **Grid**, the sort (**Name**, **Last opened**, **Play time**) and the card size.
- Select a game to see it in the sidebar: **Play**, its options, folders, logs and more. **Ctrl+B** hides or shows the sidebar.
- Right-click a game (or press **Space**, or **X**, **Y** or **Start** on a controller) for its game menu: everything you can do with it.
- **F11** switches fullscreen.

## Removing Pogue

**Settings**, **About**, **Remove Pogue from this computer…** takes it out of the menu and removes its program. Your games, their saves and wine-pogue stay where they are, and starting Pogue again puts it back.
