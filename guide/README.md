# Helon user guide

This guide is for anyone who runs lights with Helon. That includes a band's lighting tech busking a gig, a theater operator running cues, and someone setting up a club install. It starts from installing the app and builds up to timelines, cue lists, and remote control. You can read it in order, or jump to the chapter you need.

![Helon's Control workspace with the 3D visualizer](../docs/images/hero.png)

The guide matches Helon **1.5.1**, on Windows and macOS. It names the Windows keys. On a Mac, see [Keys on a Mac](16-keyboard-shortcuts.md#keys-on-a-mac).

## Start here

1. [Getting started](01-getting-started.md): install, update, the demo show, and a tour of the window
2. [Your first show](02-first-show.md): patch, program, and play a look in about 15 minutes
3. [Output and hardware](03-output-and-hardware.md): Art-Net, sACN, USB DMX interfaces, RDM, and the output alert

## Building the rig

4. [Fixtures and the patch](04-fixtures-and-patch.md): profiles, importing, the online library, patching, and pixel fixtures
5. [Groups and layouts](05-groups-and-layouts.md): groups, smart groups, and the 2D layout

## Making looks

6. [The programmer](06-programmer.md): selecting fixtures, every attribute page, fans, the Shape page, Highlight, and Blind
7. [Scenes and playback](07-scenes-and-playback.md): the scene bank, scene kinds, trigger modes, priorities, the mixer, masters, the A/B crossfader, and morphing
8. [Effects](08-effects.md): Color, Chaser, Move, Value, and Curve FX, spread and phase, moving between points, and FX racks
9. [Pixel mapping and video](09-pixel-mapping-and-video.md): pixel effects on matrices and strips, and playing video files or a live screen

## Running the show

10. [Timeline and timecode](10-timeline-and-timecode.md): Super scenes, audio tracks, automation, and MTC and LTC
11. [Cue lists](11-cue-lists.md): tracking cues, timing, and follow and hang
12. [Controllers and remotes](12-controllers-and-remotes.md): keyboard, MIDI, Touch pages, operator view, the phone remote, OSC, DMX input, audio levels, and clock triggers
13. [The visualizer](13-visualizer.md): 2D and 3D views and the stage builder

## Reference

14. [Shows, files, and safety](14-shows-and-files.md): saving, recovery, backups, linked files, undo, and lock
15. [Settings](15-settings.md): every Settings page
16. [Keyboard shortcuts](16-keyboard-shortcuts.md)
17. [OSC command reference](17-osc-reference.md)
18. [Troubleshooting and FAQ](18-troubleshooting.md)

## How-to guides

19. [WLED LED strips](19-wled.md): play WLED strips and matrices over sACN or Art-Net
20. [A backup computer](20-backup-computer.md): a second computer that takes over with sACN priority
21. [OBS and Twitch](21-obs-and-twitch.md): lights that follow your stream, and safe chat rewards

## Words used in this guide

| Word | Meaning |
|---|---|
| **Fixture** | One light: a par, a moving head, an LED bar. |
| **Profile** | The description of a fixture model: its modes and what each DMX channel does. |
| **Universe** | 512 DMX channels. A big rig uses many universes. |
| **Patch** | Which fixture sits at which universe and address. |
| **Programmer** | Where you set values on selected fixtures before you record them. |
| **Scene** | A recorded look, a sequence of steps, a timeline, or a cue list that you play from the scene bank. |
| **FID** | Fixture ID: the number you use to refer to a fixture. |
| **HTP / LTP** | Highest takes precedence / latest takes precedence: how two scenes that set the same value combine. |
