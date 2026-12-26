# Old Windows

Pogue can add a whole old Windows to your library and start it like a game: a PC of its time, in DOSBox-X, inside Pogue's window with its title bar and in-game menu. Install it from its setup floppies or CD (Windows NT: from its CD), or add one you already have installed.

Windows 1.0 to ME and Windows NT 3.1 to 4.0 are supported. Each family has its own page with what setup asks and what to expect:

- [Windows 1 and 2](Windows-1-and-2): 1.01, 1.04, 2.03 and Windows/386 2.1
- [Windows 3](Windows-3): 3.0, 3.0a, 3.1 (English and German) and Windows for Workgroups 3.11
- [Windows 95](Windows-95): the first release, OSR2 and OSR2.5
- [Windows 98](Windows-98): first edition and Second Edition
- [Windows ME](Windows-ME)
- [Windows NT](Windows-NT): NT 3.1, 3.51 and 4.0

## Adding one

1. Click **+ Install** and choose one of:
   - **Old Windows: its setup disks or CD folder, or an installed one's folder…** for a folder of floppy images, a copied CD, or a Windows already installed in a folder;
   - **Old Windows: a CD image, floppy disk image or hard disk image…** for an `.iso`/`.cue`, the first floppy image (`.img`), or a hard disk image.

2. Pogue says which Windows it found. For setup media it shows **Install …** with what setup will ask, your name (and the product key for CDs that need one), and the name it gets in your library. Click **Add it**.
3. Start it from the library. The first start runs setup; after that it starts straight into Windows.

You can also drop the media onto Pogue's window, or open it with Pogue.

## While it runs

- **Quit** shuts Windows down properly, the way its own Shut Down does. If Windows doesn't respond, Pogue offers **Force quit**.
- **Full screen and window:** the title bar's buttons, a double-click on it, or Alt+Enter. However big the window, Windows keeps its own resolution and the picture is scaled to fit, in 4:3. To see more of the desktop, change the resolution in Windows itself (Display settings).
- **The mouse:** in Windows 1 and 2, click in the window to use the mouse; **Ctrl+F10** lets it go.
- **The picture** is sharp pixels by default. A CRT look is in the entry's options (**Picture:**).

## What Pogue sets up for you

- A PC of the right era for each version: its processor, memory, an S3 graphics card and a Sound Blaster 16.
- **Windows 3.1 and Windows for Workgroups:** setup runs with no questions, in the disks' own language and keyboard layout, and Pogue adds the S3 display driver (800×600, 256 colours) and Creative's Sound Blaster 16 driver with music.
- **Windows 95, 98 and ME:** setup gets an answer file (your name, the key, your time zone), so it asks as little as it can. Windows finds the graphics card, sound card and joystick by itself.
- **Tune for Pogue** (done automatically after setup; for a Windows you added already installed, the entry's options offer **Tune for Pogue…**, listing the changes first): no screen saver, no ScanDisk after a force quit, no logo wait at start, no standby, no Welcome window at each start, and more memory for 98 and ME.

## Things to know

- Setup media must be your own copies; Pogue never changes them: it copies what it needs.
- Each Windows has its own hard disk: a folder for Windows 1 to 3 (its files can be copied in and out), an image file for 95, 98 and ME.
- Windows programs and games often run in Pogue directly, without a whole Windows: try that first for a single game.
