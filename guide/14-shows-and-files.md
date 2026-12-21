# 14. Shows, files, and safety

## Show files

A show is **one `.lshow` file**. It holds the patch, the groups and layouts, presets, scenes, banks, effects, Touch pages, mappings, the stage, and the timelines. It also carries a copy of every fixture profile the show uses, so it opens on another computer with nothing missing.

| Action | Menu | Keys |
|---|---|---|
| New show | File → New | Ctrl+N |
| Open | File → Open… | Ctrl+O |
| Open a recent show | File → Open Recent | |
| Save | File → Save | Ctrl+S |
| Save as | File → Save As… | Ctrl+Shift+S |
| Import from another show | File → Import… | |

Double-clicking a `.lshow` file opens it in Helon. When you open a show while the current one has unsaved changes, Helon asks to save them first.

**File → Import…** brings scenes (with the presets they use) from another show into this one.

**Settings → General → Startup → Load the last show file** reopens the last show at launch. With it off, Helon starts with a new, empty show, and your output settings are kept. A show with unsaved changes always comes back.

## Linked files

**Songs**, **video files**, and **3D models** are **linked by path, not copied** into the show, because they can be large.

- **Keep them next to the show file**, or in a folder beside it. Helon saves their paths relative to the show, so you can move or copy the whole folder to another computer.
- If one moves, **Relink…** where it is used finds it again.
- **File → Check for missing files** lists missing linked files and the profiles that are not in your library.

## Safety nets

### Recovery copy

While you work, Helon keeps a **recovery copy** of the show. If the app or the computer crashes, the next launch brings your work back, unsaved changes included.

### Backups

Every time you save over a show, the version already on disk is first copied to a **Backups** folder next to the show file, named with the date and time. The newest **10** backups of each show are kept.

### Undo and history

- **Edit → Undo** (Ctrl+Z) and **Redo** (Ctrl+Y or Ctrl+Shift+Z) are named after the change they undo.
- **Edit → History…** (Ctrl+H) lists every step. Click a step to go back to just before it, or forward again. Everything stays undoable.

### Lock

**Edit → Lock** (Ctrl+L) stops edits during a show: no moving fixtures, recording, deleting, or changing groups. Scenes still play, and every controller still works. **Ctrl+L** again unlocks. There is no PIN.

### The engine keeps running

Output runs in its own engine process. If a window crashes, it reloads, and the lights don't stop. If the engine itself crashes, Helon restarts it and restores the show. If the engine keeps crashing, Helon stops trying and tells you.

## Crash reports

If the engine, a window or the app hits an error, Helon asks whether to **save a crash report**.

- Reports **stay on this computer**. They hold the error, where it happened, and the app version, with no show, patch, or personal files.
- **Help → Crash reports** lists them to **copy**, **email**, or delete. Nothing is sent unless you send it yourself.
- **Settings → General → Crash reports** can save them without asking, or never.

## Where Helon keeps things

| What | Where |
|---|---|
| Your shows | Wherever you save them |
| Backups | A `Backups` folder next to each show |
| Settings, your fixture library, logs, crash reports, the recovery copy | `%APPDATA%\Helon` |

Next: [Settings →](15-settings.md)
