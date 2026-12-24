# Sending games to another Pogue

Send games, or only their saves, straight to Pogue on another computer on the same network. They are set up there as they were here. Windows and DOS games and Store apps can be sent. Console games can only be sent to a player you [invite to play](Playing-together#playing-nearby).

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

A game's runner comes along if it isn't there. If the connection is cut, the transfer goes on where it stopped.

## Good to know

- Everything is encrypted, and every file is checked before the games are set up.
- **Settings**, **Network** has this computer's name, whether other Pogues find it (**Let other Pogues on this network find me**), and the computers you trust.
- If the other computer isn't listed, look at the [firewall](Playing-together#ports-and-firewalls) and name it in **Settings**, **Network**, **Computers that aren't found**.
