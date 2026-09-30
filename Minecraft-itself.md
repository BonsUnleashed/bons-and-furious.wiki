# Minecraft itself

Six controls patch vanilla Minecraft 1.20.1 classes. Five are pure equivalences, three of them in world generation and one in client model animation; the sixth (`frame_pacing`) deliberately changes *when* the client waits for its FPS limiter and is the one entry on this page you may want to switch off if you prefer stock timing.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`terrain_density_memo`](#terrain_density_memo) | `NoiseChunk`, `DensityFunctions$HolderHolder` | BOTH | 1.0.2 | optimization |
| [`terrain_final_density_reuse`](#terrain_final_density_reuse) | `NoiseChunk.<init>` and seven `DensityFunctions` `mapAll` methods | BOTH | 1.0.16 | optimization |
| [`terrain_surface_estimate_share`](#terrain_surface_estimate_share) | `NoiseChunk.computePreliminarySurfaceLevel` | BOTH | 1.0.18 | optimization |
\1\n| [`vanilla_model_bone_lookup`](#vanilla_model_bone_lookup) | `HierarchicalModel.getAnyDescendantWithName` | CLIENT | 1.0.21 | optimization |
| [`frame_pacing`](#frame_pacing) | `Minecraft.runTick` | CLIENT | 1.0.5 | timing change |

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
