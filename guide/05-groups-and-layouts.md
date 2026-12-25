# 5. Groups and layouts

## Groups

A **group** is a named list of fixtures, in order. Groups make selecting fast, give the mixer one strip per group, and give effects a direction to travel in.

The **Groups** bar sits above the 2D layout, on Control and on Setup → Patch. **All** holds every patched fixture.

- **Click** a group tab to show its layout. A **New scene** button then uses that group's fixtures.
- **Double-click** a tab to select its fixtures, in group order.
- **Select all** (in Full controls it shows how many, like **Select all 8**), at the end of the bar, selects the fixtures of the group shown, in group order (for **All**, by fixture number).
- **Right-click** a tab, or press its **…** button, for more: **Select fixtures**, **Add selection**, **Replace with selection**, **Rename** (F2), and **Delete group…**. Deleting a group leaves its fixtures patched.
- **+** at the end of the bar makes a new group from the selected fixtures, or an empty one if nothing is selected.

You can also right-click fixtures on the layout or the patch grid and pick **Add to group**, **Remove from group**, or **Create new group**.

### The Groups card

**Setup → Patch** also has a **Groups** card on the right. Type a name and press **From selection** to make a group of the selected fixtures. Click a group in the list to select its fixtures.

Each group's **⋯** menu makes new groups from it:

- **New: Odd**, **New: Even**: every other fixture.
- **New: Reverse**: the same fixtures, last to first.
- **New: Center out**, **New: Edges in**: ordered from the middle outward, or from both ends inward.
- **New: Mirror pairs**: one group per pair, from the outermost pair inward (pair 1, pair 2…).

The same menu has **Replace with selection** and **Delete**.

### Order matters

Groups keep the order you selected the fixtures in. Effects run in that order, fans spread in it, and Shape page curves follow it. To change it:

1. Show the group's layout.
2. Press **Set order** on the layout toolbar (with Simple controls, it is in the **View ▾** menu).
3. Click the tiles in the order you want, then press **Done**. Tiles you don't click keep their order after the ones you did.

Or use **New: Reverse** in the Groups card to make a reversed copy.

## Smart groups

A **smart group** fills itself from a rule and follows the patch and the layout as they change.

1. In the Groups card, open the **▾** menu next to **From selection** and pick **New smart group…**.
2. Give it a name, and set the tests you want. **Every test you turn on must match**, and with none on, the group takes every fixture.
   - **Type**: pick one or more categories (Spot, Wash…) or profiles. A fixture matches if its category or its profile is picked. With none picked, any type matches.
   - **Universes**: a range of universes.
   - **Layout area**: a box on the **All** layout. **Use selection area** draws the box around the selected fixtures.
3. **Order** sets the member order: **Fixture number**, **Left to right**, or **Top to bottom**.
4. The dialog shows how many fixtures the rule takes now. Press **Create**.

Fixtures join and leave by themselves when you patch, delete, or move them. A smart group is marked **✦** in the Groups card. Its **⋯** menu has **Edit rule…** and **Make plain group**. A plain group keeps the fixtures the smart group has now, and stops following the rule.

## The 2D layout

Every group has its own **2D layout**: a plan of where its fixtures are. The layout is how you select fixtures in Control, and it tells effects and the visualizer where things are. A new group's layout starts from the **All** layout.

![The layout of the Pars group with four fixtures selected](../docs/images/programmer-color.png)

### Selecting on the layout

| Do this | To |
|---|---|
| Click a tile | Select it alone |
| Ctrl+click | Add to the selection, in order (or remove it) |
| Drag a box | Select everything inside it |
| **Lasso** tool, then draw | Select tiles inside the shape |
| Ctrl+A | Select every fixture on the layout |
| ← ↑ → ↓ | Move to the next fixture and select it |
| Shift+arrow / Ctrl+arrow | Add it to the selection / move without selecting |
| Space or Enter | Add or remove the fixture under the cursor |
| Esc | Clear the selection |

Selected tiles show their pick order as a small number in the corner.

Right-click a tile for the same fixture menu as on the patch grid. On a group's layout it also has **Remove from** the group. Right-click empty space for **Select all**, **Select none**, **Fit to view**, and the arrange commands.

### Arranging tiles

- With the **Select** tool, drag tiles to move them. **Snap** keeps them on the grid.
- The buttons on the toolbar arrange the selection in pick order: **grid** (▦), **circle** (◯), **arc** (◠), **row** (⋯), or **column** (⋮).
- The buttons down the left side **align** the selection (left, center, right, top, middle, bottom) and **space it evenly** across or down.
- With Simple controls, select two or more tiles and use **Arrange ▾** for all of these.
- On a Mac trackpad, two fingers move the view and a pinch zooms.
- Zoom with the mouse wheel or **–** and **+**. **Fit** fits all tiles. Pan with Space+drag, a middle-button drag, or the **Pan** tool.

While the show is locked (Ctrl+L), tiles can't be moved and groups can't be changed.

### Live colors

Tiles show what each fixture is doing right now: its color and intensity. A light whose dimmer is at 0 shows dark. Pixel fixtures show each pixel. In **Blind**, tiles show the programmer you are editing instead.

### Detaching the layout

The **⧉** button at the right of the layout toolbar opens the layout in its own window, for a second monitor. With Simple controls, use **View ▾ → Layout in its own window**. The scene bank, the DMX monitor, and the visualizer can be detached the same way.

Next: [The programmer →](06-programmer.md)
