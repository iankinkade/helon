# 13. The visualizer

The visualizer draws your stage with the lights doing what they are told: colors, intensity, positions, gobos, and beams. Use it to program before the rig is up, or to see the parts of the rig you can't see from the desk.

Open it with **Visualizer** in the layout toolbar, or **Tools → Visualizer**. It takes the place of the 2D layout. **Layout** goes back. The **⧉** button detaches it to its own window for a second screen.

## 2D

![The 2D visualizer](../docs/images/visualizer-2d.png)

**2D** draws the rig from above, using the group layout. Each beam shows its color and how far it spreads on the floor.

- **Rig height** sets how high the fixtures hang, in meters, which sets the beam size.
- **Labels** shows fixture numbers.
- Zoom with **–** / **+** and **Fit**.

## 3D

![The 3D visualizer](../docs/images/hero.png)

**3D** draws the stage, trusses, fixtures, beams, gobos, and haze.

- **Drag** to orbit, **right-drag** to pan, and **scroll** to zoom.
- **3/4**, **Front**, **Top**, and **Side** jump to set views.
- **Haze** sets how much the beams show in the air.

The 3D view uses **WebGPU** when the computer supports it. If it looks wrong, turn on **Use WebGL 2** in the stage builder.

## The stage builder

**Build** opens the stage builder next to the 3D view.

![The stage builder](../docs/images/stage-builder.png)

### Rig

Select fixtures (here, on the layout or in the 3D view) to place them:

- the **height** each one hangs at, or
- **hang it on a truss**.

Fixtures start from their places on the 2D layout.

### Trusses

**+ Truss** adds a **box**, **triangle**, **ladder**, or **pipe** truss. Set its position and length.

### Models

Add **OBJ**, **3DS**, **DAE (Collada)**, or **glTF** models of the venue or the set. Textures and materials in the model's folder (or folders inside it) are loaded too.

Models are **linked by path, not copied** into the show, like songs. Keep them next to the show file. If a model moves, use **Relink…**.

### Stage

The **stage size**, the **back wall**, and the **haze**.

The stage is saved with the show.

Next: [Shows, files, and safety →](14-shows-and-files.md)
