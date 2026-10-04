# Structures and world generation

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Structurify optimizations (a memory-retention fix for its height cache, a single-walk settings lookup and, since 1.0.30, a slimmer memo of checked structure starts), **seven generation-context fixes**, and since 1.0.30 world-generation controls for TerraBlender, Oh The Biomes We've Gone, Alex's Caves and Dynamic Trees. The fixes are the reason the mod carries `[FIX]` entries at all: each one stops a specific reproduced server freeze, worker-thread crash or generation exception that appears when a content mod's generation code reaches into the *live* world from inside a generation region, or, in the Spawn case, never terminates there.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`alexscaves_rare_biome_column_memo`](#alexscaves_rare_biome_column_memo) | Alex's Caves 2.0.2 | SERVER | 1.0.28 | opt |
| [`alexscaves_teletor_generation_context`](#alexscaves_teletor_generation_context) | Alex's Caves 2.0.2 | BOTH | 1.0.11 | fix |
| [`biomeswevegone_foreign_chunk_skip`](#biomeswevegone_foreign_chunk_skip) | Oh The Biomes We've Gone 1.8.0 | SERVER | 1.0.28 | opt |
| [`dynamictrees_rot_cycle_guard`](#dynamictrees_rot_cycle_guard) | Dynamic Trees 1.20.1-1.4.11 | BOTH | 1.0.30 | fix |
| [`dynamictrees_thick_shape_memo`](#dynamictrees_thick_shape_memo) | Dynamic Trees 1.20.1-1.4.11 | BOTH | 1.0.30 | opt |
| [`hostilevillages_distant_generation_queue`](#hostilevillages_distant_generation_queue) | Hostile Villages 1.20.1-5.7 | BOTH | 1.0.11 | fix |
| [`hostilevillages_pending_chunk_queue`](#hostilevillages_pending_chunk_queue) | Hostile Villages 1.20.1-5.7 | BOTH | 1.0.24 | fix |
| [`iceandfire_lake_guard_region`](#iceandfire_lake_guard_region) | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.11 | fix |
| [`iceandfire_pixie_village_difficulty`](#iceandfire_pixie_village_difficulty) | Ice and Fire 2.1.13-1.20.1-beta-5 | BOTH | 1.0.11 | fix |
| [`scuba_gear_generation_context`](#scuba_gear_generation_context) | Scuba Gear 1.0.6 | BOTH | 1.0.11 | fix |
| [`spawn_zombified_flower_floor`](#spawn_zombified_flower_floor) | Spawn 4.0.7-1.20.1 | BOTH | 1.0.19 | fix |
| [`structure_gel_lake_guard_region`](#structure_gel_lake_guard_region) | Structure Gel API 2.16.2 | BOTH | 1.0.11 | fix |
| [`structurify_check_memo_slim`](#structurify_check_memo_slim) | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.30 | opt |
| [`structurify_height_cache`](#structurify_height_cache) | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.2 | opt |
| [`structurify_set_data_single_lookup`](#structurify_set_data_single_lookup) | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.23 | opt |
| [`terrablender_lazy_namespace_rules`](#terrablender_lazy_namespace_rules) | TerraBlender 3.0.1.10 | SERVER | 1.0.28 | opt |
| [`terrablender_namespace_rule_memo`](#terrablender_namespace_rule_memo) | TerraBlender 3.0.1.10 | SERVER | 1.0.28 | opt |

## Why generation context matters

Two popular mods generate terrain **off the server thread**:

- **Distant Horizons** builds its far-terrain LODs by running the world generator inside temporary *generation regions* (`DhLitWorldGenRegion_forge`) on its own worker threads. Everything a feature does inside that region is thrown away once the LOD is built.
- **C2ME** runs ordinary chunk generation on worker threads and wraps the world's random in a `CheckedThreadLocalRandom` that throws a `ConcurrentModificationException` if a worker thread touches the live world's random.

Vanilla features receive a `WorldGenLevel`/`ServerLevelAccessor` for exactly this reason. Some mods ignore it and go to `ServerLevel` instead: the live structure manager, the live random, the live entity list. From a Distant Horizons worker that means **synchronous chunk loads on the server thread** (the freeze signature: the server thread parked in "waits for chunk generation", 84-second ticks, TPS collapsing to single digits); from a C2ME worker it means a crash. Each fix below binds the operation to the region it was handed. They were first shipped as individually patched mod JARs (September 9–11, 2026), then as *Bons Worldgen Compatibility 1.0.0* (September 18), and were folded into Bons and Furious at 1.0.11 with byte-identical transformed output.

---

### structurify_height_cache

**Target:** Structurify 2.0.34+mc1.20.1 · **Side:** BOTH · **Since:** 1.0.2 · **Kind:** optimization
**Patched:** `com.faboslav.structurify.common.world.level.chunk.ChunkGeneratorHeightCache` and `ChunkGeneratorHeightCacheKey` — 1.0.19 scripts `bons_and_furious-ChunkGeneratorHeightCache.js`, `…HeightCacheKey.js`, `…HeightCache_1.js`
**Mixins (since 1.0.20):** [`ChunkGeneratorHeightCacheKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify/ChunkGeneratorHeightCacheKeyMixin.java), [`ChunkGeneratorHeightCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify/ChunkGeneratorHeightCacheMixin.java)

**What upstream did.** Structurify caches chunk-generator height lookups in a per-thread LRU cache. Each key held a **strong reference to the `LevelHeightAccessor`**, which during generation is the chunk being generated. A finished chunk therefore stayed reachable from the cache until the LRU happened to evict its keys, keeping otherwise dead chunk objects (and everything they reference) alive.

**What the patch does.** The key's accessor reference becomes a `WeakReference` with identity semantics, and a `ReferenceQueue` drains keys whose chunk has been collected. Live keys keep returning cached results; dead chunks become collectable.

**What stays the same.** The per-thread LRU limit, the results for live keys, and key equality for live accessors.

**Measured.** This is a retention fix, not a throughput change: 30,114 test assertions including 60,000 deterministic cache operations compared with the original, plus an actual garbage collection removing 512 stale keys. How many gigabytes the original reference path retained in real sessions was not established.

---

### hostilevillages_distant_generation_queue

**Target:** Hostile Villages 1.20.1-5.7 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-10) · **Kind:** fix
**Patched:** `com.hostilevillages.event.EventHandler.replaceEntityOnSpawn` — 1.0.19 script `bons_and_furious-EventHandler.js`; helper [`agentcraft.hostilevillages.DistantGenerationCompat`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/hostilevillages/DistantGenerationCompat.java)
**Mixin (since 1.0.20):** [`DistantGenerationQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hostilevillages/DistantGenerationQueueMixin.java)

**What upstream did.** Hostile Villages replaces the villagers a village places. `replaceEntityOnSpawn` queues the replacement mob together with `accessor.getLevel()`, which is the **live** `ServerLevel`, and the next live `LevelTickEvent` adds and finalises it there. For a village generated inside a Distant Horizons temporary region, the queue carried a temporary entity into the live world, where `Slime.finalizeSpawn` / `refreshDimensions` forced chunk loading on the server thread.

**What the patch does.** When the accessor belongs to Distant Horizons' generation-region hierarchy (`DhLitWorldGenRegion_forge` or a subclass), the method returns before the queue, the village state and the random draws.

**What stays the same.** Ordinary `ServerLevel` spawning and vanilla `WorldGenRegion` replacement are unchanged. Distant Horizons already discards the temporary entities of its own regions, so nothing that would have been kept is lost.

**Measured.** Fixes a server freeze: one **84.3-second tick** in the reproduction. Evidence: 346 original / 352 patched bytecode assertions, 96 identical ordinary scenarios and 12,000 concurrent Distant Horizons calls; the native Distant Horizons FEATURES replay (12 threads) then ran 3,700 ticks in 184.999 s (20 TPS) with no live-chunk waits.

---

### iceandfire_lake_guard_region

**Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-09) · **Kind:** fix
**Patched:** `com.github.alexthe666.iceandfire.mixin.gen.NoLakesInStructuresMixin.iaf_noLakesInMausoleum` (Ice and Fire's own Mixin into `LakeFeature.place`) — 1.0.19 script `bons_and_furious-NoLakesInStructuresMixin.js`
**Mixin (since 1.0.20):** [`LakeGuardRegionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire/LakeGuardRegionMixin.java)

**What upstream did.** Ice and Fire keeps lakes out of its structures. Its lake check fetched the structure manager of the **live `ServerLevel`** even when the lake was being placed in a generation region, so every protection check could force live chunks to load on the server thread. Under Distant Horizons generation this froze the server.

**What the patch does.** Binds the structure manager to the supplied region with `StructureManager.forWorldGenRegion`, which is exactly what vanilla features do.

**What stays the same.** Every lake-protection check and its result. Contexts that are not a generation region take the original path.

**Measured.** Fixes a server freeze (Spark `tcY7ssqYNr`: 93.9 % of 411.6 sampled seconds in blocking chunk requests; the reproduction froze for 98 s with 11 Ice and Fire workers and then 12 Structure Gel workers blocked). With this and `structure_gel_lake_guard_region` applied: 3,700 ticks in 185.001 s (20 TPS), zero live-chunk waits in 60 Distant Horizons worker observations.

---

### iceandfire_pixie_village_difficulty

**Target:** Ice and Fire 2.1.13-1.20.1-beta-5 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-10) · **Kind:** fix
**Patched:** `com.github.alexthe666.iceandfire.world.gen.WorldGenPixieVillage.place` — 1.0.19 script `bons_and_furious-WorldGenPixieVillage.js`; helper [`agentcraft.iceandfire.PixieDifficultyCompat`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/iceandfire/PixieDifficultyCompat.java)
**Mixin (since 1.0.20):** [`PixieVillageDifficultyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/iceandfire/PixieVillageDifficultyMixin.java)

**What upstream did.** Pixie village placement asks the level for the local difficulty at each house. Distant Horizons supplies extra temporary chunks *around* a region, but the inherited vanilla `WorldGenRegion.getCurrentDifficultyAt` checks the base region's bounds and **throws** for those positions, so pixie villages failed to generate there with an exception.

**What the patch does.** Changes that one call site (five bytes of a 658-byte method) to `PixieDifficultyCompat.get`, which reads the difficulty at the region's centre when the position is outside the region.

**What stays the same.** Vanilla derives a region's difficulty from global values with zero inhabited time, so the result is the same at every position of the region; in-bounds positions and non-region levels make the original call.

**Measured.** Fixes a generation exception. 1,663 assertions under JVM verification; on an actual Distant Horizons region the vanilla out-of-bounds call throws while the helper returns the same difficulty as bracketing centre reads, and natural pixie feature calls returned through the repaired branch.

---

### scuba_gear_generation_context

**Target:** Scuba Gear 1.0.6 · **Side:** BOTH · **Since:** 1.0.11 (first as patched JARs 2026-09-10 and 2026-09-11) · **Kind:** fix
**Patched:** `com.legacy.scuba_gear.ScubaEvents` (new context-taking overloads of `onDrownedSpawn` and `isRuinOrWreckNearby`) and `com.legacy.scuba_gear.mixin.MobEntityMixin.finalizeSpawn` (Scuba Gear's Mixin into `Mob`) — 1.0.19 scripts `bons_and_furious-ScubaEvents.js` and `bons_and_furious-MobEntityMixin.js`. The two scripts depend on each other (the Mixin calls the overload the other script adds) and share this one switch.
**Mixins (since 1.0.20):** [`MobFinalizeSpawnMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/scuba_gear/MobFinalizeSpawnMixin.java), [`ScubaEventsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/scuba_gear/ScubaEventsMixin.java)

**What upstream did.** Scuba Gear equips drowned that spawn near ocean ruins and shipwrecks. Its `Mob.finalizeSpawn` Mixin *received* the `ServerLevelAccessor` but dropped it, so `ScubaEvents` searched the **live world's** `StructureManager` (up to 21,144 structure queries at radius 15) and drew from the **live world's random** even while the drowned was being created inside a generation region. Under Distant Horizons that blocked the server on live chunk loads; under C2ME the live random was read from a worker thread and `CheckedThreadLocalRandom` stopped generation with a `ConcurrentModificationException`.

**What the patch does.** The Mixin now passes its accessor to new overloads that bind the structure manager to the `WorldGenRegion` and use `WorldGenRegion.getRandom` during generation.

**What stays the same.** The one-argument API, the structure search order, the equipment chances and the number of random draws; ordinary, null and custom non-region contexts behave as before. **Deliberate difference:** a drowned created during generation rolls its gear from the region's random, so individual generated drowned can get different gear than before, with the same probabilities.

**Measured.** Fixes a server freeze and a C2ME crash. Distant Horizons: the ocean-ruin baseline ran 424 ticks in 70 s (**6.057 TPS**) with eight zero-tick windows; fixed, 3,800 ticks in 189.997 s (**20 TPS**); 626 fixture and 187 structural assertions. C2ME: 4,678 assertions including 2,000 concurrent spawns; the exact 172-chunk ocean-ruin replay that crashed now completes (73.094 s) and saves nine drowned, four wearing Scuba gear. *The 6.057 → 20 TPS figure quoted on the project pages belongs to this reproduction alone.*

---

### alexscaves_teletor_generation_context

**Target:** Alex's Caves 2.0.2 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-11) · **Kind:** fix
**Patched:** `com.github.alexmodguy.alexscaves.server.entity.living.TeletorEntity.finalizeSpawn` — 1.0.19 script `bons_and_furious-TeletorEntity.js`
**Mixin (since 1.0.20):** [`TeletorSpawnContextMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/TeletorSpawnContextMixin.java)

**What upstream did.** `TeletorEntity.finalizeSpawn` drew from the live world's random four times and added its floating weapon entity to the **live `Level`** even when it was handed a generation region. On a C2ME worker thread the random read stops generation with a `ConcurrentModificationException`, and the weapon insertion reaches into the live world from generation.

**What the patch does.** Takes both the random and the weapon insertion from the supplied region.

**What stays the same.** Ordinary spawning keeps the original path; weapon choice, equipment and enchantment logic and the Teletor-weapon UUID links are unchanged. **Deliberate difference:** during generation the four draws come from the region's random (same distribution) and the weapon is saved with the chunk instead of being added to the live world.

**Measured.** Fixes a C2ME crash. Twelve helper boundary/error cases and 2,000 concurrent operations pass; the actual Forge-transformed original fails on a worker thread, while the patched method passes 16 Teletors and 16 snails per native test with every weapon contained and linked. Together with `scuba_gear_generation_context` the exact 172-chunk C2ME ocean-ruin replay completes in 65.875 s.

---

### structure_gel_lake_guard_region

**Target:** Structure Gel API 2.16.2 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-09) · **Kind:** fix
**Patched:** `com.legacy.structure_gel.core.asm_hooks.LakeFeatureHooks.checkForStructures` — 1.0.19 script `bons_and_furious-LakeFeatureHooks.js`
**Mixin (since 1.0.20):** [`LakeFeatureHooksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structure_gel/LakeFeatureHooksMixin.java)

**What upstream did.** Structure Gel's lake hook, which keeps lakes out of Structure Gel structures, had the same defect as Ice and Fire's lake guard: it took the live `ServerLevel`'s structure manager while a lake was being placed in a generation region, so its checks could force live chunks to load on the server thread.

**What the patch does.** Binds the structure manager to the supplied region with `StructureManager.forWorldGenRegion`.

**What stays the same.** Every lake-protection check and its result; non-region contexts take the original path.

**Measured.** Fixes a server freeze; it was the second of the two independent lake guards in the 2026-09-09 freeze (12 Structure Gel workers were blocked once Ice and Fire's guard was fixed). With both fixed: 3,700 ticks in 185.001 s (20 TPS), zero live-chunk waits.

---

### spawn_zombified_flower_floor

**Target:** Spawn 4.0.7-1.20.1 · **Side:** BOTH · **Since:** 1.0.19 · **Kind:** fix
**Patched:** `com.ninni.spawn.server.level.feature.ZombifiedFlowerFeature` — 1.0.19 script `furious19-spawn-ZombifiedFlowerFeature.js` (exact fingerprint of the replaced method)
**Mixin (since 1.0.20):** [`ZombifiedFlowerFloorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/spawn/ZombifiedFlowerFloorMixin.java)

**What upstream did.** The zombified-flower feature looks for ground by walking downwards "while the block is replaceable", with no lower limit. Inside a Distant Horizons generation region every block below the loaded terrain reads as air, so the walk continued to y −1,000,001 (about a million block reads and a new `Vec3i` per step) until Distant Horizons' bounds check threw, which aborted that chunk's **whole feature step**.

**What the patch does.** The loop also stops at the level's minimum build height. In normal generation bedrock or ground always stops it first, so the placed flowers are the same; in an empty column it ends at the floor, finds no dirt and places nothing, as the original would have if it had terminated.

**What stays the same.** Every placement outside an empty column: six seeded placements of `spawn:patch_zombified_flower` on a grass platform produced the identical 18 flower blocks with the switch on and off (same block-state hash).

**Measured.** Native full-pack server fixture, 2026-09-28: over the End's empty void, where the original walk never ends, the patched feature reached the floor and returned in 476 ms including generating that chunk (823 ms in the 1.0.19 requalification run of 2026-09-29). Like the other six fixes this is a repair, not a throughput figure.

---

### structurify_set_data_single_lookup

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`StructureSetDataLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify/StructureSetDataLookupMixin.java) · **Helper:** [`bons.furious.patch.structurify.SetDataLookup`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/structurify/SetDataLookup.java)
**Patched:** the two map calls inside Structurify's `RandomSpreadUtil.getStructureSetData` (redirected; no Structurify code is in our source, its licence is CC BY-NC-ND 4.0)

**What upstream did.** Every structure placement check asks Structurify for the set's spacing, separation, salt and frequency, and each answer walked Structurify's structure-set `TreeMap` twice (`containsKey`, then `get`).

**What the patch does.** The first walk reads the value and hands it to the second; a missing key returns nothing exactly as before, and a different map (a config reload in between) is read for real.

**What stays the same.** Every answer: in game all 1,073 structure sets answered identically with the switch on and off; 203,467 offline lookups identical.

**Measured.** One map walk instead of two; the lookups were 1.3 % of worker time in review 8.


---

### hostilevillages_pending_chunk_queue

**Since:** 1.0.24 · **Target:** Hostile Villages 1.20.1-5.7 · **Side:** BOTH · **Kind:** fix

**Mixins:** [`PendingChunkQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hostilevillages/PendingChunkQueueMixin.java)

Hostile Villages replaces the villagers a structure template creates: worldgen threads put the replacement mob into a list, and at the end of every level tick EventHandler.addToWorld empties it, adding each mob and calling finalizeSpawn with getCurrentDifficultyAt(mob position). Vanilla reads the chunk there whenever it holds a full-status ticket, also while it is still generating, so for a village that a pregenerator or a player's view distance had asked for, the server thread waited for that chunk and its neighbours behind the whole worker queue. The loop now stops at a queue head whose chunk is in exactly that state and processes it, and everything behind it, on a later tick: once the chunk is finished, or once nothing asks for it any more (the original reads no chunk then either). Queue order, the mobs and their setup are unchanged; an entry that has held the queue for five minutes is processed with the original call. The list becomes a synchronized list, because worldgen threads add to it while the server thread removes from it. Mobs join seconds later than before, which no player can see (an unfinished chunk is not shown); the local difficulty and Hostile Villages' per-village extras (Mending chest piece, loot minecarts) are taken at that later moment.

**Measured:** Fixes a server freeze: during a Chunk Pregenerator run with C2ME off, a 41 s freeze and 2-12 s stalls every one to three minutes; every server-thread chunk wait in a 10-minute recording (19 of 19) was this call.

Controlled queued-mob reproduction: the original held a tick for 8.4–17.0 s; the patch kept the longest tick at 46 ms (47 ms with C2ME). The six mobs joined after their chunks finished. This is a specific reproduction, not a whole-pack tick-rate multiplier.

---

### terrablender_namespace_rule_memo

**Since:** 1.0.28 · **Target:** TerraBlender 3.0.1.10 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`NamespacedRuleMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrablender/NamespacedRuleMemoMixin.java)

**TerraBlender surface rule picked once per biome.** TerraBlender's surface rule runs for every stone block a chunk's surface pass visits (about 150,000 per 768-high chunk) and each time works out the biome's namespace again: a lambda, two string lookups and an Optional. Its map is fixed for the rule's lifetime and a biome's key never changes, so the rule now keeps the last biome object and the namespace rule picked for it, and picks again only when the biome object changes.

**Measured:** 38.9 -> 13.4 ns per stone block on real classes (5.8 -> 2.0 ms per 768-high chunk); 2,783,033 checks identical.


---

### terrablender_lazy_namespace_rules

**Since:** 1.0.28 · **Target:** TerraBlender 3.0.1.10 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`NamespacedSourceDeferMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terrablender/NamespacedSourceDeferMixin.java)

**TerraBlender builds only the surface rules a chunk uses.** For every chunk's surface pass TerraBlender builds the full surface rule tree of every namespace it knows (Minecraft plus every mod that registered surface rules), hundreds of objects each, although a chunk normally reaches one or two of them (review-8 profile: 4.5-25% of all world generation worker allocation sits there). A namespace made only of vanilla rule sources is now built at its first use in the chunk, with the very same call; one that contains any other mod's rule source is built up front as before.

**Measured:** 16,478,967 in-game per-block comparisons with every namespace built up front, all identical (shadow mode, dedicated server without C2ME, 516 new chunks); not benchmarked on its own (review-8 profile: 4.5-25% of all world generation worker allocation sat in this method). With C2ME installed it stands down by itself: C2ME changes a vanilla rule source this switch relies on.


---

### alexscaves_rare_biome_column_memo

**Since:** 1.0.28 · **Target:** Alex's Caves 2.0.2 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`RareBiomeColumnMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/alexscaves/RareBiomeColumnMixin.java)

**Alex's Caves rare-biome lookup once per column.** Alex's Caves asks, before every overworld noise-biome lookup, whether a rare cave biome sits at that spot: a Voronoi cell search with two noise samples and its own allocations. The answer does not depend on height, yet a chunk's biome fill asks it for every quart of every section: 3,072 times per 768-high chunk for the same 16 columns. Each world generation thread now keeps the answers for the columns it is filling, keyed by the seed, the column, Alex's Caves' width-randomness setting and its configuration generation, and hands back the object Alex's Caves returned for that key. Every other lookup runs Alex's Caves' own code.

**Measured:** 112 -> 20 ns and 422 -> 5 B per lookup on real classes (0.34 -> 0.06 ms per 768-high chunk); 907,201 checks identical.


---

### biomeswevegone_foreign_chunk_skip

**Since:** 1.0.28 · **Target:** Oh The Biomes We've Gone 1.8.0 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`SurfaceRegionCaptureMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomeswevegone/SurfaceRegionCaptureMixin.java), [`SurfaceRegionReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomeswevegone/SurfaceRegionReleaseMixin.java), [`CragGardenSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomeswevegone/CragGardenSkipMixin.java), [`BasaltBarreraSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/biomeswevegone/BasaltBarreraSkipMixin.java)

**BWG terrain passes skipped where their biome cannot be.** After every chunk's surface step, in every dimension, BWG runs its Crag Gardens and Basalt Barrera terrain passes: each builds noise objects and then looks up the biome of every column, changing only columns in its own biome. That lookup can only reach the noise biomes of this chunk and its eight neighbours. When all nine are present and past the biome step and none of their biome palettes can hold the pass's biome, no column can match and the pass is skipped. In every other case, and in any chunk where the biome could appear, the pass runs as before.

**Measured:** the check costs 3.3 us per pass on real classes, against 70-120 us for a pass that finds nothing; 15,760 checks identical.


---

### dynamictrees_rot_cycle_guard

**Since:** 1.0.30 · **Target:** Dynamic Trees 1.20.1-1.4.11 · **Side:** BOTH (world generation; singleplayer runs it on the integrated server) · **Kind:** fix

**Mixins:** [`RotCycleBranchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dynamictrees_c2/RotCycleBranchMixin.java), [`RotCycleRootsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dynamictrees_c2/RotCycleRootsMixin.java), [`RotCycleOuterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dynamictrees_c2/RotCycleOuterMixin.java), [`RotWriteBreakMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dynamictrees_c2/RotWriteBreakMixin.java), [`RotWriteFeatureMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dynamictrees_c2/RotWriteFeatureMixin.java)

**Dynamic Trees: rapid rot no longer loops until the stack overflows at a generation region's edge.** When a generated tree's branch is left without support, Dynamic Trees rots it away at once: the branch checks its neighbours, removes itself and checks them again, one inside the other. During world generation a feature may only write one chunk out from the chunk being decorated. A branch beyond that edge cannot be removed: the removal is refused, Dynamic Trees still counts it as rotted, and two such branches next to each other check each other forever, until the thread's stack overflows (Dynamic Trees issue 1150, still reachable in 1.4.11: the chunk's generation dies with a StackOverflowError and takes the server down). A check that comes back to the same branch with the same radius while no rot write has succeeded since the last visit can only repeat itself, so that repeat now stops and the branch stays (where the original crashed). Every cascade that ends in the original is left exactly as it is. Species, features or blocks that replace Dynamic Trees' own rot code, and fertile branch cascades, always run the original.

**Measured:** offline on Dynamic Trees' own classes, issue 1150's layout overflowed the stack in the original (on a real generation region too) and ended after one stop with the switch. In 6,000 random worlds (49 million traced steps), the 5,568 that end in the original were identical with the switch (blocks, results, random state) and the 432 that overflowed ended, identical up to the first stop.


---

### dynamictrees_thick_shape_memo

**Since:** 1.0.30 · **Target:** Dynamic Trees 1.20.1-1.4.11 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ThickShapeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dynamictrees_c2/ThickShapeMixin.java), [`TrunkShellShapeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dynamictrees_c2/TrunkShellShapeMixin.java)

**Dynamic Trees: thick trunk and trunk shell shapes are built once per size.** Thick trunks (radius 9 to 24) and the shell blocks around them built a new shape from a box on every shape query (collisions, block outlines, pathfinding). There are only 16 thick sizes and a shell sits at one of a few offsets around its trunk, so those shapes are now built once and handed back again. A box that is not exactly one of those sizes and offsets is built as before. Shapes cannot be changed after they are built, so a shared one answers the same.

**Measured:** offline on Dynamic Trees' own blocks, every radius, waterlogged or not, 40 neighbour layouts and every shell position gave the same geometry as the original (405,508 checks). A thick trunk query took 38 instead of 54 ns and 64 instead of 264 bytes, a shell query 174 instead of 222 ns and 288 instead of 688 bytes.


---

### structurify_check_memo_slim

**Since:** 1.0.30 · **Target:** Structurify 2.0.34+mc1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`StructureCheckMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify_c2/StructureCheckMemoMixin.java)

**Structurify: each checked structure start is remembered once instead of four times.** Structurify remembers, per structure and chunk, whether a structure start passed its overlap, biome and flatness checks, and never forgets it during a session. Besides the overall answer it also stored each of the three partial answers in a map of its own, and nothing ever reads those three maps: they are only written inside the overall computation, which runs once per start. The three checks now run exactly as before, in the same order and with the same results, but their partial answers are no longer stored, so every structure start checked during a session (new ones and every start loaded from disk) keeps one entry instead of four for as long as the server runs. Whether Structurify's checks are switched on or off does not matter.

**Measured:** on Structurify's own class, 333 instead of 83 bytes kept per checked structure start (100,000 starts; a long pregeneration checks hundreds of thousands), and 1,272 instead of 564 bytes allocated for each first check; 60,004 checks against the untransformed class with identical answers and maps, 8 threads, and 920,940 shadow comparisons.
