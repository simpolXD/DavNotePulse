# DavNotePulse

## v1.3.1 staging preview

DavNotePulse now includes a farm compatibility path for Oraxen-protected note blocks. When an ordinary note block receives or loses redstone power, it notifies Minecraft's native neighbor-update queue. This allows quasi-connected pistons to check their own power, even when no observer faces the note block. Facing observers retain native two-game-tick scheduling. No note-block state is written; custom Oraxen note blocks are excluded.

[Staging JAR and source ZIP](https://github.com/simpolXD/DavNotePulse/tree/staging-1.3.1/staging/1.3.1) · [Changelog](CHANGELOG.md)

| Component | Supported by v1.3.1 staging |
| --- | --- |
| Server | Minecraft Java Edition, **Paper 26.3 build 261 or 262** |
| JVM | **Java 25** |
| Oraxen | **1.221.0 required** |
| Client | No client-side installation |

### Install the staging preview

1. Back up a test server and stop it gracefully.
2. Remove any previous DavNotePulse, NoteObserver, or DavNoteRedstone JAR. Install `DavNotePulse-1.3.1-staging.jar`.
3. Keep Oraxen installed. In `config/paper-global.yml`, set `block-updates.disable-noteblock-updates: true`.
4. In `plugins/DavNotePulse/config.yml`, set:

   ```yaml
   enabled: true
   staging-enabled: true
   redstone-input: true
   manual-click: true
   ```

5. Restart. Run `/davnotepulse` and confirm it reports `Active (staging)`. Look at an ordinary note block and run `/davnotepulse check` for block classification, nearby observers/pistons, chunk availability and real input.

### Staging verification

- Local farm test on build 261 (v1.3.0) and AstrionCraft farm test on build 262 (v1.3.1) were confirmed working by Simpol.
- Both Paper builds compiled successfully with Java 25; 226 input-tracker and 12 version-gate assertions passed on each. Relevant native redstone and configuration class bytes matched between the builds.
- Repeated farm layouts, chunk-boundary and protection behavior, and all custom-block interactions require broader regression checks. This is not full vanilla note tuning or a stable release.
- **JAR SHA-256:** `637b5fbfbe192674006fc332881064d732b6b01310984689517de5c5560b546b`

To roll back, stop the test server and restore your original JAR and configuration from backup. The staging bridge never changes note block data.

## Stable v1.2.0 guide

The existing release remains available below. These instructions apply specifically to v1.2.0, which has different requirements and behavior from the staging preview.

Make a vanilla Minecraft note block the input to a redstone circuit: **right-click the note block with both hands empty** and an observer facing it sends a short pulse. The note plays at its existing pitch. It also pulses when an initially unpowered note block receives redstone power. No mark command, client mod, or per-block setup is needed.

[Download v1.2.0](https://github.com/simpolXD/DavNotePulse/releases/tag/v1.2.0) · [Changelog](CHANGELOG.md) · By [simpolXD](https://github.com/simpolXD)

## Why use it?

An observer responds to block updates, not to sound itself. Some Paper setups suppress note-block updates, often to preserve custom-block states. Changing that global behavior just to make an observer circuit work can affect other builds. DavNotePulse gives you an explicit player-operated trigger for an existing observer circuit without changing Paper's global settings or touching Oraxen custom note blocks. Use it for lamps, room controls, puzzles, or short signals initiated by another circuit. It is not a fix for every kind of vanilla note-block update.

## Requirements

| Component | Supported by v1.2.0 |
| --- | --- |
| Server | Minecraft Java Edition, **Paper 26.3 build 261 or 262** |
| JVM | **Java 25** |
| Oraxen | Optional; tested with **1.221.0** and without it |
| Client | No client-side installation |

The plugin uses Paper server internals and intentionally does not enable itself on other builds. It has no required plugin dependency.

## Install or upgrade

1. Download **`DavNotePulse-1.2.0.jar`** from the release assets, not a source archive.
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

## Trigger the same lamp with redstone

Wire a separate **input** into the note block and keep the observer’s **output** facing away from it:

```text
Lever → input dust → vanilla note block → observer → output dust → lamp
                                    detecting face ←     → red-dot output
```

1. Keep the observer and lamp wired as above. Put a lever and a short supported dust line on the **other** side of the note block, ending with dust that powers the note block.
2. With the lever off, turn it on once. The transition from zero to positive power produces one short observer pulse; the lamp flashes.
3. Leave the lever on: the lamp does not repeatedly flash. Turn it off to rearm, then back on for another pulse. Turning it off only rearms the input; it is not a second trigger.
4. Keep the input and output wiring separate. Do not route the observer’s output back to the note block: a feedback circuit may self-trigger.
5. This path does not force a note sound. Whether the note plays from power still depends on the server’s own behavior.

To keep only click activation, set `redstone-input: false` in `plugins/DavNotePulse/config.yml` and restart. Right-click remains enabled.

## What happens behind the scenes?

- The plugin listens for a main-hand right-click that the server allows. It skips spectators, sneaking, held items, and cancelled or denied interactions.
- It checks at most the six neighboring positions, without loading chunks, and only targets observers looking into the clicked vanilla note block.
- It schedules the observer's native tick after two game ticks; Minecraft handles the normal two-game-tick pulse and downstream redstone timing. A pending pulse or already-powered observer doesn't queue another immediate pulse.
- When the plugin handles the click, it prevents the normal pitch increment and plays the current note using the game's note-block playback. It does not write any block data to the note block.
- Redstone input reacts to a rising edge (zero to positive power). It checks real block power in the Oraxen physics fallback without un-cancelling physics, rewriting note block state, or forcing a sound.
- If Oraxen is installed, the plugin checks its API and skips custom note blocks. If that API cannot safely classify blocks, it skips its custom handling rather than guessing. It does not edit Oraxen files, change world protection settings, or run background polling.

## Troubleshooting and rollback

- **No light:** Check the observer orientation, try a short dust run, remove items from both hands, and make sure you're using a vanilla note block without sneaking.
- **Works outside a claim but not inside:** Try a location where your interaction is allowed. The plugin does not bypass cancelled or denied clicks.
- **Right-click works, but the lever does not:** Check that `redstone-input` is not disabled, the input dust actually powers the note block, and you are turning the input from fully off to on. Check that the output does not feed back into the input.
- **Note is silent:** Make sure the note block has air above it; Minecraft still decides whether it can play.
- **Plugin isn't enabled:** Check the console, confirm the exact Paper build and Java version, and ensure you installed the binary JAR. Don't run it alongside an old NoteObserver JAR.
- **Turn it off:** Set `enabled: false` in `plugins/DavNotePulse/config.yml` and restart. To uninstall, stop the server and remove the JAR. If reverting to NoteObserver, restore its old JAR and original config, not both plugins at once.

## Verification

Version 1.2.0 was startup-validated on Paper 26.3 build 261. Automated build 262 tests used Paper without Oraxen and with Oraxen 1.221.0. They exercised the existing right-click trigger and the new redstone trigger, including upstream lever-and-dust wiring. Manual in-game confirmation of v1.1.0 is separate from these v1.2.0 checks.

**Release JAR SHA-256:** `066d1f3b06fdb50701e4cbf8cdef0f61acfe2854a059fab205ccdb91dd14003f`
