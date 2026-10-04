# Minecraft itself

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Twenty-seven controls on this page patch vanilla Minecraft 1.20.1 classes. All but one preserve results while reducing repeated work in world generation, server ticking, recipes, rendering and model animation. The server-side controls added in 1.0.30 (ticking, entities, saving, networking) are on [[Minecraft server and entities]]. `frame_pacing` deliberately changes when the client waits for its FPS limiter; its section explains the tradeoff.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`frame_pacing`](#frame_pacing) | Minecraft 1.20.1 client | CLIENT | 1.0.5 | change |
| [`terrain_density_memo`](#terrain_density_memo) | Minecraft 1.20.1 world generation | BOTH | 1.0.2 | opt |
| [`terrain_final_density_reuse`](#terrain_final_density_reuse) | Minecraft 1.20.1 world generation | BOTH | 1.0.16 | opt |
| [`terrain_surface_estimate_share`](#terrain_surface_estimate_share) | Minecraft 1.20.1 world generation | BOTH | 1.0.18 | opt |
| [`vanilla_animate_tick_uniform_biome`](#vanilla_animate_tick_uniform_biome) | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt |
| [`vanilla_aquifer_candidate_cache`](#vanilla_aquifer_candidate_cache) | Minecraft 1.20.1 (Forge 47.4.16; with YUNG's Cave Biomes 2.0.5) | BOTH | 1.0.30 | opt |
| [`vanilla_aquifer_high_air`](#vanilla_aquifer_high_air) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_beardifier_influence_bounds`](#vanilla_beardifier_influence_bounds) | Minecraft 1.20.1 (Forge 47.4.16; with Integrated API, YUNG's API, Moog's Structure Lib, fdbosses, Lithostitched, Valhelsia) | BOTH | 1.0.30 | opt |
| [`vanilla_biome_fiddle_mask`](#vanilla_biome_fiddle_mask) | Minecraft 1.20.1 (Forge 47.4.16) | BOTH | 1.0.30 | opt |
| [`vanilla_block_entity_tick_state`](#vanilla_block_entity_tick_state) | Minecraft 1.20.1 / Forge 47.4.16 | BOTH | 1.0.25 | opt |
| [`vanilla_block_state_air_flag`](#vanilla_block_state_air_flag) | Minecraft 1.20.1 with Forge 47.4.16 | BOTH | 1.0.29 | opt |
| [`vanilla_block_ticking_range_memo`](#vanilla_block_ticking_range_memo) | Minecraft 1.20.1 | BOTH | 1.0.23 | opt |
| [`vanilla_camera_fluid_memo`](#vanilla_camera_fluid_memo) | Minecraft 1.20.1 | CLIENT | 1.0.26 | opt |
| [`vanilla_chunk_status_name_memo`](#vanilla_chunk_status_name_memo) | Minecraft 1.20.1 | BOTH | 1.0.26 | opt |
| [`vanilla_climate_rtree_flat_bounds`](#vanilla_climate_rtree_flat_bounds) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_sample_repeat`](#vanilla_climate_sample_repeat) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_search_repeat`](#vanilla_climate_search_repeat) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_climate_tree_sort_keys`](#vanilla_climate_tree_sort_keys) | Minecraft 1.20.1 | BOTH | 1.0.29 | opt |
| [`vanilla_climate_tree_span_bounds`](#vanilla_climate_tree_span_bounds) | Minecraft 1.20.1 | BOTH | 1.0.29 | opt |
| [`vanilla_data_merge_unchanged`](#vanilla_data_merge_unchanged) | Minecraft 1.20.1 data commands | BOTH | 1.0.0 | opt |
| [`vanilla_fog_color_sample_memo`](#vanilla_fog_color_sample_memo) | Minecraft 1.20.1 client | CLIENT | 1.0.23 | opt |
| [`vanilla_layer_bake_streamless`](#vanilla_layer_bake_streamless) | Minecraft 1.20.1 | CLIENT | 1.0.30 | opt |
| [`vanilla_model_bone_lookup`](#vanilla_model_bone_lookup) | Minecraft 1.20.1 client models | CLIENT | 1.0.21 | opt |
| [`vanilla_noise_column_cache`](#vanilla_noise_column_cache) | Minecraft 1.20.1 world generation | BOTH | 1.0.23 | opt |
| [`vanilla_noise_wrap_presize`](#vanilla_noise_wrap_presize) | Minecraft 1.20.1 (with or without ModernFix) | BOTH | 1.0.26 | opt |
| [`vanilla_poi_chunk_sections`](#vanilla_poi_chunk_sections) | Minecraft 1.20.1 | BOTH | 1.0.25 | opt |
| [`worldgen_empty_beardifier_marker`](#worldgen_empty_beardifier_marker) | Minecraft 1.20.1 world generation (Forge 47.4.16) | SERVER | 1.0.28 | opt |

The three world-generation controls compose: the memo removes repeated transformation of shared nodes within one traversal, the pass-2 reuse removes the second traversal's rebuilding, and the surface-estimate table removes repeated ground-height scans between neighbouring work areas. Each was measured with the others on.

---

### terrain_density_memo

**Target:** Minecraft 1.20.1 world generation · **Side:** BOTH · **Since:** 1.0.2 · **Kind:** optimization
**Patched:** `net.minecraft.world.level.levelgen.NoiseChunk` (router mapping) and `DensityFunctions$HolderHolder.mapAll` via the Mixins `NoiseChunkMixin` and `HolderHolderMixin` in `terrain_efficiency.mixins.json`; helper [`agentcraft.terrain.MemoizingVisitor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/terrain/MemoizingVisitor.java)

**What upstream did.** Every `NoiseChunk` (one per chunk column being prepared) re-maps the world's density-function graph through a visitor so that noise functions are wired to that chunk's coordinates. The graph is a DAG in which `HolderHolder` nodes (references to registry-held functions) are shared by many parents. Vanilla's visitor transforms each shared node again every time it is reached, so one traversal transforms the same sub-graph many times and allocates a fresh copy each time.

**What the patch does.** The visitor used during one `NoiseChunk` preparation is wrapped in an identity-keyed memo: the first time a shared node is reached it is transformed and remembered; every later reference within the same traversal reuses that result. The memo belongs to exactly one traversal and is discarded with it. It is never shared between chunks, worlds, seeds or worker threads, so there is no cross-chunk state and nothing to invalidate.

**What stays the same.** The noise math, the coordinates, the terrain settings, random-number consumption, structure and feature decisions, and ModernFix's own wrapper cache (which sits at a different layer and is left intact). Every block state generated was compared with the unpatched generator.

**Measured.** Per-thread CPU **−56.3 %** and allocation **−59.6 % (1.474 GB → 0.595 GB)** for 64 Overworld base-column queries in three warmed ABBA trials. In one host-confounded trial, 144 requested FULL chunks generated in 70.7 s versus 96.0 s. Equivalence: 2,496,115 native assertions equal, including 2,457,600 block states. This is a measurement of terrain *preparation*; it is not a claim about total world-generation speed.

**Switching it off.** Also honours the legacy property `-Dac.terrain.enabled=false`, which the loader sets when the key is `false`.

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

---

### vanilla_data_merge_unchanged

**Target:** Minecraft 1.20.1 data commands · **Side:** BOTH · **Since:** 1.0.0 · **Kind:** optimization
**Patched:** `net.minecraft.server.commands.data.DataCommands` (the `merge` sub-command) via `DataCommandsMixin` in `bons_and_furious.mixins.json`; helper [`agentcraft.pure.UnchangedMerge`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/pure/UnchangedMerge.java)

**What upstream did.** `/data merge <target> <nbt>` serialises the target, **copies its whole NBT tree**, merges the given compound into the copy, compares the result with the original, and either writes it back or throws the "nothing changed" error. Data-pack mods run this command from tick functions to pin a single scalar every tick (Scorched merges `Invulnerable:1b` into every buried sandcrab; Incendium has similar loops), so the full deep copy of an entity's NBT happened dozens or hundreds of times per tick for no change.

**What the patch does.** When the merge payload consists of small scalar values, the patch first compares each of them with the value already present in the serialised tree. If every one already matches, it throws the **original** "nothing changed" exception without copying the tree. Any merge that would change data, or that carries nested or non-scalar payloads, takes the untouched vanilla path.

**What stays the same.** Entity serialisation still happens (the check needs it), depth validation, the exact error type and message, the result of every merge that changes something, selector resolution, function order and cadence. Data-pack files are not touched.

**Measured.** The unchanged-merge phase after serialisation fell from **18,040 → 0 bytes** and **17.287 → 0.085 µs per command**; 20,000 randomised NBT cases and real command outcomes were equal. The Scorched-specific gate on [[Data pack function fixes]] builds on this: with both on, an idle buried sandcrab's script cost fell from 29.8 to 1.4 µs per tick.

---

### frame_pacing

**Target:** Minecraft 1.20.1 client · **Side:** CLIENT · **Since:** 1.0.5 · **Kind:** **timing change** (the one entry on this page that is not a pure equivalence)
**Patched:** `net.minecraft.client.Minecraft.runTick` (placement of the `limitDisplayFPS` call) via `MinecraftPacingMixin` in `bons_and_furious_pacing.mixins.json`; helper [`bons.pure.pacing.FramePacer`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/pacing/FramePacer.java)

**What upstream did.** With an FPS cap set, vanilla renders the frame, presents it (`updateDisplay`), and *then* sleeps in the FPS limiter. Because the sleep comes after presentation, any variable tick or render work in the next frame lands on top of a fixed sleep, so the interval between presented frames wobbles by the amount of that variable work.

**What the patch does.** The Mixin runs the same limiter call once **immediately before** the display update and skips the original call afterwards. Spare frame budget is then spent *before* presenting, so variable work is absorbed by the wait instead of shifting the next presentation. It only acts when an FPS cap is set; unlimited FPS bypasses limiting exactly as before.

**What stays the same.** Exactly one limiter call per frame, the effective FPS option, the entity/block-entity/texture/ambient tick counts and every visual setting. Achieved FPS did not change.

**With Collections Of Optimizations** (tested 4.4, since 1.0.27). Its option `vanilla.paceFramesBeforeSwap` makes the same change. While that option is on, this control steps aside; while it is off, this control applies and leaves COO's copy out, so only one copy runs. See [[Compatibility and target versions]]. With both copies running (1.0.26 and earlier, COO option on), every frame waited twice and a 30 FPS cap gave about 14 FPS.

**Measured.** At an equal 120 FPS cap: consecutive-interval difference p95 **7.36 → 1.47 ms** (standalone CTM scene) and **7.63 → 1.25 ms** (Fusion scene); swap-interval p99 17.96 → 15.01 ms and 17.46 → 13.69 ms; intervals above 16.67 ms fell from 125 → 69 and 106 → 59 per ~80 s window; achieved FPS unchanged (116.2 / 116.7). These are buffer-swap *return* intervals measured inside the JVM, not OS scan-out timestamps, so they show smoother submission rather than a guaranteed change on screen.

**Switching it off.** Set `frame_pacing=false`, or use the legacy `-Dbons_and_furious.framePacing=false` (1.0.15 and earlier: `-Dbons.pure.framePacing=false`, which newer builds still accept). Because this is a behaviour change, it has always had its own switch, even before every other patch got one.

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


---

### vanilla_block_entity_tick_state

**Since:** 1.0.25 · **Target:** Minecraft 1.20.1 / Forge 47.4.16 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BlockEntityTickStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/BlockEntityTickStateMixin.java), [`BlockEntityStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/BlockEntityStateAccessor.java), [`LevelChunkBlockEntityStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/LevelChunkBlockEntityStateMixin.java)

Every tick of every ticking block entity (furnaces, hoppers, machines, chests on the client...) looked its block state up in the chunk and then asked BlockEntityType.isValid, which five mods in this pack hook. Radium's mixin.world.block_entity_ticking.support_cache removes both steps, but Radium Re-Reforged ships it off: its LevelChunk part cannot apply on Forge. This switch does the same with Forge-safe hooks: the tick takes the state from the block entity's own field, which LevelChunk.setBlockState keeps equal to the block in the world (also in the two cases where vanilla leaves it behind, when a block's placement code changes its own state), and remembers the isValid answer per state until tags are reloaded. Radium's three support_cache mixins are cancelled while this applies.

**Measured:** in every rig run all ticking block entities (about 2,460) had the same state as the block in the world, and a hopper powered at placement kept its item as in vanilla (with the switch off, its block entity kept the unpowered state). Timed in one game run, alternating so machine load hits both alike: the two calls this switch takes out of every tick (the chunk lookup and isValid with its five hooks) cost 26.3 ns per block entity, their replacement 7.3 ns. Block entity ticking was 2.9-3.3% of the render thread in the 2026-10-01 client profiles.


---

### vanilla_camera_fluid_memo

**Since:** 1.0.26 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`CameraFluidMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_camera/CameraFluidMemoMixin.java), [`CameraFluidFrameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_camera/CameraFluidFrameMixin.java)

The fog type (water, lava, powder snow or none) comes from Camera.getFluidInCamera, which vanilla and about twenty mods ask for every frame. Each call recomputed the camera's near plane, up to eleven block and fluid lookups and the work of the six hooks other mods put on it (Valkyrien Skies twice, Clockwork, Alex's Caves, Blast from the Past, Snow! Real Magic). Within one render pass the answer is now reused while the camera, its level, position, block position and rotation, the window size and the FOV setting are exactly the same; the blocks, effects and ships the answer depends on only change between render passes. The switch stands down by itself when a mod it was not tested with hooks the camera. -Dbons_and_furious.cameraFluidMemoShadow=true computes both answers on every call and logs any difference (for testing).

**Measured:** 1.2 million offline calls through the camera with all six hooks applied, every reused answer equal to the original; 405 -> 22 ns and 1.5 KB -> 16 bytes per call. 2.9% of the render thread and 9.6 MB/s of its allocation before.


---

### vanilla_chunk_status_name_memo

**Since:** 1.0.26 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ChunkStatusNameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla/ChunkStatusNameMixin.java)

ChunkStatus.toString() looks the status up in the chunk-status registry (Forge's wrapper, a reverse lookup) and builds a new string on every call. C2ME's profiling hook calls it for every chunk request that is not finished yet, before its profiler decides whether to record anything. The first string is now kept and handed back again: a registered status keeps its key forever, so the text is the same. A status asked before it has a key runs the original.

**Measured:** offline on the transformed class all 12 statuses gave the same text as the original and the registry key; 26.3 -> 3.9 ns per call with vanilla's registry (Forge's registry wrapper costs more). The call was 0.8-1.2% of the integrated server thread while terrain loaded, 0.55% of the dedicated server's with C2ME.


---

### vanilla_noise_wrap_presize

**Since:** 1.0.26 · **Target:** Minecraft 1.20.1 (with or without ModernFix) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`NoiseChunkWrapPresizeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/NoiseChunkWrapPresizeMixin.java), [`RandomStateWrapSizeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrain/RandomStateWrapSizeMixin.java)

Every NoiseChunk (one per generated chunk and one per terrain-height query) wraps the noise router through a private table of the density functions it has already wrapped. ModernFix's perf.worldgen_allocation makes it a default-size fastutil map, which re-hashes every key each time it grows, and the keys are density records whose hash codes walk their whole subtree. The still-empty table is now replaced by one of the same class sized for the entry count the previous NoiseChunk of the same world reached. Same keys, same values, same objects; the table is never iterated by the game (Bons and Furious' own terrain_final_density_reuse reads it order-independently).

**Measured:** offline on vanilla's overworld with ModernFix's table, 300 table pairs (class, size, keys) and 1,200 heights identical with the switch off and on; median of 20 rounds 543 -> 482 us per NoiseChunk and 1,314 -> 1,214 us per height query. The growth re-hashing was 2.0-2.3% of world-generation worker time.


---

### vanilla_poi_chunk_sections

**Since:** 1.0.25 · **Target:** Minecraft 1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`PoiChunkSectionsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/PoiChunkSectionsMixin.java), [`SectionStorageAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/radium_compat/SectionStorageAccess.java)

Radium's mixin.ai.poi is forced off in this pack by Valkyrien Skies, so every search for beds, job sites, bee nests, portals or modded points of interest (Quark's feeding troughs search 216 sections each) runs vanilla's getInChunk for each chunk in range: a stream pipeline and a new SectionPos for every section of the column. The same sections are now looked up in the same order and just as lazily, without them; the records and their order are unchanged. Applied only while Radium's own ai.poi is not.

**Measured:** timed in one game run, alternating so machine load hits both alike, getInChunk took 788 ns per chunk against 2022 ns for a compiled copy of vanilla's pipeline over the same 121 chunks. The records and their order equalled vanilla's pipeline in every run, and findFirst looked up the same number of sections.

---

### worldgen_empty_beardifier_marker

**Since:** 1.0.28 · **Target:** Minecraft 1.20.1 world generation (Forge 47.4.16) · **Side:** SERVER · **Kind:** opt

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

### vanilla_block_state_air_flag

**Since:** 1.0.29 · **Target:** Minecraft 1.20.1 with Forge 47.4.16 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BlockBehaviourAirInvoker`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mesh_air/BlockBehaviourAirInvoker.java), [`BlockStateAirFlagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mesh_air/BlockStateAirFlagMixin.java)

**Minecraft (Forge): each block state remembers whether it is air.** Forge turns the "is this block air" check into a call on the block that reads the answer back from the state. Because two blocks in this pack answer that call their own way, every check has to look up the block and its type first. Each state now keeps its answer after the first check when its block uses Forge's standard air check (a fixed property of the state); blocks with their own air check (Ars Nouveau's intangible air, Immersive Engineering's fake light) are asked every time.

**Measured:** offline on the game's own block-state classes with the changes of all 23 other mods that patch them applied: the same answer in every case (192 kinds of state, a block whose answer changes, 8 threads racing); one check 3.2 -> 1.5 ns with the states cached, no consistent change when they come from memory. In the test flight this check was the busiest single spot of the chunk-mesh builders (18% of their time).


---

### vanilla_aquifer_candidate_cache

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16; with YUNG's Cave Biomes 2.0.5) · **Side:** BOTH (world generation: dedicated and integrated server) · **Kind:** opt

**Mixin:** [`AquiferCandidateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_aquifer/AquiferCandidateMixin.java)

**Minecraft: aquifers find the nearest water sources from a small table instead of recomputing them for every block.** Every block of new terrain that is not solid (the whole air column above the ground, water and caves) asks the aquifer what it holds. Each time the aquifer worked out the twelve candidate water sources around the block again (grid index, stored position, unpacking, distance) and looked the three nearest up again by position. It now keeps the twelve candidates of each grid cell in a small table, ranks their distances without branches (equal distances in the same order as before), and reads the nearest ones by index. Water levels are computed by the game's own code, in the same order and number as before (YUNG's Cave Biomes looks up a biome whenever one is computed, so that order matters), and a cell whose positions are not computed yet runs the original code. Only aquifers with no unknown mod code use it.

**Idea:** C2ME (unmerged pull requests 557/558), idea text only

**Measured:** offline on Minecraft's own class with YUNG's mixins applied: 60 whole chunks (384 and 768 high), 1,125 column queries and 520,000 direct calls gave identical blocks, flags, caches and the same sequence of water-level computations. At the pack's 768 height computeSubstance took 99-126 -> 73-86 ns of thread CPU per call (per-round ratio 0.67-0.71 over three runs; 0.63-0.83 at 384 high) and a chunk's noise fill 52-57 -> 44-47 ms CPU (ratio 0.78-0.85; busy machine, medians of 13 interleaved rounds). In this pack's pregeneration profile the method was 8.2% (self) of all samples.


---

### vanilla_aquifer_high_air

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH (world generation: dedicated and integrated server) · **Kind:** opt

**Mixins:** [`AquiferHighAirMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_aquifer/AquiferHighAirMixin.java), [`FluidStatusLevelAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_aquifer/FluidStatusLevelAccessor.java)

**Minecraft: blocks high above all nearby water levels skip the aquifer's pressure checks (needs the switch above).** Close to the border between two water sources the aquifer weighs their "pressure" before it decides a block is air. When the block is at least 5 above all three nearest water levels and the second and third sources are already known, that check can only end in air (every weight is zero or negative there), so the answer is given at once. It never computes a water level the game would not have computed at that moment, and never skips one it would have.

**Idea:** C2ME (unmerged pull request 559), idea text only

**Measured:** same proof as above (and 2.55 million shadow comparisons, 401,000 of them decided by this shortcut, no difference); 64-72% fewer bytes per call (9.6 -> 3.5 B at 768 high, 6.9 -> 1.9 B at 384: about 1.2 MB less garbage per 768-high chunk); thread CPU per call a further 0-6% at 768 high (inside the busy machine's noise) and 2-20% at 384.


---

### vanilla_beardifier_influence_bounds

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16; with Integrated API, YUNG's API, Moog's Structure Lib, fdbosses, Lithostitched, Valhelsia) · **Side:** BOTH (world generation) · **Kind:** opt

**Mixin:** [`BeardifierBoundsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_beardifier_bounds/BeardifierBoundsMixin.java)

**Minecraft: the terrain blending around structures only looks at the pieces that can reach each block.** In a chunk near villages, ruins and other structures that blend into the terrain, every block (196,608 in a 768-high chunk) adds up a term for every structure piece and every jigsaw junction nearby, although a piece only reaches 5-12 blocks around its box. Now each chunk's pieces are looked at once, and each block only adds the terms of the pieces whose reach holds it, in the same order. Every term it leaves out is exactly zero, so the sum is the same to the last bit. The other mods' terrain-adaptation code still runs as before; pieces of fdbosses' boss arenas keep the full list. It only acts where the Beardifier check of worldgen_empty_beardifier_marker trusts every mod's code in this class.

**Idea:** C2ME (pull request 552; Mojang did the same in 26.1.2), idea text only

**Measured:** offline on Minecraft's own class with the pack's ten Beardifier mixins: 300 random structure sets (7.1 million positions, subclassed and fdbosses boxes included) and 40 whole chunks gave bit-identical results; a shadow run checked 113.7 million left-out terms (all exactly zero). Per block: 24 pieces + 80 junctions 1,209 -> 58 ns (768 high, about 238 -> 11 ms per chunk), 6 pieces + 12 junctions 297 -> 38 ns, 1 piece 42 -> 31 ns. In this pack's pregeneration profile the blending was 3.0% of all samples (1.0.26, before the empty-chunk marker).


---

### vanilla_biome_fiddle_mask

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 (Forge 47.4.16) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BiomeFiddleMaskMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/worldgen_biome_fiddle/BiomeFiddleMaskMixin.java)

**Minecraft: biome lookups work out their border blur offsets with a bit mask instead of a signed remainder.** Every biome lookup at a block position (mob spawning, particles, snow and ice, feature placement, height queries of other mods, ...) blurs biome borders by giving each of the 8 surrounding biome cells three pseudo-random offsets. Each offset takes the remainder of a 64-bit number divided by 1024, rounded towards minus infinity, and the sign correction that needs is a branch the processor cannot predict, 24 times per lookup. For a divisor of 1024 that remainder is exactly the lowest 10 bits of the number, for negative numbers too, so it is now read with a bit mask. Every offset, distance and chosen biome is the same.

**Idea:** Tpsum (its BiomeLookup notes), idea text only

**Measured:** offline on Minecraft's own class: 200 million random numbers and 4 million lookups (64 seeds, positions up to 30 million blocks out) gave identical results; a lookup took 293 -> 172 ns of thread CPU (ratio 0.59, 15 interleaved rounds of 4 million lookups, busy machine). In this pack's profiles biome lookups were 0.17-0.69% of the client's samples and 0.92% of the server's during pregeneration.


---

### vanilla_layer_bake_streamless

**Since:** 1.0.30 · **Target:** Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LayerBakeStreamlessMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/armorbake_c2/LayerBakeStreamlessMixin.java)

**Vanilla: model layers are baked with plain loops.** Turning a model layer definition into model parts built two stream pipelines for every part. Many armour mods (Clothing of the Lowlands, Terramity, Aquamirae and others built from the same template) bake their armour model again on every render call, three times per chestplate, for every entity wearing it. The same parts are now built with plain loops: children in the same order, the same map and list types, the same cubes, the same poses, and other mods' hooks on the bake still run. Runtime flag: none (it replaces a Minecraft method; switch it off here, which takes effect at the next start).

**Measured:** offline, all 204 vanilla layers and the 53 armour layers that installed armour mods bake per render call give trees identical to vanilla's own bake; against the unchanged game code with ModernFix in the same run, 6.9 -> 6.2 us and 11.5 -> 7.6 KB per layer bake (median of 7 rounds). A chestplate of these mods bakes 3 layers per render.
