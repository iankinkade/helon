# 12. Controllers and remotes

Almost anything in Helon can be played from outside the mouse: keyboard keys, MIDI controllers, a touchscreen, a phone, OSC, a DMX desk, the music, or the clock.

## Mapping: the common pattern

The **Mappings** menu has six modes: **Map Keyboard** (Ctrl+Shift+K), **Map MIDI** (Ctrl+Shift+M), **Map Touch** (Ctrl+Shift+T), **Map DMX** (Ctrl+Shift+D), **Map Ports** (Ctrl+Shift+P), and **Map OSC** (Ctrl+Shift+O). They all work the same way:

1. Turn the mode on. A banner shows across the window.
2. **Click** what you want to control: a scene tile, a preset, a transport button, a mixer button or strip, BO, Panic, the Grand Master… Or use **Choose action…** for actions with no button, like **Next bank** or a cue list's GO.
3. **Press** the key, pad, or button, or move the fader.
4. Repeat for the next control. Press **Esc** to finish.

Mapped controls show a small tag. The mode's panel lists every mapping, where you can edit, test (**Run this action now**), or remove each one.

## Keyboard

**Mappings → Map Keyboard** (Ctrl+Shift+K), then click a scene or button and press a key. Keys can use Ctrl, Shift, and Alt.

Press **?** to see this show's keys listed under the built-in shortcuts. Key mappings are saved with the show.

## MIDI controllers

Plug in a MIDI controller. It appears by itself in **Edit → Settings → MIDI / Audio / BPM**.

- **Map MIDI** (Ctrl+Shift+M): click something, then press a pad or move a control. Notes, control changes, and program changes all work.
- **Button action…** and **Fader / knob…** set what a control does when you map it to something other than a scene.
- Faders and knobs can be **Absolute** (the control's position is the value) or **Relative** (endless encoders that step the value up and down).
- **Learn for any device**: when it's off, a mapping answers only the device it was learned from. When it's on, the same message from any device works.
- **Feedback**: pad lights, lit buttons, and motor faders follow the console. **Launchpads** light their pads in the color of what they control.
- **Templates** set up popular controllers in one step.
- A MIDI mapping made by clicking a control **on a Touch page** works only while that page is shown. The Map MIDI list sets each mapping's page.

### Scene banks on pads

- Map **Scene bank → a bank**, **Next bank**, or **Previous bank** to keys or pads.
- **Place in the bank shown** plays the scene in that place of whichever bank is up, so the pads follow the bank.
- On a Launchpad, **Pads follow the bank** (Settings → MIDI / Audio / BPM) maps all the pads at once, in order.

### MIDI clock and timecode

MIDI clock can set the show tempo, and MTC can drive a timeline. See [Tempo](07-scenes-and-playback.md#tempo) and [Timecode](10-timeline-and-timecode.md#timecode).

**Tools → MIDI/OSC Watcher** shows every incoming message and what it ran. Use it to check a controller.

## Touch pages

The **Touch** workspace holds pages of big buttons and faders for a touchscreen: scenes, presets, the mixer, the masters, cue list GO buttons, the A/B crossfader, and tempo and FX controls.

1. Go to **Touch** and press **Create a page**.
2. Add controls:
   - **Alt+click** a scene tile in Control to add it to the current page, or
   - **Mappings → Map Touch** (Ctrl+Shift+T), then click scene tiles, presets, transport and mixer buttons, BO, or Panic. Click a mixer strip to add its level fader, or
   - **Arrange** the page: click an empty cell to add a control, drag to move, and drag the corner to resize.
3. Add, rename, reorder, and delete pages from the page bar.

Touch pages are saved with the show.

### The Touch window

The **Touch window** button in the top bar opens the current Touch page **in its own window**, for a touchscreen. Right-click the button to move the window to another display or close it. **Settings → General → Open Touch mode in full screen** makes it fill the screen.

## The phone and tablet remote

Phones and tablets on the same network can open your Touch pages in their browser. No app is needed.

1. **Edit → Settings → General → Network → Phone and tablet remote**: turn it on.
2. Helon shows the **address** to open, and an **access code**, which is made for you when you turn it on. You can set your own of at least 6 characters.
3. Open the address on the phone and type the code.

- Remotes show the Touch pages and can play them, but can't edit the show.
- On a phone, the page reflows into a few wide columns of big buttons, upright or sideways, and scrolls when it runs long. Swipe anywhere to scroll, even over buttons: a tap plays a button when you lift your finger, and holding one presses it (for Flash). Faders, pads and wheels still take the touch, so start a scroll on a button or a gap. *(Coming in the next version.)*
- **New code** makes a new random code and disconnects every phone.
- Too many wrong codes make that phone wait.
- The remote uses plain HTTP, so **use a network only your crew joins**, not venue or guest Wi-Fi.
- **Remote instance name** tells consoles apart when there is more than one on the network.

## OSC

Helon understands OSC from TouchOSC, Bitfocus Companion (Stream Deck), Open Stage Control, QLab, and scripts.

1. **Edit → Settings → OSC**: turn on **OSC input**. Helon listens on UDP port **7000** by default.
2. Use the **built-in commands**, like `/lc/gm 0.5` or `/lc/scene/3`, with no mapping. They are all listed in the [OSC command reference](17-osc-reference.md).
3. Or use **Map OSC** (Ctrl+Shift+O): click a control, then send any address from your controller. You can also type the address.
4. **OSC output** with **Send OSC feedback** sends values back, so buttons light and faders move.

**Security:** OSC has no password. Fill in **Accept from** with your controllers' addresses or a range (`192.168.1.20, 10.0.0.0/24`), and set **Listen on** to the show network's card.

## DMX input

An old lighting desk, a fader wing, or another console can drive Helon over DMX.

- Turn on **DMX input** (Art-Net or sACN) in **Edit → Settings → Devices**, and pick the input universe. A USB interface with DMX in also works.
- **Map DMX** (Ctrl+Shift+D): click a control, then move a channel on the input desk. A channel must move by a clear amount to be learned.
- **Map Ports** (Ctrl+Shift+P) maps DMX input trigger ports.
- **Accept DMX input from** limits which senders are heard. A sender using a high sACN priority is flagged, so a stray console can't take a universe over.

## Audio levels

**Mappings → Audio Levels…** lets the music move a level. The **bass**, **mids**, or **highs** of the audio input can drive:

- a group's mixer level,
- the Grand Master,
- a scene's level,
- FX rate or size.

Each row has a **quiet** and a **loud** value, a **sensitivity** (higher: smaller changes in the music move the level further), and a **release** (how long the level takes to fall back after a hit). Turned off or removed, the level goes back to its loud value.

The audio input is set in **Settings → MIDI / Audio / BPM**.

## Clock triggers

**Mappings → Clock Triggers…** starts or stops scenes on a schedule, for installs that run by themselves:

- **at a time of day**, on chosen days of the week, or
- **at sunrise or sunset**, with an offset in minutes. Set the **location** (latitude and longitude) for the sun times. The dialog shows today's sunrise and sunset.

Times use this computer's clock. **Catch up on launch** replays the last trigger that should have run while the app was closed, so a restarted computer comes back to the right look. The top bar shows the **next trigger**, and **Clock off** stops them all.

Next: [The visualizer →](13-visualizer.md)
