# All controls

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Every key in `config/bons_and_furious.properties` (1.0.15 and earlier: `config/bons_pure_optimizations.properties`) as of 1.0.30, alphabetically, with a link to its detailed section. *Kind* is **opt** for a behaviour-preserving optimization, **fix** for a repair of a reproduced defect, and **change** for an optimization that deliberately alters when or where something happens (each page explains exactly how). *Since* is the release that first shipped the entry. *Side* is BOTH, CLIENT or, for world-generation code that only a server runs (a dedicated server or the integrated server of a singleplayer world), SERVER.

| Key | Target (tested version) | Side | Since | Kind | Details |
|---|---|---|---|---|---|
| `adastra_gravity_primitive` | Ad Astra 1.15.20 | BOTH | 1.0.4 | opt | [Magic, guns and space](Magic-guns-and-space#adastra_gravity_primitive) |
| `alexscaves_equipment_enumeration` | Alex's Caves 2.0.2 | BOTH | 1.0.8 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#alexscaves_equipment_enumeration) |
| `alexscaves_magnet_query` | Alex's Caves 2.0.2 | BOTH | 1.0.2 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#alexscaves_magnet_query) |
| `alexscaves_rare_biome_column_memo` | Alex's Caves 2.0.2 | SERVER | 1.0.28 | opt | [Structures and world generation](Structures-and-world-generation#alexscaves_rare_biome_column_memo) |
| `alexscaves_teletor_generation_context` | Alex's Caves 2.0.2 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#alexscaves_teletor_generation_context) |
| `alexsmobs_crow_scan_palette_check` | Alex's Mobs 1.22.9 | BOTH | 1.0.30 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#alexsmobs_crow_scan_palette_check) |
| `alexsmobs_partner_min_scan` | Alex's Mobs 1.22.9 | BOTH | 1.0.30 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#alexsmobs_partner_min_scan) |
| `almostunified_duplicate_groups` | Almost Unified 0.11.0 | BOTH | 1.0.29 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#almostunified_duplicate_groups) |
| `ambientsounds_biome_match_cache` | AmbientSounds 6.3.8 | CLIENT | 1.0.2 | opt | [AmbientSounds and Presence Footsteps](AmbientSounds-and-Presence-Footsteps#ambientsounds_biome_match_cache) |
| `ambientsounds_dimension_patterns` | AmbientSounds 6.3.8 | CLIENT | 1.0.23 | opt | [AmbientSounds and Presence Footsteps](AmbientSounds-and-Presence-Footsteps#ambientsounds_dimension_patterns) |
| `ambientsounds_terrain_scan_bound` | AmbientSounds 6.3.8 | CLIENT | 1.0.7 | opt | [AmbientSounds and Presence Footsteps](AmbientSounds-and-Presence-Footsteps#ambientsounds_terrain_scan_bound) |
| `architectury_event_dispatch` | Architectury API 9.2.14 | BOTH | 1.0.2 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#architectury_event_dispatch) |
| `ars_direct_perk_snapshots` | Ars Nouveau 4.12.7 | BOTH | 1.0.12 | opt | [Magic, guns and space](Magic-guns-and-space#ars_direct_perk_snapshots) |
| `ars_primitive_mana_discounts` | Ars Nouveau 4.12.7 | BOTH | 1.0.12 | opt | [Magic, guns and space](Magic-guns-and-space#ars_primitive_mana_discounts) |
| `artifacts_living_tick_order` | Artifacts 9.5.16 | BOTH | 1.0.28 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#artifacts_living_tick_order) |
| `bettercombat_offhand_lookup` | Better Combat 1.8.6+1.20.1-forge | BOTH | 1.0.19 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#bettercombat_offhand_lookup) |
| `biomeswevegone_foreign_chunk_skip` | Oh The Biomes We've Gone 1.8.0 | SERVER | 1.0.28 | opt | [Structures and world generation](Structures-and-world-generation#biomeswevegone_foreign_chunk_skip) |
| `bomd_block_cache_presence` | Bosses of Mass Destruction 1.1.2 | BOTH | 1.0.30 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#bomd_block_cache_presence) |
| `butterflies_landing_rule_lookup` | Butterflies 7.10.9 | BOTH | 1.0.13 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#butterflies_landing_rule_lookup) |
| `chunksending_expiry_queue` | ChunkSending 3.7 | BOTH | 1.0.23 | opt | [EntityCulling, ChunkSending and Colorwheel](EntityCulling-ChunkSending-and-Colorwheel#chunksending_expiry_queue) |
| `citadel_model_vertices` | Citadel 2.6.1 | CLIENT | 1.0.28 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#citadel_model_vertices) |
| `citreforged_lazy_stack_caches` | CIT Reforged 1.0.2 | BOTH | 1.0.30 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#citreforged_lazy_stack_caches) |
| `cofh_translucent_renderer_memo` | CoFH Core 11.0.2 | CLIENT | 1.0.28 | opt | [Create and automation](Create-and-automation#cofh_translucent_renderer_memo) |
| `colorwheel_phase_labels` | Colorwheel 1.3.0+mc1.20.1 | CLIENT | 1.0.23 | opt | [EntityCulling, ChunkSending and Colorwheel](EntityCulling-ChunkSending-and-Colorwheel#colorwheel_phase_labels) |
| `cookingforblockheads_compat_reload_once` | Cooking for Blockheads 16.0.15 (Minecraft 1.20.1) | BOTH | 1.0.30 | fix | [Create and automation](Create-and-automation#cookingforblockheads_compat_reload_once) |
| `create_collision_single_pass` | Create 6.0.8 | BOTH | 1.0.30 | opt | [Create and automation](Create-and-automation#create_collision_single_pass) |
| `create_item_helper_empty_slots` | Create 6.0.8 | BOTH | 1.0.30 | opt | [Create and automation](Create-and-automation#create_item_helper_empty_slots) |
| `create_mounted_slot_index` | Create 6.0.8 | BOTH | 1.0.30 | opt | [Create and automation](Create-and-automation#create_mounted_slot_index) |
| `create_single_pass_extraction` | Create 6.0.8 | BOTH | 1.0.30 | opt | [Create and automation](Create-and-automation#create_single_pass_extraction) |
| `crittersandcompanions_red_panda_gate` | Critters and Companions 2.3.5 (Minecraft 1.20.1) | BOTH | 1.0.30 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#crittersandcompanions_red_panda_gate) |
| `crypticfoes_howler_bone_cache` | Cryptic Foes 1.0.4 | BOTH | 1.0.2 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#crypticfoes_howler_bone_cache) |
| `crypticfoes_sound_listener_invariant` | Cryptic Foes 1.0.4 | BOTH | 1.0.21 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#crypticfoes_sound_listener_invariant) |
| `cucumber_tile_dispatch_range_first` | Cucumber 7.0.16 | BOTH | 1.0.28 | opt | [Create and automation](Create-and-automation#cucumber_tile_dispatch_range_first) |
| `curios_foreign_capability_fast_path` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.21 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_foreign_capability_fast_path) |
| `curios_lazy_modifier_map` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.8 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_lazy_modifier_map) |
| `curios_slot_map_lookup` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.6 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_slot_map_lookup) |
| `curios_slotless_tick_skip` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.28 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_slotless_tick_skip) |
| `curios_tag_predicate_keys` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.30 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_tag_predicate_keys) |
| `curios_thread_safe_caches` | Curios API 5.14.1+1.20.1 | BOTH | 1.0.30 | fix | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#curios_thread_safe_caches) |
| `distanthorizons_adjacent_face_skip` | Distant Horizons 3.3.2 | CLIENT | 1.0.29 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_adjacent_face_skip) |
| `distanthorizons_biome_blend_memo` | Distant Horizons 3.3.2 | CLIENT | 1.0.28 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_biome_blend_memo) |
| `distanthorizons_c2me_direct_reads` | Distant Horizons 3.3.2 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.25 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_c2me_direct_reads) |
| `distanthorizons_cloud_pass_invariants` | Distant Horizons 3.3.2 | CLIENT | 1.0.23 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_cloud_pass_invariants) |
| `distanthorizons_cloud_scalars` | Distant Horizons 3.3.2 | BOTH | 1.0.4 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_cloud_scalars) |
| `distanthorizons_ignored_dimension_match` | Distant Horizons 3.3.2 | BOTH | 1.0.6 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_ignored_dimension_match) |
| `distanthorizons_lod_biome_memo` | Distant Horizons 3.3.2 | BOTH | 1.0.28 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_lod_biome_memo) |
| `distanthorizons_pooled_string_index` | Distant Horizons 3.3.2 | BOTH | 1.0.29 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_pooled_string_index) |
| `distanthorizons_quad_sort_keys` | Distant Horizons 3.3.2 | CLIENT | 1.0.29 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_quad_sort_keys) |
| `distanthorizons_render_param_inverse_reuse` | Distant Horizons 3.3.2 | CLIENT | 1.0.21 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_render_param_inverse_reuse) |
| `distanthorizons_rough_surface_xz_cache` | Distant Horizons 3.3.2 | BOTH | 1.0.23 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_rough_surface_xz_cache) |
| `distanthorizons_sql_script_lookup_index` | Distant Horizons 3.3.2 | BOTH | 1.0.30 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_sql_script_lookup_index) |
| `distanthorizons_unlocked_byte_stream` | Distant Horizons 3.3.2 | BOTH | 1.0.29 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_unlocked_byte_stream) |
| `distanthorizons_update_queue_wait` | Distant Horizons 3.3.2 | BOTH | 1.0.26 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_update_queue_wait) |
| `distanthorizons_world_change_biome_reset` | Distant Horizons 3.3.2 | BOTH | 1.0.30 | fix | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_world_change_biome_reset) |
| `distanthorizons_wrapper_air_flag` | Distant Horizons 3.3.2 with Forge 47.4.16 | BOTH | 1.0.29 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#distanthorizons_wrapper_air_flag) |
| `dungeonsdelight_yam_single_add` | Dungeons Delight 1.2.10 | BOTH | 1.0.30 | fix | [Libraries, recipes and menus](Libraries-recipes-and-menus#dungeonsdelight_yam_single_add) |
| `dynamictrees_rot_cycle_guard` | Dynamic Trees 1.20.1-1.4.11 | BOTH | 1.0.30 | fix | [Structures and world generation](Structures-and-world-generation#dynamictrees_rot_cycle_guard) |
| `dynamictrees_thick_shape_memo` | Dynamic Trees 1.20.1-1.4.11 | BOTH | 1.0.30 | opt | [Structures and world generation](Structures-and-world-generation#dynamictrees_thick_shape_memo) |
| `embeddium_direct_upload_preparation` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.14 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_direct_upload_preparation) |
| `embeddium_draw_batch_cache` | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_draw_batch_cache) |
| `embeddium_entity_sort_radix` | Embeddium 0.3.31 | CLIENT | 1.0.30 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_entity_sort_radix) |
| `embeddium_lazy_completed_jobs` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_lazy_completed_jobs) |
| `embeddium_merged_draws` | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_merged_draws) |
| `embeddium_pending_upload_sum` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_pending_upload_sum) |
| `embeddium_search_replay` | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_search_replay) |
| `embeddium_section_cache_prefix_cleanup` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.26 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_section_cache_prefix_cleanup) |
| `embeddium_serializer_lookup_snapshot` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.21 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_serializer_lookup_snapshot) |
| `embeddium_sprite_tick_frame_times` | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.29 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_sprite_tick_frame_times) |
| `embeddium_upload_classification` | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_upload_classification) |
| `embeddium_visible_faces_first` | Embeddium 0.3.31 with Fusion 1.3.14+a | CLIENT | 1.0.26 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_visible_faces_first) |
| `embeddium_weighted_pick_table` | Embeddium 0.3.31 (Minecraft 1.20.1 weighted block models) | CLIENT | 1.0.26 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#embeddium_weighted_pick_table) |
| `emf_block_entity_type_string` | Entity Model Features 3.2.4 | CLIENT | 1.0.21 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#emf_block_entity_type_string) |
| `emf_cube_vertex_vector` | Entity Model Features 3.2.4 | CLIENT | 1.0.29 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#emf_cube_vertex_vector) |
| `emf_hierarchical_id_memo` | Entity Model Features 3.2.4 | CLIENT | 1.0.26 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#emf_hierarchical_id_memo) |
| `emf_variable_index` | Entity Model Features 3.2.4 | CLIENT | 1.0.26 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#emf_variable_index) |
| `entityculling_dirty_cache_reset` | EntityCulling 1.10.5 | CLIENT | 1.0.23 | opt | [EntityCulling, ChunkSending and Colorwheel](EntityCulling-ChunkSending-and-Colorwheel#entityculling_dirty_cache_reset) |
| `etf_sprite_texture_id_memo` | Entity Texture Features 7.1 | CLIENT | 1.0.21 | opt | [Entity Texture Features and Entity Model Features](Entity-Texture-Features-and-Entity-Model-Features#etf_sprite_texture_id_memo) |
| `fancymenu_render_thread_state` | FancyMenu 3.9.14 | CLIENT | 1.0.28 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#fancymenu_render_thread_state) |
| `farmersdelight_overlay_lookup_memo` | Farmer's Delight 1.3.4 (on Forge 47.4.16) | CLIENT | 1.0.30 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#farmersdelight_overlay_lookup_memo) |
| `farmersdelight_tool_action_items` | Farmer's Delight 1.20.1-1.3.4 | BOTH | 1.0.26 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#farmersdelight_tool_action_items) |
| `fdbosses_phase_sphere_local_only` | FD Bosses 3.1.0.3 (Minecraft 1.20.1) | CLIENT | 1.0.30 | fix | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#fdbosses_phase_sphere_local_only) |
| `fdbosses_spawner_presence_gate` | FD Bosses 3.1.0.3 (Minecraft 1.20.1) | BOTH | 1.0.30 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#fdbosses_spawner_presence_gate) |
| `forge_object_holder_pass_index` | Forge 47.4.16 | BOTH | 1.0.29 | opt | [Forge](Forge#forge_object_holder_pass_index) |
| `forge_plain_translation_format` | Forge 47.4.16 | BOTH | 1.0.23 | opt | [Forge](Forge#forge_plain_translation_format) |
| `forge_render_layer_memo` | Forge 47.4.16 with Oculus 1.8.0 | CLIENT | 1.0.23 | opt | [Forge](Forge#forge_render_layer_memo) |
| `forge_status_ping_channel_groups` | Forge 47.4.16 | BOTH | 1.0.23 | opt | [Forge](Forge#forge_status_ping_channel_groups) |
| `forge_status_ping_memo` | Forge 47.4.16 | BOTH | 1.0.29 | opt | [Forge](Forge#forge_status_ping_memo) |
| `fowlplay_air_targets_loaded_only` | Fowl Play 1.1.2+1.20.1-forge | BOTH | 1.0.13 | change | [Mobs, animation and AI](Mobs-animation-and-AI#fowlplay_air_targets_loaded_only) |
| `fowlplay_flock_vectors` | Fowl Play 1.1.2+1.20.1-forge | BOTH | 1.0.1 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#fowlplay_flock_vectors) |
| `frame_pacing` | Minecraft 1.20.1 client | CLIENT | 1.0.5 | change | [Minecraft itself](Minecraft-itself#frame_pacing) |
| `fusion_chunk_layer_id` | Fusion 1.3.14+a | CLIENT | 1.0.26 | opt | [Fusion](Fusion#fusion_chunk_layer_id) |
| `fusion_connection_lookups` | Fusion 1.3.14+a | CLIENT | 1.0.26 | opt | [Fusion](Fusion#fusion_connection_lookups) |
| `geckolib_animation_hashes` | GeckoLib 4.8.4 | BOTH | 1.0.8 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#geckolib_animation_hashes) |
| `geckolib_bone_queue_reuse` | GeckoLib 4.8.4 | BOTH | 1.0.28 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#geckolib_bone_queue_reuse) |
| `geckolib_keyframe_locals` | GeckoLib 4.8.4 | BOTH | 1.0.8 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#geckolib_keyframe_locals) |
| `geckolib_primitive_easing` | GeckoLib 4.8.4 | BOTH | 1.0.6 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#geckolib_primitive_easing) |
| `geckolib_quad_vectors` | GeckoLib 4.8.4 | CLIENT | 1.0.28 | opt | [GeckoLib, Architectury and Curios](GeckoLib-Architectury-and-Curios#geckolib_quad_vectors) |
| `goblins_animation_entity_guard` | Goblins Tyranny 1.2.3 | BOTH | 1.0.14 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#goblins_animation_entity_guard) |
| `goblins_cached_disguise_tag` | Goblins Tyranny 1.2.3 | BOTH | 1.0.14 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#goblins_cached_disguise_tag) |
| `hostilevillages_distant_generation_queue` | Hostile Villages 1.20.1-5.7 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#hostilevillages_distant_generation_queue) |
| `hostilevillages_pending_chunk_queue` | Hostile Villages 1.20.1-5.7 | BOTH | 1.0.24 | fix | [Structures and world generation](Structures-and-world-generation#hostilevillages_pending_chunk_queue) |
| `iceandfire_entity_tag_keys` | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.30 | opt | [Magic, guns and space](Magic-guns-and-space#iceandfire_entity_tag_keys) |
| `iceandfire_lake_guard_region` | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#iceandfire_lake_guard_region) |
| `iceandfire_lazy_reference_lists` | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.12 | opt | [Magic, guns and space](Magic-guns-and-space#iceandfire_lazy_reference_lists) |
| `iceandfire_path_debug_stage_gate` | Ice and Fire 2.1.13-1.20.1-beta-5 | CLIENT | 1.0.30 | opt | [Magic, guns and space](Magic-guns-and-space#iceandfire_path_debug_stage_gate) |
| `iceandfire_pixie_village_difficulty` | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#iceandfire_pixie_village_difficulty) |
| `iceandfire_tabula_lookup_index` | Ice and Fire 2.1.13-1.20.1-beta-5 | CLIENT | 1.0.30 | opt | [Magic, guns and space](Magic-guns-and-space#iceandfire_tabula_lookup_index) |
| `ie_multiblock_sound_replaced` | Immersive Engineering 10.2.0-183 | CLIENT | 1.0.30 | fix | [Create and automation](Create-and-automation#ie_multiblock_sound_replaced) |
| `immediatelyfast_idle_layer_skip` | ImmediatelyFast 1.5.5+1.20.4 (Forge) | CLIENT | 1.0.28 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#immediatelyfast_idle_layer_skip) |
| `immediatelyfast_known_core_shaders` | ImmediatelyFast 1.5.5 | CLIENT | 1.0.22 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#immediatelyfast_known_core_shaders) |
| `immediatelyfast_offset_layer_prefixes` | ImmediatelyFast 1.5.5 | CLIENT | 1.0.14 | opt | [Embeddium and ImmediatelyFast](Embeddium-and-ImmediatelyFast#immediatelyfast_offset_layer_prefixes) |
| `jei_baked_index_background_grams` | JEI 15.59.0.212 | CLIENT | 1.0.30 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#jei_baked_index_background_grams) |
| `jei_server_item_registry` | JEI 15.59.0.212 + Forge 47.4.16 | CLIENT | 1.0.26 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#jei_server_item_registry) |
| `jei_sort_index_keys` | JEI 15.59.0.212 | CLIENT | 1.0.30 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#jei_sort_index_keys) |
| `jei_typed_stack_cache` | JEI 15.59.0.212 | CLIENT | 1.0.26 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#jei_typed_stack_cache) |
| `kiwi_manifest_lookup_index` | Kiwi 11.8.28 | BOTH | 1.0.30 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#kiwi_manifest_lookup_index) |
| `l2library_effect_icon_fast_path` | L2 Library 2.5.1-slim (inside Ars Delight 1.2.2) | CLIENT | 1.0.30 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#l2library_effect_icon_fast_path) |
| `l2library_stop_tracking_noop` | L2 Library 2.5.1 (inside Ars Delight 1.2.2) | BOTH | 1.0.30 | fix | [Libraries, recipes and menus](Libraries-recipes-and-menus#l2library_stop_tracking_noop) |
| `legendary_monsters_camera_null_guard` | Legendary Monsters 2.2.2 | CLIENT | 1.0.30 | fix | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#legendary_monsters_camera_null_guard) |
| `lionfishapi_fluid_walk_scan` | Lionfish API 2.8 (3.0 has the same check) | BOTH | 1.0.30 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#lionfishapi_fluid_walk_scan) |
| `lionfishapi_model_vertices` | LionfishAPI 3.0 (L_Ender's Cataclysm) | CLIENT | 1.0.28 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#lionfishapi_model_vertices) |
| `modernfix_bake_location_order` | ModernFix 5.27.77 | CLIENT | 1.0.30 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#modernfix_bake_location_order) |
| `modernfix_c2me_cache_strongholds` | ModernFix 5.27.77 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#modernfix_c2me_cache_strongholds) |
| `modernfix_cube_bake_memo` | ModernFix 5.27.77 (compact_entity_models) | CLIENT | 1.0.30 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#modernfix_cube_bake_memo) |
| `modernfix_represented_tabs_index` | ModernFix 5.27.77 with JEI 15.59.0.212 | CLIENT | 1.0.30 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#modernfix_represented_tabs_index) |
| `moon_animation_entity_guard` | Under the Moon 1.0.5 | BOTH | 1.0.14 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#moon_animation_entity_guard) |
| `mowziesmobs_capability_handles` | Mowzie's Mobs 1.7.3 | BOTH | 1.0.28 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#mowziesmobs_capability_handles) |
| `mutantmonsters_empty_shoulder_skip` | Mutant Monsters 8.0.7 | BOTH | 1.0.30 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#mutantmonsters_empty_shoulder_skip) |
| `netherdepths_reuse_enchantment_decode` | Nether Depths Upgrade 3.1.5-1.20 | BOTH | 1.0.14 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#netherdepths_reuse_enchantment_decode) |
| `netherexp_antidote_effect_guard` | Jaden's Nether Expansion 2.3.5 | BOTH | 1.0.30 | fix | [Libraries, recipes and menus](Libraries-recipes-and-menus#netherexp_antidote_effect_guard) |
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
| `oculus_shadow_outline_discard` | Oculus 1.8.0 (with or without ImmediatelyFast 1.5.5) | CLIENT | 1.0.30 | fix | [Oculus](Oculus#oculus_shadow_outline_discard) |
| `oculus_shadow_search_replay` | Oculus 1.8.0 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt | [Oculus](Oculus#oculus_shadow_search_replay) |
| `particular_chest_waterlogged_memo` | Particular 1.2.7 | CLIENT | 1.0.30 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#particular_chest_waterlogged_memo) |
| `pehkui_scale_tick_callbacks` | Pehkui 3.8.2 | BOTH | 1.0.28 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#pehkui_scale_tick_callbacks) |
| `pipez_empty_filter_fast_path` | Pipez 1.20.1-1.2.26 | BOTH | 1.0.30 | opt | [Create and automation](Create-and-automation#pipez_empty_filter_fast_path) |
| `pipez_sorted_connections_memo` | Pipez 1.20.1-1.2.26 | BOTH | 1.0.30 | opt | [Create and automation](Create-and-automation#pipez_sorted_connections_memo) |
| `placebo_enchantment_event_skip` | Placebo 8.6.3 | BOTH | 1.0.28 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#placebo_enchantment_event_skip) |
| `presencefootsteps_duplicate_tracking` | Presence Footsteps 1.20.1-1.9.1-beta.1 | CLIENT | 1.0.6 | opt | [AmbientSounds and Presence Footsteps](AmbientSounds-and-Presence-Footsteps#presencefootsteps_duplicate_tracking) |
| `radium_c2me_chunk_access` | Radium Re-Reforged 0.14.3 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_c2me_chunk_access) |
| `radium_c2me_player_chunk_tick` | Radium Re-Reforged 0.14.3 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_c2me_player_chunk_tick) |
| `radium_entity_touchable_memo` | Radium Re-Reforged 0.14.3 | BOTH | 1.0.29 | opt | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_entity_touchable_memo) |
| `radium_experimental_tickets_spawning` | Radium Re-Reforged 0.14.3 | BOTH | 1.0.25 | opt | [Radium ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_experimental_tickets_spawning) |
| `radium_hash_palette_copy` | Radium Re-Reforged 0.14.3 | BOTH | 1.0.30 | fix | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_hash_palette_copy) |
| `radium_part_entity_collisions` | Radium Re-Reforged 0.14.3 | BOTH | 1.0.30 | fix | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_part_entity_collisions) |
| `radium_untrack_chunk_hooks` | Radium Re-Reforged 0.14.3 | BOTH | 1.0.22 | fix | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_untrack_chunk_hooks) |
| `radium_world_border_keep_listeners` | Radium Re-Reforged 0.14.3 | BOTH | 1.0.30 | fix | [Radium, ModernFix and C2ME](Radium-ModernFix-and-C2ME#radium_world_border_keep_listeners) |
| `regionsunexplored_fuel_burn_memo` | Regions Unexplored 0.5.6+1.20.1 | BOTH | 1.0.30 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#regionsunexplored_fuel_burn_memo) |
| `relics_fluid_walk_scan` | Relics 1.20.1-0.8.0.13 | BOTH | 1.0.30 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#relics_fluid_walk_scan) |
| `relics_foreign_capability_fast_path` | Relics 1.20.1-0.8.0.13 | BOTH | 1.0.26 | opt | [JEI Farmers Delight and Relics](JEI-Farmers-Delight-and-Relics#relics_foreign_capability_fast_path) |
| `ribbits_performer_absent_guard` | Ribbits 3.0.2 | BOTH | 1.0.30 | fix | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#ribbits_performer_absent_guard) |
| `ryoamiclights_block_entity_lock_skip` | Ryoamic Lights 0.2.3+mc1.20.1 | CLIENT | 1.0.21 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#ryoamiclights_block_entity_lock_skip) |
| `ryoamiclights_chunk_iteration` | Ryoamic Lights 0.2.3+mc1.20.1 | CLIENT | 1.0.3 | opt | [Distant Horizons and Ryoamic Lights](Distant-Horizons-and-Ryoamic-Lights#ryoamiclights_chunk_iteration) |
| `sakes_structure_check_once` | Sake's Structures 0.2.1 | BOTH | 1.0.13 | opt (function pack) | [Data pack function fixes](Data-pack-function-fixes#sakes_structure_check_once) |
| `scorched_sandcrab_burrow_gate` | Scorched 1.1.3e | BOTH | 1.0.13 | change (function pack) | [Data pack function fixes](Data-pack-function-fixes#scorched_sandcrab_burrow_gate) |
| `scuba_gear_generation_context` | Scuba Gear 1.0.6 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#scuba_gear_generation_context) |
| `simplyswords_config_unchanged_reuse` | Simply Swords 1.56.0-1.20.1 | BOTH | 1.0.30 | opt | [Libraries, recipes and menus](Libraries-recipes-and-menus#simplyswords_config_unchanged_reuse) |
| `slashblade_motion_update_memo` | SlashBlade: Resharped 1.9.65 | CLIENT | 1.0.30 | opt | [Bosses, mobs and model libraries](Bosses-mobs-and-model-libraries#slashblade_motion_update_memo) |
| `sliceanddice_wet_air_gate` | Slice & Dice 3.6.0 | BOTH | 1.0.30 | opt | [Create and automation](Create-and-automation#sliceanddice_wet_air_gate) |
| `spawn_flyless_particle_check` | Spawn 4.0.7 | BOTH | 1.0.29 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#spawn_flyless_particle_check) |
| `spawn_sealife_tick` | Spawn 4.0.7-1.20.1 | BOTH | 1.0.3 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#spawn_sealife_tick) |
| `spawn_sealife_waterlogged_memo` | Spawn 4.0.7 | BOTH | 1.0.30 | opt | [Mobs, animation and AI](Mobs-animation-and-AI#spawn_sealife_waterlogged_memo) |
| `spawn_zombified_flower_floor` | Spawn 4.0.7-1.20.1 | BOTH | 1.0.19 | fix | [Structures and world generation](Structures-and-world-generation#spawn_zombified_flower_floor) |
| `storagedrawers_count_label_memo` | Storage Drawers 12.15.1 | CLIENT | 1.0.28 | opt | [Create and automation](Create-and-automation#storagedrawers_count_label_memo) |
| `storagedrawers_count_sync_holders` | Storage Drawers 1.20.1-12.15.1 | BOTH | 1.0.30 | opt | [Create and automation](Create-and-automation#storagedrawers_count_sync_holders) |
| `structure_gel_lake_guard_region` | Structure Gel API 2.16.2 | BOTH | 1.0.11 | fix | [Structures and world generation](Structures-and-world-generation#structure_gel_lake_guard_region) |
| `structurify_check_memo_slim` | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.30 | opt | [Structures and world generation](Structures-and-world-generation#structurify_check_memo_slim) |
| `structurify_height_cache` | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.2 | opt | [Structures and world generation](Structures-and-world-generation#structurify_height_cache) |
| `structurify_set_data_single_lookup` | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.23 | opt | [Structures and world generation](Structures-and-world-generation#structurify_set_data_single_lookup) |
| `tacz_sync_collections` | TaCZ 1.1.5 | BOTH | 1.0.1 | opt | [Magic, guns and space](Magic-guns-and-space#tacz_sync_collections) |
| `tacz_sync_scope` | TaCZ 1.1.5 | BOTH | 1.0.0 | opt | [Magic, guns and space](Magic-guns-and-space#tacz_sync_scope) |
| `terrablender_lazy_namespace_rules` | TerraBlender 3.0.1.10 | SERVER | 1.0.28 | opt | [Structures and world generation](Structures-and-world-generation#terrablender_lazy_namespace_rules) |
| `terrablender_namespace_rule_memo` | TerraBlender 3.0.1.10 | SERVER | 1.0.28 | opt | [Structures and world generation](Structures-and-world-generation#terrablender_namespace_rule_memo) |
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
| `vanilla_aquifer_candidate_cache` | Minecraft 1.20.1 (Forge 47.4.16; with YUNG's Cave Biomes 2.0.5) | BOTH | 1.0.30 | opt | [Minecraft itself](Minecraft-itself#vanilla_aquifer_candidate_cache) |
| `vanilla_aquifer_high_air` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft itself](Minecraft-itself#vanilla_aquifer_high_air) |
| `vanilla_background_level_dat` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_background_level_dat) |
| `vanilla_background_saves` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_background_saves) |
| `vanilla_beardifier_influence_bounds` | Minecraft 1.20.1 (Forge 47.4.16; with Integrated API, YUNG's API, Moog's Structure Lib, fdbosses, Lithostitched, Valhelsia) | BOTH | 1.0.30 | opt | [Minecraft itself](Minecraft-itself#vanilla_beardifier_influence_bounds) |
| `vanilla_biome_fiddle_mask` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft itself](Minecraft-itself#vanilla_biome_fiddle_mask) |
| `vanilla_block_entity_tick_state` | Minecraft 1.20.1 / Forge 47.4.16 | BOTH | 1.0.25 | opt | [Minecraft itself](Minecraft-itself#vanilla_block_entity_tick_state) |
| `vanilla_block_state_air_flag` | Minecraft 1.20.1 with Forge 47.4.16 | BOTH | 1.0.29 | opt | [Minecraft itself](Minecraft-itself#vanilla_block_state_air_flag) |
| `vanilla_block_ticking_range_memo` | Minecraft 1.20.1 | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_block_ticking_range_memo) |
| `vanilla_camera_fluid_memo` | Minecraft 1.20.1 | CLIENT | 1.0.26 | opt | [Minecraft itself](Minecraft-itself#vanilla_camera_fluid_memo) |
| `vanilla_chunk_status_name_memo` | Minecraft 1.20.1 | BOTH | 1.0.26 | opt | [Minecraft itself](Minecraft-itself#vanilla_chunk_status_name_memo) |
| `vanilla_climate_rtree_flat_bounds` | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_climate_rtree_flat_bounds) |
| `vanilla_climate_sample_repeat` | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_climate_sample_repeat) |
| `vanilla_climate_search_repeat` | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_climate_search_repeat) |
| `vanilla_climate_tree_sort_keys` | Minecraft 1.20.1 | BOTH | 1.0.29 | opt | [Minecraft itself](Minecraft-itself#vanilla_climate_tree_sort_keys) |
| `vanilla_climate_tree_span_bounds` | Minecraft 1.20.1 | BOTH | 1.0.29 | opt | [Minecraft itself](Minecraft-itself#vanilla_climate_tree_span_bounds) |
| `vanilla_connection_flush_batching` | Minecraft 1.20.1 (Forge 47.4.16, Netty 4.1.82) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_connection_flush_batching) |
| `vanilla_cursor_counters` | Minecraft 1.20.1 | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_cursor_counters) |
| `vanilla_data_merge_unchanged` | Minecraft 1.20.1 data commands | BOTH | 1.0.0 | opt | [Minecraft itself](Minecraft-itself#vanilla_data_merge_unchanged) |
| `vanilla_entity_class_count_layer` | Minecraft 1.20.1 | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_entity_class_count_layer) |
| `vanilla_entity_section_x_overflow` | Minecraft 1.20.1 | BOTH | 1.0.30 | fix | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_entity_section_x_overflow) |
| `vanilla_fire_scan_loop` | Minecraft 1.20.1 | BOTH | 1.0.28 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_fire_scan_loop) |
| `vanilla_fog_color_sample_memo` | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_fog_color_sample_memo) |
| `vanilla_framed_map_holder_scan` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_framed_map_holder_scan) |
| `vanilla_game_event_registry_lookup` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_game_event_registry_lookup) |
| `vanilla_goal_flags_none_disabled` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_goal_flags_none_disabled) |
| `vanilla_item_merge_candidates` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_item_merge_candidates) |
| `vanilla_layer_bake_streamless` | Minecraft 1.20.1 | CLIENT | 1.0.30 | opt | [Minecraft itself](Minecraft-itself#vanilla_layer_bake_streamless) |
| `vanilla_long_jump_weighted_pick` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_long_jump_weighted_pick) |
| `vanilla_model_bone_lookup` | Minecraft 1.20.1 client models | CLIENT | 1.0.21 | opt | [Minecraft itself](Minecraft-itself#vanilla_model_bone_lookup) |
| `vanilla_noise_column_cache` | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt | [Minecraft itself](Minecraft-itself#vanilla_noise_column_cache) |
| `vanilla_noise_wrap_presize` | Minecraft 1.20.1 (with or without ModernFix) | BOTH | 1.0.26 | opt | [Minecraft itself](Minecraft-itself#vanilla_noise_wrap_presize) |
| `vanilla_poi_chunk_sections` | Minecraft 1.20.1 | BOTH | 1.0.25 | opt | [Minecraft itself](Minecraft-itself#vanilla_poi_chunk_sections) |
| `vanilla_raycast_fluid_none` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_raycast_fluid_none) |
| `vanilla_repellent_search_sections` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_repellent_search_sections) |
| `vanilla_selector_type_index` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.29 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_selector_type_index) |
| `vanilla_spawn_gate_visibility_memo` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_spawn_gate_visibility_memo) |
| `vanilla_strip_formatting_fast_path` | Minecraft 1.20.1 | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_strip_formatting_fast_path) |
| `vanilla_suffocation_scan_loop` | Minecraft 1.20.1 | BOTH | 1.0.28 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_suffocation_scan_loop) |
| `vanilla_sun_burn_deferred_wet_check` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_sun_burn_deferred_wet_check) |
| `vanilla_tag_membership_ids` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_tag_membership_ids) |
| `vanilla_ticker_range_memo` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_ticker_range_memo) |
| `vanilla_ticking_chunk_memo` | Minecraft 1.20.1 (Forge 47.4.16; with or without ModernFix) | BOTH | 1.0.29 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_ticking_chunk_memo) |
| `vanilla_turtle_egg_search_sections` | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt | [Minecraft: server and entities](Minecraft-server-and-entities#vanilla_turtle_egg_search_sections) |
| `worldgen_empty_beardifier_marker` | Minecraft 1.20.1 world generation (Forge 47.4.16) | SERVER | 1.0.28 | opt | [Minecraft itself](Minecraft-itself#worldgen_empty_beardifier_marker) |
