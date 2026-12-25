# 15. Settings

**☰ → Edit → Settings…** (Ctrl+,) opens the settings. On a Mac, **Settings…** (⌘,) is also in the Helon menu. **Ctrl+K** can also search for any setting by name.

![The Settings dialog](../docs/images/settings.png)

The settings have five tabs: **General**, **Devices**, **MIDI / Audio / BPM**, **OSC**, and **Project**.

Most settings belong to this computer. The BPM source and the **Project** page are saved in the show. The Art-Net and sACN settings are saved in the show too, so check **Setup → Output** after you open someone else's show. A new show and the demo show keep the output settings you have.

While the console is locked, the device, network, OSC, and project settings can't be changed.

## General

### Options

- **Language**: English, French, German, or Spanish. The window reloads in the new language, and other open windows follow.
- **Controls**: **Simple** shows the common controls and puts the rest in menus; **Full** shows them all. Only the screen changes: shows, shortcuts, and mappings work the same in both. **View → Simple controls** and **Full controls** switch too.
- **Display ratio**: scales the whole interface, from 75% to 200%, for big or small screens.
- **Large controls**: bigger buttons, sliders, tabs, and fields, easier to hit with a finger.
- **Theme**: Dark, Dark sepia, Light, Sepia, High contrast, or Liquid glass. If your computer is set to ask for more contrast, Helon starts in High contrast the first time.

### Scenes

- **New scenes: one look at a time**: new scenes are made Solo, so starting one stops the others. When it's off, scenes stack: red + flashing = red and flashing. Scenes you already made keep how they play.
- **Split scene tiles: left plays, right selects**. When it's off, a click plays or stops the scene and selects it.

### Features

Features that are off by default, to keep the console simple until you need them:

- **Cue lists**: the Cue List button. See [Cue lists](11-cue-lists.md). Shows that hold cue lists still open and play them with this off.
- **Video in pixel mapping**: the Video effect in Mapping and Color Mapping. See [Pixel mapping and video](09-pixel-mapping-and-video.md).
- **Scene morphing**: the Morph switch on the A/B crossfader. See [Scene morphing](07-scenes-and-playback.md#scene-morphing).

### Touch

- **Lock Edit Mode**: hides the Touch page **Edit** button, so pages can't be rearranged by accident.
- **Open Touch mode in full screen**: goes full screen while the Touch workspace is shown.

### Network

- **Remote instance name**: tells consoles apart on the network.
- **Phone and tablet remote**: on/off, its **Port**, the address to open, and the **Access code**. The code has 5 digits, or type your own (5 to 32 characters). **New code** makes a new random code; every connected phone must type it again. See [the phone remote](12-controllers-and-remotes.md#the-phone-and-tablet-remote).
- The code is stored sealed with this computer's own key. If the computer can't seal it, the remote gets a new code each time Helon starts, and a note here says so.

### Startup

- **Load the last show file**. When it's off, the console starts with a new, empty show (output settings are kept). A show with unsaved changes always comes back.
- **Show the welcome guide** opens the first-run guide again.

To start straight in operator view, open **View → Operator view…** and tick **Start in operator view when Helon opens on this computer**.

### Crash reports

- **After a crash**: **Ask to save a report**, **Always save a report**, or **Never save a report**. Reports stay on this computer.
- **Crash reports…** opens the list.

### Updates

- **Check for updates automatically**. When it's on, a new version downloads in the background and installs when you quit Helon, never during a show. On a Mac, Helon tells you that a new version is out, and you download it yourself (see [Updates](01-getting-started.md#updates)).
- **Check for Updates…** checks now. It is also in the **Help** menu.

## Devices

Every output and input device:

- **Art-Net nodes**, found by discovery or added with **Add ▾ → Art-Net node by IP address…**, with their ports and universes. You can also program a node's ports, name, and network settings.
- **USB DMX interfaces**, with their output universe and DMX input. **Look for USB DMX interfaces** finds them by itself; **Add ▾ → USB DMX interface on a serial port…** adds one by hand. **Use as Open DMX** sets up an [Open DMX cable](03-output-and-hardware.md#open-dmx-cables).
- **sACN output**: **Open Output settings** goes to its settings.
- **DMX input** for Map DMX and Map Ports: **Art-Net input**, **sACN input** with its universes, and **Accept from** (which senders are heard).
- **Active** switches a device off without forgetting it. **Refresh** looks for devices again.

See [Output and hardware](03-output-and-hardware.md).

## MIDI / Audio / BPM

- **BPM source**: **Tap tempo**, **Audio sync** (beat detection), or **MIDI clock sync**. It is saved with the show. Ableton Link is shown but not built yet.
- **Tap the tempo with the T key**: turn it off so a stray key can't change the tempo. **TAP** and mapped keys still work.
- **Audio devices**: the **Input device** used for beat detection, audio levels, spectrum effects, and LTC.
  - **Input gain** raises a quiet line or microphone. Keep the level out of the red.
  - **Listen to**: low (kick and bass), mid (snare and vocals), or high (hi-hats).
  - **Beat sensitivity**, **Tempo range**, and **Input latency (ms)** tune the beat detection. If the lights land after the kick, raise the latency.
  - **Output device** and **Click on the beat**: a click on every beat (higher on every 4th), for checking the sync on headphones.
- **MIDI clock**: the **Clock input** it comes from, with a monitor that shows which inputs send clock.
- **Timecode**: **Timecode input** is Off, MTC from a MIDI input, or LTC on an audio input (pick its channel). It is set for this computer, not saved in the show. See [Timecode](10-timeline-and-timecode.md#timecode).
- **MIDI devices**: each connected device, whether Helon uses it, **Send feedback (lights and faders)**, its **Template**, and **Pads follow the bank** for Launchpads.

## OSC

- **OSC input**: **Receive OSC**, the **Incoming port** (7000 by default), and **Listen on** (which network card).
- **Accept from**: only these senders are heard. Separate addresses with commas, and write a range as `192.168.1.0/24`.
- **OSC output**: **Send OSC feedback**, the **Outgoing address**, and the **Outgoing port** (7001 by default).
- **Built-in addresses**: the commands that work without mapping.

See the [OSC command reference](17-osc-reference.md).

## Project

These settings are saved in the show.

- **Live edit priority**: **High** puts the LIVE programmer above every scene; **Normal** merges it with scenes.
- **Live edit data**: **Always keep live edit data** puts LIVE values aside while you EDIT a scene and brings them back; **Discard live edit data** releases them when you start editing.
- **Color turns the light on**: the first color you give a light also raises its dimmer to full, if nothing has set the dimmer. Turn it off to keep color and brightness apart.

Next: [Keyboard shortcuts →](16-keyboard-shortcuts.md)
