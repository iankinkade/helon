# 3. Output and hardware

Helon sends DMX three ways, and you can use them all at once:

- **Art-Net 4** over Ethernet, to Art-Net nodes and fixtures with a network port.
- **sACN (ANSI E1.31)** over Ethernet, multicast or unicast.
- **USB DMX interfaces**: the **Enttec DMX USB Pro** and boxes that act like it, and plain **Open DMX** cables (an FTDI chip with no processor).

Output runs in its own engine process at a steady frame rate (40 Hz by default). A busy window, a dialog, or a crashed panel never stops the lights.

## The Output page

**Setup → Output** (or **Tools → Output**)

![The Output page](../docs/images/output.png)

The top of the page has **Find interfaces** and a card for each way out. Everything technical is under **Advanced**, further down. With Simple controls, **Advanced** starts closed: click it to open it.

### Find interfaces

Press **Find interfaces** when you don't know if Helon can see your DMX box. It looks at the networks again, asks the Art-Net nodes, and tries the USB ports. After a few seconds it lists what it **Found**, and what to check for each way that found nothing.

If Art-Net or USB is off, it offers **Turn on Art-Net and look again** or **Turn on USB and look again**. If your computer has more than one network, it may offer **Choose the network**.

sACN boxes and Open DMX cables never answer, so they don't show up here. For sACN, use **Identify** and watch the lights. For a cable, see [Open DMX cables](#open-dmx-cables).

### The output cards

Each card has a switch:

- **Art-Net**: **Send Art-Net**. On for a new show.
- **sACN**: **Send sACN**. Off for a new show.
- **USB**: **Send over USB**. On for a new show. See [USB DMX interfaces](#usb-dmx-interfaces).

Under the switch, the card says how it is doing. For example, **Connected:** and the names of the Art-Net nodes that answer, **Sending, but no box has answered yet**, **Not answering:** for nodes that stopped, or **Sending to every sACN box on the network**.

When a card is on and lights are patched, its **Identify** button blinks the lights on one universe, and the rest of the rig goes dark. With more than one universe, pick the universe first. Press **Stop identify** when you are done.

If the network you chose is not there now (for example, the cable is out), a notice says so and Helon uses another network until it is back. **Choose the network** opens the network choice under **Advanced**.

## Advanced output settings

These are under **Advanced** on **Setup → Output**.

### Engine

- **Frame rate**: how many DMX frames a second are sent. 40 Hz suits almost every rig. Lower it only for old receivers that cannot keep up.
- **Measured**, **Jitter (mean / max)**, and **Work per frame**: how steady the output loop is. Jitter of a few milliseconds is normal.
- **Active universes**, **Packets**, and **Send errors**: what is going out. Send errors usually mean a cable or network card problem.
- **Receiving (6454)**: whether Helon can hear Art-Net replies on port 6454. If another Art-Net program is open on this computer, it may hold the port.

### Network

**Network interface** picks the network card that Art-Net and sACN send on. **Automatic** works when you have one wired network. It uses a VPN or a virtual machine's network only when there is no other. With Wi-Fi and Ethernet both connected, pick the card your lighting network is on. **Rescan** finds cards you plugged in after Helon started.

Helon notices within a few seconds when a network is plugged in, unplugged, or gets a new address. On **Automatic**, it stays on a network where nodes answer, or while sACN is on. To move to a new network, choose it here.

Give the computer an address on the same subnet as your nodes. Many Art-Net nodes default to the `2.x.x.x` or `10.x.x.x` ranges, and many sACN devices use DHCP or `192.168.x.x`.

### Art-Net 4

Turn Art-Net on or off with **Send Art-Net** on its card.

- **Transmit mode**:
  - **Auto (unicast > 15)**: broadcasts while few universes are used. Above the threshold, each universe goes by unicast only to the nodes that asked for it. This is the best choice for most rigs.
  - **Broadcast**: every universe goes to the whole subnet. Simple, but heavy on big rigs and Wi-Fi.
  - **Unicast**: only to the nodes that answer ArtPoll, plus any **Unicast targets** you type in (one IP address per line). Use targets for a node on another subnet or one that doesn't answer discovery.
- **Universe 1 = port address**: Helon counts universes from 1. Art-Net counts port addresses from 0, so by default Helon's universe 1 is Art-Net port address 0 (Net 0, Sub-Net 0, Universe 0). Change the offset if your nodes count differently. Art-Net port addresses end at 127:15:15. A universe past that is not sent over Art-Net (sACN still sends it), and the page says so.
- **Keep-alive (ms)**: a universe that doesn't change is still sent at this interval, so receivers don't time out.
- **Send ArtSync each frame (multi-universe)**: tells nodes to update every universe at the same moment. Leave it on for multi-universe rigs, if your nodes support it.
- **Take nodes outside this subnet**: off by default. With it off, a stray or forged node on another network cannot receive your DMX.

### sACN (E1.31)

Turn sACN on or off with **Send sACN** on its card.

- **Transmit mode**: **Multicast (239.255.x.x)** is the norm. Each universe goes to its own multicast group, and receivers join the ones they need. Use **Unicast** on networks whose switches handle multicast badly. With **Unicast**, type the receivers' IP addresses in **Unicast targets**, one per line. Without targets, nothing is sent.
- **Priority (0–200)**: receivers that hear two sources for the same universe take the higher priority. The default is 100. **Per-universe priority** overrides it for single universes, one per line, like `1=150`.
- **Source name**: what receivers show as the sender.
- **Keep-alive (ms)**: as for Art-Net.
- **Send sync packets each frame** and **Sync universe**: E1.31 synchronization, for receivers that support it.
- **Announce universes**: universe discovery packets every 10 seconds, so sACN tools can see what you send.

### Art-Net nodes

The **Art-Net nodes** list shows every node that answered discovery: whether it is **Online** or **Offline**, its name, IP address, the universes its outputs carry, and its MAC address. Click a universe to identify it. **Poll now** asks again.

## USB DMX interfaces

Use the **USB** card on **Setup → Output**:

1. Plug in the interface.
2. Make sure **Send over USB** is on.
3. The interface shows on the card. Tick it to use it.
4. Type the **Universe** it should send. Leave the box empty to stop its output.

The card then says **Sending universe 1** (or the universe you chose). Other messages tell you what is wrong, for example **Not plugged in** or **Plugged in, output off: enter a universe**. If a port **is in use by another program**, close that program (or its driver utility). Helon keeps trying and picks the interface up once it is free. An interface that hangs during a show is reported and opened again.

**More USB settings…** opens **Edit → Settings… → Devices**. There, **Look for USB DMX interfaces** makes Helon check the serial ports every couple of seconds. For a box that Helon does not recognize, use **Add ▾ → USB DMX interface on a serial port…** and type its port, for example `COM5` on Windows or `/dev/tty.usbserial-…` on a Mac.

### Open DMX cables

An Open DMX cable can't answer when Helon looks for it, so you pick it once:

1. Plug in the cable and turn on **Send over USB**.
2. On the USB card, press **Use as Open DMX** next to its port. Helon remembers it.
3. Type the **Universe** it should send.

The computer makes the DMX signal for these cables, so lights can flicker when the computer is very busy. They only send: no DMX input. For important shows, use a DMX USB Pro or a network box.

## Devices and universes

**Edit → Settings… → Devices** is where you manage every output device:

- Each Art-Net node, with its outputs (**Port 1 universe**, **Port 2 universe**, and so on). **Program ports** sends new port addresses to the node (ArtAddress), and the node keeps them after a restart. Under **Network** you can also change a node's name, IP address, and subnet mask, then press **Apply network**. Take care: a node moved to another subnet may no longer be reachable.
- **Add ▾ → Art-Net node by IP address…** adds a node that does not answer discovery or sits on another subnet. It gets every universe by unicast.
- A node or interface you no longer use can be switched off with **Active**. That way it does not raise the output alert.

A universe is sent while something patched or a raw level uses it. Once nothing uses it, it goes dark and is no longer sent. You can also turn a universe on yourself with **Activate** on **Setup → Patch**. It stays on until you open another show.

## Checking the rig

### Identify and test

On **Setup → Patch**:

- **Identify** blinks the fixtures patched on the universe shown, and the rest of the rig goes dark.
- **Color test** cycles red, green, blue, then white, one second each. If a color doesn't light, or lights the wrong color, the fixture is in the wrong mode or its channels are in a different order.
- **Channel Check** steps through the fixtures (or channels) one at a time with ← and →, so you can walk the rig and check each fixture.
- **Test pattern** and raw levels: select channels on the grid and set a raw value. Raw levels override fixture output on those channels until you clear them. While any are on, a **Raw levels** button shows in the status bar. **Zero universe** releases raw levels, test values, and the test pattern on that universe. The fixtures stay patched.

**Tools → DMX Levels** opens the patch grid, where you can watch the values going out.

### RDM: the Hardware Manager

**Tools → Hardware Manager** finds RDM devices behind your Art-Net nodes. RDM works over Art-Net only, not over USB interfaces.

1. Make sure **Send Art-Net** is on.
2. Press **Discover**. For devices you just plugged in, use **Full rediscovery**: the nodes forget their tables and search their DMX lines again, which takes a few seconds.
3. Select a device to see its manufacturer, model, footprint, personality, DMX address, label, and hours.
4. **Identify** makes the device flash or move so you can find it.
5. Change its **DMX address**, **label**, or **personality** and send it to the device.
6. **Link to a fixture…** ties the device to a patched fixture. Then **Patch as discovered** moves the patch to where the device is, or **Push patch address to device** sets the device to the address in the patch. Helon points out where the patch and the device differ.

## The output alert

If output fails during a show, a **red square with a warning sign** appears in the bottom-right corner. Click it to see what is wrong:

- An Art-Net node stopped answering.
- A USB DMX interface was unplugged or reports an error.
- Sending to the network is failing (check the cable and the network interface). On a Mac, also check **System Settings → Privacy & Security → Local Network**.
- A scene or light has an error. It holds its last look while everything else plays on.
- The output loop is stalling: fewer frames a second than the target.
- The engine is not running.

The alert goes away by itself once the problem is fixed. A node or interface you no longer use can be switched off with **Active** in **Edit → Settings… → Devices** so it does not raise the alert.

If every way out is off, or there is no network for Art-Net and sACN, the status bar shows **No output** instead. Click it to open **Setup → Output**.

## Before a show

- Check the status bar. It should not show **No output**, an alert, or a **Raw levels** button you did not mean to leave on. With Full controls, the status bar also shows the frame rate; with Simple controls it shows only when output is slow, and **…** shows the details.
- Run **Identify** or **Channel Check** on each universe.
- Plug the laptop in. While Helon runs, it stops the computer from suspending its timers and network, and the screen stays on while scenes play. Closing the lid can still put a laptop to sleep.
- **Lock** the show (**Edit → Lock**, or **Ctrl+L**) so a stray click can't change it. Lock has no password: **Ctrl+L** unlocks it again.
