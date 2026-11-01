# Minecraft

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Eighty controls patch vanilla Minecraft 1.20.1 classes (tested on Forge 47.4.28 and 47.4.16). They are grouped below: world generation and biomes, the client, and the server with its entities. All but two give the same results as the original code with less repeated work or less memory held: `frame_pacing` deliberately changes when the client waits for its FPS limiter, and `vanilla_entity_section_x_overflow` fixes a crash far from the world origin. `vanilla_background_level_dat` ships switched off.

**Jump to:** [World generation and biomes](#world-generation-and-biomes) (25) · [Client](#client) (12) · [Server, entities and general](#server-entities-and-general) (43)

---

## World generation and biomes

The three terrain controls compose: the memo removes repeated transformation of shared nodes within one traversal, the pass-2 reuse removes the second traversal's rebuilding, and the surface-estimate table removes repeated ground-height scans between neighbouring work areas. Each was measured with the others on.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`basalt_guards_vanilla_first`](#basalt_guards_vanilla_first) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) with Cataclysm, Repurposed Structures, YUNG's Better Dungeons, YUNG's Better Nether Fortresses, Bygone Nether, Moog's Structure Lib, Nether Expansion | BOTH | 1.0.36 | opt |
| [`terrain_density_memo`](#terrain_density_memo) | Minecraft 1.20.1 world generation | BOTH | 1.0.2 | opt |
| [`terrain_final_density_reuse`](#terrain_final_density_reuse) | Minecraft 1.20.1 world generation | BOTH | 1.0.16 | opt |
| [`terrain_surface_estimate_share`](#terrain_surface_estimate_share) | Minecraft 1.20.1 world generation | BOTH | 1.0.18 | opt |
| [`vanilla_aquifer_candidate_cache`](#vanilla_aquifer_candidate_cache) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too; with YUNG's Cave Biomes 2.0.5) | BOTH | 1.0.30 | opt |
| [`vanilla_aquifer_high_air`](#vanilla_aquifer_high_air) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_beardifier_influence_bounds`](#vanilla_beardifier_influence_bounds) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too; with Integrated API, YUNG's API, Moog's Structure Lib, fdbosses, Lithostitched, Valhelsia) | BOTH | 1.0.30 | opt |
| [`vanilla_biome_fiddle_mask`](#vanilla_biome_fiddle_mask) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_climate_last_result_weak`](#vanilla_climate_last_result_weak) | Minecraft (biome lookups and world generation) 1.20.1 | BOTH | 1.0.36 | fix |
| [`vanilla_climate_rtree_flat_bounds`](#vanilla_climate_rtree_flat_bounds) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_sample_repeat`](#vanilla_climate_sample_repeat) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_sample_xz_parts`](#vanilla_climate_sample_xz_parts) | Minecraft (world generation) 1.20.1 | BOTH | 1.0.32 | opt |
| [`vanilla_climate_search_distance_reuse`](#vanilla_climate_search_distance_reuse) | Minecraft 1.20.1 | BOTH | 1.0.46 | opt |
| [`vanilla_climate_search_repeat`](#vanilla_climate_search_repeat) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_tree_sort_keys`](#vanilla_climate_tree_sort_keys) | Minecraft 1.20.1 | BOTH | 1.0.29 | opt |
| [`vanilla_climate_tree_span_bounds`](#vanilla_climate_tree_span_bounds) | Minecraft 1.20.1 | BOTH | 1.0.29 | opt |
| [`vanilla_noise_column_cache`](#vanilla_noise_column_cache) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_noise_column_cell_fill`](#vanilla_noise_column_cell_fill) | Minecraft (world generation) 1.20.1 | BOTH | 1.0.36 | opt |
| [`vanilla_noise_column_summary`](#vanilla_noise_column_summary) | Minecraft (world generation) 1.20.1 | BOTH | 1.0.36 | opt |
| [`vanilla_noise_corner_share`](#vanilla_noise_corner_share) | Minecraft (world generation) 1.20.1 | BOTH | 1.0.36 | opt |
| [`vanilla_noise_gradient_table`](#vanilla_noise_gradient_table) | Minecraft 1.20.1 without C2ME | BOTH | 1.0.44 | opt |
| [`vanilla_noise_wrap_presize`](#vanilla_noise_wrap_presize) | Minecraft 1.20.1 (with or without ModernFix) | BOTH | 1.0.26 | opt |
| [`vanilla_structure_ring_search`](#vanilla_structure_ring_search) | Minecraft 1.20.1 | BOTH | 1.0.36 | opt |
| [`vanilla_structure_template_hits`](#vanilla_structure_template_hits) | Minecraft 1.20.1 (Forge 47.4.16), with or without ModernFix 5.27.77 | BOTH | 1.0.36 | opt |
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

**Vanilla terrain: climate samples outside chunk generation compute each two-dimensional part once per column.** Biome lookups made outside chunk generation (structure biome checks, Distant Horizons' distant terrain, surface biome lookups, /locate, the spawn search) use a climate sampler whose six density functions keep no cache at all, so one sample evaluates the same shift noises up to eight times and continentalness, erosion and ridges twice, and a sample one block higher in the same column repeats everything. Such a sampler now evaluates copies of its functions in which each part the world generator marks as two-dimensional (flat_cache / cache_2d) and that reads only x and z is remembered per thread for its column and shared by every function that reads it (since 1.0.34 a part that is a bare constant is left as it is, as the original sees it). A sampler is used this way only when all of its density functions are known vanilla (or reviewed) types and the copies return the same bits as the original at 256 test positions; its first 64 real samples are also compared with the original.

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

## Client

These twelve only load on a client. `frame_pacing` is the one deliberate change among the Minecraft controls; its section explains the tradeoff.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`frame_pacing`](#frame_pacing) | Minecraft 1.20.1 client | CLIENT | 1.0.5 | change |
| [`item_renderer_reload_tracker`](#item_renderer_reload_tracker) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | CLIENT | 1.0.36 | opt |
| [`vanilla_animate_tick_uniform_biome`](#vanilla_animate_tick_uniform_biome) | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt |
| [`vanilla_camera_fluid_memo`](#vanilla_camera_fluid_memo) | Minecraft 1.20.1 | CLIENT | 1.0.26 | opt |
| [`vanilla_entity_outline_composite_skip`](#vanilla_entity_outline_composite_skip) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | CLIENT | 1.0.36 | opt |
| [`vanilla_entity_walk_skip`](#vanilla_entity_walk_skip) | Minecraft 1.20.1 | CLIENT | 1.0.45 | opt |
| [`vanilla_fog_color_sample_memo`](#vanilla_fog_color_sample_memo) | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt |
| [`vanilla_layer_bake_streamless`](#vanilla_layer_bake_streamless) | Minecraft 1.20.1 | CLIENT | 1.0.30 | opt |
| [`vanilla_model_bone_lookup`](#vanilla_model_bone_lookup) | Minecraft 1.20.1 client models | CLIENT | 1.0.21 | opt |
| [`vanilla_outline_edge_memo`](#vanilla_outline_edge_memo) | Minecraft 1.20.1 | CLIENT | 1.0.45 | opt |
| [`vanilla_outline_style_memo`](#vanilla_outline_style_memo) | Minecraft 1.20.1 | CLIENT | 1.0.45 | opt |
| [`vanilla_rl_path_char_fast`](#vanilla_rl_path_char_fast) | Minecraft 1.20.1 with Oculus 1.8.0 | CLIENT | 1.0.45 | opt |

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

---

### vanilla_outline_style_memo

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`FontOutlineStyleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_outline_memos/FontOutlineStyleMixin.java)

**Vanilla: outlined text reuses the recoloured style of a glyph instead of building one per glyph and pass.** Outlined text (glowing signs, and the outlined labels of Jade, Create, gravestones and other mods) is drawn eight times for the outline and once more for the text; for every glyph of every outline pass the game built a new colour and a new text style (80 bytes of garbage per glyph and pass; the renderer is too large for the JIT to remove them). The recoloured style of the last glyph style is now kept and handed out again for the same style and colour; text looks the same.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option vanilla.memoOutlineStyle changes the same call. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Core Ultra 9 285K) 20,000 random texts drawn with the memo off and on: the same 221 million vertex calls. One 15-character sign line: 3,371-3,776 ns and 23,216 bytes before, 3,119-3,633 ns and 13,616 bytes with the switch.

---

## Server, entities and general

Block-entity and chunk ticking, mob goals and searches, entity lookups, item merging, commands, saving and packet sending. In singleplayer the same code runs on the integrated server. Several are marked "public value": the work they remove hardly showed up in the reference pack and matters in other packs (large item piles, many item frames with maps, long pipe or goat farms).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`vanilla_background_level_dat`](#vanilla_background_level_dat) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_background_saves`](#vanilla_background_saves) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_block_entity_tick_state`](#vanilla_block_entity_tick_state) | Minecraft 1.20.1 / Forge 47.4.28 (47.4.16 too) | BOTH | 1.0.25 | opt |
| [`vanilla_block_state_air_flag`](#vanilla_block_state_air_flag) | Minecraft 1.20.1 with Forge 47.4.28 (47.4.16 too) | BOTH | 1.0.29 | opt |
| [`vanilla_block_ticking_range_memo`](#vanilla_block_ticking_range_memo) | Minecraft 1.20.1 | BOTH | 1.0.23 | opt |
| [`vanilla_chunk_biome_codec_memo`](#vanilla_chunk_biome_codec_memo) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_chunk_palette_direct_nbt`](#vanilla_chunk_palette_direct_nbt) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_chunk_status_name_memo`](#vanilla_chunk_status_name_memo) | Minecraft 1.20.1 | BOTH | 1.0.26 | opt |
| [`vanilla_connection_flush_batching`](#vanilla_connection_flush_batching) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too, Netty 4.1.82) | BOTH | 1.0.30 | opt |
| [`vanilla_cursor_counters`](#vanilla_cursor_counters) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_data_merge_unchanged`](#vanilla_data_merge_unchanged) | Minecraft 1.20.1 data commands | BOTH | 1.0.0 | opt |
| [`vanilla_entity_class_count_layer`](#vanilla_entity_class_count_layer) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_entity_section_x_overflow`](#vanilla_entity_section_x_overflow) | Minecraft 1.20.1 | BOTH | 1.0.30 | fix |
| [`vanilla_fire_scan_idle_skip`](#vanilla_fire_scan_idle_skip) | Minecraft 1.20.1 | BOTH | 1.0.45 | opt |
| [`vanilla_fire_scan_loop`](#vanilla_fire_scan_loop) | Minecraft 1.20.1 | BOTH | 1.0.28 | opt |
| [`vanilla_framed_map_holder_scan`](#vanilla_framed_map_holder_scan) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_game_event_registry_lookup`](#vanilla_game_event_registry_lookup) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_goal_flags_none_disabled`](#vanilla_goal_flags_none_disabled) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_inventory_trigger_index`](#vanilla_inventory_trigger_index) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_item_merge_candidates`](#vanilla_item_merge_candidates) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_leveldat_encode_reuse`](#vanilla_leveldat_encode_reuse) | Minecraft 1.20.1 | SERVER | 1.0.45 | opt |
| [`vanilla_long_jump_weighted_pick`](#vanilla_long_jump_weighted_pick) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_mob_class_warmup`](#vanilla_mob_class_warmup) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.35 | opt |
| [`vanilla_owner_name_empty_skip`](#vanilla_owner_name_empty_skip) | Minecraft 1.20.1 | BOTH | 1.0.45 | opt |
| [`vanilla_poi_chunk_sections`](#vanilla_poi_chunk_sections) | Minecraft 1.20.1 | BOTH | 1.0.25 | opt |
| [`vanilla_raycast_fluid_none`](#vanilla_raycast_fluid_none) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_repellent_search_sections`](#vanilla_repellent_search_sections) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_selector_find_loop`](#vanilla_selector_find_loop) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_selector_single_type`](#vanilla_selector_single_type) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_selector_tag_index`](#vanilla_selector_tag_index) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_selector_type_index`](#vanilla_selector_type_index) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.29 | opt |
| [`vanilla_spawn_area_preload`](#vanilla_spawn_area_preload) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.42 | opt |
| [`vanilla_spawn_gate_visibility_memo`](#vanilla_spawn_gate_visibility_memo) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
| [`vanilla_state_codec_dispatch_memo`](#vanilla_state_codec_dispatch_memo) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.36 | opt |
| [`vanilla_strip_formatting_fast_path`](#vanilla_strip_formatting_fast_path) | Minecraft 1.20.1 | BOTH | 1.0.30 | opt |
| [`vanilla_suffocation_scan_loop`](#vanilla_suffocation_scan_loop) | Minecraft 1.20.1 | BOTH | 1.0.28 | opt |
| [`vanilla_sun_burn_deferred_wet_check`](#vanilla_sun_burn_deferred_wet_check) | Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.30 | opt |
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

---

### vanilla_chunk_palette_direct_nbt

**Since:** 1.0.36 · **Target:** Minecraft 1.20.1 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ChunkSerializerPaletteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_chunk_codecs/ChunkSerializerPaletteMixin.java)

**Vanilla: chunk palettes are written directly.** When a chunk is saved, each section's block palette and biome palette are converted to NBT through Minecraft's generic codec system, which creates many short-lived helper objects per palette entry. The same NBT is now built directly. Each block state and biome is first checked once against the regular codec's real output (same tags, same key order, same values); anything that does not match exactly, and any entry the codec reports an error for, keeps going through the regular codec. The biome part works together with [`vanilla_chunk_biome_codec_memo`](#vanilla_chunk_biome_codec_memo).

**Idea:** C2ME ("reduced allocation chunk serializer"), Gale and Leaves ("Faster chunk serialization"), Bellows, idea text only

**Measured:** block section 930 -> 325 ns and 4.7 -> 1.4 KB for everything after the palette packing, biome section 430 -> 250 ns and 2.2 -> 1.2 KB: about 37 us and 210 KB less per saved chunk of 48 sections (Core Ultra 9 285K). 10,000 real chunks (960,000 section palettes, 99.9% written directly) and 900 synthetic palettes of every kind gave identical NBT bytes, also after the same later edits.

**Since 1.0.39.** Chunk sections that another mod keeps in its own block storage are left to the regular writer. Bye Pregen 1.1.2.4 keeps chunks that are still being generated that way, and with 1.0.36 to 1.0.38 those chunks were not saved (the log shows `Failed to save chunk` with `UnsupportedOperationException`). On those versions, set `vanilla_chunk_palette_direct_nbt=false` next to Bye Pregen.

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

---

### vanilla_leveldat_encode_reuse

**Since:** 1.0.45 · **Target:** Minecraft 1.20.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`ParameterListCodecMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_leveldat_encode/ParameterListCodecMixin.java)

**level.dat reuses its unchanged biome lists.** Every level.dat save (each autosave and the stop) encodes the world's whole generation settings again on the server thread. Dimensions that keep their biome list inside the save (here graveyard:past with 7,593 entries and Terralith's overworld) re-encode it entry by entry, about 20 ms per save in this pack. While such a list is unchanged (the same list of the same entries, the same registries) its last encoding is now read back from the bytes kept from the first save instead. The list cannot change without being noticed, and reading the bytes back gives the same tags in the same order, so level.dat is byte for byte what it was.

**Idea:** ours

**Measured:** this pack's level.dat save on a dedicated server, createTag 23.3 -> 13.1 ms and the whole save 180 -> 154 ms (Core Ultra 9 285K); 3,463 offline and 718 shadow byte comparisons identical.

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
