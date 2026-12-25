# 20. A backup computer

A computer can freeze, crash, or lose power in the middle of a show. A second computer running Helon, ready to take over, keeps the stage lit while you sort out the first one.

This chapter shows how to set up a backup **by hand**. You keep the two computers in step yourself, and the lights move to the backup when the main computer stops sending. Helon does not yet copy the show between computers or take over by itself.

## How it works

You run two computers with Helon and the same show:

- The **main** computer runs the show.
- The **backup** computer has the same show open and is ready to go.

How the lights pick between them depends on the protocol:

- **sACN** has a **priority**. Both computers send at the same time, and the main one sends at a higher priority. Receivers follow the highest priority they hear. If the main one stops, they follow the backup. This is the best way to run a backup.
- **Art-Net** has no priority. Only one computer should send at a time, and you switch over by hand.
- **USB DMX interfaces** plug into one computer. To switch, you move the interface (or the DMX cable) to the backup.

## What you need

- Two computers with the same version of Helon. One can be Windows and the other a Mac. Check **Help → About** on both.
- A network switch that both computers and your nodes plug into. Give each computer its own IP address on the lighting subnet. See [Output and hardware](03-output-and-hardware.md#network).
- For automatic takeover: nodes or fixtures that **support sACN priority**. See [Does my node support it?](#does-my-node-support-it) below.

## Keeping the show the same on both computers

A show is one `.lshow` file (see [Shows, files, and safety](14-shows-and-files.md)). The backup needs an up-to-date copy of it.

1. Make all your changes on the **main** computer only.
2. Press **Ctrl+S** to save.
3. Copy the show folder to the backup computer, with a USB stick or a shared network folder. Include any songs, videos, and 3D models: they are linked by path, not saved in the show.
4. On the backup computer, open the copy with **File → Open…**.
5. Check the backup's output settings (next section). They came over with the show.

Always copy **from the main computer to the backup**, never the other way. If you change something on the backup by mistake, make the same change on the main computer, save, and copy again.

Things to know:

- **Output settings travel with the show.** The show file holds the Art-Net and sACN settings, including the sACN **Priority** and **Source name**. So after every copy, the backup has the main computer's priority (for example 100) until you change it back. Check it every time.
- **USB interfaces stay with each computer.** A show opened on another computer keeps that computer's own USB interfaces.
- **The network card may differ.** If the network you chose on the main computer is not on the backup, Helon uses another one and says so at the top of **Setup → Output**. Click **Choose the network** and pick the backup's lighting network.
- Each computer keeps its own **recovery copy** and its own **Backups** folder. Those protect against a crash on that computer. They don't copy anything to the other one.
- Turn on **Settings → General → Load the last show file** on the backup, so it reopens the show if it restarts.

## Setting up sACN priority

Do this on both computers, in **Setup → Output**.

1. Turn on **Send sACN** on the sACN card.
2. Open **Advanced**, and find **sACN (E1.31)**.
3. Set **Priority (0–200)**:
   - Main computer: **100** (the default).
   - Backup computer: **90**.
4. Set **Source name** so you can tell them apart in your node's settings page, for example `Helon MAIN` and `Helon BACKUP`.
5. Use the same **Transmit mode** on both. **Multicast** is the norm.
6. Leave **Per-universe priority** empty on both, unless you have a reason to use it. It overrides **Priority** for single universes, one per line, like `1=150`. If you use it, give the backup lower numbers than the main computer on every universe.
7. Leave **Keep-alive (ms)** at its default (1000). It makes sure the main computer keeps sending often enough, even when nothing changes on stage.

Leave the gap between the two priorities: don't set both to 100. With equal priorities, receivers mix the two sources together, or jump between them.

### What happens when the main computer stops

- **Helon closes, or you turn off Send sACN**: Helon tells the receivers that it is stopping. They switch to the backup straight away.
- **The computer crashes, freezes, or loses power, or its network cable comes out**: the receivers can't be told. They wait for about **2.5 seconds** with no data from it (the sACN standard's timeout), then follow the backup. Some receivers hold the last look during that wait. Others may flash or fade. Test yours.
- **The main computer comes back**: as soon as receivers hear priority 100 again, they follow the main computer again.

### What the backup shows

When it takes over, the stage shows **whatever is playing on the backup computer**. While the main computer is running, nothing the backup sends reaches the stage, so you won't see it on the lights.

Pick one of these:

- **Mirror the show**: press the same scenes, or **GO** on the same cues, on both computers as the show runs. The takeover is then hard to notice.
- **A safe look**: keep a simple wash playing on the backup, so the stage is never dark. Then you run the rest of the show from the backup by hand.

Keep the backup's **Grand Master** up and **Blackout** off, or it takes over with a dark stage.

### Does my node support it?

sACN priority only works if the receiver handles it. Look in your node's or fixture's manual for **sACN priority**, **multiple sources**, or **merge**.

- **Priority merge**: the receiver follows the highest priority. This is what you want.
- **HTP merge** (highest takes precedence): the receiver mixes both sources, and the higher value wins on each channel. The backup's levels then show up on stage while the main computer runs. Don't use this for a backup.
- **LTP merge** (latest takes precedence): the receiver follows whichever source changed last. Don't use this for a backup either.
- **One source only**: some simple receivers listen to the first source they hear, or jump between two sources. They won't take over properly.

If your receivers don't support priority, set up the backup like Art-Net (below): only one computer sends at a time.

## Art-Net: switch by hand

Art-Net has no priority. If two computers send the same universe, the nodes may mix them or flicker between them. So only one computer should send Art-Net at a time.

On the **backup** computer:

1. Open the show.
2. In **Setup → Output**, turn off **Send Art-Net**.
3. Check that the status bar says **No output** (or doesn't show Art-Net). That is expected on the backup.

The main computer sends Art-Net as usual. To switch over, see [Switching over by hand](#switching-over-by-hand).

If your nodes take both sACN and Art-Net, consider using sACN with priority for the show instead. Then the takeover happens by itself.

## USB DMX interfaces

A USB interface belongs to one computer. To switch over, unplug it from the main computer and plug it into the backup. Helon finds it within a couple of seconds. If you have two interfaces, you can instead move the DMX cable from one to the other. Give the interface the same output universe on both computers (**Settings → Devices**).

## Before the show

On the **main** computer:

- [ ] The show is saved (**Ctrl+S**), and the latest copy is on the backup.
- [ ] **Send sACN** is on, **Priority** is **100**, **Source name** says it is the main.
- [ ] Output runs at the frame rate you expect (status bar).

On the **backup** computer:

- [ ] Helon is open with the same show (check the title bar).
- [ ] **Send sACN** is on, **Priority** is **90**, **Source name** says it is the backup.
- [ ] **Send Art-Net** is **off**, if you use Art-Net.
- [ ] The right network is chosen in **Setup → Output → Advanced → Network**.
- [ ] Grand Master up, **Blackout** off, and the backup is playing the look you want it to take over with.
- [ ] Sleep and screen-off are turned off in the computer's power settings, and the laptop is plugged in.

Test the takeover:

1. On the main computer, turn off **Send sACN**. The stage should go to the backup's look straight away.
2. Turn **Send sACN** back on. The stage should go back to the main computer.
3. Pull the main computer's network cable. After about 2.5 seconds, the stage should go to the backup's look.
4. Plug the cable back in. The main computer takes over again.

Then **Lock** both computers (**Ctrl+L**) so a stray click can't change them.

## Switching over by hand

Use this when the main computer fails and the backup has not taken over by itself, for example with Art-Net or receivers without priority.

1. If the main computer still responds, turn off **Send Art-Net** and **Send sACN** on it, or close Helon. Otherwise, unplug its network cable so it can't come back halfway through the show.
2. On the backup computer, press **Ctrl+L** to unlock it. Output settings can't be changed while it is locked.
3. In **Setup → Output**, turn on **Send Art-Net** (or **Send sACN**).
4. Play the scene or cue the show is at.
5. Press **Ctrl+L** to lock it again.

For USB, move the interface or the DMX cable to the backup at step 3.

When the main computer is fixed, don't switch back in the middle of a scene. Wait for a quiet moment, such as a blackout or the interval.

## What this does not do

- **No automatic show sync.** Changes made on one computer don't appear on the other. You copy the show file yourself.
- **No playback sync.** The backup doesn't follow what the main computer plays. You mirror it by hand, or keep a safe look playing.
- **No automatic takeover in Helon.** The takeover above is done by your sACN receivers, not by Helon. With Art-Net or USB, you switch by hand.
- **No cover for a network failure.** If the switch or the node fails, both computers lose the stage. Keep a spare switch and cables handy.

[← Back to the contents](README.md)
