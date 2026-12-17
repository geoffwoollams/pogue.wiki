# Windows 1 and 2

Tested with Windows 1.01, 1.04, 2.03 (286) and Windows/386 2.1, from their floppy images.

## Installing

Add the folder of floppy images, or the first image (see [Old Windows](Old-Windows)). Pogue copies every disk's files into one folder, which setup sees as drive A:, so it never asks you to change disks. Setup asks its questions in text mode; the install dialog lists the answers.

**Windows 1.01 and 1.04**

1. Press **C** to continue, **H** for the hard disk, **Enter** to install into `C:\WINDOWS`, **C**.
2. 1.04 asks for the keyboard: **Enter**.
3. Pointing device: **2** (Microsoft Mouse), **Enter**.
4. Display: **6** (EGA with more than 64K), **Enter**.
5. Each time it asks for a disk, press **C**: they're all in drive A: already.
6. Printer: **N**.

Windows starts when setup has finished.

**Windows 2.03**

Press **Enter** at each question to keep what setup suggests (hard disk, `C:\WINDOWS`, IBM PC/AT, keyboard, mouse), then **C** to skip the printer, **Enter** for the country and **F** to finish. EGA and VGA both work.

**Windows/386 2.1**

As 2.03, but when it asks which computer you have, press **Down** once to choose **COMPAQ 80386-Based Personal Computers and compatibles**, then **Enter**. Accept updating AUTOEXEC.BAT, skip the printer (**C**) and Memset (**C**).

## Using it

- Click in the window to use the mouse; **Ctrl+F10** lets it go. These Windows only know a serial mouse, which moves while DOSBox-X holds the pointer.
- **Quit** closes the program in front and ends the session from the MS-DOS Executive.

## Known limits

- **Windows/386 runs in real mode** (as Windows 2), not in its 386 mode. Its 386 mode needs a real MS-DOS 3.3 or 4.0 underneath: it looks for MS-DOS's own code in memory, which DOSBox-X's DOS doesn't have.
- In Windows 1, the first keys typed right after a dialog opens can be lost: wait a moment before typing.
