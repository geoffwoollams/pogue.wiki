# Sending games to another Pogue

Send games, or only their saves, straight to Pogue on another computer on the same network. They are set up there as they were here. Windows and DOS games, Store apps and console games can be sent, also with an [invite to play](Playing-together#playing-nearby).

## Sending

1. Open Pogue on both computers.
2. Right-click a game. For several, Ctrl+click them first, then right-click one of them.
3. Choose **Send to another Pogue…** and pick the other computer.
4. Tick **Send their saves too** if you want that. **Send saves to another Pogue…** sends only the saves, for games the other computer has already.
5. The first time, the other computer shows a code of six digits. Type it on the one that sends, so that you know which computer is which. **Always trust this computer** skips this from then on.

## Receiving

Pogue shows what is offered and asks before anything comes. You choose:

- which games to take, and where they go;
- for saves that are there already: replace them (a copy is kept in `~/.local/share/pogue/save-backups`), keep the newer of each file, or keep your own.

If the connection is cut, the transfer goes on where it stopped.

## What goes along

A game comes with everything it needs to be played, so the other computer doesn't have to download it, or even be on the internet:

- its updates, extra content, patches, pictures and the settings you gave it in Pogue;
- what it runs on: wine-pogue, DOSBox-X or the console's runner;
- for Windows games and Store apps, the runtimes and frameworks they need;
- for PlayStation 2 and PlayStation 3 games, the console's BIOS or system software.

Only what the other computer is missing is sent. Its Pogue lists it with the sizes before you accept. A BIOS, system software or runner that is there already is never replaced.

These stay with you: saves (unless you tick them), states, play time, your name and picture, accounts and sign-ins, and network settings. A DOS game that keeps its saves in its own folder takes them along.

**Is it safe?** What games run on is compared with the list of its makers' files. Something else is refused, and downloaded from its makers instead. Without the internet there may be nothing to compare with: Pogue then says so, and you decide. The game itself is a program from somebody else, so take games only from people you trust.

A `.pogue` file saved to disk has no BIOS or system software in it: see [Standalone games and .pogue files](Standalone-games-and-pogue-files).

## Good to know

- Everything is encrypted, and every file is checked before the games are set up.
- **Settings**, **Network** has this computer's name, whether other Pogues find it (**Let other Pogues on this network find me**), and the computers you trust.
- A computer in [arcade mode](Arcade-mode) doesn't send games to other Pogues, or take any from them.
- Both computers need the same version of Pogue for console games.
- If the other computer isn't listed, look at the [firewall](Playing-together#ports-and-firewalls) and name it in **Settings**, **Network**, **Computers that aren't found**.
