# 17. OSC command reference

**API version 1.** Commands Helon understands over OSC with no mapping, for TouchOSC, Bitfocus Companion (Stream
Deck), Open Stage Control, QLab, scripts, and other consoles. The addresses below stay the same within a version: a
change that would break an existing button gets a new version, and this page says what changed.

For anything not listed here, use **Controller mapping → Map OSC**: pick a target in the console, then send any address from
your controller to link the two.

## Setting up

1. **Settings → OSC:** turn on **OSC input**. Helon listens on UDP port **7000** (you can change it).
2. Point your controller at one of the addresses shown under the port, on that port.
3. **Tools → MIDI/OSC Watcher** lists each message that arrives and what it ran. Use it to check a button.

The console window must be open: it runs the commands.

**Security.** OSC has no password. Anyone who can reach the port can play the show, so:

- Fill in **Accept from** with your controllers' addresses or a range (`192.168.1.20, 10.0.0.0/24`). Other senders are ignored.
- Set **Listen on** to the show network's card, so OSC is not heard on venue or guest Wi-Fi.
- UDP senders can fake their address, so still keep OSC on a show network you trust.
- More than 1000 messages a second are dropped.

## How values work

| You send | A button command does | A fader command does |
|---|---|---|
| no argument | press and release at once | nothing |
| `1` (or any number ≥ 0.5, or `T`) | press and hold | moves to 1 |
| `0` (or any number < 0.5, or `F`) | release | moves to 0 |
| a number 0..1 | press (≥ 0.5) or release | moves there (values outside 0..1 are clamped) |

Integers, floats, doubles, and booleans all count as numbers. Only the first number in a message is used.

A button sent as `1` stays held until `0` arrives. This matters for hold-style commands (`blackout`, scenes set to
Flash): set your controller to send 1 on press and 0 on release, the default for most of them.

## Commands

### Masters

| Address | Kind | What it does |
|---|---|---|
| `/lc/gm` | fader | Grand master, 0..1. |
| `/lc/xfade` | fader | Crossfader, 0..1. |
| `/lc/rate` | fader | FX Rate. 0 stops effects, 0.5 is normal speed, 1 is the fastest (4×). |
| `/lc/size` | fader | FX Size, 0..1. |
| `/lc/bpm` | value | Sets the tempo to this BPM (20..300, rounded to 0.1). Not 0..1. |
| `/lc/tap` | button | Tap tempo. Send one per beat. |
| `/lc/blackout` | button | No argument: blackout on / off. `1`: blackout while held, `0`: back on. |
| `/lc/freeze` | button | FX Freeze on / off. |
| `/lc/panic` | button | Panic: stop everything and clear the programmer. |

### Scenes

Scenes are found by **number** (their place in the scene list, from 1) or by **name** (any case). A name with
spaces or slashes needs URL encoding: `Big Look` → `Big%20Look`.

| Address | Kind | What it does |
|---|---|---|
| `/lc/scene/<n or name>` | button | Same as clicking the scene: toggles it, or flashes it while held, by the scene's trigger mode. |
| `/lc/scene/<n or name>/level` | fader | The scene's level, 0..1. |
| `/lc/go` | button | GO on the selected scene (next step). |
| `/lc/back` | button | Back on the selected scene (previous step). |
| `/lc/pause` | button | Pause / resume the selected scene. |
| `/lc/beatgo` | button | Beat GO: the next step of every playing scene driven by Beat GO. |
| `/lc/stopall` | button | Stop every playing scene. |

`go`, `back`, and `pause` act on the scene selected in the scene bank. With none selected, the console shows a warning
and nothing happens.

### Cue lists

Cue lists are found by **number** (their place among the cue lists only, from 1) or by **name**. These work even with
Cue lists turned off in Settings, as long as the show has one.

| Address | Kind | What it does |
|---|---|---|
| `/lc/cue/<n or name>/go` | button | GO: the next cue. A stopped list starts on its first cue. |
| `/lc/cue/<n or name>/back` | button | The cue before, at once. |
| `/lc/cue/<n or name>/pause` | button | Pause / resume the fades and the follow. |
| `/lc/cue/<n or name>/goto` | value | Go to the cue with this number (`2.5` for cue 2.5), with that cue's fade. Starts the list if it is stopped. A number with no cue does nothing (the log says so). |
| `/lc/cue/<n or name>/release` | button | Release the list, with its fade out. |

Unlike `/lc/go`, these don't depend on what is selected in the scene bank, so they are the ones to use for a show
run from Companion or QLab.

### Mixer

Groups are found by **number** (their place in the group list, from 1), by **name**, or with `all` for the master
strip.

| Address | Kind | What it does |
|---|---|---|
| `/lc/mixer/<n, name or all>/level` | fader | The group's mixer fader, 0..1. |

## Examples

```
/lc/gm 0.8            grand master to 80%
/lc/scene/3           toggle the third scene
/lc/scene/Chase/level 0.5
/lc/mixer/all/level 1
/lc/bpm 128
/lc/blackout          blackout on (send again for off)
/lc/cue/1/go          GO on the first cue list
/lc/cue/Main/goto 12  cue 12 of the cue list named Main
```

## Rules

- **The console's name may lead.** `/<name>/lc/gm` works the same as `/lc/gm`, where `<name>` is the **Remote instance name**
  in **Settings → General** (default `Helon`, any case; spaces as `%20`). A message with another name in front is
  ignored, so with two consoles on one network, `/Stage/lc/go` reaches only the one named Stage. Plain `/lc/...`
  reaches every console that hears it.
- **Mappings come first.** If Map OSC linked an address to something, that mapping runs and the built-in command for
  the same address does not.
- **Unknown addresses do nothing.** A scene number or name that doesn't exist is ignored; the Watcher shows the
  message and that nothing ran.
- **Bundles work.** Every message in a bundle runs, nested bundles too. Time tags are ignored: messages run when they
  arrive.

## Feedback

Built-in commands send nothing back. To light buttons and move motor faders on your controller, use Map OSC: each
mapping can send feedback to **Settings → OSC → OSC output** (default: broadcast, port 7001). Buttons get `1` / `0`
for lit / unlit, and faders get their position 0..1. Each is sent when it changes.

## Changes

- **Version 1** (December 2026): first published version.
  - Added later in version 1: the `/lc/cue/...` commands. No address changed, so existing buttons still work.

Next: [Troubleshooting and FAQ →](18-troubleshooting.md)
