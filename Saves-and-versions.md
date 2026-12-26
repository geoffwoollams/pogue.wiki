# Saves and versions

## Where saves live

For a Store app, the quickest way to its saves is the game itself: select it and click **Saves** in its sidebar, or choose **Open the saves folder** in its game menu. The sidebar also shows how much space its **Saves and settings** take. For other games, **Game files** opens the game's folder.

For console, Linux, Flash and adventure games, the folders are on [Console games](Console-games#saves).

Behind those buttons:

| Kind of game | Where its saves are |
|---|---|
| Store apps (UWP) | `~/.local/share/pogue/prefixes/uwp/drive_c/users/<your user name>/AppData/Local/Packages/<the app's package family>/`, as on Windows: `LocalState` holds its files, `Settings` its settings. A Store app added from another launcher's prefix keeps them in that prefix. |
| A Store app's extra versions | The same, inside that version's own prefix: `~/.local/share/pogue/versions/<package>/<version>/prefix/...` |
| Windows games | Wherever the game writes them in its Wine prefix: usually its own folder, or `Documents` or `AppData` under `drive_c/users/<your user name>/`. The prefix is shown in the game's sidebar (**Prefix**); most games use `~/.local/share/pogue/prefixes/default`, and games installed from a disc have one of their own under `~/Games/Pogue`. |
| DOS and Windows 3.x games | Usually in the game's own folder (**Game files** in its sidebar). Windows 3.x games may also keep settings in `C:\WINDOWS` of the shared prefix, `~/.local/share/pogue/prefixes/retro`. |

Because Store app saves are kept the way Windows keeps them, a Store app's `LocalState` folder copied from a Windows PC can go straight into the same place here (close the game first).

## Keeping several versions of a game

Pogue can keep several versions of the same Store app side by side: Minecraft 1.21 and 1.19, say. Each version is its own entry in the library, with **its own prefix, saves, settings and logs**, set up once and ready to play. Nothing is shared between them.

### Adding another version

Any of these work:

- **Drop the other version's package** on Pogue. The **Install** window says the app is set up already and offers:
  - **Update … to this one, keeping its saves**: replace that version with the new one, or
  - **Add it as a new version, …, ready beside the others: its own prefix, saves, settings and logs**: keep both.
- In the game's sidebar or game menu, choose **Add a version…**, then **A package file…** or **A package folder…**.
- **Look for games already on this PC** adds other versions it finds beside the ones you have.

A new version is set up once, straight away, in a prefix of its own (a few hundred MB), so it starts with no waiting later.

### Removing a version

Use **Uninstall…** on that version's entry. Its saves and settings are only deleted if you tick **Also delete its saves and settings**.

## Earlier saves

Pogue copies a game's saves when it has closed and they have changed. **Earlier saves…** in the sidebar lists the copies of a console game or a Store app, with **Go back to this** beside each. What is there now is copied first, so you can return to it.

Pogue keeps the ten newest copies, the last of each of the 14 newest days and of the 12 newest months you played, and every one you tick **Keep** for. A game's copies take up to 1 GB. Saves of Windows, DOS and Android games aren't copied. This needs Pogue 0.9.0 or later.

## Keeping saves safe

Uninstalling a game never deletes its saves unless you tick the box that says so. Still, saves are worth a copy now and then:

- **Copy the saves folder** (for a Store app, open it with **Saves**) somewhere safe. To put it back, close the game and copy it back to the same place.
- **Export as a .pogue bundle…** carries Store apps with their saves, plus Windows, DOS and Windows 3.x games with everything in their own folders. See [Standalone games and .pogue files](Standalone-games-and-pogue-files).
- **Export as standalone…** with **Include its saves and settings** makes a complete playable copy of a Store app.
- DOS games also have four save-state slots in the in-game menu, handy before a hard bit. See [DOS games](DOS-games#save-states).
