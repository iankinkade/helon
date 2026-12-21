# 3. Output and hardware

Helon sends DMX three ways, and you can use them all at once:

- **Art-Net 4** over Ethernet, to Art-Net nodes and fixtures with a network port.
- **sACN (ANSI E1.31)** over Ethernet, multicast or unicast.
- **USB DMX interfaces** that use the **Enttec DMX USB Pro** protocol (the Pro itself and its clones).

Output runs in its own engine process at a steady frame rate (40 Hz by default). A busy window, a dialog, or a crashed panel never stops the lights.

## The Output page

**Setup → Output**

![The Output page](../docs/images/output.png)

### Engine

- **Frame rate**: how many DMX frames a second are sent. 40 Hz suits almost every rig. Lower it only for old receivers that cannot keep up.
- **Measured**, **Jitter (mean / max)**, and **Work per frame**: how steady the output loop is. Jitter of a few milliseconds is normal.
- **Active universes**, **Packets**, and **Send errors**: what is going out. Send errors usually mean a cable or network card problem.
- **Receiving (6454)**: whether Helon can hear Art-Net replies on port 6454. If another Art-Net program is open on this computer, it may hold the port.

### Network

**Network interface** picks the network card that Art-Net and sACN send on. **Automatic** works when you have one wired network. With Wi-Fi and Ethernet both connected, pick the card your lighting network is on. **Rescan** finds cards you plugged in after Helon started.

Give the computer an address on the same subnet as your nodes. Many Art-Net nodes default to the `2.x.x.x` or `10.x.x.x` ranges, and many sACN devices use DHCP or `192.168.x.x`.

### Art-Net 4

- **Output enabled** turns Art-Net on.
- **Transmit mode**:
  - **Auto (unicast > 15)**: broadcasts while few universes are used. Above the threshold, each universe goes by unicast only to the nodes that asked for it. This is the best choice for most rigs.
  - **Broadcast**: every universe goes to the whole subnet. Simple, but heavy on big rigs and Wi-Fi.
  - **Unicast**: only to the nodes that answer ArtPoll, plus any **Unicast targets** you type in (one IP address per line). Use targets for a node on another subnet or one that doesn't answer discovery.
- **Universe 1 = port address**: Helon counts universes from 1. Art-Net counts port addresses from 0, so by default Helon's universe 1 is Art-Net port address 0 (Net 0, Sub-Net 0, Universe 0). Change the offset if your nodes count differently.
- **Keep-alive (ms)**: a universe that doesn't change is still sent at this interval, so receivers don't time out.
- **Send ArtSync each frame**: tells nodes to update every universe at the same moment. Leave it on for multi-universe rigs, if your nodes support it.
- **Take nodes outside this subnet**: off by default. With it off, a stray or forged node on another network cannot receive your DMX.

The **Art-Net nodes** list shows every node that answered discovery: its name, IP address, the universes its outputs carry, and its MAC address. **Poll now** asks again.

### sACN (E1.31)

- **Output enabled** turns sACN on.
- **Transmit mode**: **Multicast (239.255.x.x)** is the norm. Each universe goes to its own multicast group, and receivers join the ones they need. Use **Unicast** on networks whose switches handle multicast badly.
- **Priority (0–200)**: receivers that hear two sources for the same universe take the higher priority. The default is 100. **Per-universe priority** overrides it for single universes, one per line, like `1=150`.
- **Source name**: what receivers show as the sender.
- **Keep-alive (ms)**: as for Art-Net.
- **Send sync packets each frame** and **Sync universe**: E1.31 synchronization, for receivers that support it.
- **Announce universes**: universe discovery packets every 10 seconds, so sACN tools can see what you send.

## USB DMX interfaces

**Edit → Settings → Devices** lists the interfaces. Helon looks for Enttec DMX USB Pro interfaces and clones on the serial ports every couple of seconds. When one is plugged in, give it an **output universe**.

For a clone that Helon does not recognize, use **Add → USB DMX interface on a serial port…** and type its port, for example `COM5`. If a port shows as **in use by another app**, close the other program (or its driver utility).

## Devices and universes

**Edit → Settings → Devices** is where you manage every output device:

- Each Art-Net node, with its outputs (**Port universe**). **Program ports** sends new port addresses to the node (ArtAddress), and the node keeps them after a restart. You can also change a node's name, IP address, and subnet mask from here. Take care: a node moved to another subnet may no longer be reachable.
- **Add an Art-Net node** by IP address, for a node that does not answer discovery or sits on another subnet. It gets every universe by unicast.
- A node or interface you no longer use can be switched off with **Active**. That way it does not raise the output alert.

Universes are only sent when something is patched on them, or when you activate them on **Setup → Patch**.

## Checking the rig

### Identify and test

On **Setup → Patch**:

- **Identify** blinks the fixtures patched on the universe shown, and the rest of the rig goes dark.
- **Color test** cycles red, green, blue, then white, one second each. If a color doesn't light, or lights the wrong color, the fixture is in the wrong mode or its channels are in a different order.
- **Channel Check** steps through the fixtures (or channels) one at a time with ← and →, so you can walk the rig and check each fixture.
- **Test pattern** and raw levels: select channels on the grid and set a raw value. Raw levels override fixture output on those channels until you clear them. **Zero universe** releases raw levels, test values, and the test pattern on that universe. The fixtures stay patched.

**Tools → DMX Levels** opens the patch grid in **Channels** view, where you can watch the values going out.

### RDM: the Hardware Manager

**Tools → Hardware Manager** finds RDM devices behind your Art-Net nodes. RDM works over Art-Net only, not over USB interfaces.

1. Make sure Art-Net output is on.
2. Press **Discover**. For devices you just plugged in, use **Full rediscovery**: the nodes forget their tables and search their DMX lines again, which takes a few seconds.
3. Select a device to see its manufacturer, model, footprint, personality, DMX address, label, and hours.
4. **Identify** makes the device flash or move so you can find it.
5. Change its **DMX address**, **label**, or **personality** and send it to the device.
6. **Link to a fixture…** ties the device to a patched fixture. Then **Patch as discovered** moves the patch to where the device is, or **Push patch address** sets the device to the address in the patch. Helon points out where the patch and the device differ.

## The output alert

If output fails during a show, a **red square with a warning sign** appears in the bottom-right corner. Click it to see what is wrong:

- An Art-Net node stopped answering.
- A USB DMX interface was unplugged or reports an error.
- Sending to the network is failing (check the cable and the network interface).
- The output loop is stalling: fewer frames a second than the target.
- The engine is not running.

The alert goes away by itself once the problem is fixed. A node or interface you no longer use can be switched off in **Settings → Devices** so it does not raise the alert.

## Before a show

- Check that the status bar shows output running, at the frame rate you expect.
- Run **Identify** or **Channel Check** on each universe.
- Make sure **Windows sleep** is off. Helon already stops Windows from suspending its timers and network while it runs.
- **Lock** the show (**Ctrl+L**) so a stray click can't change it.
