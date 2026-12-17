# Windows 98

Tested with Windows 98 Second Edition.

## Installing

Add the CD image (`.iso` or `.cue`) or a copy of the CD's folder (see [Old Windows](Old-Windows)). The install dialog asks for **Your name** and the **Product key** (25 characters).

When you start it, Pogue makes an 8 GB FAT32 hard disk, copies the CD's setup files onto it and runs setup with an answer file. The first part copies files with no questions, then Windows restarts by itself. After that first restart, setup still shows a few pages that no answer file can skip:

1. **User Information**: already filled in, **Next**.
2. **License Agreement**: choose **I accept**, **Next**.
3. **Product Key**: already filled in, **Next**.
4. **Finish**.

Then it finds your hardware and finishes by itself, restarting in the same window. About 15 to 20 minutes in all.

## What you get

- The S3 graphics card, found by itself: up to 1280×1024, in up to True Color.
- A Sound Blaster 16 and a joystick port; the start-up sound plays.
- 256 MB of memory, and Pogue's tuning: no standby, no screen saver, no Welcome window, no ScanDisk after a force quit.
- Restart in Windows comes back up in the same window.

## Known limits

- If Windows says it found new hardware and wants to restart, let it: it comes back in the same window.
