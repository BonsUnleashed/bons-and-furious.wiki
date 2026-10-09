# Known conflicts and workarounds

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 171-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

These are all the cases known on 6 October 2026 in which release 1.0.34 and another mod do not get along, or get along in a way worth knowing. The page is part of [[Compatibility]].

## Using a workaround

A workaround is one line. Open `config/bons_and_furious.properties`, set the named key to `false`, and restart the client or the server. The same can be done without editing the file by adding `-Dbons_and_furious.disabled.<key>=true` to the JVM arguments. Only that control is switched off; the others keep working. Switch it back on after updating to a release that fixes the case.

## Crashes and failed starts

None is known with 1.0.38. The cases fixed so far are listed under [Fixed](#fixed).

## Works, with something worth knowing

In these cases nothing breaks. One of the two mods does the work and the other steps back, or the log shows a line you might wonder about.

| Other mod | What happens with 1.0.34 | What to do |
|---|---|---|
| Collections Of Optimizations 4.4 | Same terrain. 24 controls make the same change as one of its options, and exactly one copy of each runs. While its option is on, the Bons control steps aside with a log line that names the option. While it is off, the Bons control applies and its copy is left out. `worldgen_empty_beardifier_marker` and `vanilla_beardifier_influence_bounds` also stand down, because it adds code to the same structure-blending class. `terrain_density_memo` and `terrain_final_density_reuse` have much less to do next to it (41,040 lookups in the test instead of 822,624 with the same mods and without it): its own world-generation options do most of that work first. On the client nine controls stepped aside in the test, and `frame_pacing` applied, because its own frame pacing option ships switched off. Since 1.0.36 the same rule covers its version 4.6, where 52 controls make the same change as one of its options; this was checked on the game's classes with its 4.6 changes applied, and since 1.0.38 also in a running game with ElysiumAPI, on a client and a dedicated server. With 1.0.35 and COO 4.6, fourteen older controls and COO both ran their copy of the same change. | Nothing. To use the Bons control instead of its copy, switch that option off in its config. |
| FastChunkGen 0.3 | Same terrain. `vanilla_aquifer_candidate_cache` stands down with one log line, because FastChunkGen changes the same aquifer code; `vanilla_aquifer_high_air` needs it and is idle too. Without ModernFix, FastChunkGen's own density options run, and `terrain_density_memo`, `terrain_final_density_reuse` and `vanilla_noise_wrap_presize` step aside with one log line each. With ModernFix at its default settings they work as usual. | Nothing. |
| Bye Pregen 1.1.2.4 | Same terrain. Three controls stand down with one log line each, because Bye Pregen changes the same aquifer and structure-blending code: `vanilla_aquifer_candidate_cache`, `worldgen_empty_beardifier_marker` and `vanilla_beardifier_influence_bounds`. `vanilla_aquifer_high_air` is idle too. Bye Pregen's versions do that work. Since 1.0.33, one more log line says that `terrain_final_density_reuse` keeps working next to it. | Nothing. |
| C2ME, the `c2meforge` port 0.2.0-forge.9.8 | Same terrain. `terrain_density_memo`, `terrain_final_density_reuse` and `vanilla_noise_wrap_presize` step aside with one log line each, because the port changes the same calls of a chunk's terrain set-up. `vanilla_aquifer_candidate_cache`, `worldgen_empty_beardifier_marker` and `vanilla_beardifier_influence_bounds` stand down, because the port brings its own aquifer and structure-blending code. | Nothing. |
| Canary 0.3.3 | Same terrain. Canary and `vanilla_poi_chunk_sections` replace the same point-of-interest method. The log shows a `Method overwrite conflict` warning at start. Canary's copy runs and ours is left out. | Nothing. `vanilla_poi_chunk_sections=false` removes the warning. |
| ServerCore 1.5.2 | Same terrain. `vanilla_spawn_gate_visibility_memo` steps aside with log lines that name ServerCore, because ServerCore changes the same mob-spawning check. | Nothing. |
| Rubidium 0.7.1 in place of Embeddium | The game runs. Ten of the thirteen Embeddium controls are skipped with `skipped for` lines, because Rubidium's code differs from Embeddium 0.3.31. | Nothing. Use Embeddium 0.3.31 if you want those controls. |
| Embeddium without Fusion | `embeddium_visible_faces_first` is not applied, because the control needs both mods. Since 1.0.34 this shows only in the debug log; older releases logged three `skipped for` lines that name Fusion classes. | Nothing. |
| Generator Accelerator 1.4.10-3.1 | Same terrain. `vanilla_beardifier_influence_bounds` steps aside with a log line that names it, because it replaces the same structure-blending method. `vanilla_aquifer_candidate_cache` and `worldgen_empty_beardifier_marker` stand down for its versions. | Nothing. |
| Timeless and Classics Zero 1.1.8 | `tacz_sync_scope` is skipped with `skipped for` lines. TaCZ 1.1.8 added charged shots to the code this control replaces, so the control only applies to TaCZ 1.1.5 to 1.1.7. | Nothing. |
| GeckolibBetterFPS 1.0.2 | `geckolib_bone_queue_reuse` and `geckolib_quad_vectors` step aside with log lines that name it, because it makes the same two changes. The other three GeckoLib controls apply. | Nothing. |
| Curios Performance Fix 1.0.2 | `curios_slotless_tick_skip` is skipped with `skipped for` lines, because Curios Performance Fix changes a Curios method this control checks. The other Curios controls apply. | Nothing. |
| Harium 2.0 in place of Radium Re-Reforged | Same terrain. The Radium controls look at the code, not at the mod name: most of them find the same code in Harium and apply, and `radium_world_border_keep_listeners` is skipped with a `skipped for` line. | Nothing. |
| Noise Boost 1.2.2 | Same terrain. Three controls stand down with one log line each, because Noise Boost changes the same aquifer and structure-blending code: `vanilla_aquifer_candidate_cache`, `worldgen_empty_beardifier_marker` and `vanilla_beardifier_influence_bounds`. | Nothing. |

## Fixed

| Other mod | What happened | Fixed in |
|---|---|---|
| Collections Of Optimizations 4.6 with ElysiumAPI | With 1.0.36 the game stopped while it started: the log shows `Critical injection failure` and names `bons$elLean`. Collections Of Optimizations 4.6 removes ElysiumAPI's biome mixin, and `elysium_lean_replacer` works inside that mixin. The control now steps aside when another mod removes it, with one log line that names the mod. On 1.0.36, `elysium_lean_replacer=false` avoids it. | 1.0.38 |
| HariPlayer 2.0 (a port of VMP) | With 1.0.30 to 1.0.35 every login stalled at the loading screen until "Took too long to log in", or showed an endless 100 % screen with Connectivity's longer login timeout. HariPlayer removes the flush at the end of each connection's tick, and `vanilla_connection_flush_batching` waited for that flush to send its packets. The control now always sends its own packets, and it stands down with one log line next to HariPlayer's change that moves connections between network threads. On the older releases, `vanilla_connection_flush_batching=false` avoids it. | 1.0.36 |
| A mod that replaces Minecraft's `PlayerList.broadcast` with its own version | The server would stop at start, because the game refused the hook of `storagedrawers_count_sync_holders` in the replaced method. No such mod is known on Forge 1.20.1. The control now steps aside next to such a mod, with one log line, and drawer count updates go to the players that mod's broadcast picks. | 1.0.36 |
| Biolith 1.0.1-beta.1, and the Biolith inside Quark on Minecraft 1.21.1 | With 1.0.30 the world did not load: the log showed `IllegalAccessError` and named `Climate$RTree$Node` and Biolith. On Minecraft 1.21.1 the same happened with the Biolith that Quark contains. On the older releases `vanilla_climate_rtree_flat_bounds=false` avoids it. | 1.0.33; on Minecraft 1.21.1 in 1.0.30.1+mc1.21.1 |
| C2ME, the `c2meforge` port 0.2.0-forge.9.8 from CurseForge | With 1.0.30 the world did not load: the log showed `InvalidInjectionException` and named `acTerrain$memoizeRouter`. The port changes the same call as `terrain_density_memo`. The control now steps aside for it. On 1.0.30, `terrain_density_memo=false` avoids the crash. | 1.0.33 |
| Generator Accelerator 1.4.10-3.1, and 1.6.2 on Minecraft 1.21.1 | With 1.0.30 the world did not load: the log showed `Critical injection failure` and named `BeardifierBoundsMixin`. Generator Accelerator replaces the structure-blending method that `vanilla_beardifier_influence_bounds` changes. The control now steps aside for it. On Minecraft 1.21.1 the first world load failed the same way with the 1.0.30 and 1.0.30.1 ports. On those releases, `vanilla_beardifier_influence_bounds=false` avoids the crash. | 1.0.33; on Minecraft 1.21.1 in 1.0.33+mc1.21.1 |
| Pipez Optimizer 1.0.7 with Pipez 1.2.26, without Mekanism | With 1.0.30 and 1.0.33 the game stopped while it loaded the mods: the log showed `ClassMetadataNotFoundException: mekanism.api.chemical.ChemicalStack` and named `GasPipeTypeFilterMixin`. The gas pipe part of `pipez_empty_filter_fast_path` is now left out when Mekanism is not installed, with one log line. On those releases, `pipez_empty_filter_fast_path=false` or installing Mekanism avoids it. | 1.0.34 |
| Create, Supplementaries, Small Ships, Rats and other mods, on a dedicated server | With 1.0.30 to 1.0.33 a dedicated server could stop with `Exception in server tick loop` when certain items or entities of these mods were around, for example a Create potato cannon next to another item stack, or a Small Ships Drakkar while a data pack searched entities by type. `vanilla_item_merge_candidates` and `vanilla_selector_type_index` looked at methods that name client-only classes. On 1.0.33, setting both keys to `false` avoids it. | 1.0.34 |
| Dragon Mounts Remastered 1.9.2 on Minecraft 1.21.1 | With the 1.21.1 builds 1.0.30 to 1.0.33, joining a world stayed at 0 % when a data pack set a dragon breed (a modpack's own data pack, for example). Dragon Mounts Remastered sends its dragon breeds with Gson, and Gson failed on a value `vanilla_tag_membership_ids` keeps on the game's tag keys. Gson now skips the values our controls keep on such classes. On the older releases, `vanilla_tag_membership_ids=false` avoids it. | 1.0.34+mc1.21.1 |
| Distant Horizons 3.3.2 on a server, and 3.3.3 on Minecraft 1.21.1 | With 1.0.30 to 1.0.33 distant terrain from the server could stay missing after joining; the client log shows a bare `warn` line from Distant Horizons. Distant Horizons drops the server's first reply when it arrives early, and `distanthorizons_world_change_biome_reset` made that more likely. Since 1.0.34 that control loads no Distant Horizons class at that moment, and `distanthorizons_join_config_resend` asks for the reply again. Distant Horizons 3.3.3 on Minecraft 1.21.1 joins in the same order. On 1.0.33, `distanthorizons_world_change_biome_reset=false` avoids the part that came from Bons and Furious. | 1.0.34; on Minecraft 1.21.1 in 1.0.34+mc1.21.1 |
| TaCZ Tweaks 1.4.0 and newer | With 1.0.27 the game stopped while starting, on the client and on the server. TaCZ Tweaks builds on a piece of TaCZ code that `tacz_sync_scope` replaced. The control now steps aside while TaCZ Tweaks is installed. | 1.0.30 |
| Accelerated Rendering 1.0.14 with Oculus | With 1.0.27 the game crashed the first time entities were drawn with shaders on. Both mods changed the same Oculus code. | 1.0.30 |
| Embeddium without Oculus | From 1.0.21 to 1.0.27 the game crashed while starting. Embeddium replaces a model lookup itself when Oculus is absent. `vanilla_model_bone_lookup` now steps aside for it. | 1.0.30 |
| C2ME with its no-tick view distance module switched on | `vanilla_block_ticking_range_memo` could have answered from an old value, because that module swaps in its own tracker. Not seen in game. The control now asks such a tracker every time. | 1.0.30 |
| Collections Of Optimizations 4.4 with Alex's Caves | With 1.0.26 and older the game crashed on the first magnetism tick, and with its frame pacing option on a frame cap was halved. | 1.0.27 |
| Bye Pregen 1.1.3.0 on Minecraft 1.21.1 | With the port 1.0.27+mc1.21.1 the game stopped at start. | 1.0.30+mc1.21.1 |

## Other known issues

- **Start-up takes a few seconds longer than with 1.0.27.** With 1.0.30 one player measured 66 seconds instead of 62 to 63 with the same pack ([issue 3](https://github.com/BonsUnleashed/bons-and-furious/issues/3)). Fixed in 1.0.33.

## Mods that must not be installed together with this one

- **Bons Valkyrien Fixes**, also shown as **Bons to Be Afloat**, any version. Its work is included since 1.0.15.
- **Bons Worldgen Compatibility 1.0.0**. Its work is included since 1.0.11.
- **An older `bons_pure_optimizations-<version>.jar`** next to `bons_and_furious-<version>.jar`. Both would load the same code and Forge refuses to start.

## If your case is not on this list

A crash that names `bons_and_furious`, `bons.furious`, `bons.pure` or `agentcraft` together with another mod is most likely a new conflict. [[Troubleshooting and log messages]] explains how to find the control from the crash report and how to switch controls off in halves until the crash is gone. Then please [open an issue](https://github.com/BonsUnleashed/bons-and-furious/issues) with both mod versions and the log, so the case can be added here and fixed.
