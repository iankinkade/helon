# 18. Troubleshooting and FAQ

## The lights don't respond

Work down this list:

1. **Is output on?** The status bar shows a red **No output** button when nothing is sent to the lights. Click it to open **Setup → Output**, then switch on **Send Art-Net**, **Send sACN**, or **Send over USB** on the card for your box. **Find interfaces** on the same page searches the network and USB and says what to check.
2. **Is something playing?** Check that the **Grand Master** is up and **Blackout** is off. The status bar shows **Blackout on** or **Grand Master at 0%** when they make everything dark: click it to undo. Then press a scene, or raise Intensity in the programmer.
3. **Right network?** In **Setup → Output → Advanced → Network interface**, pick the network card that is connected to the lighting network, especially if you also have Wi-Fi. See [Helon uses another network](#helon-uses-another-network) below.
4. **Same subnet?** The computer and the nodes must be on the same subnet. For example, a computer at `192.168.1.20` can't reach a node at `2.0.0.10` unless you add a matching address. Check the node's address on its screen or in its manual.
5. **Does the node show up?** The **Art-Net** card says **Connected** with the boxes that answered, and **Advanced → Art-Net nodes** lists them. If yours is missing, check the cable, the subnet, and the firewall (below). As a test, add it by IP address in **Edit → Settings → Devices → Add ▾**. sACN boxes never answer, so they never show up: use **Identify** and watch the lights.
6. **Universe numbers match?** Helon counts universes from 1. Art-Net counts port addresses from 0, so Helon's universe 1 is Art-Net 0:0:0 by default. Check **Universe 1 = port address** under **Advanced → Art-Net 4**, and the node's port settings.
7. **Fixture address and mode match?** The fixture's own menu must show the same start address and the same DMX mode as the patch. **Addresses…** above the patch grid lists them. Use **Identify** and **Color test** on **Setup → Patch**: a wrong color means the wrong mode or channel order.
8. **Is a fixture parked?** A parked channel holds its value whatever plays.

## Lights stay on, or ignore Blackout

- **Raw levels** in the status bar means some channels have raw levels from the patch grid. They win over fixtures and scenes, and **Blackout** and the **Grand Master** don't change them. Click the button, then **Release all raw levels** (or **Show them** to see which).
- **Programmer** in the status bar means the programmer holds values for some lights, and scenes can't change them. Click it and choose **Release the programmer**, or save them as a scene.
- A parked channel also stays where it is.

## The firewall blocks discovery

When Windows first asks whether Helon may use the network, allow it on **private** networks. If you clicked Cancel, open **Windows Security → Firewall & network protection → Allow an app through firewall** and tick Helon for Private networks.

Also make sure the lighting network is set to **Private**, not Public, in Windows network settings.

### On a Mac

If no light gets data, macOS may be blocking Helon. Open **System Settings → Privacy & Security → Local Network** and turn Helon on. If you use the macOS firewall (**System Settings → Network → Firewall**), let Helon accept incoming connections, for discovery, OSC, and the phone remote.

## Helon uses another network

If the network you chose is unplugged or has no address, the Output page says **The network you chose is not there now, so Helon uses another one until it is back**. Plug it back in, or press **Choose the network** to pick another. Helon notices a network that comes back or changes its address within a few seconds. **Rescan** next to **Network interface** looks again at once.

## Another program uses the Art-Net port

The **Art-Net** card says **another program uses the Art-Net port**, and **Advanced → Engine → Receiving (6454)** shows **No**. Another console or a node configuration tool is holding the port. Close it and restart Helon. Helon still sends Art-Net, but it can't see which boxes answer, or use RDM.

## The USB interface isn't found

- Make sure **Send over USB** is on in **Setup → Output**.
- Unplug and replug it. Helon looks for interfaces every couple of seconds.
- If the USB card says the port **is in use by another program**, close that program or the interface's own utility. Helon keeps trying and picks it up once it is free.
- For a clone that isn't recognized, add it by its COM port in **Edit → Settings → Devices → Add ▾ → USB DMX interface on a serial port…** (Windows **Device Manager → Ports** shows the number). On a Mac, the port looks like `/dev/tty.usbserial-…`.
- Install the FTDI driver if Windows doesn't show a COM port for it.
- A plain **Open DMX** cable can't answer, so Helon never finds it by itself. Press **Use as Open DMX** on the USB card. See [Open DMX cables](03-output-and-hardware.md#open-dmx-cables). If its lights flicker, close other programs: the computer makes the DMX signal for these cables.

## The red warning square appeared

That is the [output alert](03-output-and-hardware.md#the-output-alert). Click it to see what failed. It clears by itself when the problem is fixed. Switch off devices you no longer use (**Active** in **Edit → Settings → Devices**) so they don't raise it.

## Output stutters

- Check **Setup → Output → Advanced → Engine**: **Measured** should sit at the frame rate you set, with low **Jitter**.
- On Wi-Fi, use **Auto** or **Unicast** transmit mode rather than Broadcast, or better, use a cable.
- Close heavy programs, and plug the laptop in. Battery saver can slow timers.
- Lower the frame rate only if old receivers can't keep up.

## Effects are too fast or slow

Effects follow the **BPM**. Check the tempo, **FX speed** (double-click it for 100%), and the scene's **Speed**. With Simple controls, FX speed is under **Performance**. If the tempo comes from audio or MIDI clock, check the **BPM source** in **Edit → Settings → MIDI / Audio / BPM**.

## A song, video, or model is missing

They are linked by path. Use **Relink…** where they are used, and keep them next to the show file from now on. **File → Check for missing files** lists everything missing.

## A file won't import

Helon refuses files that are far bigger than any real file of their kind, or that look damaged, so they can't fill memory or hold up the lights. The message says the file **is too big**, **is too big once unpacked**, or **took too long to read**. This applies to fixture files (GDTF, QLC+, Open Fixture Library), shows, FX racks, and online library downloads. Get a fresh copy of the file from where it came from, or try another fixture file.

## I can't edit anything

- **Locked** in the top bar means the console is locked. Press **Ctrl+L**, or **Edit → Unlock…**. See [Lock](14-shows-and-files.md#lock).
- Full-screen Touch pages with **Blackout** and **Hold to exit** at the top right is [operator view](12-controllers-and-remotes.md#operator-view). To leave, press and hold **Hold to exit** (or **Esc**) for 2 seconds, or press **Ctrl+L** and choose **Leave**. If Helon opens in operator view every time, untick **Start in operator view when Helon opens on this computer** in **☰ → View → Operator view…**, then press **Cancel**.

## The phone remote wants a new code

On some computers Helon can't store the access code safely. Then the remote gets a new code each time Helon starts, and **Edit → Settings → General → Network → Phone and tablet remote** says so. Look up the code there after each start. See [the phone remote](12-controllers-and-remotes.md#the-phone-and-tablet-remote).

## Windows says "Windows protected your PC"

The installer is not code-signed yet. Click **More info → Run anyway**. Only download Helon from the [official releases page](https://github.com/iankinkade/helon/releases).

## macOS won't open Helon

The Mac app is not code-signed yet, so macOS blocks it the first time. Try to open it once, then go to **System Settings → Privacy & Security**, scroll down, and choose **Open Anyway**. You need to do this again after you install a new version.

If macOS says the app doesn't work on this Mac, you may have the file for the other chip: **arm64** is for Apple silicon, **x64** for Intel.

## The Mac asks for a password for the Keychain

Helon stores the phone remote's access code in the macOS Keychain, so macOS may ask for your login password when you use the remote. It can ask again after you install a new version, because the app is not signed yet. If you say no, your saved code is kept, but the remote uses a new one until Helon starts again and you allow it. Without the remote, Helon never asks.

## Updates

- **Help → Check for Updates…** shows where an update is and any error.
- **"Could not check for updates: No internet connection"**: the check needs internet access. Connect, then press **Check again**.
- **"Updates work only in the installed app"**: you are running a development build.
- **On a Mac**, Helon can't install updates by itself yet. Click **Update to *version*…** in the status bar, open the download page, and drag the new Helon into Applications over the old one.
- An update **never installs during a show**. It installs when you quit, or when you press **Restart and update** (it saves the show first if it has changes).

## Helon crashed

Your work is safe: the next launch brings back the recovery copy. After a crash, Helon asks whether to **Save report**. Reports stay on this computer and hold no show or personal files. To send one with a bug report, open **Help → Crash reports…**, press **Copy**, and paste it into a [new issue](https://github.com/iankinkade/helon/issues/new/choose), or press **Email…**.

If you are asked for the logs, they are in `%APPDATA%\Helon\logs` on Windows, and in `~/Library/Application Support/Helon/logs` on a Mac.

## FAQ

**Is there a Mac version?**
Yes, since version 1.5.0. It needs macOS 13 or later, on Apple silicon or Intel. See [Install on a Mac](01-getting-started.md#install-on-a-mac).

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
