# 13. The visualizer

The visualizer draws your stage with the lights doing what they are told: colors, intensity, positions, gobos, and beams. Use it to program before the rig is up, or to see the parts of the rig you can't see from the desk.

Open it with **Visualizer** in the layout toolbar (with Simple controls: **View ▾** → **Visualizer**), or **Tools → Visualizer**. It takes the place of the 2D layout. **Layout** goes back. The **⧉** button opens it in its own window, for a second screen.

**2D** and **3D** at the top switch between the two views.

## 2D

![The 2D visualizer](../docs/images/visualizer-2d.png)

**2D** draws the rig from above, with its light on the floor. Each beam shows its color and how big its pool is. Fixtures sit where the stage builder puts them, or else where they are on the **All** layout.

- **Rig height** sets how high the fixtures hang, in meters, which sets how big the pools are. It is for fixtures that have no 3D place of their own.
- **Labels** shows fixture numbers (FIDs) when you zoom in.
- Click a fixture to select it. **Ctrl** or **Shift** + click adds to the selection.
- Drag to pan. On a Mac trackpad, two fingers pan and a pinch zooms.
- Zoom with the mouse wheel, **−** / **+**, and **Fit** (or double-click an empty spot).

## 3D

![The 3D visualizer](../docs/images/hero.png)

**3D** draws the stage, trusses, fixtures, beams, gobos, and haze.

- **Drag** to orbit, **right-drag** to pan, and **scroll** to zoom.
- Click a fixture to select it. **Ctrl** or **Shift** + click adds to the selection.
- **3/4**, **Front**, **Top**, and **Side** jump to set views.
- **Haze** sets how much the beams show in the air.

The 3D view uses **WebGPU** when the computer supports it. The pill in the toolbar shows which one it uses. If it looks wrong, turn on **Use WebGL 2** on the **Stage** tab of the stage builder. This is set for this computer only.

## The stage builder

**Build** (in the 3D view) shows or hides the stage builder next to the 3D view. It has four tabs: **Rig**, **Trusses**, **Models**, and **Stage**.

![The stage builder](../docs/images/stage-builder.png)

### Rig

Select fixtures (here, on the layout, or in the 3D view) to place them:

- **X**, **Height**, and **Z** (in meters) for one fixture, or one **Height** for all the selected fixtures,
- **Turn °**,
- **Mount**: **Hung (beam down)** or **Standing (beam up)**,
- **Stand on deck** stands them on the stage, beam up.

Fixtures start from their places on the 2D layout. **Back to layout** forgets their 3D places, so they follow the 2D layout again at the rig height.

### Trusses

**+ Truss** adds a truss. Set its **Name**, **Type** (**box**, **triangle**, **ladder**, or **pipe**), position (**X**, **Height**, **Z**), **Length**, **Turn °**, and **Size**.

To hang fixtures on a truss, select them, then press **Hang selected**. They are spread evenly along the truss, in the order you picked them. **Delete truss** removes it.

### Models

**+ Model…** adds an **OBJ**, **3DS**, **DAE (Collada)**, **glTF**, or **GLB** model of the venue or the set. Textures and materials in the model's folder (or folders inside it) are loaded too.

- Set its **Name**, position (**X**, **Bottom**, **Z**), **Turn °**, and **Visible**.
- **Scale** turns model units into meters: **1** for meters, **0.01** for centimeters, **0.001** for millimeters. Helon guesses it when you add the model.
- **Remove model** takes it out of the stage.

Models are **linked by path, not copied** into the show, like songs. Keep them next to the show file. If a model moves, use **Relink…**. If it could not load, **Retry** reads it again. Like songs, a model on a network share only opens from a share you picked a file on, or the share the show is on.

### Stage

- **Deck**: the stage's **Width**, **Depth**, and **Height** (0: no deck), and the **Back wall**.
- **Rig height**: the same setting as in the 2D view.
- **Use WebGL 2** (see [3D](#3d)).

The stage (deck, trusses, models, and fixture places) is saved with the show.

Next: [Shows, files, and safety →](14-shows-and-files.md)
