# Version history

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 82-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

## 1.0.27+mc1.21.1 — 2026-10-03 (Minecraft 1.21.1 / NeoForge)

Separate port of 1.0.27: 82 controls, 13 retired after upstream changes and 32 without compatible targets. Java 21 and NeoForge 21.1.252+. Dedicated-server, Iris with shaders and Embeddium checks passed. No new speed benchmark. [[Minecraft 1.21.1 NeoForge]] · [Release](https://github.com/BonsUnleashed/bons-and-furious/releases/tag/v1.0.27+mc1.21.1).

The mod was developed in September 2026 as *Bons Pure Optimizations* and renamed **Bons and Furious** at 1.0.11 when it absorbed the first companion mod; its technical names followed at 1.0.16 (see [Naming](#naming)). 1.0.15 was the first public release, 1.0.19 the second, 1.0.21 the third and 1.0.23 the fourth and **1.0.26** the fifth; 1.0.16, 1.0.17, 1.0.18, 1.0.20, 1.0.22, 1.0.24 and 1.0.25 were not published separately. Builds before 1.0.15 existed only in the author's pack; their contents are listed so the *Since* column on the control pages makes sense.

| Version | Date | Added | Controls |
|---|---|---|---|
| 1.0.0 | 2026-09-16 | `tacz_sync_scope`, `vanilla_data_merge_unchanged` | 2 |
| 1.0.1 | 2026-09-18 | `tacz_sync_collections`, `fowlplay_flock_vectors` | 4 |
| 1.0.2 | 2026-09-18 | Consolidated adapters: `architectury_event_dispatch`, `structurify_height_cache`, `alexscaves_magnet_query`, `occult_bed_scan_guard`, `crypticfoes_howler_bone_cache`, `ambientsounds_biome_match_cache`, `terrain_density_memo` | 11 |
| 1.0.3 | 2026-09-26 | `spawn_sealife_tick`, `ryoamiclights_chunk_iteration`, the three `engineering_*` controls | 16 |
| 1.0.4 | 2026-09-26 | `oculus_entity_vertex_reuse`, `oculus_program_traversal`, `distanthorizons_cloud_scalars`, `adastra_gravity_primitive` | 20 |
| 1.0.5 | 2026-09-26 | `frame_pacing`; the AmbientSounds biome memo redesigned with weak pattern keys (the 1.0.2 fixed-size cache thrashed with 131–141 live patterns) | 21 |
| 1.0.6 | 2026-09-26 | `curios_slot_map_lookup`, `geckolib_primitive_easing`, `presencefootsteps_duplicate_tracking`, `oculus_shadow_edge_vectors`, `distanthorizons_ignored_dimension_match` | 26 |
| 1.0.7 | 2026-09-27 | `ambientsounds_terrain_scan_bound` | 27 |
| 1.0.8 | 2026-09-27 | `alexscaves_equipment_enumeration`, `oculus_empty_sampler_fast_return`, `curios_lazy_modifier_map`, `geckolib_keyframe_locals`, `geckolib_animation_hashes` | 32 |
| 1.0.9 | 2026-09-27 | **Release hardening**: the atomic apply-or-skip guard on every script, a switch for every control, the config file, every target declared optional with an open version range; no new controls | 32 |
| 1.0.10 | 2026-09-27 | `occult_bed_scan_guard` server path revised: random draw first, `getChunkNow`, no chunk loading | 32 |
| 1.0.11 | 2026-09-27 | Renamed **Bons and Furious**; *Bons Worldgen Compatibility 1.0.0* folded in as six `[FIX]` controls (`hostilevillages_distant_generation_queue`, `iceandfire_lake_guard_region`, `iceandfire_pixie_village_difficulty`, `scuba_gear_generation_context`, `alexscaves_teletor_generation_context`, `structure_gel_lake_guard_region`) | 38 |
| 1.0.12 | 2026-09-27 | Nine of ten batch-5 candidates: `terramity_animation_entity_guard`, `oculus_primitive_uniform_locations`, `oculus_empty_transparency_graphs`, `embeddium_upload_classification`, `embeddium_lazy_completed_jobs`, `ars_primitive_mana_discounts`, `ars_direct_perk_snapshots`, `iceandfire_lazy_reference_lists`, `embeddium_pending_upload_sum` (Embeddium section bounds withheld). Scripts gain exact method fingerprints. | 47 |
| 1.0.13 | 2026-09-27 | `fowlplay_air_targets_loaded_only`, `butterflies_landing_rule_lookup`, and the two data-pack function fixes `scorched_sandcrab_burrow_gate`, `sakes_structure_check_once` (new `FunctionFixPacks` mechanism) | 51 |
| 1.0.14 | 2026-09-27 | Seven of ten batch-6 candidates: `goblins_cached_disguise_tag`, `goblins_animation_entity_guard`, `moon_animation_entity_guard`, `oculus_primitive_buffer_affinities`, `oculus_reuse_empty_graphs`, `embeddium_direct_upload_preparation`, `immediatelyfast_offset_layer_prefixes`, `netherdepths_reuse_enchantment_decode` (sparse draw commands and the ImmediatelyFast fallback lookup withheld) | 59 |
| **1.0.15** | **2026-09-28** | *Bons Valkyrien Fixes 1.3.0* (*Bons to Be Afloat*) folded in as the 15 `valkyrien_*` controls plus the Trackwork model repair; public packaging replaces copied Trackwork geometry and Scorched function text with runtime repairs of the installed resources; restrictive-license adapters ship only added instructions; GPL-3.0-only with upstream notices. **First public release** (GitHub, CurseForge, Modrinth). SHA-256 `1e8046b57a304b58dab66a3b1e634f5b73e767078896ba7f38ee9ba1c0807b38`. | 74 |
| 1.0.16 | 2026-09-28 | `terrain_final_density_reuse`: the second density-graph pass of every `NoiseChunk` reuses what the first pass built (eight fingerprinted coremods on `NoiseChunk.<init>` and seven `DensityFunctions` `mapAll` methods). Ran in the author's pack only; not published. | 75 |
| 1.0.17 | — | Reserved for an AmbientSounds frame-jitter candidate that has not shipped. No public build carries this number. | — |
| 1.0.18 | 2026-09-29 | `terrain_surface_estimate_share`: neighbouring `NoiseChunk`s share their preliminary surface estimates through one audited, bounded table per world generator. Ran in the author's pack only; not published. | 76 |
| **1.0.19** | **2026-09-29** | `spawn_zombified_flower_floor` (Spawn's zombified-flower ground search stops at the world floor: a Distant Horizons generation fix) and `bettercombat_offhand_lookup` (Better Combat's equipment hook returns early for non-offhand slots). **Second public release** (GitHub, CurseForge, Modrinth) and the first that carries the `bons_and_furious` technical names; the public JAR is built from the public 1.0.15 packaging plus the 1.0.16, 1.0.18 and 1.0.19 additions. SHA-256 `32b1e64538ffd0b29ce18e5f3cb07f9a538e3506e6319e36be4f65f75666c1f9`. | 78 |
| 1.0.20 | 2026-09-30 | **Every patch rewritten as a Mixin** (suggested in [issue #1](https://github.com/BonsUnleashed/bons-and-furious/issues/1)): the 93 coremod scripts became 98 fingerprint-guarded mixins with the same all-or-nothing guard per switch; MixinExtras and MixinSquared bundled. One fix from the rewrite: villager level badges back in ImmediatelyFast's own layer order (`immediatelyfast_offset_layer_prefixes`, wrong since 1.0.14). The three `engineering_*` controls moved into Living Engineering 3.0.2. Ran in the author's pack only; not published. | 75 |
| **1.0.21** | **2026-09-30** | Nine optimizations: `distanthorizons_render_param_inverse_reuse`, `ryoamiclights_block_entity_lock_skip`, `curios_foreign_capability_fast_path`, `crypticfoes_sound_listener_invariant`, `embeddium_serializer_lookup_snapshot`, `vanilla_model_bone_lookup`, `emf_block_entity_type_string`, `etf_sprite_texture_id_memo`, `oculus_phase_labels`; two new targets (Entity Texture Features 7.1, Entity Model Features 3.2.4). **Third public release** (GitHub, CurseForge, Modrinth). SHA-256 `335632b1ca59829d95cf3a0c436a955968f1b71df0d6c62e72307bdf9cec1531`. | 84 |
| 1.0.22 | 2026-10-01 | Five options given back where another mod had switched them off: `radium_c2me_chunk_access`, `radium_c2me_player_chunk_tick`, `radium_untrack_chunk_hooks` (a fix: Radium's chunk drops through vanilla's `updateChunkTracking`), `modernfix_c2me_cache_strongholds`, `immediatelyfast_known_core_shaders`; the priority-900 compat plugin. Qualified in the author's pack; not published on its own (1.0.23 contains it byte for byte). | 89 |
| **1.0.23** | **2026-10-01** | Eighteen optimizations from review 8: `vanilla_noise_column_cache`, `vanilla_climate_sample_repeat`, `vanilla_climate_search_repeat`, `vanilla_climate_rtree_flat_bounds`, `vanilla_block_ticking_range_memo`, `vanilla_animate_tick_uniform_biome`, `vanilla_fog_color_sample_memo`, `forge_render_layer_memo`, `forge_status_ping_channel_groups`, `forge_plain_translation_format`, `structurify_set_data_single_lookup`, `distanthorizons_rough_surface_xz_cache`, `distanthorizons_cloud_pass_invariants`, `chunksending_expiry_queue`, `entityculling_dirty_cache_reset`, `oculus_dh_instance_lookup`, `colorwheel_phase_labels`, `ambientsounds_dimension_patterns`; six new targets (Forge itself, Radium Re-Reforged, ModernFix, ChunkSending, EntityCulling, Colorwheel). Every switch now also checked offline against every other mod's mixins and access transformers on the same classes. **Fourth public release** (GitHub, CurseForge, Modrinth). SHA-256 `4c75c6c021d5ca2d0d77e897a9b3d8933bce44e911aa980aae73af6fcfd4346e`. | 107 |
| 1.0.24 | 2026-10-01 | Hostile Villages pending-chunk spawn queue fix; included in 1.0.26. | 108 |
| 1.0.25 | 2026-10-02 | Four compatible performance paths: DH direct chunk reads with C2ME, block-entity state, POI sections and Radium ticket/spawning options; included in 1.0.26. | 112 |
| **1.0.26** | **2026-10-02** | Fifteen new switches for Embeddium, Distant Horizons, EMF, JEI, Farmer's Delight, Fusion, Relics and vanilla; latest 30-run whole-pack benchmark. Fifth public release. SHA-256 `197c939fe6d9d1fa67c05980db327d21eafd371735236ac2b060b57728f78efa`. | 127 |
| **1.0.27** | **2026-10-03** | Compatibility with Collections Of Optimizations 4.4: four controls step aside for its copies of the same patches, or leave them out, so only one copy runs (with 1.0.26, COO plus Alex's Caves crashed). No control added or changed. Sixth public release. SHA-256 `196e7bc1996495537c5e1f4cf8aa34cc6662cdc46600992b950de40ffc9ad0d6`. | 127 |

Since 1.0.12 every release is a **delta build** on the installed predecessor: every prior JAR entry stays byte-identical except `coremods.json`, `mods.toml`, `MANIFEST.MF` and the default properties, and the build asserts that. The 1.0.16 technical rename is an exception: it also renames entries and the former names inside them (see [Naming](#naming)). 1.0.20 ended that scheme: with every patch a mixin, the build compiles the whole tree, and the published 1.0.21 and 1.0.23 JARs are the qualified builds themselves.

## Folded-in mods

| Former mod | Lineage | Folded at |
|---|---|---|
| Bons Worldgen Compatibility 1.0.0 (2026-09-18) | itself a consolidation of individually patched JARs: `iceandfire-…+ac-dhfix.1/.2`, `structure_gel-…+ac-dhfix.1`, `hostilevillages-…+ac-dhfix.1`, `scuba_gear-…+ac-dhfix.1/.2`, `alexscaves-…+ac-worldgenfix.1` (2026-09-09 to 09-11) | 1.0.11 |
| Bons Valkyrien Fixes 1.0.0 → 1.3.0 (*Bons to Be Afloat*) | itself a companion form of the patched `valkyrienskies-120-2.4.11+ac-review.1…3` and `+ac-terrain.1` JARs and the `trackwork-…+ac-review.2` model repair (2026-09-15 to 09-16), extended by sweeps 5–7 (2026-09-27) | 1.0.15 |

## Why the version stays below 1.1.0

*Kismet Gigabyte* declares a **mandatory** dependency on this mod's id with a version ceiling (`bons_and_furious [1.0.0,1.1.0)`; its builds for 1.0.15 and earlier name `bons_pure_optimizations`). *Living Engineering* did the same up to 3.0.1 and dropped the dependency in 3.0.2, when its three optimizations moved into that mod. Forge's dependency gate refuses to boot a pack in which a mandatory dependency is outside its declared range, so a 1.1.0 build would break those packs until their ceilings are raised. Releases therefore continue in the 1.0.x line for now.

## Naming

The display name changed at 1.0.11. The technical names kept the former name through 1.0.15 and follow the display name from 1.0.16 on:

| | 1.0.15 and earlier | 1.0.16 and newer |
|---|---|---|
| Mod id | `bons_pure_optimizations` | `bons_and_furious` |
| JAR | `bons_pure_optimizations-<version>.jar` | `bons_and_furious-<version>.jar` |
| Config file | `config/bons_pure_optimizations.properties` | `config/bons_and_furious.properties` |
| Disable a switch from the JVM | `-Dbons_pure.disabled.<key>=true` | `-Dbons_and_furious.disabled.<key>=true` |
| Older flags | `-Dbons.pure.framePacing`, `-Dbons.pure.ambientHeight` | `-Dbons_and_furious.framePacing`, `-Dbons_and_furious.ambientHeight` |
| Log prefix | `Bons Pure Optimizations` | `Bons and Furious` |
| Mixin configs | `bons_pure_optimizations.mixins.json`, `bons_pure_pacing.mixins.json`, `bons_pure_valkyrien.mixins.json` | `bons_and_furious.mixins.json`, `bons_and_furious_pacing.mixins.json`, `bons_and_furious_valkyrien.mixins.json` |
| Coremod scripts | `bons_pure_optimizations-*.js`, `pureN-*.js` | `bons_and_furious-*.js`, `furiousN-*.js` (1.0.16 to 1.0.19); none from 1.0.20 on, every patch is a mixin |
| Built-in data packs | `bons_pure_optimizations:<key>`, titled `Bons Pure: <title>` | `bons_and_furious:<key>`, titled `Bons and Furious: <title>` |

Updating keeps your switches: the first start of 1.0.16 or newer writes `config/bons_and_furious.properties` from its defaults with every switch the old file set to `false` still `false`, and keeps the old file as `bons_pure_optimizations.properties.migrated`. The old JVM flag spellings are still accepted. Unchanged on purpose: the switch keys, `terrain_efficiency.mixins.json`, `-Dac.terrain.enabled` and the Java package and class names (`bons.pure.*`, `agentcraft.pure.*`, `agentcraft.consolidated.bons_pure_optimizations.*`), which only appear in stack traces. A mod that depends on this one has to name `bons_and_furious` from 1.0.16 on.
