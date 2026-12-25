# Arcade mode

Pogue 0.8.0 and older don't have this.

For an internet café, a club or a library, where many people play at one computer. It is locked until you give a visitor time, and locks again when the time is over. A visitor sees the games and nothing else of Pogue.

## Turning it on

1. Set up the games as usual, and close them.
2. Open **Settings**, **Advanced**, **Arcade mode**.
3. Choose a code and enter it twice. With it you open the whole of Pogue while arcade mode is on.
4. Click **Turn on arcade mode**.

Pogue now starts by itself when you log in to this computer, and shows that it is locked. Under **Games for visitors** in the same place you choose which games they see.

**Forgotten the code?** Anybody who can use the computer's account can turn arcade mode off in a terminal. That also ends the pairing with Pogue Manager:

```bash
~/.local/share/pogue/bin/pogue --arcade-reset
```

If the computer is paired, you can give it a new code from Pogue Manager instead.

## Giving time

**From the desk**: [Pogue Manager](https://github.com/geoffwoollams/pogue-manager) is an app for your own computer. It shows every computer in arcade mode on your network, with the game and the time left, and gives time to one or several at once.

1. On the visitors' computer choose **Pair with the control app…** in **Settings**, **Advanced**. It shows a code of eight digits.
2. In Pogue Manager choose **Add a station**, pick the computer and type the code.

This is done once for each computer. If it has a firewall, let TCP port 47640 and mDNS (UDP 5353) in.

**At the computer itself**: choose **For the owner…** on the locked screen, enter your code, and give time in **Settings**, **Advanced**.

## Updates

A computer in arcade mode never looks for updates by itself. Pogue Manager looks for them, downloads each file once, and sends it over your network to every computer that needs it. This covers Pogue, wine-pogue, what console games run on, and the list of known games.

- An update is installed only when a computer is free: a visitor's session is never interrupted. The locked screen says so while it is being installed.
- If a new Pogue doesn't start, the one before it comes back by itself.
- Afterwards the computer is in arcade mode and locked, as before.

You can still update one computer by itself: choose **For the owner…**, enter your code, and click **Check for updates** in **Settings**, **Updates**. What Android games run on is only updated outside arcade mode, as visitors can't play those.

## Games and settings from the desk

Pogue Manager can also send games to the computers, choose which ones visitors see, change settings, and give a computer its name and the owner's code.

- Games are sent as `.pogue` files: see [Standalone games and .pogue files](Standalone-games-and-pogue-files). They come while people play, and are set up when the computer is free. Saves in the file are left out.
- The locked screen can have your own texts: a heading, and what is below it when nobody plays, when the time is over, when you locked it, and after a restart. You can also type them in **Settings**, **Advanced**.
- The locked screen always shows the computer's name in the corner: the one you gave it, or else the name it has on the network. You can change it in Pogue Manager, or here in **Settings**, **Advanced**.
- While Pogue Manager's web page is on, there is a QR code beside the name. Scan it with your phone to open this computer in Pogue Manager. A visitor who scans it only gets to the sign-in.
- Only games that came from the desk can be removed from there.
- Each Windows game and Store app from the desk gets a Wine prefix of its own here, so that one can't disturb another.

**What games run on comes from the desk too**, so that it is downloaded only once: Microsoft's runtimes and frameworks, fonts, pictures, and the parts of console runners. The computer itself downloads none of it. If a game needs a file that isn't there yet, the visitor sees "Getting a file from the desk…" while it comes. When Pogue Manager doesn't answer, such a game can't start. If you prefer that the computer then downloads the file itself, turn on **Download a missing file here when the control app doesn't answer** in **Settings**, **Advanced**. OpenH264, a video decoder that a few games need, always comes from its maker, Cisco.

**Files of the console itself.** PlayStation 2 games need the BIOS of a console, which only you can bring. Pogue Manager can send yours to your computers. Each checks it as if you had dropped it on Pogue, tells you at the desk what it recognised, and keeps a copy that games can't change. A newer version of the PlayStation 3's own software than Sony's server has can be sent the same way.

**What can be sent.** Every game that can go in a `.pogue` file, and whole installations of old Windows as well. Such a Windows goes as it is, with everything that was ever done in it, so look through it before you send it.

**Getting the games ready.** After an update of wine-pogue, and when new games have come, the computer prepares each Windows game and Store app while nobody has a session. The locked screen shows how far it is. If you give time meanwhile, it finishes the game it is at and goes on when the computer is free again. So visitors don't wait for Wine to update itself. The first time takes about half a minute for each game.

**For whole copies, turn on "Each app gets its own prefix"** (**Settings**, **Advanced**) in the Pogue on the desk's computer before you add Windows games there. Such a game goes to the computers with everything its installer did. One that shares a prefix goes with its own folder only: what its installer put elsewhere stays behind, and the game may not start. The setting doesn't change games that are there already: install those again. Your saves, names, sign-ins and folders are left out of the copy.

## Setting up new computers

A new computer can get all of this by itself:

1. In Pogue Manager, make a setup file.
2. Copy it to the new computer with Pogue, and run this as the visitors' user, by hand or in a script:

```bash
./pogue-x86_64 --arcade-setup setup.json --name "Table 4"
```

At the next login Pogue opens in arcade mode, joins your desk, and gets what games run on, the games and the settings from there. Until then its screen says which computer it waits for, and shows letters and digits that Pogue Manager shows too.

`--name` is what the computer is called in Pogue Manager. With `--desk` and those letters and digits, a file from another desk is refused. The command ends with 0 when it worked or was done before, 2 when the file or the letters are wrong, 3 when the computer already has another owner, and 4 when it couldn't be saved. Whoever has the setup file can add computers to your desk, so keep it to yourself.

## Crashes

When a game crashes, its report goes to Pogue Manager. Nothing is sent to Pogue's developer from the computer itself: you read the report at the desk, and choose there whether to send it.

## A visitor's name

When a session begins, Pogue asks the visitor for a name. One is suggested, the computer's own, and one press of a button takes it. After a minute without a key or a movement the question goes by itself, with that name.

- Other visitors, invites and games get this name. It is kept for the session only: the next visitor finds nothing of it in Pogue, and your own gamertag stays as it is.
- It can be typed with a keyboard, or with a controller or a finger on the letters shown then. The visitor can change it later with the button that shows it at the top. Games that are open get the new name at their next start.
- A name has up to 15 characters. Games take letters and digits only: for a name without any, such as one of emoji, they get the computer's name.
- If another visitor nearby has the name already, a number is added: "Alex 2".
- You don't want the question? Turn off **Ask each visitor for a name** in **Settings**, **Advanced**, or from Pogue Manager. Everybody then has your gamertag, or the computer's name if you have set none.

## Playing together

Visitors can invite each other to a game and play it together, each at their own computer. Turn on **Visitors can play together with those at the other computers** in **Settings**, **Advanced**, on every computer that takes part, or from Pogue Manager.

- The button with two people at the top shows who else is here and what they play. Beside a player's name is the name of their computer.
- The same two people on a game's picture open a lobby for that game. From there the visitor invites others, and starts the game for everyone who is ready. How the players find each other in the game itself: see [Playing together](Playing-together).
- Each computer needs the game: visitors can't copy games from one to another. A visitor's own laptop gets nothing from your computers either, and can't put anything on them.
- Computers in arcade mode only see each other. Players at home, or on a laptop somebody brought along, neither see them nor are seen.
- When a session ends, so do its lobby and its invites.

## What the desk is told

A computer in arcade mode tells Pogue Manager what happens there, for its log, with the time and the visitor's player name. What happens while Pogue Manager is closed comes when it is open again:

- which games are started, how long they are played, and which crashed or didn't start,
- who invites whom to which game, and whether that is accepted, declined, taken back or runs out; and who opens, joins, leaves or closes a lobby,
- games the owner sends to another Pogue,
- a visitor's new player name, a game that is paused and goes on, Pogue starting and stopping, a wrong code, and when the owner opens Pogue and leaves it again.

It is not told what visitors type, nor any files, addresses or codes. Saves go there only for those you keep as customers. Without arcade mode nothing of this is kept or sent. If you run such a place, let your visitors know.

## What a visitor sees

- First **Getting ready…**, while Pogue makes the computer ready for them. Their time begins when that is done, and when the question for their name is answered.
- The games, with a clock that counts down, or **Unlimited** if you gave time without a limit. A notice comes over the game 5 minutes and 1 minute before the end, and tells them to save.
- When the time is over, the game is paused and the screen locked. With more time, the game goes on where it was.
- After 3 more minutes the session closes by itself: the game is ended, and what the visitor saved is deleted. Set another number under **When the time is over** in **Settings**, **Advanced**, or from Pogue Manager; 0 means never.
- **What a visitor saves is kept for their session only**, unless you keep them as a customer. It is deleted when you end the session, when it closes by itself, or when you begin a new one. That goes for every game: Windows games, Store apps, DOS, Linux and console games. Each visitor finds a game as you left it, with your saves and settings in it if it has any. Whatever they do in it, your own files and saves stay as they are.

### Customers who come back

In Pogue Manager you can keep a visitor as a customer, also when their time is over already. Their saves then go to your computer, and are there at every computer in arcade mode that you give them time at.

- They come before the customer's time begins. The locked screen shows how far that is.
- They are fetched when a game ends, every few minutes while one is played, and at the end of the session. If Pogue Manager is closed then, they wait at that computer, out of the next visitor's reach, and are fetched later.
- Every kind of game that visitors can play is included. A saved state of a console game counts only where the same version of the emulator is installed; the console's own saves always do.
- A Windows, Store or Linux game keeps what it had saved itself. Nobody can save for it when the time runs out.
- A game that isn't on the other computer stays out there, and its saves are kept for the next time.
- A game's saves can be 1 GB, unless you set more for this customer.
- The locked screen tells visitors whose time is over that the desk can keep their saves. You can write a text of your own there, or turn it off: **Tell visitors that the desk can keep their saves**.

### When Windows games can't be shown

Windows games, Store apps and some Linux games need a system that lets a program keep what is written apart. Most do. Ubuntu, and systems made from it, allow this only for programs they know: under **Games for visitors** Pogue then says that these games can't be shown, with a button **Allow it…**. It asks for an administrator's password and allows it for Pogue alone. In a script, do the same as root:

```
pogue --arcade-allow
```

The computer counts the time itself: it goes on without the network, and changing the clock makes no difference. After a restart it is locked, and goes on with the time that was left.

## A login that shows only Pogue

On a normal desktop a visitor can still get to other programs with the keyboard. To prevent that:

1. Make a user account for visitors that doesn't need your password, and turn on arcade mode in it.
2. Choose **Add it to the login screen…** in **Settings**, **Advanced**. The desktop asks for an administrator's password.
3. Log out, choose the session **Pogue Arcade** on the login screen, and log in as that user.

There is only Pogue in this session. It needs KWin or Mutter: KDE Plasma brings KWin, and on GNOME you install the package `mutter`. The keys that lead to other programs (Super, Alt+Tab, Ctrl+Alt with an F key and so on) do nothing there. It works the same whether your desktop uses X11 or Wayland.

To have visitors never see the login screen, turn on automatic login for their account. It should not be an administrator's. [Pogue Manager's wiki](https://github.com/geoffwoollams/pogue-manager/wiki/Keeping-visitors-in-the-games) has more settings that keep visitors in the games, also for a normal desktop.
