# Troubleshooting

## A game won't start, or stops straight away

When a game you started from Pogue crashes or stops early, a red notice appears at the top of the library: **… crashed.**, **… didn't start: …** or **… stopped with exit status …**. It has:

- **View log**: what Wine and the game wrote while it ran.
- **View backtrace**: after a crash, where it crashed.
- **Submit Crash Report**: sends the report to Pogue's developer (see [Crash reports](#crash-reports) below).

### The "didn't run" window

A game started from a menu launcher, a desktop shortcut or Steam has no library to show a notice in, so a small window opens instead: **… didn't run**, with **Open the log**, **Open the backtrace** (after a crash), **Submit Crash Report** and **Open Pogue**. It closes by itself after 20 seconds (the button counts down: **Close (20)**), so you're never stuck on it on a TV or in Steam's Gaming Mode. Click anywhere or press a key and it stays open.

You may also see:

- **… isn't set up**: the game was removed. Open Pogue to install it again.
- **wine-pogue isn't installed**: open Pogue once; it downloads the runner, then games start from launchers too.

## Logs

Every game's sidebar has:

- **Last log**: the log of its last run. (**No log yet** if it hasn't run.)
- **Crash backtrace**: after a crash.
- **Copy problem report**: the versions of Pogue, wine-pogue and the game, the end of the last log and the backtrace, ready to paste into a bug report.
- **Submit last log**: for a game that went wrong without an error (it froze, showed nothing, or misbehaved).

The same are in its game menu: **View the last log**, **View the crash backtrace**, **Copy a problem report** and **Submit the last log to the developer…**.

The logs themselves are kept in `~/.local/share/wine-pogue/logs/` (Store apps) and `~/.local/share/pogue/logs/` (Windows, Xbox, PlayStation and Android games, and games from other launchers). The last line of a log says how the game ended.

## Crash reports

A crash report tells Pogue's developer why one game failed on one computer. Nothing is sent unless you choose to:

- **Submit Crash Report** on a crash notice or the "didn't run" window sends that one.
- **Submit last log** asks first (**Send the last log of …?**), with a box for a few words on what happened, then **Send**.
- **Settings**, **General**, **Send crash reports to the developer automatically** (also on the first start's page) sends them without asking. It's off unless you turn it on.
- In [arcade mode](Arcade-mode) reports go to Pogue Manager, and only from there to the developer.

A report holds what you wrote, if anything, and:

- **the game**: its name, package and version, how it's set up, its options in Pogue, how its last run ended, and the versions of Pogue and wine-pogue;
- **the game's files**: whether they still match the package's own list, and the names, sizes and checksums of its programs and libraries (not their contents);
- **the log and backtrace** of the run (very long logs are cut to their beginning and end; a log holds whatever the game wrote into it);
- **your system**, as analytics describe it (below), plus the file system and free space where the game and its prefix are.

Your home folder is written as `~` and your user name as `<user>` everywhere, your computer is identified only by a code made from its machine ID (not the ID itself), and reports are always in English.

## Analytics

Analytics are **off unless you turn them on**: **Settings**, **General**, **Send analytics each time Pogue opens** (or **Send analytics** on the first start's page). **Show what's sent**, next to the switch, opens exactly what would be sent right now.

When on, each time Pogue opens it sends, in the background:

- **this computer**: the distribution, kernel, kind of device (desktop, laptop, Steam Deck ...), CPU, memory, graphics cards and drivers, screens, desktop, controllers, Pogue's language and the system's, the time zone, and the versions of the things games depend on (Mesa or NVIDIA's driver, Vulkan, gamescope ...);
- **Pogue**: its version, wine-pogue's, and the settings you changed (not your gamertag, picture, location or window size);
- **the games set up in Pogue** (not other launchers' games): each one's name, version, program checksum, how often and how long it was played, how its last run ended, its runner and the options you changed.

Never your name, gamertag, location, saves, screenshots or files. When nothing has changed since last time, only a short "still here" is sent. It helps decide what to fix first, which games to add to the known games list and which languages to translate well.

To turn them off, untick **Send analytics each time Pogue opens**.

## Console games

This needs Pogue 0.9.0 or later.

### Computers that don't find each other

Check these in order. Each is explained in [Playing together](Playing-together#when-a-computer-isnt-found):

1. The game is in its own System Link, LAN or link cable mode on both computers.
2. Both have the same edition of the game, with the same updates.
3. The [firewall](Playing-together#ports-and-firewalls) of each lets the game in.
4. Still nothing: enter the other computer's address in **Settings**, **Network**, **Computers that aren't found**, on one of the two.

### Slow console games

Xbox 360 and PlayStation 3 games ask the most of a computer, and some are too slow on any but the fastest.

- Set **Resolution** to **1x** in the game's **Options**. This helps when the graphics card is what is too slow.
- Turn off the patches you ticked, above all those for a higher frame rate.
- PlayStation 3: untick **Smooth edges**. Setting **Processor** to **Fast** helps some games and breaks others, so set it back if the game misbehaves.
- PlayStation 2: set **Accuracy** to **Normal** or **Fast**.
- On a laptop, plug in the charger. If it has two graphics cards, choose **The fast one** in **Settings**, **Consoles**.
- With several players at one computer, play with fewer. Every player's game takes as much as the first.

Short stops the first time something is drawn are normal, and get rarer as you play.

### The first start of a PlayStation 3 game takes minutes

The game is made ready for your computer, with a bar that shows how far it is. Let it finish: later starts take seconds. It happens again after an update of ps3-pogue or of the graphics driver.

### What Pogue says

| Message | What to do |
|---|---|
| "this disc image is damaged or incomplete" | Make the image again from your disc |
| "its files aren't where they were" | The game's files were moved or deleted. Put them back, or drop them on Pogue where they are now |
| "this disc image is encrypted, and its key isn't beside it" | PlayStation 3: put the key beside the image, with the same name, ending in `.dkey` or `.key` |
| "PlayStation 2 games need the BIOS of a PlayStation 2" | [Add yours](PlayStation-games#the-playstation-2-bios) |
| "the graphics card can't run it", or "the graphics card or its driver is too old" | Install the newest driver for it. See [what each console needs](Runners#what-the-computer-needs) |
| "this game needs the console's own BIOS" | Games of the Famicom Disk System, and a few of the Dreamcast, can't be played in Pogue |
| "this computer's Linux is too old to keep such games away from your files" | Flash and Shockwave games need Linux 5.13 or newer |
| "another … game is running: close it first" | One game of a console runs at a time. **Several players…** is for more players |
| "player …'s controller isn't plugged in" | Plug it in, or choose another in **Several players…** |

More on what to try: [When a game doesn't start](Console-games#when-a-game-doesnt-start). Android games have [a list of their own](Android-games#if-something-goes-wrong).

## Common fixes

These are for Windows and DOS games.

| What happens | Try |
|---|---|
| Web pages inside a game (ads, news, sign-in or help pages) are blank | Update wine-pogue: **Settings**, **Updates**, **Check for updates**. Its older runners showed web pages only with the web views one chosen. Ads also stay empty while the game's **Block ads** option is on. |
| "… is a 32-bit game and the 64-bit-only runner can't run it" | You still have the 64-bit only runner of an older version. Update wine-pogue: **Settings**, **Updates**, **Check for updates**. |
| No game opens a window; Pogue says "There's no X11 display" | Install Xwayland (the `xwayland` or `xorg-xwayland` package), or turn it on in your desktop's settings, then restart Pogue. |
| An old Windows game says it needs Windows 95 (or another version) | Its options, **Windows version:**. |
| A Windows 95-era game has wrong colours, or its pointer leaves trails | Tick **256-colour screen** in its options. |
| A Windows game runs badly on wine-pogue | Try **Run it with**, **Proton (umu-run)**, if you have `umu-run` (Lutris has it). |
| A DOS game runs far too fast, or stutters | **DOS settings**, **PC speed:**. See [DOS games](DOS-games). |
| A Store app keeps waiting for its online services | Tick **Report no internet connection to the app**, or **Block all network access**, in its options. |
| A Store app shows ads you'd rather not see | Tick **Block ads** in its options. |
| A Store app says a framework is missing | Use **Import a file…** or **Import a folder…** (sidebar), with the framework copied from a Windows PC. |
| "The package folder it was set up from is gone" | You moved or deleted its folder. **Choose its folder…** where it is now, or **Remove…** it. |
| A game starts on the wrong program (a launcher, say) | **Program to start:** in its options. |
| The mouse pointer sits over the picture, or vanishes | **Mouse pointer:** in its options: **Hidden until the mouse moves**, **Shown** or **Always hidden**. |
| A game should start in a window | Tick **Start in a window** in its options. |

## Other options worth knowing

Each game's options also have **Show the frame rate (DXVK)**, **MangoHud overlay** and **GameMode** (when they're installed), and a box for your own environment variables (`NAME=value`, one per line), which can set any of [wine-pogue's options](https://github.com/geoffwoollams/wine-pogue#options). Options are saved as you change them and used from the game's next start, from menu launchers and Steam too.

## Still stuck?

Check the [tested apps](https://github.com/geoffwoollams/wine-pogue/wiki/Tested-apps) list to see how a game has done so far, then open an issue on [Pogue](https://github.com/geoffwoollams/pogue/issues) or, for a Windows game, [wine-pogue](https://github.com/geoffwoollams/wine-pogue/issues) with **Copy problem report**'s text.
