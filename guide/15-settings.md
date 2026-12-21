# 15. Settings

**••• → Edit → Settings…** opens the settings. **Ctrl+K** can also search for any setting by name.

![The Settings dialog](../docs/images/settings.png)

Your output settings stay as they are when you open another show, so opening someone else's show doesn't change where your DMX goes.

## General

### Options

- **Language**: English, French, German, or Spanish. The window reloads in the new language, and other open windows follow.
- **Display ratio**: scales the whole interface, for big or small screens.
- **Theme**.

### Scenes

- **Split scene tiles: left plays, right selects**. When it's off, a click plays or stops the scene and selects it.

### Features

Features that are off by default, to keep the console simple until you need them:

- **Cue lists**: the Cue List button. See [Cue lists](11-cue-lists.md). Shows that hold cue lists still open and play them with this off.
- **Video in pixel mapping**: the Video effect in Mapping and Color Mapping. See [Pixel mapping and video](09-pixel-mapping-and-video.md).
- **Scene morphing**: the Morph switch on the A/B crossfader. See [Scene morphing](07-scenes-and-playback.md#scene-morphing).

### Touch

- **Lock Edit Mode**: stops Touch pages from being edited.
- **Open Touch mode in full screen**: goes full screen while the Touch workspace is shown.

### Network

- **Remote instance name**: tells consoles apart on the network.
- **Phone and tablet remote**: on/off, its port, the address to open, and the access code. See [the phone remote](12-controllers-and-remotes.md#the-phone-and-tablet-remote).

### Startup

- **Load the last show file**. When it's off, the console starts with a new, empty show (output settings are kept). A show with unsaved changes always comes back.
- **Show the welcome guide** opens the first-run guide again.

### Crash reports

- **After a crash**: **Ask to save a report**, **Always save a report**, or **Never save a report**. Reports stay on this computer.
- **Crash reports…** opens the list.

### Updates

- **Check for updates automatically**. When it's on, a new version downloads in the background and installs when you quit Helon, never during a show. When it's off, use Help → Check for Updates.

## Devices

Every output and input device:

- **Art-Net nodes**, found by discovery or added by IP address, with their ports and universes. You can also program a node's ports, name, and network settings.
- **USB DMX interfaces**, with their output universe and DMX input.
- **sACN** output and input universes.
- **DMX input** for Map DMX and Map Ports, and which senders it accepts.
- **Active** switches a device off without forgetting it.

See [Output and hardware](03-output-and-hardware.md).

## MIDI / Audio / BPM

- **BPM source**: tap, audio beat detection, or MIDI clock.
- **Audio devices**: the audio input used for beat detection, audio levels, spectrum effects, and LTC. **Click on the beat** sends a click on every beat (higher on every 4th) to the output device, for checking the sync on headphones.
- **MIDI clock**: which port it comes from, with a monitor of the incoming clock.
- **Timecode**: MTC from a MIDI port, or LTC on an audio input. See [Timecode](10-timeline-and-timecode.md#timecode).
- **MIDI devices**: each connected device, whether Helon uses it, feedback (lights and motor faders), templates, and **Pads follow the bank** for Launchpads.

## OSC

- **OSC input**: on/off, the incoming port (7000 by default), and **Listen on** (which network card).
- **Accept OSC from**: only these senders are heard. Separate addresses with commas, and write a range as `192.168.1.0/24`.
- **OSC output**: the outgoing address and port, and **Send OSC feedback**.
- The list of built-in commands that work without mapping.

See the [OSC command reference](17-osc-reference.md).

## Project

- **Live edit**: the priority of live edits, and what happens to live edits.

Next: [Keyboard shortcuts →](16-keyboard-shortcuts.md)
