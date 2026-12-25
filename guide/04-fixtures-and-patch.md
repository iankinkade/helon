# 4. Fixtures and the patch

## Profiles

A **profile** describes a fixture model: its manufacturer and name, its **modes**, and what each DMX channel does in each mode. Helon ships with a set of generic profiles (dimmer, RGB, RGBW, RGBA, CMY, CW/WW, color temperature pars, four common 7-channel LED pars, a moving head spot and wash, and so on). You add the rest to your own **library**.

**Setup → Fixture profiles** is the library. **Search** finds profiles by maker, model, or words like `LED par`, `rgbw`, or `7ch`. A profile that is in use shows how many fixtures are patched with it.

![The Fixture profiles page](../docs/images/fixture-profiles.png)

### Importing a fixture file

The **Import a fixture** card reads:

- **GDTF** (`.gdtf`), from [gdtf-share.com](https://gdtf-share.com) or the maker's website.
- **QLC+ fixtures** (`.qxf`).
- **Open Fixture Library JSON**, from [open-fixture-library.org](https://open-fixture-library.org).
- **Helon's own fixture files** (`.json`), to copy a light you made to another computer. They are in the `fixtures` folder of [Helon's data folder](14-shows-and-files.md#where-helon-keeps-things).

1. Press **Choose file…** and pick the file.
2. For an Open Fixture Library file, type the **Manufacturer** (the file doesn't say).
3. Press **Import**.

Helon converts the file into a profile, including gobo pictures where the file has them. Check the result before you patch it, especially fixtures with many modes. Any warnings are listed under the result.

Helon refuses a file that is far too big to be a fixture file, or a damaged one that would take too long to read. Real fixture files are never near the limit.

### The online library

**Tools → Online fixture library…**, or **Online library…** on the Fixture profiles page.

It searches two public collections together: the **Open Fixture Library** (marked **OFL**) and the **QLC+ fixture collection** (marked **QLC+**). QLC+ does not need to be installed.

1. The first time, Helon downloads the list of fixtures. It keeps the list and fetches it again after a week, or when you press **Refresh**.
2. Type part of the maker or fixture name, for example `cameo flat`.
3. Press **Download**. The profile is converted and saved to your library. **Show** opens it.

Fixtures you already have are marked **In library**. **Download again** replaces your copy with the library's current version. A fixture found in both collections appears twice, and either one works.

You can also download straight from the patch: see [Adding fixtures](#adding-fixtures).

The online library only reads the collections' public files, and it sends nothing about you or your show. Without an internet connection it uses the list it saved last time, but it can't download fixtures.

### Making or editing a profile

**New** builds a profile by hand, and **Edit** changes the profile you picked. A profile has:

- **Manufacturer**, **model**, and **category** (Par, Wash, Spot, Beam, Bar, Pixel, and so on). Smart groups can pick fixtures by category.
- One or more **modes**. Each mode is a list of channels.
- For each channel, its **attribute** (intensity, red, pan, gobo wheel, shutter…) and whether it is 8-, 16-, or 24-bit (coarse and fine). A fine channel can also be a slot of its own, such as **Pan fine** or **Tilt fine**.
- **Ranges** for channels that do different things at different values, like a gobo wheel or a shutter with strobe ranges. Wheel slots can have a **color** (or a split between two colors) and a **picture** for gobos (PNG, JPEG, WebP, or SVG, stored at 64×64).
- Physical details used by the visualizer: **pan and tilt range in degrees** and **beam angle** (one number, or narrow-wide for a zoom, like `10-40`).
- **Cells**: for multi-cell fixtures (LED bars, matrices), how many cells there are and the channels of each.

Built-in profiles are read-only, so they have no **Edit** button. Use **Duplicate** to make your own copy, then edit that. A profile in use by patched fixtures cannot be deleted until you remove them from the patch.

**Test on a patched fixture**, under a profile, lets you try its channels on a light that uses it. **Flash** shows full white for one second, and **Release** lets go of the test values.

### Finding the channels of an unknown fixture

No manual and no profile? **Find channels…** on the Fixture profiles page walks you through it:

1. Set the fixture to the mode with the most channels you want, and give it an address. Type the same universe, address, and number of channels in Helon.
2. Helon raises one channel at a time. You say what each channel does (dimmer, red, pan…), or **Nothing**. A move so small you barely see it is **Pan fine** or **Tilt fine**. Other fine channels, such as Dimmer fine, are under **Other…**.
3. **Hold while testing the others** keeps a channel up, for example a dimmer or shutter that must be open before you can see colors.
4. At the end, **Make profile** opens the new profile in the editor, so you can check it and save it.

### Matrices and strips

**Matrix / strip…**, at the top of the **Library** on the Patch page, opens **Build a matrix or strip**. It makes a pixel fixture from:

- **Matrix** or **Strip**,
- a **pixel type** (RGB, RGBW…),
- a **size** (columns × rows, or the number of LEDs in a strip),
- a **wiring** pattern (where the data starts, and whether rows snake back and forth),
- the **pixel spacing** in cm (for the visualizer and pixel mapping).

For white pixels you can also set the warm and cool white temperatures, and **White balance** turns down colors that are too strong.

Set the **Quantity**, **Universe**, and **Address**, then press **Build and patch**. **Add to library** saves the profile without patching it.

When a matrix or strip needs more channels than one universe has, it carries on into the next universes, with whole pixels in each. The line under the settings shows how many universes it uses. To change the size or wiring later, build a new one.

## Patching

**Setup → Patch**

![The patch page](../docs/images/setup-patch.png)

### Adding fixtures

- **From the library:** type in **Search fixtures** (for example `LED par`, `rgbw`, or `7ch`) and pick a profile. Then set **Mode**, **DMX universe**, **Number of fixtures**, **Starting address** (leave it empty for the next free address, or press **Next free**), and **Fixture ID**. Under **Name, gap, wrap** you can set a name, leave a gap of channels between fixtures, and wrap to the next universe. Then press **Patch** (it shows how many, like **Patch 4**).
- **From the internet:** under your library's matches, the search also lists fixtures from the online library that you don't have yet. The first time, press **Search online fixtures too** to fetch the list. Click a fixture to download it to your library, then patch it.
- **By dragging:** drag a profile from the library onto a start address on the grid.

The line under the button shows the channels each fixture uses and where the batch will go. If the batch would overlap fixtures already patched, the button turns into **Patch N anyway**. Clear the address (or press **Next free**) to patch at a free address instead.

The arrow next to the fixture name folds the form away, to give the library more room.

### Setting the lights themselves

Each light must be set to the same start address and mode as the patch, using its own menu or DIP switches. The first time you patch on a computer, a note above the grid lists what to set on each light.

After that, **Addresses…** above the grid shows the list for the whole patch, or **Only the N selected**. **Copy list** copies it, and **Color test** checks that each light shows the right colors.

### The grid and the list

- **Grid** shows a universe as 512 cells. **Univ.**, the arrows, and the universe buttons switch universes. A universe that is not being sent shows **Not output**, and **Activate** starts sending it.
- With **Fixtures** on, the grid shows patched fixtures as bars, and a click selects fixtures. With **Channels** on, a click selects channels, so you can set raw levels on them (see [Identify and test](03-output-and-hardware.md#identify-and-test)).
- **0-255**, **%**, and **Hex** change how values are shown.
- **List** shows every patched fixture as a table. **Filter** finds fixtures by number, name, or type, and **Show in grid** jumps to one.

With Simple controls, **Fixtures** / **Channels** and the value display are in the **View ▾** menu, and **Clear universe** and **Clear all** are in the **…** menu.

On the grid:

- Click a fixture to select it. **Ctrl+click** adds to the selection in order. The order you select in is kept, and it drives groups, fans and effects. In the list, **Shift+click** selects a range.
- Drag a fixture to change its address. Dragging a selected fixture moves all the selected fixtures in that universe. Drag on empty space to box-select.
- **Delete** removes the selection (Helon asks first). **Ctrl+A** selects all, **Ctrl+C / Ctrl+V** copy and paste fixtures, **Ctrl+D** duplicates, and **F2** renames.
- Right-click a fixture for more: copy and paste, **Edit profile…**, **Add to group**, **Remove from group**, **Create new group**, **Select** (all of this type, all in this universe, a group), **Flash**, **Color test**, **Identify**, **Park**, and more.
- Right-click an empty cell for **Patch … here** and **Set as start address**.

A move or drop that would overlap another fixture, or run past channel 512, is refused. Overlaps show as a warning pill above the grid. **Clear universe** and **Clear all** remove fixtures in bulk (Undo brings them back).

### Checking your lights

The Patch page has the tools to check a rig: **Identify** blinks the lights on the universe shown, **Color test** cycles red, green, blue, and white, and the **Channel check** card steps through the fixtures one at a time. See [Identify and test](03-output-and-hardware.md#identify-and-test).

### Fixture settings

Select fixtures and look at the cards on the right to change settings for all of them at once:

- The fixture card (**Fixture 12**, or **4 fixtures**): name, FID, universe, and address for one fixture. **Swap type / mode…** changes the profile or mode, and keeps the fixture's FID, name, address, and groups. **Delete** removes the fixtures.
- **Park** holds the fixtures' channels at their current output, whatever plays. **Park at 0** forces them off. **Unpark** lets go. The Grand Master and Blackout do not change a parked value.
- **Pan / tilt calibration**: **Invert pan**, **Invert tilt**, **Swap** (pan and tilt), and **pan and tilt limits**, for heads hung upside down or near a wall.
- **Dimmer**: the **Curve** (**Linear**, **Square law** for gentler at the bottom, **Inverse square** to bring low levels up, or **S-curve** to ease both ends), and the **Output** range that intensity maps to, for lamps that don't light at the bottom or are too bright at the top.
- **Pixels** (for matrices and strips): the size, wiring, and DMX range, **Span universes**, **Rotation**, and **Select cells**, which selects each cell on its own so you can make a group of cells.

Fixtures with no dimmer channel get a **virtual dimmer**: Intensity scales their colors.

### Fixtures that span universes

A fixture with more channels than fit in what is left of a universe (a big pixel matrix, for example) can **span universes**. It carries on into the next universe, with whole pixels in each. Turn on **Span universes** in the **Pixels** card. The matrix and strip builder does this for you. The grid shows where it breaks.

## A starter show

Once your lights are patched, **Starter show** above the grid (or **Tools → Make starter show**) makes a first show for you in one click: color washes, brightness looks, gentle color and dimmer chases, moves for moving heads, and a Touch page with a button for each. They go on a new **Starter** bank.

It only sets dimmers, colors, open shutters, and pan/tilt, never strobe, lamp, or reset channels. One **Undo** takes it all back.

## The patch as a spreadsheet

**File → Export → Patch sheet (CSV)…** saves the patch as a spreadsheet, and **Print patch sheet…** prints it. **File → Import patch…** adds the lights of another show. See [Shows and files](14-shows-and-files.md).

## Missing profiles

A show file carries a copy of every profile it uses, so it opens on another computer. **File → Check for missing files** lists the profiles the show uses that you don't have, marked **Not in your library**, or that are not the same as yours, marked **Differs from your library**. **Add to library** (or **Add all to library**) copies the show's profile into your library. Until you choose, the show uses its own copies, so it looks as it did when saved. For a profile that differs, **Replace library version** saves the show's copy over yours, and **Use library version** makes the show use your library's copy instead. When profiles differ, a warning such as **2 profiles** shows next to the show name at the top. Click it to open this list.

Next: [Groups and layouts →](05-groups-and-layouts.md)
