# 9. Pixel mapping and video

A **pixel map** draws a moving picture over a group's 2D layout. Every pixel of every fixture in the map takes the color, or the brightness, of the picture at its place. It works on LED matrices and strips, but also on a wall of plain pars: each par is one pixel.

There are two kinds:

- **Color pixel map**: a pixel effect in color.
- **Pixel map**: a pixel effect on the dimmers only.

## Making a mapping

1. Patch your pixel fixtures. Use the [matrix and strip builder](04-fixtures-and-patch.md#matrices-and-strips) for LED panels and bars.
2. Arrange them on a group's layout the way they hang. The mapping uses the layout to place the pixels.
3. Select the fixtures, then in the bank's **New scene** column press **Color pixel map** or **Pixel map**. With Simple controls, use the **▾** beside **+ New scene** instead.
4. Give the scene a name and press **Create**. Its tile appears in the bank. Click it to start it.
5. To tune it, press **Edit…** in its settings bar under the bank. This opens the effect in the FX tab.

You can also add a pixel map to any scene's FX rack with **+ Add FX**.

The editor's **Layout** picks which layout places the pixels: a group's own arrangement, or **All fixtures**.

To map single cells of a multi-cell fixture, select the fixture in **Patch** and press **Select cells**. Then, in the mapping editor, press **Use selection**. **Add selection** adds the selected fixtures to the map, and **Select them** selects the fixtures it uses. The editor's preview shows the pixels it covers, for example "64 pixels on 2 fixtures".

## Pixel effects

Pick one in the editor's **Effect** list.

| Effect | What it draws | Its own settings |
|---|---|---|
| **Linear gradient** | A gradient that moves across | Colors, **Angle°** (0: left to right, 90: top to bottom), **Scale %** (how many times it repeats across) |
| **Radial gradient** | Rings from the middle out | Colors, Scale % |
| **Plasma** | Soft, flowing color | Colors, Scale % |
| **Text** | Scrolling text | The words (letters, digits, and punctuation), **Turn** (which way it reads), and **Height %** |
| **Metaballs** | Blobs that drift and merge | **Blobs** (how many), **Scale %** (blob size) |
| **Fire** | Flames rising up | **Scale %** (flame detail) |
| **Audio spectrum** | An audio spectrum analyzer | **Bars** across the map (the audio input is split into this many bands) |
| **Video** | A video file, or a live screen or window | See below |

Every pixel effect except Video also has **Beats** (for one pass, at FX speed 100%), **Phase°**, **Size %** (brightness, also scaled by the FX Size master), and **Direction** (forward, reverse, bounce).

A **Pixel map** (dimmers only) also has:

- **Low %** and **High %**: the dimmer where the effect is dark, and where it is bright.
- **Mode**: **Replace** sets each pixel's dimmer. **Scale the look** dims the scene's own level, pixel by pixel.

## Video in pixel mappings

A Pixel map or Color pixel map can show a video across a matrix or strip. It is off at first. Turn it on in **Edit → Settings → General → Features → Video in pixel mapping**. Then pick **Video** as the map's effect, and pick its **Source**: **Video file** or **Screen or window**.

### A video file

Supported formats include MP4, WebM, MOV, and MKV.

- **Choose video…** links the file. Like songs and models, it is **linked by path, not copied into the show**. Keep it next to the show file. **Relink…** finds a file that moved, and **Change…** picks another one.
- It loops on **its own clock, not the beat**. **Speed** goes from 0.25× to 4×.
- It starts from the top each time its scene starts.
- **Freeze** holds the picture.

### A screen or window

**Choose screen…** shows the screens and windows open now, with a small picture of each. The map shows the one you pick **live**. Use it for a media server, a visualizer, a browser, or a VJ program.

- It is found again **by name**, so a program opened again next time still works.
- If its window is closed, the map goes dark, and Helon looks for it again every few seconds.
- Keep part of the window in view. A browser stops drawing a window that is fully covered, and the map then holds the last picture.
- Only the screen or window you picked is captured, and never audio.
- **Shows from someone else** can't capture your screen by themselves. For a source you did not pick on this computer, Helon asks first, and remembers your answer on this computer only.
- **On a Mac**, Helon needs permission: **System Settings → Privacy & Security → Screen Recording**. The picker says so and opens that page. Quit Helon and open it again after you turn it on. A window set to stay on top of all others is not in the list: choose the whole screen instead.

### Fit

**Fit** sets how a picture of a different shape fills the map:

- **Fill (crop)**: fills the map and crops the rest. This is the default.
- **Fit (black bars)**: shows all of the picture, with black bars.
- **Stretch**: squeezes it to fit.

A **Color pixel map** takes the picture's colors, scaled by **Size %**. A **Pixel map** takes its brightness.

The editor's preview shows the video before the scene plays. **Video plays in the console window**, so keep that window open. It can be minimized.

Next: [Timeline and timecode →](10-timeline-and-timecode.md)
