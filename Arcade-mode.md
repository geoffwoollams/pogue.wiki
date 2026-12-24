# Arcade mode

Pogue 0.8.0 and older don't have this.

For an internet café, a club or a library, where many people play at one computer. It is locked until you give a visitor time, and locks again when the time is over. A visitor sees the games and nothing else of Pogue.

## Turning it on

1. Set up the games as usual, and close them.
2. Open **Settings**, **Advanced**, **Arcade mode**.
3. Choose a code and enter it twice. With it you open the whole of Pogue while arcade mode is on.
4. Click **Turn on arcade mode**.

Pogue now starts by itself when you log in to this computer, and shows that it is locked. Under **Games for visitors** in the same place you choose which games they see. A game marked with \* keeps its saves in one place for everybody, so each visitor finds what the one before left.

**Forgotten the code?** Anybody who can use the computer's account can turn arcade mode off in a terminal:

```bash
~/.local/share/pogue/bin/pogue --arcade-reset
```

## Giving time

**From the desk**: [Pogue Arcade](https://github.com/geoffwoollams/pogue-arcade) is an app for your own computer. It shows every computer in arcade mode on your network, with the game and the time left, and gives time to one or several at once.

1. On the visitors' computer choose **Pair with the control app…** in **Settings**, **Advanced**. It shows a code of eight digits.
2. In Pogue Arcade choose **Add a station**, pick the computer and type the code.

This is done once for each computer. If it has a firewall, let TCP port 47640 and mDNS (UDP 5353) in.

**At the computer itself**: choose **For the owner…** on the locked screen, enter your code, and give time in **Settings**, **Advanced**.

## Updates

A computer in arcade mode never looks for updates by itself. Pogue Arcade looks for them, downloads each file once, and sends it over your network to every computer that needs it. This covers Pogue, wine-pogue, what console games run on, and the list of known games.

- An update is installed only when a computer is free: a visitor's session is never interrupted. The locked screen says so while it is being installed.
- If a new Pogue doesn't start, the one before it comes back by itself.
- Afterwards the computer is in arcade mode and locked, as before.

You can still update one computer by itself: choose **For the owner…**, enter your code, and click **Check for updates** in **Settings**, **Updates**. What Android games run on is only updated outside arcade mode, as visitors can't play those.

## What a visitor sees

- The games, with a clock that counts down. A notice comes over the game 5 minutes and 1 minute before the end.
- When the time is over, the game is paused and the screen locked. With more time, the game goes on where it was.
- **What a visitor saves is kept for their session only.** It is deleted when you end the session or begin a new one. Your own saves are never touched.

The computer counts the time itself: it goes on without the network, and changing the clock makes no difference. After a restart it is locked, and goes on with the time that was left.

## A login that shows only Pogue

On a normal desktop a visitor can still get to other programs with the keyboard. To prevent that:

1. Make a user account for visitors that doesn't need your password, and turn on arcade mode in it.
2. Choose **Add it to the login screen…** in **Settings**, **Advanced**. The desktop asks for an administrator's password.
3. Log out, choose the session **Pogue Arcade** on the login screen, and log in as that user.

There is only Pogue in this session. It needs KWin or Mutter: KDE Plasma brings KWin, and on GNOME you install the package `mutter`. Ctrl+Alt with an F key still leads to Linux's text login, which asks for a name and a password.
