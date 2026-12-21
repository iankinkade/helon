# 4. Fixtures and the patch

## Profiles

A **profile** describes a fixture model: its manufacturer and name, its **modes**, and what each DMX channel does in each mode. Helon ships with a set of generic profiles (dimmer, RGB, RGBW, RGBA, CMY, CW/WW, color temperature pars, and so on). You add the rest to your own **library**.

**Setup → Fixture profiles** is the library.

![The Fixture profiles page](../docs/images/fixture-profiles.png)

### Importing a fixture file

**Import a fixture** reads:

- **GDTF** (`.gdtf`), from [gdtf-share.com](https://gdtf-share.com) or the maker's website.
- **QLC+ fixtures** (`.qxf`).
- **Open Fixture Library JSON**, from [open-fixture-library.org](https://open-fixture-library.org).

Helon converts the file into a profile, including gobo pictures where the file has them. Check the result in the editor before you patch it, especially fixtures with many modes.

### The online library

**Tools → Online fixture library…**, or **Online library…** on the Fixture profiles page.

It searches two public collections together: the **Open Fixture Library** (marked **OFL**) and the **QLC+ fixture collection** (marked **QLC+**). QLC+ does not need to be installed.

1. The first time, Helon downloads the list of fixtures. It keeps the list and fetches it again after a week, or when you press **Refresh**.
2. Type part of the maker or fixture name, for example `cameo flat`.
3. Press **Download**. The profile is converted and saved to your library. **Show** opens it.

Fixtures you already have are marked **In library**. Downloading one again replaces your copy with the library's current version. A fixture found in both collections appears twice, and either one works.

The online library only reads the collections' public files, and it sends nothing about you or your show. Without an internet connection it uses the list it saved last time, but it can't download fixtures.

### Making or editing a profile

**New** builds a profile by hand, and **Edit profile** changes one. A profile has:

- **Manufacturer**, **model**, and **category** (Spot, Wash, Beam, Pixel bar, and so on). Smart groups can pick fixtures by category.
- One or more **modes**. Each mode is a list of channels.
- For each channel, its **attribute** (intensity, red, pan, gobo wheel, shutter…) and whether it is 8- or 16-bit (coarse and fine).
- **Ranges** for channels that do different things at different values, like a gobo wheel or a shutter with strobe ranges. Wheel slots can have a **color** (or a split between two colors) and a **picture** for gobos (PNG, JPEG, WebP, or SVG, stored at 64×64).
- Physical details used by the visualizer: **pan and tilt range in degrees** and **beam angle** (one number, or narrow-wide for a zoom, like `10-40`).
- **LEDs (pixels)**: for multi-cell fixtures, how the cells are laid out.

Built-in profiles are read-only. Use **Duplicate** to make your own copy, then edit that. A profile in use by patched fixtures cannot be deleted until you remove them from the patch.

### Finding the channels of an unknown fixture

No manual and no profile? **Find channels…** walks you through it:

1. Set the fixture to the mode with the most channels you want, and give it an address.
2. Helon raises one channel at a time. You say what each channel does (dimmer, red, pan…).
3. **Hold while testing the others** keeps a channel up, for example a dimmer or shutter that must be open before you can see colors.
4. At the end, **Make profile** builds the profile from your answers.

### Matrices and strips

**Matrix / strip…** on the Patch page (or **Build a matrix or strip**) makes a pixel fixture from:

- a **pixel type** (RGB, RGBW…),
- a **size** (columns × rows, or the number of pixels in a strip),
- a **wiring pattern** (where the data starts, and whether rows snake back and forth),
- the **pixel spacing** (for the visualizer).

**Build and patch** creates the profile and patches it in one go. **Span universes** lets a big matrix carry on into the next universes when it does not fit, with whole pixels in each universe. To change the size or wiring later, build a new one.

## Patching

**Setup → Patch**

![The patch page](../docs/images/setup-patch.png)

### Adding fixtures

- **From the library panel:** pick a profile, then set **Mode**, **DMX universe**, **Number of fixtures**, **Starting address** (or *auto* / **Next free**), and **Fixture ID**. Under **Name, gap, wrap** you can set a name, leave a gap of channels between fixtures, and wrap to the next universe. Then press **Patch**.
- **By dragging:** drag a profile from the library onto a start address on the grid.

### The grid and the list

- **Grid** shows a universe as 512 cells. **Univ.** and the arrows switch universes. **Fixtures** shows patched fixtures as bars, and **Channels** shows the values going out. **0-255**, **%**, and **HEX** change how values are shown.
- **List** shows every patched fixture as a table.

On the grid:

- Click a fixture to select it. **Ctrl+click** adds to the selection in order, and **Shift+click** selects a range. The order you select in is kept, and it drives groups, fans and effects.
- Drag a fixture to change its address. Drag on empty space to box-select.
- **Delete** removes the selection. **Ctrl+C / Ctrl+V** copy and paste fixtures, **Ctrl+D** duplicates, and **Ctrl+R** renames.
- Right-click a fixture for more, including **Edit profile** and **Swap type / mode…**. Swapping keeps the fixture's ID, name, address, and groups.

A fixture that would overlap another one is refused. **Clear universe** and **Clear all** remove fixtures in bulk (Undo brings them back).

### Fixture settings

Select fixtures and look at the **Selection** card to change settings for all of them at once:

- **Dimmer floor and ceiling**: the output range that intensity 1–100% maps to, for lamps that don't light at the bottom or are too bright at the top.
- **Dimmer curve**: **Linear**, **Square law** (gentler at the bottom), **Inverse square** (brings low levels up), or **S-curve** (eases both ends).
- **Invert pan** and **Invert tilt**, and **pan and tilt limits**, for heads hung upside down or near a wall.
- **Park** holds a channel at a fixed value whatever plays. **Park at 0** forces it off. The Grand Master does not scale a parked value.

Fixtures with no dimmer channel get a **virtual dimmer**: Intensity scales their colors.

### Fixtures that span universes

A fixture with more channels than fit in what is left of a universe (a big pixel matrix, for example) can **span universes**. It carries on into the next universe. The grid shows where it breaks.

## Missing profiles

A show file carries a copy of every profile it uses, so it opens on another computer. **File → Check for missing files** lists the profiles a show uses that are not in your own library, and you can add them to your library from there.

Next: [Groups and layouts →](05-groups-and-layouts.md)
