# Redundant mods

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Which other mods does Bons and Furious 1.0.30 replace, which does it only overlap, and which should you keep? This page lists every mod that has been compared with it so far, including the ones players asked about. Last checked on 5 October 2026.

Two rules apply to every entry:

- A mod is called redundant only when Bons and Furious does that mod's whole job. An overlap in one area is no reason to remove a mod that does other things too.
- Every entry says what its verdict rests on: the two mods were **run together**, the other mod's **code was read**, or only its **public description** was read. Nothing here is a speed comparison. The two mods were never measured against each other.

## Summary

| Mod | Verdict | Do they work together? | Why it is listed |
|---|---|---|---|
| Bons Valkyrien Fixes, also shown as Bons to Be Afloat (any version) | **Redundant. Remove it.** | No. Both would patch the same classes. | Earlier Bons mod, folded in at 1.0.15 |
| Bons Worldgen Compatibility 1.0.0 | **Redundant. Remove it.** | No. Both would patch the same classes. | Earlier Bons mod, folded in at 1.0.11 |
| `bons_pure_optimizations-<version>.jar` | **Redundant. Remove it.** | No. Forge refuses to start with both. | This mod under its old name (1.0.15 and earlier) |
| [Bye Pregen](#bye-pregen) 1.1.2.4 | Mostly redundant | Yes. Run together with 1.0.30. | Works on the same parts of world generation |
| [Just Enough Freezes](#just-enough-freezes-fastjei) (FastJEI) 2.0 | Partly redundant | Not run together. | Works on the same parts of JEI |
| [Collections Of Optimizations](#collections-of-optimizations) 4.4 | Partly redundant | Yes, since 1.0.27. | Makes four of the same changes |
| [FastChunkGen](#fastchunkgen) 0.3 | Not redundant | Yes. Run together with 1.0.30. | A player asked |
| [LighterCitadel](#lightercitadel) 1.0 | Not redundant | Yes. Run together with 1.0.30. | A player asked |
| [Accelerated Rendering](#accelerated-rendering) 1.0.14 | Not redundant | Yes, since 1.0.30. | A player reported a crash |
| [TaCZ Tweaks](#tacz-tweaks) | Not redundant | Yes, since 1.0.30. | A player reported a crash |
| [Embeddium, ModernFix, FerriteCore, Radium, C2ME and the rest of your optimization mods](#your-optimization-mods) | Not redundant. Keep them. | Yes. The test pack runs them all. | The usual optimization stack |

## Remove these: earlier Bons mods

Three JARs must not sit next to `bons_and_furious-<version>.jar`, because their work is inside it:

- **Bons Valkyrien Fixes 1.3.0** (displayed as *Bons to Be Afloat*). All 15 `valkyrien_*` controls on [[Valkyrien Skies]] and the [[Trackwork model repair]] came from it. Folded in at 1.0.15.
- **Bons Worldgen Compatibility 1.0.0**. Its six fixes are listed on [[Generation context fixes]]. Folded in at 1.0.11.
- **`bons_pure_optimizations-<version>.jar`**, the name this mod had up to 1.0.15. With both JARs present Forge refuses to start, because the two would load the same packages twice.

[[Installation and configuration]] explains how your switches carry over.

## Bye Pregen

**Verdict: mostly redundant.** Bye Pregen (by MoePus) speeds up world generation. Most of the areas it works on are areas where Bons and Furious already removes the repeated work. It also has things Bons and Furious does not have.

What this rests on: its public description, changelogs and commit messages were read on 4 October 2026 (its code was not), and the two were run together on 5 October 2026.

| Area | Bye Pregen | Bons and Furious |
|---|---|---|
| Repeated density work | compiles density functions | [`terrain_density_memo`](Minecraft#terrain_density_memo), [`terrain_final_density_reuse`](Minecraft#terrain_final_density_reuse), [`terrain_surface_estimate_share`](Minecraft#terrain_surface_estimate_share), [`vanilla_noise_column_cache`](Minecraft#vanilla_noise_column_cache), [`vanilla_noise_wrap_presize`](Minecraft#vanilla_noise_wrap_presize) |
| Climate and biome lookups | climate tree and biome column work | [`vanilla_climate_sample_repeat`](Minecraft#vanilla_climate_sample_repeat), [`vanilla_climate_search_repeat`](Minecraft#vanilla_climate_search_repeat), [`vanilla_climate_rtree_flat_bounds`](Minecraft#vanilla_climate_rtree_flat_bounds), [`vanilla_climate_tree_sort_keys`](Minecraft#vanilla_climate_tree_sort_keys), [`vanilla_climate_tree_span_bounds`](Minecraft#vanilla_climate_tree_span_bounds), [`vanilla_biome_fiddle_mask`](Minecraft#vanilla_biome_fiddle_mask) |
| Aquifers | high-air sampling | [`vanilla_aquifer_candidate_cache`](Minecraft#vanilla_aquifer_candidate_cache), [`vanilla_aquifer_high_air`](Minecraft#vanilla_aquifer_high_air) |
| Terrain blending around structures | evaluation at block points | [`worldgen_empty_beardifier_marker`](Minecraft#worldgen_empty_beardifier_marker), [`vanilla_beardifier_influence_bounds`](Minecraft#vanilla_beardifier_influence_bounds) |
| Surface rules | compiles surface rules | [`terrablender_namespace_rule_memo`](TerraBlender#terrablender_namespace_rule_memo), [`terrablender_lazy_namespace_rules`](TerraBlender#terrablender_lazy_namespace_rules) in packs with TerraBlender |
| Chunk ticking | faster chunk ticking | [`vanilla_block_ticking_range_memo`](Minecraft#vanilla_block_ticking_range_memo), [`vanilla_block_entity_tick_state`](Minecraft#vanilla_block_entity_tick_state), [`vanilla_ticking_chunk_memo`](Minecraft#vanilla_ticking_chunk_memo), [`vanilla_ticker_range_memo`](Minecraft#vanilla_ticker_range_memo), [`vanilla_spawn_gate_visibility_memo`](Minecraft#vanilla_spawn_gate_visibility_memo) |

Only in Bye Pregen: compiled density functions and surface rules, a rewrite of feature placement, its own block storage for chunks being generated, its chunk serializer and its own light engine.

**Running both** (Forge 47.4.16, Bye Pregen 1.1.2.4, dedicated server, with and without ModernFix 5.27.77): the server started, generated terrain, saved and stopped cleanly, and the terrain was the same with and without Bons and Furious. Three controls stand down with one log line each, because Bye Pregen changes the same aquifer and structure-blending code: `vanilla_aquifer_candidate_cache`, `worldgen_empty_beardifier_marker` and `vanilla_beardifier_influence_bounds`. `vanilla_aquifer_high_air` needs the first of them, so it is idle too. Bye Pregen's versions do that work then. `terrain_density_memo` and `terrain_final_density_reuse` kept running: their counters matched a run without Bye Pregen.

On Minecraft 1.21.1, Bye Pregen 1.1.3.0 stopped the game at start with the port 1.0.27+mc1.21.1. That is fixed in 1.0.30+mc1.21.1; see [[NeoForge 1.21.1 test results]].

## Just Enough Freezes (FastJEI)

**Verdict: partly redundant.** Both mods shorten the freeze when JEI starts. They overlap in two places and each has work the other lacks.

What this rests on: the source of Just Enough Freezes 2.0 was read next to Bons and Furious 1.0.30 on 4 October 2026. The two were not run together.

| Part of JEI | Just Enough Freezes 2.0 | Bons and Furious 1.0.30 |
|---|---|---|
| Item stacks of listed ingredients | keeps each stack for as long as its entry lives | [`jei_typed_stack_cache`](JEI#jei_typed_stack_cache) keeps each stack under JEI's own one-second rule |
| Search index | builds whole prefix indexes on several threads and can read tooltips on them | [`jei_baked_index_background_grams`](JEI#jei_baked_index_background_grams) moves one inner step to the background; calls into other mods stay on the game's own thread |
| Ingredient list sorting, item registry lookups | not covered | [`jei_sort_index_keys`](JEI#jei_sort_index_keys), [`jei_server_item_registry`](JEI#jei_server_item_registry) |
| Brewing recipe lookups, updates of JEI's hidden anvil and grindstone menus | covered | not covered |
| Generated anvil and grindstone entries | left out of JEI by default (two options that ship switched on) | kept; Bons and Furious removes no entry from JEI |

Keep Just Enough Freezes if you want its brewing and menu work. Know that its default settings leave the generated enchanting, disenchanting and repair entries out of JEI. Reading the code suggests that only one of the two item-stack caches would do the work when both mods are installed; that was not run.

## Collections Of Optimizations

**Verdict: partly redundant.** Both mods are collections of many separate patches for many mods. Neither replaces the other.

What this rests on: both mods' code was compared and the two were run together (Collections Of Optimizations 4.4, 2 October 2026).

- Four changes are the same in both: the frame-rate limiter before the display update ([`frame_pacing`](Minecraft#frame_pacing)), Architectury's event dispatch ([`architectury_event_dispatch`](Architectury-API#architectury_event_dispatch)), GeckoLib's easing ([`geckolib_primitive_easing`](GeckoLib#geckolib_primitive_easing)) and the magnet query of Alex's Caves ([`alexscaves_magnet_query`](Alexs-Caves#alexscaves_magnet_query)). Since 1.0.27 exactly one copy of each runs. While the other mod's option for it is on, the Bons control steps aside. While it is off, the Bons control applies. One log line per control says which.
- The other methods both mods patch work together, and generated terrain was identical with and without the other mod.
- With 1.0.26 and earlier, the two crashed together with Alex's Caves on the first magnetism tick.

Details are on [[Compatibility and target versions]].

## FastChunkGen

**Verdict: not redundant.** FastChunkGen (by Misanthropy) describes itself as a Forge 1.20.1 port of C2ME: chunk generation on several threads and chunk loading and saving off the main thread. Bons and Furious has nothing like that. If you want threaded chunk generation, you need a mod such as FastChunkGen or C2ME.

A player asked whether the two work together. They do. What this rests on: both were run together on 5 October 2026 (FastChunkGen 0.3 and Bons and Furious 1.0.30 on a Forge 47.4.16 dedicated server, with and without ModernFix 5.27.77). The server started, generated its spawn area and test chunks, answered height and biome queries in the Overworld, the Nether and the End, saved and stopped cleanly. No error came from either mod, and the terrain was the same with and without Bons and Furious.

FastChunkGen brings its own version of two things Bons and Furious also does. In both cases only one of the two does the work:

- **Aquifers.** FastChunkGen changes the same aquifer code, so `vanilla_aquifer_candidate_cache` stands down with one log line, and `vanilla_aquifer_high_air`, which needs it, is idle too.
- **Density functions.** Without ModernFix, FastChunkGen's own density options run and `terrain_density_memo` and `terrain_final_density_reuse` do nothing. In the test their counters stayed at zero. With ModernFix at its default settings the two Bons controls ran as usual.

Nothing needs to be changed in either config.

## LighterCitadel

**Verdict: not redundant.** LighterCitadel (by Misanthropy) changes how Citadel keeps track of entity ticks and a few other internals. Bons and Furious has one control for Citadel, [`citadel_model_vertices`](Citadel#citadel_model_vertices), which is about drawing model boxes. The two change no method in common.

A player asked whether the two work together. They do. What this rests on: the patches of LighterCitadel 1.0 were compared with ours, and both were run together on 5 October 2026 on a dedicated server with Citadel 2.6.1. It started, ticked mobs for 300 ticks and stopped cleanly. The pair was not run on a client.

## Accelerated Rendering

**Verdict: not redundant.** Accelerated Rendering caches entity meshes and moves vertex work to the graphics card. Bons and Furious removes repeated work and allocation on the processor. The two touch a little of the same rendering code and do different jobs.

A player reported that the two crashed. That was true for 1.0.27 together with Oculus: the game crashed when entities were drawn with shaders on. It is fixed in 1.0.30 (see [`oculus_entity_vertex_reuse`](Oculus#oculus_entity_vertex_reuse)). Tested with Accelerated Rendering 1.0.14 and Oculus 1.8.0.

## TaCZ Tweaks

**Verdict: not redundant.** TaCZ Tweaks changes how Timeless and Classics Zero plays. Bons and Furious has two small optimizations for TaCZ's data syncing ([TaCZ](TaCZ)).

A player reported that the game stopped at start with both. That was true for 1.0.27. Since 1.0.30 [`tacz_sync_scope`](TaCZ#tacz_sync_scope) steps aside with one log line while TaCZ Tweaks is installed, and the two start together.

## Your optimization mods

Keep them. Bons and Furious is not a replacement for Embeddium, ImmediatelyFast, ModernFix, FerriteCore, Radium, C2ME, EntityCulling, Oculus or Distant Horizons. It changes code those mods leave as it is, and some code inside them. The whole-pack benchmark kept them installed on both sides of the comparison; see [[Whole-modpack benchmark]] and [[Compatibility and target versions]].

## Single features that are already built in

Some controls do one thing that another mod, another loader's mod or a newer Minecraft version is known for. Bons and Furious has its own version of each, written from the idea and checked against the original code. If you were looking for one of these features on Forge 1.20.1, you already have it.

This does **not** make the named mods redundant. Most of them do far more, and many do not exist for Forge 1.20.1 at all. The pairs below were not run together unless the summary above says so.

| Feature | Known from | Control |
|---|---|---|
| Saved data and player files written by a background writer | BetterAutoSave, Fast Async World Save, Paper | [`vanilla_background_saves`](Minecraft#vanilla_background_saves), [`vanilla_background_level_dat`](Minecraft#vanilla_background_level_dat) |
| One network flush per burst of packets | Krypton, VMP, Paper | [`vanilla_connection_flush_batching`](Minecraft#vanilla_connection_flush_batching) |
| Item merging grouped by item | Lithium | [`vanilla_item_merge_candidates`](Minecraft#vanilla_item_merge_candidates) |
| Turtle-egg and repellent searches that skip empty chunk sections | Lithium, Leaf, Mobtimizations | [`vanilla_turtle_egg_search_sections`](Minecraft#vanilla_turtle_egg_search_sections), [`vanilla_repellent_search_sections`](Minecraft#vanilla_repellent_search_sections) |
| Raycasts without fluid reads | Lithium, Paper | [`vanilla_raycast_fluid_none`](Minecraft#vanilla_raycast_fluid_none) |
| Game events without empty listener registries | Lithium | [`vanilla_game_event_registry_lookup`](Minecraft#vanilla_game_event_registry_lookup) |
| Maps in item frames | Lithium, Paper | [`vanilla_framed_map_holder_scan`](Minecraft#vanilla_framed_map_holder_scan) |
| Long-jump target choice of goats and frogs | Lithium | [`vanilla_long_jump_weighted_pick`](Minecraft#vanilla_long_jump_weighted_pick) |
| Sun-burn check order | Gale, Leaf | [`vanilla_sun_burn_deferred_wet_check`](Minecraft#vanilla_sun_burn_deferred_wet_check) |
| Tag tests by number | Leaf | [`vanilla_tag_membership_ids`](Minecraft#vanilla_tag_membership_ids) |
| Goal selector flags | Paper | [`vanilla_goal_flags_none_disabled`](Minecraft#vanilla_goal_flags_none_disabled) |
| Aquifer candidate table and high-air shortcut | C2ME (unmerged pull requests) | [`vanilla_aquifer_candidate_cache`](Minecraft#vanilla_aquifer_candidate_cache), [`vanilla_aquifer_high_air`](Minecraft#vanilla_aquifer_high_air) |
| Structure terrain blending limited to the pieces in reach | C2ME (pull request), Mojang in Minecraft 26.1.2 | [`vanilla_beardifier_influence_bounds`](Minecraft#vanilla_beardifier_influence_bounds) |
| Biome lookup offsets with a bit mask | Tpsum | [`vanilla_biome_fiddle_mask`](Minecraft#vanilla_biome_fiddle_mask) |
| Three fixes from newer Lithium versions that Radium Re-Reforged 0.14.3 does not have | Lithium 0.14.5, 0.14.8 and 0.25.2 | [`radium_world_border_keep_listeners`](Radium-Re-Reforged#radium_world_border_keep_listeners), [`radium_hash_palette_copy`](Radium-Re-Reforged#radium_hash_palette_copy), [`radium_part_entity_collisions`](Radium-Re-Reforged#radium_part_entity_collisions) |
| Section searches replayed while nothing changed | Sodium 0.6.1, Iris | [`embeddium_search_replay`](Embeddium#embeddium_search_replay), [`oculus_shadow_search_replay`](Oculus#oculus_shadow_search_replay) |
| Draw commands cached and merged, faster translucent sort | Sodium 0.7 | [`embeddium_draw_batch_cache`](Embeddium#embeddium_draw_batch_cache), [`embeddium_merged_draws`](Embeddium#embeddium_merged_draws), [`embeddium_entity_sort_radix`](Embeddium#embeddium_entity_sort_radix) |
| Shadow-pass outline buffer cleared | ImmediatelyFast 1.6.9 and 1.8.5 | [`oculus_shadow_outline_discard`](Oculus#oculus_shadow_outline_discard) |
| JEI search index built with less work | JEIOptimizer, Just Enough Threads | [`jei_baked_index_background_grams`](JEI#jei_baked_index_background_grams), [`jei_sort_index_keys`](JEI#jei_sort_index_keys), [`vanilla_strip_formatting_fast_path`](Minecraft#vanilla_strip_formatting_fast_path) |
| Create funnels and contraption storage | Create for 1.21.1, Create Repair | [`create_single_pass_extraction`](Create#create_single_pass_extraction), [`create_mounted_slot_index`](Create#create_mounted_slot_index), [`create_item_helper_empty_slots`](Create#create_item_helper_empty_slots) |
| Contraption collision boxes in one pass | Create 6.0.9 for 1.21.1, Create Optimized Trains | [`create_collision_single_pass`](Create#create_collision_single_pass) |
| Nearest-partner search of Alex's Mobs | Alex's Mobs: Tweaks | [`alexsmobs_partner_min_scan`](Alexs-Mobs#alexsmobs_partner_min_scan) |
| SlashBlade pose cache | VMD Animation Cache | [`slashblade_motion_update_memo`](SlashBlade-Resharped#slashblade_motion_update_memo) |
| CIT item caches built on first use | HTP CIT Resewn Optimizer (Fabric) | [`citreforged_lazy_stack_caches`](CIT-Reforged#citreforged_lazy_stack_caches) |
| Files of named mods found without searching every jar | lazyyyyy | [`kiwi_manifest_lookup_index`](Kiwi#kiwi_manifest_lookup_index), [`iceandfire_tabula_lookup_index`](Ice-and-Fire#iceandfire_tabula_lookup_index), [`distanthorizons_sql_script_lookup_index`](Distant-Horizons#distanthorizons_sql_script_lookup_index) |

Each control's section names its source under **Idea**. Only the idea was used, never the other mod's code.

## Asking about a mod

Open an issue at [github.com/BonsUnleashed/bons-and-furious/issues](https://github.com/BonsUnleashed/bons-and-furious/issues) with the other mod's name and version and your Bons and Furious version. If the game crashed, add `logs/latest.log` and the crash report. A mod that is not on this page has not been compared yet.
