# Playing together

Pogue 0.8.0 and older don't have this for console games. Their DOS games can already play over a network: see [DOS games](DOS-games#network-play-ipx).

Console games that could link several consoles can do it here too: between computers, between players at one computer, or both at once. It is on from the start. **The game needs a mode of its own for it**, and that is where you meet:

| Console | What the game calls it | Players |
|---|---|---|
| Xbox, Xbox 360 | System Link | as many as the game allows |
| PlayStation | link cable, or two consoles | two consoles |
| PlayStation 2, PlayStation 3 | LAN, local network or System Link | as many as the game allows |

Everyone needs their own copy of the game, in the same edition and with the same updates. The old online services (Xbox Live, PlayStation Network) aren't part of this.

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

1. Open **Settings**, **Advanced**.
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
| DOS games over IPX | UDP 213, on the computer that hosts |
| Windows games made for Steam | see [wine-pogue's list](https://github.com/geoffwoollams/wine-pogue/wiki/Options#ports) |
| Pogue's **Send to another Pogue** | TCP 47624 and UDP 47625, and mDNS (UDP 5353) to find each other |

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
```

To take one back, put `delete` after `ufw`: `sudo ufw delete allow 3075:3082/udp`.

### firewalld (Fedora, openSUSE and others)

```bash
sudo firewall-cmd --permanent --add-port=3075-3082/udp     # Xbox
sudo firewall-cmd --permanent --add-port=36020-36036/udp   # Xbox 360
sudo firewall-cmd --permanent --add-port=45380-45387/udp   # PlayStation
sudo firewall-cmd --permanent --add-port=27520-27527/udp   # PlayStation 2
sudo firewall-cmd --permanent --add-port=47630-47637/udp   # PlayStation 3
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
