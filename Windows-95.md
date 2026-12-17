# Windows 95

Tested with the first release (4.00.950) and OSR2.5.

## Installing

Add the CD image (`.iso` or `.cue`) or a copy of the CD's folder (see [Old Windows](Old-Windows)). The install dialog asks for **Your name** and, for the first release, its **Product key** (the CD key, `XXX-XXXXXXX`, or an OEM key). OSR2 and OSR2.5 install without one, so the dialog doesn't ask.

When you start it, Pogue makes a hard disk (FAT32 for OSR2 and later, FAT16 for the first release), copies the CD's setup files onto it and runs setup with an answer file. Setup runs with no questions: no licence screen, network, printer or time zone. It restarts once or twice by itself and takes about 4 to 9 minutes.

## What you get

- The S3 graphics card with 95's own driver: up to 1280×1024 in High Color (Display Properties, Settings). Changing the colour depth asks about the monitor: answer **No**, then let it restart.
- A Sound Blaster 16 with music, and a joystick port. The start-up sound plays.
- Pogue's tuning: no Welcome window, no ScanDisk after a force quit, no screen saver.

## Known limits

- Very rarely, shutting down stops at "Please wait while your computer shuts down". **Force quit** ends it; Windows starts normally next time.
- While setup runs, its screens can draw incompletely; that's only during setup.
