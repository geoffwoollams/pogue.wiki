# Windows ME

Tested with an OEM CD.

## Installing

Add the CD image (`.iso` or `.cue`) or a copy of the CD's folder (see [Old Windows](Old-Windows)). The install dialog asks for **Your name** and the **Product key**.

Windows ME has no DOS of its own, so its setup starts from DOSBox-X's DOS on a new 8 GB FAT32 disk. The first part runs with no questions (setup checks the disk with ScanDisk first). After its first restart it shows a few pages, with your name and key already filled in: **Next**, accept the **License Agreement**, **Next**, **Finish**. It then finds your hardware and finishes by itself, restarting in the same window: about 20 minutes in all.

## What you get

- The S3 graphics card (up to 1280×1024, True Color), a Sound Blaster 16 and a joystick port, all found by itself; the start-up sound plays.
- 256 MB of memory.
- Restart in Windows comes back up in the same window.

## Known limits

- System Restore stays on, as Windows ME sets it up.
- Device Manager shows the drives in "MS-DOS compatibility mode": that's how DOSBox-X's disk looks to it, and it's harmless.
- ME rewrites AUTOEXEC.BAT at each start, so part of Pogue's tuning (no standby) doesn't take effect yet.
