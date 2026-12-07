# DavNotePulse

Make a vanilla Minecraft note block the input to a redstone circuit: **right-click the note block with both hands empty** and an observer facing it sends a short pulse. The note plays at its existing pitch. No mark command, client mod, or per-block setup is needed.

[Download v1.1.0](https://github.com/simpolXD/DavNotePulse/releases/tag/v1.1.0) · [Changelog](CHANGELOG.md) · By [simpolXD](https://github.com/simpolXD)

## Why use it?

An observer responds to block updates, not to sound itself. Some Paper setups suppress note-block updates, often to preserve custom-block states. Changing that global behavior just to make an observer circuit work can affect other builds. DavNotePulse gives you an explicit player-operated trigger for an existing observer circuit without changing Paper's global settings or touching Oraxen custom note blocks. Use it for lamps, room controls, puzzles, or any redstone circuit that needs a brief input. It is not a fix for every kind of vanilla note-block update.

## Requirements

| Component | Supported by v1.1.0 |
| --- | --- |
| Server | Minecraft Java Edition, **Paper 26.3 build 261 or 262** |
| JVM | **Java 25** |
| Oraxen | Optional; tested with **1.221.0** and without it |
| Client | No client-side installation |

The plugin uses Paper server internals and intentionally does not enable itself on other builds. It has no required plugin dependency.

## Install or upgrade

1. Download **`DavNotePulse-1.1.0.jar`** from the release assets, not a source archive.
2. Stop the server gracefully. If you already have NoteObserver, move its JAR out of `plugins/` before installing DavNotePulse. You can keep its folder and configuration for rollback.
3. Put the DavNotePulse JAR in `plugins/` and start the server. Look for `[DavNotePulse] Ready; observer pulses enabled automatically for vanilla note blocks.`
4. There is no command, permissions setup, or registration to run. It is enabled out of the box.

## Wire and test a lamp

```text
[Vanilla note block] [Observer: detecting face toward note block]
                             [red-dot output on opposite side] → [redstone dust] → [lamp]
```

1. Put a vanilla note block on the floor. Leave air above it if you want to hear it.
2. Place the observer directly next to the note block. Its detecting face (the face with two eyes) must touch the note block. Its red-dot output points away from the note block.
3. Put redstone dust on solid support at the observer's output and lead it to a redstone lamp.
4. Empty both hands, stand normally (not sneaking), and **right-click the note block**. The lamp should flash and go out, and clicking should not retune the note.
5. To tune the note, **sneak and right-click** as usual. Vanilla behavior still applies during tuning and to note blocks with no observer facing them.

## What happens behind the scenes?

- The plugin listens for a main-hand right-click that the server allows. It skips spectators, sneaking, held items, and cancelled or denied interactions.
- It checks at most the six neighboring positions, without loading chunks, and only targets observers looking into the clicked vanilla note block.
- It schedules the observer's native tick after two game ticks; Minecraft handles the normal two-game-tick pulse and downstream redstone timing. A pending pulse or already-powered observer doesn't queue another immediate pulse.
- When the plugin handles the click, it prevents the normal pitch increment and plays the current note using the game's note-block playback. It does not write any block data to the note block.
- If Oraxen is installed, the plugin checks its API and skips custom note blocks. If that API cannot safely classify blocks, it skips its custom handling rather than guessing. It does not edit Oraxen files, change world protection settings, or run background polling.

## Troubleshooting and rollback

- **No light:** Check the observer orientation, try a short dust run, remove items from both hands, and make sure you're using a vanilla note block without sneaking.
- **Works outside a claim but not inside:** Try a location where your interaction is allowed. The plugin does not bypass cancelled or denied clicks.
- **Note is silent:** Make sure the note block has air above it; Minecraft still decides whether it can play.
- **Plugin isn't enabled:** Check the console, confirm the exact Paper build and Java version, and ensure you installed the binary JAR. Don't run it alongside an old NoteObserver JAR.
- **Turn it off:** Set `enabled: false` in `plugins/DavNotePulse/config.yml` and restart. To uninstall, stop the server and remove the JAR. If reverting to NoteObserver, restore its old JAR and original config, not both plugins at once.

## Verification

Simpol verified the plugin in-game on a local Paper 26.3 build 261 server. Automated Paper build 262 checks, with and without Oraxen 1.221.0, verified a lamp pulse without a registration command, unchanged pitch, no pulse for cancelled clicks or a reversed observer, and exclusion of a real Oraxen block. They also verified that a burst of rapid clicks does not stack multiple pending pulses.

**Release JAR SHA-256:** `4540382d3b6f7c3e86ebc1a067c80dc0e929a7e86a925104b65cefb4bafe4710`
