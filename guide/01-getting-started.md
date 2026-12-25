# 1. Getting started

## Install on Windows

1. Go to the [latest release](https://github.com/iankinkade/helon/releases/latest) and download **Helon-Setup-*version*.exe**.
2. Run the installer. It shows Helon's terms of use first. You can pick the install folder. Helon installs for your Windows user only, so it needs no administrator rights.
3. Windows may show **"Windows protected your PC"**. This happens because the installer is not code-signed yet. Click **More info**, then **Run anyway**.
4. When Windows Firewall asks whether Helon may use the network, allow it on **private networks**. Art-Net and sACN discovery need incoming network traffic, and so do OSC and the phone remote.

## Install on a Mac

Helon needs macOS 13 or later.

1. Go to the [latest release](https://github.com/iankinkade/helon/releases/latest) and download the .dmg for your Mac: **arm64** for Apple silicon (M1 or later), **x64** for Intel. **Apple menu → About This Mac** shows which chip you have.
2. Open the .dmg and drag **Helon** to **Applications**.
3. Open Helon. macOS blocks it the first time, because the app is not code-signed yet. Go to **System Settings → Privacy & Security**, scroll down, and choose **Open Anyway**.
4. When macOS asks whether Helon may find devices on your **local network**, allow it. Without it, no light gets data. To change it later, go to **System Settings → Privacy & Security → Local Network**.

macOS asks for other permissions only when you use what needs them: the microphone (beat detection and LTC timecode), screen recording (a live screen in a pixel map), and the Keychain (to store the phone remote's access code).

On both systems, Helon opens `.lshow` show files when you double-click them.

## Uninstall

- **Windows:** **Settings → Apps → Installed apps → Helon → Uninstall**. Your settings, fixture library, logs, and crash reports stay in `%APPDATA%\Helon` until you delete that folder.
- **Mac:** drag Helon from Applications to the Trash. The same files stay in `~/Library/Application Support/Helon`.

Your shows are separate files, so uninstalling never deletes them.

## Updates

Helon looks for a new version about 20 seconds after it starts, and then every 6 hours.

- **On Windows**, a new version **downloads in the background** and **installs when you quit Helon**. It never installs or restarts in the middle of a show.
- **Help → Check for Updates…** shows where things stand. When an update is ready, the menu item reads **Update to *version*…**. The dialog then has **Restart and update** to install at once. If the show has unsaved changes, Helon saves it first.
- **On a Mac**, Helon can't install updates by itself yet, because the app is not signed. When a new version is out, **Update to *version*…** shows in the status bar. Click it, open the download page, and drag the new Helon into Applications over the old one. Your shows and settings stay.
- **Edit → Settings → General → Updates** turns the automatic check off. Help → Check for Updates still works.
- The check needs an internet connection. Without one, nothing happens and the show runs as normal.

> **Coming from 1.1.0?** Version 1.1.0 could not update itself. Install the latest version once by hand, and it keeps itself up to date from then on.

## The welcome guide and the demo show

The first time Helon starts on a computer, a short welcome guide opens. It asks a few questions on one page:

- **Language**: English, French, German, or Spanish.
- **Type of show**: **Band or DJ**, **Church or venue**, **Theater** (this also turns on cue lists), or **Demo show** (this opens example lights and scenes).
- **When you start another scene**: **Stack looks** (the default: scenes add up, so red + flashing = red and flashing) or **One look at a time** (starting a scene stops the one playing).
- **Split scene tiles**: the left part of a tile plays the scene, and the right part only selects it.

You can change the last two later in **Edit → Settings → General → Scenes**. Press **Start** (or **Open demo show**) to begin, or **Skip** to close the guide.

### The getting-started checklist

After the welcome guide, a checklist under the top bar leads you to your first scene: **Add lights**, **Connect**, **Starter show** (optional: **Make starter show** or **Skip**), **Select lights**, **Pick a color**, **Save a scene**, and **Play it**.

![The checklist above the scene bank, with Simple controls](../docs/images/getting-started.png)

- Steps tick themselves as you do them. If your DMX box never answers (sACN boxes don't), press **Mark connected** on the **Connect** step when your lights react.
- Click any step, done or not, to go to its page. **Go back** and **Next** move one step, and **Locate** puts a ring around the control you need.
- You can minimize or close the list. **Help → Getting started** opens it again, and a new show (File → New) starts it over.

Once your lights are patched, Helon can also make a first show for you: press **Starter show** in **Setup → Patch** for washes, chases, moves, and a Touch page in one click. See [the starter show](02-first-show.md#shortcut-the-starter-show).

### The demo show

The demo show has four RGB pars, two moving-head spots, and two 8-pixel LED bars. Its scene bank holds washes, a step chase, color, chaser, and move effects, and two pixel mappings. The **Touch** workspace has a **Demo** page with a button for each scene, faders, a pan/tilt pad, and a color wheel. Click a scene tile to play it, and click it again to stop it.

- The demo opens as a new, unsaved show. Your own show is not changed: if it has unsaved changes, you are asked to save it first.
- Your output settings stay as they are. **If output is on, the demo lights your real rig.**
- **Help → Welcome guide…** opens the guide again. **Help → Open demo show** opens the demo at any time.

## Simple and Full controls

A new computer starts with **Simple** controls: the common controls are on screen, and the rest are in menus. **View → Full controls** shows them all, and **View → Simple controls** goes back. **Edit → Settings → General → Controls** has the same choice.

Simple controls only change what is on screen. Your shows, shortcuts, MIDI, and output stay the same. A control that is in use (for example Freeze on) always shows itself. In Simple controls you find:

- **+ New scene** beside the bank tabs: saves the look you set as a new scene. Its **▾** has every other kind of scene and effect. **Pause**, **Back**, **Go**, and **Auto** are beside it.
- **⋯** at the end of that row: Autopilot settings, side-by-side banks, tile size, and scenes in their own window. The filter box shows when a bank has 13 or more scenes.
- **Timing & playback ▾** on a selected scene: In, Out, Priority, Phase and Size, and the playback options.
- **Performance ▾** in the top bar: Freeze, FX speed and size, Beat GO, and Listen to music.
- **☰ → Controller mapping**: keyboard, MIDI, and the other mapping modes.
- **View ▾** beside the groups: Lasso, Pan, zoom, snap, the visualizer, and the timeline. **Arrange ▾** shows when two or more lights are selected.
- **Tools ▾** in the programmer: Highlight, Blind, and Fan. **More ▾** in the programmer's page list: pages the selected lights have no channels for.
- **View ▾** and **⋯** on Setup → Patch: channels, value display, Addresses, Identify, and the bulk clear commands.
- **…** in the status bar: the frame rate, universes, packets, and the DMX log.

This guide names the controls as they look in Full controls. If you can't find one, look in the menus above, or press **Ctrl+K** and search for it.

## A tour of the window

![The Control workspace](../docs/images/hero.png)

### The top bar

| Control | What it does |
|---|---|
| **☰** | The menu: File, Edit, View, Tools, Controller mapping, Help, and Quit. On a Mac, its items are also in the menu bar at the top of the screen. |
| **Setup / Control / Touch** | The three workspaces (see below). |
| Show name | The open show. A dot after it means unsaved changes. |
| **Getting started** | Shows the checklist again while it is minimized. |
| **BPM** | The show tempo. Type a value and press Enter, or nudge it with ↑ and ↓. |
| **TAP** | Tap tempo: tap on the beat (or press **T**). **Listen to music** beside it opens the audio settings, so the tempo follows the music. |
| **Beat GO** | Moves every playing scene whose drive is Beat GO to its next step. |
| **Freeze** | Holds every effect where it is until you press it again. |
| **FX** | Opens the effect masters. **FX speed** speeds every effect up or down: at 100% effects follow the BPM, lower slows them to a stop, and higher goes up to 4×. **Size** scales how far every effect swings. Double-click a fader for 100%. |
| **Grand Master** | Scales the intensity of every fixture. Double-click for 100%. |
| **Blackout** | Takes every light to zero. Tap it to switch it on or off, or hold it for a blackout only while you hold it. While it is on, the button is solid red. |
| **Panic** | Stops every scene and the crossfader. It also releases the programmer and raw channel edits, and turns off Highlight, test patterns, and Channel Check. **Edit → Restore programmer** brings the programmer's look back. |
| Map buttons | Map keys, MIDI, or Touch controls to scenes and buttons (see [Controllers and remotes](12-controllers-and-remotes.md)). |
| Touch window icon | Opens the current Touch page in its own window, for a touchscreen. |

In Simple controls, **Beat GO**, **Freeze**, **FX**, and **Listen to music** are in the **Performance ▾** menu, and the mapping modes are in **☰ → Controller mapping**. In a narrow window, the top bar uses a second row, so Blackout and Panic always stay on screen.

### The workspaces

- **Setup** is for building the rig. It has three pages: **Patch** (the universe grid and the fixture library), **Fixture profiles** (your profile library), and **Output** (network and USB DMX output).
- **Control** is for running the show. The **scene bank** is at the top. The **Programmer**, **FX**, and **Mixer** tabs are on the right. Drag the handle between the layout and the programmer to make the right side wider or narrower.
- **Touch** shows your Touch pages: big buttons and faders for a touchscreen. You can pop them out to their own window or open them on a phone (see [Controllers and remotes](12-controllers-and-remotes.md)).

The **dock** at the bottom left holds the **groups bar** and the **2D layout** of your rig. Setup and Control share it. In Control it can also show the **visualizer**, the **timeline**, or the **cue list editor**. Drag the line above the dock to resize it, and double-click the line for the default height.

### The status bar

The bar along the bottom shows:

- **Log**: the last message. Click it to see the full log.
- The **output state**. "No output" means nothing is being sent: no protocol is switched on, or there is no network for Art-Net and sACN.
- **Blackout on** or **Grand Master at 0%**, when every light is dark because of them. Click to undo it.
- The **frame rate**: the output loop's measured rate and its target, usually 40 Hz.
- **Art-Net** and **sACN** status, and how many Art-Net nodes answer.
- **Programmer: *N* fixtures** while the programmer holds lights. Click it to save them as a scene or release them.
- **Raw levels: *N* channels** while raw channel levels are on. Click it to see or release them.
- **DMX log**.
- **Update to *version*…** when a new version is out that this copy can't install by itself.

A red square with a warning sign appears at the bottom right if output fails during a show. See [Output and hardware](03-output-and-hardware.md#the-output-alert).

### Getting around with the keyboard

- Press **?** at any time to see every keyboard shortcut. That list also shows the keys you mapped in this show.
- **Ctrl+K** searches scenes, presets, groups, fixtures, menu commands, settings, and the controls on screen. Old names work too, for example BO, GM, or FRZ. Pick a control and press Enter: Helon opens its page and puts a ring around it.
- **Tab** and **Shift+Tab** move between controls. The control with focus has an outline.
- The first **Tab** shows skip links, such as **Skip to scenes**. **F6** moves to the next area of the window, and **Shift+F6** goes back.
- In a row of tabs, **←** and **→** open the next tab.
- **F2** renames what has the focus: a scene, bank, group, preset, Touch page, or the patched lights you selected.
- **Shift+F10** opens the right-click menu of a scene, preset, color, or fixture.
- In a menu, **↑ ↓** move, **→** opens a submenu, **←** closes it, **Enter** runs an item, and **Esc** closes the menu.
- While a dialog is open, Tab stays inside it. **Esc** closes it, and focus goes back to where it was.
- Buttons, faders, and fields have names that screen readers read out.

Next: [Your first show →](02-first-show.md)
