# 1. Getting started

## Install

1. Go to the [latest release](https://github.com/iankinkade/helon/releases/latest) and download **Helon-Setup-*version*.exe**.
2. Run the installer. You can pick the install folder. Helon installs for your Windows user only, so it needs no administrator rights.
3. Windows may show **"Windows protected your PC"**. This happens because the installer is not code-signed yet. Click **More info**, then **Run anyway**.
4. When Windows Firewall asks whether Helon may use the network, allow it on **private networks**. Art-Net and sACN discovery need incoming network traffic, and so do OSC and the phone remote.

Helon also opens `.lshow` show files when you double-click them.

### Uninstall

Windows **Settings → Apps → Installed apps → Helon → Uninstall**. Your shows are separate files, so uninstalling never deletes them. Your settings, fixture library, logs, and crash reports stay in `%APPDATA%\Helon` until you delete that folder.

## Updates

Helon looks for a new version about 20 seconds after it starts, and then every 6 hours.

- A new version **downloads in the background** and **installs when you quit Helon**. It never installs or restarts in the middle of a show.
- **Help → Check for Updates…** shows where things stand. When an update is ready, the menu item reads **Update to *version*…**. The dialog then has **Restart and update** to install at once. If the show has unsaved changes, Helon saves it first.
- **Edit → Settings → General → Updates** turns the automatic check off. Help → Check for Updates still works.
- The check needs an internet connection. Without one, nothing happens and the show runs as normal.

> **Coming from 1.1.0?** Version 1.1.0 could not update itself. Install the latest version once by hand, and it keeps itself up to date from then on.

## The welcome guide and the demo show

The first time Helon starts on a computer, a short welcome guide opens:

1. The first page sets the **language**: English, French, German, or Spanish.
2. The middle page explains the three workspaces.
3. The last page opens the **demo show**.

The demo show has four RGB pars, two moving-head spots, and two 8-pixel LED bars. Its scene bank holds washes, a step chase, color, chaser, and move effects, and two pixel mappings. Click a scene tile to play it, and click it again to stop it.

- The demo opens as a new, unsaved show. Your own show is not changed: if it has unsaved changes, you are asked to save it first.
- Your output settings stay as they are. **If output is on, the demo lights your real rig.**
- **Help → Welcome guide…** opens the guide again. **Help → Open demo show** opens the demo at any time.

## A tour of the window

![The Control workspace](../docs/images/hero.png)

### The top bar

| Control | What it does |
|---|---|
| **•••** | The menu: File, Edit, View, Tools, Mappings, Help, and Quit. |
| **SETUP / CONTROL / TOUCH** | The three workspaces (see below). |
| Show name | The open show. A dot after it means unsaved changes. |
| **BPM** | The show tempo. Type a value and press Enter, or nudge it with ↑ and ↓. |
| **TAP** | Tap tempo: tap on the beat (or press **T**). |
| **GO** | Beat GO: moves every playing scene whose drive is Beat GO to its next step. |
| **FRZ** | FX Freeze: holds every effect where it is until you press it again. |
| **FX** | FX Rate: speeds every effect up or down. At 100% effects follow the BPM. Lower slows them to a stop, and higher goes up to 4×. Double-click for 100%. |
| **GM** | The Grand Master: scales the intensity of every fixture. Double-click for 100%. |
| **BO** | Blackout. |
| **Panic** | Stops every scene and the crossfader. It also releases the programmer and raw channel edits, and turns off Highlight, test patterns, and Channel Check. |
| Icons at the right | The Touch window, the visualizer, and the other pop-out windows. |

### The workspaces

- **Setup** is for building the rig. It has three pages: **Patch** (the universe grid and the fixture library), **Fixture profiles** (your profile library), and **Output** (network and DMX output).
- **Control** is for running the show. The **scene bank** is at the top. The **programmer**, **FX**, and **mixer** are on the right.
- **Touch** shows your Touch pages: big buttons and faders for a touchscreen. You can pop them out to their own window or open them on a phone (see [Controllers and remotes](12-controllers-and-remotes.md)).

The **dock** at the bottom left holds the **groups bar** and the **2D layout** of your rig. Setup and Control share it. In Control it can also show the **visualizer**, the **timeline**, or the **cue list editor**.

### The status bar

The bar along the bottom shows:

- **Log**: the last message. Click it to see the full log.
- The **output state**. "No output" means no protocol is switched on.
- The **frame rate**: the output loop's measured rate and its target, usually 40 Hz.
- **Art-Net** and **sACN** status.
- **DMX log**.

A red square with a warning sign appears at the bottom right if output fails during a show. See [Output and hardware](03-output-and-hardware.md#the-output-alert).

### Getting around with the keyboard

- Press **?** at any time to see every keyboard shortcut. That list also shows the keys you mapped in this show.
- **Ctrl+K** searches scenes, presets, groups, commands, and settings.
- **Tab** and **Shift+Tab** move between controls. The control with focus has an outline.
- In a menu, **↑ ↓** move, **→** opens a submenu, **←** closes it, **Enter** runs an item, and **Esc** closes the menu.
- While a dialog is open, Tab stays inside it. **Esc** closes it, and focus goes back to where it was.
- Buttons, faders, and fields have names that screen readers read out.

Next: [Your first show →](02-first-show.md)
