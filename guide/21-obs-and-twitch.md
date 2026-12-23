# 21. OBS and Twitch

Helon can follow your stream. When you switch scenes in OBS, the lights can change with it, and viewers can pick a look with Twitch channel points. Both work through **OSC**: a small network message that says "do this". This chapter shows how to set it up, and how to keep chat from taking over your lights.

You need:

- Helon and OBS Studio, best on the **same computer**.
- A tool that sends OSC when something happens in OBS or on Twitch. This chapter uses the free **Advanced Scene Switcher** plugin for OBS, which can do both. Other tools are listed at the end.

## Step 1: Turn on OSC in Helon

1. Open **Edit → Settings → OSC**.
2. Under **OSC input**, tick **Receive OSC**.
3. Leave **Incoming port** at **7000** unless another program already uses it.
4. Check for the green **Listening on UDP 7000**.
5. In **Accept from**, type `127.0.0.1`. This means "only programs on this computer". If OBS runs on another computer, type that computer's address instead (for example `192.168.1.30`).

**Why step 5 matters.** OSC has no password. With **Accept from** empty, anyone who can reach this computer can play your show. Keep OSC on this computer or a network you trust, and:

- **Never** forward port 7000 on your router, or open it to the internet in any other way.
- If Windows asks whether Helon may use the network, allow **Private** networks only.

The console window must be open while you stream: it runs the commands. See the [OSC command reference](17-osc-reference.md) for every address and for the other security settings, like **Listen on**.

## Step 2: Make the looks in Helon

Make one scene for each look you want the stream to call up, for example **Intro**, **Gameplay**, **Chatting**, and **BRB**.

- **Give them one-word names**, with no spaces or slashes. OSC finds scenes by name, and a name like `Big Look` would have to be sent as `Big%20Look`.
- Set each one's **Trigger mode** to **Solo** in the settings bar (see [Scenes and playback](07-scenes-and-playback.md#the-settings-bar)). Then starting one look stops the one before, just like OBS scenes.

The OSC address that plays a scene is:

```
/lc/scene/<name>
```

So `/lc/scene/Gameplay` plays the scene named Gameplay. Names are not case sensitive. It works the same as clicking the tile, so sending it to a scene that is **already on** turns it **off** (in Toggle and Solo mode). The setup below sends it only when the OBS scene changes, so that does not happen.

**Test it first.** Open **Tools → MIDI/OSC Watcher** in Helon. Each message that arrives shows there with what it ran. If a message arrives but nothing ran, check the scene name.

## Step 3: OBS scene changes the lights

Install **Advanced Scene Switcher** from the OBS forums (obsproject.com, under Resources), then restart OBS. Open it from the OBS **Tools** menu.

Make one macro for each OBS scene:

1. On the **Macro** tab, click **+** (**Add new macro**) and name it, for example `Lights Gameplay`.
2. Add a condition: pick **Scene**, then **Current scene is**, then your OBS scene (for example `Gameplay`).
3. Set **Perform actions:** to **only when result changes**. This sends the message once when you switch to the scene, not over and over.
4. Add an action: pick **Open Sound Control**.
   - **Protocol:** UDP
   - **Address:** `127.0.0.1` (or the Helon computer's address)
   - **Port:** `7000`
   - **Message:** `/lc/scene/Gameplay`, with no arguments
5. Switch to the Gameplay scene in OBS. The lights should change, and the message shows in Helon's **MIDI/OSC Watcher**.

Repeat for each OBS scene that should change the lights. An OBS scene with no macro leaves the lights as they are.

### Other useful messages

All of these are in the [OSC command reference](17-osc-reference.md):

| Message | What it does |
|---|---|
| `/lc/scene/BRB` | plays the scene named BRB |
| `/lc/stopall` | stops every scene, for example when the stream ends |
| `/lc/gm` with a float `0.5` | Grand Master to 50% |
| `/lc/cue/Stream/goto` with a float `3` | goes to cue 3 of the cue list named Stream |

**A steadier option: a cue list.** If you'd rather not think about scenes toggling, put each look in one [cue list](11-cue-lists.md) as a numbered cue, and send `/lc/cue/<list name>/goto` with the cue's number. Going to a cue that is already playing just plays it again. It never turns the lights off.

## Step 4: Twitch chat picks a look

Viewers love changing the lights. But **chat should only ever choose from a short list you made**, never send its own commands.

### The safe pattern

1. Make **two to five** "chat looks" in Helon, for example `Party`, `Chill`, and `Spooky`, set to **Solo**.
2. On Twitch, make one **custom channel points reward** per look, for example "Party lights". In the reward's settings, turn on a **cooldown** (a few minutes is good) and, if you like, a limit per stream or per viewer.
3. In Advanced Scene Switcher, make one macro per reward:
   - Condition: **Twitch**, then **Points reward redeemed**, then pick the reward. Connect your Twitch account when the plugin asks.
   - Action: **Open Sound Control**, the same as above, with the message `/lc/scene/Party`.
4. Redeem the reward from a second account to test it.

The chat look stays on until you change scenes in OBS, or play another look. To make it end by itself, make the chat look a **Steps** scene and in **Playback ▾** turn **Loop** on with **Times** set to `1` and **At the end** set to **Release**, or use **Then start** to go back to your main look. See [Scenes and playback](07-scenes-and-playback.md#playback-options).

### Security rules for chat

- **Never pass chat text into an OSC message.** A setup like "`!lights <anything>` sends `/lc/scene/<anything>`" lets chat play any scene in your show, including blackout or strobe looks you made for something else. Each reward or command should send **one fixed message** that you typed.
- **Never let chat reach** `/lc/blackout`, `/lc/panic`, `/lc/stopall`, `/lc/gm`, `/lc/bpm`, or `/lc/rate`. These change the whole show.
- **Use cooldowns.** Twitch reward cooldowns stop a group of viewers from flicking your lights every second. If you use chat commands instead of rewards, set a cooldown in your bot too.
- **No strobe or fast flashing in chat looks.** Fast flashes can cause seizures in people with photosensitive epilepsy, both in the room and watching the stream. Keep chat looks slow: no **Strobe**, no fast chases, and nothing that flashes more than about three times a second.
- **Keep Helon's OSC port off the internet.** The bot and Helon talk on your own computer. Twitch never connects to Helon directly.
- **Keep a way out.** Know where **BO** (blackout) and **Panic** are, or map them to a key ([Controllers and remotes](12-controllers-and-remotes.md#keyboard)). You can also pause or turn off the reward on Twitch at any time.

## Other tools

Any tool that can send an OSC message over UDP works. Point it at the Helon computer's address, port **7000**, and send the messages from the [OSC command reference](17-osc-reference.md).

- **Bitfocus Companion** (Stream Deck): it can control OBS through its **OBS Studio** connection, and send OSC with a **Generic OSC** connection. A Stream Deck button can then change the OBS scene and the lights together.
- **Chat bots** like Streamer.bot can react to channel point rewards and chat commands. Check that your bot can send OSC itself, or send through a tool that can. The safe pattern above still applies: one fixed message per reward.
- **OBS scripts and other OSC plugins.** Several exist on the OBS forums. Look for one that sends a fixed OSC address when a scene or source becomes active.

## Troubleshooting

**Nothing shows in the MIDI/OSC Watcher.**

- Is **Receive OSC** ticked, and does it say **Listening on UDP 7000**? If it shows an error, another program has the port. Pick another port in Helon and in your tool.
- Is the tool sending to the right **address** and **port**, over **UDP**?
- Is the sender in **Accept from**? If OBS is on another computer, its address must be in the list, not `127.0.0.1`.
- On two computers, check that the Windows network is **Private**, and that the firewall allows Helon ([The firewall blocks discovery](18-troubleshooting.md#the-firewall-blocks-discovery)).

**The message shows, but nothing ran.**

- The scene name must match one in your show. Check for spaces (send them as `%20`) and typos.
- If Map OSC linked the same address to something else, that mapping runs instead.

**The lights turn off when I switch to an OBS scene.**

- The message was sent twice, so the scene toggled off. Set **Perform actions:** to **only when result changes**, and give each OBS scene its own Helon scene. Or use a cue list and `goto` (see Step 3).

**The look changes, then changes back.**

- Another macro, or a Helon clock trigger or timeline, is playing a different look. Check the Watcher to see what arrived and when.

**Chat looks keep fighting my OBS looks.**

- Both use Solo scenes, so the last one wins. That's normal. If a chat look should play on top instead, set it to **Toggle** and give it a higher **Prio**, and make it end by itself (Step 4).

[← Back to the contents](README.md)
