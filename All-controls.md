# All controls

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 82-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Every key in `config/bons_and_furious.properties` (1.0.15 and earlier: `config/bons_pure_optimizations.properties`) as of 1.0.26, alphabetically, with a link to its detailed section. *Kind* is **opt** for a behaviour-preserving optimization, **fix** for a repair of a reproduced defect, and **change** for an optimization that deliberately alters when or where something happens (each page explains exactly how). *Since* is the release that first shipped the entry.

| Key | Target (tested version) | Side | Since | Kind | Details |
|---|---|---|---|---|---|
| `adastra_gravity_primitive` | Ad Astra 1.15.20 | BOTH | 1.0.4 | opt | [Magic, guns and space](Magic-guns-and-space#adastra_gravity_primitive) |
| `alexscaves_equipment_enumeration` | Alex's Caves 2.0.2 | BOTH | 1.0.8 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#alexscaves_equipment_enumeration) |
| `alexscaves_magnet_query` | Alex's Caves 2.0.2 | BOTH | 1.0.2 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#alexscaves_magnet_query) |
| `alexscaves_teletor_generation_context` | Alex's Caves 2.0.2 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#alexscaves_teletor_generation_context) |
| `ambientsounds_biome_match_cache` | AmbientSounds 6.3.8 | CLIENT | 1.0.2 | opt | [AmbientSounds and Presence Footsteps](AmbientSounds-and-Presence-Footsteps#ambientsounds_biome_match_cache) |
| `ambientsounds_dimension_patterns` | AmbientSounds 6.3.8 | CLIENT | 1.0.23 | opt | [AmbientSounds and Presence Footsteps](AmbientSounds-and-Presence-Footsteps#ambientsounds_dimension_patterns) |
| `ambientsounds_terrain_scan_bound` | AmbientSounds 6.3.8 | CLIENT | 1.0.7 | opt | [AmbientSounds and Presence Footsteps](AmbientSounds-and-Presence-Footsteps#ambientsounds_terrain_scan_bound) |
| `architectury_event_dispatch` | Architectury API 9.2.14 | BOTH | 1.0.2 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#architectury_event_dispatch) |
| `ars_direct_perk_snapshots` | Ars Nouveau 4.12.7 | BOTH | 1.0.12 | opt | [Magic, guns and space](Magic-guns-and-space#ars_direct_perk_snapshots) |
| `ars_primitive_mana_discounts` | Ars Nouveau 4.12.7 | BOTH | 1.0.12 | opt | [Magic, guns and space](Magic-guns-and-space#ars_primitive_mana_discounts) |
| `bettercombat_offhand_lookup` | Better Combat 1.8.6+1.20.1-forge | BOTH | 1.0.19 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#bettercombat_offhand_lookup) |
| `butterflies_landing_rule_lookup` | Butterflies 7.10.9 | BOTH | 1.0.13 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#butterflies_landing_rule_lookup) |
| `chunksending_expiry_queue` | ChunkSending 3.7 | BOTH | 1.0.23 | opt | [EntityCulling, ChunkSending and Colorwheel](EntityCulling-ChunkSending-and-Colorwheel#chunksending_expiry_queue) |
| `colorwheel_phase_labels` | Colorwheel 1.3.0+mc1.20.1 | CLIENT | 1.0.23 | opt | [EntityCulling, ChunkSending and Colorwheel](EntityCulling-ChunkSending-and-Colorwheel#colorwheel_phase_labels) |
| `crypticfoes_howler_bone_cache` | Cryptic Foes 1.0.4 | BOTH | 1.0.2 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#crypticfoes_howler_bone_cache) |
| `crypticfoes_sound_listener_invariant` | Cryptic Foes 1.0.4 | BOTH | 1.0.21 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#crypticfoes_sound_listener_invariant) |
| `curios_foreign_capability_fast_path` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.21 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_foreign_capability_fast_path) |
| `curios_lazy_modifier_map` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.8 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_lazy_modifier_map) |
| `curios_slot_map_lookup` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.6 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_slot_map_lookup) |
| `distanthorizons_c2me_direct_reads` | Distant Horizons 3.3.2 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.25 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_c2me_direct_reads) |
| `distanthorizons_cloud_pass_invariants` | Distant Horizons 3.3.2 | CLIENT | 1.0.23 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_cloud_pass_invariants) |
| `distanthorizons_cloud_scalars` | Distant Horizons 3.3.2 | BOTH | 1.0.4 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_cloud_scalars) |
| `distanthorizons_ignored_dimension_match` | Distant Horizons 3.3.2 | BOTH | 1.0.6 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_ignored_dimension_match) |
| `distanthorizons_render_param_inverse_reuse` | Distant Horizons 3.3.2 | CLIENT | 1.0.21 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_render_param_inverse_reuse) |
| `distanthorizons_rough_surface_xz_cache` | Distant Horizons 3.3.2 | BOTH | 1.0.23 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_rough_surface_xz_cache) |
| `distanthorizons_update_queue_wait` | Distant Horizons 3.3.2 | BOTH | 1.0.26 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_update_queue_wait) |
| `embeddium_direct_upload_preparation` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.14 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_direct_upload_preparation) |
| `embeddium_lazy_completed_jobs` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_lazy_completed_jobs) |
| `embeddium_pending_upload_sum` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_pending_upload_sum) |
| `embeddium_section_cache_prefix_cleanup` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.26 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_section_cache_prefix_cleanup) |
| `embeddium_serializer_lookup_snapshot` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.21 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_serializer_lookup_snapshot) |
| `embeddium_upload_classification` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_upload_classification) |
| `embeddium_visible_faces_first` | Embeddium 0.3.31 with Fusion 1.3.14+a | CLIENT | 1.0.26 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_visible_faces_first) |
| `embeddium_weighted_pick_table` | Embeddium 0.3.31 (Minecraft 1.20.1 weighted block models) | CLIENT | 1.0.26 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_weighted_pick_table) |
| `emf_block_entity_type_string` | Entity Model Features 3.2.4 | CLIENT | 1.0.21 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#emf_block_entity_type_string) |
| `emf_hierarchical_id_memo` | Entity Model Features 3.2.4 | CLIENT | 1.0.26 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#emf_hierarchical_id_memo) |
| `emf_variable_index` | Entity Model Features 3.2.4 | CLIENT | 1.0.26 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#emf_variable_index) |
| `entityculling_dirty_cache_reset` | EntityCulling 1.10.5 | CLIENT | 1.0.23 | opt | [EntityCulling, ChunkSending and Colorwheel](EntityCulling-ChunkSending-and-Colorwheel#entityculling_dirty_cache_reset) |
| `etf_sprite_texture_id_memo` | Entity Texture Features 7.1 | CLIENT | 1.0.21 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#etf_sprite_texture_id_memo) |
| `farmersdelight_tool_action_items` | Farmer's Delight 1.20.1-1.3.4 | BOTH | 1.0.26 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#farmersdelight_tool_action_items) |
| `forge_plain_translation_format` | Forge 47.4.16 | BOTH | 1.0.23 | opt | [Forge](Forge#forge_plain_translation_format) |
| `forge_render_layer_memo` | Forge 47.4.16 with Oculus 1.8.0 | CLIENT | 1.0.23 | opt | [Forge](Forge#forge_render_layer_memo) |
| `forge_status_ping_channel_groups` | Forge 47.4.16 | BOTH | 1.0.23 | opt | [Forge](Forge#forge_status_ping_channel_groups) |
| `fowlplay_air_targets_loaded_only` | Fowl Play 1.1.2+1.20.1-forge | BOTH | 1.0.13 | change | [Mobs, animation and AI](Mobs-animation-and-AI#fowlplay_air_targets_loaded_only) |
| `fowlplay_flock_vectors` | Fowl Play 1.1.2+1.20.1-forge | BOTH | 1.0.1 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#fowlplay_flock_vectors) |
| `frame_pacing` | Minecraft 1.20.1 client | CLIENT | 1.0.5 | change | [Minecraft itself](Minecraft-itself#frame_pacing) |
| `fusion_chunk_layer_id` | Fusion 1.3.14+a | CLIENT | 1.0.26 | opt | [Fusion](Fusion#fusion_chunk_layer_id) |
| `fusion_connection_lookups` | Fusion 1.3.14+a | CLIENT | 1.0.26 | opt | [Fusion](Fusion#fusion_connection_lookups) |
| `geckolib_animation_hashes` | GeckoLib 4.8.4 | BOTH | 1.0.8 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#geckolib_animation_hashes) |
| `geckolib_keyframe_locals` | GeckoLib 4.8.4 | BOTH | 1.0.8 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#geckolib_keyframe_locals) |
| `geckolib_primitive_easing` | GeckoLib 4.8.4 | BOTH | 1.0.6 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#geckolib_primitive_easing) |
| `goblins_animation_entity_guard` | Goblins Tyranny 1.2.3 | BOTH | 1.0.14 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#goblins_animation_entity_guard) |
| `goblins_cached_disguise_tag` | Goblins Tyranny 1.2.3 | BOTH | 1.0.14 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#goblins_cached_disguise_tag) |
| `hostilevillages_distant_generation_queue` | Hostile Villages 1.20.1-5.7 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#hostilevillages_distant_generation_queue) |
| `hostilevillages_pending_chunk_queue` | Hostile Villages 1.20.1-5.7 | BOTH | 1.0.24 | fix | [Structures and world generation](Structures-and-world-generation#hostilevillages_pending_chunk_queue) |
| `iceandfire_lake_guard_region` | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#iceandfire_lake_guard_region) |
| `iceandfire_lazy_reference_lists` | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.12 | opt | [Magic, guns and space](Magic-guns-and-space#iceandfire_lazy_reference_lists) |
| `iceandfire_pixie_village_difficulty` | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#iceandfire_pixie_village_difficulty) |
| `immediatelyfast_known_core_shaders` | ImmediatelyFast 1.5.5 | CLIENT | 1.0.22 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#immediatelyfast_known_core_shaders) |
| `immediatelyfast_offset_layer_prefixes` | ImmediatelyFast 1.5.5 | CLIENT | 1.0.14 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#immediatelyfast_offset_layer_prefixes) |
| `jei_server_item_registry` | JEI 15.59.0.212 + Forge 47.4.16 | CLIENT | 1.0.26 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#jei_server_item_registry) |
| `jei_typed_stack_cache` | JEI 15.59.0.212 | CLIENT | 1.0.26 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#jei_typed_stack_cache) |
| `modernfix_c2me_cache_strongholds` | ModernFix 5.27.77 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#modernfix_c2me_cache_strongholds) |
| `moon_animation_entity_guard` | Under the Moon 1.0.5 | BOTH | 1.0.14 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#moon_animation_entity_guard) |
| `netherdepths_reuse_enchantment_decode` | Nether Depths Upgrade 3.1.5-1.20 | BOTH | 1.0.14 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#netherdepths_reuse_enchantment_decode) |
| `occult_bed_scan_guard` | Occult 1.0.0 (Alpha 5) | BOTH | 1.0.2 (1.0.10) | change | [Mobs, animation and AI](Mobs-animation-and-AI#occult_bed_scan_guard) |
| `oculus_dh_instance_lookup` | Oculus 1.8.0 | CLIENT | 1.0.23 | opt | [Oculus](Oculus#oculus_dh_instance_lookup) |
| `oculus_empty_sampler_fast_return` | Oculus 1.8.0 | CLIENT | 1.0.8 | opt | [Oculus](Oculus#oculus_empty_sampler_fast_return) |
| `oculus_empty_transparency_graphs` | Oculus 1.8.0 | CLIENT | 1.0.12 | opt | [Oculus](Oculus#oculus_empty_transparency_graphs) |
| `oculus_entity_vertex_reuse` | Oculus 1.8.0 | CLIENT | 1.0.4 | opt | [Oculus](Oculus#oculus_entity_vertex_reuse) |
| `oculus_phase_labels` | Oculus 1.8.0 | CLIENT | 1.0.21 | opt | [Oculus](Oculus#oculus_phase_labels) |
| `oculus_primitive_buffer_affinities` | Oculus 1.8.0 | CLIENT | 1.0.14 | opt | [Oculus](Oculus#oculus_primitive_buffer_affinities) |
| `oculus_primitive_uniform_locations` | Oculus 1.8.0 | CLIENT | 1.0.12 | opt | [Oculus](Oculus#oculus_primitive_uniform_locations) |
| `oculus_program_traversal` | Oculus 1.8.0 | CLIENT | 1.0.4 | opt | [Oculus](Oculus#oculus_program_traversal) |
| `oculus_reuse_empty_graphs` | Oculus 1.8.0 | CLIENT | 1.0.14 | opt | [Oculus](Oculus#oculus_reuse_empty_graphs) |
| `oculus_shadow_edge_vectors` | Oculus 1.8.0 | CLIENT | 1.0.6 | opt | [Oculus](Oculus#oculus_shadow_edge_vectors) |
| `presencefootsteps_duplicate_tracking` | Presence Footsteps 1.20.1-1.9.1-beta.1 | CLIENT | 1.0.6 | opt | [AmbientSounds and Presence Footsteps](AmbientSounds-and-Presence-Footsteps#presencefootsteps_duplicate_tracking) |
| `radium_c2me_chunk_access` | Radium Re-Reforged 0.14.3 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_c2me_chunk_access) |
| `radium_c2me_player_chunk_tick` | Radium Re-Reforged 0.14.3 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_c2me_player_chunk_tick) |
| `radium_experimental_tickets_spawning` | Radium Re-Reforged 0.14.3 | BOTH | 1.0.25 | opt | [Radium ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_experimental_tickets_spawning) |
| `radium_untrack_chunk_hooks` | Radium Re-Reforged 0.14.3 | BOTH | 1.0.22 | fix | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_untrack_chunk_hooks) |
| `relics_foreign_capability_fast_path` | Relics 1.20.1-0.8.0.13 | BOTH | 1.0.26 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#relics_foreign_capability_fast_path) |
| `ryoamiclights_block_entity_lock_skip` | Ryoamic Lights 0.2.3+mc1.20.1 | CLIENT | 1.0.21 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#ryoamiclights_block_entity_lock_skip) |
| `ryoamiclights_chunk_iteration` | Ryoamic Lights 0.2.3+mc1.20.1 | CLIENT | 1.0.3 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#ryoamiclights_chunk_iteration) |
| `sakes_structure_check_once` | Sake's Structures 0.2.1 | BOTH | 1.0.13 | opt (function pack) | [Data pack function fixes](Data-pack-function-fixes#sakes_structure_check_once) |
| `scorched_sandcrab_burrow_gate` | Scorched 1.1.3e | BOTH | 1.0.13 | change (function pack) | [Data pack function fixes](Data-pack-function-fixes#scorched_sandcrab_burrow_gate) |
| `scuba_gear_generation_context` | Scuba Gear 1.0.6 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#scuba_gear_generation_context) |
| `spawn_sealife_tick` | Spawn 4.0.7-1.20.1 | BOTH | 1.0.3 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#spawn_sealife_tick) |
| `spawn_zombified_flower_floor` | Spawn 4.0.7-1.20.1 | BOTH | 1.0.19 | fix | [Structures and world generation](Structures-and-world-generation#spawn_zombified_flower_floor) |
| `structure_gel_lake_guard_region` | Structure Gel API 2.16.2 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#structure_gel_lake_guard_region) |
| `structurify_height_cache` | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.2 | opt | [Structures and world generation](Structures-and-world-generation#structurify_height_cache) |
| `structurify_set_data_single_lookup` | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.23 | opt | [Structures and world generation](Structures-and-world-generation#structurify_set_data_single_lookup) |
| `tacz_sync_collections` | TaCZ 1.1.5 | BOTH | 1.0.1 | opt | [Magic, guns and space](Magic-guns-and-space#tacz_sync_collections) |
| `tacz_sync_scope` | TaCZ 1.1.5 | BOTH | 1.0.0 | opt | [Magic, guns and space](Magic-guns-and-space#tacz_sync_scope) |
| `terrain_density_memo` | Minecraft 1.20.1 world generation | BOTH | 1.0.2 | opt | [Minecraft itself](Minecraft-itself#terrain_density_memo) |
| `terrain_final_density_reuse` | Minecraft 1.20.1 world generation | BOTH | 1.0.16 | opt | [Minecraft itself](Minecraft-itself#terrain_final_density_reuse) |
| `terrain_surface_estimate_share` | Minecraft 1.20.1 world generation | BOTH | 1.0.18 | opt | [Minecraft itself](Minecraft-itself#terrain_surface_estimate_share) |
| `terramity_animation_entity_guard` | Terramity 0.9.8 | BOTH | 1.0.12 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#terramity_animation_entity_guard) |
| `valkyrien_backoff_nan` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | fix | [Valkyrien Skies](Valkyrien-Skies#valkyrien_backoff_nan) |
| `valkyrien_chunk_bookkeeping` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_chunk_bookkeeping) |
| `valkyrien_chunk_set_version` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_chunk_set_version) |
| `valkyrien_collision_axes` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_collision_axes) |
| `valkyrien_entity_base_tick` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_entity_base_tick) |
| `valkyrien_entity_handlers` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_entity_handlers) |
| `valkyrien_entity_ship_collision` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_entity_ship_collision) |
| `valkyrien_entity_unloads` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_entity_unloads) |
| `valkyrien_render_interpolation` | Valkyrien Skies 2.4.11 | CLIENT | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_render_interpolation) |
| `valkyrien_sculk_vibrations` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | fix | [Valkyrien Skies](Valkyrien-Skies#valkyrien_sculk_vibrations) |
| `valkyrien_ship_lookups` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_ship_lookups) |
| `valkyrien_spawn_distance` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_spawn_distance) |
| `valkyrien_standing_probe` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | opt | [Valkyrien Skies](Valkyrien-Skies#valkyrien_standing_probe) |
| `valkyrien_terrain_snapshot_order` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | fix | [Valkyrien Skies](Valkyrien-Skies#valkyrien_terrain_snapshot_order) |
| `valkyrien_weather_occlusion` | Valkyrien Skies 2.4.11 | BOTH | 1.0.15 | fix | [Valkyrien Skies](Valkyrien-Skies#valkyrien_weather_occlusion) |
| `vanilla_animate_tick_uniform_biome` | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_animate_tick_uniform_biome) |
| `vanilla_block_entity_tick_state` | Minecraft 1.20.1 / Forge 47.4.16 | BOTH | 1.0.25 | opt | [Minecraft itself](Minecraft-itself#vanilla_block_entity_tick_state) |
| `vanilla_block_ticking_range_memo` | Minecraft 1.20.1 | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_block_ticking_range_memo) |
| `vanilla_camera_fluid_memo` | Minecraft 1.20.1 | CLIENT | 1.0.26 | opt | [Minecraft itself](Minecraft-itself#vanilla_camera_fluid_memo) |
| `vanilla_chunk_status_name_memo` | Minecraft 1.20.1 | BOTH | 1.0.26 | opt | [Minecraft itself](Minecraft-itself#vanilla_chunk_status_name_memo) |
| `vanilla_climate_rtree_flat_bounds` | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_climate_rtree_flat_bounds) |
| `vanilla_climate_sample_repeat` | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_climate_sample_repeat) |
| `vanilla_climate_search_repeat` | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_climate_search_repeat) |
| `vanilla_data_merge_unchanged` | Minecraft 1.20.1 data commands | BOTH | 1.0.0 | opt | [Minecraft itself](Minecraft-itself#vanilla_data_merge_unchanged) |
| `vanilla_fog_color_sample_memo` | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_fog_color_sample_memo) |
| `vanilla_model_bone_lookup` | Minecraft 1.20.1 client models | CLIENT | 1.0.21 | opt | [Minecraft itself](Minecraft-itself#vanilla_model_bone_lookup) |
| `vanilla_noise_column_cache` | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_noise_column_cache) |
| `vanilla_noise_wrap_presize` | Minecraft 1.20.1 (with or without ModernFix) | BOTH | 1.0.26 | opt | [Minecraft itself](Minecraft-itself#vanilla_noise_wrap_presize) |
| `vanilla_poi_chunk_sections` | Minecraft 1.20.1 | BOTH | 1.0.25 | opt | [Minecraft itself](Minecraft-itself#vanilla_poi_chunk_sections) |
