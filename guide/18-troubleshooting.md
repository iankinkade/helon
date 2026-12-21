# 18. Troubleshooting and FAQ

## The lights don't respond

Work down this list:

1. **Is output on?** The status bar says **No output** when no protocol is on. Turn on Art-Net or sACN in **Setup → Output**, or give your USB interface a universe in **Settings → Devices**.
2. **Is something playing?** Check that the Grand Master (**GM**) is up and **BO** (blackout) is off. Press a scene, or raise Intensity in the programmer.
3. **Right network card?** In **Setup → Output → Network interface**, pick the card that is connected to the lighting network, especially if you also have Wi-Fi.
4. **Same subnet?** The computer and the nodes must be on the same subnet. For example, a computer at `192.168.1.20` can't reach a node at `2.0.0.10` unless you add a matching address. Check the node's address on its screen or in its manual.
5. **Does the node show up?** **Setup → Output → Art-Net nodes** lists the nodes that answered. If yours is missing, check the cable, the subnet, and the firewall (below). As a test, add it by IP address in **Settings → Devices**.
6. **Universe numbers match?** Helon counts universes from 1. Art-Net counts port addresses from 0, so Helon's universe 1 is Art-Net 0:0:0 by default. Check **Universe 1 = port address** on the Output page and the node's port settings.
7. **Fixture address and mode match?** The fixture's own menu must show the same start address and the same DMX mode as the patch. Use **Identify** and **Color test** on **Setup → Patch**: a wrong color means the wrong mode or channel order.
8. **Is a fixture parked?** A parked channel holds its value whatever plays.

## The firewall blocks discovery

When Windows first asks whether Helon may use the network, allow it on **private** networks. If you clicked Cancel, open **Windows Security → Firewall & network protection → Allow an app through firewall** and tick Helon for Private networks.

Also make sure the lighting network is set to **Private**, not Public, in Windows network settings.

## Another program uses the Art-Net port

**Setup → Output → Receiving (6454)** shows **No** when another program holds Art-Net's port, such as another console or a node configuration tool. Close it and restart Helon. Helon still sends Art-Net, but it can't see node replies or RDM.

## The USB interface isn't found

- Unplug and replug it. Helon looks for interfaces every couple of seconds.
- If its port says **in use by another app**, close the other program or the interface's own utility.
- For a clone that isn't recognized, add it by its COM port in **Settings → Devices** (Windows **Device Manager → Ports** shows the number).
- Install the FTDI driver if Windows doesn't show a COM port for it.

## The red warning square appeared

That is the [output alert](03-output-and-hardware.md#the-output-alert). Click it to see what failed. It clears by itself when the problem is fixed. Switch off devices you no longer use (**Active** in Settings → Devices) so they don't raise it.

## Output stutters

- Check **Setup → Output → Measured** and **Jitter**. The rate should sit at the target, with low jitter.
- On Wi-Fi, use **Auto** or **Unicast** transmit mode rather than Broadcast, or better, use a cable.
- Close heavy programs, and plug the laptop in. Battery saver can slow timers.
- Lower the frame rate only if old receivers can't keep up.

## Effects are too fast or slow

Effects follow the **BPM**. Check the tempo, the **FX** rate (double-click for 100%), and the scene's **Speed** knob. If the tempo comes from audio or MIDI clock, check the source in **Settings → MIDI / Audio / BPM**.

## A song, video, or model is missing

They are linked by path. Use **Relink…** where they are used, and keep them next to the show file from now on. **File → Check for missing files** lists everything missing.

## Windows says "Windows protected your PC"

The installer is not code-signed yet. Click **More info → Run anyway**. Only download Helon from the [official releases page](https://github.com/iankinkade/helon/releases).

## Updates

- **No update shows up**: the check needs internet access. **Help → Check for Updates** says if it couldn't reach the server.
- **"Updates work only in the installed app"**: you are running a development build.
- An update **never installs during a show**. It installs when you quit, or when you press **Restart and update**.

## Helon crashed

Your work is safe: the next launch brings back the recovery copy. Helon offers to save a **crash report**. Please send it with a bug report. **Help → Crash reports → Copy**, then paste it into a [new issue](https://github.com/iankinkade/helon/issues/new/choose).

The logs are in `%APPDATA%\Helon\logs` if you are asked for them.

## FAQ

**Is there a Mac version?**
Not yet. Helon runs on Windows 10 and 11.

**How many universes can I use?**
Helon is built for typical rigs of 16 universes, and it handles 64 or more. The limit in practice is your network and your nodes.

**Can two people program at once?**
Several windows can be open on one console: detach the layout, the scene bank, or the visualizer to other screens. Phones and tablets can play Touch pages, but they can't edit.

**Can I use my show on another computer?**
Yes. Copy the `.lshow` file, with its songs, videos, and models if it uses any. The fixture profiles travel inside the show.

**Does Helon send anything about me over the internet?**
Only two things go out. The online fixture library downloads public fixture files when you use it, and the update check downloads a version file from GitHub. Crash reports never leave your computer unless you send one.

**Where do I report a bug or ask for a feature?**
[Open an issue](https://github.com/iankinkade/helon/issues/new/choose).

[← Back to the contents](README.md)
