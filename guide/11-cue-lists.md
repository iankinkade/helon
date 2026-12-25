# 11. Cue lists

A **cue list** is a numbered list of looks played one by one with **GO**, the way theater consoles work. Each cue stores **only what it changes**. Everything else **tracks** on from the cues before it.

Cue lists are off at first. Turn them on in **Edit → Settings → General → Features → Cue lists**. Shows that already hold cue lists still open and play them with the setting off.

## Making a cue list

1. Set the first look in the programmer.
2. Press **Cue List** in the bank's **New scene** column (in Simple controls, it is under the **▾** beside **+ New scene**). Give it a name and press **Create**. Cue 1 is the programmer. With nothing in the programmer, cue 1 starts empty.
3. The cue list editor opens. It shows the cues as a table, in place of the layout. **Layout** goes back.

![The cue list editor with four cues, and cue 2 playing](../docs/images/cue-list.png)

The cue list's tile sits in the bank like any scene, and many cue lists can play at once. To open the editor again, select the tile and press **Edit cues** (or **Ctrl+E**, right-click → **Open cue list**, or **Cues** above the 2D layout). The menu at the top of the editor switches between cue lists.

## Playing

| Button | What it does |
|---|---|
| **GO** | Plays the next cue. A stopped list starts on its first cue. |
| **Back** | Jumps to the cue before, at once. |
| **Pause** | Holds the fades and the wait. Press again to carry on. |
| **Release** | Fades the list out. |

**Double-click** a row to go straight to that cue. The cue playing shows next to the buttons, and on the cue list's tile.

## Tracking

A cue stores only what it changes. If cue 1 sets the pars blue and cue 2 only moves the heads, the pars **stay blue** in cue 2. The **Changes** column shows how many values each cue sets. "Tracks only" means it changes nothing.

### Recording cues

- **Record cue** stores the programmer as a **new cue** after the selected one. It keeps only what differs from the look at that point. The button shows the number the new cue gets, such as **Record cue 3**.
- The programmer keeps the look after you record a cue, because the next cue builds on it.
- **Update cue** adds the programmer's changes to the **selected** cue (for example **Update cue 2**).
- **Cue only** (the box next to them): the values you record go back to what they were in the next cue, so the change stays in this one cue. Use it for a one-off moment, like a flash of red, without changing the cues after it.

You can also record without the editor: right-click the cue list's tile → **Record next cue** or **Update current cue**.

### Numbers

Cue numbers go up the list. Type a number in the **Cue** column to change one. The **Name** column gives a cue a name. A **point cue** like **2.5** goes between 2 and 3, so you can add a cue without renumbering.

### Changing cues

- **Edit** on a row loads that cue's changes into the programmer to work on them. Press it again to stop.
- **✕** on a row deletes the cue. **Deleting a cue** keeps the look of the cues after it: what it changed carries into the next cue.

### Releasing values

**Release…** on a row lets that cue stop tracking values. They go back to what is under the cue list: another scene, the programmer, or the light's default.

- Pick a light and **All values** or single values, or **Release the selected lights** for the lights selected on the layout.
- A released intensity fades out with the cue's **Down** time. Other released values, such as a pan, hold until the Up fade ends, and then let go.
- A later cue that sets the value brings it back.
- The **Changes** column counts released values in amber.
- **Cue only** on a value that no cue set before releases it in the next cue (an intensity goes to 0 instead).

## Times

| Column | Meaning |
|---|---|
| **Up** | The fade time for intensities going up, and for every other value (color, position…). |
| **Down** | The fade time for intensities going down. Empty means the same as Up. |
| **Delay** | Waits this many seconds after GO before the fade up starts. |
| **Delay down** | The same for the fade down. Empty means the same as Delay. |

The cues fade with the cue list's **fade curve** (**Playback ▾** in its settings bar, or **Timing & playback ▾** in Simple controls).

## Follow and hang

The **Next** column says what starts the next cue:

- **GO**: the list waits for you.
- **Follow**: the next cue starts **Wait** seconds after this cue's fades end.
- **Hang**: the next cue starts **Wait** seconds after this cue's GO, even while it is still fading.

Chain follows to build a sequence that runs on its own after one GO.

## Controlling a cue list from outside

- In any **Controller mapping** mode (Map Keyboard, Map MIDI, and so on), click **GO**, **Back**, or **Pause** in the cue list editor, then press the key, pad, or button. That control then runs **that** cue list, whatever is selected in the bank. The bank's own transport buttons act on the scene selected in the bank instead.
- In the action menus (**Choose action…** in Map Keyboard, **Button action…** in Map MIDI, OSC, or DMX, and a Touch button's action), **Cue list** lists each cue list with GO, Back, and Pause. A mapped GO lights while its cue list plays.
- OSC controllers can use `/lc/cue/<n or name>/go`, `/back`, `/pause`, `/release`, and `/goto <cue number>` with no mapping. See the [OSC command reference](17-osc-reference.md).

## Printing a cue sheet

**File → Export** makes a paper or spreadsheet copy of every cue list, for the crew:

- **Cue sheet (CSV)…** saves every cue of every cue list as a spreadsheet: the cue list, cue number, name, Up, Down, Delay, Delay down, Wait (follow or hang), and how many lights the cue changes. It opens in Excel, LibreOffice, and Google Sheets.
- **Print cue sheet…** opens the print dialog. To get a PDF, pick **Microsoft Print to PDF** on Windows, or **PDF → Save as PDF** on a Mac.

Both are grayed out when the show has no cue lists.

Next: [Controllers and remotes →](12-controllers-and-remotes.md)
