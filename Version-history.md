# Version history

The mod was developed in September 2026 as *Bons Pure Optimizations* and renamed **Bons and Furious** at 1.0.11 when it absorbed the first companion mod. 1.0.15 is the first public release. Earlier builds existed only in the author's pack; their contents are listed so the *Since* column on the control pages makes sense.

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

Since 1.0.12 every release is a **delta build** on the installed predecessor: every prior JAR entry stays byte-identical except `coremods.json`, `mods.toml`, `MANIFEST.MF` and the default properties, and the build asserts that.

## Folded-in mods

| Former mod | Lineage | Folded at |
|---|---|---|
| Bons Worldgen Compatibility 1.0.0 (2026-09-18) | itself a consolidation of individually patched JARs: `iceandfire-…+ac-dhfix.1/.2`, `structure_gel-…+ac-dhfix.1`, `hostilevillages-…+ac-dhfix.1`, `scuba_gear-…+ac-dhfix.1/.2`, `alexscaves-…+ac-worldgenfix.1` (2026-09-09 to 09-11) | 1.0.11 |
| Bons Valkyrien Fixes 1.0.0 → 1.3.0 (*Bons to Be Afloat*) | itself a companion form of the patched `valkyrienskies-120-2.4.11+ac-review.1…3` and `+ac-terrain.1` JARs and the `trackwork-…+ac-review.2` model repair (2026-09-15 to 09-16), extended by sweeps 5–7 (2026-09-27) | 1.0.15 |

## Why the version stays below 1.1.0

Two other Bons mods declare a **mandatory** dependency on this mod's id with a version ceiling: *Living Engineering* (`bons_pure_optimizations [1.0.1,1.1.0)`) and *Kismet Gigabyte* (`[1.0.0,1.1.0)`). Forge's dependency gate refuses to boot a pack in which a mandatory dependency is outside its declared range, so a 1.1.0 build would break those packs until their ceilings are raised. Releases therefore continue in the 1.0.x line for now.

## Naming

The mod id `bons_pure_optimizations`, the JAR prefix, the config file `config/bons_pure_optimizations.properties`, the JVM properties `bons_pure.disabled.<key>` and the `Bons Pure Optimizations:` log prefix are deliberately unchanged across the rename; dependents and tooling parse them.
