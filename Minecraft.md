# Minecraft

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One hundred and thirty-three controls patch vanilla Minecraft 1.20.1 classes (tested on Forge 47.4.28 and 47.4.16, the controls added since 1.0.49 on 47.4.28). They are grouped below: world generation and biomes, the client, and the server with its entities. All but two of the controls before 1.0.49 give the same results as the original code with less repeated work or less memory held: `frame_pacing` deliberately changes when the client waits for its FPS limiter, and `vanilla_entity_section_x_overflow` fixes a crash far from the world origin. `vanilla_background_level_dat` ships switched off. Since 1.0.49 the shared parts of the terrain recipe are prepared once per chunk; attribute, recipe and font lookups, block-range walks and ray tests repeat less work; classes needed just after joining a world are loaded in the background beforehand; entity unloading no longer crashes when a mod changes chunks while it runs; and a fix lets go of closed worlds that four mods keep in memory. Fourteen of the 1.0.49 controls are trade-offs that ship switched off, and one is a gameplay fix that ships switched off: boats survive a fall onto land. Since 1.0.50 two more world-generation controls cut repeated work while a chunk is generated: flat caches remember the columns they computed outside their chunk, and a chunk hands back its climate sampler when it is asked for it a second time. Since 1.1.0 a density term that the noise router multiplies by zero, as Tectonic's switched-off lava tunnels are, is computed only at the points where it could change the sum. Since 1.1.1 additions in the terrain graph borrow their work array instead of allocating a new one, and two switches make the background writer's work cheaper for the server thread: a read or a direct write waits only for the queued saves of its own file, and saved data is recorded without a lock per value. Since 1.1.2 block models find the block states of each blockstate entry through an index while resources load. Since 1.1.3 the smaller copies of textures are made by several threads, an arriving chunk marks its sections for a rebuild once, the bedrock and deepslate bands draw their random number without an object per block, and data-pack selectors for a score that nobody has skip the walk over all entities. Since 1.1.4 a new chunk's biomes are looked up a few times per column, three more controls make data-pack selectors and `execute as` cheaper, sounds start without waiting for the sound thread, and a fix makes threads take turns in the sound engine.

**Jump to:** [World generation and biomes](#world-generation-and-biomes) (35) · [Client](#client) (30) · [Server, entities and general](#server-entities-and-general) (68)

---

## World generation and biomes

The three older terrain controls compose: the memo removes repeated transformation of shared nodes within one traversal, the pass-2 reuse removes the second traversal's rebuilding, and the surface-estimate table removes repeated ground-height scans between neighbouring work areas. Each was measured with the others on. Since 1.0.49 a fourth prepares the parts of the terrain recipe that several places use (the overworld's continents, erosion, depth and terrain shape) once per chunk and hands that result to the other places. Two more cut the memory that loaded structure pieces hold: one shares their block positions, and a trade-off that ships switched off drops the air above the highest block of pieces from mods and data packs, so in new chunks those pieces no longer carve the terrain above them. Since 1.0.50 each flat cache keeps the values it computed for columns outside its chunk, which the aquifer's surface scans, Alex's Caves and YUNG's Cave Biomes ask for again and again, and a chunk makes its climate sampler once although YUNG's Cave Biomes asks for it a second time. Since 1.1.3 the random number for bedrock, for the step from stone to deepslate and for similar bands is worked out directly instead of by a generator made for every block. Since 1.1.4 the biomes of a new chunk are looked up a few times per column, because only the depth below the ground changes with the height there. That control and one each for Lithostitched, Alex's Caves and YUNG's Cave Biomes build on [`vanilla_climate_search_trace`](#vanilla_climate_search_trace), which works out what a left-out look-up would have left behind. Next to an unknown mod that takes part in choosing biomes they switch themselves off.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`basalt_guards_vanilla_first`](#basalt_guards_vanilla_first) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) with Cataclysm, Repurposed Structures, YUNG's Better Dungeons, YUNG's Better Nether Fortresses, Bygone Nether, Moog's Structure Lib, Nether Expansion | BOTH | 1.0.36 | opt |
| [`terrain_density_memo`](#terrain_density_memo) | Minecraft 1.20.1 world generation | BOTH | 1.0.2 | opt |
| [`terrain_final_density_reuse`](#terrain_final_density_reuse) | Minecraft 1.20.1 world generation | BOTH | 1.0.16 | opt |
| [`terrain_router_shared_node_memo`](#terrain_router_shared_node_memo) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`terrain_surface_estimate_share`](#terrain_surface_estimate_share) | Minecraft 1.20.1 world generation | BOTH | 1.0.18 | opt |
| [`vanilla_aquifer_candidate_cache`](#vanilla_aquifer_candidate_cache) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too; with YUNG's Cave Biomes 2.0.5) | BOTH | 1.0.30 | opt |
| [`vanilla_aquifer_high_air`](#vanilla_aquifer_high_air) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_beardifier_influence_bounds`](#vanilla_beardifier_influence_bounds) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too; with Integrated API, YUNG's API, Moog's Structure Lib, fdbosses, Lithostitched, Valhelsia) | BOTH | 1.0.30 | opt |
| [`vanilla_biome_fiddle_mask`](#vanilla_biome_fiddle_mask) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_biome_fill_columns`](#vanilla_biome_fill_columns) | Minecraft 1.20.1 | BOTH | 1.1.4 | opt |
| [`vanilla_chunk_climate_sampler_reuse`](#vanilla_chunk_climate_sampler_reuse) | Minecraft 1.20.1 | BOTH | 1.0.50 | opt |
| [`vanilla_climate_last_result_weak`](#vanilla_climate_last_result_weak) | Minecraft (biome lookups and world generation) 1.20.1 | BOTH | 1.0.36 | fix |
| [`vanilla_climate_rtree_flat_bounds`](#vanilla_climate_rtree_flat_bounds) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_sample_repeat`](#vanilla_climate_sample_repeat) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_sample_xz_parts`](#vanilla_climate_sample_xz_parts) | Minecraft (world generation) 1.20.1 | BOTH | 1.0.32 | opt |
| [`vanilla_climate_search_distance_reuse`](#vanilla_climate_search_distance_reuse) | Minecraft 1.20.1 | BOTH | 1.0.46 | opt |
| [`vanilla_climate_search_repeat`](#vanilla_climate_search_repeat) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_search_trace`](#vanilla_climate_search_trace) | Minecraft 1.20.1 | BOTH | 1.1.4 | opt |
| [`vanilla_climate_tree_sort_keys`](#vanilla_climate_tree_sort_keys) | Minecraft 1.20.1 | BOTH | 1.0.29 | opt |
| [`vanilla_climate_tree_span_bounds`](#vanilla_climate_tree_span_bounds) | Minecraft 1.20.1 | BOTH | 1.0.29 | opt |
| [`vanilla_density_add_scratch`](#vanilla_density_add_scratch) | Minecraft 1.20.1 | BOTH | 1.1.1 | opt |
| [`vanilla_density_zero_term_skip`](#vanilla_density_zero_term_skip) | Minecraft 1.20.1 | BOTH | 1.1.0 | opt |
| [`vanilla_flat_cache_outside_columns`](#vanilla_flat_cache_outside_columns) | Minecraft 1.20.1 | BOTH | 1.0.50 | opt |
| [`vanilla_noise_column_cache`](#vanilla_noise_column_cache) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_noise_column_cell_fill`](#vanilla_noise_column_cell_fill) | Minecraft (world generation) 1.20.1 | BOTH | 1.0.36 | opt |
| [`vanilla_noise_column_summary`](#vanilla_noise_column_summary) | Minecraft (world generation) 1.20.1 | BOTH | 1.0.36 | opt |
| [`vanilla_noise_corner_share`](#vanilla_noise_corner_share) | Minecraft (world generation) 1.20.1 | BOTH | 1.0.36 | opt |
| [`vanilla_noise_gradient_table`](#vanilla_noise_gradient_table) | Minecraft 1.20.1 without C2ME | BOTH | 1.0.44 | opt |
| [`vanilla_noise_wrap_presize`](#vanilla_noise_wrap_presize) | Minecraft 1.20.1 (with or without ModernFix) | BOTH | 1.0.26 | opt |
| [`vanilla_structure_ring_search`](#vanilla_structure_ring_search) | Minecraft 1.20.1 | BOTH | 1.0.36 | opt |
| [`vanilla_structure_template_hits`](#vanilla_structure_template_hits) | Minecraft 1.20.1 (Forge 47.4.16), with or without ModernFix 5.27.77 | BOTH | 1.0.36 | opt |
| [`vanilla_template_position_share`](#vanilla_template_position_share) | Minecraft 1.20.1 | SERVER | 1.0.49 | opt |
| [`vanilla_template_top_air_trim`](#vanilla_template_top_air_trim) | Minecraft 1.20.1 | SERVER | 1.0.49 | change |
| [`vanilla_vertical_gradient_random`](#vanilla_vertical_gradient_random) | Minecraft 1.20.1 (Forge 47.4.28) | BOTH | 1.1.3 | opt |
| [`worldgen_empty_beardifier_marker`](#worldgen_empty_beardifier_marker) | Minecraft 1.20.1 world generation (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.28 | opt |

---

### terrain_density_memo

**Target:** Minecraft 1.20.1 world generation · **Side:** BOTH · **Since:** 1.0.2 · **Kind:** optimization
**Patched:** `net.minecraft.world.level.levelgen.NoiseChunk` (router mapping) and `DensityFunctions$HolderHolder.mapAll` via the Mixins `NoiseChunkMixin` and `HolderHolderMixin` in `terrain_efficiency.mixins.json`; helper [`agentcraft.terrain.MemoizingVisitor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/terrain/MemoizingVisitor.java)

**What upstream did.** Every `NoiseChunk` (one per chunk column being prepared) re-maps the world's density-function graph through a visitor so that noise functions are wired to that chunk's coordinates. The graph is a DAG in which `HolderHolder` nodes (references to registry-held functions) are shared by many parents. Vanilla's visitor transforms each shared node again every time it is reached, so one traversal transforms the same sub-graph many times and allocates a fresh copy each time.

**What the patch does.** The visitor used during one `NoiseChunk` preparation is wrapped in an identity-keyed memo: the first time a shared node is reached it is transformed and remembered; every later reference within the same traversal reuses that result. The memo belongs to exactly one traversal and is discarded with it. It is never shared between chunks, worlds, seeds or worker threads, so there is no cross-chunk state and nothing to invalidate.

**What stays the same.** The noise math, the coordinates, the terrain settings, random-number consumption, structure and feature decisions, and ModernFix's own wrapper cache (which sits at a different layer and is left intact). Every block state generated was compared with the unpatched generator.

**Measured.** Per-thread CPU **−56.3 %** and allocation **−59.6 % (1.474 GB → 0.595 GB)** for 64 Overworld base-column queries in three warmed ABBA trials. In one host-confounded trial, 144 requested FULL chunks generated in 70.7 s versus 96.0 s. Equivalence: 2,496,115 native assertions equal, including 2,457,600 block states. This is a measurement of terrain *preparation*; it is not a claim about total world-generation speed.

**Switching it off.** Also honours the legacy property `-Dac.terrain.enabled=false`, which the loader sets when the key is `false`.

**Since 1.0.33.** When another mod also changes the call inside the `NoiseChunk` constructor that this control prepares, the control steps aside with one log line that names that mod's mixin, and the constructor runs as with the switch off. With 1.0.30 the game crashed while a world was being created next to the c2meforge port of C2ME (tested 0.2.0-forge.9.8). Where no other mod touches that call, nothing changes.

**Since 1.0.36.** Collections Of Optimizations 4.6 memoizes the same holder mapping in its density-graph reuse and has no option of its own for it, so while COO 4.6 is installed this switch steps aside. One log line says so.

---

### terrain_final_density_reuse

**Target:** Minecraft 1.20.1 world generation · **Side:** BOTH · **Since:** 1.0.16 · **Kind:** optimization
**Patched:** `net.minecraft.world.level.levelgen.NoiseChunk.<init>` plus the `mapAll` methods of `DensityFunctions$Ap2`, `RangeChoice`, `BlendDensity`, `WeirdScaledSampler`, `ShiftedNoise`, `Spline` and the `MarkerOrMarked` default, through the mixins `NoiseChunkFinalDensityMixin`, `MarkerOrMarkedReuseMixin` and `DensityRecordReuseMixin` (1.0.19 and earlier: the eight coremod scripts `furious16-terrain-*.js`; every replaced method is fingerprinted); helper [`bons.pure.terrain.FinalDensityReuse`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/terrain/FinalDensityReuse.java)
**Mixins (since 1.0.20):** [`DensityRecordReuseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/DensityRecordReuseMixin.java), [`MarkerOrMarkedReuseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/MarkerOrMarkedReuseMixin.java), [`NoiseChunkFinalDensityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/NoiseChunkFinalDensityMixin.java)

**What upstream did.** Minecraft works out terrain shape from a large graph of density functions. Before a `NoiseChunk` can use that graph for its area it prepares it in two passes: the constructor maps the noise router with its *wrap* visitor (pass 1), then maps `cacheAllInCell(add(finalDensity, beardifier))` with a fresh wrap visitor (pass 2). Pass 2 walks the already-mapped final density again: every record and spline is rebuilt, hashed down its whole subtree and looked up in the wrap table, and the lookup hands back the very object pass 1 produced. All that rebuilding and hashing happens once per `NoiseChunk`, that is once per generated chunk and once per single-column height query.

**What the patch does.** The pass-2 visitor is wrapped, and each `mapAll` that goes through the wrap table asks the helper first. A node is returned unchanged **exactly when vanilla would return that same object**: it is the value of a table entry that maps it to itself (or, for a `NoiseChunk` cache, of the marker entry that created it) and every child maps to an equal result, so vanilla's rebuilt copy would equal that key and the lookup would return the node. `Mapped`, `Clamp` and `MulOrAdd` never go through the table in vanilla (it returns a fresh equal copy), so they keep running their own code. Everything else runs vanilla code: other mods' density functions, nodes that are new in pass 2, and per-chunk objects such as Bumblezone's biome noise.

**What stays the same.** The resulting graph, its caches and the wrap table come out the same object for object; only the hashing, equality checks and rebuilding of unchanged nodes are skipped. Noise math, coordinates, terrain settings, random draws, and structure and feature decisions are untouched. The oracle checked every node marked reusable against vanilla re-mapping the same object in the same `NoiseChunk` (Overworld 4,656 nodes, Nether 2,028, End 264, plus 19 modded dimensions): always the identical object, wrap table unchanged. Base columns, all six heightmaps and complete noise volumes (1,081,344 Overworld blocks, 393,216 each in the Nether and the End, more in modded dimensions) were identical with the switch on and off, including 24 parallel column queries; 28,285 assertions per fixture run. The helper reads the protected records through method handles and switches itself off if they do not match the expected shapes.

**Measured** (Overworld, ABBA in one JVM, thread CPU and allocation per item, with `terrain_density_memo` on in both arms):

| Operation | Switch off | Switch on | Change |
|---|---:|---:|---|
| `NoiseChunk` construction | 10.35 ms, 8.4 MB | 0.89 ms, 0.40 MB | **−91 %** CPU, −95 % allocation |
| One-column height query (structure placement) | 17.7 ms, 9.3 MB | 8.3 ms, 1.3 MB | **−53 %** CPU, −86 % allocation |
| Full-chunk noise fill | 77 ms, 19.9 MB | 69 ms, 11.9 MB | −10 to −13 % CPU, −40 % allocation |

In a generation-worker recording of the reference pack, pass 2 was 22.7 % of worker CPU, so roughly a fifth less CPU can be expected in chunk generation wherever structures are placed, exploration and Distant Horizons LOD generation included. This is not a measured whole-world speed or TPS figure: chunk generation in that pack was found latency-bound (C2ME workers idle 56–74 %), so wall-clock gains can be smaller than CPU gains.

**Switching it off.** `terrain_final_density_reuse=false`, or `-Dbons_and_furious.finalDensityReuse=false`. `-Dbons_and_furious.finalDensityReuse.metrics=true` logs reuse counters (fixture use).

**Since 1.0.33.** When another mod also changes the call inside the `NoiseChunk` constructor that this control prepares, the control steps aside with one log line that names that mod's mixin, and the constructor runs as with the switch off. With 1.0.30 the game crashed while a world was being created next to the c2meforge port of C2ME (tested 0.2.0-forge.9.8). Where no other mod touches that call, nothing changes. Next to Bye Pregen 1.1.2.4 it keeps working: that mod changes the same call but hands this control's part on, and one log line says so.

**Since 1.0.36.** With Collections Of Optimizations 4.6 installed, its option `vanilla.reuseNoiseChunkDensityGraph` reuses the same density graph. While that option is on, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

---

### terrain_surface_estimate_share

**Target:** Minecraft 1.20.1 world generation · **Side:** BOTH · **Since:** 1.0.18 · **Kind:** optimization
**Patched:** `net.minecraft.world.level.levelgen.NoiseChunk.computePreliminarySurfaceLevel(long)` (SRG `m_198249_`) through `furious18-terrain-SurfaceEstimate.js` (exact fingerprint); helper [`bons.pure.terrain.SurfaceEstimateShare`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/terrain/SurfaceEstimateShare.java)
**Mixin (since 1.0.20):** [`NoiseChunkSurfaceEstimateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/NoiseChunkSurfaceEstimateMixin.java)

**What upstream did.** When the aquifer decides whether an underground cavity holds air, water or lava, and when surface rules run, they first ask the `NoiseChunk` for the *preliminary surface level* of a column. The `NoiseChunk` answers by evaluating the initial density from the top of the world downwards in cell-height steps until it exceeds 0.390625, often more than 100 evaluations, and remembers the answer only in its own per-instance table, which dies with it. One `NoiseChunk` exists per generated chunk and one per single-column height query, which structure placement issues constantly, so neighbouring work areas scanned the same columns again and again: in the reference pack, 349,843 estimates for only 13,692 distinct columns while generating 144 chunks, 25.6 per column.

**What the patch does.** On a miss in the `NoiseChunk`'s own table (which is kept), the helper consults one shared table per world generator and noise settings: a bounded, lock-free, direct-mapped table of 2¹⁶ immutable entries (about 2 MB when full), keyed by the aquifer's `PositionalRandomFactory` **by identity** (that factory is a value record whose equality depends only on the seed, so an equality key would merge dimensions that share a seed), held behind weak references so unloaded worlds are collected. Sharing happens only where the answer provably cannot depend on which work area asks, that is when all of these hold: the `NoiseChunk` has no terrain blending (`Blender.empty()`); it uses the noise-based aquifer; and an audit of the initial density graph, run once per world generator, finds only vanilla density-function types and no `flat_cache` / `cache_2d` subtree that reads y (such caches are read at y = 0 inside a `NoiseChunk` and at the real y outside it, and the two agree only for x/z-only functions). Everywhere else the original code runs. In the reference pack sharing is active in 3 of 22 noise dimensions (the Overworld, The Afterdark and The Graveyard's *past*); the Nether is **refused** because one `cache_2d` in its router reads y, and the remaining dimensions have aquifers off and never reach the table.

**What stays the same.** In every dimension, a value stored by one work area and served to a differently placed one equalled a fresh vanilla scan with sharing off. Complete noise volumes including aquifer fluids (1,081,344 Overworld blocks, 393,216 each in the Nether and the End, more in modded dimensions), base columns and all six heightmaps were identical with sharing on and off, and 64 parallel column queries on 8 threads (racing on an empty table, then reading it) came out identical; 1,404 assertions per fixture run.

**Measured.** Same rig, seed and 144-chunk Overworld generation, `terrain_final_density_reuse` on in every run:

| Run | Switch | Wall time | Estimates computed |
|---|---|---:|---:|
| two runs before the switch existed, and one control with it off | off | 151.1 s, 174.5 s, 161.8 s (mean 162 s) | 349,594 to 349,843 |
| five runs with the switch on | on | 74, 88.5, 81.8, 53.9, 76.0 s (mean 75 s) | **16,440 to 16,494** (95.3 % served from the table) |

Other sessions' test servers shared the machine during every run, so single wall times are noisy; every run with the switch off landed at 151–175 s and every run with it on at 54–89 s, about **half the wall time for this workload**. Focused ABBA measurements inside one JVM (thread CPU): clustered height queries in the structure-placement pattern **−44 to −45 %** on top of 1.0.16. Full-chunk noise fills measured in isolation show no gain (a chunk's own table already deduplicates estimates within the chunk; the shared-table check adds well under a microsecond to each roughly 0.4 ms scan). This is not a TPS figure. Distant Horizons' LOD generation runs the same structure code, so it benefits too.

**Switching it off.** `terrain_surface_estimate_share=false`, or `-Dbons_and_furious.surfaceEstimateShare=false`. `-Dbons_and_furious.surfaceEstimateShare.metrics=true` logs hit, miss and bypass counters (fixture use).

**Since 1.0.34.** The check of a world generator also looks inside a `weird_scaled_sampler`'s input for function types of other mods, and refuses a terrain with a beardifier (each chunk's own structure terrain adaptation). Either keeps the original code for that world generator.

**Since 1.0.36.** With Collections Of Optimizations 4.6 installed, its option `vanilla.shareSurfaceEstimates` shares the same estimates. While that option is on, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

---

### vanilla_noise_column_cache

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`ColumnHeightShareMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/ColumnHeightShareMixin.java) · **Helper:** [`bons.furious.patch.terrain.ColumnHeightShare`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/terrain/ColumnHeightShare.java)
**Patched:** `NoiseBasedChunkGenerator`, the two column height query methods (`getBaseHeight` and the column iteration behind it)

**What upstream did.** Structure placement asks the noise generator for ground heights constantly, and each query builds a `NoiseChunk` for one column and fills its corner densities over the full world height. While this pack generated, 21 % of the queries asked again for a column already answered with the same heightmap type, three quarters of them from another worker thread.

**What the patch does.** A query reads no world state (no terrain blending, no structures), so its height is a function of the world generator, the build height, the column and the heightmap type. Answered heights are kept in a bounded table per world generator (2^16 entries) and reused. A generator keeps the original code when its noise router contains another mod's density function type (Tectonic's `Invert` is reviewed and bound to its class hash by `DensityAudit`), when it is not the vanilla noise generator class, or when BetterEnd fills its slices. The first 256 reuses of every world, then one in 4,096, are recomputed and compared instead of served; a difference switches the table off for that generator and logs it.

**What stays the same.** Every height: in game 400 queries in each of 13 noise dimensions, at two places, were identical to the original, and the self-check never fired. Lookups served from the table skip the whole `NoiseChunk` build; the first query of a column still does it.

**Measured.** Pregenerating 512 chunks on the dedicated server, the table served 968 of 16,220 overworld queries (6 %, less than review 8's 21 % repeat estimate, which counted all threads over a longer session). An overworld column costs 3.5-4.7 ms here (Tectonic terrain), which a served query skips.

---

### vanilla_climate_sample_repeat

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`ClimateSampleRepeatMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/ClimateSampleRepeatMixin.java) · **Helper:** [`bons.furious.patch.terrain.ClimateRepeat`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/terrain/ClimateRepeat.java)
**Patched:** `Climate$Sampler.sample`

**What upstream did.** A biome lookup in this pack samples the climate at the same position several times in a row: Alex's Caves, ElysiumAPI, TerraBlender and vanilla each evaluate the six climate density functions there. 32.8 % of all samples repeated the previous sample of the same thread while generating.

**What the patch does.** Each thread remembers its last sampler, position and result and returns that immutable result for the same sampler and position. A sampler whose density functions include another mod's type is never served from memory (the same audit as the column table).

**What stays the same.** The sample values: 3,000 samples and 9,000 repeats identical in the offline mixed-class test, and in game every dimension's sampler (28 levels, 3,000 samples each) matched the original, overworld included.

**Measured.** A repeated sample 6.8 → 2.3 µs. Samples were 13.3 % of world-generation worker time in review 8; pregenerating 512 chunks served 3.5 million repeats.

**Since 1.0.34.** The values this control keeps on a record class are skipped by Gson. Up to 1.0.33 a mod that saves such a record with Gson failed with a `NoSuchMethodException`, because Gson asks a record for an accessor for every field it holds (reported with Dragon Mounts Remastered on Minecraft 1.21.1; no case is confirmed on Forge 1.20.1). Nothing else changes.

---

### vanilla_climate_search_repeat

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`ClimateSearchRepeatMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/ClimateSearchRepeatMixin.java) · **Helper:** [`bons.furious.patch.terrain.ClimateRepeat`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/terrain/ClimateRepeat.java)
**Patched:** `Climate$RTree.search` and the `SubTree` / `Leaf` search steps

**What upstream did.** After a climate sample the biome lookup chain searches a climate tree, and 30.7 % of the searches repeated the previous search of the same thread with an equal target. A search starts from the leaf the thread found last and stores the leaf it finds.

**What the patch does.** Each thread remembers its last tree, metric, target and result and returns the result for an identical next search, leaving the thread's remembered leaf exactly as the search would (right after a search for a target that leaf is the target's answer, and searching again from it finds and stores the same leaf).

**What stays the same.** The result and the per-thread leaf state: 9,000 searches identical in the mixed class, including the thread's last-result state; in game 2,000 searches per biome tree matched the original.

**Measured.** Searches were 5.9 % of worker time; pregenerating 512 chunks served 3.2 million repeats.

---

### vanilla_climate_rtree_flat_bounds

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`ClimateNodeBoundsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/ClimateNodeBoundsMixin.java)
**Patched:** `Climate$RTree$Node.distance` and the node constructor (an `@Overwrite` written from the behaviour; the body is our own flat-array computation)

**What upstream did.** Every node a biome search visits computes the squared distance from the target to its seven climate ranges, reading each range from its own `Parameter` object.

**What the patch does.** Each node also keeps the fourteen bounds in one `long` array, filled from the same parameters when the node is built, and the distance is the same integer sum read from that array. TerraBlender's and ElysiumAPI's access transformers make these node methods public, so the overwrite conforms its visibility to the installed class.

**What stays the same.** Every node distance equals `Parameter.distance`: 9,112 nodes × 1,500 targets offline (a third with random 64-bit values) and every dimension's tree in game.

**Measured.** 9.6-10.3 → 7.6-8.5 ns per node; node distances were 5.0 % of worker time.

**Since 1.0.30.** Nodes with equal bounds share one array: the region trees of a modded overworld repeat the same climate ranges. In the reference pack's dedicated server 228,371 arrays (29.2 MB) became 19,154 (2.5 MB), with 1,080,600 node distances and 115,500 searches identical with sharing as without it.

**Since 1.0.33.** The replaced method is declared public, which is what Biolith's access transformer asks for. Up to 1.0.30 it was declared protected, as in Minecraft itself, and that took back Biolith's change: with Biolith installed the first biome lookup of a new world failed with an `IllegalAccessError` and the game crashed. The computation is unchanged, and terrain is the same with the control on and off.

---

### vanilla_noise_wrap_presize

**Since:** 1.0.26 · **Target:** Minecraft 1.20.1 (with or without ModernFix) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`NoiseChunkWrapPresizeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/NoiseChunkWrapPresizeMixin.java), [`RandomStateWrapSizeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/RandomStateWrapSizeMixin.java)

Every NoiseChunk (one per generated chunk and one per terrain-height query) wraps the noise router through a private table of the density functions it has already wrapped. ModernFix's perf.worldgen_allocation makes it a default-size fastutil map, which re-hashes every key each time it grows, and the keys are density records whose hash codes walk their whole subtree. The still-empty table is now replaced by one of the same class sized for the entry count the previous NoiseChunk of the same world reached. Same keys, same values, same objects; the table is never iterated by the game (Bons and Furious' own terrain_final_density_reuse reads it order-independently).

**Measured:** offline on vanilla's overworld with ModernFix's table, 300 table pairs (class, size, keys) and 1,200 heights identical with the switch off and on; median of 20 rounds 543 -> 482 us per NoiseChunk and 1,314 -> 1,214 us per height query. The growth re-hashing was 2.0-2.3% of world-generation worker time.

**Since 1.0.33.** When another mod also changes the call inside the `NoiseChunk` constructor that this control prepares, the control steps aside with one log line that names that mod's mixin, and the constructor runs as with the switch off. With 1.0.30 the game crashed while a world was being created next to the c2meforge port of C2ME (tested 0.2.0-forge.9.8). Where no other mod touches that call, nothing changes.

---

### worldgen_empty_beardifier_marker

**Since:** 1.0.28 · **Target:** Minecraft 1.20.1 world generation (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BeardifierEmptyFillMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/beardifier/BeardifierEmptyFillMixin.java), [`NoiseChunkFillStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/beardifier/NoiseChunkFillStateAccessor.java), [`CreateNoiseChunkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/beardifier/CreateNoiseChunkMixin.java)

**Empty beardifier filled without a per-block loop.** Every generated chunk asks its beardifier (structure terrain adaptation) for a value at every block: 98,304 calls in a vanilla-height chunk, 196,608 in a 768-high one, each through a megamorphic call plus the handlers mods such as Integrated API, YUNG's API and Moog's Structure Lib inject into it. Most chunks have no structure piece near them and every one of those calls returns +0.0. The switch flags such a beardifier once per chunk, right after it is built, and only when that is provable: vanilla's piece and junction lists and every adaptation list those mods keep are empty, and every mod that changes the beardifier is a build whose code was read (checked once per run by the SHA-256 of its class files; unknown code anywhere and the switch stands down with one log line). A flagged beardifier fills its cache cells with +0.0 directly and leaves the noise chunk in the state the loop leaves it in. Same object, same bounds, same values for every block; chunks with structures run the original code unchanged.

**Measured:** 7.2 ns -> 0.06 ns per block on real classes (0.7 ms saved per vanilla-height chunk, 1.4 ms per 768-high chunk; in-game JFR before: 1.9-2.6% of world generation worker time); identical blocks, heightmaps and post-processing lists for 150 whole chunks with and without structures, 63,562 checks.

---

### vanilla_climate_tree_sort_keys

**Since:** 1.0.29 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ClimateTreeSortMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_build/ClimateTreeSortMixin.java), [`ClimateNodeSpaceAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_build/ClimateNodeSpaceAccessor.java)

**Minecraft: building a biome search tree sorts its nodes once per sort by keys worked out in advance.** Every biome source builds search trees over its climate points (TerraBlender one per region at each server start, Blueprint one when the world settings are read). Building one sorts the points eight times per tree level, and every comparison worked the sort key out again from the point's climate ranges. The keys are now worked out once per sort and the points sorted by them; equal keys keep their order, as before, so every tree comes out node for node the same.

**Measured:** offline on Minecraft's own class, 96 trees (vanilla's 7,593 overworld points and synthetic sets of up to 20,000 with ties and overflowing values) and 1,680 direct sorts were identical; the overworld tree built in 29.9 -> 19.1 ms, a 10,000-point tree in 95 -> 47 ms. In this pack's profiles these sorts were 1.5% of all server startup samples (about 0.8 s) and 0.5% of the client's world load (about 1.4 s).

---

### vanilla_climate_tree_span_bounds

**Since:** 1.0.29 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ClimateTreeSpanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_build/ClimateTreeSpanMixin.java), [`ClimateNodeSpanAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_build/ClimateNodeSpanAccessor.java)

**Minecraft: the climate ranges of biome search tree branches are worked out without creating an object per step.** Each branch of a biome search tree records the climate ranges its points cover. Working them out created a new range object for every point and every one of the seven climate values, about two million short-lived objects for the overworld tree alone. The smallest and largest values are now collected directly and one range object made per value, with the same results (a branch with a single point still shares that point's own range objects, as before).

**Measured:** offline on Minecraft's own class, 400 direct calls and the same 96 trees were identical; together with the sort keys above the overworld tree built in 29.9 -> 15.1 ms and a 10,000-point tree in 95 -> 40 ms (span bounds alone: 29.9 -> 25.1 ms and 95 -> 86 ms).

---

### vanilla_aquifer_candidate_cache

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too; with YUNG's Cave Biomes 2.0.5) · **Side:** BOTH (world generation: dedicated and integrated server) · **Kind:** opt

**Mixin:** [`AquiferCandidateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_aquifer/AquiferCandidateMixin.java)

**Minecraft: aquifers find the nearest water sources from a small table instead of recomputing them for every block.** Every block of new terrain that is not solid (the whole air column above the ground, water and caves) asks the aquifer what it holds. Each time the aquifer worked out the twelve candidate water sources around the block again (grid index, stored position, unpacking, distance) and looked the three nearest up again by position. It now keeps the twelve candidates of each grid cell in a small table, ranks their distances without branches (equal distances in the same order as before), and reads the nearest ones by index. Water levels are computed by the game's own code, in the same order and number as before (YUNG's Cave Biomes looks up a biome whenever one is computed, so that order matters), and a cell whose positions are not computed yet runs the original code. Only aquifers with no unknown mod code use it.

**Idea:** C2ME (unmerged pull requests 557/558), idea text only

**Measured:** offline on Minecraft's own class with YUNG's mixins applied: 60 whole chunks (384 and 768 high), 1,125 column queries and 520,000 direct calls gave identical blocks, flags, caches and the same sequence of water-level computations. At the pack's 768 height computeSubstance took 99-126 -> 73-86 ns of thread CPU per call (per-round ratio 0.67-0.71 over three runs; 0.63-0.83 at 384 high) and a chunk's noise fill 52-57 -> 44-47 ms CPU (ratio 0.78-0.85; busy machine, medians of 13 interleaved rounds). In this pack's pregeneration profile the method was 8.2% (self) of all samples.

---

### vanilla_aquifer_high_air

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (world generation: dedicated and integrated server) · **Kind:** opt

**Mixins:** [`AquiferHighAirMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_aquifer/AquiferHighAirMixin.java), [`FluidStatusLevelAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_aquifer/FluidStatusLevelAccessor.java)

**Minecraft: blocks high above all nearby water levels skip the aquifer's pressure checks (needs the switch above).** Close to the border between two water sources the aquifer weighs their "pressure" before it decides a block is air. When the block is at least 5 above all three nearest water levels and the second and third sources are already known, that check can only end in air (every weight is zero or negative there), so the answer is given at once. It never computes a water level the game would not have computed at that moment, and never skips one it would have.

**Idea:** C2ME (unmerged pull request 559), idea text only

**Measured:** same proof as above (and 2.55 million shadow comparisons, 401,000 of them decided by this shortcut, no difference); 64-72% fewer bytes per call (9.6 -> 3.5 B at 768 high, 6.9 -> 1.9 B at 384: about 1.2 MB less garbage per 768-high chunk); thread CPU per call a further 0-6% at 768 high (inside the busy machine's noise) and 2-20% at 384.

---

### vanilla_beardifier_influence_bounds

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too; with Integrated API, YUNG's API, Moog's Structure Lib, fdbosses, Lithostitched, Valhelsia) · **Side:** BOTH (world generation) · **Kind:** opt

**Mixin:** [`BeardifierBoundsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_beardifier_bounds/BeardifierBoundsMixin.java)

**Minecraft: the terrain blending around structures only looks at the pieces that can reach each block.** In a chunk near villages, ruins and other structures that blend into the terrain, every block (196,608 in a 768-high chunk) adds up a term for every structure piece and every jigsaw junction nearby, although a piece only reaches 5-12 blocks around its box. Now each chunk's pieces are looked at once, and each block only adds the terms of the pieces whose reach holds it, in the same order. Every term it leaves out is exactly zero, so the sum is the same to the last bit. The other mods' terrain-adaptation code still runs as before; pieces of fdbosses' boss arenas keep the full list. It only acts where the Beardifier check of worldgen_empty_beardifier_marker trusts every mod's code in this class.

**Idea:** C2ME (pull request 552; Mojang did the same in 26.1.2), idea text only

**Measured:** offline on Minecraft's own class with the pack's ten Beardifier mixins: 300 random structure sets (7.1 million positions, subclassed and fdbosses boxes included) and 40 whole chunks gave bit-identical results; a shadow run checked 113.7 million left-out terms (all exactly zero). Per block: 24 pieces + 80 junctions 1,209 -> 58 ns (768 high, about 238 -> 11 ms per chunk), 6 pieces + 12 junctions 297 -> 38 ns, 1 piece 42 -> 31 ns. In this pack's pregeneration profile the blending was 3.0% of all samples (1.0.26, before the empty-chunk marker).

**Since 1.0.33.** Steps aside, with one log line, while Generator Accelerator is installed. That mod replaces the method this control adjusts, and with 1.0.30 a dedicated server stopped at the first world load. Tested with Generator Accelerator 1.4.10-3.1: the server starts, generates, saves and stops, and the terrain equals a run with Generator Accelerator alone.

---

### vanilla_biome_fiddle_mask

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BiomeFiddleMaskMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_biome_fiddle/BiomeFiddleMaskMixin.java)

**Minecraft: biome lookups work out their border blur offsets with a bit mask instead of a signed remainder.** Every biome lookup at a block position (mob spawning, particles, snow and ice, feature placement, height queries of other mods, ...) blurs biome borders by giving each of the 8 surrounding biome cells three pseudo-random offsets. Each offset takes the remainder of a 64-bit number divided by 1024, rounded towards minus infinity, and the sign correction that needs is a branch the processor cannot predict, 24 times per lookup. For a divisor of 1024 that remainder is exactly the lowest 10 bits of the number, for negative numbers too, so it is now read with a bit mask. Every offset, distance and chosen biome is the same.

**Idea:** Tpsum (its BiomeLookup notes), idea text only

**Measured:** offline on Minecraft's own class: 200 million random numbers and 4 million lookups (64 seeds, positions up to 30 million blocks out) gave identical results; a lookup took 293 -> 172 ns of thread CPU (ratio 0.59, 15 interleaved rounds of 4 million lookups, busy machine). In this pack's profiles biome lookups were 0.17-0.69% of the client's samples and 0.92% of the server's during pregeneration.

---

### vanilla_climate_sample_xz_parts

**Since:** 1.0.32 · **Target:** Minecraft (world generation) 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ClimateSamplerPartsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_columns/ClimateSamplerPartsMixin.java), [`RandomStatePartsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_columns/RandomStatePartsMixin.java)

**Vanilla terrain: climate samples outside chunk generation compute each two-dimensional part once per column.** Biome lookups made outside chunk generation (structure biome checks, Distant Horizons' distant terrain, surface biome lookups, /locate, the spawn search) use a climate sampler whose six density functions keep no cache at all, so one sample evaluates the same shift noises up to eight times and continentalness, erosion and ridges twice, and a sample one block higher in the same column repeats everything. Such a sampler now evaluates copies of its functions in which each part the world generator marks as two-dimensional (flat_cache / cache_2d) and that reads only x and z is remembered per thread for its column and shared by every function that reads it (since 1.0.34 a part that is a bare constant is left as it is, as the original sees it). A sampler is used this way only when all of its density functions are known vanilla (or reviewed) types and the copies return the same bits as the original at 256 test positions; its first 64 real samples are also compared with the original. With Collections Of Optimizations: COO's MixinClimateSampler also changes Climate.Sampler.sample in a way that cannot run together with this switch. Whenever COO's own mixin plugin applies it this switch steps aside (COO leaves it out next to Bons and Furious today); otherwise this switch applies and leaves COO's change out. One log line says which.

**Measured:** on the transformed classes the samplers of all seven vanilla world types returned the same bits as the original in 1,294,477 checks (scattered positions, whole columns, extreme coordinates, two samplers interleaved, eight threads). Per sample of the vanilla overworld sampler: 5.0-5.6 -> 1.7-1.9 us at scattered positions, 5.0-5.5 -> 0.25-0.34 us down a column.

**Since 1.0.34.** The values this control keeps on a record class are skipped by Gson. Up to 1.0.33 a mod that saves such a record with Gson failed with a `NoSuchMethodException`, because Gson asks a record for an accessor for every field it holds (reported with Dragon Mounts Remastered on Minecraft 1.21.1; no case is confirmed on Forge 1.20.1). Nothing else changes. It also no longer stops the game when another mod changes the same climate calls first.

---

### vanilla_noise_column_cell_fill

**Since:** 1.0.36 · **Target:** Minecraft (world generation) 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ColumnCellFillMarkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_cellfill/ColumnCellFillMarkMixin.java), [`NoiseChunkColumnFillMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_cellfill/NoiseChunkColumnFillMixin.java)

**Vanilla terrain: ground-height queries fill only the column they ask about.** A ground-height query (structure placement, spawn and flatness checks) builds a NoiseChunk for one column and walks it cell by cell from the top. For every cell the walk first fills the cell's terrain density cache for all 4 x 4 columns of the cell (64 positions per cell on this pack's Tectonic overworld, 128 on vanilla), then reads only the queried column's 4 or 8. The cache is now filled for that column only, with the same calls in the same order; the walk never reads the rest. Each world generator's density graph is checked once first: a density function that remembers the previous position it was asked for, a Cache2D that reads the height or interpolation state, a second cell cache, a density type the check does not know, or BetterEnd's slice filler keeps the original code. The first 256 queries of every world, then one in 4096, fill the whole cell as before and compare the column bit for bit (a difference switches the generator back to the original code).

**Idea:** ours

**Measured** (Core Ultra 9 285K, 10 interleaved rounds): the cell fill 5.3 -> 0.5 us and 2.6 KB -> 0.2 KB per cell on the pack's Tectonic overworld (vanilla 3.3 -> 0.4 us); whole Tectonic height queries -4.5% to -13% and about 0.37 MB less each (with the other world-generation switches on; -62% on grid queries together with vanilla_noise_corner_share). 23,772 comparisons on 8 rebuilt world generators (Tectonic, graveyard, Ad Astra Mars, Nether, Afterdark, vanilla), every heightmap type, whole columns, and 41,364 with the other switches on and off: 0 differences.

---

### vanilla_noise_corner_share

**Since:** 1.0.36 · **Target:** Minecraft (world generation) 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`NoiseChunkCornerShareMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_corner_table/NoiseChunkCornerShareMixin.java), [`NoiseInterpolatorSlicesAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_corner_table/NoiseInterpolatorSlicesAccessor.java)

**Vanilla terrain: neighbouring ground-height queries share their corner columns.** A ground-height query first computes the terrain's interpolated densities at the 4 corner columns around it over the full world height. Queries come in groups (structure checks ask two or more heightmap types at one spot, flatness checks ask every 4 blocks of a square), so the same corner columns are computed again and again. Each world generator now keeps a bounded table of corner columns (4,096 entries; about 6 KB each on Tectonic, 25 MB when full): a later query of the same corner copies the costly interpolated functions' columns and computes only the cheap ones. The values depend only on the world generator, the corner and the height, which is checked once per world generator: a nested interpolation, a Cache2D that reads the height or interpolation state, or a density function that remembers the previous position in the cell part keeps the original code. The first 256 reuses of every world, then one in 4096, are recomputed and compared bit for bit (a difference switches the table off).

**Idea:** ours

**Measured** (Core Ultra 9 285K, 10 interleaved rounds, the pack's Tectonic overworld, other world-generation switches on): height queries on 7 x 7 squares every 4 blocks 3.6 -> 1.8 ms (-49%), two heightmap types at one spot -16%, scattered single queries unchanged (+0.7%); together with vanilla_noise_column_cell_fill -62%, -23%, -6%. 32,164 comparisons on 8 rebuilt world generators and 3 refused ones, and 41,364 with the other switches on and off: 0 differences.

---

### vanilla_noise_column_summary

**Since:** 1.0.36 · **Target:** Minecraft (world generation) 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ColumnSummaryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/ColumnSummaryMixin.java)

**Vanilla terrain: ground-height queries reuse what an earlier walk of the same column saw.** A ground-height query walks the column's terrain from the top down to the first block its heightmap type counts (any block for WORLD_SURFACE, a solid one for OCEAN_FLOOR, ...). Structure checks ask the same spot for two types, and vanilla_noise_column_cache's shared table reuses an answer only for the same type, so the column was walked again over blocks the first walk had already produced. Each walk now notes where every heightmap type's rule first matched among the blocks it went through (a whole-column read notes all of them), and a later query of the same column with another type is answered from that note when its first match lies in the part already seen; otherwise it walks as before. A column's blocks are the same on every walk (what that table already relies on, with its checks) and each type's own rule decides, so the answer is the one the walk would give. Needs vanilla_noise_column_cache. The first 256 answers of every world, then one in 4096, are recomputed and compared (a difference switches only this off for that world).

**Idea:** Lithium (documentation) and C2ME (issue #553), idea text only

**Measured** (Ryzen 9 3900X, 10 interleaved rounds): two types at one spot -27.5% per query on the pack's Tectonic overworld (6.9 -> 5.0 ms), -44% on vanilla; surface type first -14% / -23%; a lone query +0.3% (the note-taking). 17,652 comparisons on 6 world generators (Tectonic, Nether, the End's empty columns ...): 0 differences. Replaying the queries of a real generation run: 1,519 more queries answered, about 4.5% of ground-height query time.

---

### vanilla_structure_ring_search

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`StructureRingSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_structure_ring/StructureRingSearchMixin.java)

**Vanilla: nearest-structure searches walk only each ring's border.** /locate, explorer and treasure maps, dolphins, eyes of ender and mods' structure searches look for the nearest structure ring by ring. For each ring vanilla loops over the whole square inside it and skips every cell that is not on the border, so ring 100 walks 40,401 cells to test 800. The border cells are now visited directly, in the same order, with the same calls for each; the first structure found is returned as before.

**Idea:** Paper (nearest-structure search), idea text only

**Measured** (Core Ultra 9 285K): 6,000 searches with 1,026,567 candidate chunks identical and in the same order; a search out to ring 32 -39% (367 -> 225 us), to ring 100 -30% (3.1 -> 2.2 ms) with no structure found.

**Fixed in 1.1.0.** Next to Structure Essentials its search timeout never fired, because this control answered the search itself, so a long map, dolphin or locate search could run into a dedicated server's watchdog. The control now steps aside next to Structure Essentials, Structure Control, Gensokyo Legacy, The Lost Citadel and Structurify 2.0.36 or newer (older Structurify builds do not change this search, so it keeps working next to them), with one log line.

---

### vanilla_climate_last_result_weak

**Since:** 1.0.36 · **Target:** Minecraft (biome lookups and world generation) 1.20.1 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`ClimateLastResultMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_last_result/ClimateLastResultMixin.java)

**Climate search trees let a closed world go.** Every biome lookup searches a climate tree (Climate.RTree), and each tree remembers, per thread, the last leaf it found. The thread keeps that leaf strongly, and through its biome the leaf reaches the world's whole world-generation registry set. The game's worker threads (Worker-Main, the common pool, C2ME's and Distant Horizons' pools) outlive the world, so after a singleplayer world was closed they kept its registries in memory until each happened to search again. Each tree's slot now keeps the leaf through a weak reference. A tree holds all of its leaves, so while it can be searched the reference is never cleared and every search starts from exactly the leaf vanilla's slot holds: the same biomes, ties included. Once the tree is gone nothing can search it, and the leaf, its biome and the registries can be freed.

**Idea:** TickMender ("stoppedServerBiomeSearchCache"), idea text only

**Measured** (Core Ultra 9 285K): 3 worlds opened and closed with lookups on 8 long-lived threads plus the common pool: 0 of 3 still in memory after full GCs (vanilla 2 of 3, 1.0.35 3 of 3); 1,680,014 checks, 0 differences against vanilla's slot under constant GC (7 point sets incl. exact ties; shadow 1,679,958 checks, 0 mismatches); lookups in chunk-section order: +1.9 bytes and -3% to +9% (median +3%) time per tree search; random targets: time within noise, +29.7 bytes.

---

### basalt_guards_vanilla_first

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) with Cataclysm, Repurposed Structures, YUNG's Better Dungeons, YUNG's Better Nether Fortresses, Bygone Nether, Moog's Structure Lib, Nether Expansion · **Side:** BOTH (acts on the server) · **Kind:** opt

**Mixin:** [`BasaltColumnsFeatureVanillaFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/basalt_guards/BasaltColumnsFeatureVanillaFirstMixin.java)

**Basalt columns: vanilla's placement test runs before the structure guards.** In basalt deltas the column search asks "can basalt go here?" at every step down. Seven mods each check first whether the spot is inside one of their structures (chunk, registry and structure lookups), although vanilla's own two-block test already rejects most spots. The guards can only ever say no, so vanilla's test now runs first and, when it says no, the answer is no without the guards; when it says yes, everything runs as before. Same basalt everywhere. The switch checks once that every guard in the game is one it knows and steps aside otherwise.

**Idea:** Collections Of Optimizations (cataclysm.basaltPrecheck), idea text only, widened to all seven guards

**Measured:** 200,000 calls identical (incl. 13,147 where vanilla says yes and a guard says no), shadow 177,544 / 0. Per call 50.5 ns and 93.5 B -> 42.6 ns and 59.8 B as a lower bound (outside a world-generation region the guards leave early; in real generation each one also does its lookups) (Core Ultra 9 285K).

---

### vanilla_structure_template_hits

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.16), with or without ModernFix 5.27.77 · **Side:** BOTH (the server's world generation, incl. the integrated server) · **Kind:** opt

**Mixin:** [`StructureTemplateManagerHitsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_structure_templates/StructureTemplateManagerHitsMixin.java)

**Vanilla: loaded structure templates are looked up without the cache lock.** Every structure piece placed during world generation asks the structure template manager for its template. With ModernFix's memory-saving template cache (on by default), each of those lookups takes one of four cache locks, even when the template is long loaded, and while one thread loads a new template from disk, lookups of other templates behind the same lock wait for it. A template that is already loaded is now returned directly; anything not loaded (or released by the memory-saving cache) is loaded exactly as before, once, under the same lock. Applies only to the two cache kinds whose behaviour is known (vanilla's and ModernFix's); a mod that installs another one keeps the original lookup.

**Idea:** TickMender (structureTemplateCacheHit), idea text only

**Measured:** eight world-generation threads, already loaded templates: 28.6 -> 3.2 ms per 160,000 lookups, time spent waiting for the lock 164 -> 0 ms; with 2% of lookups loading a template: 758 -> 309 ms, waiting 4.9 -> 1.4 s (Core Ultra 9 285K). A pack server's generation threads waited 3.3 s per 19 s of warm-up on this lock.

**Since 1.0.46.** ModernFix 5.27.89 and newer serve loaded templates without the cache lock themselves, so on those builds this control stands down with one `INFO` line (`fixed upstream in modernfix 5.27.89, stands down`). On older builds it works as before.

---

### vanilla_noise_gradient_table

**Since:** 1.0.44 · **Target:** Minecraft 1.20.1 without C2ME · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ImprovedNoiseGradientMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/noise/ImprovedNoiseGradientMixin.java), [`SimplexGradientAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/noise/SimplexGradientAccessor.java), [`ImprovedNoiseInvoker`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/noise/ImprovedNoiseInvoker.java)

**Exact lazy ImprovedNoise gradient tables.** Avoid repeated permutation and gradient conversions. Retains the original arithmetic. Allocates 8 KiB only for each sampled noise; unknown transformed samplers keep their code. With C2ME installed the entire mixin group steps aside: no hooks, fields or tables.

**Measured** (1.0.44): 20.7 → 19.3 ns per noise call, about 6 % less, in separate launches of a small Forge pack without C2ME; a modest gain with some spread between launches. 524,288 samples were bit for bit the same as vanilla's. With C2ME installed, as in the reference pack, the whole control steps aside and adds nothing.

---

### vanilla_climate_search_distance_reuse

**Since:** 1.0.46 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ClimateDistanceRootMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_climate_distance/ClimateDistanceRootMixin.java), [`ClimateDistanceVanillaSiteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_climate_distance/ClimateDistanceVanillaSiteMixin.java)

**Biome searches reuse the distances they already know.** Each biome lookup searches a climate tree, and vanilla's search recomputes the distance of the best leaf it was handed and of every leaf a branch returns, although the caller already knows both. The search now walks the same branches in the same order with the same comparisons and passes those distances along, so it finds the same biome with the same ties. It only acts for the game's own distance function, recognised where vanilla creates it (and TerraBlender, with the next switch); any other search is left as it is. In this pack 23% of the distance calls were such repeats.

**Idea:** Moonrise, idea text only

**Measured:** 4,075 -> 3,543 ns per biome search (13.0% less) on 600,000 searches recorded in a pack pregen, 548 -> 439 ns (19.8% less) on vanilla's overworld tree, against the build without the switch (separate JVMs, medians of 9 rounds; 12.8% and 17.3% interleaved in one JVM), allocation unchanged, Core Ultra 9 285K. Same biome as vanilla in 916,864 offline searches and 660,000 shadow checks; in the pregen probe 23.45% of 1,075,635,886 distance calls were repeats.

---

### vanilla_template_position_share

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`StructureTemplatePositionsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_template_memory/StructureTemplatePositionsMixin.java)

**Structure pieces share their block positions.** Every structure piece the game loads lists its blocks with a position each, and loaded pieces stay in memory for the session. Large structure mods add millions of such entries, nearly all of them repeats of the same small coordinates. Positions from 0 to 63 on every axis now come from one shared table of 262,144 positions (about 7 MB, made once, when the first piece loads, in the order pieces list their blocks); larger ones are made as before. Exact variant: equal positions in loaded pieces are the same object (they are only ever compared by value).

**Idea:** Collections Of Optimizations (vanilla.shareTemplatePositions), idea text only

With Collections Of Optimizations: COO's MixinStructureTemplateSharedPositions also changes StructureTemplate.m_247272_ in a way that cannot run together with this switch. While COO's option vanilla.shareTemplatePositions is on and COO's own mixin plugin applies it, this switch steps aside; otherwise this switch applies and leaves COO's change out. One log line says which.

**Measured:** offline with the 12,000 structure pieces of this pack (Ryzen 9 3900X): every piece the same off and on (53.7 million checks); 59.6 million position objects become at most 6.3 million (about 1.3 GB less if every piece were loaded); 1,500 pieces held in memory 506 -> 429 MB and a full garbage collection 98.5 -> 70.9 ms; loading them 1,644 -> 1,657 ms (the same within the bench's spread) with 1,793 -> 1,716 MB allocated (9 rounds, median).

---

### vanilla_template_top_air_trim

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** change

**Mixins:** [`StructureTemplateTopAirMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_template_memory/StructureTemplateTopAirMixin.java), [`StructureTemplateManagerResourceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_template_memory/StructureTemplateManagerResourceMixin.java), [`PaletteBlocksAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_template_memory/PaletteBlocksAccess.java)

**Structure pieces from mods drop the empty air above their builds.** A structure piece saves every block of the box it was drawn with, air included, and many mods draw that box far taller than the build. Each saved air block is placed when the piece generates, carving the terrain above it, and is held in memory while the piece is loaded. Pieces read from mods and data packs now drop, per palette, the air above their highest block (two blocks are kept above the highest saved mob); the piece's size, entities and every other block stay.

**Trade-off** (off by default): in newly generated chunks such a piece no longer carves the terrain above itself (trees, hills or water above a buried piece stay). Vanilla's own pieces count as data pack pieces. A piece placed with an integrity below 1 from one shared random (vanilla fossils, /place template with an integrity, some mods' features) can keep or lose different blocks than without the switch, chests and spawners included.

**Idea:** Collections Of Optimizations (vanilla.trimTemplateTopAir), idea text only

With Collections Of Optimizations: COO's vanilla.trimTemplateTopAir makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline with the 12,000 structure pieces of this pack (Ryzen 9 3900X): 5.06 million of 59.6 million entries (8.5 %) are such air, each one block placement fewer when its piece generates; 1,500 pieces held in memory 429 -> 423 MB and a full garbage collection 71 -> 63 ms; loading 1,695 -> 1,708 ms (the same within the bench's spread).

**Ships switched off.** Set the key to `true` to use it.

---

### terrain_router_shared_node_memo

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`HolderHolderMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain_router_c49/HolderHolderMemoMixin.java), [`NoiseChunkFirstPassMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain_router_c49/NoiseChunkFirstPassMemoMixin.java)

**World generation prepares the shared parts of the terrain recipe once per chunk.** Every chunk the game generates, and every single-column height check (structure placement, spawn searches), starts by preparing its own copy of the dimension's terrain recipe. Parts of that recipe that are used in several places (the overworld's continents, erosion, depth and terrain shape) were prepared again for every use. They are now prepared once per chunk and that result is handed to the other places, which is the very result the game ended up with anyway: the prepared recipe, its caches and every generated block stay the same. Dimensions whose recipe shares nothing (the nether, the end) are left as they are, and a recipe holding another mod's unknown terrain functions keeps the full preparation.

**Idea:** Collections Of Optimizations (vanilla.reuseNoiseChunkDensityGraph), idea text only

With Collections Of Optimizations: COO's vanilla.reuseNoiseChunkDensityGraph makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which. With Collections Of Optimizations: COO's MixinHolderHolderReuse makes the same change; whenever COO's own mixin plugin applies it this switch steps aside, otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes with all seven of the game's terrain settings: the same prepared tables and caches for 168 chunk and column preparations and the same blocks and heights for 448 columns (2,422 checks, 0 failures); preparing an overworld chunk 519.2 -> 275.8 us and 903 -> 461 KB, a single column 484.3 -> 241.2 us and 856 -> 414 KB (Core Ultra 9 285K; Ryzen 9 3900X: 903.7 -> 470.3 us), the nether unchanged (9 rounds, interleaved, median).

---

### vanilla_chunk_climate_sampler_reuse

**Since:** 1.0.50 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`NoiseChunkSamplerReuseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_sampler_reuse/NoiseChunkSamplerReuseMixin.java)

**World generation: one climate sampler per chunk.** To look up biomes while a chunk is generated, the game maps six functions of the noise router through the chunk's table of wrapped functions and makes a climate sampler from them. The biome step does that once per chunk. YUNG's Cave Biomes asks for the sampler again at the end of the same biome step, and every such request walks the six function graphs again only to arrive at the wrapped objects the first walk made. With the switch a chunk keeps the sampler it made together with the router and the spawn target it was made from, and hands it back when it is asked again with the same two objects. The sampler holds the same wrapped functions as a newly made one, so every biome lookup gets the same answer. Any other request runs the original code.

**Idea:** ours

**Measured:** the same pregeneration test: 42.9 chunks/s with the switch and 42.0 without (+2.1 %). 3,201 chunks asked for their sampler a second time, and every second request got the first sampler.

---

### vanilla_flat_cache_outside_columns

**Since:** 1.0.50 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`FlatCacheOutsideMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flat_cache_columns/FlatCacheOutsideMixin.java), [`NoiseChunkOutsideMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flat_cache_columns/NoiseChunkOutsideMixin.java), [`MarkerOriginMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flat_cache_columns/MarkerOriginMixin.java)

**World generation: flat caches remember columns outside their chunk.** While a chunk is generated, each flat_cache of the noise router is a small grid of values over that chunk. A question about a column outside the grid is answered by computing the cached function again, every time, and nothing is kept. The aquifer does this constantly: its surface scans walk down one column in steps and ask for the same column's terrain shape at every step. Alex's Caves asks one far column for every biome lookup of a chunk, and YUNG's Cave Biomes asks at the aquifer's fluid positions. With the switch each flat cache keeps the outside columns it has computed in a small table (per chunk, keyed by block x and z) and answers a repeated column from it. The table is used only where the answer cannot depend on anything else: for a world generator whose noise router holds only density function types known to be pure, in flat caches that read x and z alone, for the flat caches the chunk made from that router. A flat cache whose function also reads the height keeps the original code, and so do every other generator, another mod's own flat cache and a pack where another mod changes the call that wraps the router or maps flat_cache markers itself (one log line says which). The first 256 answers of every generator, and after that one in 4096 of every table, are computed again and compared bit for bit; a difference switches that generator back to the original code for good.

**Idea:** ours

**Measured:** pregenerating 2 x 1,024 chunks of a new world in this pack (about 520 mods, Tectonic terrain, C2ME), two runs per setting on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): 42.9 chunks/s with the switch and 38.1 without (+12.7 %); with all nine 1.0.50 switches off 37.4. 31 of the overworld's 33 flat caches qualify (Tectonic's mountain ridges read the height). A counting run answered 218.6 million requests from the tables and computed 8.3 million; a run that recomputed every answer compared 761,774,222 of them bit for bit and found 0 differences.

---

### vanilla_density_zero_term_skip

**Since:** 1.1.0 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`Ap2ZeroTermMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_zero_term/Ap2ZeroTermMixin.java)

**World generation: a density term multiplied by zero is computed only where it can change the sum.** A noise router can switch a part of the terrain off by multiplying it by 0. Tectonic does this for its lava tunnels when they are turned off in its config: the tunnel term, two nested splines, is still computed for every point of every chunk, then multiplied by 0 and added to the rest of the density. Adding a finite number times 0 to a sum leaves the sum unchanged, bit for bit, except where the rest of the sum is a negative zero or not a number. With the switch, an addition whose one side is a term with finite bounds multiplied by the constant 0 computes the other side first and computes the zero term only at the points where the result could differ. The densities are identical bit for bit. The switch acts only where the term holds density function types known to be pure and none whose result depends on the order of evaluation; every other router keeps the original code.

**Idea:** ours

**Measured:** pregenerating 2 x 1,024 chunks of a new world in this pack (about 520 mods, Tectonic terrain, C2ME), where Tectonic's lava tunnels are turned off, two runs per setting on an otherwise idle Ryzen 9 3900X (12 cores, 32 GB): 27.3 chunks/s with the switch and 25.8 without (+5.8 %), 331 instead of 362 ms of generation CPU per chunk (-8.4 %). A run that filled every qualifying addition both ways compared 17,159,703 fills bit for bit and found 0 differences.

**Fixed in 1.1.2.** A term with finite bounds was taken to be finite at every point. Three shapes a data pack can write still give not-a-number at some points: a y gradient whose two heights are equal, Tectonic's invert over a range that touches zero, and a noise with an extreme scale. There the original sum is not-a-number too, and the switch gave the other side's value instead. Additions with such a term now keep the original code. None of the mods and data packs we checked has such a term.

---

### vanilla_density_add_scratch

**Since:** 1.1.1 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`Ap2AddScratchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_zero_term/Ap2AddScratchMixin.java)

**World generation: additions in the terrain graph reuse their work array.** When the terrain graph fills a block of density values, every addition in it allocates a second array for its other argument, fills it, adds it and throws it away. A terrain graph has dozens of additions, so these arrays add up to a few percent of all the memory the game allocates while it generates terrain. With the switch an addition borrows that array from a small store of its thread, cleared to zeros like a new one, and returns it afterwards. The values are computed in the same order with the same results, bit for bit.

**Idea:** ours

**Measured:** pregenerating 3,072 new chunks in this pack (about 520 mods, Tectonic terrain, C2ME) on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): 42.3 million additions borrowed their array and 51 arrays were created. The collector freed 68.8 to 71.0 MB per chunk with the switch (four runs) and 73.1 MB without it (one run), about 5 % less, in 67 to 69 young collections instead of 71. Generation speed did not change (32.5 to 33.1 chunks/s with it, 33.1 without). A run that marked every borrowed array found no element left unwritten in 41.8 million fills.

---

### vanilla_vertical_gradient_random

**Since:** 1.1.3 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`LegacyFactorySeedAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_vertical_gradient/LegacyFactorySeedAccessor.java), [`VerticalGradientConditionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_vertical_gradient/VerticalGradientConditionMixin.java), [`XoroshiroFactorySeedAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_vertical_gradient/XoroshiroFactorySeedAccessor.java)

**Minecraft: the bedrock and deepslate gradients draw their random number without making a random generator per block.** Bedrock, the step from stone to deepslate and any other band a world type or data pack describes with "vertical_gradient" are decided block by block: inside the band Minecraft creates a random number generator for the block's position, takes one number from it and throws it away. That is three or four short-lived objects for every block of the band. The number is a fixed formula of the world's seed and the position, so it is now computed directly and nothing is created. Every block of the world is the same. When the game starts using it, the formula is first compared with the game's own generator; if another mod changed that generator, or brings its own kind, the original way is kept.

**Idea:** Collections Of Optimizations (vanilla.reuseGradientRandom), idea text only; the code is ours

**Measured:** 800 million random numbers compared bit for bit over both of the game's generators and 100 million answers of the changed condition, no difference. Per block inside the band (Core Ultra 9 285K): 11.7 ns and 88 bytes before, 5.9 ns and 0 bytes after with the overworld's generator; 22.2 ns and 80 bytes before, 6.1 ns and 0 bytes after with the older one. In recordings of our pack this condition took up to 0.3 % of the world generation time and 0.5 to 1.3 % of its memory allocation in the overworld and the Nether.

---

### vanilla_climate_search_trace

**Since:** 1.1.4 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BiomeSourceTraceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/BiomeSourceTraceMixin.java), [`ClimateSamplerTraceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/ClimateSamplerTraceMixin.java), [`ClimateTreeTraceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/ClimateTreeTraceMixin.java)

**World generation: biome look-ups can be followed without being made (base of four switches).** On its own this switch changes nothing you can see or measure. When two biomes fit a place exactly equally well, Minecraft takes the one the same thread found last. A switch that leaves look-ups out must therefore know what each of them would have left behind. This one works that out, and it knows how Alex's Caves, TerraBlender, Blueprint, ElysiumAPI and Bons Ice Maze take part in a biome look-up. With another mod in that chain, or another version of one of these, the switches built on it step aside.

**Idea:** ours

**Measured:** no gain of its own. Test harness with this pack's biome list and with 7,500 small worlds built so that two biomes often fit equally well: 72 million answers and 23 million remembered places compared with Minecraft's own search, 0 differences.

---

### vanilla_biome_fill_columns

**Since:** 1.1.4 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BiomeFillColumnsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/climate_trace/BiomeFillColumnsMixin.java)

**World generation: a new chunk's biomes are looked up a few times per column.** In a world 896 blocks high Minecraft asks for the biome 3,584 times per chunk, once per 4 blocks of height, and four fifths of those questions are about open sky. In one column only the depth below the ground changes with the height, so a few look-ups are enough to know the biome at every height. The biomes are the same, cell by cell, in a tie between two biomes too. Needs vanilla_climate_search_trace.

**Idea:** ours

**Measured:** recorded with JFR while a dedicated server pregenerated 2 x 1,024 new chunks in this pack (about 520 mods, Tectonic terrain, C2ME), two runs per setting on a Core Ultra 9 285K (24 cores, 64 GB) that had other work to do as well: this step fell from 5.5 % to 2.1 % of the server's CPU samples. Runs that also looked up every cell the way Minecraft does compared 17.9 million cells and found 0 differences.

---

## Client

These thirty only load on a client. Four are new. Since 1.1.3 the smaller copies of a texture atlas are made by several threads, and an arriving chunk marks each section for a rebuild once. Since 1.1.4 sounds start without waiting for the sound thread, and a fix makes threads take turns in the sound engine, which stops a crash in single player with Queen Bee. One, added in 1.1.2, indexes the block states of a block with many states once while resources load, so that each entry of its blockstate file finds its states without testing every one of them. Up to 1.0.48.1 `frame_pacing` was the one deliberate change among the Minecraft controls; its section explains the tradeoff. The 1.0.49 controls that ship switched off are deliberate changes too. Of the thirteen added in 1.0.49, four ship switched on: the classes the game defines in its first three minutes in a world are noted and, on the next launch, loaded in the background from the title screen; resource lookups that found nothing in archive packs are remembered; text looks up each font once instead of once per character; and the sky colour's biome blend is computed once per frame. The other nine are trade-offs that ship switched off. Per-frame time budgets for queued packets and for the light of newly received chunks, and ambient particles moved to the next frame, can make chunks, entity updates and particles appear a little later; sky and fog biome blends once per client tick can let their biome tint lag up to one tick behind the camera at a biome border; for glow layers drawn without their sort, reused armour model bakes, remembered bone positions and fewer copies of dropped item stacks, each section says what can differ.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`client_class_warmup`](#client_class_warmup) | Minecraft 1.20.1 (Forge 47.4.28) | CLIENT | 1.0.49 | opt |
| [`frame_pacing`](#frame_pacing) | Minecraft 1.20.1 client | CLIENT | 1.0.5 | change |
| [`item_renderer_reload_tracker`](#item_renderer_reload_tracker) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | CLIENT | 1.0.36 | opt |
| [`vanilla_ambient_particle_defer`](#vanilla_ambient_particle_defer) | Minecraft 1.20.1 (Forge 47.4.28) | CLIENT | 1.0.49 | change |
| [`vanilla_animate_tick_uniform_biome`](#vanilla_animate_tick_uniform_biome) | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt |
| [`vanilla_armor_layer_bake_reuse`](#vanilla_armor_layer_bake_reuse) | Minecraft 1.20.1 on Forge 47.4.28 | CLIENT | 1.0.49 | change |
| [`vanilla_camera_fluid_memo`](#vanilla_camera_fluid_memo) | Minecraft 1.20.1 | CLIENT | 1.0.26 | opt |
| [`vanilla_chunk_load_marks_once`](#vanilla_chunk_load_marks_once) | Minecraft 1.20.1 | CLIENT | 1.1.3 | opt |
| [`vanilla_entity_outline_composite_skip`](#vanilla_entity_outline_composite_skip) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | CLIENT | 1.0.36 | opt |
| [`vanilla_entity_walk_skip`](#vanilla_entity_walk_skip) | Minecraft 1.20.1 | CLIENT | 1.0.45 | opt |
| [`vanilla_fog_color_sample_memo`](#vanilla_fog_color_sample_memo) | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt |
| [`vanilla_fog_color_sample_tick_memo`](#vanilla_fog_color_sample_tick_memo) | Minecraft 1.20.1 | CLIENT | 1.0.49 | change |
| [`vanilla_frame_task_budget`](#vanilla_frame_task_budget) | Minecraft 1.20.1 (Forge 47.4.28) | CLIENT | 1.0.49 | change |
| [`vanilla_glyph_font_set_memo`](#vanilla_glyph_font_set_memo) | Minecraft 1.20.1 (Forge 47.4.28) | CLIENT | 1.0.49 | opt |
| [`vanilla_item_entity_render_cap`](#vanilla_item_entity_render_cap) | Minecraft 1.20.1 on Forge 47.4.28 | CLIENT | 1.0.49 | change |
| [`vanilla_layer_bake_streamless`](#vanilla_layer_bake_streamless) | Minecraft 1.20.1 | CLIENT | 1.0.30 | opt |
| [`vanilla_light_poll_budget`](#vanilla_light_poll_budget) | Minecraft 1.20.1 (Forge 47.4.28) | CLIENT | 1.0.49 | change |
| [`vanilla_model_bone_lookup`](#vanilla_model_bone_lookup) | Minecraft 1.20.1 client models | CLIENT | 1.0.21 | opt |
| [`vanilla_model_bone_lookup_memo`](#vanilla_model_bone_lookup_memo) | Minecraft 1.20.1 | CLIENT | 1.0.49 | change |
| [`vanilla_model_variant_state_index`](#vanilla_model_variant_state_index) | Minecraft 1.20.1 | CLIENT | 1.1.2 | opt |
| [`vanilla_order_independent_sort_skip`](#vanilla_order_independent_sort_skip) | Minecraft 1.20.1 (Forge 47.4.28); with Oculus 1.8.0 also its batched entity buffers | CLIENT | 1.0.49 | change |
| [`vanilla_outline_edge_memo`](#vanilla_outline_edge_memo) | Minecraft 1.20.1 | CLIENT | 1.0.45 | opt |
| [`vanilla_outline_style_memo`](#vanilla_outline_style_memo) | Minecraft 1.20.1 | CLIENT | 1.0.45 | opt |
| [`vanilla_parallel_mipmaps`](#vanilla_parallel_mipmaps) | Minecraft 1.20.1 texture atlases (SpriteLoader.stitch) | CLIENT | 1.1.3 | opt |
| [`vanilla_resource_stack_miss_cache`](#vanilla_resource_stack_miss_cache) | Minecraft 1.20.1 + Forge 47.4.28 | CLIENT | 1.0.49 | opt |
| [`vanilla_rl_path_char_fast`](#vanilla_rl_path_char_fast) | Minecraft 1.20.1 with Oculus 1.8.0 | CLIENT | 1.0.45 | opt |
| [`vanilla_sky_color_sample_memo`](#vanilla_sky_color_sample_memo) | Minecraft 1.20.1 | CLIENT | 1.0.49 | opt |
| [`vanilla_sky_color_sample_tick_memo`](#vanilla_sky_color_sample_tick_memo) | Minecraft 1.20.1 | CLIENT | 1.0.49 | change |
| [`vanilla_sound_engine_one_thread_at_a_time`](#vanilla_sound_engine_one_thread_at_a_time) | Minecraft 1.20.1 | CLIENT | 1.1.4 | fix |
| [`vanilla_sound_start_no_wait`](#vanilla_sound_start_no_wait) | Minecraft 1.20.1 | CLIENT | 1.1.4 | opt |

---

### frame_pacing

**Target:** Minecraft 1.20.1 client · **Side:** CLIENT · **Since:** 1.0.5 · **Kind:** **timing change** (the one deliberate change among the Minecraft controls)
**Patched:** `net.minecraft.client.Minecraft.runTick` (placement of the `limitDisplayFPS` call) via `MinecraftPacingMixin` in `bons_and_furious_pacing.mixins.json`; helper [`bons.pure.pacing.FramePacer`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/pacing/FramePacer.java)

**What upstream did.** With an FPS cap set, vanilla renders the frame, presents it (`updateDisplay`), and *then* sleeps in the FPS limiter. Because the sleep comes after presentation, any variable tick or render work in the next frame lands on top of a fixed sleep, so the interval between presented frames wobbles by the amount of that variable work.

**What the patch does.** The Mixin runs the same limiter call once **immediately before** the display update and skips the original call afterwards. Spare frame budget is then spent *before* presenting, so variable work is absorbed by the wait instead of shifting the next presentation. It only acts when an FPS cap is set; unlimited FPS bypasses limiting exactly as before.

**What stays the same.** Exactly one limiter call per frame, the effective FPS option, the entity/block-entity/texture/ambient tick counts and every visual setting. Achieved FPS did not change.

**With Collections Of Optimizations** (tested 4.4, since 1.0.27). Its option `vanilla.paceFramesBeforeSwap` makes the same change. While that option is on, this control steps aside; while it is off, this control applies and leaves COO's copy out, so only one copy runs. See [[Compatibility and target versions]]. With both copies running (1.0.26 and earlier, COO option on), every frame waited twice and a 30 FPS cap gave about 14 FPS.

**Measured.** At an equal 120 FPS cap: consecutive-interval difference p95 **7.36 → 1.47 ms** (standalone CTM scene) and **7.63 → 1.25 ms** (Fusion scene); swap-interval p99 17.96 → 15.01 ms and 17.46 → 13.69 ms; intervals above 16.67 ms fell from 125 → 69 and 106 → 59 per ~80 s window; achieved FPS unchanged (116.2 / 116.7). These are buffer-swap *return* intervals measured inside the JVM, not OS scan-out timestamps, so they show smoother submission rather than a guaranteed change on screen.

**Switching it off.** Set `frame_pacing=false`, or use the legacy `-Dbons_and_furious.framePacing=false` (1.0.15 and earlier: `-Dbons.pure.framePacing=false`, which newer builds still accept). Because this is a behaviour change, it has always had its own switch, even before every other patch got one.

**Since 1.0.41.** The limiter call is queued for the display update, which runs it just before the buffer swap, instead of being made from the mixin's own method. The game handles clicks and key presses while the limiter waits, so up to 1.0.40 a crash in almost any menu had that method on its stack, and Forge listed Bons and Furious as the suspected mod even when a data pack or another mod caused it. The timing is the same: one limiter call per frame, before the swap.

---

### vanilla_model_bone_lookup

**Target:** Minecraft 1.20.1 client models · **Side:** CLIENT · **Since:** 1.0.21 · **Kind:** optimization
**Patched:** `net.minecraft.client.model.HierarchicalModel.getAnyDescendantWithName` through [`BoneLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/models/BoneLookupMixin.java) and [`ModelPartChildrenAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/models/ModelPartChildrenAccessor.java); helper [`bons.furious.patch.models.BoneSearch`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/models/BoneSearch.java)

**What upstream did.** Keyframe animations (vanilla sniffers, frogs, camels and wardens, and modded mobs on the vanilla animation system) look up every animated bone every frame through `getAnyDescendantWithName`, which streams the whole part tree (nested `Stream.concat` and `flatMap`) to find the part that has a child with that name.

**What the patch does.** Redirects the `getAllParts()` stream inside that method to a plain depth-first walk of the children maps in the stream's own source order, and hands the first part that has a child with the name to the rest of the method unchanged. A part class that overrides `getAllParts` or `hasChild` sends the lookup back to the original stream. Minecraft's code is not copied; the mixin adds only the redirect and the walk.

**What stays the same.** The part returned, or the exception thrown: 30,000 random trees over five children-map types (including null children) in the review, and in the 1.0.21 client run every one of the 5,800 bone names of all 439 loaded entity models gave the same part object as the stream expression.

**Measured.** 120 → 10 µs per frame for a 47-part model with 18 animated bones.

**Since 1.0.30.** When Embeddium's own stream-free lookup is active (Embeddium without Oculus), this control steps aside with one log line. Before, that combination crashed the game at start.

---

### vanilla_animate_tick_uniform_biome

**Since:** 1.0.23 · **Side:** CLIENT · **Mixin:** [`AnimateTickBiomeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla/AnimateTickBiomeMixin.java) · **Helper:** [`bons.furious.patch.vanilla.AnimateTickBiome`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/vanilla/AnimateTickBiome.java)
**Patched:** the biome lookup inside `ClientLevel.doAnimateTick` (`BiomeManager.getBiome` and the section read it reaches)

**What upstream did.** The client picks 1,334 random blocks per tick for ambient particles and asks each one's biome, which compares eight candidate biome cells with a hash-based distance and returns the nearest.

**What the patch does.** When all eight cells lie in one chunk section that holds a single biome, every candidate has that biome, so it is returned directly. In every other case (cells across a section border, a chunk not loaded, a mixed section) the original lookup runs. No random numbers are involved, so the particle sequence is unchanged. Embeddium replaces `doAnimateTick` with its own copy that keeps the same biome lookup; the shortcut applies there too.

**What stays the same.** The biome: 300,000 positions around the player identical in game.

**Measured.** 39 % of the lookups took the shortcut in the client run.

---

### vanilla_fog_color_sample_memo

**Since:** 1.0.23 · **Side:** CLIENT · **Mixins:** [`FogColorSampleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla/FogColorSampleMixin.java), [`GameRendererFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla/GameRendererFrameMixin.java) · **Helper:** [`bons.furious.patch.vanilla.FogSample`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/vanilla/FogSample.java)
**Patched:** `FogRenderer.setupColor`'s biome sample (`CubicSampler.gaussianSampleVec3`), with a per-frame marker from `GameRenderer.render`

**What upstream did.** The fog colour blends 216 biome fog colours around the camera, and in this pack it is computed up to three times per frame for the same camera and level: vanilla, Distant Horizons' fog and Ars Nouveau's sky.

**What the patch does.** Within one frame the blended sample is reused when the level, biome manager, brightness and sample position are exactly the same; everything else in the fog colour computation still runs every time. Only dimensions with vanilla special effects are reused.

**What stays the same.** The colour: in game bit-identical with the memo on and off, and the frame's later calls hit the memo (over Embeddium's fast sampler).

**Measured.** The sample was 1.2 % of the render thread.

**Since 1.0.36.** With Collections Of Optimizations 4.6 installed, its option `vanilla.memoBiomeFogColour` reuses the same fog sample on the client. While that option is on, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

---

### vanilla_camera_fluid_memo

**Since:** 1.0.26 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`CameraFluidMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_camera/CameraFluidMemoMixin.java), [`CameraFluidFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_camera/CameraFluidFrameMixin.java)

The fog type (water, lava, powder snow or none) comes from Camera.getFluidInCamera, which vanilla and about twenty mods ask for every frame. Each call recomputed the camera's near plane, up to eleven block and fluid lookups and the work of the six hooks other mods put on it (Valkyrien Skies twice, Clockwork, Alex's Caves, Blast from the Past, Snow! Real Magic). Within one render pass the answer is now reused while the camera, its level, position, block position and rotation, the window size and the FOV setting are exactly the same; the blocks, effects and ships the answer depends on only change between render passes. The switch stands down by itself when a mod it was not tested with hooks the camera. -Dbons_and_furious.cameraFluidMemoShadow=true computes both answers on every call and logs any difference (for testing).

**Measured:** 1.2 million offline calls through the camera with all six hooks applied, every reused answer equal to the original; 405 -> 22 ns and 1.5 KB -> 16 bytes per call. 2.9% of the render thread and 9.6 MB/s of its allocation before.

**Fixed in 1.0.46.** This control also checks other mods' hooks on the camera's fluid check (Vivecraft, Valkyrien Skies, Clockwork, Alex's Caves, Blast from the Past and Snow! Real Magic). Up to 1.0.42 it applied only when all of them were installed. Since 1.0.46 a checked mod that is not installed counts as checked; one that is installed must still be the tested build.

**Fixed in 1.1.4.** Next to Monster Expansion this control had switched itself off, because that mod changes the camera while a player rides one of its creatures. The kept answer depends on the camera's position already, so the control works there again.

---

### vanilla_layer_bake_streamless

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LayerBakeStreamlessMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/armorbake_c2/LayerBakeStreamlessMixin.java)

**Vanilla: model layers are baked with plain loops.** Turning a model layer definition into model parts built two stream pipelines for every part. Many armour mods (Clothing of the Lowlands, Terramity, Aquamirae and others built from the same template) bake their armour model again on every render call, three times per chestplate, for every entity wearing it. The same parts are now built with plain loops: children in the same order, the same map and list types, the same cubes, the same poses, and other mods' hooks on the bake still run. Runtime flag: none (it replaces a Minecraft method; switch it off here, which takes effect at the next start).

**Measured:** offline, all 204 vanilla layers and the 53 armour layers that installed armour mods bake per render call give trees identical to vanilla's own bake; against the unchanged game code with ModernFix in the same run, 6.9 -> 6.2 us and 11.5 -> 7.6 KB per layer bake (median of 7 rounds). A chestplate of these mods bakes 3 layers per render.

---

### vanilla_entity_outline_composite_skip

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`LevelRendererOutlineMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_outline_skip/LevelRendererOutlineMixin.java), [`GlStateOutlineTripwireMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_outline_skip/GlStateOutlineTripwireMixin.java), [`BufferUploaderOutlineMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_outline_skip/BufferUploaderOutlineMixin.java)

**Vanilla: the full-screen entity-outline overlay is left out of frames in which nothing was outlined.** Every frame Minecraft blends its entity-outline image (glowing mobs, spectral arrows, mods' outline effects) over the whole screen with one full-screen draw, also when nothing glows: the image was cleared to fully transparent earlier in the frame, and blending a fully transparent image changes no pixel. The switch watches the image after that clear: any bind of its framebuffer or its texture marks it as used. When the overlay comes and the image was not used, the overlay runs as before (shader, blend state, vertex upload) except for its one draw call, so the GL state and every pixel on screen are what they would have been.

**Idea:** Sodium (PR #2679 description), idea text only

**Measured:** offline, 269,211 overlays over 5,000 random frame sequences were skipped exactly where the image was untouched (67,510) and drawn everywhere else, 0 differences; the blend leaves all 65,536 colour/alpha pairs unchanged when the image is transparent. In game at 3840 x 2066 on an RTX 3080: 58 -> 4 us of GPU time per frame (what is left is the timer itself); 11,984 frames checked in game, 0 differences.

---

### item_renderer_reload_tracker

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ReloadTrackerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/item_renderers/ReloadTrackerMixin.java)

**Item renderer reuse: reload tracking.** Support for the `*_item_renderer_reuse` switches on the pages of Aquaculture, Alex's Caves, Alex's Mobs, L_Ender's Cataclysm, Jaden's Nether Expansion, Rats, TaCZ and XercaPaint: notes when a client resource reload starts (start-up, F3+T, resource pack changes) and when it has finished. While a reload runs, items are drawn exactly as before; when it ends, every reused item renderer is dropped so the next one is built from the reloaded models. Turning this off turns the item renderer switches off.

**Idea:** ours

**Measured:** no cost of its own (one call per reload).

---

### vanilla_rl_path_char_fast

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 with Oculus 1.8.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ResourceLocationPathCharMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_rl_path/ResourceLocationPathCharMixin.java)

**Vanilla with Oculus: resource location paths checked without the per-character hook.** Every resource location the game builds (models, textures, sounds, item and enchantment ids, on any thread) checks its path one character at a time, and Oculus hooks that per-character check so that capital letters pass: each character made a callback object and a hook call. For the characters vanilla accepts (a-z, 0-9, _ - / .) the answer is true with or without the hook, so they are now answered directly; capital letters and every other character still take the original check with Oculus's hook, and the rest of the path check (Oculus's DUMMY rule, the broken-path options of CIT Resewn and Entity Texture Features) runs as before. Without Oculus there is nothing to save and the switch stays off; it also stays off if another mod hooks into the path check itself, or adds a hook to resource locations that this pack was not checked for and that could run during that check (other changes, such as C2ME's cached toString, do not count).

**Idea:** Collections Of Optimizations, idea text only

**Measured:** offline on the transformed class (Core Ultra 9 285K): all 65,536 characters, 3,000,000 random paths and the 388,639 asset/data paths of the 556 client mods answered exactly as before (4.65 million checks, 0 differences), with Oculus alone and with Oculus plus C2ME 0.2.0+alpha.12. A 42-character path: 197-216 ns and 1,010 bytes of garbage per path check before, 87-124 ns and none with the switch (three runs); building a resource location 208-215 ns before, 129-138 ns with the switch.

---

### vanilla_entity_walk_skip

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LevelWalkSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_shake_gate/LevelWalkSkipMixin.java)

**Vanilla: an entity search a camera-shake gate has proven empty leaves out its walk over the entity sections.** Needed by the five camera-shake gates below; it does nothing by itself. A search such a gate marks still runs as before (Valkyrien Skies' box handling, the profiler count, Forge's part-entity pass, every other mod's hook on it); only its walk over the level's entity sections is left out, and only while vanilla_entity_class_count_layer says no section of the level holds a match, so the walk could not find anything. Every other entity search walks exactly as before.

**Idea:** ours

**Measured:** offline (Core Ultra 9 285K) 4,320 searches on the game's own level and entity classes, 1,452 of them with the walk left out: the same entities in the same order and the same profiler counts every time; another thread, another entity type, an entity added in between and an exception never reach a left-out walk. An unmarked search costs the same with and without the hook (201 vs 206 ns, no extra memory).

---

### vanilla_outline_edge_memo

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LevelRendererOutlineEdgeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_outline_memos/LevelRendererOutlineEdgeMixin.java)

**Vanilla: the outline of the block you look at is drawn from the shape's edges, walked once.** Every frame the game draws the outline of the block the player looks at by walking that block's shape for its edges, a walk over the shape's whole voxel grid: about 2 us for a full block, 90 us for a fence, a few hundred microseconds for a block made of many boxes, every frame. The edges of the last shape drawn are now kept and replayed in the same order; a new shape is walked once. Only shapes of the immutable vanilla and Radium shape classes are kept, and the switch stays off if another mod hooks those classes; the outline looks exactly the same.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option armor.cacheOutlineEdges changes the same call. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Core Ultra 9 285K) 15,956 outline draws of 73 shapes (vanilla, Radium, face slices) with the memo off and on: the same 2,976,792 vertex calls. Per frame: full block 2,097 -> 127 ns, stairs 3,853 -> 193 ns, fence 90,122 -> 598 ns, a block of 20 boxes 297,842 -> 1,838 ns.

**Fixed in 1.1.4.** This control had switched itself off, because it took `vanilla_clip_shape_box_memo`, another control of this mod, for a change by a foreign mod. It works again.

---

### vanilla_outline_style_memo

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`FontOutlineStyleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_outline_memos/FontOutlineStyleMixin.java)

**Vanilla: outlined text reuses the recoloured style of a glyph instead of building one per glyph and pass.** Outlined text (glowing signs, and the outlined labels of Jade, Create, gravestones and other mods) is drawn eight times for the outline and once more for the text; for every glyph of every outline pass the game built a new colour and a new text style (80 bytes of garbage per glyph and pass; the renderer is too large for the JIT to remove them). The recoloured style of the last glyph style is now kept and handed out again for the same style and colour; text looks the same.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option vanilla.memoOutlineStyle changes the same call. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Core Ultra 9 285K) 20,000 random texts drawn with the memo off and on: the same 221 million vertex calls. One 15-character sign line: 3,371-3,776 ns and 23,216 bytes before, 3,119-3,633 ns and 13,616 bytes with the switch.

---

### client_class_warmup

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`TitleScreenWarmupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_class_warmup/TitleScreenWarmupMixin.java), [`ClientPacketListenerWarmupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_class_warmup/ClientPacketListenerWarmupMixin.java), [`MinecraftWarmupLeaveMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_class_warmup/MinecraftWarmupLeaveMixin.java)

**Classes needed right after joining a world are loaded in the background beforehand.** Every class the game uses for the first time after joining a world is read, patched by the mods and checked by Java on the thread that first needs it, usually the render thread; that is most of the stutter right after joining. With this on, the game notes (with Java's flight recorder) which classes it defines in the first 3 minutes after joining and keeps that list in config/bons_and_furious/warm-classes.txt for the current mod list; on the next launch one background thread loads and checks those classes from the title screen until 10 seconds after joining. Delete the file to start over. Exact variant: listed classes are loaded and checked earlier, on another thread; no class is initialised early, so the game later does the same work minus the loading.

**Idea:** Collections Of Optimizations (vanilla.warmClasses), idea text only

**Measured:** first use of 1,500 test classes on the main thread 600.7 -> 12.1 us per class after the background pass (27.4 us when they are only loaded, not checked), 1.66 s of background work (Core Ultra 9 285K)

---

### vanilla_order_independent_sort_skip

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28); with Oculus 1.8.0 also its batched entity buffers · **Side:** CLIENT · **Kind:** change

**Mixins:** [`RenderTypeOrderFreeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/RenderTypeOrderFreeMixin.java), [`CompositeRenderTypeStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/CompositeRenderTypeStateAccessor.java), [`CompositeStateShardsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/CompositeStateShardsAccessor.java), [`WriteMaskDepthAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/WriteMaskDepthAccessor.java), [`SegmentedSortSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/SegmentedSortSkipMixin.java)

**Glow layers drawn without the back-to-front sort.** Before drawing a glow layer such as the eyes of endermen and spiders, and the many mod layers copied from it, the game sorts all its quads back to front. For layers that only add light and write no depth the order cannot change the result, so with this on that sort is left out while no shader pack is in use; with a shader pack it always stays.

**Trade-off** (off by default): those glow layers are drawn in the order they were built instead of back to front; since they only add light, the picture should look the same.

**Idea:** Collections Of Optimizations (vanilla.skipOrderIndependentSort), idea text only

With Collections Of Optimizations: COO's vanilla.skipOrderIndependentSort makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the game's buffer builder (Ryzen 9 3900X), ending a glow batch of 64 quads 2,923 -> 82 ns and 3,528 -> 888 bytes, of 600 quads 38,752 -> 41 ns and 25,024 -> 888 bytes (median of 7 rounds); the check costs 0.75 ns per batch.

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_frame_task_budget

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) · **Side:** CLIENT · **Kind:** change

**Mixins:** [`MinecraftFrameTaskBudgetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_frame_budget/MinecraftFrameTaskBudgetMixin.java), [`ReentrantLoopRunningTaskInvoker`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_frame_budget/ReentrantLoopRunningTaskInvoker.java)

**A frame handles queued packets for a limited time while you play.** Before drawing a frame the game handles every packet and main-thread task that arrived since the last frame, so when a batch of chunks lands at a high render distance that frame takes several milliseconds longer than the others. With this on, while a world is being played, a frame handles queued tasks for 0.5 ms plus 0.02 ms for every task waiting when it starts (at least one, never more than the game would) and the rest wait for the next frame in their order; while a world is loading everything runs at once as before, and leaving a world first runs the tasks that were still waiting.

**Trade-off** (off by default): packets and other main-thread tasks can be handled a few frames later while a backlog is cleared, so new chunks and entity updates may appear a little later; nothing is skipped and the server is not affected.

**Idea:** Collections Of Optimizations (vanilla.budgetFrameTasks), idea text only

With Collections Of Optimizations: COO's vanilla.budgetFrameTasks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a burst of 200-500 tasks of 60-140 us every 20 frames: longest frame drain 49.4 -> 10.4 ms, p99 47.4 -> 10.1 ms; the time check costs 24 ns per task (Core Ultra 9 285K)

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_light_poll_budget

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`ClientLevelLightPollBudgetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_frame_budget/ClientLevelLightPollBudgetMixin.java)

**Light of newly received chunks is set up over several frames.** Every frame the game sets up the light of up to a tenth of the received chunks still waiting, and of all of them at once when a thousand or more are waiting, which is a long stall when you fly or turn into new terrain at a high render distance. With this on, while a world is being played, that step also stops once 0.5 ms plus 0.02 ms for every waiting chunk have passed (at least one chunk per frame, never more than the game would); the rest waits for the next frame in its order.

**Trade-off** (off by default): newly received chunks get their light, and appear, a few frames later while many are waiting.

**Idea:** Collections Of Optimizations (vanilla.budgetLightPolls), idea text only

With Collections Of Optimizations: COO's vanilla.budgetLightPolls makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** frames that find 1,000-1,800 waiting light jobs of 5-65 us: longest frame 62.7 -> 41.9 ms; the time check costs 30 ns per job (Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_ambient_particle_defer

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`MinecraftAmbientParticleDeferMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_frame_budget/MinecraftAmbientParticleDeferMixin.java)

**Ambient block particles of a client tick are spawned at the start of the next frame.** Every client tick the game looks at about 1,300 random blocks around the player for ambient particles (torch smoke, dripping water, leaf and biome particles) inside the tick, so at a high frame rate the frame that carries the tick takes longer than the others. With this on that look runs at the start of the next frame instead, with the same position; it is never skipped, unless the world was left before that frame.

**Trade-off** (off by default): ambient particles appear one frame later and start moving at the next client tick (up to 50 ms), and other client-side effects that use the same random numbers in that tick get different ones.

**Idea:** Collections Of Optimizations (vanilla.deferAmbientParticles), idea text only

With Collections Of Optimizations: COO's vanilla.deferAmbientParticles makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** in real play this look took 0.55 % of the render thread, all of it inside the frames that carry a client tick (Ryzen 9 5900X); every look is still made once, with its position (24,000 random events checked)

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_glyph_font_set_memo

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`StringRenderOutputFontSetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_glyph_fonts/StringRenderOutputFontSetMixin.java)

**Text font looked up once per font instead of once per character.** Every character of every drawn text looked its font up again. Each drawn text now remembers the font it used last and hands it to the next character that asks for the same font, so every character gets the very same font as before. It stands aside while ImmediatelyFast's fast_text_lookup option is on, which already does this.

**Idea:** Collections Of Optimizations (vanilla.memoGlyphFontSet), idea text only

With Collections Of Optimizations: COO's vanilla.memoGlyphFontSet makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the game's text renderer (Ryzen 9 3900X), 20,000 random styled strings drew the same vertices with it on and off; font lookups 516,663 -> 98,467; 134.1 -> 108.2 ns per character (median of 7 rounds).

---

### vanilla_armor_layer_bake_reuse

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 on Forge 47.4.28 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`ArmorModelDepthMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_render_tradeoffs/ArmorModelDepthMixin.java), [`EntityModelSetBakeReuseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_render_tradeoffs/EntityModelSetBakeReuseMixin.java)

**Armour models built per call reuse their baked parts.** Forge asks every worn armour item for its model on every render of every worn piece, and many items (every MCreator armour: three bakes per chestplate) bake a whole new model tree each time. With this switch a bake asked for inside that armour model lookup on the render thread hands back the tree it baked for that layer the first time; the reuse belongs to the model set and is dropped when resources reload. Bakes outside armour lookups and on other threads are untouched.

**Trade-off** (off by default): one model tree is shared by every lookup of that layer, so a pose, visibility or scale a mod leaves on a sub-part (Forge resets only the seven top-level parts) carries into the next render of that armour, and other mods' bake hooks (Entity Model Features, Fusion) run once per layer instead of per call.

**Idea:** Collections Of Optimizations (armor.cacheArmorModelBakes), idea text only

With Collections Of Optimizations: COO's armor.cacheArmorModelBakes makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a humanoid armour layer bake 7,480 ns and 15,520 B per call, a reused tree 50 ns and 0.4 B per call (Ryzen 9 3900X, 9 interleaved rounds)

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_item_entity_render_cap

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 on Forge 47.4.28 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`ItemEntityRenderCapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_render_tradeoffs/ItemEntityRenderCapMixin.java)

**Dropped item stacks draw fewer copies.** A dropped stack draws its whole item model up to five times (2 items: 2 copies, 17: 3, 33: 4, 49 or more: 5). With this switch it draws at most the number of copies set below.

**Trade-off** (off by default): stacks of two or more items lying on the ground show fewer copies of the item (with the default, one); their bobbing, spin and shadow and every other item look as before.

**Value:** copies of the model drawn per dropped stack, default 1 (COO's default), range 1-4

**Idea:** Collections Of Optimizations (vanilla.itemEntityRenderCap), idea text only

With Collections Of Optimizations: COO's vanilla.itemEntityRenderCap makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** each copy left out saves one full item model render, 4.8 us for a 6-quad model and 12.5 us for a 96-quad model on the vanilla vertex path (Ryzen 9 3900X); counts 0-70 at caps 1 and 3 give exactly min(cap, vanilla)

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_resource_stack_miss_cache

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 + Forge 47.4.28 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`FallbackResourceManagerViewMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_resource_stack_c49/FallbackResourceManagerViewMixin.java), [`FolderPackViewMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_resource_stack_c49/FolderPackViewMixin.java), [`MultiPackResourceStackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_resource_stack_c49/MultiPackResourceStackMixin.java), [`PackEntryViewMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_resource_stack_c49/PackEntryViewMixin.java), [`VanillaPackViewMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_resource_stack_c49/VanillaPackViewMixin.java)

**Resource lookups that found nothing in archive packs are remembered.** When a mod asks the client's resource manager for every copy of a file that does not exist, the game asks every pack of that namespace, and with Forge every mod file one by one, again on every call; mods that probe for optional files every frame (Punchy does for each entity using an item) pay that walk every frame. A file found in no pack is now remembered for that namespace while all of its packs are archives that cannot change (zip resource packs, mod jars, the game's built-in packs) and none of them filters files; folder resource packs and generated packs keep the full walk, so files added to a folder pack are seen at once. The answer stays the same: an empty list, until the next resource reload starts afresh.

**Idea:** Collections Of Optimizations (punchy.cacheResourceStackMisses), idea text only; keeping folder and generated packs live (instead of remembering every miss until the next reload) is ours

With Collections Of Optimizations: COO's punchy.cacheResourceStackMisses makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** asking for a missing file in a namespace served by 300 mod files and 3 zip resource packs 106.0 us -> 82 ns and 182,272 -> 48 B per call; asking for a file that exists 103.6 -> 103.3 us (unchanged); Ryzen 9 3900X, median of 7 alternating JVM rounds

---

### vanilla_model_bone_lookup_memo

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`BoneMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_bone_memo_c49/BoneMemoMixin.java), [`ModelPartChildrenMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_bone_memo_c49/ModelPartChildrenMemoMixin.java)

**Animated models remember where their bones are.** Every entity with keyframe animations looks up each animated bone by name on every frame, walking its model's part tree each time. With the switch on, the part found for a name is remembered per model and checked against the tree on every use (it must still hang where it was found), so the walk runs again only when that part was moved or replaced.

**Trade-off** (off by default): if a mod adds a part with the same name as an existing bone to a part that comes earlier in the model after the model was built (the game's own models never change once built), that model keeps animating the old part until resources are reloaded.

**Idea:** Collections Of Optimizations (vanilla.cacheModelPartLookups), idea text only

With Collections Of Optimizations: COO's vanilla.cacheModelPartLookups makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): 720,000 lookups over 3,000 random models with 24,000 edits give the walk's answer, except 391 answers after a same-named part was added earlier in the model (the difference above; 0 failures); one lookup of 18 bones in a 49-part model 3,626 -> 24.5 ns against the game's own walk (9 rounds, interleaved, median).

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_sky_color_sample_memo

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`SkyColorSampleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sky_c49/SkyColorSampleMixin.java), [`SkyFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sky_c49/SkyFrameMixin.java)

**The sky colour's biome blend is computed once per frame.** The sky's colour is a blend of the sky colours of 216 biome cells around the camera, and the game computes it in several places of every frame (the sky, the fog colour, shader packs, distant terrain mods) from the same camera position. Within one frame the blend for the same world and camera position is now kept and handed out again; time of day, rain, thunder and lightning are still applied on every call, so the colour is exactly the same.

**Idea:** Collections Of Optimizations (vanilla.memoSkyColour), idea text only

With Collections Of Optimizations: COO's vanilla.memoSkyColour makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): 20,000 frames of 1-6 calls with random camera positions, worlds and biome managers, inside and outside a frame: every answer bit for bit equal to a fresh blend (5,012 answered from the frame's blend, 65,099 blended); one blend 1,178 ns, a kept answer 3.8 ns (9 rounds, median).

---

### vanilla_sky_color_sample_tick_memo

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`SkyTickCounterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sky_c49/SkyTickCounterMixin.java), [`SkyTickMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sky_c49/SkyTickMemoMixin.java)

**The sky colour's biome blend once per client tick.** With the switch on, the biome blend of the sky colour is computed once per client tick (20 times a second) for the same world instead of once per frame; time of day, weather and lightning still follow every frame.

**Trade-off** (off by default): while the camera crosses a biome border, the sky's biome tint can lag up to one client tick (1/20 s) behind the camera.

**Idea:** Collections Of Optimizations (vanilla.memoSkyColourPerTick), idea text only

With Collections Of Optimizations: COO's vanilla.memoSkyColourPerTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Core Ultra 9 285K): 4,000 ticks of 1-8 calls: the first call of each tick, and of another world or biome manager, blends; the later calls of the tick get that blend (3,592 of 18,109 calls); with the runtime flag off every call blends; a kept answer 3.8 ns instead of a 1,178 ns blend.

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_fog_color_sample_tick_memo

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** change

**Mixins:** [`FogTickCounterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sky_c49/FogTickCounterMixin.java), [`FogTickMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sky_c49/FogTickMemoMixin.java)

**The fog colour's biome blend once per client tick.** The fog colour is also blended from 216 biome cells around the camera on every frame. With the switch on it is blended once per client tick for the same world and brightness, in the game's own overworld, nether and end sky types; other dimensions' sky types blend on every frame as before.

**Trade-off** (off by default): while the camera crosses a biome border, the fog's biome tint can lag up to one client tick (1/20 s) behind the camera.

**Idea:** Collections Of Optimizations (vanilla.memoBiomeFogColour), idea text only

With Collections Of Optimizations: COO's vanilla.memoBiomeFogColour makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Core Ultra 9 285K): 4,000 ticks of 1-8 calls: the first call of each tick, and of another world or brightness, blends; the later calls of the tick get that blend (2,035 of 12,038 calls); a world with another sky type blended on every one of its 5,865 calls; with the runtime flag off every call blends (106,134 checks for the three switches, 0 failures).

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_model_variant_state_index

**Since:** 1.1.2 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ModelBakeryVariantIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/model_variant_index/ModelBakeryVariantIndexMixin.java)

**Minecraft: block models find their block states through an index.** When the game reads a block's blockstate file, each "variants" entry ("facing=north,waterlogged=true") picks its block states by testing every state of the block against the entry, one property at a time. Blocks with hundreds of states and as many entries (furniture, roofs, windows; Every Compat and Stone Zone make tens of thousands of them) turn that into one of the longest loops of every resource load. With the switch the entry is still read by the game first (same errors for a broken file), then a block's states are indexed once (per property, which states hold which value) and each entry's states come from that index: the same states for every entry, found without the per-state map walks. Blocks with fewer than 16 states keep the original test.

**Idea:** ours

**Measured:** Core Ultra 9 285K, a 44-mod pack with Every Compat 2.9.30, Stone Zone 2.9.13, Gems Realm 2.9.9, ModernFix 5.28.9 and FerriteCore 6.0.1 (978,646 blockstate variant entries per resource load): the model loading took 20.9 s without the switch and 16.9 s with it (four alternating pairs), the whole resource load 62.1 s and 56.5 s (three pairs). A run that compared both answers for every state of every entry found 0 differences in 460,820,092.

---

### vanilla_chunk_load_marks_once

**Since:** 1.1.3 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ClientPacketListenerMarksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_chunk_marks/ClientPacketListenerMarksMixin.java)

**Minecraft: an arriving chunk marks each section for a rebuild once.** When a chunk arrives from the server, the client marks its sections for a rebuild up to three times, for sky light, block light and section status, and every mark also covers the 26 sections around it. Most of these marks repeat one set a moment earlier. With the switch the client works out the area once and marks each section in it one time. The same sections are rebuilt, at the same time.

**Idea:** Collections Of Optimizations (vanilla.markLoadedChunkOnce), idea text only; the code is ours

**Measured:** 20,000 random chunks against the original class: 36.5 -> 7.6 million section marks, every section of the world marked the same.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `vanilla.markLoadedChunkOnce` is on, with one log line, because both make the same change. The rule comes from its patch list and option texts; the two mods were not run together.

---

### vanilla_parallel_mipmaps

**Since:** 1.1.3 · **Target:** Minecraft 1.20.1 texture atlases (SpriteLoader.stitch) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SpriteLoaderMipmapsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_parallel_mipmaps/SpriteLoaderMipmapsMixin.java)

**Atlas mip levels made by several threads.** While resources load, Minecraft makes the smaller copies (mip levels) of every sprite of an atlas in one task on one thread, and the loading screen waits for it. With the switch the free threads of the same pool help with the sprites of that atlas. Every sprite is still made by Minecraft's own code from its own picture, so the textures are the same.

**Idea:** Collections Of Optimizations (vanilla.parallelMipmaps), idea text only; the code is ours

**Measured:** outside the game, the mip levels of 53,674 block and item sprites (53.5 million pixels) of our test client as one atlas, Core Ultra 9 285K: 436 -> 43 ms with Embeddium and Oculus, 675 -> 45 ms without them, on the 23 threads the game uses there; 433 -> 226 ms on two threads; no change on one thread. Every pixel of every mip level was equal (277 million compared), and of several broken sprites the same one is reported.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `vanilla.parallelMipmaps` is on, with one log line, because both change the same call and only one of them can. The rule comes from its patch list and option texts; the two mods were not run together.

---

### vanilla_sound_start_no_wait

**Since:** 1.1.4 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`ChannelAccessMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/ChannelAccessMixin.java), [`ChannelHandleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/ChannelHandleMixin.java), [`CountingPoolMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/CountingPoolMixin.java), [`LibraryPoolsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/LibraryPoolsMixin.java), [`SoundEngineStartMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/SoundEngineStartMixin.java), [`SoundPhysicsNamesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/SoundPhysicsNamesMixin.java)

**Starting a sound no longer makes the game wait for the sound thread.** To start a sound the game asks the sound thread for a free channel and waits for the answer. That thread first finishes everything it was given before, with Sound Physics Remastered also the sound rays of every sound that started just before, so many sounds at once can hold up a frame. With the switch the game goes on at once when a channel is certain to be free and the sound thread fills it in when it gets there, before any other work for that sound. When it is not certain, the game waits as before. Every sound still starts in the same order with the same settings. Sound Physics Remastered 1.4.8, Ribbits and the song recorder of Supplementaries are taken care of. With another Sound Physics version, or with a mod that changes the sound classes and was not checked, the switch does nothing and says so in the log. Two things differ from Minecraft. When the sound driver fails to create a channel although there is room for one, the sound is known as a stopped sound for up to a second instead of not at all; neither is heard. When a Supplementaries song recording starts while sounds started a moment before are still waiting, up to 32 of them can be in the recording instead of one.

**Idea:** Lomka (its changelog), idea text only; the code is ours

**Measured:** our full pack, just under two minutes of scripted noise with 6,200 to 9,500 sounds in each run. Without the switch (four runs) the game thread waited 2.6 to 5.0 seconds in all, up to 133 ms at once. With it (ten runs) less than a hundredth of a second in all, at most 1 ms at once. Sound Physics Remastered found another sound's name for 1.1 to 2.5 % of the sounds without the switch and 1.2 to 1.9 % with it: sounds whose file is still being loaded when they start, as in Minecraft itself.

---

### vanilla_sound_engine_one_thread_at_a_time

**Since:** 1.1.4 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`FdlibMusicTurnsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/FdlibMusicTurnsMixin.java), [`SoundEngineTurnsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/SoundEngineTurnsMixin.java), [`SoundManagerTurnsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/SoundManagerTurnsMixin.java), [`SubtitleOverlayTurnsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_sound_start/SubtitleOverlayTurnsMixin.java)

**Threads take turns in the sound engine.** Minecraft's sound engine keeps the sounds it plays in lists that are made for one thread. When a mod starts a sound from another thread while the game walks through these lists, the game can crash with a ConcurrentModificationException in SoundEngine.tickNonPaused (m_120326_). Seen: Queen Bee 3.1.4 in single player. The bee starts its flight sound whenever the game asks for its ambient sound, and the thread of the built-in server asks, too. Fix: the threads take turns, first come, first served. A call waits until the one before it is done, and then runs on its own thread as in Minecraft. The game's own thread waits, too, when another thread is just starting a sound. The list of the subtitles belongs to this, and so does FDLib's music system, which walks through the lists itself. While only the game's own thread uses the sound engine, nothing waits. For one turn a thread waits about 0.2 seconds at most. Then it goes ahead as in Minecraft, so that two threads that need each other cannot stand still for good. Until that turn is over the crash is possible as before. Not covered: the radio of Ad Astra and the music of Ribbits walk through the lists themselves, too. Not part of it: Queen Bee starts another endless flight sound every few seconds and keeps the older ones. The log names up to ten sounds that were started from another thread, and the mod code that did it where that can be told.

**Idea:** ours

**Measured:** our full pack in single player, three minutes with 40 queen bees around the player, with test builds of this release. The server's thread started about 1,220 sounds per run. With the switch (three runs on two computers) there was no crash; 28 to 109 calls waited for their turn, 8 to 78 ms in all, 18 ms at most. Without it one of three runs crashed within seconds.

---

## Server, entities and general

Block-entity and chunk ticking, mob goals and searches, entity lookups, item merging, commands, saving and packet sending. In singleplayer the same code runs on the integrated server. Several are marked "public value": the work they remove hardly showed up in the reference pack and matters in other packs (large item piles, many item frames with maps, long pipe or goat farms). Since 1.0.49 attribute and cooking recipe lookups, lookups in chunk sections that hold a single block or biome, effect refreshes at the same strength, block-range walks, multiface checks, ray tests, resource id text and crash reports repeat less work; removed block entities leave the ticker list in one pass; chunks with overdue block and fluid ticks that may not tick are asked again only when something changes, not every tick; and avoid and target goals that four mod switches mark skip their entity walk while the level holds none of their kind. Entity unloading no longer skips chunks or crashes when a mod changes chunks while it runs, and a fix lets go of the closed worlds that Citadel, Opposing Force, Xaero's config library and Simply Swords kept. Of the nineteen added in 1.0.49, four are trade-offs that ship switched off: no "Flying is not enabled" kick and looser movement checks (both also give cheating clients more room), block drops that hop straight up instead of scattering, and Born in Chaos and Critters n' Crawlers mobs that skip their unchanged size refresh (a mod that changes their size through Forge's size event then sees only refreshes that change it). One is a gameplay fix that ships switched off: boats survive a fall onto land. Since 1.1.3 a data-pack selector for a score that nobody has skips the walk over all entities. Since 1.1.4 selectors leave out dimensions in which nothing is loaded, `execute as` asks its conditions before it prepares each entity, and a selector with `tag=!x` goes straight to the entities without the tag.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`closed_world_reference_release`](#closed_world_reference_release) | Citadel 2.6.1, Opposing Force 2.0.3, xaerolib 1.7.3, Simply Swords 1.56.0 | BOTH | 1.0.49 | fix |
| [`mob_tick_dimension_refresh_always_skip`](#mob_tick_dimension_refresh_always_skip) | Minecraft 1.20.1 (Born in Chaos 1.7.5, Critters n' Crawlers 2.2.5) | BOTH | 1.0.49 | change |
| [`vanilla_attribute_instance_fast_lookup`](#vanilla_attribute_instance_fast_lookup) | Minecraft 1.20.1 (Radium's attribute map too) | BOTH | 1.0.49 | opt |
| [`vanilla_background_level_dat`](#vanilla_background_level_dat) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_background_save_direct_recorder`](#vanilla_background_save_direct_recorder) | Minecraft 1.20.1 | BOTH | 1.1.1 | opt |
| [`vanilla_background_save_file_waits`](#vanilla_background_save_file_waits) | Minecraft 1.20.1 | BOTH | 1.1.1 | opt |
| [`vanilla_background_saves`](#vanilla_background_saves) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_block_drops_centred`](#vanilla_block_drops_centred) | Minecraft 1.20.1 | SERVER | 1.0.49 | change |
| [`vanilla_block_entity_tick_state`](#vanilla_block_entity_tick_state) | Minecraft 1.20.1 / Forge 47.4.28 (47.4.16 too) | BOTH | 1.0.25 | opt |
| [`vanilla_block_entity_ticker_compaction`](#vanilla_block_entity_ticker_compaction) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`vanilla_block_range_counters`](#vanilla_block_range_counters) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`vanilla_block_state_air_flag`](#vanilla_block_state_air_flag) | Minecraft 1.20.1 with Forge 47.4.28 (47.4.16 too) | BOTH | 1.0.29 | opt |
| [`vanilla_block_ticking_range_memo`](#vanilla_block_ticking_range_memo) | Minecraft 1.20.1 | BOTH | 1.0.23 | opt |
| [`vanilla_boat_fall_no_break`](#vanilla_boat_fall_no_break) | Minecraft 1.20.1 | SERVER | 1.0.49 | change |
| [`vanilla_chunk_biome_codec_memo`](#vanilla_chunk_biome_codec_memo) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_chunk_palette_direct_nbt`](#vanilla_chunk_palette_direct_nbt) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_chunk_status_name_memo`](#vanilla_chunk_status_name_memo) | Minecraft 1.20.1 | BOTH | 1.0.26 | opt |
| [`vanilla_clip_shape_box_memo`](#vanilla_clip_shape_box_memo) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`vanilla_connection_flush_batching`](#vanilla_connection_flush_batching) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too, Netty 4.1.82) | BOTH | 1.0.30 | opt |
| [`vanilla_cooking_recipe_item_index`](#vanilla_cooking_recipe_item_index) | Minecraft 1.20.1 on Forge 47.4.28 | BOTH | 1.0.49 | opt |
| [`vanilla_cursor_counters`](#vanilla_cursor_counters) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_data_merge_unchanged`](#vanilla_data_merge_unchanged) | Minecraft 1.20.1 data commands | BOTH | 1.0.0 | opt |
| [`vanilla_effect_refresh_modifier_keep`](#vanilla_effect_refresh_modifier_keep) | Minecraft 1.20.1 (Forge 47.4.28) | SERVER | 1.0.49 | opt |
| [`vanilla_entity_class_count_layer`](#vanilla_entity_class_count_layer) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_entity_section_x_overflow`](#vanilla_entity_section_x_overflow) | Minecraft 1.20.1 | BOTH | 1.0.30 | fix |
| [`vanilla_entity_unload_snapshot`](#vanilla_entity_unload_snapshot) | Minecraft 1.20.1 | SERVER | 1.0.49 | fix |
| [`vanilla_execute_conditions_first`](#vanilla_execute_conditions_first) | Minecraft 1.20.1 | BOTH | 1.1.4 | opt |
| [`vanilla_fire_scan_idle_skip`](#vanilla_fire_scan_idle_skip) | Minecraft 1.20.1 | BOTH | 1.0.45 | opt |
| [`vanilla_fire_scan_loop`](#vanilla_fire_scan_loop) | Minecraft 1.20.1 | BOTH | 1.0.28 | opt |
| [`vanilla_flying_kick_off`](#vanilla_flying_kick_off) | Minecraft 1.20.1 | SERVER | 1.0.49 | change |
| [`vanilla_framed_map_holder_scan`](#vanilla_framed_map_holder_scan) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_game_event_registry_lookup`](#vanilla_game_event_registry_lookup) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_goal_class_presence_gate`](#vanilla_goal_class_presence_gate) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`vanilla_goal_flags_none_disabled`](#vanilla_goal_flags_none_disabled) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_inventory_trigger_index`](#vanilla_inventory_trigger_index) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_item_merge_candidates`](#vanilla_item_merge_candidates) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_level_ticks_blocked_park`](#vanilla_level_ticks_blocked_park) | Minecraft 1.20.1 | SERVER | 1.0.49 | opt |
| [`vanilla_leveldat_encode_reuse`](#vanilla_leveldat_encode_reuse) | Minecraft 1.20.1 | SERVER | 1.0.45 | opt |
| [`vanilla_long_jump_weighted_pick`](#vanilla_long_jump_weighted_pick) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_mob_class_warmup`](#vanilla_mob_class_warmup) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.35 | opt |
| [`vanilla_movement_check_slack`](#vanilla_movement_check_slack) | Minecraft 1.20.1 | SERVER | 1.0.49 | change |
| [`vanilla_multiface_face_loop`](#vanilla_multiface_face_loop) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`vanilla_owner_name_empty_skip`](#vanilla_owner_name_empty_skip) | Minecraft 1.20.1 | BOTH | 1.0.45 | opt |
| [`vanilla_poi_chunk_sections`](#vanilla_poi_chunk_sections) | Minecraft 1.20.1 | BOTH | 1.0.25 | opt |
| [`vanilla_raycast_fluid_none`](#vanilla_raycast_fluid_none) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_repellent_search_sections`](#vanilla_repellent_search_sections) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_rl_string_memo`](#vanilla_rl_string_memo) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`vanilla_selector_absent_tags`](#vanilla_selector_absent_tags) | Minecraft 1.20.1 | BOTH | 1.1.4 | opt |
| [`vanilla_selector_empty_levels`](#vanilla_selector_empty_levels) | Minecraft 1.20.1 | BOTH | 1.1.4 | opt |
| [`vanilla_selector_find_loop`](#vanilla_selector_find_loop) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_selector_score_gate`](#vanilla_selector_score_gate) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.1.3 | opt |
| [`vanilla_selector_single_type`](#vanilla_selector_single_type) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_selector_tag_index`](#vanilla_selector_tag_index) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_selector_type_index`](#vanilla_selector_type_index) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.29 | opt |
| [`vanilla_single_value_section_get`](#vanilla_single_value_section_get) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`vanilla_spawn_area_preload`](#vanilla_spawn_area_preload) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.42 | opt |
| [`vanilla_spawn_gate_visibility_memo`](#vanilla_spawn_gate_visibility_memo) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_state_codec_dispatch_memo`](#vanilla_state_codec_dispatch_memo) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_strip_formatting_fast_path`](#vanilla_strip_formatting_fast_path) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_suffocation_scan_loop`](#vanilla_suffocation_scan_loop) | Minecraft 1.20.1 | BOTH | 1.0.28 | opt |
| [`vanilla_sun_burn_deferred_wet_check`](#vanilla_sun_burn_deferred_wet_check) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_system_report_hardware_reuse`](#vanilla_system_report_hardware_reuse) | Minecraft 1.20.1 | BOTH | 1.0.49 | opt |
| [`vanilla_tag_membership_ids`](#vanilla_tag_membership_ids) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_ticker_range_memo`](#vanilla_ticker_range_memo) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_ticking_chunk_memo`](#vanilla_ticking_chunk_memo) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too; with or without ModernFix) | BOTH | 1.0.29 | opt |
| [`vanilla_ticking_tracker_prune`](#vanilla_ticking_tracker_prune) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | fix |
| [`vanilla_turtle_egg_search_sections`](#vanilla_turtle_egg_search_sections) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_zip_pack_listing_index`](#vanilla_zip_pack_listing_index) | Minecraft 1.20.1 | BOTH | 1.0.45 | opt |

---

### vanilla_data_merge_unchanged

**Target:** Minecraft 1.20.1 data commands · **Side:** BOTH · **Since:** 1.0.0 · **Kind:** optimization
**Patched:** `net.minecraft.server.commands.data.DataCommands` (the `merge` sub-command) via `DataCommandsMixin` in `bons_and_furious.mixins.json`; helper [`agentcraft.pure.UnchangedMerge`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/pure/UnchangedMerge.java)

**What upstream did.** `/data merge <target> <nbt>` serialises the target, **copies its whole NBT tree**, merges the given compound into the copy, compares the result with the original, and either writes it back or throws the "nothing changed" error. Data-pack mods run this command from tick functions to pin a single scalar every tick (Scorched merges `Invulnerable:1b` into every buried sandcrab; Incendium has similar loops), so the full deep copy of an entity's NBT happened dozens or hundreds of times per tick for no change.

**What the patch does.** When the merge payload consists of small scalar values, the patch first compares each of them with the value already present in the serialised tree. If every one already matches, it throws the **original** "nothing changed" exception without copying the tree. Any merge that would change data, or that carries nested or non-scalar payloads, takes the untouched vanilla path.

**What stays the same.** Entity serialisation still happens (the check needs it), depth validation, the exact error type and message, the result of every merge that changes something, selector resolution, function order and cadence. Data-pack files are not touched.

**Measured.** The unchanged-merge phase after serialisation fell from **18,040 → 0 bytes** and **17.287 → 0.085 µs per command**; 20,000 randomised NBT cases and real command outcomes were equal. The [Scorched](Scorched#scorched_sandcrab_burrow_gate) sandcrab gate builds on this: with both on, an idle buried sandcrab's script cost fell from 29.8 to 1.4 µs per tick.

---

### vanilla_block_ticking_range_memo

**Since:** 1.0.23 · **Side:** BOTH · **Mixins:** [`TickingTrackerVersionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla/TickingTrackerVersionMixin.java), [`DistanceManagerTickingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla/DistanceManagerTickingMixin.java) · **Helper:** [`bons.furious.patch.vanilla.TickingLevels`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/vanilla/TickingLevels.java)
**Patched:** `TickingTracker` (level writes and the level lookup) and `DistanceManager`'s block-ticking and entity-ticking checks

**What upstream did.** Every ticking block entity asks whether its chunk ticks, which looks the chunk up in the ticket tracker's map of ticking levels; entity ticking checks do the same lookup. Block entities of one chunk come one after another, so the same chunk was looked up again and again.

**What the patch does.** The tracker remembers its last lookup together with a version that its only writing method advances before and after every change. A repeat of the same chunk with an unchanged version returns the remembered level; anything else reads the map.

**What stays the same.** Every answer: in game 45,387 chunks × 4 lookups were identical with the memo on and off.

**Measured.** 84 % of lookups answered from the memo in review 8, where the lookup was 2.8-3.0 % of the server thread.

**Since 1.0.30.** Stands down for subclasses of the ticking tracker (for example the one of C2ME's notickvd module), which are then asked every time.

---

### vanilla_block_entity_tick_state

**Since:** 1.0.25 · **Target:** Minecraft 1.20.1 / Forge 47.4.28 (47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BlockEntityTickStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/BlockEntityTickStateMixin.java), [`BlockEntityStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/BlockEntityStateAccessor.java), [`LevelChunkBlockEntityStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/LevelChunkBlockEntityStateMixin.java)

Every tick of every ticking block entity (furnaces, hoppers, machines, chests on the client...) looked its block state up in the chunk and then asked BlockEntityType.isValid, which five mods in this pack hook. Radium's mixin.world.block_entity_ticking.support_cache removes both steps, but Radium Re-Reforged ships it off: its LevelChunk part cannot apply on Forge. This switch does the same with Forge-safe hooks: the tick takes the state from the block entity's own field, which LevelChunk.setBlockState keeps equal to the block in the world (also in the two cases where vanilla leaves it behind, when a block's placement code changes its own state), and remembers the isValid answer per state until tags are reloaded. Radium's three support_cache mixins are cancelled while this applies.

**Measured:** in every rig run all ticking block entities (about 2,460) had the same state as the block in the world, and a hopper powered at placement kept its item as in vanilla (with the switch off, its block entity kept the unpowered state). Timed in one game run, alternating so machine load hits both alike: the two calls this switch takes out of every tick (the chunk lookup and isValid with its five hooks) cost 26.3 ns per block entity, their replacement 7.3 ns. Block entity ticking was 2.9-3.3% of the render thread in the 2026-10-01 client profiles.

---

### vanilla_chunk_status_name_memo

**Since:** 1.0.26 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ChunkStatusNameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla/ChunkStatusNameMixin.java)

ChunkStatus.toString() looks the status up in the chunk-status registry (Forge's wrapper, a reverse lookup) and builds a new string on every call. C2ME's profiling hook calls it for every chunk request that is not finished yet, before its profiler decides whether to record anything. The first string is now kept and handed back again: a registered status keeps its key forever, so the text is the same. A status asked before it has a key runs the original.

**Measured:** offline on the transformed class all 12 statuses gave the same text as the original and the registry key; 26.3 -> 3.9 ns per call with vanilla's registry (Forge's registry wrapper costs more). The call was 0.8-1.2% of the integrated server thread while terrain loaded, 0.55% of the dedicated server's with C2ME.

---

### vanilla_poi_chunk_sections

**Since:** 1.0.25 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`PoiChunkSectionsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/PoiChunkSectionsMixin.java), [`SectionStorageAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/SectionStorageAccess.java)

Radium's mixin.ai.poi is forced off in this pack by Valkyrien Skies, so every search for beds, job sites, bee nests, portals or modded points of interest (Quark's feeding troughs search 216 sections each) runs vanilla's getInChunk for each chunk in range: a stream pipeline and a new SectionPos for every section of the column. The same sections are now looked up in the same order and just as lazily, without them; the records and their order are unchanged. Applied only while Radium's own ai.poi is not.

**Measured:** timed in one game run, alternating so machine load hits both alike, getInChunk took 788 ns per chunk against 2022 ns for a compiled copy of vanilla's pipeline over the same 121 chunks. The records and their order equalled vanilla's pipeline in every run, and findFirst looked up the same number of sections.

---

### vanilla_block_state_air_flag

**Since:** 1.0.29 · **Target:** Minecraft 1.20.1 with Forge 47.4.28 (47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BlockBehaviourAirInvoker`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mesh_air/BlockBehaviourAirInvoker.java), [`BlockStateAirFlagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mesh_air/BlockStateAirFlagMixin.java)

**Minecraft (Forge): each block state remembers whether it is air.** Forge turns the "is this block air" check into a call on the block that reads the answer back from the state. Because two blocks in this pack answer that call their own way, every check has to look up the block and its type first. Each state now keeps its answer after the first check when its block uses Forge's standard air check (a fixed property of the state); blocks with their own air check (Ars Nouveau's intangible air, Immersive Engineering's fake light) are asked every time.

**Measured:** offline on the game's own block-state classes with the changes of all 23 other mods that patch them applied: the same answer in every case (192 kinds of state, a block whose answer changes, 8 threads racing); one check 3.2 -> 1.5 ns with the states cached, no consistent change when they come from memory. In the test flight this check was the busiest single spot of the chunk-mesh builders (18% of their time).

---

### vanilla_suffocation_scan_loop

**Since:** 1.0.28 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EntityInWallScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_entity/EntityInWallScanMixin.java)

**Suffocation check without a stream.** Every living entity asks Entity.isInWall every tick, and vanilla answers by building a Java stream over the one to four blocks around its eyes (a spliterator, a pipeline and the match operation's objects) before testing a single block. The check now walks the same block positions in the same order with the game's own test and stops at the same block. Any other use of that stream still gets the vanilla stream.

**Measured:** 96 -> 49 ns and 200 -> 80 B per isInWall call on real classes; 840,000 checks identical (with the fire check below).

---

### vanilla_fire_scan_loop

**Since:** 1.0.28 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EntityFireScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_entity/EntityFireScanMixin.java)

**Fire check of moving entities without a stream.** At the end of every movement, every moving entity checks whether it touches fire or lava through a Java stream over the blocks in its box (a spliterator, a pipeline, a map stage and the match operation's objects). The check now asks the same chunk-loaded question first and reads the same blocks in the same order with the game's own test. A level class that streams its blocks differently keeps its own stream. In the profile this was twice the cost of the suffocation check above. Since 1.0.34 the check steps aside while Radium applies its experimental fire and lava cache (Radium's mixin.experimental switched on in its own lithium.properties): Radium changes the same check, and its version runs, with one log line. Before, the two together skipped the "not touching fire" step, so burning entities got no fire grace time back and no extinguish sound.

**Measured:** 555 -> 301 ns and 680 -> 440 B per moving entity per tick on real classes; 840,000 checks identical (with the suffocation check above).

---

### vanilla_ticking_chunk_memo

**Since:** 1.0.29 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too; with or without ModernFix) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`ChunkHolderTickingMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chunk_tick/ChunkHolderTickingMemoMixin.java)

**Chunk holders remember their ticking chunk.** Every server tick asks each loaded chunk's holder for its ticking chunk: the holder's chunk future, its result and the chunk inside it, two extra objects per chunk that are usually cache misses. Each holder now keeps the future it last answered for and that answer in two fields of its own, recorded only once that future has completed normally (a completed future's result never changes), and answers from them while the holder still has that same future. A new, unfinished or failed future runs the original code. Only the server thread uses the record; other threads, and every call while C2ME's no-tick view distance is on, run the original code.

**Measured:** offline on the real class (ModernFix's version of the method, as installed) with the caches emptied before each pass: 20.9 -> 7.8 ns per chunk (laid out in order) and 18.2 -> 8.2 ns (scattered), warm 12.8 -> 4.3 and 10.2 -> 3.9 ns, no allocation; 327,815 calls identical over 72,185 future changes, plus other-thread and concurrent runs (1.5 million checks). In-game JFR before: the method and the future read under it were 3.1-4.4% and 4.2% of the integrated server thread (Bons and Furious 1.0.26).

---

### vanilla_selector_type_index

**Since:** 1.0.29 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`EntityLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntityLookupMixin.java), [`EntitySelectorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorMixin.java), [`EntitySelectorParserMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorParserMixin.java), [`EntitySelectorTypeOptionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorTypeOptionMixin.java)

**Entity selectors with a type tag only visit entities of those types.** A data-pack selector such as @e[type=#incendium:mobs_no_player,tag=!in.checked] walks every loaded entity of the level and runs isAlive and the selector's checks on each one, because vanilla only narrows a scan by type for type=&lt;one id>. Data-pack clock functions run such scans several times a tick (Incendium's main clock: seven type-tag scans every tick). When the selector's first option is a type tag or a negated type, the scan now walks a per-level index of the loaded entities grouped by type and visits only the types the option accepts (plus entities of classes with their own isAlive, health or type methods), in the level's own entity order. Same entities, same order, same limit and sorting; every other selector and every other entity query runs vanilla's code.

**Measured:** offline on the real classes (with Radium's entity data tracker, as installed), seven Incendium-style scans over 1,800 entities 1.64x faster with half of them in the tag and 2.39x with a modded-like mix (up to 7x per scan), no extra allocation; 82,480 selector runs and 2.7 million selected entities identical to vanilla, 6,000 entity adds/removals with the index in step. In-game JFR before: these scans were 3.7-4.9% of the integrated server thread (Bons and Furious 1.0.26).

**Since 1.0.34.** A mod's entity class whose methods name classes that exist only on the client now takes the original code path. Up to 1.0.33 such a class stopped a dedicated server: this control looks at the methods of those classes, and on a server Java cannot load the client classes they name. In our test pack, a Small Ships Drakkar was enough while a command searched entities by type, which some data packs do every few seconds.

---

### vanilla_sun_burn_deferred_wet_check

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`MobSunBurnOrderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mob_sunburn/MobSunBurnOrderMixin.java)

**Sun-burn checks ask "wet?" only when it can matter.** Zombies, skeletons, phantoms and modded undead ask every daytime tick whether they are in water, rain or a bubble column before the light test and the random roll that decide whether they may burn at all (the roll passes at most 4% of the time). That question reads blocks at the mob's feet and, with Slice & Dice, three more above its feet and head. The switch asks it after the light test and the roll pass, in the same "and" of the same conditions: same answer, the same random numbers. Mob classes with their own water checks or water update keep the original order (18 of the pack's 1,579 mob classes); Spawn's moonstone and sunstone checks in the same method run unchanged.

**Idea:** Gale and Leaf ("Optimize sun burn tick"), idea text only.

**Measured:** offline on the real class (with Spawn's real hooks), mob and chunk data in cache as in the mob's own tick: 130 -> 100 ns and 138 -> 116 B per call without Slice & Dice's reads, 336 -> 128 ns and 271 -> 120 B with them (as in this pack; a busier rerun 255 -> 197 and 583 -> 257 ns); 400,000 calls identical (1.6 million checks). In-game JFR before: the method was 0.5% of the integrated server thread with undead mobs in daylight (Bons and Furious 1.0.26).

---

### vanilla_connection_flush_batching

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too, Netty 4.1.82) · **Side:** BOTH (acts on the server thread) · **Kind:** opt

**Mixins:** [`ConnectionFlushBatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/network_flush/ConnectionFlushBatchMixin.java), [`TickChunksBatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/network_flush/TickChunksBatchMixin.java)

**Packet bursts are flushed once instead of once per packet.** Every packet the server sends is handed to the network thread as its own task, which wakes that thread up and then writes and flushes the packet on its own, one socket write per packet. The entity tracker and the block/light change broadcast send hundreds of small packets per tick in one burst, and a player's own tick (chunks, inventory) another. Inside those bursts the same tasks are queued in the same order without waking the network thread, each writes its packet without flushing, and every connection is flushed once when the burst ends, still within the tick. The packets, their order and every byte on the wire stay the same (compression and encryption see the same sequence). Packets with a send listener, keep-alives, protocol switches and packets from other threads take Minecraft's usual path. A connection that is closed during a burst is flushed first, so a message sent just before the close still arrives (1.0.34; in 1.0.30-1.0.33 a player refused at login for a ban, the whitelist, a full server or a slow login saw a generic disconnect without the reason). Fix (1.0.36): a connection's own burst is now always flushed by this switch. Up to 1.0.35 it counted on Minecraft's flush at the end of that connection's tick, which HariPlayer 2.0 (a VMP port) removes; with both mods every login stalled at the loading screen until "Took too long to log in" (with Connectivity's longer login timeout: an endless 100% screen). Next to a mod that moves connections between network threads (HariPlayer's eventloops), where a burst's flush could run before writes still queued on the old thread, the switch now stands down (one log line) and every packet takes Minecraft's path.

**Idea:** Krypton (flush consolidation), VMP (avoid network wakeups) and Paper's connection patch title, idea text only

**Measured:** 40 randomized runs over a real encrypted socket and 4 over the integrated server's local channel: identical byte streams and send-listener order. 300-packet bursts: 300 socket flushes -> 1, network thread CPU 8.7 -> 2.6 us per packet, server thread 235 -> 161 ns per send when other work runs between sends. 1.0.36: 182 game and login ticks through Connection.tick, with and without a mod that removes the tick's flush: identical bytes, and every tick's packets leave before the tick ends (1.0.35 next to that mod: 17 of 20 ticks stalled).

---

### vanilla_background_saves

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server thread of a running server) · **Kind:** opt

**Mixins:** [`SavedDataWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/SavedDataWriteMixin.java), [`PlayerDataStorageWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/PlayerDataStorageWriteMixin.java), [`PlayerAdvancementsWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/PlayerAdvancementsWriteMixin.java), [`ServerStatsCounterWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/ServerStatsCounterWriteMixin.java), [`DimensionDataStorageWaitMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/DimensionDataStorageWaitMixin.java), [`NbtIoReadWaitMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/NbtIoReadWaitMixin.java), [`SaveFlushMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/SaveFlushMixin.java), [`LevelSaveFlushMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/LevelSaveFlushMixin.java), [`WorldAccessWaitMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/WorldAccessWaitMixin.java)

**Saved data and player files are written by a background writer.** An autosave makes the server thread gzip and write every changed saved-data file (data/*.dat of every dimension) and every player's .dat, advancements and stats file before the tick can go on. The server thread still builds each file's content at the same moment as before (the same NBT and text); one background writer then compresses and writes it with the same streams, the same temporary file and the same replace, strictly in order, so the files end up byte for byte the same. Bytes reach disk a moment later; a hard crash in that window loses the newest copy that vanilla would have written. Reads of these files through Minecraft's loaders and file readers, /save-all flush, world close, server stop and world backups wait for the writer first; a mod that opens such a file with its own stream can still see the previous copy in that moment. With /save-all flush, Forge's level-save event runs after the files are written (1.0.34); after an ordinary autosave it can run while they are still being written. Mods whose saved data writes its own file format (Mekanism, Create, Refined Storage, Structure Gel here) stay synchronous, so does saved data with its own text form (its own toString or hashCode, none here; until 1.0.33 that text was built on every save), and so do player .dat files while any mod listens to Forge's player-save event (none in this pack).

**Idea:** BetterAutoSave, Fast Async World Save and Paper's incremental saving, idea text only

**Measured:** 289 saved-data files from 0 bytes to 3 MB, 150 player saves, 40 advancement and 40 stats files came out byte for byte identical, also for unwritable files and broken tags (761 checks). All 500 data files of a reference server at once: the server thread 4.9 s -> 0.9 s. A real autosave of the reference server spent about 175 of its 588 ms in this compression and writing.

---

### vanilla_background_level_dat

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server thread of a running server) · **Kind:** opt

**Mixins:** [`LevelDatWriteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/LevelDatWriteMixin.java), [`LevelDatFlushMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/save_writer/LevelDatFlushMixin.java)

**level.dat is written by the same background writer.** Every autosave also rewrites level.dat (world settings plus Forge's registry snapshot, about 1.2 MB compressed on the reference server) on the server thread. The server thread still builds its content as before; the background writer of the switch above compresses it, writes the temporary file and replaces level.dat (keeping level.dat_old), in order with the other files. Bytes reach disk a moment later; a hard crash in that window loses the newest copy that vanilla would have written. /save-all flush, world close, server stop, backups and every read of level.dat wait for the writer first.

**Idea:** BetterAutoSave and Paper's incremental saving, idea text only

**Measured:** the same writer and proof as above; on the reference server the compression and writing of level.dat took about 80 ms of every autosave.

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_spawn_gate_visibility_memo

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`ServerLevelEntityManagerAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/ServerLevelEntityManagerAccessor.java), [`EntityManagerEpochsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/EntityManagerEpochsMixin.java), [`ServerLevelSaveEpochsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/ServerLevelSaveEpochsMixin.java), [`LevelChunkVisibilityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/LevelChunkVisibilityMixin.java), [`ServerChunkCacheSpawnGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn_gate/ServerChunkCacheSpawnGateMixin.java)

**Ticking chunks remember their spawning gate.** Every server tick asks, for each ticking chunk, whether natural spawning is allowed there: a lookup of the chunk in the entity manager's map of every loaded chunk, usually two cache misses per chunk. Each chunk now remembers its last answer. The map changes in one place only (a chunk's status change), and that change marks its 8x8-chunk region as changed, so every chunk of the region asks the map again; saves mark everything as changed. While nothing changes around a chunk, the answer comes from the chunk itself and is always the map's answer. Steps aside when ServerCore is installed, because ServerCore changes the same call.

**Idea:** our own (found in the 1.0.26 profile while measuring the natural-spawning census).

**Measured:** offline on the real classes, 1,000 ticking chunks among 6,000 loaded ones: 30.0 -> 10.5 ns per chunk warm, 251.7 -> 119.6 ns with the caches emptied (2.1x); 1.3 million answers identical over 250,000 status changes, saves and a moving player (80% of answers remembered while 24 edge chunks per tick change). In-game JFR before: the lookup was 1.8-2.8% of the integrated server thread (Bons and Furious 1.0.26).

---

### vanilla_tag_membership_ids

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`HolderReferenceTagIdsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tag_ids/HolderReferenceTagIdsMixin.java), [`TagKeyIdMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/tag_ids/TagKeyIdMixin.java)

**Tag tests compare tag numbers.** Every tag test of a block, item, entity type, fluid or biome ("is this block climbable", "is this item a sword") asks the holder's tag set, which hashes the tag key and compares it with the record's generated equals against colliding entries, touching each compared key, its name and both strings. Each tag key now carries a number for its content (equal keys always share a number), and each holder keeps the sorted numbers of its current tag set; a test compares numbers. The holder rebuilds its numbers whenever its tag set is another object (every tag load and reload), so the answer is always the set's own. Sets that are not the JDK's immutable sets keep the original call.

**Idea:** Leaf ("Cache block state tags"), idea text only; our design at the holder level covers every registry.

**Measured:** offline on the real classes, 3,000 holders: 41-55 -> 17-21 ns per test warm (2.1-2.6x), 106-185 -> 66-107 ns with the caches emptied (1.5-1.7x), no allocation; 561,200 tests identical over 29,900 tag rebinds, mutable and polluted sets and racing readers (577,000 checks). In-game JFR before: the tag set test was 2.5-2.9% of the integrated server thread (Bons and Furious 1.0.26), 90% of it in the key's equals.

**Since 1.0.34.** The values this control keeps on a record class are skipped by Gson. Up to 1.0.33 a mod that saves such a record with Gson failed with a `NoSuchMethodException`, because Gson asks a record for an accessor for every field it holds (reported with Dragon Mounts Remastered on Minecraft 1.21.1; no case is confirmed on Forge 1.20.1). Nothing else changes.

---

### vanilla_ticker_range_memo

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`DistanceManagerTrackerAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/DistanceManagerTrackerAccessor.java), [`TickingTrackerEpochsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/TickingTrackerEpochsMixin.java), [`TickerWrapperMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/TickerWrapperMemoMixin.java), [`LevelTickerContextMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/LevelTickerContextMixin.java), [`ServerLevelTickerGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ticker_gate/ServerLevelTickerGateMixin.java)

**Block-entity tickers remember whether their chunk ticks.** Every tick, each block entity in the level's ticking list asks whether its chunk is in block-ticking range: a lookup of the chunk in the ticket tracker's map. vanilla_block_ticking_range_memo answers a repeat of the same chunk, but most chunks hold one or two tickers and sculk sensors ask about other chunks in between, so the map lookups it leaves were still 3.6% of the integrated server thread. Each ticker now remembers its own last answer. The map changes in one place only, and every change advances the tracker's version and marks the 8x8-chunk region it touched, so a ticker asks the map again whenever its region may have changed. While nothing changes around it, the answer comes from the ticker itself and is always the map's answer. Other callers, and tickers of other mods, ask the map as before.

**Idea:** our own (found in the 1.0.26 profile: the cost vanilla_block_ticking_range_memo leaves).

**Measured:** offline on the real classes with vanilla_block_ticking_range_memo on: 30,000 tickers of 20 players 17.8 -> 10.0 ns per ticker (1.8x), 2,050 tickers of one player 10.5 -> 9.3 ns, the old memo's 11 bytes per ticker of garbage gone; 3.4 million loop answers identical with the switch on and off, over ticket changes during the loop, chunk unloads, other threads and other levels (93% remembered while a player moves). In-game JFR before: the lookup was 3.6-3.9% of the integrated server thread (Bons and Furious 1.0.26).

---

### vanilla_framed_map_holder_scan

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`MapItemSavedDataFramedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_framed_maps/MapItemSavedDataFramedMixin.java)

**Maps in item frames stop scanning every player's inventory for every player.** Every half second each map in an item frame updates itself once for every player in the dimension, and each of those updates checks, for every player the map has seen, whether that player carries the map, by scanning the whole inventory (with Curios, the curio slots too). For a map in a frame the answer cannot change what happens next (the map counts as carried because it is framed), so that inner check now skips the scan. The first check of each update, whose answer matters, maps held in hands, and other mods' map additions (Moonlight, Better Nether Map, Vivecraft) are unchanged; markers, frames and the data sent to players stay the same.

**Idea:** Lithium (framed map updates), Paper ("Improve Maps in item frames performance"), titles and idea text only

**Measured:** public value; not visible in this pack (0.000% in our own recordings). Offline on the real classes, one framed map's update: 1 player 996 -> 765 ns (1.30x), 10 players 7.2 -> 5.1 us (1.40x), 30 players 21.8 -> 15.9 us (1.38x), without Curios' extra slot scan; 600 scenarios (50,400 updates with held maps, removed players and players carrying copies) left identical markers, frames and player states.

---

### vanilla_game_event_registry_lookup

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`GameEventDispatcherMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_game_events/GameEventDispatcherMixin.java), [`LevelChunkRegistriesAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_game_events/LevelChunkRegistriesAccessor.java)

**Game events skip chunk sections without listeners instead of creating empty registries.** Every game event (a step, a landing, a splash, eating, a block change, a door or chest...) is offered to the listener registry of every chunk section within 16 blocks, 27 sections. Asking a section for its registry creates an empty one when there is none, and the chunk keeps it for as long as it is loaded, so the next event visits it again. Events now read the registry a section already has and pass over sections that have none, without creating anything. An empty registry has no listener to tell, so the same listeners hear the same events in the same order; block entities and mods that register or remove listeners still use the original lookup, and Valkyrien Skies' handling of events on ships is unchanged.

**Idea:** Lithium (game event dispatch without empty section dispatchers), idea text only

**Measured:** public value; not visible in this pack (game event dispatch was 0-0.26% of the integrated server thread in Bons and Furious 1.0.26). Offline on the real classes: an event with no listener nearby 627 -> 213 ns and 888 -> 24 B (2.9x), with a listener in 4% / 30% of the sections 2.8x / 1.6x, a busy sculk area where every section has listeners unchanged; 300 scenarios with 129,000 events, listeners added and removed during events: identical deliveries, while vanilla kept 346,753 empty registries and the switch 1,202.

---

### vanilla_goal_flags_none_disabled

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`GoalSelectorFlagsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_goal_flags/GoalSelectorFlagsMixin.java)

**Goal selectors skip the disabled-flag loop when nothing is disabled.** Every other tick each mob's goal selectors ask, for every goal, whether one of the goal's control flags (move, look, jump, target) is disabled: a loop over the goal's flags. Flags are only disabled while a rider steers the mob or it sits in a boat, so for nearly every mob the answer is no and the loop decides nothing. The goal's flags are still read once, as before; while nothing is disabled the loop gets an empty set and answers no straight away. Any disabled flag, or a goal without a flag set, runs the original loop.

**Idea:** Paper (goal selector flag sets); idea text only

**Measured:** GoalSelector's flag test is 0.08-0.35% of the integrated server thread (Bons and Furious 1.0.26). Offline on the real classes, 4-12 goals per selector, three runs: 1.06-1.22x per selector tick with Radium's goal set (e.g. 260 -> 229 ns), 1.05-1.26x with vanilla's; unchanged (0.94-1.06x) when a flag is disabled; 400,000 operations identical to vanilla incl. every goal call.

---

### vanilla_item_merge_candidates

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`ItemEntityMergeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_item_merge/ItemEntityMergeMixin.java)

**Item merges leave out neighbours that cannot merge before the merge loop.** Every item entity looks for neighbours to merge with every 2 to 40 ticks: it collects every item entity in a small box around it and then tries each one, so in a pile it checks every entity of every other item twice and runs the merge test on it as well. The collection now leaves out the neighbours that the merge test would reject on its first two checks (another item, or both counts together above the stack size), using the same comparisons; everything else goes through vanilla's own checks in the same order. The count check is used only while every stack involved holds at most 64, where the merges themselves cannot change its answer, and items with their own stack-size code are never left out. Same merges in the same order, same capability and stack-size calls.

**Idea:** Lithium (item entity merging grouped by item), idea text only

**Measured:** public value; not visible in this pack (item merging was 0-0.06% of the integrated server thread in Bons and Furious 1.0.26). Offline on the real classes: a 500-entity pile of 50 item types 33.9 -> 17.8 us and 4,161 -> 566 B per merge attempt (1.9x), one item type over half full 1.8x, a 500-entity mob-farm pile with 60% full stacks 1.3x; with Tactical Fishing's merge check (as in this pack) 15.5 kB -> 0.6 kB per attempt. 400 random piles (56,384 merge attempts, 4,215 merges, capability stacks, stacks above 64, items with their own stack size) identical to vanilla.

**Since 1.0.34.** A mod's item class whose methods name classes that exist only on the client now takes the original code path. Up to 1.0.33 such a class stopped a dedicated server: this control looks at the methods of those classes, and on a server Java cannot load the client classes they name. In our test pack, Create's potato cannon dropped next to another item stack was enough.

---

### vanilla_long_jump_weighted_pick

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`LongJumpToRandomPosMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_long_jump/LongJumpToRandomPosMixin.java)

**Goats and frogs pick long-jump targets without walking the whole candidate list per pick.** Before a long jump, a goat lists every block in an 11 x 11 x 11 box around it (1,330 candidates; a frog 404) and then draws them one at a time, weighted by distance, until one is a usable landing spot. Every draw adds up all remaining weights, walks the list to the drawn one and searches the list again to remove it, and on a steep slope a goat can go through hundreds of draws in one tick (a frog that wants lily pads empties its whole list in one go). The switch keeps running sums of the weights beside the list, so a draw finds its candidate directly. It makes the same random draw, picks the same candidate and leaves the same list, and checks the list against its sums before every pick (any other change to the list falls back to vanilla's own selection with the same draw). Only vanilla's goat and frog behaviours are handled; other mods' jumping mobs keep the original code.

**Idea:** Lithium (long-jump weighted choice), idea text only

**Measured:** public value; not visible in this pack (no goat jumped during our own recordings). Offline on the real classes: a goat's 1,330 candidates drawn to the end 1.88 ms -> 0.22 ms (8.6x, 1,412 -> 163 ns per draw), a frog's 404 3.5x, a frog draining its list for preferred blocks 2.4x; 600 scenarios (491,000 draws incl. replaced lists and removals behind its back) gave the same candidates, the same lists and the same random numbers.

---

### vanilla_raycast_fluid_none

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`LevelClipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_raycast/LevelClipMixin.java), [`ClipContextAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_raycast/ClipContextAccessor.java)

**Raycasts that ignore fluids skip the fluid reads.** Every step of a raycast reads the fluid in the block it crosses, even when the ray ignores fluids (mobs' line of sight, projectile flight, explosion exposure): for those rays the fluid never matters, and the read is a second chunk lookup of the same position plus a section read. Level now runs such rays with Minecraft's own ray walk and makes every call of the original step except that read. Every other ray, and every level whose class has its own fluid lookup, runs the original code. Stands down whenever another mod gives Level its own raycast (Valkyrien Skies' ship raycasts, or any other mod's): that mod's raycast is kept.

**Idea:** Lithium (raycast), Paper ("Don't lookup fluid state when raytracing"); idea text only

**Measured:** public value; not visible in this pack (0.00% of the integrated server thread, Bons and Furious 1.0.26; and it stands down here because Valkyrien Skies is installed). Offline on the real classes, line-of-sight rays of 8-32 blocks: 1,194 -> 919 ns per ray with vanilla's chunk cache, 1,078 -> 734 ns with Radium's (1.3-1.5x); other rays unchanged; 40,000 rays identical to vanilla incl. chunk lookups, chunk cache and load tickets.

---

### vanilla_turtle_egg_search_sections

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`MoveToBlockGoalSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_search/MoveToBlockGoalSearchMixin.java), [`RemoveBlockGoalAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_search/RemoveBlockGoalAccessor.java)

**Turtle-egg searches skip sections that cannot hold the target.** Zombies, husks, drowned, zombie villagers and zombified piglins (and mod goals built on the same RemoveBlockGoal, such as Alex's Mobs' and Naturalist's egg goals) look for their target block every 5-10 seconds: about 15,500 positions, each a chunk lookup and two block reads. The search now visits the same positions in the same order and makes the same chunk lookups, but skips the block reads in chunk sections whose palette holds neither the target block nor a block with its own canEntityDestroy: there the test is a pure "no". Every other position runs the goal's own test. Applies only to goal and mob classes that keep vanilla's search, test and restriction methods (checked once per class).

**Idea:** Lithium (non-POI block searches), Leaf, Mobtimizations; idea text only

**Measured:** public value; not visible in this pack (0.00% of the integrated server thread, Bons and Furious 1.0.26). Offline on the real classes, natural terrain: 1,221 -> 673 us per search with vanilla's chunk cache, 925 -> 502 us with Radium's (1.8x; +332 bytes per search); 6,000 searches identical to vanilla incl. chunk lookups, chunk cache and every canEntityDestroy call.

---

### vanilla_repellent_search_sections

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`PiglinRepellentSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_search/PiglinRepellentSearchMixin.java), [`HoglinRepellentSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_search/HoglinRepellentSearchMixin.java)

**Piglin and hoglin repellent searches skip sections without a repellent.** Every piglin and hoglin sensor run (about once a second per mob) looks for the nearest repellent block (soul fire, soul lanterns, warped fungus, ...): 2,601 positions, each a block read and a tag test. The search now visits the same positions in the same order with the same chunk lookups, but skips the block reads in chunk sections whose palette holds no repellent; the first hit is the same position, returned the same way. Only when the whole search box is inside the build height and outside debug worlds; otherwise the original runs.

**Idea:** Lithium (non-POI block searches), Leaf; idea text only

**Measured:** public value; not visible in this pack (0.00% of the integrated server thread, Bons and Furious 1.0.26). Offline on the real classes, nether terrain: 144 -> 80 us per search with vanilla's chunk cache, 105 -> 68 us with Radium's (1.5-1.8x; +32 bytes per search); 6,000 searches identical to vanilla incl. chunk lookups, chunk cache and load tickets.

**Since 1.0.45** the search also runs where other mods' ServerLevel mixins carry a synthetic "getChunk(int, int)" bridge (javac's forward to the same Level method): before, the switch took such a bridge for an override and kept the original search on every server level (in this pack: Corgilib, Friends and Foes, Moonlight, Oh The Trees You'll Grow, Supplementaries, The Bumblezone). A level type that really reads blocks its own way still keeps the original search and is named once in the log.

**Measured** (1.0.45, Core Ultra 9 285K): on the transformed ServerLevel with every other mod's mixin on it, with and without Radium, 3,000 piglin / hoglin searches each (30,008 checks, 0 differences); a repellent search 42 -> 28 us (Radium), 56 -> 31 us.

---

### vanilla_strip_formatting_fast_path

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`StripFormattingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_text/StripFormattingMixin.java)

**Formatting-code strip without a regex for plain text.** Minecraft removes colour and style codes from a text by running a pattern search over it, even when the text has none. JEI does this for every tooltip line of every item while it builds its search index at world join. A formatting code always starts with the section sign, so a text without one comes back exactly as it went in: the very same text object. Such texts are now returned directly; texts with a section sign still go through the pattern search.

**Idea:** JEIOptimizer (cheaper single-threaded JEI index build), idea text only; the fast path itself is ours

**Measured:** offline on Minecraft's own class, 2,036,620 strings (159,459 item names and tooltip lines from this pack, every single character, random texts with real codes) gave the same result, the same object where the original returns its input; 235 -> 26 ns and 208 -> 0 bytes per call.

---

### vanilla_entity_class_count_layer

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`EntityClassCountStorageMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/EntityClassCountStorageMixin.java), [`EntityClassCountSectionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/EntityClassCountSectionMixin.java), [`LevelClassCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/LevelClassCountMixin.java), [`EntityGetterClassCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/EntityGetterClassCountMixin.java)

**Vanilla: a few entity types are counted where each level keeps its entities.** Needed by crittersandcompanions_red_panda_gate, fdbosses_spawner_presence_gate, (since 1.0.45) the five camera-shake gates and (since 1.0.46) immersiveaircraft_vehicle_trace_gate and knightlib_bone_hitbox_gate; it does nothing by itself. Each level keeps a count of red pandas (Critters and Companions), of boss spawners, Malkuth spawners and Chesed kinetic fields (FD Bosses), since 1.0.45 of the camera-shake entities of Cataclysm, Legendary Monsters, Mowzie's Mobs and Cryptic Foes and of Alex's Caves' screen-shaking creatures and, since 1.0.46, of Immersive Aircraft's vehicles and KnightLib's bone-hitbox entities, updated in the two places where an entity enters or leaves one of the level's entity sections. Searches are not changed by this switch. If something makes a count doubtful (two entities with the same id in one section, or an entity added from another thread), that level's gates run their original searches from then on, with one warning. -Dbons_and_furious.entityClassCountLayer.shadow=true checks every "none" answer by walking the level (for testing).

**Measured:** offline on the game's own entity managers, 24,000 random adds, moves, removals, visibility changes and unloads with all ten counted types (an interface among them): every count equal to a full walk of the sections (4.71 million checks), and every duplicate-id or wrong-thread case was caught. Cost: about 5 ns per entity entering or leaving a section, about 30 ns for a counted entity (Core Ultra 9 285K, 1.0.45).

---

### vanilla_entity_section_x_overflow

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`EntitySectionXOverflowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_c2/EntitySectionXOverflowMixin.java)

**Vanilla: entity searches that reach block X 33,554,416 no longer throw.** Minecraft finds entities by reading its entity sections one x column at a time. For the column at block X 33,554,416..33,554,431 (and every 67,108,864 blocks from there, for example -33,554,448..-33,554,433) the end of that read overflows and the game throws "Start element is larger than end element", which crashes the thread that searched. Any entity search whose box touches that column does it, for example a runaway Relics essence or a mod's very large search box. That column is now read up to its last section; every other read is the original one, so every search that worked before gives the same result. Loading and unloading the entities of the chunk at x 2,097,151, z -1 had the same overflow and is fixed the same way.

**Measured:** offline on the transformed class against the original, 90,000 random searches and 40,448 chunk reads: 29,013 searches crashed the original and now return the right sections, all others gave identical results. Ordinary searches cost the same as before (4.7 us, no allocation).

**Since 1.0.48.1.** When another mod has already changed one of the two calls this control changes (it replaces the method, or changes the call itself first), the control leaves that call to the other mod and keeps its fix on the other call, with one log line naming the method and, when Mixin recorded it, the other mod's mixin. With 1.0.30 to 1.0.48 such a mod stopped world creation ("Critical injection failure ... (1/2) succeeded"); on those versions `vanilla_entity_section_x_overflow=false` avoids it.

**Fixed in 1.1.2.** Terbium 0.1.0 replaces `EntitySectionStorage.forEachAccessibleNonEmptySection`, one of the two methods this control changes, and Mixin then refused this control's patch: the game stopped when a world loaded. The control now steps aside next to Terbium, with one log line, and so do six more controls whose code Terbium also changes (see [[Known conflicts and workarounds]]).

---

### vanilla_cursor_counters

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`Cursor3DCounterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_c2/Cursor3DCounterMixin.java)

**Vanilla: the cell walker of block collision checks counts instead of dividing.** Collision checks (for example the check for the block an entity stands on, which runs for moving entities every tick) walk the blocks of a small box with a cursor that worked out the x, y and z of every cell from a running number with two integer divisions. For every box it is used with (all three sizes positive, fewer than 2.1 billion cells) the cursor now steps x and carries into y and z: the same cells in the same order with the same values. Any other cursor runs the original code.

**Measured:** offline on the transformed class against the original, 9,000 cursors (including zero, negative, huge and overflowing sizes) gave identical cells, 69.7 million checks. Per cell 4.7 -> 2.8 ns (two runs: 5.7 -> 4.3 ns), no allocation; a collision check of an entity at ground level 907 -> 826 ns.

---

### vanilla_mob_class_warmup

**Since:** 1.0.35 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts in the JVM that runs a server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`ServerStartedWarmupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_mob_warmup/ServerStartedWarmupMixin.java)

**Vanilla: mob classes are prepared on a background thread before their first spawn.** The first time each kind of mob spawns in a session, the server thread loads and verifies that mob's classes and its AI classes (goals, brain tasks, navigation) through Forge's class loader, which passes every class through the mod transformers. When night falls, many kinds of monsters spawn for the first time within seconds, and those first spawns arrive as lag spikes. Once a server has started, a background thread now loads and verifies the same classes: the entity classes the registered entity types construct, mod classes that extend the vanilla AI types, and the vanilla entity and path finding classes. Nothing is constructed and no static initializer runs, so the game later does exactly the same work, minus the loading. Mixin classes and classes built on client-only classes are left alone, and a class whose constructor names a client-only class is loaded but not verified. One log line reports how many classes and how long.

**Idea:** our own (found while measuring night-time spawn lag with Mobtimizations installed, 2026-10-08)

**Measured:** a 480-mod pack with a survival player at midnight and natural spawning, the first 400 ticks of the first night, three runs each way: time spent in ticks over 50 ms 337 -> 252 ms (Core Ultra 9 285K) and 562 -> 410 ms (Ryzen 9 3900X), worst tick 279 -> 241 ms and 395 -> 352 ms. About 7,100 classes in 1.9-3.2 s on the background thread; no added log lines.

**Note.** 1.0.35's description said 1.3-1.4 s, a figure from the build before the released one; the released jar also reads each class's constructor first, and the description says so since 1.0.36. Apart from its one count line, it adds no log lines. The warm-up costs about 7 MB of class memory, and joining a single-player world takes about half a second longer while it runs.

---

### vanilla_state_codec_dispatch_memo

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`StateHolderDispatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_chunk_codecs/StateHolderDispatchMixin.java)

**Vanilla: chunk saving and loading reuse each block's state codec.** Every block state written to or read from a chunk section's palette goes through BlockState.CODEC, which builds a new small codec for that block each time (about ten objects, four of them with their own maps). The codec it builds depends only on the block's default state, so the one built first is now kept for each block and handed back while the block's default state is the same object. Saved chunks, loaded states and error messages stay exactly the same.

**Idea:** C2ME, Gale, Leaves and Bellows (faster chunk serialization), idea text only

**Measured:** 10,000 real chunks of a 480-mod pack (2.0 million palette entries) and 600 damaged palettes encoded and decoded both ways: identical NBT bytes, states and errors. 11-13% less memory allocated per block state encoded or decoded (276-317 bytes); time unchanged within noise (Core Ultra 9 285K).

---

### vanilla_chunk_biome_codec_memo

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ChunkSerializerBiomeCodecMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_chunk_codecs/ChunkSerializerBiomeCodecMixin.java)

**Vanilla: chunk saving and loading build the biome codec once.** Every chunk written or read first builds the complete codec for its biome sections (dozens of objects). That codec only refers to the biome registry, which stays the same while the world is open, so it is now built once and reused while the same registry is asked again and its plains biome entry is the same object.

**Idea:** C2ME, Gale and Leaves (faster chunk serialization), idea text only

**Measured:** about 1.2 us and 6.4 KB less per chunk written or read (Core Ultra 9 285K); 10,000 real chunks and 200 damaged biome palettes gave identical NBT bytes, biomes and errors.

**Fixed in 1.0.49.** In single player this control and `vanilla_chunk_palette_direct_nbt` kept every world opened in one game session in memory, with its world-generation registries. Their memos are now kept per biome registry and let go when the server stops.

---

### vanilla_chunk_palette_direct_nbt

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ChunkSerializerPaletteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_chunk_codecs/ChunkSerializerPaletteMixin.java)

**Vanilla: chunk palettes are written directly.** When a chunk is saved, each section's block palette and biome palette are converted to NBT through Minecraft's generic codec system, which creates many short-lived helper objects per palette entry. The same NBT is now built directly. Each block state and biome is first checked once against the regular codec's real output (same tags, same key order, same values); anything that does not match exactly, and any entry the codec reports an error for, keeps going through the regular codec. The biome part works together with [`vanilla_chunk_biome_codec_memo`](#vanilla_chunk_biome_codec_memo).

**Idea:** C2ME ("reduced allocation chunk serializer"), Gale and Leaves ("Faster chunk serialization"), Bellows, idea text only

**Measured:** block section 930 -> 325 ns and 4.7 -> 1.4 KB for everything after the palette packing, biome section 430 -> 250 ns and 2.2 -> 1.2 KB: about 37 us and 210 KB less per saved chunk of 48 sections (Core Ultra 9 285K). 10,000 real chunks (960,000 section palettes, 99.9% written directly) and 900 synthetic palettes of every kind gave identical NBT bytes, also after the same later edits.

**Since 1.0.39.** Chunk sections that another mod keeps in its own block storage are left to the regular writer. Bye Pregen 1.1.2.4 keeps chunks that are still being generated that way, and with 1.0.36 to 1.0.38 those chunks were not saved (the log shows `Failed to save chunk` with `UnsupportedOperationException`). On those versions, set `vanilla_chunk_palette_direct_nbt=false` next to Bye Pregen.

**Fixed in 1.0.49.** In single player this control and `vanilla_chunk_biome_codec_memo` kept every world opened in one game session in memory, with its world-generation registries. Their memos are now kept per biome registry and let go when the server stops.

---

### vanilla_ticking_tracker_prune

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (every server level, incl. the integrated server) · **Kind:** fix

**Mixin:** [`TickingTrackerPruneMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_ticking_prune/TickingTrackerPruneMixin.java)

**Vanilla: chunks that stop ticking are forgotten by the simulation-distance tracker [FIX].** Each dimension remembers how close every chunk is to a player's simulation distance. When a chunk leaves that distance, Minecraft writes the "not ticking" level for it instead of forgetting it, so every chunk any player ever came near stays in that table for as long as the dimension is loaded, and the table only grows. Such a chunk is now removed; the table answers "not ticking" for chunks it does not hold, so every answer stays the same and only the memory goes. Bons' own block and entity ticking-range memos, which watch the same table, work as before.

**Idea:** Saturn ("Ticking Tracker memory leak fix"), idea text only

**Measured:** after a 4,000-chunk walk at simulation distance 8 the table holds 361 instead of 55,917 chunks (about 5 KB instead of 1.2 MB per walked player and dimension, growing with every new chunk visited); 3,000 random ticket changes gave identical answers for every chunk and identical memo counters.

**Since 1.0.48.** Collections Of Optimizations 5.6 and newer replace `TickingTracker.setLevel`, the method this control changes, and the two changes cannot be applied together: with 1.0.36 to 1.0.47 every world start stopped next to those versions. While COO's `vanilla.tickingLevelMemo` option is on (its default), this control now steps aside with one log line and COO's version of the method runs; that version keeps the "not ticking" entries, so the table grows as it does without this control. With that option or COO's master switch off, this control applies and COO's change to the method is left out. On 1.0.36 to 1.0.47, `vanilla_ticking_tracker_prune=false` avoids the crash.

---

### vanilla_inventory_trigger_index

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (the server, incl. the integrated server) · **Kind:** opt

**Mixins:** [`InventoryChangeTriggerContextMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_inventory_index/InventoryChangeTriggerContextMixin.java), [`ItemPredicateFieldsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_inventory_index/ItemPredicateFieldsAccessor.java), [`SimpleCriterionTriggerIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_inventory_index/SimpleCriterionTriggerIndexMixin.java), [`TriggerInstancePredicatesAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_inventory_index/TriggerInstancePredicatesAccessor.java)

**Vanilla: inventory changes test only the advancement conditions that can match.** Every time a slot of a player's inventory changes (picking up items, every slot a container moves), Minecraft tests every unfinished "has item" advancement condition of that player one by one; this pack has about 21,700 of them (recipe advancements included). Each player now keeps an index: conditions that only ask for one of a fixed list of items are filed under those items, so only the conditions filed under the changed item, and all other conditions, are tested, in exactly the order Minecraft uses. For the conditions left out Minecraft's test can only answer "no" without doing anything else, so grants, their order and everything else stay the same. The index is rebuilt whenever the player's conditions change. It steps aside if another mod changes these classes (BCLib's shears rule and Tinkers' Jewelry's enchantment hook are handled).

**Idea:** InventoryAdvancementAccelerator, idea text only (exact form: no sampling, no periodic full checks)

**Measured:** one inventory change with all 21,600 conditions 930 -> 135 us, with 2,300 (a player's typical count here) 49 -> 14 us; a 36-slot container opening 33.6 -> 5.0 ms and 1.7 -> 0.5 ms (Core Ultra 9 285K). 20,000 replayed inventory changes over the pack's own conditions gave the same 1.94 million grants in the same order.

**Fixed in 1.1.4.** Next to BCLib 20 this control had switched itself off, because it did not know the way BCLib reads the items of an item condition. It works there again.

---

### vanilla_selector_single_type

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (server levels, incl. the integrated server) · **Kind:** opt

**Mixin:** [`EntitySelectorSingleTypeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorSingleTypeMixin.java)

**Vanilla: data pack selectors with one entity type look only at that type's entities.** Speed: a selector such as @e[type=armor_stand,tag=...] without a distance or box makes Minecraft check every loaded entity of every dimension, one by one, to find the few of that type. The selector now visits only the entities of that type (through the same per-type list vanilla_selector_type_index keeps), in the same order, and runs the same checks on each, so the selected entities, their order and the limit are unchanged. Needs vanilla_selector_type_index for the speed-up (without it the selector runs exactly as vanilla).

**Idea:** Bellows ("entities are cached based on their type"), idea text only

**Measured:** with 1,800 loaded entities one such scan took 16-22 microseconds before and 1-4 after (5 to 16 times faster), with 4,800 entities 50-66 before and 2.5-10 after; this pack runs about five of them every tick (Forgotten Ruins, Blossom, Dungeons and Taverns, Reworked Phantoms) and Scorched runs ten more in its tick clock.

---

### vanilla_selector_find_loop

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (server levels, incl. the integrated server) · **Kind:** opt

**Mixin:** [`EntitySelectorFindMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorFindMixin.java)

**Vanilla: entity selector results are filtered without building a stream stage.** Memory: every command that takes entities (execute as @e[...], kill, tp, data, ...) passes the selector's result through a stream filter that drops entities of disabled experimental features. The same check now runs in a plain loop over the same list, and the result is the same unmodifiable list with the same entities in the same order.

**Idea:** Paper ("Remove streams from hot code"), title only

**Measured:** about 160 to 180 bytes less garbage per selector use (4 to 8 KB less for results of 600 to 1,600 entities); the time is unchanged within measurement noise.

---

### vanilla_selector_tag_index

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (server levels, incl. the integrated server) · **Kind:** opt

**Mixins:** [`EntityTagsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntityTagsMixin.java), [`EntitySelectorParserTagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorParserTagMixin.java), [`EntitySelectorTagOptionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorTagOptionMixin.java), [`EntitySelectorTagScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorTagScanMixin.java)

**Vanilla: data pack selectors with a tag= look only at the entities holding that tag.** Speed: a selector such as @e[tag=ancient_golem] without a distance or box makes Minecraft check every loaded entity of every dimension for the tag. Each dimension now keeps, for the tags such selectors ask for, the list of entities holding the tag, kept up to date by the entities' own tag sets, and the selector visits only those (plus the entities of classes that change how they are checked), in the same order and with the same checks, so the selected entities, their order and the limit are unchanged. When the selector also names a type and that type's list is shorter, the type list is used instead. Needs vanilla_selector_type_index (without it the selector runs exactly as vanilla).

**Idea:** Bellows ("entities are cached based on their type"), idea text only

**Measured:** with 1,800 loaded entities a scan for a rare tag took about 100 microseconds before and 8-10 after (11 to 13 times faster; for a tag a quarter of all entities hold, 3 times), with 4,800 entities about 600 before and 24-28 after; this pack runs about 20 such scans every tick (Forgotten Ruins, Moonlit Monoliths, Blossom). Adding or removing a tag costs about 25 nanoseconds more while a list for that tag exists.

---

### vanilla_spawn_area_preload

**Since:** 1.0.42 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** opt

**Mixin:** [`ServerStartingPreloadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_spawn_preload/ServerStartingPreloadMixin.java)

**Spawn area generated while the server starts and kept loaded without ticking.** Vanilla keeps the chunks around spawn loaded, so a new player's spawn spot is always ready. Mods that remove the spawn chunks to save memory and tick time (ModernFix's mixin.perf.remove_spawn_chunks) leave that area to be generated when someone logs in, and the first login after a start, or into a fresh world, can wait long enough to time out. With this switch the server generates the area a first login can need (vanilla's spawn search radius, at most 64 blocks, plus a two-chunk margin) while it starts, before logins open, and keeps it loaded without block or entity ticking. The tickets live in memory only and end with the server. With vanilla's spawn chunks in place that area is already loaded and the switch changes nothing; where they were removed, startup takes longer on a fresh world and the area (about 36 chunks) stays in memory without ticking.

**Idea:** ours

**Measured:** a fresh player's join that hung for about 34 s (past the 30 s login timeout) reached gameplay in 1.2, 0.2 and 0.2 s over three logins. Preparing the 36 chunks took 39 s on a fresh world and about 1 s on an explored one.

**Fixed in 1.0.49.** A dedicated server's watchdog could stop the first start while the spawn area was still being prepared (seen with ModernFix's `remove_spawn_chunks` and the default `max-tick-time`). The wait now keeps the watchdog informed, as vanilla's own spawn preparation does.

---

### vanilla_leveldat_encode_reuse

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`ParameterListCodecMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_leveldat_encode/ParameterListCodecMixin.java)

**level.dat reuses its unchanged biome lists.** Every level.dat save (each autosave and the stop) encodes the world's whole generation settings again on the server thread. Dimensions that keep their biome list inside the save (here graveyard:past with 7,593 entries and Terralith's overworld) re-encode it entry by entry, about 20 ms per save in this pack. While such a list is unchanged (the same list of the same entries, the same registries) its last encoding is now read back from the bytes kept from the first save instead. The list cannot change without being noticed, and reading the bytes back gives the same tags in the same order, so level.dat is byte for byte what it was.

**Idea:** ours

**Measured:** this pack's level.dat save on a dedicated server, createTag 23.3 -> 13.1 ms and the whole save 180 -> 154 ms (Core Ultra 9 285K); 3,463 offline and 718 shadow byte comparisons identical.

**Fixed in 1.0.49.** This control could keep a closed world's registries in memory. Its kept encodings are now dropped when the server stops.

---

### vanilla_fire_scan_idle_skip

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** BOTH (acts on the server, also the integrated one in single player) · **Kind:** opt

**Mixin:** [`EntityFireIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_entity/EntityFireIdleMixin.java)

**Moving entities that are not burning skip the block reads of their fire check.** At the end of every movement, every moving entity reads all blocks in its box to see whether fire or lava touches it. For an entity that is not burning and whose fire timer already holds its reset value, the answer only decides whether the timer is set to the value it already has. For such entities the block reads are now skipped: the same chunk lookups still run and the timer is set exactly as before. The one internal difference: when fire or lava does touch such an entity (a strider in lava, for example), the timer is written once more with the value it already holds. Burning entities, mobs whose mod changes the fire timer methods, and boxes reaching outside the world height are left as before; the check also steps aside when Radium applies its experimental fire and lava cache. A client resets the fire timer of every entity each tick, so there the check practically never applies. Each class that keeps the check off is named once in the log.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1): its option vanilla.skipIrrelevantFireScan skips the same fire scan. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the transformed Entity, Level and ServerLevel with every other mod's mixins on them, with and without Radium (Core Ultra 9 285K): 30,000 random boxes, timers, fire-immune mobs, players, fire, lava and loaded or unloaded chunks per run (105,909 checks each, 0 differences besides the one above). An idle mob's fire check: 191 ns -> 52 ns with Radium, 216 ns -> 77 ns without (the original stream: 282 / 345 ns). On a dedicated server with mobs by fire and lava: 896,964 checks against the original, 0 differences.

---

### vanilla_owner_name_empty_skip

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`OldUsersConverterOwnerNameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_owner_name/OldUsersConverterOwnerNameMixin.java)

**Wild animal loads without an owner exception.** Loading any tameable animal or horse without an owner (every wild one; with Untamed Wilds 3 of every 4 saved entities here) parses the empty owner name as a UUID, which always throws and is caught into "no owner". The empty name now gives "no owner" directly; every other name is parsed as before, so owners load the same.

**Idea:** Collections Of Optimizations (vanilla.skipEmptyOwnerUuidParse), idea text only

With Collections Of Optimizations (tested 5.1): its option vanilla.skipEmptyOwnerUuidParse skips the same parse. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** owner lookup 624 -> 7 ns (100 extra frames: 2,420 -> 7 ns); a wild wolf's NBT load 2,256 -> 1,253 ns, re-saved NBT identical; 100,022 names identical (Core Ultra 9 285K, JDK 21)

---

### vanilla_zip_pack_listing_index

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`FilePackResourcesZipIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_zip_index/FilePackResourcesZipIndexMixin.java)

**Zipped resource and data packs list a folder from an index.** Listing a folder of a zipped resource or data pack walks every entry of the zip (a new ZipEntry and a lock per entry), and a reload lists every folder of every namespace the zip declares: Better Leaves (54 namespaces, 3,428 entries) is walked 54 times per folder. The first listing now sorts the zip's entries once into buckets by their first three folder levels; later listings give vanilla's own filter loop only that bucket, in the zip's order, so the same files come out in the same order with the same warnings. A zip with duplicate entry names is walked as before. Steps aside when ModernFix's own zip index (stability level BETA) or another mod's untested mixin is on FilePackResources.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1): its option vanilla.indexZipPacks indexes the same zips. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured** (Core Ultra 9 285K): 20 enabled zips, 3,472 listings per reload-like sweep: 305.0 ms -> 11.9 ms and 1,476 MB -> 7.7 MB allocated; 124,930 listings over 65 zips and synthetic edge cases identical to vanilla (0 mismatches)

---

### vanilla_goal_class_presence_gate

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH (where mob AI runs) · **Kind:** opt

**Mixins:** [`AvoidEntityGoalPresenceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/AvoidEntityGoalPresenceMixin.java), [`TargetGoalPresenceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/TargetGoalPresenceMixin.java)

**Vanilla: a marked avoid or target goal leaves out its entity walk while its level holds none of its kind.** Needed by alexsmobs_creeper_avoid_presence_gate, alexsmobs_spider_fly_presence_gate, dummmmmmy_scarecrow_presence_gate and primitivemobs_avoid_presence_gate; it does nothing by itself. Those switches mark the avoid and target goals their mod gives to mobs. While the mob's level holds no entity of the goal's kind (vanilla_entity_class_count_layer counts them), the goal's search leaves out its walk over the entity sections (vanilla_entity_walk_skip), which could find nothing; the goal itself runs unchanged: the same answer, the same random draw, the same profiler count. Every other goal, and every goal while such an entity exists anywhere in the level, runs as before.

**Idea:** Collections Of Optimizations (dummmmmmy.scarecrowScanInterval, primitivemobs avoid intervals, alexsmobs goal options), idea text only

**Measured:** offline on the game's own goals, level and entity classes, 2,800 goal calls with and without the gates gave the same answers, targets, exceptions and profiler counts (1,950 walks left out). With 300 mobs around, a marked avoid goal's check takes 51 ns and 168 bytes instead of 247 ns and 249 bytes, a marked target goal's search 63 ns instead of 413 ns; a goal nobody marked pays 16 bytes more per check and no measurable time (Core Ultra 9 285K).

---

### vanilla_attribute_instance_fast_lookup

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Radium's attribute map too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`AttributeMapFastLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/attribute_lookup/AttributeMapFastLookupMixin.java)

**Attribute lookups answer held and impossible attributes directly.** Every attribute read of every living entity (speed, damage, armor, every mod's attributes) goes through the entity's attribute map, which answers each lookup with a computeIfAbsent and a new lambda, even when the instance is already there or when the entity cannot have that attribute at all. A held instance is now returned straight from the map, and an attribute the entity's type does not have answers "none" without the lambda; only a first lookup of an attribute the type has (the instance is created then) takes the old path. The answers, the instances and the map are the same.

**Idea:** Collections Of Optimizations (vanilla.fastAttributeInstanceLookup), idea text only

With Collections Of Optimizations: COO's vanilla.fastAttributeInstanceLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** held attribute 10.50 -> 8.21 ns and 16 -> 0 bytes, an attribute the mob lacks 23.96 -> 12.75 ns and 32 -> 0 bytes per lookup (Radium's map 6.04 -> 4.47 and 13.00 -> 11.65 ns), Ryzen 9 3900X; 161,792 checks identical, 63,540 shadow checks without a mismatch.

---

### vanilla_effect_refresh_modifier_keep

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) · **Side:** SERVER · **Kind:** opt

**Mixins:** [`LivingEntityEffectRefreshMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/attribute_lookup/LivingEntityEffectRefreshMixin.java), [`MobEffectTemplatesAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/attribute_lookup/MobEffectTemplatesAccessor.java), [`AttributeMapRefreshAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/attribute_lookup/AttributeMapRefreshAccessor.java)

**Refreshing an effect at the same strength keeps its attribute modifiers.** When an entity gets an effect it already has (auras, beacons, conduits, Dungeons Delight's Monster Yam giving every undead around it Strength and Speed every tick), the game removes the effect's attribute modifiers and adds them back, which marks the attributes changed, recomputes them and sends an attribute update packet for every such mob every tick (plus Apothic Attributes' value-change event pair). When every modifier the effect adds is already there exactly as it would be added (same id, name, amount, operation, permanent), both steps are now left out; a stronger or weaker refresh, a missing or changed modifier, or an effect with its own attribute code runs them as before. Exact variant: refreshing an effect at an unchanged amplifier no longer re-adds its modifiers (no recompute, no update packet, no event pair); the held modifiers stay the same objects in the same order.

**Idea:** Collections Of Optimizations (dungeonsdelight.leanYamAura), idea text only; ours covers every effect refresh

**Measured:** refreshing Strength and Speed at the same amplifier and reading 2 values 633.26 -> 462.34 ns and 456 -> 216 bytes, Ryzen 9 3900X; 72,000 refreshes of 6,000 twin zombies (every effect, 42,107 left out) with the same outcome, modifiers and values after each.

---

### vanilla_cooking_recipe_item_index

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 on Forge 47.4.28 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`RecipeManagerIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_cooking_recipe_index/RecipeManagerIndexMixin.java), [`AbstractCookingRecipeProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_cooking_recipe_index/AbstractCookingRecipeProbeMixin.java), [`IngredientProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_cooking_recipe_index/IngredientProbeMixin.java)

**One-slot cooking recipe lookups answered from an index.** Mods that look up a smelting recipe with RecipeManager.getRecipeFor walk every recipe of that type in the pack and ask each one whether it matches, until one does. The switch keeps, per recipe table and input item, the first recipe whose answer depends only on the item (a cooking recipe with a plain vanilla ingredient) and the other recipes before it, which it still asks in order, so the answer is the recipe the walk finds. It is built again when the recipes or tags reload, and it stands aside while another mod changes that lookup (Polymorph, Kiwi, BCLib), the ingredient test (ModernFix's faster ingredients) or the recipe manager itself (FastSuite). The mods' lookups that use it have their own switches below.

**Idea:** Collections Of Optimizations (cookingforblockheads.cacheOvenSmeltingResult, mysticalagriculture.cacheFurnaceRecipe), idea text only

**Measured:** 17,039 ns and 237 B -> 24.5 ns and 13 B per lookup over 1,000 smelting recipes on JDK 21 (JDK 25: 14,885 -> 22.7 ns); 31,173 checks and 62,304 shadow comparisons without a difference; median of 11 interleaved rounds on Ryzen 9 3900X

---

### closed_world_reference_release

**Since:** 1.0.49 · **Target:** Citadel 2.6.1, Opposing Force 2.0.3, xaerolib 1.7.3, Simply Swords 1.56.0 · **Side:** BOTH · **Kind:** fix

**Mixins:** [`ServerLifecycleReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/closed_world_release/ServerLifecycleReleaseMixin.java), [`ClientLevelClosingReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/closed_world_release/ClientLevelClosingReleaseMixin.java)

**Release references to closed worlds.** Some mods keep the last world in memory after it was closed, on the title screen and next to the next world: Citadel's guide book entity previews keep the client level they were made in, Opposing Force keeps every server level it ever ticked, Xaero's config library keeps the stopped server, and a Simply Swords sound loop keeps running (and keeps its world) after the server stopped. When the client leaves a world or a server stops, exactly those references are dropped (each only when that mod is installed with the tested code); nothing else changes, Citadel builds its book previews again.

**Idea:** Collections Of Optimizations (vanilla.releaseClosedWorld), idea text only

**Measured:** offline on the real Forge hooks (Core Ultra 9 285K, Ryzen 9 3900X): 10 runs (none of the four mods, each alone, all four, shadow, client) with up to 300 random closed worlds per mod: 10,383 checks, 0 mismatches; only the closed world's references went (all-mods run: 847 Citadel previews, 548 Opposing Force levels, 208 xaerolib managers, 99 Simply Swords loops); a pass with nothing to release costs about 8 us, once per world close

---

### vanilla_boat_fall_no_break

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`BoatFallKeepMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_boat_fall/BoatFallKeepMixin.java)

**Boats survive a fall onto land.** A boat that lands on ground after falling more than three blocks breaks into three planks and two sticks (a chest boat also spills its chest). With the switch on that break is left out: the boat stays where it landed, its passengers still take their fall damage, and landing in water, falling and riding work as before. BoatBreakFix, where installed, already stops the method before it gets there.

**Gameplay fix** (off by default): boats, and chest boats with their contents, no longer break when they fall onto land.

**Idea:** Collections Of Optimizations (vanilla.fixBoatFallDamage), idea text only

With Collections Of Optimizations: COO's vanilla.fixBoatFallDamage makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Ryzen 9 3900X): Boat.checkFallDamage differs from Forge 47.4.28's only by the wrapped kill and the two wrapped drops; the passengers' fall damage and both fall-distance resets are unchanged, every other method of Boat unchanged (88 checks, 0 failures).

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_multiface_face_loop

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MultifaceBlockFaceLoopMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_lookup_loops/MultifaceBlockFaceLoopMixin.java)

**Multiface block checks without a stream.** Glow lichen, sculk veins and every mod's multiface block ask "has this block any face set" and "has it any free face" when they spread, are placed or generated; each question built a stream over the six directions. It now runs a plain loop over the same directions in the same order, asking the same per-face check and stopping at the first match, so the answer is the same.

**Idea:** Collections Of Optimizations (vanilla.multifaceWithoutStreams), idea text only

With Collections Of Optimizations: COO's vanilla.multifaceWithoutStreams makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): every one of 24,135 block states gives the same answers (48,272 checks, 0 failures); hasAnyFace 47.4 -> 26.1 ns and 136 -> 0 bytes per call, hasAnyVacantFace 41.3 -> 23.7 ns and 136 -> 0 bytes (15 rounds, interleaved, median).

---

### vanilla_block_range_counters

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BlockPosRangeCounterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_lookup_loops/BlockPosRangeCounterMixin.java)

**Block-range walks step counters instead of dividing.** Walking all positions of a box (BlockPos.betweenClosed: block entity searches, explosions, fluid and fire spread, many mods' area scans) split a running index into x, y and z with two divisions per position. The walk now steps x and carries into y and z: the same positions in the same order through the same moving position object, and the same end. Boxes with a size of zero or less, or with more positions than an int holds, keep the old code.

**Idea:** Collections Of Optimizations (vanilla.leanBlockPosRange), idea text only

**Measured:** offline on the real classes (Core Ultra 9 285K): 22,006 walks incl. inverted, empty and overflowing boxes and one of 618,032,704 positions, identical position by position (44,012 checks, 0 failures); per position 3.55 -> 2.63 ns (16 x 16 x 16), 3.58 -> 2.53 ns (32 x 2 x 32), 3.39 -> 2.83 ns (5 x 5 x 5), 3.61 -> 3.15 ns (3 x 3 x 3), no extra memory per walk (15 rounds, interleaved, median).

---

### vanilla_single_value_section_get

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`PalettedContainerSingleValueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_lookup_loops/PalettedContainerSingleValueMixin.java), [`SingleValuePaletteAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_lookup_loops/SingleValuePaletteAccess.java)

**Chunk sections of one block or biome answer lookups from that value.** Every block and biome lookup in a chunk section (lighting, world generation, distant terrain building, most of the game) goes through one shared call that asks the section's palette for the value, a call that has to find out first which kind of palette it holds. Sections holding a single value (all air, all stone, open water, one biome) now return that value directly; every other section asks its palette exactly as before, with the same errors for bad indices.

**Idea:** Collections Of Optimizations (vanilla.uniformSectionLookup), idea text only

With Collections Of Optimizations: COO's MixinPalettedContainerUniform also changes PalettedContainer.m_63085_ in a way that cannot run together with this switch. While COO's option vanilla.uniformSectionLookup is on and COO's own mixin plugin applies it, this switch steps aside; otherwise this switch applies and leaves COO's change out. One log line says which.

**Measured:** offline on the real PalettedContainer (Ryzen 9 3900X): 13 containers of every palette kind, every index incl. out of range: the same value or the same error (53,357 checks, 0 failures); one lookup 11.44 -> 7.20 ns in single-value sections, 16.00 -> 13.46 ns in a mix of 40 single-value and 24 other sections, 21.28 -> 21.25 ns in other sections only (25 rounds, interleaved, median).

---

### vanilla_clip_shape_box_memo

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`VoxelShapeClipBoxesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_lookup_loops/VoxelShapeClipBoxesMixin.java)

**Ray tests reuse each block shape's boxes.** Every ray that meets a block (mob line of sight, projectiles, explosion exposure, block picking) built a fresh list of the block shape's boxes for that one test. Each of the game's own shape kinds now keeps an unmodifiable copy of that list the first time and hands it to the same box test afterwards; shapes never change once made, so the hit point, face and position are bit for bit the same. Other mods' own shape classes are left alone.

**Idea:** Collections Of Optimizations (vanilla.leanRaycast), idea text only

**Measured:** offline on the real classes (Core Ultra 9 285K): 10,201 shapes (every outline and collision shape of 24,135 block states, unions, moved shapes, face slices), 6,120,600 rays tested four times each: the same results (6,120,600 checks, 0 failures); 295.7 -> 149.9 ns and 699 -> 336 bytes per test (15 rounds, interleaved, median).

---

### vanilla_rl_string_memo

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ResourceLocationStringMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_lookup_loops/ResourceLocationStringMixin.java)

**Resource ids build their text once.** Turning a resource id into text ("minecraft:stone") built a new string on every call; textures, sounds, models, tooltips and many mods do it again and again. The first text built is now kept on the id and returned afterwards. Exact variant: repeated calls return the same string object (equal text) instead of a new one; an id does not get bigger. C2ME keeps the same text itself; next to it the answers are the same.

**Idea:** Collections Of Optimizations (vanilla.cacheResourceLocationString), idea text only

With Collections Of Optimizations: COO's vanilla.cacheResourceLocationString makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): every block, item, entity and sound id plus 5,000 new ones give the same text (13,919 checks, 0 failures); 26.8 -> 1.8 ns and 72 -> 0 bytes per call (15 rounds, interleaved, median); the id stays 24 bytes.

---

### vanilla_flying_kick_off

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`FlyingKickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_move_checks/FlyingKickMixin.java)

**No "Flying is not enabled" kick for hovering.** A server with allow-flight=false kicks a player who stays off the ground without the ability to fly for 80 ticks, and that test also fires on elytra stalls, jetpacks, grappling hooks, scaled players and laggy vehicles. With the switch on, the two movement handlers answer the "is flight allowed" question of that test with yes, as allow-flight=true would, so the kick never arms and the block scan of the test is skipped; every other reader of allow-flight is unchanged.

**Trade-off** (off by default): nobody is kicked for hovering or flying without permission any more, also players who really cheat flight; the server's own allow-flight setting no longer stops that.

**Idea:** Collections Of Optimizations (vanilla.disableFlyingKick), idea text only

With Collections Of Optimizations: COO's vanilla.disableFlyingKick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Ryzen 9 3900X): handleMovePlayer and handleMoveVehicle differ from Forge 47.4.28's only by the two wrapped isFlightAllowed answers, every other method unchanged; no performance claim (a block scan per accepted movement packet is skipped).

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_movement_check_slack

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`MovementSlackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_move_checks/MovementSlackMixin.java)

**Looser server movement checks.** The server corrects a movement packet when the move is too long for one tick (squared length over 100, or 300 while gliding with an elytra; 100 for a vehicle) or when its own replay of the move ends more than a quarter block away from where the client said. With the switch on those four limits are multiplied by the value; the checks that stop a client moving into blocks keep their own numbers.

**Trade-off** (off by default): players, mounts and scaled entities are rubberbanded less on a busy server, but a client may move further per tick (at the default up to 100 blocks per tick, 2.5 blocks of disagreement) before the server corrects it, which also gives speed hacks more room. Next to Too Fast, which sets the three speed limits itself, this switch leaves those limits to it and scales only the two tolerances: one log line names each limit left to Too Fast, and Mixin logs one "@ModifyConstant conflict" line for each of them.

**Value:** multiplier of the four limits, default 100 (COO's default; 1 = vanilla), range 1-1000

**Idea:** Collections Of Optimizations (vanilla.movementCheckSlack), idea text only

With Collections Of Optimizations: COO's vanilla.movementCheckSlack makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Ryzen 9 3900X): only the 300 / 100 speed limits and the 0.0625 tolerance of handleMovePlayer and the 100 limit and the second 0.0625 (not the two box deflations) of handleMoveVehicle are scaled, every other method unchanged; at the value 100 and 2.5 each limit is the vanilla number times the value (135 checks each, 0 failures). No performance claim.

**Ships switched off.** Set the key to `true` to use it.

---

### vanilla_system_report_hardware_reuse

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`SystemReportHardwareMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_report_reuse/SystemReportHardwareMixin.java)

**Crash reports reuse the hardware lines of the first one.** Every crash report (mods also write them for errors they catch and survive) asks the hardware library again for the processor, the graphics cards and the memory modules, which on Windows takes a long series of system queries. After the first report has listed them without an error, later reports write the same lines again, in the same order and place, without asking. Memory in use, virtual and swap memory and every other line are still read fresh; a group that failed or wrote an "ERR" line is asked again next time, as before. Exact variant: the processor, graphics card and memory module lines of later reports are copies of the first successful report's lines (the hardware does not change while the game runs).

**Idea:** Collections Of Optimizations (vanilla.cacheStaticHardwareReport), idea text only

**Measured:** offline on the real SystemReport with the real hardware library (Ryzen 9 3900X): building a report 94.80 -> 13.76 ms and 2,956 -> 32 KB (9 rounds, interleaved, median); every line the same off and on except the live memory figures (37 lines; 156 checks, 0 failures).

**Since 1.1.0.1** this control steps aside, with one log line, while ModernFix 5.28.8 or later collects the same hardware information once itself (ModernFix's `background_system_info`, a BETA feature that is on only with `stability_level=BETA` in `config/modernfix-mixins.properties`).

---

### vanilla_block_entity_ticker_compaction

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`LevelTickerCompactionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_tick_lists/LevelTickerCompactionMixin.java)

**Removed block entities leave the ticker list in one pass.** Every tick each world walks its list of ticking block entities and takes out the ones that are gone, one by one; each removal moves the whole rest of the list. When many chunks unload at once (a teleport, a dimension change, flying fast) thousands of tickers leave a list of thousands in one tick. Their places in the list are now noted during the walk and cut out together when it ends: the same tickers removed, the rest in the same order, every ticker asked and ticked exactly as before. Exact variant: a removed ticker leaves the list at the end of the walk instead of the moment it is found.

**Idea:** Collections Of Optimizations (vanilla.scheduleClientBlockEntities), idea text only; cutting by position is ours

With Collections Of Optimizations: COO's due-tick reset (MixinRebindableTickerSchedule) only serves COO's own client block entity schedule (MixinLevelClientBlockEntitySchedule, option vanilla.scheduleClientBlockEntities). Bons and Furious leaves the reset out whenever COO's own mixin plugin leaves that schedule out. One log line says so. With Collections Of Optimizations: COO's vanilla.scheduleClientBlockEntities makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real tickBlockEntities against the original class (Ryzen 9 3900X): 3,480 walks over lists of up to 20,000 tickers (removals during ticks, the same ticker twice, additions, walks cut short by an error): the same ticks in the same order and the same list after every walk; one walk over 20,000 tickers 214.7 -> 205.8 us with none removed, 1,196.8 -> 313.4 us with 5 % removed and 4,908.0 -> 334.1 us with 25 % removed (21 rounds, median).

---

### vanilla_level_ticks_blocked_park

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`LevelTicksParkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_tick_lists/LevelTicksParkMixin.java), [`ServerLevelTickParkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_tick_lists/ServerLevelTickParkMixin.java), [`TickingTrackerParkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_tick_lists/TickingTrackerParkMixin.java), [`EntityManagerParkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_tick_lists/EntityManagerParkMixin.java), [`ChunkMapParkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_tick_lists/ChunkMapParkMixin.java), [`DistanceManagerParkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_tick_lists/DistanceManagerParkMixin.java)

**Overdue block and fluid ticks of chunks that may not tick wait parked.** Every tick each world asks, for every chunk with an overdue block or fluid tick, whether that chunk may tick now (loaded entities, inside the simulation distance, fully ticking). Chunks beyond the simulation distance answer no, and are asked again every single tick, twice (blocks and fluids). Such a chunk is now parked after a no and asked again only after something its answer depends on changed (its ticking level, its entities loading, its chunk becoming ticking, the visible chunk map); the order in which chunks are visited is kept, so the same ticks run at the same game time in the same order.

**Idea:** Collections Of Optimizations (vanilla.deferBlockedTickContainers), idea text only; parking until an input changes (instead of re-asking a second later) is ours

With Collections Of Optimizations: COO's vanilla.deferBlockedTickContainers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real LevelTicks (Ryzen 9 3900X): 6 worlds of 1,024 chunks for 20,000 to 100,000 ticks each, with chunks starting and stopping to tick, chunk reloads and cleared areas: the same 4.0 million block ticks at the same game time and in the same order with and without parking; 1,024 chunks with overdue ticks, 10 % of them allowed to tick: one world tick 27.07 -> 16.78 us (21 rounds, median).

---

### vanilla_entity_unload_snapshot

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`EntityUnloadDeferralMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_unload_safety/EntityUnloadDeferralMixin.java)

**Entity unloading survives mods that change chunks while it runs.** When chunks leave view, the server walks its list of chunks waiting to unload their entities. Unloading an entity runs other mods' code, and a mod that loads, keeps or releases a chunk right then changes that same list while it is being walked: the walk then skips chunks, unloads the wrong ones or crashes the server (an error inside the list's iterator, seen after long-distance teleports). While the walk runs, such changes now wait and are applied right after it, in their order; the walk itself sees the mod's latest decision for every chunk. Without such a mod nothing waits and the walk is the original one, call for call. Fix: the crash (or the skipped and wrongly unloaded chunks) no longer happens; nothing else changes.

**Idea:** Collections Of Optimizations (vanilla.snapshotEntityUnloads), idea text only; applying the changes after the walk (instead of walking a copy) is ours

With Collections Of Optimizations: COO's vanilla.snapshotEntityUnloads makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): 40 worlds of 576 chunks without such a mod: the same unloads, saves, callbacks and list afterwards, switch off and on; 200 worlds with a mod that shows and hides chunks while entities unload: without the switch 39 crashed (the list iterator's own error) and 158 left chunks loaded that had to unload; with it all 200 ended as intended.

---

### vanilla_block_drops_centred

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** change

**Mixin:** [`CentredBlockDropsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_drops_c49/CentredBlockDropsMixin.java)

**Block drops hop straight up from the block centre.** Items dropped by a broken block appear at a random spot within a quarter block of its centre and fly off in a random direction. With the switch on they appear at the exact centre and hop straight up; the items, counts, pickup delay and the doTileDrops rule stay as they are, and drops pushed out of one face of a block are unchanged.

**Trade-off** (off by default): drops of broken blocks no longer scatter, they always hop straight up from the middle of the block; the world's random numbers are drawn five times fewer per drop, so later random events in that world differ.

**Idea:** Collections Of Optimizations (vanilla.predictableItemDrops), idea text only

With Collections Of Optimizations: COO's vanilla.predictableItemDrops makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): 11,300 drops with the switch on at the exact centre with motion (0, 0.2, 0) and no random draw, 5,650 with it off exactly as the game's own (5 draws each), 3,050 cases without a drop (client side, empty stack, doTileDrops off) unchanged (90,852 checks, 0 failures); not a speed change.

**Ships switched off.** Set the key to `true` to use it.

---

### mob_tick_dimension_refresh_always_skip

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Born in Chaos 1.7.5, Critters n' Crawlers 2.2.5) · **Side:** BOTH · **Kind:** change

**Mixin:** [`RefreshSkipAlwaysMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mob_refresh_c49/RefreshSkipAlwaysMixin.java)

**Born in Chaos and Critters n' Crawlers mobs skip their unchanged size refresh.** Born in Chaos and Critters n' Crawlers mobs recompute their size at the end of every tick: Forge's size event goes to every mod listening for it and the mob's position is applied again with a new bounding box, even when nothing changed. With the switch on, such a refresh of those mobs (never of players) that would store the same size, eye height and bounding box is left out.

**Trade-off** (off by default): a mod that changes those mobs' size or eye height through Forge's size event (Alex's Caves does for entities attached to magnetic surfaces) only sees their refreshes in which the size itself changed.

**Idea:** Collections Of Optimizations (borninchaos.skipRedundantDimensionRefresh, cnc.skipRedundantDimensionRefresh), idea text only

With Collections Of Optimizations: COO's borninchaos.skipRedundantDimensionRefresh, cnc.skipRedundantDimensionRefresh makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Forge's Entity with real mobs (Ryzen 9 3900X): random pose, size, position and data changes with no size listener and with the pack's four size listeners (Alex's Mobs, Create, Alex's Caves): size, eye height, box and position identical to the game's, skips only for the Born in Chaos mob; a listener that starts acting is not reached for unchanged refreshes (the trade-off). One unchanged refresh of a Born in Chaos mob: 21.57 -> 20.34 ns with no size listener, 48.14 -> 20.68 ns with the pack's four listeners, 64-112 -> 0 bytes (5 child JVMs, median).

**Ships switched off.** Set the key to `true` to use it.

**Since 1.1.2** this switch steps aside next to Vanilla Backport (1.1.7 and 1.2.2), which resets an entity's known speed at the end of the method this switch leaves out. With the switch on, the spear charge of Vanilla Backport 1.2.2 counted the motion of Born in Chaos and Critters n' Crawlers mobs.

---

### vanilla_background_save_file_waits

**Since:** 1.1.1 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** none of its own; the background writer of [`vanilla_background_saves`](#vanilla_background_saves) reads it.

**Background saves: a read or a direct write waits only for its own file.** The background writer of vanilla_background_saves keeps the order of the game's saves, and everything that reads a file through the game's readers, or still writes one directly, first waits for the writer. Until now that wait was for everything queued. On a world with one large saved-data file the writer is busy with that file for seconds at every autosave, and the level.dat write that follows on the server thread waited for all of it: the server stood still for that time every five minutes. With the switch a read waits only for the queued saves of the file it reads, a direct write only for those of the files in the same folder (it may fill a temporary file that then replaces a file beside it), and a saved-data class that writes its own file only for that file. Every file still gets the same bytes, and every reader still finds the newest copy of the file it reads. Flushes (/save-all flush, server stop, backups), closing, renaming and deleting a world and the readers of level.dat wait for everything, as before. One difference in timing: level.dat can reach the disk before a saved-data file queued in the same autosave, so after a hard crash in that moment level.dat is the newer of the two (without the background writer it is the older one).

**Idea:** ours

**Measured:** a dedicated server on a copy of the reference world's settings and saved data (no terrain), whose Immersive Engineering save data lists 578,000 mineral veins (57 MB, written again at every save while new chunks add veins), on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): a save held the server thread 0.73 to 0.80 s with the switch and 1.51 to 1.54 s without it (level.dat written directly, as shipped; the second and third save of each run); the build before needed 1.56 to 1.73 s (two runs). On the reference server, a Ryzen 9 5900X with the whole world, the wait this removes was 2.4 s of each 3.6 s autosave. A run that also wrote every file the way Minecraft does compared 959 files byte for byte and found 0 differences.

---

### vanilla_background_save_direct_recorder

**Since:** 1.1.1 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** none of its own; the background writer of [`vanilla_background_saves`](#vanilla_background_saves) reads it.

**Background saves: saved data is recorded without a lock per value.** To hand a save to the background writer the server thread first writes the data to memory, through the same buffered stream Minecraft uses. Java's buffered stream takes a lock on every write, and NBT is written one value per write: for a saved-data file of tens of megabytes that is tens of millions of locks at every autosave. The recording also grew its memory by doubling from 8 KB. With the switch the recording applies the buffered stream's rule itself (what is passed on, and when), without the lock, and starts with the size the file had the last time. The writer thread replays the same list of writes into the same compressor, so the file is the same byte for byte.

**Idea:** ours

**Measured:** a dedicated server on a copy of the reference world's settings and saved data (no terrain), whose Immersive Engineering save data lists 578,000 mineral veins (57 MB, written again at every save while new chunks add veins), on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): the saves that write the 57 MB file again held the server thread 0.69 to 0.81 s with the switch (ten saves in five runs) and 0.78 and 0.86 s without it (two saves in one run): a small gain, at the edge of the spread on this fast processor. A run that recorded every file both ways compared 959 recordings and found them identical.

---

### vanilla_selector_score_gate

**Since:** 1.1.3 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH (server levels, incl. the integrated server) · **Kind:** opt

**Mixins:** [`EntityLookupWatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntityLookupWatchMixin.java), [`EntitySelectorParserScoresMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorParserScoresMixin.java), [`EntitySelectorScoreGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorScoreGateMixin.java), [`EntitySelectorScoresOptionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorScoresOptionMixin.java), [`ObjectiveScoresMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/ObjectiveScoresMixin.java), [`ScoreMadeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/ScoreMadeMixin.java)

**Vanilla: data pack selectors with a scores= that nobody has do not walk the entities.** Speed: a selector such as @e[scores={in.cd_shield=1..}] without a distance or box makes Minecraft look up the score of every loaded entity of every dimension. Data packs ask such questions in their clocks, and most of the time nobody has such a score. The switch first asks the scoreboard whether anyone at all has a score in the wanted range. If not, no entity can be selected and the walk is skipped (entities of classes that change how they are checked are still visited). The selected entities and their order are unchanged. It helps only while nobody has such a score: when someone has, or when more than 512 holders exist, the selector runs as before. Selectors with one entity type and packs with an entity that changes its tags or scoreboard name keep the original code.

**Idea:** Equivium (its README), idea text only; the code is ours

**Measured:** test harness, 4,800 entities loaded: 79 to 97 % less time per selector while nobody has a matching score; with a match our timings differed by up to 10 % in either direction, within the spread between runs. In our pack an idle server asked 4,600 such questions a minute, and nobody ever had the score.

---

### vanilla_selector_empty_levels

**Since:** 1.1.4 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`EntitySelectorEmptyLevelsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_commands/EntitySelectorEmptyLevelsMixin.java), [`EntityLookupEmptyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_commands/EntityLookupEmptyMixin.java), [`LevelEntityGetterEmptyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_commands/LevelEntityGetterEmptyMixin.java), [`ServerLevelLoadedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_commands/ServerLevelLoadedMixin.java)

**Data packs: selectors leave out dimensions in which nothing is loaded.** A selector such as @e[tag=x] asks every dimension of the server in turn. With many planets and other dimensions installed, nearly all of them hold no loaded entity at any moment, and data packs ask such questions many times a tick. With the switch those dimensions are left out. The same entities come out, in the same order.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X with the 57 kinds of command lines this pack's data packs run every tick (440 entities in 2 of 35 dimensions, one player): 270 instead of 317 microseconds per tick, 167 with all three command switches of 1.1.4. Server runs that asked the left-out dimensions anyway did so 19.5 million times and found no entity in any.

---

### vanilla_execute_conditions_first

**Since:** 1.1.4 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CommandEntryPreparedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_commands/CommandEntryPreparedMixin.java), [`ExecuteAsConditionsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_commands/ExecuteAsConditionsMixin.java), [`CommandSourceUnnamedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_commands/CommandSourceUnnamedMixin.java)

**Data packs: "execute as" asks the conditions before it prepares each entity.** For "execute as @e[...] if score ..." the game first prepares a command source for every entity found, including its name in two forms, and only then asks the condition, which often turns nearly all of them away. With the switch the conditions right behind "as" are asked first, when they only read something. The same entities run the command, in the same order.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X with the 57 kinds of command lines this pack's data packs run every tick (440 entities in 2 of 35 dimensions, one player): 253 instead of 317 microseconds per tick, 167 with all three command switches of 1.1.4. Server runs that did it both ways compared 11,214 commands over 1.04 million entities and found 0 differences.

---

### vanilla_selector_absent_tags

**Since:** 1.1.4 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EntitySelectorAbsentTagsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/datapack_selectors/EntitySelectorAbsentTagsMixin.java)

**Data packs: selectors with tag=!x go straight to the entities without the tag.** Data packs often mark each new creature once: "every zombie without my tag gets the tag". After the first tick all of them have it, but the selector still looks at each one, every tick. With the switch each kind of entity keeps a list of those without the tag, and the selector reads only that. The same entities come out, in the same order. Needs vanilla_selector_tag_index and vanilla_selector_type_index.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X with the 57 kinds of command lines this pack's data packs run every tick (440 entities in 2 of 35 dimensions, one player): 287 instead of 317 microseconds per tick, 167 with all three command switches of 1.1.4. Server runs that did it both ways compared 49,924 selections, a test harness 3.2 million more, and found 0 differences.
