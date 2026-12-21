# 2. Your first show

This walk-through takes about 15 minutes. You patch four RGB pars, send them DMX, make two looks and an effect, and save the show. If you have no lights connected, you can still follow along: the 2D layout and the [visualizer](13-visualizer.md) show what the lights would do.

## 1. Start a new show

**••• → File → New** (Ctrl+N). If the current show has unsaved changes, Helon asks whether to save them first.

## 2. Patch your fixtures

Go to **Setup → Patch**.

![The patch page](../docs/images/setup-patch.png)

1. In the **Library** on the left, type the fixture's name in **Search fixtures**, for example `rgb`. Pick a profile. If your fixture isn't there, see [Fixtures and the patch](04-fixtures-and-patch.md) to import or download it.
2. Under the library, set:
   - **Mode**: the DMX mode the fixture is set to (check the fixture's own menu).
   - **DMX universe**: `1`.
   - **Number of fixtures**: `4`.
   - **Starting address**: the address of the first fixture. Leave it on *auto* to use the first free address, or press **Next free**.
3. Press **Patch 4**. The fixtures appear on the universe grid with consecutive addresses, and as tiles in the 2D layout.

> **Tip:** you can also drag a profile from the library straight onto a channel on the grid. Drag a patched fixture to change its address.

Set the matching start address on each real fixture. With 3-channel RGB pars from address 1, that is 1, 4, 7 and 10. The grid shows each fixture's range.

## 3. Turn on output

Go to **Setup → Output**.

- **Art-Net** (most network DMX nodes): under **Art-Net 4**, tick **Output enabled**.
- **sACN / E1.31**: under **sACN (E1.31)**, tick **Output enabled**.
- **USB interface** (Enttec DMX USB Pro or a clone): see [USB DMX interfaces](03-output-and-hardware.md#usb-dmx-interfaces).

If your computer has more than one network card, set **Network interface** to the one that is connected to your lighting network. The status bar now shows output running. Full details are in [Output and hardware](03-output-and-hardware.md).

## 4. Make a group

In the dock at the bottom, the **Groups** bar shows **All**. Select your four fixtures (drag a box around them on the layout, or press Ctrl+A with the layout focused). Then click **+** at the end of the groups bar: it makes a new group from the selected fixtures. Right-click the new tab to rename it, for example to `Pars`.

Clicking a group tab shows that group's own layout. Drag the tiles so they match where the lights hang. Effects use these positions.

## 5. Set a look

Go to **Control**.

1. Select the fixtures on the layout.
2. In the programmer on the right, the pages are **Dimmer**, **Color**, **Position**, **Gobo**, **Beam**, **Focus**, **Other**, **Fader**, and **Shape**. A page is grayed out when the selected fixtures don't have it.
3. On **Dimmer**, raise the intensity. On **Color**, click a swatch or the color wheel.

![The programmer's Color page](../docs/images/programmer-color.png)

The lights change at once, because the programmer is **LIVE**: it plays on top of everything.

## 6. Record it as a scene

Press **+** in the scene bank's toolbar, next to the scene filter. This records the programmer as a new **Static** scene. Rename it with **Ctrl+R** while its tile is selected, for example `Blue wash`.

Now clear the programmer: **Clear all** at the top of the programmer. The stage goes dark again, because nothing is playing.

Click the **Blue wash** tile to play it. Click it again to stop it.

## 7. Add an effect

1. Select the four pars on the layout, in the order the effect should travel. The order you click them in is the order the effect runs.
2. In the bank's **New scene** column on the right, press **Color FX**.
3. A new scene tile appears and starts. Its settings bar is under the bank: change **Beats** to make it faster or slower, or press **Edit…** to open it in the FX tab.

Effects follow the BPM. Press **TAP** a few times on the beat to set it.

## 8. Save

**••• → File → Save** (Ctrl+S). Pick a folder and a name. A show is a single `.lshow` file. Helon also keeps a recovery copy while you work, and a backup of the previous version each time you save. See [Shows, files, and safety](14-shows-and-files.md).

## Where to go next

- Build bigger shows from [Scenes and playback](07-scenes-and-playback.md) and [Effects](08-effects.md).
- Put your scenes on a MIDI controller or a phone: [Controllers and remotes](12-controllers-and-remotes.md).
- Before a gig, read [Output and hardware](03-output-and-hardware.md#the-output-alert) and lock the show (**Ctrl+L**).
