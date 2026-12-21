# 6. The programmer

The **programmer** is where you build a look: select fixtures, set their values, then record them into a scene or a preset. It sits on the right of the **Control** workspace, under the **Programmer** tab.

![The programmer with the Color page open](../docs/images/programmer-color.png)

## LIVE and EDIT

The two buttons at the top left of the panel set what the programmer works on:

- **LIVE**: the programmer plays **on top of everything**. Whatever you set wins over every scene, so you can grab a light during a show. Record turns it into a new scene.
- **EDIT**: the programmer *is* the scene you are editing, and every change saves into that scene at once. Select a scene and press **Ctrl+E** (or right-click it → **Edit**) to start. **EDIT *scene name*** shows which scene it is.

**Ctrl+B** (or right-click → **Edit Blind**) edits a scene **blind**: you change it without changing the stage, so you can fix a look while another one is up.

## Selecting fixtures

Select fixtures on the [2D layout](05-groups-and-layouts.md#selecting-on-the-layout) or on the patch grid. Double-click a group tab to select it in group order. **The order you select in matters**: fans, Shape curves, and effects follow it.

## The toolbar

| Button | What it does |
|---|---|
| **Clear all** | Releases every programmer value. In EDIT, it empties the scene being edited (Undo brings it back). |
| **Clear sel.** | Releases the selected fixtures' values. |
| **Reset all** | Puts every fixture in the programmer back to its default values. |
| **Reset sel.** | Puts the selected fixtures back to their defaults. |
| **Save into scene** | Saves the programmer into the selected scene, replacing its current step. |
| **Snapshot** | Records **everything on stage now**, from scenes and the programmer, as a new scene. |
| **Highlight** | Shows the selected fixtures in open white at full, so you can find them. |
| **Blind** | Edits without changing the stage. |

### Fan

**Fan** spreads fader and position changes across the selection, in pick order:

- **Fan off**: every fixture gets the same value.
- **Linear**: from the first fixture to the last. Drag a fader up and the first fixture moves least, the last one most.
- **Mirror**: from the middle out, so both ends match.
- **Radial**: on the position pad, it puts the beams on a ring around the point you drag. On faders it spreads like Mirror.

## Attribute pages

The pages down the left are **Dimmer**, **Color**, **Position**, **Gobo**, **Beam**, **Focus**, **Other**, **Fader**, and **Shape**. A page is gray when no selected fixture has that kind of channel.

### Faders

- Drag a fader. Hold **Shift** for fine steps, or use the mouse wheel.
- Click the number to type a value: a raw value (0–255, or 0–65535 for 16-bit channels) or a percentage like `50%`.
- **Double-click** releases the value, so the channel goes back to what the scenes under it say.
- A channel the programmer holds is **recorded**. Click its marker to release it, so it is left out of the scene you record. An unrecorded channel shows the current value, and you can click it to take it at that value.

### Dimmer

Intensity, plus **OFF** to set it to zero. On fixtures with no dimmer channel, Intensity is a **virtual dimmer** that scales their colors.

### Color

- The **color wheel**, plus **hue**, **saturation**, and **white**.
- **Swatches**: white, warm white, red, orange, amber, yellow, green, cyan, light blue, blue, lavender, magenta, and more.
- **Favorites**: **+** adds the current color. They are saved with the show. Right-click a favorite to remove it.
- **Gels**: type a number or a name, like `201` or `steel blue`, to pick a color from a gel range. Screen colors are approximate.
- **Color temperature**: warm and cool white fixtures crossfade their whites. Other fixtures take the color of white light at that temperature.
- **Auto white**: derives the white channel from the color (the part red, green and blue have in common).

Helon mixes one target color into each fixture's own color system: RGB, RGBW, RGBA(W), CMY, cool/warm white, or a **color wheel** (the closest slot).

### Position

- The **position pad**: drag to move pan and tilt, or use the arrow keys. Hold **Shift** for fine moves.
- **Center** puts the heads in the middle. **Flip pan** and **Flip tilt** reach the same point from the other side.
- Fan **Radial** spreads the beams in a ring around where you drag.

### Gobo, Beam, Focus, Other

Wheels show their slots with colors and gobo pictures. Click a slot to set it. Beam covers shutter, strobe, iris, zoom, prism, and frost. Focus covers focus. Other holds everything else, including control channels. **Show control / reset / lamp channels** reveals the risky ones, and those ask before they send.

### Fader

Every channel of the selection as a plain fader, for fixtures whose channels don't fit a page.

### Shape

The **Shape** page spreads a look across the selection, from the first fixture to the last (or in layout order).

![The Shape page](../docs/images/programmer-shape.png)

- **Channel**: pick a channel and drag a curve. Each dot is a fixture. Presets: **Ramp up**, **Ramp down**, **V shape**, **Arch**, **Wave**, **Every other**, **Random**, and **Flat**. **Low** and **High** set the range.
- **Color**: a gradient of two or more colors across the fixtures.
- **Pan + tilt**: drag a line's two ends and its middle on the pad. The heads spread along it, and pulling the middle off the line makes an arc.
- **Order** (pick order or layout order) and **Direction** set which fixture is first.

Each edit goes straight to the programmer, so recording saves it into a scene.

## Presets

A **preset** stores the values of one kind (color, position, beam…) for the selected fixtures, so you can apply it again in one click. The preset bar sits at the top of each page.

- **+ Preset** records one from the selected fixtures' programmer values.
- **Click** a preset to apply it to the selection.
- **Right-click** to update it from the programmer, rename it, or delete it.

Scenes that use a preset follow it. When you update a preset, every scene using it changes too. Deleting a preset leaves its scenes with its current values.

## Effects in the programmer

You can run an effect straight from the programmer, for example a circle on the selected heads, without making a scene first. Use the **FX** tab with **Programmer** picked. See [Effects](08-effects.md).

Next: [Scenes and playback →](07-scenes-and-playback.md)
