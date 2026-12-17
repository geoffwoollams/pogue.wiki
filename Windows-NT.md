# Windows NT

Tested with Windows NT 3.1, NT 3.51 and NT 4.0 (Workstation, from their CDs). Windows 2000 and XP are being worked on.

## Installing

Add the CD image (`.iso` or `.cue`) or a copy of the CD's folder (see [Old Windows](Old-Windows)). The install dialog asks for **Your name**. The tested CDs didn't ask for a product key.

When you start it, Pogue makes a new hard disk and runs NT's setup in DOSBox-X. NT's boot menu is set not to wait 30 seconds at each start.

**NT 4.0** and **NT 3.51** set themselves up with no questions, in about 5 to 7 minutes, restarting in the same window.

**NT 3.1** has no way to answer its questions ahead, so its setup asks them (the install dialog shows them too). About 10 minutes:

1. Press **Enter** on each blue screen: the floppy notice, "MS-DOS portion complete", Welcome, **Express Setup**, the partition, keep **FAT**, and the folder `\winnt`.
2. At "Press CTRL+ALT+DELETE to restart", choose **Press Ctrl+Alt+Del** (see below).
3. Type a name and **Continue**; type a computer name and **Continue**; keep the language; **Cancel** the printer.
4. Network: **Continue**, then **No Network**, then **OK**.
5. Leave the Administrator password empty: **Continue**, then **OK**. **Cancel** the local account, then **OK**. Keep the date and time.
6. The Emergency Repair Disk can't be made in DOSBox-X: **OK**, then **Cancel**, then **OK**.
7. **Restart Computer**.

## Logging on

NT asks for **Ctrl+Alt+Del** before you log on, and your desktop usually catches that key combination itself. Use **Press Ctrl+Alt+Del** instead: it's in the game's menu in Pogue (right-click it in the library) and in the in-game menu.

- **NT 4.0**: the user name is already **Administrator**, with no password: **OK**.
- **NT 3.51 and 3.1**: the first time, type **Administrator** as the user name; leave the password empty.

## What you get

- The S3 graphics card with NT's own driver.
- DOSBox-X's emulated ISA bus delay is off for NT, so disk access is about 30% faster.
- **Stop** shuts NT down properly and switches the PC off.

## Known limits

- From the third start on, NT says "Windows NT could not be started as configured. A previous working configuration was used instead." Choose **OK**: it starts normally.
- NT 4.0's Welcome window comes back at each start (untick its "Show this Welcome Screen" box), as does NT 3.51's Detected Display dialog until its Display settings are confirmed with **OK**.
- NT 3.1 can't make its Emergency Repair Disk.
