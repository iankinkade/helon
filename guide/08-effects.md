# 8. Effects

Effects change values over time: a rainbow across the pars, a circle on the heads, a chase down a truss. They run **in time with the show tempo**, and they **spread across fixtures** using the order you picked them in or their places on the 2D layout.

![A circle Move effect in the FX tab](../docs/images/fx-editor.png)

## Two ways to run an effect

1. **As its own scene.** Select fixtures in the order the effect should travel, then press **Color FX**, **Chaser FX**, **Move FX**, **Value FX**, or **Curve FX** in the bank's **New scene** column. The scene starts at once, and you tune it in the settings bar under the bank.
2. **In an FX rack.** Every scene, and the programmer, has an **FX rack**: a list of effects that run on top of its look. Open the **FX** tab on the right. Pick the rack with **Scene: *name*** or **Programmer**, select fixtures, and press **+ Add FX**.

Effects in a rack apply **top to bottom**. A later effect is applied on top of an earlier one.

## Effect types

| Type | What it does | Shapes |
|---|---|---|
| **Color FX** | Color that changes over time | **Rainbow**, **Fade** through a palette, or a color **Chase** across the fixtures |
| **Chaser FX** | An intensity chase across the fixtures | Sine, triangle, saw up, saw down, square, pulse, step, random |
| **Move FX** | Pan and tilt shapes around each fixture's position | Circle, ellipse, figure 8, spiral, pan sine, tilt sine, square, triangle, random, a **drawn path**, and **between points** |
| **Value FX** | One waveform on any channel: dimmer, zoom, a gobo or color wheel… | The same waves as Chaser, plus **slots**, which steps through a wheel's slots |
| **Curve FX** | Your own curve over one cycle, on any channel | Draw it |
| **Mapping / Color Mapping** | Pixel effects drawn over a group's layout | See [Pixel mapping and video](09-pixel-mapping-and-video.md) |

## Settings every effect has

- **Name**: empty uses its type and shape.
- **Beats**: beats per cycle, at FX Rate 100%. 4 beats at 120 BPM is a two-second cycle.
- **Phase°**: where in the cycle the effect starts.
- **Size %**: how far the effect swings. It is also scaled by the scene's **Size** and the **FX Size** master.
- **Spread %**: **0** puts every fixture together. **100** spreads them evenly over one cycle, so a chase runs across the fixtures.
- **Order**: the order the effect travels across the fixtures: **pick order**, **left to right**, **top to bottom**, or **radial** (from the middle of the layout out).
- **Direction**: **Forward**, **Reverse**, **Bounce**, or **Center out**.
- **Mode**: how the effect combines with what is under it:
  - **Replace**: the effect sets the value.
  - **Around the look**: it swings around the scene's own value, like a circle around where the heads point.
  - **Scale the look**: it multiplies the value, like a chase that dims a look already up.
- **Fixtures**: **Use selection** replaces them with the selected fixtures, **Add selection** adds them to the end of the order, and **Select them** selects them on the layout.
- **On / off** switch, **Duplicate**, and **Remove**.

### Color FX

- **Colors**: the palette, in order. **Add a color** adds one, and each color has a **length** that sets how long it lasts compared with the others.
- **Blend %**: **0** snaps from color to color, and **100** fades all the way from one to the next. In between, each color holds, then fades.
- **Chasers** (Chase shape): how many chasers run around at once, evenly spaced.

### Chaser FX and Value FX

- **Channel**: the channel a Value FX drives.
- **Low %** and **High %**: the values at the bottom and top of the wave.
- **Width %**: how much of each cycle is on (for square and pulse).

### Move FX

- **Width %**, **Tilt %**, and **Aspect**: the size and shape of the movement. An aspect of 2 is twice as wide as it is tall.
- **Center**: the middle of the movement.
- **Mirror**: mirrors the path left to right.
- **Spiral**: turns per cycle, out from the center and back in.
- **Drawn path**: drag a shape in one stroke, and the beam follows it from the dot and loops back. Left and right are pan, and up and down are tilt.

#### Moving between points

**Between points** moves the heads between positions you aim yourself:

1. Press **Aim point A**. The effect pauses.
2. Drag the heads to the first position on the position pad, then **Save point A**.
3. Drag them to the next position, then **Save point B**. Add more points the same way.
4. Press **Stop aiming** to run the effect again.

Then set:

- **Travel**: how the heads get from one point to the next. **Straight**, **Circle** (two points are the ends of a circle), **Swing arc**, **Box** (two points are opposite corners), **Smooth curve**, or **Jump**.
- **Hold beats**: how long the heads wait at each point. The moves keep their speed, so the cycle gets longer.
- **Ease**: slow down into and out of each point.

Go to a point and **Save here** to aim it again.

### Curve FX

Draw your own curve over one cycle. Click to add points and drag them. It drives any channel, like Value FX.

## Effects and the masters

- **FX** (FX Rate) in the top bar: 100% follows the BPM. Left slows every effect to a stop, and right goes up to 4×.
- **FRZ** (FX Freeze): holds every effect where it is until pressed again.
- A scene's **Speed**, **Phase**, and **Size** knobs scale all of its effects.

## FX racks as files

**Export** saves a rack's effects as an `.lfx` file, with the fixtures they ran on. **Import** adds the effects from an `.lfx` file to a rack. Use this to reuse a favorite set of effects in another show. Right-click in the bank for **Export FX racks** and **Import FX racks** across many scenes.

Next: [Pixel mapping and video →](09-pixel-mapping-and-video.md)
