# Playing together

For console games, this needs Pogue 0.9.0 or later. DOS games can already play over a network with Pogue 0.8.0: see [DOS games](DOS-games#network-play-ipx).

Console games that could link several consoles can do it here too: between computers, between players at one computer, or both at once. It is on from the start. **The game needs a mode of its own for it**, and that is where you meet:

| Console | What the game calls it | Players |
|---|---|---|
| Xbox, Xbox 360 | System Link | as many as the game allows |
| PlayStation | link cable, or two consoles | two consoles |
| PlayStation 2, PlayStation 3 | LAN, local network or System Link | as many as the game allows |
| PSP | ad hoc, or wireless | as many as the game allows |
| Nintendo DS | wireless, or multi-card play | as many as the game allows |
| GameCube | LAN. Only Mario Kart: Double Dash!!, Kirby Air Ride and 1080° Avalanche have one | as many as the game allows |
| Dreamcast | network, over the broadband adapter. Few games have one | as many as the game allows |
| Game Boy, Game Boy Color, Game Boy Advance | link cable | two, or up to four with some Game Boy Advance games |
| NES, Super NES, Nintendo 64, Mega Drive, Master System | [one console for everybody](#one-console-for-everybody) | as many as the console has controllers |
| Classic adventures | a network game. Only Moonbase Commander and Backyard Football 2002 have one | as the game allows |

Flash games have no network; two can share one computer in games with keys for two, under **Players**. Linux games use their own menus for playing together.

Everyone needs their own copy of the game, in the same edition and with the same updates. The old online services (Xbox Live, PlayStation Network) aren't part of this.

## Playing nearby

The button with two people in the top bar shows who else on your network has Pogue open, and what they play. From there you can invite them.

1. Open it and choose **Show me to other players**. Nobody sees you before that. Then other Pogues on your networks and VPNs see your gamertag, your picture and the game you're playing, and you see theirs.
2. Open a game's menu (right-click it) and choose **Play with others nearby…**. This opens a lobby for it.
3. Invite players. They get a notice, and choose whether to join.
4. Everybody ticks **I'm ready**. The lobby says so if somebody runs another version, or can't be reached.
5. **Start for everyone** starts the game on every computer.
6. Meet in the game's own menu. The lobby says which one it is for each console.

**Somebody doesn't have the game?** They can download it from you with the invite, along with [everything it runs on](Sending-games-to-another-Pogue#what-goes-along). Pogue lists what comes, and how much it is, before they accept. Your saves are never sent. These can't be sent: games of Steam, Lutris, Heroic and Bottles, Android games, games installed on a console's hard disk, and Linux games of more than one file. Players then need their own copy. Only send games you may give to others.

**When you close the window**, Pogue [stays there](Getting-started#closing-the-window), with an icon beside the clock where the desktop has a place for one, and invites still reach you. In **Settings**, **Player profile** you can be invisible again (**Visible to other players**). **Do not disturb** lets invites wait without a notice.

## On the same network

1. Connect the computers to the same network, by cable or Wi-Fi.
2. Start the game on each one.
3. Choose the game's System Link, LAN or link cable mode. One player hosts, and the others join.

The computers find each other by themselves. If they don't, see [When a computer isn't found](#when-a-computer-isnt-found).

The in-game menu doesn't pause a game that is being played with others, as they don't wait. For the same reason, don't load a saved state in the middle of one.

## Over the internet, with a VPN

A VPN makes computers in different places look like one network. Then it works as above, and no router needs a port opened. [Tailscale](https://tailscale.com) is an easy one:

1. Install Tailscale on both computers, from [its download page](https://tailscale.com/download) or your distribution's packages.
2. On each, run this, open the link it prints and sign in. It asks for your password.

   ```bash
   sudo tailscale up
   ```

3. Both have to be in one Tailscale network: sign in to the same one, or have one player invite the other to theirs. `tailscale status` lists the computers in it, and both should be there.
4. Start the game on both and choose its System Link, LAN or link cable mode.
5. If the other computer isn't found, look up its Tailscale address by running this on it:

   ```bash
   tailscale ip -4
   ```

   Then enter that address on your computer, as described [below](#when-a-computer-isnt-found).

WireGuard and other VPNs work the same way, as long as the computers can reach each other through them.

Games were made for consoles in one room, so distance matters: the longer the way between the players, the slower or jerkier some games get.

## One console for everybody

Games of the NES, Super NES, Nintendo 64, Mega Drive and Master System were played on one console with several controllers. Players at other computers can have those controllers:

1. Everybody needs the same game file and the same version of Pogue's runner for it.
2. Start the game on each computer.
3. Open the in-game menu on each and choose **Play Together**. It says **Connected** once you have found each other.

The first player has the first controller, the next one the second, and so on. To do without step 3, set **Play one console together** to **From the start** in the game's **Options**, under **More options**.

## Several players at one computer

Two to four players can share a computer, each with a console of their own (two with games of the first PlayStation).

1. Plug in a controller for each player. One player can have the keyboard and mouse instead.
2. Select the game and click **Several players…**, below **Play**. It is in the game menu too.
3. Choose how many **Players** there are, and who has which controller.
4. Click **▶  Play**. Everyone's game starts.
5. Meet in the game's own System Link, LAN or link cable menu, as if you were at different computers.

This is for games that link consoles. For a game where several players share one console, use **Play** as usual, and say who has which controller in the game's **Players** section.

### Xbox 360 and PlayStation 3

These are **off at first**, as they ask a lot of the computer, and once more for every player. Even with two, large games can be too slow on a fast laptop. To turn them on, tick **Settings**, **Advanced**, **Xbox 360 and PlayStation 3 games too**.

Start a PlayStation 3 game with **Play** once before that, until its picture is there. It is made ready for your computer then, which takes a few minutes.

### The screens

- With one screen, two players have half of it each, side by side. Three or four have a quarter each.
- With several, the players are spread over them as evenly as possible. Untick **Settings**, **Advanced**, **Spread the players over all screens** to have everyone on one screen.
- When a player's game ends, the others on that screen get its place.

### Saves and names

- **Player 1 has your saves**: the ones the game has when you play alone.
- **The others have saves of their own**, kept for the next time. Player 2 always gets player 2's, and so on.
- Xbox, Xbox 360 and PlayStation 3 games that take the player's name from the console get your gamertag, with a number for the others: "Kiri", "Kiri 2". It is set in **Settings**, **Player profile**. Accents are left out, as the consoles don't have them.

### The in-game menu

Each player opens the menu of their own game, with **View** and **B** on their own controller (or **Shift+Esc**, for the player with the keyboard). **Quit Game** there ends that player's game only. **Stop** in Pogue ends everyone's.

## Two here and two there

Both work at once. Use **Several players…** on each computer, for two players each for example, and all four meet in the game's menu. Games of the first PlayStation can't do this, as a link cable has only two ends.

## When a computer isn't found

First check that:

- the game is in its System Link, LAN or link cable mode on both;
- both have the same edition of the game, with the same updates, and the newest Pogue;
- neither computer is on a guest Wi-Fi, which often keeps computers apart;
- a firewall isn't in the way (see [below](#ports-and-firewalls)).

Then name the other computer:

1. Open **Settings**, **Network**.
2. Under **Computers that aren't found**, enter its address, such as `192.168.1.20`, or its name. Put commas between several.
3. Start the game again. It counts for the games of every console.

Doing this on one of the two computers is enough. Only IPv4 addresses and names can be used. This shows a computer's addresses (the one of its Wi-Fi or cable is the one to use, without what follows the `/`):

```bash
ip -brief -4 address
```

## Ports and firewalls

If a computer has a firewall, it has to let these in. This is about the computer's own firewall: on a home network or a VPN, the router needs nothing.

| Games | Ports |
|---|---|
| Xbox | UDP 3075 to 3082 |
| Xbox 360 | UDP 36020 to 36036 |
| PlayStation | UDP 45380 to 45387 |
| PlayStation 2 | UDP 27520 to 27527 |
| PlayStation 3 | UDP 47630 to 47637, **and TCP ports that the game chooses itself** |
| PSP | UDP 47710 to 47717 |
| GameCube | UDP 47700 to 47707 |
| Nintendo DS | UDP 47750 to 47765 |
| Dreamcast | UDP 47740 to 47747 |
| NES, Super NES, Nintendo 64, Game Boys, Mega Drive, Master System | UDP 47720 to 47735 |
| Classic adventures | UDP 47770 to 47777 |
| DOS games over IPX | UDP 213, on the computer that hosts |
| Windows games made for Steam | see [wine-pogue's list](https://github.com/geoffwoollams/wine-pogue/wiki/Options#ports) |
| **Playing nearby**, and **Send to another Pogue** | TCP 47624 and UDP 47625, and mDNS (UDP 5353) to find each other |

Each copy of a game on a computer takes a port of its own, which is why there are several.

The commands below need your password. Use only the lines for the consoles you play.

### ufw (Ubuntu, Linux Mint and others)

```bash
sudo ufw status                    # "inactive": it isn't in the way
sudo ufw allow 3075:3082/udp       # Xbox
sudo ufw allow 36020:36036/udp     # Xbox 360
sudo ufw allow 45380:45387/udp     # PlayStation
sudo ufw allow 27520:27527/udp     # PlayStation 2
sudo ufw allow 47630:47637/udp     # PlayStation 3
sudo ufw allow 47700:47777/udp     # all the other consoles, and adventures
sudo ufw allow 47624/tcp           # Playing nearby
sudo ufw allow 47625/udp           # Playing nearby
sudo ufw allow 5353/udp            # Playing nearby
```

To take one back, put `delete` after `ufw`: `sudo ufw delete allow 3075:3082/udp`.

### firewalld (Fedora, openSUSE and others)

```bash
sudo firewall-cmd --permanent --add-port=3075-3082/udp     # Xbox
sudo firewall-cmd --permanent --add-port=36020-36036/udp   # Xbox 360
sudo firewall-cmd --permanent --add-port=45380-45387/udp   # PlayStation
sudo firewall-cmd --permanent --add-port=27520-27527/udp   # PlayStation 2
sudo firewall-cmd --permanent --add-port=47630-47637/udp   # PlayStation 3
sudo firewall-cmd --permanent --add-port=47700-47777/udp   # all the other consoles, and adventures
sudo firewall-cmd --permanent --add-port=47624/tcp --add-port=47625/udp --add-service=mdns   # Playing nearby
sudo firewall-cmd --reload
```

To take one back, use `--remove-port` in place of `--add-port`, then `--reload`.

### PlayStation 3 games, and one rule for everything

Some PlayStation 3 games also open TCP connections, on ports of their own choice, so there is no list to allow. Let in everything from the other player's computer instead. This covers the other consoles too, so do it only for a computer you trust. With the address of the other computer:

```bash
# ufw
sudo ufw allow from 192.168.1.20

# firewalld
sudo firewall-cmd --permanent --zone=trusted --add-source=192.168.1.20
sudo firewall-cmd --reload
```

## More about each console

- [xbox-pogue](https://github.com/geoffwoollams/xbox-pogue/wiki/Playing-together)
- [xenia-pogue](https://github.com/geoffwoollams/xenia-pogue/wiki/Playing-together) (Xbox 360)
- [psx-pogue](https://github.com/geoffwoollams/psx-pogue/wiki/Playing-together) (PlayStation)
- [ps2-pogue](https://github.com/geoffwoollams/ps2-pogue/wiki/Playing-together)
- [ps3-pogue](https://github.com/geoffwoollams/ps3-pogue/wiki/Playing-together)
- [ppsspp-pogue](https://github.com/geoffwoollams/ppsspp-pogue/wiki/Playing-together) (PSP)
- [dolphin-pogue](https://github.com/geoffwoollams/dolphin-pogue/wiki/Playing-together) (GameCube)
- [melonds-pogue](https://github.com/geoffwoollams/melonds-pogue/wiki/Playing-together) (Nintendo DS)
- [flycast-pogue](https://github.com/geoffwoollams/flycast-pogue/wiki/Playing-together) (Dreamcast)
- [retro-pogue](https://github.com/geoffwoollams/retro-pogue/wiki/Playing-together) (older consoles)
- [scummvm-pogue](https://github.com/geoffwoollams/scummvm-pogue/wiki/Playing-together) (adventures)
- [ruffle-pogue](https://github.com/geoffwoollams/ruffle-pogue/wiki/Playing-together) (Flash)
- [linux-pogue](https://github.com/geoffwoollams/linux-pogue/wiki/Playing-together) (Linux)
