# 7. Scenes and playback

## The scene bank

Scenes sit as tiles in the **scene bank** at the top of **Control**. **Click a tile to play it**, and click it again to stop it (in the default Toggle mode). A playing tile is lit, a strip along its top shows the colors its lights have now, and a bar shows its level.

![The scene bank with three scenes playing](../docs/images/hero.png)

Above the tiles are the **bank tabs** (see [Banks](#banks)), with a **▾** at the end for the bank menu. Under the tabs, the bank toolbar has:

- The **transport** for the selected scene: pause, previous step, and next step (Go). Next step also starts a stopped scene.
- **Auto**, the Autopilot (see below).
- **+**: record the programmer as a new Static scene. It asks for a name, and Enter saves.
- **Filter scenes**: type to show only matching scenes. **Enter** fires the first match, and **Esc** clears the filter.
- **Stop all**: stops every running scene at once, with no fades.

In **Simple** controls (the start on a new computer), all of this sits in one row with the bank tabs. **+** is **+ New scene**, which saves the look you set, and its **▾** has every other kind of scene. **⋯** holds the Autopilot settings, the bank menu, and **Scenes in their own window**. The filter box shows when a bank has 13 or more scenes. **View → Full controls** shows everything.

Hover over a tile to see what it is. **Right-click** a tile, or click the **…** in its corner, for everything you can do with it.

### Working with tiles

| Key or action | What it does |
|---|---|
| Click | Play or stop (per the trigger mode) |
| Right-click, or **…** on the tile | The scene menu |
| **Del** | Delete the selected scene (Undo brings it back) |
| **F2** or **Ctrl+R** | Rename |
| **Ctrl+D** | Duplicate |
| **Ctrl+E** | Edit (opens the programmer in EDIT, or the timeline or cue list editor) |
| **Ctrl+B** | Edit blind |
| **Ctrl+C / Ctrl+V** | Copy and paste a scene |
| **Esc** | Unselect the scene (a click on the empty space between tiles does too) |
| **Alt+click** | Add the tile to the current Touch page |
| Drag the **⠿** grip | Reorder, or drop on another bank's tab to move it there (hold Ctrl to also keep it here) |

The scene menu also has **Lights…** (pick which lights the scene uses), **Record (replace)**, **Merge into scene**, **Load into programmer**, a row of colors, **Solo group**, **Trigger**, **Crossfader**, **Move to bank**, **Also on bank**, **Add level fader to Touch view**, **Create Super Scene**, and **Export to Steps**.

### How scenes play together

Scenes **stack**: a second scene plays on top of the first, so a red scene and a flashing scene give red, flashing lights. That is the default.

If you would rather have **one look at a time**, turn on **Edit → Settings → General → Scenes → New scenes: one look at a time**. Each new scene is then **Solo**, so starting it stops the one playing. Scenes you already made keep how they play, and you can change any scene's trigger later. The welcome guide asks you this the first time.

**Split scene tiles** (in the same place) changes the click: the left part of a tile plays it, and the right part only selects it, so you can look at its settings without changing the lights.

### Banks

A show can have many **banks**, like pages of scenes. Each bank is a **colored tab** above the tiles.

- Click a tab to show that bank. **+** at the end of the tabs makes a new bank, in the next color.
- **Right-click a tab** to rename it, pick its color, **Give its scenes this color**, **Move left** or **Move right**, or delete it.
- A scene made on a bank takes the bank's color.
- Drag a tile onto a tab to move it to that bank (hold Ctrl to also keep it where it is).
- A scene can sit on more than one bank. **Move to bank** and **Also on bank** are in its right-click menu.
- Deleting a bank deletes the scenes that are only on that bank (Undo brings them back).
- Banks can be switched from a key or a MIDI pad (see [Controllers and remotes](12-controllers-and-remotes.md)).

The **▾** at the end of the tabs (**⋯** in Simple controls) opens the bank menu:

- **One bank at a time** (tabs) or **All banks side by side** (a column for every bank). Each column has its own pause, previous step, next step, and **+**, and tiles drag between columns. A column's transport works on its selected scene, or else on its scene that started last.
- **Tile size**: Small, Medium, or Large.
- **New bank…**, and the same edits as the tab's right-click menu for the bank shown.

**Tools → Make starter show** (or **Make starter show** on an empty bank; in a show with no lights, the bank has **Add lights** instead) builds a **Starter** bank of washes, chases, and moves from your patch, and a **Starter** Touch page with a button for each. It is one step to undo. See [the starter show](02-first-show.md#shortcut-the-starter-show).

## Kinds of scene

**+** makes a Static scene. The **New scene** column on the right of the bank makes the other kinds (in Simple controls, they are in **+ New scene ▾**). The effect buttons use the selected fixtures, or the group tab you clicked last.

| Kind | What it is |
|---|---|
| **Static** | One look. Made with **+** from the programmer. |
| **Steps** | Looks played in order, with fades and waits, and Go / Back / Pause. With nothing in the programmer it starts with one empty step and opens it for editing. |
| **Super Scene** | A timeline that fires other scenes. It starts with the scenes playing now. See [Timeline](10-timeline-and-timecode.md). |
| **Cue List** | A tracking cue list for theater-style shows. Off by default. See [Cue lists](11-cue-lists.md). |
| **Color FX, Chaser FX, Move FX, Value FX, Curve FX** | A scene that runs one effect across the selected fixtures, in pick order. See [Effects](08-effects.md). |
| **Pixel map / Color pixel map** | Pixel effects or video across matrices and strips. See [Pixel mapping and video](09-pixel-mapping-and-video.md). |

Any scene can also carry an **FX rack**: effects that run on top of its look.

### Steps scenes

Select a Steps scene to see its steps as numbered buttons in the settings bar.

- Click a step number to pick it. **+** after the numbers adds the programmer as a new last step. **Add as next step** in the scene's right-click menu does the same.
- Each step has a **Fade** (the crossfade into it) and a **Wait** (how long before the next step follows). An empty wait means the step waits for **Go**.
- **◀** and **▶** move the picked step earlier or later, and **✕** deletes it.
- Times are in **seconds**, or in **beats** of the show tempo (1/4, 1/3, 1/2, 1, 2, 4…), so steps change on the beat (see Drive below).
- **Scrub** moves through the steps by hand. The scene pauses there, and Pause or Go carries on.
- **Export to Steps** (right-click menu) turns a Static scene into a Steps scene.

## The settings bar

Select a tile to see its settings under the bank:

- **Trigger mode**, which sets how the tile responds to a press:
  - **Toggle**: press to start, press again to stop.
  - **Flash**: on only while held, at full with no fade.
  - **Solo**: starts this scene and stops every other one.
  - **Swop**: while held, this scene is on and every other scene's intensity is muted.
- **In** and **Out**: the fade in and fade out times, in seconds.
- **Priority**: higher wins over lower scenes, and equal priorities merge. The programmer is always on top.
- **Dim**: scales the scene's intensity.
- **Speed**: 0.1× to 10×. Scales fades, waits, and the scene's effects.
- **Phase** and **Size**, for scenes with effects:
  - **Phase**: how far the effects spread across the fixtures, from 0° (all together) to 360° (one full cycle). **FX** means each effect's own spread.
  - **Size**: 0–200%. Scales every effect in the scene.
- The effects in its FX rack, each with an on/off box, its **Beats**, **Edit…**, and **✕** to remove it.

Double-click a knob to reset it.

In **Simple** controls, In, Out, Priority, Phase, and Size are inside **Timing & playback ▾** instead of on the bar.

### Playback options

**Playback ▾** holds the rest. A Steps scene shows every option. Other scenes show only Fade curve, Release, Solo group, and Intensity.

- **Order**: **Forward**, **Reverse**, or **Bounce**.
- **Drive**, which sets what moves the scene to its next step:
  - **Time**: fades and waits in seconds.
  - **Beats**: fades and waits in beats of the show tempo.
  - **Audio**: each audio transient moves to the next step (the audio input is set in **Settings → MIDI / Audio / BPM**).
  - **Beat GO**: each Beat GO press (**Beat GO** in the top bar, a key, or a Touch button) moves to the next step.
- **Fade curve**: **Linear**, **S-curve**, **Exponential**, or **Logarithmic**.
- **Loop**: turn **Loop** on to play the steps again from the start. **Times** sets how many passes before the run ends. Empty loops forever.
- **At the end**: **Hold** stays on the last step, and **Release** stops the scene with its fade out. **Then start** (Auto-jump) starts another scene when the run ends.
- **Release**: when the scene stops by itself:
  - **Normal**: stops when you stop it, or by Solo and its solo group.
  - **On next scene**: stops by itself when another scene starts.
  - **Never**: Solo, solo groups, and other scenes never stop it. Its own tile, Stop all, and Panic still do.
- **Solo group**: scenes in the same group (1 to 16) stop each other when started. Use it for "one color at a time" banks. A tile in a group shows **G** and its number.
- **Intensity: HTP or LTP**:
  - **HTP**: highest takes precedence among scenes of equal priority.
  - **LTP**: latest takes precedence, so this scene overrides equal-priority scenes started before it, even when its level is lower.

## How scenes combine

Every playing scene and the programmer are **merged** each frame:

1. A higher **priority** wins over a lower one.
2. Among equal priorities, intensity merges by **HTP** or **LTP** (per scene). Other values (color, position…) go to the scene started last.
3. The **programmer** in LIVE is always on top. While it holds a light, scenes can't change that light.
4. Then the **mixer** applies, then the **Grand Master**, then each fixture's dimmer curve, floor, and ceiling.

## Autopilot

**Auto** in the bank toolbar plays the scenes of the bank shown by itself, a new one every 16 beats. The **▾** beside it sets 4 to 64 beats, and **In bank order** or **Random**. The scene it started stops when the next one starts. A show always opens with Autopilot off.

## The mixer

The **Mixer** tab, on the right next to Programmer and FX, has a **strip for All and one for each group**:

![The Mixer tab with Color and strobe folded out](../docs/images/mixer.png)

- A **group master** fader that scales the group's intensity.
- **Full**: latches the group at full (press again to let go).
- **Flash**: full while held, with the shutters open (it overrides the strobe).
- **Blackout**: blacks out the group.

**▸ Color and strobe** in the Mixer header folds out more controls on every strip:

- **Hue** and **Sat** knobs: drag up or down, and double-click to reset. This shifts the color of everything playing on the group.
- **Strobe**: in time with the BPM, or at a fixed rate in Hz.

While they are folded away, a strip with a color shift still shows its color, and a strip with its strobe on still shows its Strobe button.

**Reset** sets every strip back to 100%, with no color shift and Full and Blackout off.

## The A/B crossfader

The mixer's header holds an **A/B crossfader**. At the left only scene A plays, at the right only scene B, and in between they blend. Pick A and B there, or right-click a scene → **Crossfader** → **Set as A** / **Set as B**.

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
| **Grand Master** | Scales every fixture's intensity. Parked channels and raw channel edits are not affected. At 0%, a **Grand Master at 0%** pill shows in the status bar; click it for **Set to 100%**. |
| **Blackout** | Takes every light to zero. Tap to switch it on or off, or hold it for a blackout only while held. While it is on, the button is solid red and a **Blackout on** pill in the status bar turns it off. |
| **FX** | Opens **FX speed** (100% follows the BPM, from a stop up to 4×, with quick multiplier buttons), **Size** (how far every effect swings), and **Align FX to the beat**. |
| **Freeze** | Holds every effect where it is, until you press it again. |
| **Beat GO** | Steps the playing scenes driven by Beat GO. |
| **TAP** / **T** | Tap tempo. |
| **Panic** | Stops every scene and the crossfader, releases the programmer and raw channel edits, and turns off Highlight, test patterns, and Channel Check. **Restore programmer**, on its message and in the Edit menu, brings the programmer's look back (not the scenes). |

Older versions called these GM, BO, Rate, FRZ, and GO. Their tooltips still use the old names.

In **Simple** controls, **Performance ▾** holds Freeze, FX speed and size, Beat GO, and Listen to music.

## Tempo

The show tempo drives effects and beat-timed steps. Set where it comes from in **Edit → Settings → MIDI / Audio / BPM**. **Listen to music**, beside **TAP**, opens that page.

- **Tap**: the **TAP** button or the **T** key. **Tap the tempo with the T key**, on the same page, turns the key off. You can also type a BPM.
- **Audio**: beat detection on an audio input (a line in or a microphone).
- **MIDI clock**: from a DJ mixer, a DAW, or a drum machine. The settings page has a monitor showing the incoming clock.

Next: [Effects →](08-effects.md)
