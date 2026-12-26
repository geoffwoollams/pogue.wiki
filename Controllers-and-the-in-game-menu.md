# Controllers and the in-game menu

Xbox, PlayStation and Switch controllers work everywhere in Pogue and in nearly every kind of game it runs: Store and phone games, Windows games, Windows 3.x and DOS games, Xbox and PlayStation games, even file dialogs. In [Android games](Android-games) they work in the games that support them.

## Pogue with a controller (or a keyboard)

Everything in Pogue works without a mouse.

| Controller | Keyboard | What it does |
|---|---|---|
| D-pad or left stick | Arrow keys, Page Up/Down, Home, End | Move through the library |
| A | Enter | Play the selected game; choose |
| B | Escape | Go back, close a window |
| X, Y or Start | Space or Shift+F10 | Open the game menu: everything for this game |
| Select | F11 | Switch fullscreen |
| Shoulder buttons or triggers | Ctrl with − and + (or the mouse wheel) | Smaller or larger cards; Ctrl+0 for the usual size |
| | Typing, or Ctrl+F | Search |
| | Ctrl+B | Hide or show the sidebar |

In **Settings**, the shoulder buttons (or **Ctrl+Tab**) move to another section.

Pogue only reads the controller while its window is in front, so it doesn't react to what you press in a game.

## The in-game menu

Press **View** and **B** together on a controller (**Create** and **○** on PlayStation, **−** and **A** on Switch), or **Shift+Esc** on the keyboard. A menu slides in over the game, with the time, the battery on a laptop or Steam Deck, and the game's picture and name. The game never sees that B.

It works in every game wine-pogue runs, whether you started it from Pogue, a menu launcher, Steam (Gaming Mode included), Lutris or Heroic. Console and Android games have the same menu, with [the parts that suit them](#in-console-and-android-games).

Move with the D-pad or stick and choose with **A**. **B**, **Esc** or **Start** goes back to the game.

- **Resume**: back to the game.
- **Keyboard**: an on-screen keyboard for typing into the game with a controller. D-pad or stick to move, **A** types a key, **X** deletes, **Y** is a space, **Start** is done. In a game the menu pauses, your text is typed in when the menu closes; in a game that keeps running behind the menu (Minecraft), it's typed as you go, so a chat line appears as you write it.
- **Pause Game**: **On** pauses the game behind the menu, **Off** leaves it running (for online and LAN games). It changes at once and is remembered for that game. Minecraft is set to Off from the start.
- **Save State** and **Load State** (DOS games only): four slots per game. See [DOS games](DOS-games).
- **Volume**: the game's own volume, in 10% steps with left and right, or **Louder**, **Quieter** and **Mute**. Remembered for its next start.
- **Screenshot**: a PNG of the game, without the menu, saved in `~/Pictures/Screenshots` (your desktop's Pictures folder).
- **Achievements**: in games signed in to Xbox Live, with your gamertag and picture at the top.
- **Quit Game**: closes the game. It asks first.

While the menu is open, Store and phone apps are suspended the way Windows does it (so they save first), DOS games pause in DOSBox-X, and other games are frozen, unless **Pause Game** is Off.

A controller that disconnects in the middle of a game opens the menu, with the game paused.

### In console and Android games

Most have **Resume**, **Pause Game**, **Volume**, **Screenshot** and **Quit Game** (Linux games have no **Volume**), and besides them:

| Games | Also in the menu |
|---|---|
| Xbox, PSP, NES to Game Boy Advance, Mega Drive, Master System | **Save State** and **Load State** |
| PlayStation, PlayStation 2, Dreamcast | **Save State**, **Load State** and **Change Disc** |
| GameCube, Wii | the same, and the Wii controller |
| Nintendo DS | **Save State**, **Load State**, the screens and the lid |
| Classic adventures | saving and loading |
| NES, Super NES, Nintendo 64, Mega Drive, Master System | **Play Together** |
| Xbox 360, PlayStation 3, Flash, Linux, Android | no saved states: save in the game itself |

The game waits while the menu is open, unless **Pause Game** is Off, but not while it is [played with others](Playing-together), as they don't wait.

### Several players at one computer

With **Several players…**, each player has a game of their own, and **each controller opens the menu of its own player's game**. The others play on. **Shift+Esc** opens the menu of the player who has the keyboard. **Quit Game** ends that player's game only. See [Playing together](Playing-together#several-players-at-one-computer).

### Achievements

When a game unlocks an Xbox Live achievement, a small notice shows at the top of the screen for a few seconds, without pausing the game. For now it shows the achievement's number; the names and pictures live on Xbox Live's servers. Everything the game reports is kept, so they can be filled in later.

Your gamertag, picture and Minecraft skin are set in **Settings**, **Player profile** (**Xbox Live** in Pogue 0.8.0). Games see you signed in as that player, and nothing reaches Microsoft.

## Closing a game without a controller

Many Store games have no Exit in their menus. Besides the in-game menu's **Quit Game**:

- **Move the mouse to the very top of the screen, then down onto the small tab** that appears there. A title bar slides down with minimise, full screen and close (**✕**) buttons. On a touch screen, touch the top edge and it comes at once.
- In Pogue, a running game's **Play** button becomes **Stop**. A game that hasn't closed after 10 seconds is ended.
- **Focus**, beside **Stop**, brings a running game back to the front.

## Who plays with which controller

In console games every controller, and the keyboard, is player 1's at first. For two or more players on one console, open **Players** in the game's sidebar and choose a player for each controller. It counts for every game of that console, from its next start. Two controllers of the same kind are told apart by a number.

On a keyboard, these are the keys of the PlayStation and Xbox games:

| PlayStation | Key | Xbox | Key |
|---|---|---|---|
| Left stick | W A S D | Left stick | W A S D |
| Right stick | I J K L | Right stick | Arrow keys |
| D-pad | Arrow keys | D-pad | I J K L |
| Cross, circle, square, triangle | Space, C, R, F | A, B, X, Y | Space, C, R, F |
| L1, R1 | Q, E | White, Black | Q, E |
| L2, R2 | Z, X | Triggers | Z, X |
| Start, Select | Enter, Tab | Start, Back | Enter, Tab |

The Xbox columns are for the original Xbox.

## Controllers in DOS and Windows 3.x games

Games from before controllers know only the keyboard (and in Windows 3.x the mouse), so the controller presses their keys. By default:

| Controller | DOS game | Windows 3.x program |
|---|---|---|
| D-pad and left stick | Arrow keys | Arrow keys |
| A | Enter | Enter |
| B | Alt | Alt |
| X | Space | Space |
| Y | Ctrl | Ctrl |
| Start | Esc | Esc |
| View | Tab | Tab |
| LB / RB | Shift / F1 | Shift / F1 |
| LT / RT | Page Up / Page Down | Right click / left click |
| Right stick | | Moves the mouse |
| Left / right stick click | Y / N | Y / N |

Two handy extras:

- Many old games open with a question: "1 for VGA, 2 for EGA", the sound card, Y or N. Hold **View** and press the D-pad's up, right, down or left for **1**, **2**, **3** or **4**; the stick clicks answer **Y** and **N**.
- A DOS game that reads a joystick gets the controller as its joystick, and the buttons it uses stop pressing their keys.

### Changing a game's layout

Select the game and open **Controller** in its sidebar. Each button, trigger, stick click, the D-pad and both sticks can be set:

- a button presses any key, a mouse button (in Windows 3.x programs) or nothing;
- its **+** adds another key pressed at the same time, such as Ctrl+Alt, or Enter and Alt for a button that works the menus and the game alike;
- the D-pad and sticks can be the arrow keys, W A S D, the mouse (Windows 3.x) or nothing.

Each choice shows the default beside it. **Keys only, no joystick** stops the game seeing a joystick at all, for games that read the joystick while you'd rather play with keys. **Reset to defaults** puts everything back. Games in the known games list may come with a layout of their own already.

## Phone games and tilting

Windows Phone games can be played with a mouse, touch or a controller. The mouse wheel and a controller's triggers pinch. A controller with a gyro (DualSense, DualShock 4, Switch Pro, Joy-Con) becomes the phone's motion sensor in games you steer by tilting.
