# 12. Controllers and remotes

Almost anything in Helon can be played from outside the mouse: keyboard keys, MIDI controllers, a touchscreen, a phone, OSC, a DMX desk, the music, or the clock.

## Mapping: the common pattern

The **Controller mapping** menu (in the **☰** menu at the top left) has six modes: **Map Keyboard** (Ctrl+Shift+K), **Map MIDI** (Ctrl+Shift+M), **Map Touch** (Ctrl+Shift+T), **Map DMX** (Ctrl+Shift+D), **Map Ports** (Ctrl+Shift+P), and **Map OSC** (Ctrl+Shift+O). With Full controls, the top bar also has buttons for Map Keyboard, Map MIDI, and Map Touch. They all work the same way:

1. Turn the mode on. A banner shows across the window.
2. **Click** what you want to control: a scene tile, a preset, a transport button, a mixer button or strip, Blackout, Panic, the Grand Master… Or use **Choose action…** for actions with no button, like **Next bank** or a cue list's GO.
3. **Press** the key, pad, or button, or move the fader.
4. Repeat for the next control. Press **Esc** to finish.

Mapped controls show a small tag. The mode's banner lists every mapping, where you can change or remove each one, or **Clear all**.

## Keyboard

**Controller mapping → Map Keyboard** (Ctrl+Shift+K), then click a scene or button and press a key. Keys can use Ctrl, Shift, and Alt.

Press **?** to see this show's keys listed under the built-in shortcuts. Key mappings are saved with the show.

## MIDI controllers

Plug in a MIDI controller. It appears by itself in **Edit → Settings → MIDI / Audio / BPM**.

- **Map MIDI** (Ctrl+Shift+M): click something, then press a pad or move a control. Notes, control changes, and program changes all work.
- **Button action…** and **Fader / knob…** set what a control does when you map it to something other than a scene.
- Faders and knobs can be **Absolute** (the control's position is the value), **Pickup** (takes over once it reaches the current value), or **Relative** (endless encoders that step the value up and down).
- **Learn for any device**: when it's off, a mapping answers only the device it was learned from. When it's on, the same message from any device works.
- **Feedback**: pad lights, lit buttons, and motor faders follow the console. **Launchpads** light their pads in the color of what they control.
- Each device's **Template** (in Settings → MIDI / Audio / BPM) sets up popular controllers in one step.
- A MIDI mapping made by clicking a control **on a Touch page** works only while that page is shown. The Map MIDI list sets each mapping's page.

### Scene banks on pads

- Map **Scene bank → a bank**, **Next bank**, or **Previous bank** to keys or pads.
- **Place in the bank shown** plays the scene in that place of whichever bank is up, so the pads follow the bank.
- On a Launchpad, **Pads follow the bank** (Settings → MIDI / Audio / BPM) maps all the pads at once, in order.

### MIDI clock and timecode

MIDI clock can set the show tempo, and MTC can drive a timeline. See [Tempo](07-scenes-and-playback.md#tempo) and [Timecode](10-timeline-and-timecode.md#timecode).

**Tools → MIDI/OSC Watcher** shows every incoming message and what it ran. Use it to check a controller.

## Touch pages

The **Touch** workspace holds pages of big buttons and faders for a touchscreen: scenes, presets, the mixer, the masters, cue list GO buttons, the A/B crossfader, tempo and FX controls, an **XY pad** for pan and tilt, and a **Color wheel**.

![The demo show's Touch page](../docs/images/touch.png)

1. Go to **Touch** and press **Create a page**.
2. Add controls:
   - **Alt+click** a scene tile in Control to add it to the current page, or
   - **Controller mapping → Map Touch** (Ctrl+Shift+T), then click scene tiles, presets, transport and mixer buttons, Blackout, or Panic. Click a mixer strip to add its level fader, or
   - press **Edit** above the page to arrange it: click an empty cell to add a control, drag to move, and drag the corner to resize. Press **Done** when you finish.
3. Add, rename, reorder, and delete pages from the page bar.

Touch pages also work from the keyboard: Tab to a control, and use Enter, Space, or the arrow keys. **Flash** lasts as long as you hold the key. While you edit, Enter opens a control's settings, the arrow keys move it, Shift+arrow resizes it, and Delete removes it.

Touch pages are saved with the show. **Edit → Settings → General → Lock Edit Mode** stops the pages from being changed. **Open Touch mode in full screen**, in the same place, goes full screen while the Touch workspace is shown.

### The Touch window

The **Touch window** button in the top bar opens the current Touch page **in its own window**, for a touchscreen. Click the button again to bring the window to the front. Right-click it to move the window to another display or close it.

## Operator view

Operator view is for a volunteer, bar staff, or anyone who should only press the show's buttons. It shows your Touch pages full screen, with big buttons and faders, and nothing else: no menus, no Setup, no settings, no editing.

![Operator view with the demo show's Touch page](../docs/images/operator-view.png)

1. Make at least one Touch page first.
2. Open **☰ → View → Operator view…**, or press **Operator view** at the top of the Touch page.
3. If the show has more than one Touch page, tick the **Pages to show**. Several pages show as big tabs at the top.
4. Tick **Start in operator view when Helon opens on this computer** if Helon should open straight into it next time. This is for this computer only, and it remembers the pages you picked.
5. Press **Start operator view**.

While it is on:

- The console is locked (like **Edit → Lock**). Scenes, faders, mapped keys, and controllers still play, but nothing can be edited, and editing shortcuts such as Ctrl+Z and Ctrl+S do nothing.
- **Blackout** is always at the top right, even if the page has no Blackout button. Press it again to bring the lights back.

To leave:

- Press and hold **Hold to exit** (top right) for 2 seconds, or hold **Esc** for 2 seconds. A short tap does nothing, so a stray touch can't close it.
- Or press **Ctrl+L** and confirm with **Leave**.

If the console was unlocked before, leaving unlocks it again.

Operator view prevents accidents. It is **not a security lock**: there is no PIN, and anyone who knows how can leave it.

## The phone and tablet remote

Phones and tablets on the same network can open your Touch pages in their browser. No app is needed.

1. **Edit → Settings → General → Network → Phone and tablet remote**: turn it on. **Use a phone or tablet** at the top of the Touch page opens these settings too.
2. Helon shows the **address** to open, and an **access code** of 5 digits, which is made for you when you turn it on. You can type your own, from 5 to 32 characters. A longer one is safer.
3. Open the address on the phone and type the code.

- Remotes show the Touch pages and can play them, but can't edit the show.
- On a phone, upright or sideways, the page reflows into rows of big buttons and scrolls when it runs long. Swipe anywhere to scroll, even over buttons: a tap plays a button when you lift your finger, and holding one presses it (for Flash). Faders, pads, and wheels still take the touch, so start a scroll on a button or a gap.
- **New code** makes a new random code and disconnects every phone. A code from an older version stays until you press it.
- Too many wrong codes make that phone wait.
- The remote uses plain HTTP, so **use a network only your crew joins**, not venue or guest Wi-Fi.
- **Remote instance name** tells consoles apart when there is more than one on the network.

## OSC

Helon understands OSC from TouchOSC, Bitfocus Companion (Stream Deck), Open Stage Control, QLab, and scripts.

1. **Edit → Settings → OSC**: turn on **OSC input**. Helon listens on UDP port **7000** by default.
2. Use the **built-in commands**, like `/lc/gm 0.5` or `/lc/scene/3`, with no mapping. They are all listed in the [OSC command reference](17-osc-reference.md).
3. Or use **Map OSC** (Ctrl+Shift+O): click a control, then send any address from your controller. You can also press **Type address…** and type it.
4. **OSC output** with **Send OSC feedback** sends values back, so buttons light and faders move.

**Security:** OSC has no password. Fill in **Accept from** with your controllers' addresses or a range (`192.168.1.20, 10.0.0.0/24`), and set **Listen on** to the show network's card. A flood of messages, or a message far bigger than any real one, is dropped.

## DMX input

An old lighting desk, a fader wing, or another console can drive Helon over DMX.

- In **Edit → Settings → Devices**, under **DMX input**, turn on **Art-Net input** or **sACN input**, and pick the input universe.
- **Map DMX** (Ctrl+Shift+D): click a control, then move a channel on the input desk. A channel must move by a clear amount to be learned.
- A USB interface with a DMX input also works. Turn on its **DMX input (trigger ports for Map Ports)** in **Edit → Settings → Devices**, then use **Map Ports** (Ctrl+Shift+P) the same way.
- **Accept DMX input from** limits which senders are heard. A sender using a high sACN priority is flagged, so a stray console can't take a universe over.

## Audio levels

**Controller mapping → Audio Levels…** lets the music move a level. The **bass**, **mids**, or **highs** of the audio input can drive:

- a group's mixer level,
- the Grand Master,
- a scene's level,
- the A/B crossfader,
- FX speed or FX Size.

Each row has a **Quiet** and a **Loud** value, a **Sensitivity** (higher: smaller changes in the music move the level further), and a **Release** (how long the level takes to fall back after a hit). Turned off or removed, the level goes back to its loud value.

The audio input is set in **Settings → MIDI / Audio / BPM**.

## Clock triggers

**Controller mapping → Clock Triggers…** runs actions on a schedule, for installs that run by themselves. A trigger can start, stop, or Go a scene, stop all scenes, turn Blackout on or off, or set the Grand Master. It runs:

- **at a time of day**, on chosen days of the week, or
- **at sunrise or sunset**, with an offset in minutes. Set the **Location** for the sun times: pick a city, or pick **Coordinates…** and type the latitude and longitude. The dialog shows today's sunrise and sunset.

Times use this computer's clock. **Run now** runs a trigger's action at once, to test it. **Catch up on launch** replays the last week's triggers (except Go) when the app starts or the show opens, so a restarted computer comes back to the right look. The top bar shows the **next trigger**, and **Clock off** stops them all.

Next: [The visualizer →](13-visualizer.md)
