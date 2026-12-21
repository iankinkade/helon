# 5. Groups and layouts

## Groups

A **group** is a named list of fixtures, in order. Groups make selecting fast, give the mixer one strip per group, and give effects a direction to travel in.

The **groups bar** sits at the top of the dock. **All** holds every patched fixture.

- **Click** a group tab to show its layout. A **New scene** button then uses that group's fixtures.
- **Double-click** a tab to select its fixtures, in group order.
- **Right-click** a tab for more: rename, **Replace with selection**, **Add selection**, **Set order**, **Reverse**, and **Delete group…**.
- **+** at the end of the bar makes a new group from the selected fixtures, or an empty one if nothing is selected.

**Setup → Patch** also has a **Groups** card: type a name and press **From selection**. Its **▾** menu has more ways to make groups, for example **Mirror pairs**. That makes a group that selects the outermost pair first, and each press of the group button selects the next pair in.

### Order matters

Groups keep the order you selected the fixtures in. Effects run in that order, fans spread in it, and Shape page curves follow it. To change it, use **Set order** and click the tiles in the order you want, or **Reverse**.

## Smart groups

A **smart group** fills itself from a rule and follows the patch and the layout as they change.

1. In the Groups card, open the **▾** menu next to **From selection** and pick **New smart group…**.
2. Turn on the tests you want. **Every test you turn on must match**, and with none on, the group takes every fixture.
   - **Type**: one or more categories (Spot, Wash…) or profiles. A fixture matches if its category or its profile is picked.
   - **Universe**: a range of universes.
   - **Layout area**: a box on the **All** layout. **Use selection area** draws the box around the selected fixtures.
3. **Order** sets the member order: **Fixture number**, **Left to right**, or **Top to bottom**.
4. The dialog shows how many fixtures the rule takes now. Press **Create**.

Fixtures join and leave by themselves when you patch, delete, or move them. A smart group is marked **✦**. Its **⋯** menu has **Edit rule…** and **Make plain group**. A plain group keeps the fixtures the smart group has now, and stops following the rule.

## The 2D layout

Every group has its own **2D layout**: a plan of where its fixtures are. The layout is how you select fixtures in Control, and it tells effects and the visualizer where things are. A new group's layout starts from the **All** layout.

![The layout of the Pars group with four fixtures selected](../docs/images/programmer-color.png)

### Selecting on the layout

| Do this | To |
|---|---|
| Click a tile | Select it alone |
| Ctrl+click | Add to the selection, in order |
| Drag a box | Select everything inside it |
| **Lasso** tool, then draw | Select tiles inside the shape |
| Ctrl+A | Select every fixture on the layout |
| ← ↑ → ↓ | Move to the next fixture and select it |
| Shift+arrow / Ctrl+arrow | Add it to the selection / move without selecting |
| Space or Enter | Add or remove the fixture under the cursor |
| Esc | Clear the selection |

Selected tiles show their pick order as a small number in the corner.

### Arranging tiles

- Drag tiles to move them. **Snap** keeps them on the grid.
- The tools on the left **align** the selection (left, center, right, top, middle, bottom) and **space it evenly** across or down.
- The **⋯** menu arranges the selection in a **row**, **column**, **grid**, **circle**, or **arc**, in pick order.
- Zoom with the mouse wheel or **–** and **+**. **Fit** fits all tiles. Pan with Space+drag, a middle-button drag, or the **Pan** tool.

While the show is locked (Ctrl+L), tiles can't be moved.

### Live colors

Tiles show what each fixture is doing right now: its color and intensity. Pixel fixtures show each pixel.

### Detaching the layout

The **⧉** button at the right of the layout toolbar opens the layout in its own window, for a second monitor. The scene bank, the DMX monitor, and the visualizer can be detached the same way.

Next: [The programmer →](06-programmer.md)
