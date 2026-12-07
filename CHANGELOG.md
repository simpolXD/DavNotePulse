# Changelog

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
