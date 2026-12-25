# 14. Shows, files, and safety

## Show files

A show is **one `.lshow` file**. It holds the patch, the groups and layouts, presets, scenes, banks, effects, Touch pages, mappings, the stage, and the timelines. It also carries a copy of every fixture profile the show uses, so it opens on another computer with nothing missing.

The **☰** menu (top left) holds the **File** menu:

| Action | Menu | Keys |
|---|---|---|
| New show (opens on Setup → Patch) | File → New | Ctrl+N |
| Open | File → Open… | Ctrl+O |
| Open a recent show | File → Open Recent | |
| Add the lights of another show | File → Import patch… | |
| Add the scenes of another show | File → Import Scenes… | |
| Patch or cue sheet | File → Export | |
| Save | File → Save | Ctrl+S |
| Save as | File → Save As… | Ctrl+Shift+S |
| Open the show's folder | File → Show in folder | |

Double-clicking a `.lshow` file opens it in Helon. When you open a show while the current one has unsaved changes, Helon asks to save them first. It also asks before it quits, or opens a show from Explorer or Finder, **while scenes play**, even when everything is saved.

> **Check the output after you open someone else's show.** A show file carries its Art-Net and sACN settings (addresses, transmit modes, and priority), and opening it uses them. Your USB interfaces stay as they are. Look at **Setup → Output** before you go live.

**File → Open Recent → Clear recent** empties the recent list.

If a show was saved by a **newer version** of Helon, a message says so when you open it. Update Helon, or save under another name, so nothing newer is lost.

Show files over 256 MB are refused. No real show comes near that size.

### Importing from another show

- **File → Import patch…** adds the lights of another show. A light is added only where its fixture number (FID) and its addresses are free here. The profiles it needs come along.
- **File → Import Scenes…** brings the scenes of another show, with the presets they use, onto a new bank. Each scene is matched to your lights by FID. Lights with no matching FID here are left out.

Both are one Undo step.

### Patch and cue sheets

**File → Export** makes paper and spreadsheet copies of the show, for the crew.

- **Patch sheet (CSV)…** saves every patched light as a spreadsheet: FID, name, maker, model, mode, channels, universe, start address, last channel, and groups.
- **Cue sheet (CSV)…** saves every cue of every cue list: number, name, timings, and how many lights each cue changes.
- **Print patch sheet…** and **Print cue sheet…** open the print dialog. To make a PDF, pick **Microsoft Print to PDF** on Windows, or **PDF → Save as PDF** on a Mac.
- The patch items are grayed out when no lights are patched, and the cue items when the show has no cue lists.

CSV files open in Excel, LibreOffice, and Google Sheets.

### Startup

**Settings → General → Startup → Load the last show file** reopens the last show at launch. With it off, Helon starts with a new, empty show, and your output settings are kept. A show with unsaved changes always comes back.

## Linked files

**Songs**, **video files**, and **3D models** are **linked by path, not copied** into the show, because they can be large.

- **Keep them next to the show file**, or in a folder beside it. Helon saves their paths relative to the show, so you can move or copy the whole folder to another computer.
- If one moves, it is marked where it is used. **Relink** there picks the file again.

**File → Check for missing files** lists the **fixture profiles** the show uses that are missing from your library or differ from it. **Add to library** saves the show's copy into your library; **Use library version** uses yours instead.

## Safety nets

### Recovery copy

While you work, Helon keeps a **recovery copy** of the show. If the app or the computer crashes, the next launch brings your work back, unsaved changes included.

### Backups

Every time you save over a show, the version already on disk is first copied to a **Backups** folder next to the show file, named with the date and time. The newest **10** backups of each show are kept.

### Undo and history

- **Edit → Undo** (Ctrl+Z) and **Redo** (Ctrl+Y or Ctrl+Shift+Z) are named after the change they undo.
- **Edit → History…** (Ctrl+H) lists every step. Click a step to go back to just before it, or forward again. Everything stays undoable.

### Lock

**Edit → Lock** (Ctrl+L) stops edits during a show: no moving fixtures, recording, deleting, or changing groups. Scenes still play, and every controller still works. **Ctrl+L** again unlocks. Lock stops accidental changes; it is not a password, and anyone can unlock it.

While locked, **File → New**, **Open…**, and the imports are grayed out, and Setup is closed. **Save** still works. **Edit → Unlock…** (or Ctrl+L) asks before it unlocks.

### The engine keeps running

Output runs in its own engine process. If a window crashes, it reloads, and the lights don't stop. If the engine itself crashes, or stops answering for about 5 seconds, Helon restarts it and restores the show. Scenes, cues, fades, timelines, scene faders, and the beat carry on from where they were. If the engine keeps crashing, Helon stops trying and tells you.

## Crash reports

If the engine, a window or the app hits an error, Helon asks whether to **save a crash report**.

- Reports **stay on this computer**. They hold the error, where it happened, and the app version, with no show, patch, or personal files.
- **Help → Crash reports…** lists them. **Copy** or **Email…** one, or delete it with **✕**. **Open folder** shows where they are. Nothing is sent unless you send it yourself.
- **Settings → General → Crash reports** can save them without asking, or never.

## Where Helon keeps things

| What | Where |
|---|---|
| Your shows | Wherever you save them |
| Backups | A `Backups` folder next to each show |
| Settings, your fixture library (`fixtures`), logs (`logs`), crash reports, the recovery copy | Windows: `%APPDATA%\Helon`<br>Mac: `~/Library/Application Support/Helon` |

Next: [Settings →](15-settings.md)
