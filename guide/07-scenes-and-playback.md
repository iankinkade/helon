# 7. Scenes and playback

## The scene bank

Scenes sit as tiles in the **scene bank** at the top of **Control**. **Click a tile to play it**, and click it again to stop it (in the default Toggle mode). A playing tile is lit, and its color bar shows what it is doing.

![The scene bank with three scenes playing](../docs/images/hero.png)

The bank toolbar has:

- The **bank** menu (**Demo ▾** in the picture): switch, add, rename, or delete banks.
- The **transport** for the selected scene: pause, previous step, next step.
- **Auto**, the Autopilot (see below).
- **+**: record the programmer as a new Static scene.
- **Filter scenes**: type to show only matching scenes. **Enter** fires the first match, and **Esc** clears the filter.
- **Stop all**: stops every running scene at once, with no fades.

Hover over a tile to see what it is. **Right-click** a tile for everything you can do with it.

### Working with tiles

| Key or action | What it does |
|---|---|
| Click | Play or stop (per the trigger mode) |
| Right-click | The scene menu |
| **Del** | Delete the selected scene (Undo brings it back) |
| **Ctrl+R** | Rename |
| **Ctrl+D** | Duplicate |
| **Ctrl+E** | Edit (opens the programmer in EDIT, or the timeline or cue list editor) |
| **Ctrl+B** | Edit blind |
| **Ctrl+C / Ctrl+V** | Copy and paste a scene |
| **Alt+click** | Add the tile to the current Touch page |
| Drag | Reorder, or drop on another bank to move it there (hold Ctrl to also keep it here) |

**Settings → General → Split scene tiles** changes the click: the left part plays, and the right part only selects.

### Banks

A show can have many **banks**, like pages of scenes. A scene can sit on more than one bank. **Move to bank** and **Also on bank** are in its right-click menu. Deleting a bank deletes the scenes that are only on that bank (Undo brings them back). Banks can be switched from a key or a MIDI pad (see [Controllers and remotes](12-controllers-and-remotes.md)).

## Kinds of scene

The **New scene** column on the right of the bank makes each kind. The New scene buttons use the selected fixtures, or the group tab you clicked last.

| Kind | What it is |
|---|---|
| **Static** | One look. Made with **+** from the programmer. |
| **Steps** | Looks played in order, with fades and waits, and Go / Back / Pause. Starts with one empty step and opens it for editing. |
| **Super Scene** | A timeline that fires other scenes. It starts with the scenes playing now. See [Timeline](10-timeline-and-timecode.md). |
| **Cue List** | A tracking cue list for theater-style shows. Off by default. See [Cue lists](11-cue-lists.md). |
| **Color FX, Chaser FX, Move FX, Value FX, Curve FX** | A scene that runs one effect across the selected fixtures, in pick order. See [Effects](08-effects.md). |
| **Mappings / Color Mappings** | Pixel effects or video across matrices and strips. See [Pixel mapping and video](09-pixel-mapping-and-video.md). |

Any scene can also carry an **FX rack**: effects that run on top of its look.

### Steps scenes

- **Add as next step** (or **Record next cue** style buttons in its menu) records the programmer as a new step. **Add the programmer as a new last step** adds it at the end.
- Each step has a **fade** (the crossfade into it) and a **wait** (how long before the next step follows). An empty wait means the step waits for **Go**.
- Times are in **seconds**, or in **beats** of the show tempo (1/4, 1/3, 1/2, 1, 2, 4…), so steps change on the beat.
- **Scrub** moves through the steps by hand. The scene pauses there, and Pause or Go carries on.
- **Export to Steps** turns another kind of scene into a Steps scene.

## The settings bar

Select a tile to see its settings under the bank:

- **Trigger mode**, which sets how the tile responds to a press:
  - **Toggle**: press to start, press again to stop.
  - **Flash**: on only while held, at full with no fade.
  - **Solo**: starts this scene and stops every other one.
  - **Swop**: while held, this scene is on and every other scene's intensity is muted.
- **In** and **Out**: the fade in and fade out times, in seconds.
- **Prio** (priority): higher wins over lower scenes, and equal priorities merge. The programmer is always on top.
- **Dim**: scales the scene's intensity.
- **Speed**: 0.1× to 10×. Scales fades, waits, and the scene's effects.
- **Phase**: how far the effects spread across the fixtures, from 0° (all together) to 360° (one full cycle).
- **Size**: 0–200%. Scales every effect in the scene.
- The effects in its FX rack, each with an on/off switch, its beats, and **Edit…**.

Double-click a knob to reset it.

### Playback options

**Playback ▾** holds the rest:

- **Order**: **Forward**, **Reverse**, **Bounce**, or **Random**.
- **Drive**, which sets what moves the scene to its next step:
  - **Time**: its own fades and waits.
  - **Beats**: fades and waits in beats of the show tempo.
  - **Audio**: each audio transient moves to the next step (the audio input is set in Settings → MIDI / Audio / BPM).
  - **Beat GO**: each Beat GO press (the **GO** in the top bar, a key, or a Touch button) moves to the next step.
- **Fade curve**: **Linear**, **S-curve**, **Exponential**, or **Logarithmic**.
- **Loops**: how many passes before the run ends. Empty loops forever.
- **End**: **Stay on the last step**, stop, or **Auto-jump**, which starts another scene when the run ends.
- **Release**: when the scene stops by itself:
  - **On next scene**: stops by itself when another scene starts.
  - **Normal**: stops when you stop it, or by Solo and its solo group.
  - **Never**: Solo, solo groups, and other scenes never stop it. Its own tile, Stop all, and Panic still do.
- **Solo group**: scenes in the same group stop each other when started. Use it for "one color at a time" banks.
- **Intensity: HTP or LTP**:
  - **HTP**: highest takes precedence among scenes of equal priority.
  - **LTP**: latest takes precedence, so this scene overrides equal-priority scenes started before it, even when its level is lower.

## How scenes combine

Every playing scene and the programmer are **merged** each frame:

1. A higher **priority** wins over a lower one.
2. Among equal priorities, intensity merges by **HTP** or **LTP** (per scene). Other values (color, position…) go to the scene started last.
3. The **programmer** in LIVE is always on top.
4. Then the **mixer** applies, then the **Grand Master**, then each fixture's dimmer curve, floor, and ceiling.

## Autopilot

**Auto** in the bank toolbar plays the scenes of the bank by itself, a new one every 16 beats. **▾** sets 4 to 64 beats, and bank order or random. The scene it started stops when the next one starts. A show always opens with Autopilot off.

## The mixer

The **Mixer** tab, on the right next to Programmer and FX, has a **strip per group**:

- A **group master** fader that scales the group's intensity.
- **Full**: latches the group at full (press again to let go).
- **Flash**: full while held, with the shutters open (it overrides the strobe).
- **B.O.**: blacks out the group.
- **Hue** and **saturation** shift: drag up or down, and double-click to reset. This shifts the color of everything playing on the group.
- **Strobe**: at a fixed rate in Hz, or in time with the BPM.

**Reset** sets every strip back to 100%, with no color shift and Full and B.O. off.

## The A/B crossfader

The mixer's header holds an **A/B crossfader**. At the left only scene A plays, at the right only scene B, and in between they blend. Pick A and B there, or right-click a scene → **Set as A** / **Set as B**.

On its own, it blends the **first step** of each scene.

### Scene morphing

With **Morph** on, the fader plays A and B **itself**, including their steps, timelines, and effects, and blends what they output. Turn it on in **Edit → Settings → General → Features → Scene morphing**, then press **Morph** next to the fader.

- You don't need to start A or B. The fader plays them itself, and they don't show as playing in the bank.
- A side plays while the fader is away from the other end, and starts from its beginning when you bring it in.
- Intensity fades between the two, and positions and colors slide from one to the other.
- A scene that ends holds its last step. On the fader it doesn't release or jump to another scene.
- Morph is saved with the show. A show saved with it on keeps it, even with the setting off.

## Masters and the top bar

| Control | What it does |
|---|---|
| **GM** | Grand Master: scales every fixture's intensity. Parked channels and raw channel edits are not affected. |
| **BO** | Blackout. |
| **FX** | FX Rate: 100% follows the BPM, and it goes from a stop up to 4×. |
| **FRZ** | FX Freeze: holds every effect where it is. |
| **GO** | Beat GO: steps the playing scenes driven by Beat GO. |
| **TAP** / **T** | Tap tempo. |
| **Panic** | Stops every scene and the crossfader, releases the programmer and raw channel edits, and turns off Highlight, test patterns, and Channel Check. |

## Tempo

The show tempo drives effects and beat-timed steps. Set where it comes from in **Edit → Settings → MIDI / Audio / BPM**:

- **Tap**: the **TAP** button or the **T** key. You can also type a BPM.
- **Audio**: beat detection on an audio input (a line in or a microphone).
- **MIDI clock**: from a DJ mixer, a DAW, or a drum machine. The settings page has a monitor showing the incoming clock.

Next: [Effects →](08-effects.md)
