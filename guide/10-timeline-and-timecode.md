# 10. Timeline and timecode

A **Super Scene** is a timeline. It places scenes as **blocks** on **tracks**, in seconds or in bars and beats, so you can program a whole song or a show segment and play it with one press. The whole Super scene plays as one tile in the bank.

![The timeline editor](../docs/images/timeline.png)

## Making a timeline

1. Start the scenes you want in it.
2. Press **Super Scene** in the bank's **New scene** column. The new Super scene starts with the scenes playing now, one per track.
3. Select its tile and press **Edit timeline** (or **Ctrl+E**, or right-click → **Edit Timeline**). The timeline editor takes the place of the 2D layout and the programmer. **◂ Layout** goes back.

## The editor

### The toolbar

- The **Super scene** picker: the timeline you are editing.
- The **transport**: to the start, play / pause, stop. The playhead shows **minutes:seconds**, or **bar.beat**.
- **Time / Beats**: times in seconds, or in bars and beats of the show tempo. Switching converts every time at the current tempo.
- **Length**: how long the timeline runs. Empty means up to the end of the last block.
- At the end: **Loop** (start over), **Hold** (stay on the last moment), or **Release** (release the Super scene with its fade out).
- **Timecode**: follow timecode (see below).
- **Snap** to the grid. Hold **Alt** while dragging to place freely.
- Zoom with **–** and **+**, or **Ctrl + mouse wheel**.
- **+ Audio** adds a song, and **+ Track** adds an empty track at the bottom.

### Tracks

Each track has **M** (mute), **A** (show the automation lanes), move up and down, and delete. The **top track wins** when two blocks set the same value.

### Blocks

- **Drag a scene's grip** from the bank onto a track, or right-click a track → **Add scene**.
- **Drag** a block to move it, including to another track. **Drag its right edge** to set its length.
- Select a block to edit it in the inspector: **Start**, **Length**, **Fade in**, **Fade out**, **Level (%)**, **Speed** (plays the scene this many times as fast, on top of its own speed), and **Phase (°)**.
- A block is **linked** to its scene. Editing the scene changes every block that plays it.
- **Delete** removes a block. **Duplicate after** puts a copy right after it.

### Automation

Turn on **A** on a track to show its **dimmer** and **phase** lanes. Click a lane to add a point, and drag points to shape the curve. Double-click a point to delete it. **Remove every point** clears the lane.

### Playing from a point

Click or drag in the ruler to move the playhead. **Play from here** starts from the cursor. The timeline works out the look from the position alone, so seeking and scrubbing are instant. There is no need to replay from the start.

## Audio tracks

**+ Audio** adds a song (**WAV**, **MP3**, or **FLAC**). It plays with the timeline, and **while a song plays, it leads the playhead**: the timeline follows the song, not the other way around. That keeps lights and music locked together.

- The song's waveform shows on its track, so you can place blocks on the hits.
- Drag the song to move where it starts. Set its **Volume (%)** and **mute** it. A muted song does not lead the timeline.
- Audio plays from the **console window**, on the computer's default audio output.
- Songs are **linked by path, not copied** into the show. Keep them next to the show file, so you can move the whole folder. **Relink…** finds a file that moved.
- For safety, a song on a network share (`\\server\share`) only opens from a share you picked a file on yourself, or from the share the show itself is on. A show from someone else can't make this computer sign in to their server. Use **Relink…** to allow a share.

## Timecode

A timeline can **chase timecode**. Running code starts and moves the timeline, and stopped code pauses it.

1. In **Edit → Settings → MIDI / Audio / BPM**, pick the timecode input:
   - **MTC** (MIDI Time Code) from a MIDI port, or
   - **LTC** (linear timecode) on an audio input.
2. In the timeline toolbar, turn on **Timecode** (Follow timecode).
3. Set **Timecode start**: the timecode at which the timeline is at 0:00, as `hh:mm:ss:ff`.

Several timelines can chase the same code. Each one starts when the code reaches its start.

Next: [Cue lists →](11-cue-lists.md)
