# Windows 3

Tested with Windows 3.0 and 3.0a (720K floppies), Windows 3.1 (retail and OEM floppies, English and German) and Windows for Workgroups 3.11.

## Windows 3.1 and Windows for Workgroups 3.11

Add the folder of floppy images, or the first image (see [Old Windows](Old-Windows)). The install dialog asks only **Your name**.

Setup then runs by itself, with no questions: no network, printer or tutorial, in the language and keyboard layout of your disks (a German set gets German Windows with a German keyboard). It takes about 10 seconds for 3.1 and 30 for Windows for Workgroups. When Windows has started once, Pogue adds:

- the **S3 display driver**, at 800×600 in 256 colours (Windows Setup in DOS can change it later);
- Creative's **Sound Blaster 16 driver**, with FM music and MIDI.

Both are downloaded the first time (from the Internet Archive) and kept for next time.

## Windows 3.0 and 3.0a

Windows 3.0's setup has no way to run by itself, so it asks its questions; about two minutes:

1. **Enter** at the welcome screen, the folder (`C:\WINDOWS`) and the list of hardware it found.
2. It warns that a **Microsoft Network** isn't installed: **OK**. DOSBox-X looks like one to it; Pogue removes it afterwards.
3. **Continue** on the setup options, and on changing CONFIG.SYS and AUTOEXEC.BAT.
4. Printers: **Enter**, or **Esc** for none.
5. **Set Up Applications**: here Enter doesn't work (it's on Add All): click **OK**.
6. Close the README (Alt+F4) and choose **Reboot**.

Windows 3.0 runs with Windows' own VGA driver (640×480, 16 colours) and no sound driver.

## Using it

- Windows 3.x uses the mouse as you'd expect: no clicking in first.
- **Quit** closes Windows from Program Manager.
- To copy files in or out: Windows 1 to 3 keep their C: drive as a plain folder, in `~/.local/share/pogue/systems/<name>/C`. Copy files while Windows is off.

## Known limits

- If a program's window is in front of Program Manager, Quit may need a second try.
- The first start of a new install can take a few seconds longer while Pogue adds the drivers.
