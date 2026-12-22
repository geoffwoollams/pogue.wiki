# Offline installer

Normally Pogue downloads wine-pogue, the frameworks and everything else games need the first time it starts. For a computer with no internet (or a slow one), you can instead make one installer file on a computer that has internet, carry it over, and install everything from it.

The result is exactly what a normal install leaves once it has downloaded everything, so Pogue and wine-pogue update as usual later, whenever that computer does get online.

It's made with a script from Pogue's source, so this is one of the few things that needs a terminal. The installer carries files from Microsoft and others that Pogue normally downloads for you, so keep it for your own computers.

## What's in it

`PogueOffline.sh` is one file holding, each checked against its SHA-256:

- **Pogue**: the latest release.
- **wine-pogue's runner** (`wine-pogue-runner`, the latest release), for x86-64 computers. It has everything in it, Electron for the web pages in games included.
- **Everything wine-pogue downloads**: the Microsoft frameworks Store apps use (VC++ runtimes, .NET Native, WinUI, the Windows App Runtime), the .NET runtime, the Windows 3.x runtimes, DOSBox-X, OpenH264, a newer Electron than the runner's when there is one, and the rest of wine-pogue's downloads.
- **The known games list** and every picture in it.
- **The font for Chinese, Japanese and Korean**, in case you use Pogue in one of those [languages](Languages).

## Making it

You need, on a computer with internet: `git`, `curl`, `python3`, `xz`, `tar` and `sha256sum`, and copies of both Pogue's and wine-pogue's source.

1. Get the two repositories:

   ```bash
   git clone https://github.com/geoffwoollams/pogue.git
   git clone https://github.com/geoffwoollams/wine-pogue.git
   ```

2. Run the script from Pogue's folder, telling it where wine-pogue is:

   ```bash
   cd pogue
   WINE_POGUE_SRC=../wine-pogue scripts/make-offline.sh
   ```

It downloads what it needs, keeps the downloads in `dist/offline-cache/` so running it again later only fetches what changed, and writes the installer to **`dist/offline/PogueOffline.sh`**. Each run replaces the previous installer, so only the newest is kept.

`scripts/make-offline.sh --help` lists its options: `--pogue FILE` and `--runner FILE` put a Pogue build or a runner archive of your own in instead of the published ones.

## Installing from it

1. Copy `PogueOffline.sh` to the other computer (a USB stick works well).
2. Check the file arrived whole, and see what it would do:

   ```bash
   chmod +x PogueOffline.sh
   ./PogueOffline.sh --check
   ```

   It checks its own checksum and lists what it would install or replace, without changing anything.
3. Install:

   ```bash
   ./PogueOffline.sh
   ```

It installs Pogue (in your applications menu under **Games**, as usual), unpacks the runner, puts every framework, runtime and picture where Pogue and wine-pogue keep their downloads, and runs Pogue's first setup (its Wine prefixes, the Windows 3.x runtimes, DOSBox-X). On a new install it then starts Pogue; `--no-start` leaves that to you.

The other computer needs `python3`, `xz`, `tar`, `sha256sum`, `awk` and `sort`, which most distributions have already.

## Updating an existing install

Running a newer `PogueOffline.sh` on a computer that already has Pogue brings it up to date: a newer Pogue replaces the old one, the new runner is installed, and the runners of older versions are removed so games start on the new one. It never installs an older Pogue or wine-pogue than the one already there.
