# Windows ME

Tested with a retail CD and an OEM CD.

## Installing

Add the CD image (`.iso` or `.cue`) or a copy of the CD's folder (see [Old Windows](Old-Windows)). The install dialog asks for **Your name** and the **Product key**.

Windows ME has no DOS of its own, so its setup starts from DOSBox-X's DOS on a new 8 GB FAT32 disk. The first part runs with no questions (setup checks the disk with ScanDisk first). A retail CD asks nothing more. A CD that came with a PC (an OEM CD) shows a few pages after its first restart, with your name and key already filled in: **Next**, accept the **License Agreement**, **Next**, **Finish**. It then finds your hardware and finishes by itself, restarting in the same window: about 20 minutes in all.

## What you get

- The S3 graphics card (up to 1280×1024, True Color), a Sound Blaster 16 and a joystick port, all found by itself; the start-up sound plays.
- 256 MB of memory, and Pogue's tuning: no standby, no screen saver, and Shut down chosen in the Shut Down dialog, so Pogue's **Stop** shuts it down in any language.
- Restart in Windows comes back up in the same window.

## Known limits

- System Restore stays on, as Windows ME sets it up.
- Device Manager shows the drives in "MS-DOS compatibility mode": that's how DOSBox-X's disk looks to it, and it's harmless.
- The first start after setup plays ME's Welcome movie: close it before you press **Stop**, or shutting down waits on it.
