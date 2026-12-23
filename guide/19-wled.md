# 19. WLED LED strips

**WLED** is free firmware for small Wi-Fi boards (ESP8266 and ESP32) that drive addressable LED strips and matrices. WLED can take sACN (E1.31) or Art-Net from the network, so Helon can play it like any other pixel fixture. You don't need a plugin or a special driver.

## What you need

- An LED strip or matrix running **WLED**, already on your network. You should be able to open its web page in a browser.
- The **IP address** of the WLED board. WLED shows it in its own settings, and your router lists it too. Ask your router to always give the board the same address, so your show keeps working.
- The computer running Helon on the **same network** as the board.
- How many LEDs the strip has, and whether it is **RGB** (3 colors per LED, for example WS2812B) or **RGBW** (4, for example SK6812 RGBW).

## How many LEDs fit in a universe

One DMX universe has 512 channels:

| Strip | Channels per LED | LEDs per universe |
|---|---|---|
| RGB | 3 | 170 |
| RGBW | 4 | 128 |

A longer strip carries on into the next universe. For example, a 300-LED RGB strip uses two universes: LEDs 1–170 on the first, LEDs 171–300 on the second. WLED and Helon both start each new universe at channel 1, so they line up.

For a smooth picture over Wi-Fi, WLED suggests no more than about **3 universes** (510 RGB LEDs) per board.

## Set up WLED

Open the board's web page in a browser and go to **Config**, then **Sync Interfaces** (some WLED versions call this page **Sync settings**). Find the **Realtime** section.

1. Tick **Receive UDP realtime**.
2. Under **Network DMX input**, set **Type** to **E1.31 (sACN)** or **Art-Net**. Pick the one you will turn on in Helon.
3. **Multicast**: leave it off if Helon sends by unicast (best on Wi-Fi, see below). Tick it only if Helon's sACN sends **Multicast**.
4. **Start universe**: the universe of the strip's first LED. See [Universe numbers](#universe-numbers) below.
5. **Skip out-of-sequence packets**: tick it. Over Wi-Fi, packets sometimes arrive in the wrong order, and an old one can make the strip twitch.
6. **DMX start address**: leave it at **1** unless the strip shares a universe with other lights.
7. **DMX mode**: how WLED reads the channels.
   - **Multi RGB**: 3 channels per LED, each LED its own color. Use this to pixel-map the strip from Helon.
   - **Multi RGBW**: the same with 4 channels per LED, for RGBW strips.
   - **Single RGB**: 3 channels set the whole strip to one color. Use it when you only want the strip to act like one simple light.
   - **Single DRGB**: like Single RGB with a master dimmer first (dimmer, red, green, blue).
   - **Effect**: the channels pick one of WLED's own built-in effects, with its speed, palette, and colors. Helon doesn't draw the pixels in this mode.
   - Other modes (**Dimmer + Multi RGB**, **Preset**, and so on) are for special cases.
8. **Timeout**: how long WLED waits, after Helon stops sending, before it goes back to its own effect.
9. Press **Save**. If you changed **Type** or **Start universe**, restart the board.

Two more settings in the same section can help:

- **Force max brightness**: WLED's own brightness slider dims what Helon sends. Tick this if the strip looks dimmer than it should, and let Helon do the dimming.
- **Disable realtime gamma correction**: changes how WLED treats low levels. If fades look jumpy or too bright at the bottom, try switching it.

### Universe numbers

Helon counts universes from 1.

- **sACN**: Helon's universe 1 is sACN universe 1. Set WLED's **Start universe** to the same number as in Helon's patch.
- **Art-Net**: Art-Net counts from 0. By default Helon's universe 1 is Art-Net universe 0 (see **Universe 1 = port address** in [Art-Net 4](03-output-and-hardware.md#art-net-4)). So for a strip patched on Helon's universe 1, set WLED's **Start universe** to **0**.

If a board needs more than one universe, it uses the next ones in order. Leave a gap between boards: if one board's strip starts on universe 1 and uses two universes, start the next board on universe 3 or higher.

## Set up Helon

### Turn on output

**Setup → Output**. Use **sACN** or **Art-Net**, the same as WLED's **Type**. You don't need both.

**sACN**

1. Switch on **Send sACN**.
2. Open **Advanced**. Under **sACN (E1.31)**, set **Transmit mode** to **Unicast**.
3. In **Unicast targets**, type the WLED board's IP address. Add one line per board. Every universe is sent to each target.

sACN boxes don't answer, so WLED never shows up in **Look for my box** or in a node list. That's normal.

**Art-Net**

1. Switch on **Send Art-Net**.
2. Open **Advanced**. Under **Art-Net 4**, set **Transmit mode** to **Unicast**.
3. In **Unicast targets**, type the WLED board's IP address, one per line.

Under **Advanced**, also check that **Network interface** is the network card that reaches the WLED board, especially if the computer has both Wi-Fi and Ethernet. See [The Output page](03-output-and-hardware.md#the-output-page) for every setting.

### Patch the strip

**For pixel effects** (WLED in **Multi RGB** or **Multi RGBW**), build the strip as one pixel fixture:

1. **Setup → Patch → Matrix / strip…** opens **Build a matrix or strip**.
2. Pick **Strip**.
3. **Pixel type**: **RGB** for an RGB strip, **RGBW** for an RGBW strip.
4. **LEDs (pixels)**: the number of LEDs, the same as in WLED's LED settings.
5. **Universe** and **Address**: the same as WLED's **Start universe** (in Helon's numbering, see above) and **DMX start address**. Usually address **1**.
6. Pick the **wiring** that starts at the end where the data goes in.
7. Press **Build and patch**.

The line under the settings tells you the result, for example "300 pixels · 3 channels each · … · 2 universes". If the strip needs more than one universe, Helon carries it on into the next universes, with whole LEDs in each, just like WLED does. See [Matrices and strips](04-fixtures-and-patch.md#matrices-and-strips).

A matrix made in WLED (a 2D panel) works the same way: pick **Matrix**, set **Columns** and **Rows**, and pick the wiring that matches the panel.

**As one simple light** (WLED in **Single RGB**), patch the built-in **Generic RGB** profile (**3ch** mode) at WLED's start universe and address. For **Single DRGB**, use **Generic Dim + RGB** in **4ch** mode. The strip then acts like one RGB par.

### Check it

On **Setup → Patch**, run **Color test** on the strip. It should go red, green, blue, then white, along the whole length. If it doesn't, see [Troubleshooting](#troubleshooting) below.

## Pixel effects on the strip

Once the strip is patched as a pixel fixture, Helon's pixel mapping draws on it like on any LED bar:

1. Place the strip on a group's layout the way it hangs (see [Groups and layouts](05-groups-and-layouts.md)). Several strips side by side make one big picture.
2. Select the strip, then in the bank's **New scene** column press **Color pixel map** for a pixel effect in color, or **Pixel map** for an effect on brightness only.
3. Pick an effect: **Linear**, **Radial**, **Plasma**, **Text**, **Metaballs**, **Fire**, **Spectrum**, or **Video**.

See [Pixel mapping and video](09-pixel-mapping-and-video.md) for every setting. Color FX and chasers also run across the strip's pixels.

## Wi-Fi tips

Most WLED boards are on Wi-Fi, and Wi-Fi is the most common cause of trouble. To make it steady:

- **Use unicast**, not broadcast or multicast. Broadcast and multicast are slow and unreliable over Wi-Fi.
- **Use 2.4 GHz** with a good signal. Most WLED boards only have 2.4 GHz Wi-Fi. Keep the board close to the access point, and away from metal and the strip's power supply.
- **Turn off Wi-Fi sleep on the board**: in WLED, **Config → WiFi Setup → Disable WiFi sleep**. WLED says it can stop stutter and lag.
- **Send fewer universes per board**: about 3 at most.
- **Lower the frame rate** in **Setup → Output → Advanced** (for example from 40 Hz to 30 Hz). This changes output for the whole rig, so only do it if the strip stutters.
- **Use a wired board** for shows that matter. Some ESP32 WLED boards have an Ethernet port. A cable is always steadier than Wi-Fi.
- Keep the computer on a cable to the router if you can, even if the board is on Wi-Fi.

## Troubleshooting

### The strip keeps playing WLED's own effect

WLED isn't receiving data from Helon.

- In WLED, check that **Receive UDP realtime** is ticked, and that **Type** matches what Helon sends (sACN or Art-Net).
- Check that **DMX mode** is not **Disabled**.
- Check the **Start universe** (remember Art-Net counts from 0).
- In Helon, check that output is on and the WLED IP is in **Unicast targets**.
- Check that the computer and the board are on the same network, and that **Network interface** is the right card. Try opening the WLED web page from the Helon computer.
- Something must be patched on the universe, or Helon doesn't send it.

When Helon is closed or stops sending, WLED goes back to its own effect after its **Timeout**. That is normal.

### Only the first part of the strip works

- A strip longer than one universe (170 RGB or 128 RGBW LEDs) needs the next universes too. Check that the strip was built with the right number of LEDs in Helon.
- Check the LED count in WLED's LED settings.

### The strip flickers or stutters

- Follow the [Wi-Fi tips](#wi-fi-tips) above.
- Tick **Skip out-of-sequence packets** in WLED.
- Make sure only one program sends to the board. WLED doesn't merge two senders, so another lighting program, xLights, or a second Helon makes it jump between them.
- Check the strip's power. Long strips need power fed in at more than one point, and a weak supply causes flicker and wrong colors at the far end.

### The colors are wrong

- **Red and green swapped** (or similar): the strip's color order is different. In WLED, **Config → LED Preferences**, change **Color order** for the output (many strips are **GRB**). Then run **Color test** again.
- **Colors shift along the strip** (one LED right, the next one wrong): the pixel type doesn't match. An RGB strip needs **RGB** in Helon and **Multi RGB** in WLED. An RGBW strip needs **RGBW** and **Multi RGBW**.
- **Everything is off by a few LEDs**: check that Helon's address and WLED's **DMX start address** are the same.
- **Dimmer than expected**: tick **Force max brightness** in WLED, or turn up WLED's brightness.

For the rest of the rig, see [Troubleshooting and FAQ](18-troubleshooting.md).

[← Back to the contents](README.md)
