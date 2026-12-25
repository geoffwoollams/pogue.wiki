# FAQ

### What does Pogue run?

- **Windows games and apps from every era**: DOS games, Windows 3.x programs, whole Windows installs from 1.0 to NT 4.0, Windows 95 and 98 games, other Windows games and programs, Microsoft Store (UWP) apps and games, Windows 8 apps, Windows Phone games and GDK games such as Minecraft for Windows.
- **[Xbox](Xbox-games)** and Xbox 360 games.
- **[PlayStation](PlayStation-games)**, PlayStation 2, PlayStation 3 and PSP games.
- **[Nintendo and Sega](Nintendo-and-Sega-games)** games, from the NES and Master System to the Wii and Dreamcast.
- **[Classic adventures, Flash and Linux](Adventures-Flash-and-Linux-games)** games.
- **[Android](Android-games)** games.

Pogue 0.8.0 and older only have the first of these. See [Adding games](Adding-games).

### Which games work?

Lots, but not all. For Windows games, wine-pogue keeps a list of [tested apps](https://github.com/geoffwoollams/wine-pogue/wiki/Tested-apps) with how each one does. If a game doesn't work, see [Troubleshooting](Troubleshooting).

### Where do I get Store app packages?

Pogue doesn't download apps; it installs the ones you have:

- package files (`.appx`, `.msix` and their bundles) you've downloaded, such as Minecraft's with [Bedrock Downloader](https://github.com/geoffwoollams/bedrock-downloader) (see [Minecraft Bedrock](Minecraft-Bedrock));
- an app's installed folder copied from a Windows PC (the one with `AppxManifest.xml`);
- install discs, or their images.

Encrypted Store downloads (`.eappx`, `.emsix`) can't be used.

### Do I need files from a console?

Only for the PlayStation 2, whose games need the BIOS of a PlayStation 2 of your own. PlayStation 3 games need the console's software, which Pogue downloads from Sony by itself. The others need nothing. See [PlayStation games](PlayStation-games#the-playstation-2-bios).

### Can I play with friends?

Yes, in games that have a LAN, System Link or link cable mode: on one network, over a VPN such as Tailscale, or two to four players at one computer. Pogue shows who is there and lets you invite them. See [Playing together](Playing-together). DOS games have [a network play of their own](DOS-games#network-play-ipx).

### Does a Store game need the Microsoft Store, a Microsoft account or the internet?

No. wine-pogue answers the game's licence check on your own computer, and signs you in to Xbox Live as an offline player (your gamertag, picture and Minecraft skin are in **Settings**, **Player profile**, which Pogue 0.8.0 calls **Xbox Live**). Nothing reaches Microsoft, and games start with the network unplugged. LAN and direct-connect multiplayer still work.

### What's the difference between Wine and wine-pogue?

[wine-pogue](https://github.com/geoffwoollams/wine-pogue) is Wine with a lot added: what Store apps need (their app model, thousands of Windows Runtime classes, offline licences and Xbox Live), Windows Phone and GDK games, its own DOSBox-X for DOS games, full-screen sharp Windows 3.x programs with their music, controller support in every kind of game, and the in-game menu. It comes with DXVK and vkd3d-proton (Direct3D 10 to 12 on Vulkan). Pogue downloads it and keeps it up to date for you.

### Can I use Proton instead?

For Windows games, yes: in a game's options, **Run it with**, **Proton (umu-run)**. It's offered when `umu-run` is installed (Lutris comes with it). Store apps, phone games, DOS and Windows 3.x games run on wine-pogue, which has what they need.

### Does it work on a Steam Deck?

Yes. Pogue opens fullscreen and works entirely with the Deck's controls. **Add to Steam** puts your games in Steam's library for Gaming Mode, and the in-game menu (View and B) works there too. See [Getting started](Getting-started#steam-deck-and-steams-gaming-mode).

### Can I use wine-pogue in Lutris, Heroic or Bottles?

Yes. wine-pogue's runners are ordinary Wine runners; its [README](https://github.com/geoffwoollams/wine-pogue#lutris-heroic-and-other-launchers) explains how to add them. Pogue can also show your Steam, Lutris, Heroic and Bottles games in its own library (**Settings**, **General**, **Games from other launchers**).

### Which runner should I pick?

None: Pogue picks the right [runner](Runners) for each game by itself.

Only Pogue 0.8.0 and older have a choice, of three wine-pogue runners. There, take the **Standard** one, unless a game shows web pages inside it: then **With web views (Wine Gecko)**. **64-bit only** is the smallest, but can't run 32-bit, DOS or Windows 3.x games. Pogue offers the web views runner by itself when a game needs it. See [Getting started](Getting-started#the-runners).

### How do I quit a game that has no Quit?

Press **View** and **B** together on a controller (or **Shift+Esc**) and choose **Quit Game**, or move the mouse to the very top of the screen, then down onto the small tab that appears there, and click the **✕** on the title bar that slides down. See [Controllers and the in-game menu](Controllers-and-the-in-game-menu).

### Can I keep two versions of a game?

Yes, each with its own saves and settings. See [Saves and versions](Saves-and-versions).

### Can I play on a computer without internet?

Yes: make an [offline installer](Offline-installer) on a computer with internet. To move one game to a computer without Pogue, see [Standalone games and .pogue files](Standalone-games-and-pogue-files).

### Does Pogue send anything about me?

To its developer, only if you choose to: crash reports when you send them (or turn on sending them automatically), and analytics if you turn them on. Both are described on [Troubleshooting](Troubleshooting#crash-reports).

Players on your own network and VPNs see your gamertag, your picture and what you play only if you turn that on: see [Playing nearby](Playing-together#playing-nearby).

Games that ask where you are (Weather, maps) get your location, which Pogue looks up when it has none, using your desktop's location service or else beaconDB, with place names from OpenStreetMap. **Settings**, **General**, **Location** shows it, lets you choose a town or city instead, or **Clear** it, after which games are told location is off and Pogue doesn't look again.

### Does Pogue need root, or change my system?

No, with one exception. Everything lives in your home folder: Pogue and its console games' saves in `~/.local/share/pogue`, wine-pogue's data in `~/.local/share/wine-pogue`, Android and its games in `~/.local/share/waydroid-pogue`, and the games it installs in `~/Games/Pogue`.

The exception is [Android games](Android-games#one-step-once): some computers need one change to the system for them, once. Pogue says what it is, and your desktop asks for your password.

### How do I say it?

Like *vogue*. Pogue used to be called wine-uwp-gui and UWP Launcher, and wine-pogue used to be wine-uwp.
