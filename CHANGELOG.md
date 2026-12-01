# Changelog

## 2.0.3 (2026-12-01)

- A CS2 update that moves the game's frame function no longer crashes the server. Faceit Levels checks the function before it hooks it; if it moved, the plugin does not load and the console says why.
- Built on the current s2sdk; the local SDK patch for CS2 build 2000950 is gone.
- Nothing else changes in game.

## 2.0.2

- Fixes server crashes on the CS2 update of November 23, 2026 (build 2000950). 2.0.1 does not work on this build.
- Nothing else changes.

## 2.0.1

- Built against Metamod:Source 2.0.0 build 1490 and the current s2sdk. It still loads on Metamod 2.0.0 build 1469 and newer; build 1490 or newer is recommended, because it fixes Metamod's own plugin-unload bugs.
- Nothing changes in game.

## 2.0.0

- Rewritten from scratch.
- Coin changes are sent the way the game sends its own inventory changes, so players see them right away.
- Built against the latest Metamod:Source 2.0.0 (build 1483, KHook) and s2sdk; loads on Metamod 2.0.0 build 1469 and newer.
- No offsets to maintain: the entity system comes from the SDK and player fields from CS2's schema. The `game_entity_system_offset_*` settings are gone (old config files still work).
- Steam IDs are read from the player controller instead of the engine, so engine interface changes in CS2 updates cannot break it.
- A rejected API key is reported once instead of on every request.
- The cache drops levels fetched more than a week ago.
- The config is read again on every map change.
