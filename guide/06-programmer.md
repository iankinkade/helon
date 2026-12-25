# 6. The programmer

The **programmer** is where you build a look: select fixtures, set their values, then record them into a scene or a preset. It sits on the right of the **Control** workspace, under the **Programmer** tab.

To make the side panel wider or narrower, drag the handle between the layout and the panel. The arrow keys nudge it, and a double-click resets it.

![The programmer with the Color page open](../docs/images/programmer-color.png)

## LIVE and EDIT

The two buttons at the top left of the panel set what the programmer works on:

- **LIVE**: the programmer plays **on top of everything**. Whatever you set wins over every scene, so you can grab a light during a show. **Save…** turns it into a new scene.
- **EDIT**: the programmer *is* the scene you are editing, and every change saves into that scene at once. Select a scene and press **Ctrl+E** (or right-click it → **Edit**) to start. The **Programmer** tab shows an **EDIT** tag, and an **Editing: *scene name*** line under the tabs shows the scene's full name.

**Ctrl+B** (or right-click → **Edit Blind**) edits a scene **blind**: you change it without changing the stage, so you can fix a look while another one is up. The tab shows a **BLIND** tag.

## Selecting fixtures

Select fixtures on the [2D layout](05-groups-and-layouts.md#selecting-on-the-layout) or on the patch grid. Double-click a group tab to select it in group order, or use **Select all** at the end of the groups bar. **The order you select in matters**: fans, Shape curves, and effects follow it.

## The toolbar

| Button | What it does |
|---|---|
| **Save…** | Saves the programmer as a **new scene**. It asks for a name (already filled in, so Enter saves). It never replaces a scene. |
| **Save… ▾** → **Update "*name*"** | Saves the programmer into the selected scene, replacing its current step. |
| **Save… ▾** → **Snapshot** | Records **everything on stage now**, from scenes and the programmer, as a new scene. |
| **Clear all** | Releases every programmer value. In EDIT, it empties the scene being edited (Undo brings it back). |
| **Clear all ▾** → **Clear selected** | Releases the selected fixtures' values **on the page you are on** (Dimmer, Color, Position…). On Fader and Shape, it clears every page. Effects stay. |
| **Clear all ▾** → **Reset all** / **Reset selected** | Puts the fixtures back to their default values, instead of letting go of them. |
| **Highlight** | Shows the selected fixtures in open white at full, so you can find them. |
| **Blind** | Edits without changing the stage. |

With Simple controls, **Highlight**, **Blind**, and **Fan** are in the **Tools ▾** menu.

**Saving empties the programmer**, effects too, so you can start the next scene. The lights then show what the scenes do. Press **Play it** on the message after a save to start the new scene. **Undo** takes the scene back and brings the look with it. Cue lists keep the look, because the next cue builds on it. In EDIT, Save is off: every change is already saved.

The **Programmer: N fixtures** button in the status bar shows how many lights the programmer holds. Click it to save them as a scene or release them. **Undo** (Ctrl+Z) also takes back programmer changes (the last 50).

### Fan

**Fan** spreads fader and position changes across the selection, in pick order:

- **Fan off**: every fixture gets the same value.
- **Linear**: from the first fixture to the last. Drag a fader up and the first fixture moves least, the last one most.
- **Mirror**: from the middle out, so both ends match.
- **Radial**: on the position pad, it puts the beams on a ring around the point you drag. On faders it spreads like Mirror.

## Attribute pages

The pages down the left are **Dimmer**, **Color**, **Position**, **Gobo**, **Beam**, **Focus**, **Other**, **Fader**, and **Shape**. A page is gray when no selected fixture has that kind of channel. With Simple controls, those pages move into **More ▾**. A dot on a page means it holds programmer values.

Each page shows a **strip** for each channel, in a column for each fixture type. When the panel is wide enough, the page's own tool (the dimmer buttons, the color picker, or the pan/tilt pad) sits beside the strips. Otherwise the strips wrap below it.

### Strips

- Drag a fader. Hold **Shift** for fine steps, or use the mouse wheel or a trackpad. The small knob under it moves in single steps.
- Click the number to type a value: a raw value (0–255, or 0–65535 for 16-bit channels) or a percentage like `50%`.
- **OFF** sets the channel to zero.
- **Double-click** the fader to release the value, so the channel goes back to what the scenes under it say.
- The dot at the top shows a **recorded** channel, one the programmer holds. Click it to release the channel, so it is left out of the scene you record. On an unrecorded channel, click the dot to take it at its current value.
- A channel with set values (gobos, shutter, prism, iris, a color wheel) has its **buttons** in its strip: the gobo picture or wheel color from the fixture profile, or an icon when the profile has none. Point at a button to see its name. The button the channel is on now is lit.
- **▶** at the bottom runs an effect on that channel: a sine wave, a swing around the position for pan and tilt, or a step through the slots for a wheel. Press it again to stop. Right-click it to edit the effect in the **FX** tab. See [Effects](08-effects.md).

### Dimmer

**Full**, **75%**, **50%**, **25%**, and **Zero** buttons, plus the Intensity strip. On fixtures with no dimmer channel, Intensity is a **virtual dimmer** that scales their colors.

On a light with a dimmer channel, the first color you give it also raises the dimmer to full, if nothing else has set it. **Settings → Project → Color turns the light on** switches this off.

### Color

- The **color picker** is a square: hue goes across and saturation goes up. Drag in it, or use the **Saturation** slider on its left and the **Hue** slider under it.
- **Swatches**: white, warm white, red, orange, amber, yellow, lime, green, cyan, light blue, blue, lavender, magenta, and pink.
- **White**: a color temperature slider. Warm and cool white fixtures crossfade their whites. Other fixtures take the color of white light at that temperature.
- **Auto white** (on fixtures with a white channel): derives the white channel from the color (the part red, green, and blue have in common).
- **Gels**: press it, then type a number or a name, like `201` or `steel blue`, to pick a color from a gel range. Screen colors are approximate.
- **Favorites**: **+** adds the current color. They are saved with the show. Right-click a favorite to remove it.

Helon mixes one target color into each fixture's own color system: RGB, RGBW, RGBA(W), CMY, cool/warm white, or a **color wheel** (the closest slot). With Fan on, the hue spreads across the selection.

### Position

- The **pan/tilt pad**: drag to move pan and tilt, or use the arrow keys. Hold **Shift** for fine moves.
- The **Pan** slider under the pad and the **Tilt** slider on its left move one axis at a time. Double-click one to center it.
- **Center** puts the heads in the middle.
- **Flip pan** and **Flip tilt** mirror each head's value (it becomes 100% minus the value).
- Fan **Radial** spreads the beams in a ring around where you drag.

### Gobo, Beam, Focus, Other

Gobo holds the gobo wheels, their rotation, and gobo shake. Beam covers shutter, strobe, iris, zoom, prism, and frost. Focus covers focus. Other holds everything else.

Control, reset, and lamp channels are **safety channels**: they have no fader, only their buttons with labels, so you can't send a reset or lamp-off by dragging.

### Fader

Every channel of the selection as a plain fader, numbered by channel, for fixtures whose channels don't fit a page.

### Shape

The **Shape** page spreads a look across the selection, from the first fixture to the last (or in layout order).

![The Shape page](../docs/images/programmer-shape.png)

- **Channel**: pick a channel and drag a curve. Each dot is a fixture. Click empty space to add a point, and right-click a point to remove it. From the keyboard, Tab to a point: the arrow keys move it, Enter adds one after it, and Delete removes it. Presets: **Ramp up**, **Ramp down**, **V shape**, **Arch**, **Wave**, **Every other**, **Random**, and **Flat**. **Low %** and **High %** set the range. **Clear points** starts again from a ramp.
- **Color**: a gradient of two or more colors across the fixtures.
- **Pan + tilt**: drag a line's two ends and its middle on the pad. The heads spread along it, and pulling the middle off the line makes an arc.
- **Order** (pick order or a layout order) and **Direction** (**Forward**, **Reverse**, or **Center out**) set which fixture is first.
- **Apply** writes the shape again, for example after you change the selection.

Each edit goes straight to the programmer, so saving records it into a scene.

## Presets

A **preset** stores the values of one kind (color, position, beam…) for the selected fixtures, so you can apply it again in one click. The preset bar sits at the top of each page.

- **+ Preset** records one from the selected fixtures' programmer values.
- **Click** a preset to apply it to the selection.
- **Right-click** for **Apply to selection**, **Add to Touch view**, **Update from programmer** (replace), **Merge from programmer** (add fixtures), **Rename…** (F2), and **Delete…**.

Scenes that use a preset follow it. When you update a preset, every scene using it changes too. Deleting a preset leaves its scenes with its current values.

## Effects in the programmer

You can run an effect straight from the programmer, for example a circle on the selected heads, without making a scene first. Press **▶** on a strip, or use the **FX** tab with **Programmer** picked. Saving a scene records the programmer's effects too. See [Effects](08-effects.md).

Next: [Scenes and playback →](07-scenes-and-playback.md)
