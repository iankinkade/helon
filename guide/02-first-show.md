# 2. Your first show

This walk-through takes about 15 minutes. You patch four RGB pars, send them DMX, make two looks and an effect, and save the show. If you have no lights connected, you can still follow along: the 2D layout and the [visualizer](13-visualizer.md) show what the lights would do.

The getting-started checklist under the top bar follows the same steps. **Show me** on it points at the control for each one.

## 1. Start a new show

**••• → File → New** (Ctrl+N). If the current show has unsaved changes, Helon asks whether to save them first.

## 2. Patch your fixtures

Go to **Setup → Patch**.

![The patch page](../docs/images/setup-patch.png)

1. In the **Library** on the left, type in the search box, for example `rgb` or `LED par`. A channel count works too, for example `7ch`. Pick a profile. If your fixture isn't there, tick **Search online fixtures too**, or see [Fixtures and the patch](04-fixtures-and-patch.md) to import or download it.
2. Under the library, set:
   - **Mode**: the DMX mode the fixture is set to (check the fixture's own menu).
   - **DMX universe**: `1`.
   - **Number of fixtures**: `4`.
   - **Starting address**: the address of the first fixture. Leave it on *auto* to use the first free address, or press **Next free**.
3. Press **Patch 4**. The fixtures appear on the universe grid with consecutive addresses, and as tiles in the 2D layout.

> **Tip:** you can also drag a profile from the library straight onto a channel on the grid. Drag a patched fixture to change its address.

Set the matching start address and mode on each real fixture. With 3-channel RGB pars from address 1, that is 1, 4, 7 and 10. The first time you patch on a computer, a note lists the address and mode for each light. **Addresses…** above the grid shows the list again at any time. If the colors come out wrong, press **Color test** in that note: cheap lights often use a different channel order, so pick another profile or mode.

### Shortcut: the starter show

Once your lights are patched, Helon can make a first show for them in one click. Press **Starter show** in the toolbar above the patch grid. You can also use **••• → Tools → Make starter show**, or **Make starter show** in the empty scene bank of a show with no scenes yet.

Helon then opens **Control** on a new **Starter** bank, with:

- **Washes**: Warm white, Full white, Red, Blue, Amber, Magenta, two two-color looks (every other light), and Low warm. A rig with no color lights gets Full, Half, and Low instead (and Warm white and Cool white for white lights that can change their color temperature).
- **Chases** that follow the tempo: Color fade, Rainbow, Color chase, Dimmer chase, and Breathe (a slow pulse).
- **Moves**, if you have moving heads: Circle, Figure 8, and Sweep. A move plays together with a look: the look gives the color, and the move gives the position.
- **Groups** for each kind of light (Color lights, White lights, Dimmers, Moving heads), when you have more than one kind. A group you already have with the same lights is used instead.
- A **Starter** Touch page with a button for each scene, the Grand Master, Blackout, Stop all, a color wheel, a pan/tilt pad for moving heads, and group faders.

Looks and chases replace each other when you start them, and so do moves. The starter show only sets dimmers, colors, open shutters, and pan/tilt. It never sets strobe, lamp, or reset channels, and it leaves out strobes, smoke machines, and lasers. Other effect lights take part only when they have a dimmer and RGB and no strobe channel. Moves aim a little toward the stage, as in the demo.

It is one step: **Undo** (Ctrl+Z) takes it all away again. Making it again asks first, then replaces the scenes on the Starter bank and the Starter Touch page. Your other scenes and pages stay.

You can use the starter show and still follow the rest of this chapter to make your own looks.

## 3. Turn on output

Go to **Setup → Output**.
- **Art-Net** (most network DMX nodes): turn on **Send Art-Net** on its card at the top of the page.
- **sACN / E1.31**: turn on **Send sACN** on its card. See [The output cards](03-output-and-hardware.md#the-output-cards).
- **USB interface** (Enttec DMX USB Pro or a clone): turn on **Send over USB** on its card. See [USB DMX interfaces](03-output-and-hardware.md#usb-dmx-interfaces).

Not sure what you have? Press **Look for my box**: it searches the network and USB and says what to check.

If your computer has more than one network card, open **Advanced** on that page and set **Network interface** to the one that is connected to your lighting network. The status bar no longer shows **No output** once output is running. Full details are in [Output and hardware](03-output-and-hardware.md).

## 4. Make a group

In the dock at the bottom, the **Groups** bar shows **All**. Select your four fixtures: drag a box around them on the layout, press **Select all 4** at the end of the groups bar, or press Ctrl+A with the layout focused. Then click **+** after the group tabs: it makes a new group from the selected fixtures. Right-click the new tab (or click its **…**) to rename it, for example to `Pars`.

Clicking a group tab shows that group's own layout. Drag the tiles so they match where the lights hang. Effects use these positions.

## 5. Set a look

Go to **Control**.

1. Select the fixtures on the layout.
2. In the programmer on the right, the pages are **Dimmer**, **Color**, **Position**, **Gobo**, **Beam**, **Focus**, **Other**, **Fader**, and **Shape**. A page is grayed out when the selected fixtures don't have it. In Simple controls, those pages are in **More ▾** instead.
3. On **Color**, click a swatch or the color picker. The first color you give a light also brings its dimmer up to full, if nothing else set it. On **Dimmer**, set the intensity.

![The programmer's Color page](../docs/images/programmer-color.png)

The lights change at once, because the programmer is **LIVE**: it plays on top of everything.

## 6. Save it as a scene

Press **Save…** at the top of the programmer. (In Full controls, **+** in the scene bank's toolbar does the same. In Simple controls, it is **+ New scene ▾ → From the look you set**.) Type a name, for example `Blue wash`, and press **Save** (or Enter). A new tile appears in the scene bank.

The programmer still holds the lights after you save, so the message after saving offers **Let the scene take over**. Or clear the programmer yourself: **Clear all** at the top of the programmer. The stage goes dark again, because nothing is playing.

Click the **Blue wash** tile to play it. Click it again to stop it. To rename a scene later, select its tile and press **Ctrl+R**, or right-click it and pick **Rename**.

## 7. Add an effect

1. Select the four pars on the layout, in the order the effect should travel. The order you click them in is the order the effect runs.
2. In the bank's **New scene** column on the right, press **Color FX**. (In Simple controls: **+ New scene ▾**, then **Color FX** under *An effect on the selected lights*.)
3. Type a name and press **Create**. A new scene tile appears. Click it to start it.
4. Its settings bar is under the tiles: change **Beats** to make it faster or slower, or press **Edit…** to open it in the **FX** tab.

Effects follow the BPM. Press **TAP** a few times on the beat to set it.

## 8. Save

**••• → File → Save** (Ctrl+S). Pick a folder and a name. A show is a single `.lshow` file. Helon also keeps a recovery copy while you work, and a backup of the previous version each time you save. See [Shows, files, and safety](14-shows-and-files.md).

## Where to go next

- Build bigger shows from [Scenes and playback](07-scenes-and-playback.md) and [Effects](08-effects.md).
- Put your scenes on a MIDI controller or a phone: [Controllers and remotes](12-controllers-and-remotes.md).
- Before a gig, read [Output and hardware](03-output-and-hardware.md#the-output-alert) and lock the show (**Ctrl+L**) so nothing gets changed by accident.
