# 9. Pixel mapping and video

A **pixel mapping** draws a moving picture over a group's 2D layout. Every pixel of every fixture in the mapping takes the color, or the brightness, of the picture at its place. It works on LED matrices and strips, but also on a wall of plain pars: each par is one pixel.

## Making a mapping

1. Patch your pixel fixtures. Use the [matrix and strip builder](04-fixtures-and-patch.md#matrices-and-strips) for LED panels and bars.
2. Arrange them on a group's layout the way they hang. The mapping uses the layout to place the pixels.
3. Select the fixtures, then in the bank's **New scene** column press:
   - **Color Mappings** for a pixel effect in color, or
   - **Mappings** for a pixel effect on the dimmers only.
4. The scene starts. Tune it in the FX tab.

You can also add a mapping to any scene's FX rack with **+ Add FX**.

To map single cells of a multi-cell fixture, select the cells (right-click the fixture → **Select cells**) and press **Use selection**. The mapping editor's preview shows the pixels it covers, for example "64 pixels on 2 fixtures".

## Pixel effects

| Effect | What it draws | Its own settings |
|---|---|---|
| **Linear** | A gradient that moves across | Colors, **Angle°** (0: left to right, 90: top to bottom), **Scale %** (how many times it repeats across) |
| **Radial** | Rings from the middle out | Colors, Scale % |
| **Plasma** | Soft, flowing color | Colors, Scale % |
| **Text** | **Scrolling text** | The words (letters, digits, and punctuation), **Height %**, and which way it reads |
| **Metaballs** | Blobs that drift and merge | **How many blobs**, **Blob size** |
| **Fire** | Flames rising up | **Flame detail** |
| **Spectrum** | An audio spectrum analyzer | **Bars** across the mapping (the audio input is split into this many bands) |
| **Video** | A video file, or a live screen or window | See below |

Every pixel effect also has **Beats** (for one pass, at FX Rate 100%), **Phase°**, **Size %** (brightness, also scaled by the FX Size master), and **Direction** (forward, reverse, bounce).

A dimmer **Mapping** has **Low %** and **High %**: the dimmer where the effect is dark, and where it is bright.

## Video in pixel mappings

A Mapping or Color Mapping can show a video across a matrix or strip. It is off at first. Turn it on in **Edit → Settings → General → Features → Video in pixel mapping**. Then pick **Video** as the mapping's pixel effect, and pick its **Source**.

### A video file

Supported formats include MP4, WebM, MOV, and MKV.

- **Choose video…** links the file. Like songs and models, it is **linked by path, not copied into the show**. Keep it next to the show file. **Relink…** finds a file that moved.
- It loops on **its own clock, not the beat**. **Speed** goes from 0.25× to 4×.
- It starts from the top each time its scene starts.
- **Freeze** (FRZ) holds the picture.

### A screen or window

**Choose screen…** shows the screens and windows open now, with a small picture of each. The mapping shows the one you pick **live**. Use it for a media server, a visualizer, a browser, or a VJ program.

- It is found again **by name**, so a program opened again next time still works.
- If its window is closed, the mapping goes dark, and Helon looks for it again every few seconds.
- Only the screen or window you picked is captured, and never audio.

### Fit

**Video fit** sets how a picture of a different shape fills the mapping:

- **Fill (crop)**: fills the mapping and crops the rest. This is the default.
- **Fit (black bars)**: shows all of the picture, with black bars.
- **Stretch**: squeezes it to fit.

A **Color Mapping** takes the picture's colors, scaled by **Size %**. A dimmer **Mapping** takes its brightness.

The editor's preview shows the video before the scene plays. **Video plays in the console window**, so keep that window open. It can be minimized.

Next: [Timeline and timecode →](10-timeline-and-timecode.md)
