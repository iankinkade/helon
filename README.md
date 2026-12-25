<div align="center">

# Helon

**A live lighting console for Windows and macOS: DMX over Art-Net, sACN, and USB.**

Patch your rig, build looks and effects, and run the show from the keyboard, a MIDI controller, a touchscreen, or your phone.

[![Latest release](https://img.shields.io/github/v/release/iankinkade/helon?label=download&style=for-the-badge&color=f08c2e)](https://github.com/iankinkade/helon/releases/latest)
[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=for-the-badge)](#system-requirements)
[![macOS 13+](https://img.shields.io/badge/macOS-13%2B-555?style=for-the-badge&logo=apple)](#system-requirements)
[![User guide](https://img.shields.io/badge/docs-user%20guide-444?style=for-the-badge)](guide/README.md)

<img src="docs/images/hero.png" alt="Helon playing the demo show: the scene bank at the top, and the 3D visualizer and the programmer's Color page below" width="100%">

</div>

## Download

1. Open the **[latest release](https://github.com/iankinkade/helon/releases/latest)** and download the file for your computer:

   | Computer | File |
   |---|---|
   | Windows 10 or 11 | `Helon-Setup-<version>.exe` |
   | Mac with Apple silicon (M1 or later) | `Helon-<version>-arm64.dmg` |
   | Mac with an Intel chip | `Helon-<version>-x64.dmg` |

2. Install it. Helon is not code-signed yet, so your computer warns you the first time:
   - **Windows:** run the installer. At "Windows protected your PC", choose **More info → Run anyway**.
   - **macOS:** open the .dmg and drag Helon to Applications. Try to open it once, then go to **System Settings → Privacy & Security** and choose **Open Anyway**.
3. Start Helon. A one-page welcome guide asks about your type of show. Pick **Demo show** to open example lights and scenes you can play right away.
4. Patched your own lights? **Make starter show** builds washes, chases, moves, and a Touch page from them in one click.

On Windows, Helon keeps itself up to date. A new version downloads in the background and installs when you quit, never in the middle of a show. On a Mac, Helon tells you when a new version is out, and you download it from here.

## What it does

<table>
<tr>
<td width="50%" valign="top">

### Patch any rig
Drag fixtures onto the universe grid. Import **GDTF** and **Open Fixture Library** files, or download profiles from the built-in **online library** (OFL and QLC+ collections). Build LED matrices and pixel strips in a few clicks.

</td>
<td width="50%" valign="top">

<img src="docs/images/setup-patch.png" alt="The patch grid with fixtures on universe 1">

</td>
</tr>
<tr>
<td valign="top">

<img src="docs/images/programmer-color.png" alt="The programmer's Color page: a color picker and swatches, with four pars set to blue">

</td>
<td valign="top">

### Program fast
Pick fixtures on a 2D layout of your stage, then set intensity, color, position, gobo, and beam. **Fan** values across a selection, or draw a curve on the **Shape** page and let Helon spread it.

</td>
</tr>
<tr>
<td valign="top">

### Effects that follow the beat
Color, chaser, move, value, and curve effects spread across groups using their stage positions. Pixel effects (gradients, plasma, fire, text, an audio spectrum) and **video** play across matrices and strips. Tempo comes from tap, audio, or MIDI clock.

</td>
<td valign="top">

<img src="docs/images/fx-editor.png" alt="A circle Move effect in the FX editor">

</td>
</tr>
<tr>
<td valign="top">

<img src="docs/images/timeline.png" alt="The timeline editor with scenes on four tracks">

</td>
<td valign="top">

### Busk it or program it
Play scenes from a bank, with priorities, fades, solo groups, and an **Autopilot**. Blend any two scenes on the **A/B crossfader**. Lay scenes out on a **timeline** to a song, chase **MIDI or LTC timecode**, or run a theater-style **cue list** with tracking.

</td>
</tr>
<tr>
<td valign="top">

### See it before the rig is up
The visualizer draws your stage in **2D** or **3D**: trusses, beams, gobos, haze, and venue models (OBJ, 3DS, Collada, glTF).

</td>
<td valign="top">

<img src="docs/images/stage-builder.png" alt="The 3D visualizer and stage builder, with lights hung on a truss">

</td>
</tr>
<tr>
<td valign="top">

<img src="docs/images/touch.png" alt="A Touch page with scene buttons, faders, a pan and tilt pad, and a color wheel">

</td>
<td valign="top">

### Hand it over
Build **Touch pages** of big buttons and faders for a touchscreen, and open them on a **phone or tablet** in the browser. **Operator view** shows only those pages, full screen with no editing, for a volunteer or bar staff.

</td>
</tr>
</table>

### And also

- **Output:** Art-Net 4 (with ArtSync and RDM), sACN / E1.31 (multicast or unicast, priorities, sync), Enttec DMX USB Pro interfaces and clones, and plain Open DMX USB cables.
- **Control from anything:** keyboard shortcuts you map yourself, MIDI controllers (Launchpad pads light up to match what they play), OSC (TouchOSC, Companion / Stream Deck, QLab), and DMX input.
- **Built for live use:** a drift-corrected 40 Hz output loop, recovery copies of your show, backups on every save, a lock for show time, a Panic button, and an alert the moment output fails.
- **Easy to start:** a new computer starts with **Simple controls** and a checklist that leads to your first scene. **Full controls** show everything.
- **Paperwork:** print the patch and cue lists, or save them as spreadsheets.
- **Clock triggers:** start scenes at a time of day, or at sunrise and sunset.
- **Accessible:** keyboard access, names for screen readers, large controls, and a high-contrast theme.
- **Languages:** English, French, German, and Spanish.

## Learn it

The **[user guide](guide/README.md)** covers everything, from the first patch to cue lists and timecode. Good places to start:

- [Getting started](guide/01-getting-started.md): install, the demo show, and a tour of the window
- [Connecting to your lights](guide/03-output-and-hardware.md): Art-Net, sACN, and USB interfaces
- [Your first show in 15 minutes](guide/02-first-show.md): patch, program, play
- [Keyboard shortcuts](guide/16-keyboard-shortcuts.md) and the [OSC command reference](guide/17-osc-reference.md)
- [WLED LED strips](guide/19-wled.md), [a backup computer](guide/20-backup-computer.md), and [OBS and Twitch](guide/21-obs-and-twitch.md)

Inside the app, **Help → Manual…** opens a short manual and **?** lists the shortcuts.

## System requirements

- Windows 10 or 11 (64-bit), or macOS 13 or later (Apple silicon or Intel)
- A network card on the same network as your Art-Net or sACN nodes, or an Enttec DMX USB Pro (or clone) or Open DMX cable
- For the 3D visualizer: a graphics card with WebGPU or WebGL 2 support (almost any from the last ten years)

## Feedback and bugs

Found a bug or missing a feature? [Open an issue](https://github.com/iankinkade/helon/issues/new/choose). If Helon crashed, **Help → Crash reports** has a report you can copy into the issue. Reports never leave your computer unless you send them.

---

<sub>This repository holds Helon's installers and user guide. Helon is free to use under its [terms of use](TERMS.txt), and is closed-source software. Copyright © 2026 Ian Kinkade. All rights reserved.</sub>
