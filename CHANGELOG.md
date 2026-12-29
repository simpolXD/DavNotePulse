# Changelog

## v1.3.1 (staging)

- Fixed startup refusal on Paper 26.3 build 262 by allowing both verified builds 261 and 262.
- Compatibility diagnostics now report the actual Java feature version.
- Preserved the v1.3.0 farm logic and custom-block safeguards; requires Oraxen 1.221.0, Java 25, Paper note-block protection, and explicit staging opt-in.
- Compiled against both exact Paper distributions. All 226 input-tracker and 12 version-gate assertions passed on each.
- Farm operation confirmed by Simpol on AstrionCraft after correcting Paper's note-block protection setting. Broader regression tests remain pending.

## v1.3.0 (staging)

- Added native neighbor notifications for ordinary note-block redstone input transitions on both rising and falling edges, allowing quasi-connected pistons to evaluate power normally.
- Retained native observer scheduling, duplicate-tick guard and empty-hand click feedback; extended handling to relevant piston circuits.
- Excluded custom Oraxen note blocks; never writes note-block pitch, instrument, or powered state.
- Respects cancelled events and redstone vetoes, skips unloaded boundaries and bounds tracked inputs; added `/davnotepulse` diagnostics and `/davnotepulse check`.
- Requires exact Paper build 261, Java 25, Oraxen 1.221.0 and explicit staging opt-in. Local farm operation confirmed by Simpol.

## v1.2.0

- Added a native observer pulse when redstone first powers a vanilla note block. Constant input does not retrigger; switching it off rearms the next pulse.
- Retained empty-hand right-click without changing pitch or needing a mark command.
- Added `redstone-input: false` to retain right-click-only mode.
- The Oraxen compatibility path does not edit Oraxen settings, rewrite note-block state, or force a note sound.
- Still supports Paper 26.3 builds 261 and 262 on Java 25.

## v1.1.0

- Renamed NoteObserver to **DavNotePulse**.
- Enabled observer pulses for vanilla note blocks by default. No registration or mark command.
- Empty-hand right-click pulses a facing observer without retuning; sneak-right-click still tunes normally.
- Skips Oraxen custom blocks and denied interactions. Leaves note blocks with no facing observer unchanged.
- Supports Paper 26.3 builds 261 and 262 on Java 25.
