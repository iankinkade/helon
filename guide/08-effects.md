# 8. Effects

Effects change values over time: a rainbow across the pars, a circle on the heads, a chase down a truss. They run **in time with the show tempo**, and they **spread across fixtures** using the order you picked them in or their places on the 2D layout.

![A circle Move effect in the FX tab](../docs/images/fx-editor.png)

## Three ways to run an effect

1. **As its own scene.** Select fixtures in the order the effect should travel, then press **Color FX**, **Chaser FX**, **Move FX**, **Value FX**, or **Curve FX** in the bank's **New scene** column. With Simple controls, use the **▾** beside **+ New scene** instead, under **An effect on the selected lights**. With nothing selected, the effect uses the group tab you clicked last. The scene starts at once, and you tune it in the settings bar under the bank.
2. **In an FX rack.** Every scene, and the programmer, has an **FX rack**: a list of effects that run on top of its look. Open the **FX** tab on the right. Pick the rack with **Scene: *name*** or **Programmer**, select fixtures, press **+ Add FX**, and pick a type. In EDIT, the rack is the edited scene's.
3. **From a channel strip.** In the programmer, press **▶** on a channel's strip. It adds an effect on that channel to the programmer's rack: a sine wave, a swing around the position for pan and tilt, or a step through the slots for a wheel. Press **▶** again to stop it, or right-click it to edit it in the **FX** tab.

Effects in a rack apply **top to bottom**. A later effect is applied on top of an earlier one. Use **▲** and **▼** to change the order.

## Effect types

| Type | What it does | Shapes |
|---|---|---|
| **Color FX** | Color that changes over time | **Rainbow**, **Palette fade**, or **Palette chase** across the fixtures |
| **Chaser FX** | An intensity chase across the fixtures | **Sine**, **Triangle**, **Saw up**, **Saw down**, **Square**, **Pulse**, **Step**, **Random** |
| **Move FX** | Pan and tilt shapes around each fixture's position | **Circle**, **Ellipse**, **Figure 8**, **Spiral**, **Pan sweep**, **Tilt sweep**, **Square**, **Triangle**, **Random**, **Drawn path**, and **Between points** |
| **Value FX** | One waveform on any channel: dimmer, zoom, a gobo or color wheel… | The same waves as Chaser, plus **Wheel slots**, which steps through a wheel's slots |
| **Curve FX** | Your own curve over one cycle, on any channel | Draw it |
| **Pixel map / Color pixel map** | Pixel effects drawn over a group's layout | See [Pixel mapping and video](09-pixel-mapping-and-video.md) |

## Settings every effect has

The editor shows a moving preview of one cycle, with a dot for each fixture.

- **Name**: empty uses its type and shape.
- **Beats**: beats per cycle, at FX speed 100%. 4 beats at 120 BPM is a two-second cycle.
- **Phase°**: where in the cycle the effect starts.
- **Size %**: how far the effect swings. It is also scaled by the scene's **Size** and the **FX Size** master.
- **Spread %**: **0** puts every fixture together. **100** spreads them evenly over one cycle, so a chase runs across the fixtures.
- **Order**: the order the effect travels across the fixtures: **Pick order**, **Left → right**, **Top → bottom**, or **From the center**.
- **Direction**: **Forward**, **Reverse**, **Bounce**, or **Center out**.
- **Mode**: how the effect combines with what is under it. Color FX always replaces, and Move FX has only the first two:
  - **Replace**: the effect sets the value.
  - **Around the look**: it swings around the scene's own value, like a circle around where the heads point.
  - **Scale the look**: it multiplies the value, like a chase that dims a look already up.
- **Fixtures**: **Use selection** replaces them with the selected fixtures, **Add selection** adds them to the end of the order, and **Select them** selects them on the layout.
- In the list: the **on / off** check box, **⧉** (Duplicate), and **✕** (Remove).

### Color FX

- **Colors** (Palette fade and Palette chase): the palette, in order. **+** adds a color, and **✕** removes one. Each color has a **length** (0.5× to 4×) that sets how long it lasts compared with the others.
- **Blend %**: **0** snaps from color to color, and **100** fades all the way from one to the next. In between, each color holds, then fades.

### Chaser FX and Value FX

- **Channel**: the channel a Value FX drives.
- **Low %** and **High %**: the values at the bottom and top of the wave.
- **Width %**: how much of each cycle is on (for Square, Pulse, and Step).
- **Chasers** (Chaser FX): how many chasers run around at once, evenly spaced.

### Move FX

- **Size %** sets how big the movement is.
- **Aspect** (Ellipse): width over height. 2 is twice as wide as it is tall.
- **Turns** (Spiral): turns per cycle, out from the center and back in.
- **Pan %** and **Tilt %** (Mode **Replace**): the center of the movement. With **Around the look**, it moves around where each head points.
- **Drawn path**: drag a shape in one stroke, and the beam follows it from the dot and loops back. Left and right are pan, and up and down are tilt. **Star** puts back the star shape, and **Mirror** flips the path left to right.

#### Moving between points

**Between points** moves the heads between positions you aim yourself:

1. Press **Aim point A**. The effect pauses, and a pan/tilt pad shows.
2. Drag the heads to the first position on the pad, then press **Save point A**.
3. Drag them to the next position, then press **Save point B**. Add more points the same way (up to 16).
4. Press **Done** to run the effect again.

Then set:

- **Travel**: how the heads get from one point to the next. **Straight**, **Circle** (two points are the ends of a circle), **Swing arc** (along that circle and back), **Figure 8** (two points are the ends of an 8), **Box** (two points are opposite corners), **Smooth curve**, or **Jump**. With three or more points, Circle makes one circle through them all, Swing arc and Box follow it, and Figure 8 makes an S between each pair.
- **Hold beats**: how long the heads wait at each point. The moves keep their speed, so the cycle gets longer.
- **Ease**: slow down into and out of each point.

To change a point, press **Go to** on it, drag the heads, and press **Save here**. **✕** removes a point. **Aim points** starts aiming again.

### Curve FX

Draw your own curve over one cycle. Click empty space to add a point and drag points to move them. Double-click or right-click a point to remove it. The arrow keys move the point that has the focus. Pick the **Channel** it drives, like Value FX.

## Effects and the masters

- **FX** in the top bar opens the effect masters:
  - **FX speed**: 100% follows the BPM. Left slows every effect to a stop, and right goes up to 4×. The **¼×** to **4×** buttons set it in one click. Double-click the slider for 100%.
  - **Size** (FX Size): scales how far every effect swings.
  - **Align FX to the beat** restarts every running effect together on the beat.
- **Freeze**: holds every effect where it is until pressed again.
- With Simple controls, these are in the **Performance ▾** menu: **Freeze effects**, **FX speed and size…**, and **Align FX to the beat**.
- A scene's **Speed**, **Phase**, and **Size** knobs scale all of its effects. **Phase** sets how far its effects spread, from 0° (all together) to 360° (one full cycle). Double-click it to go back to each effect's own spread (**FX**).

## FX racks as files

**Export** (with Simple controls, in the **⋯** menu of the FX tab) saves a rack's effects as an `.lfx` file, with the fixtures they ran on. **Import** adds the effects from an `.lfx` file to a rack. Use this to reuse a favorite set of effects in another show. A scene's right-click menu also has **Export FX racks** and **Import FX racks**.

Next: [Pixel mapping and video →](09-pixel-mapping-and-video.md)
