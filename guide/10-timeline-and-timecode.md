# 10. Timeline and timecode

A **Super Scene** is a timeline. It places scenes as **blocks** on **tracks**, in seconds or in bars and beats, so you can program a whole song or a show segment and play it with one press. The whole Super scene plays as one tile in the bank.

![The timeline editor](../docs/images/timeline.png)

## Making a timeline

1. Start the scenes you want in it.
2. Press **Super Scene** in the bank's **New scene** column (with Simple controls: the **▾** beside **+ New scene** → **Super Scene**). Give it a name and press **Create**. The new Super scene starts with the scenes playing now, each on its own track from 0:00.
   - Or right-click a scene → **Create Super Scene**. It takes that scene and the scenes playing now.
3. Select its tile and press **Edit timeline** (or **Ctrl+E**, or right-click → **Edit Timeline**). The timeline editor takes the place of the 2D layout and the programmer. **Layout** goes back.

You can also open the editor with **Timeline** in the layout toolbar (with Simple controls: **View ▾** → **Timeline**).

## The editor

### The toolbar

- The **Super scene** picker: the timeline you are editing.
- The **transport**: to the start, play / pause, stop (with the scene's fade out). The playhead shows **minutes:seconds**, or **bar.beat**.
- **Time / Beats**: times in seconds, or in bars and beats of the show tempo. Switching converts every time at the current tempo. In **Beats**, **Beats/bar** sets the bars on the ruler and the grid.
- **Length**: how long the timeline runs. Empty (**∞**) means it plays until you stop it.
- At the end of the length: **Loop** (start over), **Hold** (stay on the last moment), or **Release** (release the Super scene with its fade out). These need a **Length** first.
- **Timecode**: follow timecode (see below).
- **Snap** to the grid. Hold **Alt** while dragging to place freely.
- Zoom with **−** and **+**, **Ctrl + mouse wheel**, or a pinch on a trackpad.
- **+ Audio** adds a song, and **+ Track** adds an empty track at the bottom.

### Tracks

Click a track's name to rename it. Each track has **M** (mute), **A** (show the automation lanes), **▲** / **▼** (move up and down), and **✕** (delete). The **top track wins** when two blocks set the same value.

Right-click a track for **Add scene at…**, **Add track below**, and **Delete track**.

### Blocks

- **Drag a scene's ⠿ grip** from the bank onto a track, or right-click a track → **Add scene at…**.
- **Drag** a block to move it, including to another track. **Drag its right edge** to set its length.
- From the keyboard, Tab to a block: the arrow keys move it, and **Shift+arrow** sets its length.
- Select a block to edit it in the inspector below the tracks:
  - the **scene** it plays,
  - **Start** and **Length** (empty length: it plays to the end of the timeline),
  - **Speed**: plays the scene this many times as fast, on top of the scene's own speed,
  - **Fade in** and **Fade out**,
  - **Loop** (for a Steps scene): start its steps over at the end, or hold the last step.
- A block is **linked** to its scene. Editing the scene changes every block that plays it.
- **Delete** (or the **Delete** key) removes a block. **Duplicate** puts a copy right after it.
- Right-click a block for **Duplicate after**, **Play from here**, and **Delete block**.

### Automation

Turn on **A** on a track to show its **Dimmer** and **Phase** lanes.

- **Dimmer** scales the track's intensity.
- **Phase** sets the effects' phase spread, in place of the scene's own Phase.

Click a lane to add a point, and drag points to shape the curve. Double-click a point to delete it. The **+** in the lane adds a point at the playhead, and the arrow keys move the point that has the focus. Select a point to type its time (**At**) and its **Level (%)** or **Phase (°)**. **Remove every point** clears the lane.

### Playing from a point

Click or drag in the ruler to move the playhead. Play starts from there, or right-click a block → **Play from here**. The timeline works out the look from the position alone, so seeking and scrubbing are instant. There is no need to replay from the start.

## Audio tracks

**+ Audio** adds a song (**WAV**, **MP3**, or **FLAC**). It plays with the timeline, and **while a song plays, it leads the playhead**: the timeline follows the song, not the other way around. That keeps lights and music locked together.

- The song's waveform shows on its track, so you can place blocks on the hits.
- Drag the song to move where it starts. Select it to set its **Name**, **Start**, and **Volume (%)**. **M** mutes it. A muted song does not lead the timeline.
- Audio plays from the **console window**, on the computer's default audio output.
- Songs are **linked by path, not copied** into the show. Keep them next to the show file, so you can move the whole folder. **Relink** (or **⇄** on the track) finds a file that moved.
- For safety, a song on a network share (`\\server\share`) only opens from a share you picked a file on yourself, or from the share the show itself is on. A show from someone else can't make this computer sign in to their server. Use **Relink** to allow a share.
- **Remove** (or **✕** on the track) takes the song off the timeline.

## Timecode

A timeline can **chase timecode**. Running code starts the timeline at its place, a jump in the code moves it there, and stopped code pauses it.

1. In **Edit → Settings → MIDI / Audio / BPM → Timecode**, pick the **Timecode input**:
   - **MTC (MIDI Time Code)**, then the **MIDI input** (or **Any MIDI input**), or
   - **LTC (on an audio input)**, then the **Audio input** and the **Channel** the code is on (**Left (or mono)** or **Right**). The **Input level** meter shows the signal.

   The page says **Receiving … at N fps** when code comes in. This input is set for this computer, not saved in the show.
2. In the timeline toolbar, turn on **Timecode**.
3. Type the **Timecode start** in the box beside it: the timecode at which the timeline is at 0:00, as `hh:mm:ss:ff`.

Several timelines can chase the same code. Each one starts when the code reaches its start.

> **Note:** 29.97 drop-frame timecode is read as plain 30 frames per second, so it can be up to about 2 frames off at minute boundaries.

Next: [Cue lists →](11-cue-lists.md)
