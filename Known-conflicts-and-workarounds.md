# Known conflicts and workarounds

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

These are all the cases known on 5 October 2026 in which release 1.0.30 and another mod do not get along, or get along in a way worth knowing. The page is part of [[Compatibility]].

## Using a workaround

A workaround is one line. Open `config/bons_and_furious.properties`, set the named key to `false`, and restart the client or the server. The same can be done without editing the file by adding `-Dbons_and_furious.disabled.<key>=true` to the JVM arguments. Only that control is switched off; the others keep working. Switch it back on after updating to a release that fixes the case.

## Crashes and failed starts

Each of these was seen on a dedicated server, and each workaround was run there.

| Other mod | What happens with 1.0.30 | How to avoid it today | Status |
|---|---|---|---|
| Biolith 1.0.1-beta.1. On Minecraft 1.21.1 the same happened with the Biolith that Quark contains. | The world does not load. The log shows `IllegalAccessError` and names `Climate$RTree$Node` and Biolith. Biolith calls a vanilla method that `vanilla_climate_rtree_flat_bounds` replaces, and the replacement was not open to other mods. | `vanilla_climate_rtree_flat_bounds=false`. The terrain is then the same as without Bons and Furious. | Open in 1.0.30 on Forge 1.20.1. A fix is built and is planned for the next release. On Minecraft 1.21.1 it is fixed in 1.0.30.1+mc1.21.1. |
| C2ME, the `c2meforge` port 0.2.0-forge.9.8 from CurseForge. The `c2meF` port, which the test pack uses, is not affected. | The world does not load. The log shows `InvalidInjectionException` and names `acTerrain$memoizeRouter`. The port changes the same call as `terrain_density_memo`. | `terrain_density_memo=false`. The terrain is then the same as without Bons and Furious. Three aquifer and structure controls stand down for the port's own versions, and `terrain_final_density_reuse` has nothing to do. | Open. |
| Generator Accelerator 1.4.10-3.1 | The world does not load. The log shows `Critical injection failure` and names `BeardifierBoundsMixin`. Generator Accelerator replaces the structure-blending method that `vanilla_beardifier_influence_bounds` changes. | `vanilla_beardifier_influence_bounds=false`. The terrain is then the same as without Bons and Furious. | Open in 1.0.30. A fix is built and is planned for the next release. |
| Pipez Optimizer 1.0.7 with Pipez 1.2.26, when Mekanism is not installed | The game stops while it loads the mods. The log shows `ClassMetadataNotFoundException: mekanism.api.chemical.ChemicalStack` and names `GasPipeTypeFilterMixin`. Pipez Optimizer loads the gas pipe code of Pipez although Mekanism is missing, and `pipez_empty_filter_fast_path` then asks for a Mekanism class. Pipez alone, and both with Mekanism, run fine. | `pipez_empty_filter_fast_path=false`, or install Mekanism. | Open. |

## Works, with something worth knowing

In these cases nothing breaks. One of the two mods does the work and the other steps back, or the log shows a line you might wonder about.

| Other mod | What happens with 1.0.30 | What to do |
|---|---|---|
| Collections Of Optimizations 4.4 | Same terrain. 24 controls make the same change as one of its options, and exactly one copy of each runs. While its option is on, the Bons control steps aside with a log line that names the option. While it is off, the Bons control applies and its copy is left out. `worldgen_empty_beardifier_marker` and `vanilla_beardifier_influence_bounds` also stand down, because it adds code to the same structure-blending class. `terrain_density_memo` and `terrain_final_density_reuse` have much less to do next to it (41,040 lookups in the test instead of 822,624 with the same mods and without it): its own world-generation options do most of that work first. On the client nine controls stepped aside in the test, and `frame_pacing` applied, because its own frame pacing option ships switched off. | Nothing. To use the Bons control instead of its copy, switch that option off in its config. |
| FastChunkGen 0.3 | Same terrain. `vanilla_aquifer_candidate_cache` stands down with one log line, because FastChunkGen changes the same aquifer code; `vanilla_aquifer_high_air` needs it and is idle too. Without ModernFix, FastChunkGen's own density options run and `terrain_density_memo` and `terrain_final_density_reuse` do nothing, without a log line. With ModernFix at its default settings they work as usual. | Nothing. |
| Bye Pregen 1.1.2.4 | Same terrain. Three controls stand down with one log line each, because Bye Pregen changes the same aquifer and structure-blending code: `vanilla_aquifer_candidate_cache`, `worldgen_empty_beardifier_marker` and `vanilla_beardifier_influence_bounds`. `vanilla_aquifer_high_air` is idle too. Bye Pregen's versions do that work. | Nothing. |
| Canary 0.3.3 | Same terrain. Canary and `vanilla_poi_chunk_sections` replace the same point-of-interest method. The log shows a `Method overwrite conflict` warning at start. Canary's copy runs and ours is left out. | Nothing. `vanilla_poi_chunk_sections=false` removes the warning. |
| ServerCore 1.5.2 | Same terrain. `vanilla_spawn_gate_visibility_memo` steps aside with log lines that name ServerCore, because ServerCore changes the same mob-spawning check. | Nothing. |
| Rubidium 0.7.1 in place of Embeddium | The game runs. Ten of the thirteen Embeddium controls are skipped with `skipped for` lines, because Rubidium's code differs from Embeddium 0.3.31. | Nothing. Use Embeddium 0.3.31 if you want those controls. |
| Embeddium without Fusion | `embeddium_visible_faces_first` is skipped with three `skipped for` lines that name Fusion classes. The control needs both mods. | Nothing. |
| Timeless and Classics Zero 1.1.8 | `tacz_sync_scope` is skipped with `skipped for` lines. TaCZ 1.1.8 added charged shots to the code this control replaces, so the control only applies to TaCZ 1.1.5 to 1.1.7. | Nothing. |
| GeckolibBetterFPS 1.0.2 | `geckolib_bone_queue_reuse` and `geckolib_quad_vectors` step aside with log lines that name it, because it makes the same two changes. The other three GeckoLib controls apply. | Nothing. |
| Curios Performance Fix 1.0.2 | `curios_slotless_tick_skip` is skipped with `skipped for` lines, because Curios Performance Fix changes a Curios method this control checks. The other Curios controls apply. | Nothing. |
| Harium 2.0 in place of Radium Re-Reforged | Same terrain. The Radium controls look at the code, not at the mod name: most of them find the same code in Harium and apply, and `radium_world_border_keep_listeners` is skipped with a `skipped for` line. | Nothing. |
| Noise Boost 1.2.2 | Same terrain. Three controls stand down with one log line each, because Noise Boost changes the same aquifer and structure-blending code: `vanilla_aquifer_candidate_cache`, `worldgen_empty_beardifier_marker` and `vanilla_beardifier_influence_bounds`. | Nothing. |

## Fixed

| Other mod | What happened | Fixed in |
|---|---|---|
| TaCZ Tweaks 1.4.0 and newer | With 1.0.27 the game stopped while starting, on the client and on the server. TaCZ Tweaks builds on a piece of TaCZ code that `tacz_sync_scope` replaced. The control now steps aside while TaCZ Tweaks is installed. | 1.0.30 |
| Accelerated Rendering 1.0.14 with Oculus | With 1.0.27 the game crashed the first time entities were drawn with shaders on. Both mods changed the same Oculus code. | 1.0.30 |
| Embeddium without Oculus | From 1.0.21 to 1.0.27 the game crashed while starting. Embeddium replaces a model lookup itself when Oculus is absent. `vanilla_model_bone_lookup` now steps aside for it. | 1.0.30 |
| C2ME with its no-tick view distance module switched on | `vanilla_block_ticking_range_memo` could have answered from an old value, because that module swaps in its own tracker. Not seen in game. The control now asks such a tracker every time. | 1.0.30 |
| Collections Of Optimizations 4.4 with Alex's Caves | With 1.0.26 and older the game crashed on the first magnetism tick, and with its frame pacing option on a frame cap was halved. | 1.0.27 |
| Bye Pregen 1.1.3.0 on Minecraft 1.21.1 | With the port 1.0.27+mc1.21.1 the game stopped at start. | 1.0.30+mc1.21.1 |

## Other known issues

- **Start-up takes a few seconds longer than with 1.0.27.** With 1.0.30 one player measured 66 seconds instead of 62 to 63 with the same pack ([issue 3](https://github.com/BonsUnleashed/bons-and-furious/issues/3)). Open in 1.0.30. A fix is built and is planned for the next release.

## Mods that must not be installed together with this one

- **Bons Valkyrien Fixes**, also shown as **Bons to Be Afloat**, any version. Its work is included since 1.0.15.
- **Bons Worldgen Compatibility 1.0.0**. Its work is included since 1.0.11.
- **An older `bons_pure_optimizations-<version>.jar`** next to `bons_and_furious-<version>.jar`. Both would load the same code and Forge refuses to start.

## If your case is not on this list

A crash that names `bons_and_furious`, `bons.furious`, `bons.pure` or `agentcraft` together with another mod is most likely a new conflict. [[Troubleshooting and log messages]] explains how to find the control from the crash report and how to switch controls off in halves until the crash is gone. Then please [open an issue](https://github.com/BonsUnleashed/bons-and-furious/issues) with both mod versions and the log, so the case can be added here and fixed.
