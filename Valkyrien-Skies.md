# Valkyrien Skies

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Twenty controls for **Valkyrien Skies 2.4.11** (Forge 1.20.1): twelve optimizations and eight fixes. Fifteen of them are the whole of the former companion mod *Bons Valkyrien Fixes 1.3.0* (displayed as *Bons to Be Afloat*), folded into Bons and Furious at 1.0.15. If you still have that companion JAR installed, remove it. `valkyrien_packets_server_thread` was added in 1.0.40, and two client fixes in 1.0.46: block entities of ship chunks are unloaded with their chunks, and world chunks the server forgets are unloaded again. Since 1.0.49 its entity unload loop keeps going when a mod changes chunks while entities unload, instead of printing an error and skipping the whole unload round. Since 1.0.50, with ModernFix, its registration of every block state at world start computes the two answers it needs the way the block-state cache would, without building that cache, which ModernFix otherwise builds only for the states the game uses.

| Key | Patched class | Kind | Since sweep |
|---|---|---|---|
| [`valkyrien_collision_axes`](#valkyrien_collision_axes) | core `Dk` (entity–ship collision solver) | optimization | 2, 3 |
| [`valkyrien_terrain_snapshot_order`](#valkyrien_terrain_snapshot_order) | core `FN` (physics terrain updates) | **fix** | terrain fix |
| [`valkyrien_ship_lookups`](#valkyrien_ship_lookups) | `VSGameUtilsKt` | optimization (+1 contract fix) | 1, 5, 6, 7 |
| [`valkyrien_entity_handlers`](#valkyrien_entity_handlers) | `VSEntityManager` | optimization | 5 |
| [`valkyrien_backoff_nan`](#valkyrien_backoff_nan) | `EntityDragger` | **fix** | 1 |
| [`valkyrien_entity_ship_collision`](#valkyrien_entity_ship_collision) | `EntityShipCollisionUtils` | optimization | 1, 2, 6, 7 |
| [`valkyrien_chunk_set_version`](#valkyrien_chunk_set_version) | `ShipActiveChunksSet` | optimization | 7 |
| [`valkyrien_render_interpolation`](#valkyrien_render_interpolation) | `MixinGameRenderer` (client) | optimization | 5 |
| [`valkyrien_entity_base_tick`](#valkyrien_entity_base_tick) | `MixinEntity` | optimization | 1 |
| [`valkyrien_standing_probe`](#valkyrien_standing_probe) | entity_collision `MixinEntity` | optimization | 6 |
| [`valkyrien_entity_unloads`](#valkyrien_entity_unloads) | `MixinPersistentEntitySectionManager` | optimization | 1 |
| [`valkyrien_weather_occlusion`](#valkyrien_weather_occlusion) | world_weather `MixinServerLevel` | **fix** | 6 |
| [`valkyrien_spawn_distance`](#valkyrien_spawn_distance) | `MixinChunkMap` | optimization | 5 |
| [`valkyrien_chunk_bookkeeping`](#valkyrien_chunk_bookkeeping) | `MixinServerLevel` | optimization | 5 |
| [`valkyrien_sculk_vibrations`](#valkyrien_sculk_vibrations) | `MixinVibrationSystemTicker` + vanilla `VibrationSystem$Ticker` | **fix** | 1 |
| [`valkyrien_packets_server_thread`](#valkyrien_packets_server_thread) | `VSForgeNetworking` | **fix** | 1.0.40 |
| [`valkyrien_client_ship_chunk_unload`](#valkyrien_client_ship_chunk_unload) | `MixinClientChunkCache, MixinLevelChunk` | **fix** | 1.0.46 |
| [`valkyrien_client_chunk_drop`](#valkyrien_client_chunk_drop) | `MixinClientChunkCache, VSGameUtilsKt` | **fix** | 1.0.46 |
| [`valkyrien_entity_unload_snapshot`](#valkyrien_entity_unload_snapshot) | `MixinPersistentEntitySectionManager, PersistentEntitySectionManager` | **fix** | 1.0.49 |
| [`valkyrien_block_registration_lazy_cache`](#valkyrien_block_registration_lazy_cache) | `MassDatapackResolver, BlockBehaviour$BlockStateBase` | optimization | 1.0.50 |

Up to 1.0.19 the scripts were `resources/coremods/furious15-valkyrien-*.js`; from 1.0.20 the mixins are under `src/bons/furious/mixin/valkyrienskies_core/` and `src/bons/furious/mixin/valkyrienskies_mod/`; the helper classes live under `org.valkyrienskies.mod.common.util.AcVs*`, `org.valkyrienskies.core.impl.shadow.AcVsTerrainUpdates` and `bons.pure.valkyrien.ChunkSetGate` in the repository's `src/`.

## How this work was done, and what the numbers mean

The VS work happened in **seven sweeps** between 15 and 27 September 2026, each one profiled against the previous build, first as patched VS JARs (`+ac-review.1…3`, `+ac-terrain.1`), then as the separate companion mod (1.0.0 → 1.1.0 → 1.2.0 → 1.3.0). Every percentage below therefore compares **one sweep with the sweep before it**, not stock VS with the final build, and they are not additive.

| Sweep | Profile that motivated it | Headline |
|---|---|---|
| 1 (09-15) | code review | coordinate-conversion contract fix, zero-vector NaN fix, sculk Mixin repair, sealed-area and unloaded-ship early returns |
| 2 (09-15) | native Forge collision fixtures | sorting distances computed once, query bounds without a throwaway polygon |
| 3 (09-16) | JFR of the collision harness | collision-axis reuse |
| terrain fix (09-16) | reproduced ship-through-floor | terrain snapshot ordering |
| 4 (09-16) | — | nothing shipped: the candidate failed the native timing gate |
| 5 (09-27) | server sparks `k1GLRdISRT`, `tcY7ssqYNr`; client `Xb4orMDfgI` | chunk bookkeeping −87…94 %, entity handler cache, per-frame entity pass, spawn distance, voxel conversion |
| 6 (09-27) | full-pack JFR, six ships, ~250 mobs | VS share of the server thread **22.8 % → 18.3 %**, weather bug 4.25 % → 0, entity checks without allocation |
| 7 (09-27) | live server spark + full-pack JFR | terrain conversion −65…69 %, collision check −69…82 %, **no measurable whole-tick change** |

After sweep 7, VS measured about **1 % of the server thread in real play** on the reference server (0–2 ships loaded); the remaining gains grow with exploration (more chunk loads) and with the number and size of ships.

**Correctness method.** Every sweep runs oracles built from *unpatched* VS code beside the patched code on the same state, every tick, for hundreds of ticks in disposable Forge servers and a full client: about 830,000–900,000 oracle checks per run in sweep 6 and **1.93 million** in sweep 7, with zero mismatches; the same oracles pass against the previous build, which proves they reproduce the original. Fields added to VS core classes are `transient`, and the fixtures verify all five VS Jackson mappers write only `chunkClaimSet` and that a saved world's `vs_ship_data.dat` contains no new field.

**Guard.** Each switch fingerprints every method it touches. Any other VS build is left untouched with one `WARN` per class. Trackwork's models are handled separately on [[Trackwork model repair]].

---

### valkyrien_collision_axes

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-Dk.js` · **Helpers:** `AcVsAxes`, `AcVsSweep2`
**Patched:** the two movement/step entry points of VS core's entity–ship collision solver (obfuscated class `Dk`).
**Mixins (since 1.0.20):** [`DistanceComparatorAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrienskies_core/DistanceComparatorAccessor.java), [`EntityPolygonColliderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrienskies_core/EntityPolygonColliderMixin.java)

**What upstream did.** Two things, found in sweeps 2 and 3:

1. The solver sorts candidate polygons by distance twice per movement. Its comparators recomputed a polygon's centre and distance **on every comparison**.
2. Ship blocks mostly share a handful of orientations, yet the solver rebuilt the identical separating-axis list (cross products, normalisation, threshold, ordering) for **every block**.

**What the patch does.**

1. Computes one primitive distance key per polygon per sort, then sorts stably (insertion sort up to 24 entries, merge sort above). `Double.compare` preserves the original order of NaNs, infinities and signed zeros; equal keys keep input order; the input list is not modified.
2. Caches the axis list within one solver call, keyed on all 18 vector components compared by raw double bits (signed zero included). Input vectors are copied so later mutation cannot alter an earlier result. Fewer than four candidate polygons skip the cache; four consecutive misses disable it for the rest of that call, which bounds the overhead when orientations change constantly. The cache ends with the call: no ships are retained, no shared state, no tick callback.

**What stays the same.** The same cross products, normalisation, thresholds and axis ordering; no collision axis is removed; custom vector types and unfamiliar list implementations use the original-equivalent path. Movement outputs matched bit-for-bit with identical ship ids across 11,520 exact movement cases (300,593 core assertions) and 662,093 axis assertions (10,000 random orientations, equal-value reuse, mutation, signed zero, non-finite values).

**Measured** (native Forge 47.4.16, static 54-block Create/Clockwork/Eureka/Trackwork deck, medians of seven rounds):

| Path | Sweep 2 (ac-review.1 → .2) | Sweep 3 (ac-review.2 → .3) |
|---|---|---|
| Player walking / step collision | 31,695 → 24,800 ns | 24.37 → 21.62 µs (−11.3 %), 51,880 → 40,424 B |
| Wide entity collision | 102,889 → 84,185 ns | 88.23 → 64.32 µs (−27.1 %), 149,448 → 74,312 B |
| Entity falling onto deck | 5,824 → 4,423 ns | within noise |
| Isolated solver, 81 polygons | 306,922 → 126,532 ns | 130.65 → 101.81 µs |

The sweep-2 column measures the whole ac-review.2 change set, which also included the query-bounds transform listed under [`valkyrien_entity_ship_collision`](#valkyrien_entity_ship_collision). A second launch pair in sweep 3 showed smaller gains (−7.1 % and −5.6 %). A synthetic stress case with 81 *distinct* orientations on 81 overlapping polygons is about 11 % slower in isolation; the miss cut-off keeps that bounded, and such fleets are not representative.

---

### valkyrien_terrain_snapshot_order

**Kind:** **fix** · **Script (1.0.19 and earlier):** `furious15-valkyrien-FN.js` · **Helper:** `AcVsTerrainUpdates`
**Patched:** the constructor and the terrain-update handler of VS core's physics pipeline class `FN`.
**Mixin (since 1.0.20):** [`TerrainSnapshotOrderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrienskies_core/TerrainSnapshotOrderMixin.java)

**What was wrong.** A *sparse* terrain update describes only changed blocks. VS could use one to initialise a ground collision section **before** the full terrain snapshot for that section had arrived. The missing section then started from air, so existing ground was absent from physics even though Minecraft still had it, and the partial section also defeated VS's own protection that freezes ships near missing terrain. In the controlled reproduction the unpatched ship falls through an intact floor at Y=65 to the flat-world ground at Y=−60.

**What the patch does.** The pipeline tracks which ground sections have received a complete snapshot. Premature ground deltas are discarded (the subsequent authoritative snapshot includes those changes anyway). Full snapshots and known-empty sections establish readiness; unloading invalidates it; valid changes queue behind an already-submitted snapshot using VS's existing ordering. The state belongs to one physics pipeline and stays on its physics thread; removing a dimension releases its tracked sections.

**What stays the same.** Sparse *ship* updates (including assembly) are unchanged; changes to loaded solid and air terrain remain active; no extra terrain workers, synchronous chunk loads, permanent static flags or ship teleports are introduced. Public APIs, metadata, save formats and all five native physics binaries are untouched.

**Validation.** Unpatched reproduction falls through Y=65; patched ship stays at 65 through delayed baking; breaking the floor and building a lower one in loaded air lands the ship normally at 49; the saved dynamic ship stays grounded at 49 across a dedicated-server restart for 220 ticks; 327,399 checks across 2,000 randomised update batches (unknown, air, dense, delete, reload, ship updates, extreme coordinates, dimension cleanup). This fixes a concrete loading-order defect; it does not recover a ship that is already below terrain, and it does not claim to explain every report in [upstream issue #1104](https://github.com/ValkyrienSkies/Valkyrien-Skies-2/issues/1104).

---

### valkyrien_ship_lookups

**Kind:** optimization (plus one output-parameter contract fix) · **Script (1.0.19 and earlier):** `furious15-valkyrien-VSGameUtilsKt.js` · **Helpers:** `AcVsHotPaths`, `AcVsSweep5`, `AcVsSweep6`, `AcVsSweep7`
**Patched:** eight methods of `org.valkyrienskies.mod.common.VSGameUtilsKt`: `toWorldCoordinates(Level, DDD, Vector3d)`, `getShipManagingPosImpl`, `getShipObjectManagingPosImpl`, `isChunkInShipyard`, both `getShipsIntersecting` overloads, `transformToNearbyShipsAndWorld`, `toDenseVoxelUpdate`.
**Mixin (since 1.0.20):** [`VSGameUtilsKtMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrienskies_mod/VSGameUtilsKtMixin.java)

**What changed, by method.**

| Method | Upstream | Patch | Measured (focused → full pack) |
|---|---|---|---|
| `toWorldCoordinates` with destination (sweep 1) | ignored the caller's destination vector and allocated a new one, breaking the output-parameter contract | passes the supplied vector to VS's existing ship-transform overload | 28.4 → 15.0 ns, 40 → 0 B |
| `getShipManagingPos*`, `isChunkInShipyard` (sweep 6) | walked into the ship world for every chunk | a static shipyard claim-range check first; every ship world in 2.4.11 uses the same fixed range or answers "no" | 27.7 → 26.6 ns (noise) |
| `getShipsIntersecting` ×2 (sweep 6) | delegated to the core query, then copied the result | one pass that tests box fields directly and builds VS's own fresh `ArrayList`; applies only to VS's own query class | 104 → 83 ns, 88 → 24 B; full pack 111 → 65 ns |
| `transformToNearbyShipsAndWorld` (sweep 6) — fluids, ladders, AI pathing, explosions, fire, beds | always allocated and iterated | returns without callbacks when no ship is at or near the point (exactly VS's no-callback case) | 161 → 147 ns, 128 → 0 B |
| `toDenseVoxelUpdate` (sweep 5) | resolved the physics type of every one of the 4,096 blocks of a section | resolves each distinct block state once per section, same block order and calls | same-JVM A/B 24–43 % less time, 82 KB → 16–18 KB per section |
| `toDenseVoxelUpdate` (sweep 7) | read blocks one at a time through `PalettedContainer.get` (95 % of VS's largest own cost in the live profile) | unpacks the section's block ids in bulk, resolves each distinct block once in the original order, writes VS's voxel array directly; global palettes above 256 entries keep the old code | **44.7 → 15.7 µs per real section (−65…69 %)**; synthetic palettes 51.9 → 29.0 µs |

**What stays the same.** Same ships in the same order, same fresh result lists, same values `getBlockState` returns and the same array VS's builder fills. Oracles: core `Eo.getIntersecting` against both overloads with boxes touching or overlapping faces by 1e-9, inverted, NaN and infinite; core shipyard lookup at claim-edge chunks and `Integer.MIN/MAX_VALUE`; a bitwise-compared unpatched twin of the nearby transform; every loaded section plus 40 synthetic sections (single value; 16, 17, 256 and 257 palette entries, including Radium's hash palettes) deep-equal to an upstream per-block transcription with identical call sequences.

**Context.** A full-pack chunk has about ten non-empty sections, so each loaded chunk costs roughly 0.3 ms less to convert. In the last live profile this conversion was VS's largest own cost.

**Since 1.0.34.** `toWorldCoordinates` with a destination vector behaves as in Valkyrien Skies again: it returns a new vector and leaves the caller's vector untouched. The row for that method in the table above describes the earlier releases.

---

### valkyrien_entity_handlers

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-VSEntityManager.js` · **Patched:** `VSEntityManager.getDefaultHandler(Entity)`

**What upstream did.** Looked the per-entity-type handler up through a Guava cache with a five-minute access expiry. Every read allocated an access-queue node and a loader lambda, and periodically took a lock, to re-derive a value that depends only on the entity's type and class.

**What the patch does.** A lock-free map keyed on the same inputs. The same handler VS created is returned; only the periodic re-derivation (which yields the same value) is gone.

**Measured.** 73–82 → 16–33 ns and 48 → 0 B (focused); 135 → 42 ns (full pack); client 23 → 10 ns. Every creatable entity type (136 focused, 2,682 in the full pack) matched an uncached reference, plus 160,000 concurrent lookups.

---

### valkyrien_backoff_nan

**Kind:** **fix** · **Script (1.0.19 and earlier):** `furious15-valkyrien-EntityDragger.js` · **Patched:** `EntityDragger.backOff(Vec3, Ship, Player, Level)`

**What was wrong.** When the computed back-off movement at a ship edge was exactly zero, `backOff` normalised the zero vector and produced `(NaN, NaN, NaN)` motion.

**What the patch does.** An exactly-zero final vector stays zero; non-zero vectors are normalised exactly as before. Reproduced and verified with a real server ship and a Forge fake player in both the focused stack and the full pack. This covers the demonstrated normalisation defect, not every possible source of invalid physics data.

---

### valkyrien_entity_ship_collision

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-EntityShipCollisionUtils.js` · **Helpers:** `AcVsHotPaths`, `AcVsSweep2`, `AcVsSweep6`, `AcVsSweep7`, `bons.pure.valkyrien.ChunkSetGate`
**Patched:** `isCollidingWithUnloadedShips`, `adjustEntityMovementForShipCollisions`, `getShipPolygonsCollidingWithEntity` — the three checks VS runs on **every entity move** while any ship exists.
**Mixin (since 1.0.20):** [`EntityShipCollisionUtilsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrienskies_mod/EntityShipCollisionUtilsMixin.java)

**What changed, by sweep.**

- *Sweep 1:* with no ships in the live collection, `isCollidingWithUnloadedShips` returns `false` right after the existing client-synchronisation guard instead of building a stream pipeline (88.0 → 22.2 ns, 400 → 0 B).
- *Sweep 2:* before looking up ship blocks, VS built a complete temporary polygon (eight corner vectors, normals, lists) only to ask for its enclosing box. The patch computes that box with one scratch corner vector, keeping the exact corner order, transform calls and min/max operations (20,000 transformed boxes match exactly; isolated 135.1 → 40.5 ns, 736 → 64 B). The query box is converted to Minecraft's box type once and the voxel-box callback is created once per candidate ship instead of once per voxel shape.
- *Sweep 6:* the unloaded-ship stream pipeline becomes a plain loop with four reused boxes (1,361 → 948 ns, 1,124 → 69 B); movement collision returns the same `movement` object unchanged, before allocating anything, when no loaded ship is in the exact query box (216 → 134 ns, 312 → 0 B; same-JVM −32 % focused / −59 % full pack).
- *Sweep 7:* each ship's chunk-set bounds are cached behind the modification counter added by [`valkyrien_chunk_set_version`](#valkyrien_chunk_set_version), and the transformed box is reused while the chunk box and the matrix values are bit-identical. The check no longer gets more expensive as ships grow.

**Measured (sweep 7, 1.2.0 → 1.3.0):** collision check with ships as built **1,102 → 339 ns** (full pack; 1,274 → 290 ns side by side); after two ships grew ten chunks each **1,422 → 250 ns**; same-JVM A/B −74 % and −75 %. In the full-pack JFR the chunk-set walk disappeared from the profile and the box transform fell from 0.52 % to 0.16 % of the server thread. Allocation unchanged at 44–55 B per call.

**What stays the same.** Same ships, same order, same library calls in the same order, same first failure; the same `movement` identity when no polygons are found. About 43,000 entity checks and 22,000 edge checks per full run against the upstream stream oracle, 1,600 bit-for-bit cached-box comparisons, and 180 armour-stand probes on the client.

**Interaction.** The cached-bounds path is called through `ChunkSetGate`, so it is only used when `valkyrien_chunk_set_version` is also enabled; with the counter switched off, this check silently uses the sweep-6 exact path.

---

### valkyrien_chunk_set_version

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-ShipActiveChunksSet.js` · **Patched:** `ShipActiveChunksSet.add(int,int)` and `remove(int,int)`

**What the patch does.** Adds a `transient` modification counter to a ship's active-chunk set, bumped by its only two mutators. A scan of all 975 JARs in both reference instances shows the underlying set is only ever created fresh and never shared, so every change moves the counter. Because VS's Jackson mappers auto-detect every non-transient field, the counter is `transient`; the fixtures check all five mappers and scan the saved world (ship data holds `chunkClaimSet` and no new field). On its own this changes nothing observable; it exists so [`valkyrien_entity_ship_collision`](#valkyrien_entity_ship_collision) can reuse ship bounds. Switching it off makes the collision check fall back to its previous exact path.

---

### valkyrien_render_interpolation

**Kind:** optimization · **Side:** CLIENT · **Script (1.0.19 and earlier):** `furious15-valkyrien-MixinGameRenderer.js` · **Patched:** VS's `MixinGameRenderer.preRender`

**What upstream did.** Before every frame VS walks every entity to interpolate ship-mounted positions. For each one it went through the Guava handler cache (see `valkyrien_entity_handlers`) and its `isDraggable` check; in the client profiles this chain was 0.18–0.37 % of the render thread, 89 % of it the cache lookup.

**What the patch does.** Skips entities that have no vehicle and never stood on a ship: for those, VS's own loop body finds no mounted ship and no drag and does nothing. Riders and ship-standing entities take the original path.

**Measured.** On a 552-mod client with about 490 entities including 20 riders and the player standing on a ship: VS's real `preRender` + `postRender` **18.2 → 9.5 µs per frame**, 6.9 KB → 1.4 KB allocated per frame; `isDraggable` 83–86 → 40 ns. Across 94,044 per-entity checks the skip never dropped an entity the original code would have changed, and the player on the ship was never skipped. This is about 0.2–0.3 % of frame time; it is not an FPS jump.

---

### valkyrien_entity_base_tick

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-MixinEntity.js` · **Patched:** VS's `MixinEntity.onBaseTick` and `afterCheckInside`

**What upstream did.** Every entity performed sealed-area (air-pocket) work on every base tick even with connectivity disabled, and the inside-block hook built temporary data even when there was nothing to check.

**What the patch does.** With connectivity disabled or no ships in the level, the sealed-area hook returns early and clears the sealed-area flag and remembered position; the inside-block hook skips the empty work. Config changes are observed on the next call.

**Measured (sweep 1).** Sealed-area handler with connectivity disabled 25.4 → 9.6 ns; enabled but no ships 20.4 → 10.3 ns; inside-block handler 11.8 → 9.7 ns; moving entity around a loaded ship with connectivity disabled 68.5 → 20.3 ns and 325 → 131 B.

---

### valkyrien_standing_probe

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-entity_collision_MixinEntity.js` · **Patched:** `getPosStandingOnFromShips(Vector3dc)` (behind `getOnPos` and block-below probes)

**What the patch does.** Returns `null` before allocating when no ship is near the probe point; VS's loop over an empty result returned `null` anyway. Verified against a transcription of the original.

**Measured (sweep 6).** 184 → 118 ns and 120 → 52 B in the focused server; the full-pack pair was within noise on wall time (119 → 116 ns) with 128 → 49 B; same-JVM A/B −60 % focused / −18 % full pack. One unpaired client run measured 114 → 167 ns, which is not confirmed as real and is negligible at this call rate.

---

### valkyrien_entity_unloads

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-MixinPersistentEntitySectionManager.js` · **Patched:** VS's `replaceProcessUnloads`

**What the patch does.** VS replaces vanilla's entity-section unload processing to keep shipyard entities alive. The replacement now does its shipyard work only when it can matter (empty work is skipped), retaining the cancellation semantics of the replaced method. Native Mixin application, server start-up, ticks and shutdown were exercised.

---

### valkyrien_weather_occlusion

**Kind:** **fix** · **Script (1.0.19 and earlier):** `furious15-valkyrien-world_weather_MixinServerLevel.js` · **Patched:** the `occlude` and `useBiomeAtWorldPos` wrap-operations of VS's world_weather `MixinServerLevel`

**What was wrong.** For every ship chunk, one tick in sixteen, VS checks whether the ship's surface is under world terrain. When it is (true for every empty column of a ship chunk), VS returns a "below the world" marker, then **pushes that marker through the ship's shipyard-to-world transform**. The result is a point about 28 million blocks away whose chunk is never loaded, so Minecraft sampled the full climate noise there for a biome nobody uses: about 100 µs per sample on the full pack, 4.25 % of the server thread in the six-ship JFR profile — VS's single largest cost.

**What the patch does.** The "occluded" marker reads its biome inside the ticking chunk (about 2 µs). This is *not* the same value, but the same effect: below the world `shouldFreeze` is skipped, `shouldSnow` is false and precipitation only reaches `VOID_AIR`'s empty handler. The fixture asserts each premise at runtime (Forge's `isAreaLoaded` is false below the world; the block there is `VOID_AIR` whose `handlePrecipitation` is `Block`'s empty method; `shouldSnow` is false for both biomes), and the pack's Mixin index was checked for any mod that reads the value (none).

**Measured.** world_weather `useBiomeAtWorldPos` 4.25 % → 0.00 % of server-thread samples; a ship-chunk tick **6,211 → 1,554 ns (−75 %)** on the real biome source. The focused fixture world uses a fixed biome, so the fix only shows on real terrain.

---

### valkyrien_spawn_distance

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-MixinChunkMap.js` · **Patched:** the `onHasPlayersNearby` and `onEuclideanDistanceSquared` wrappers of VS's `MixinChunkMap`

**What the patch does.** For mob-spawn distance checks on chunks no ship manages, passes the chunk itself instead of converting its middle block to world space and back (without a ship that round trip is the identity). Ship chunks keep the original path, and the next wrapper in the Mixin chain is still called.

**Measured (sweep 5).** 21–67 → 16–36 ns per chunk per player with allocations 64–136 → 0–48 B (focused); 38–79 → 26–41 ns (full pack). 100,027 positions including far coordinates and 12 ship chunks gave identical results across all runs.

---

### valkyrien_chunk_bookkeeping

**Kind:** optimization · **Script (1.0.19 and earlier):** `furious15-valkyrien-MixinServerLevel.js` · **Helper:** `AcVsKnownChunks` · **Patched:** the constructor and `postTick` of VS's server `MixinServerLevel`

**What upstream did.** Every tick, per dimension, VS's end-of-tick handler walked **every loaded chunk holder** (including border chunks VS never loads) and looked each one up in a `HashMap<ChunkPos>` to find chunks newly available to the physics world. In both reference server profiles this was about 3 % of the server thread's busy time, 61 % of it `HashMap.containsKey` on `ChunkPos`.

**What the patch does.** Finds newly loadable chunks by iterating the distance manager's **ticket keys** (VS only loads chunks that have a direct ticket, so the original scan could only ever select ticketed holders), keeps the known-chunk set in a primitive `long` map keyed by `ChunkPos.toLong()` (a one-to-one key), and memoises the inputs of the terrain conversion it schedules. The unload countdown logic is unchanged.

**Measured (sweep 5).** `postTick` handler per call: **364–385 → 48–51 µs (−87 %)** at 1,643 tickets / 10,097 holders in the focused server; **329 → 21 µs (−94 %)** at 674–711 tickets / 8.1–8.2 k holders in the full pack. The saving grows with loaded chunks (more players, pregeneration, Distant Horizons).

**What stays the same.** An independent transcription of the original algorithm ran beside the real one after every Overworld tick and had to equal the known-chunk set and unload counters exactly: **0 mismatches in all six server runs** (about 2,500 loads, 890 unloads, region tickets, expiring tickets, re-ticketing during unload countdowns, ship chunks); 3,301–5,064 steps per run in later sweeps.

---

### valkyrien_sculk_vibrations

**Kind:** **fix** · **Scripts (1.0.19 and earlier):** `furious15-valkyrien-retired.js` (target: VS's `MixinVibrationSystemTicker`) and `furious15-valkyrien-sculk.js` (target: vanilla `VibrationSystem$Ticker`); one shared switch

**What was wrong.** VS ships a Mixin into Minecraft's `VibrationSystem$Ticker` *interface* so that sculk sensors receive world-space coordinates for vibrations that originate on ships. Forge 1.20.1's Mixin 0.8.5 rejects it with `InvalidInterfaceMixinException`, so the three intended transformations (`destWorldPos`, `destSourcePos`, `destReloadSourcePos`) never applied.

**What the patch does.** Retires the rejected Mixin's three handlers and applies the same three redirections directly to the vanilla ticker at the intended call sites, supplying world-space event coordinates and calling the ticker's actual private receive method. Empty and non-ship position sources retain their identity.

**Scope.** This restores the receiver/ticker transformations VS intended. It is not a claim that every moving-sculk particle or sensor interaction has been solved.

---

### valkyrien_packets_server_thread

**Since:** 1.0.40 · **Target:** Valkyrien Skies 2.4.11 · **Side:** BOTH (acts on the server, incl. the integrated server) · **Kind:** fix

**Mixin:** [`VSForgeNetworkingServerThreadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrienskies_mod/VSForgeNetworkingServerThreadMixin.java)

**Valkyrien Skies' player packets run on the server thread.** Valkyrien Skies 2.4.x handles every packet a player's client sends it on the network thread, and its standing-on-a-ship packet moves that player there. That races the server thread's entity bookkeeping: rare server crashes ("Exception ticking world" while counting mobs) and kicks ("Ticking player"), always with a player on or beside a ship. The switch copies those packets and runs Valkyrien Skies' own handler on the server thread, in order with the player's other packets; a packet from a player who has left, or one that arrives while the server stops, is dropped like Minecraft's own. Packets to clients are unchanged. A player walking on a moving deck is shown about 0.1 block further behind by others (one tick, like vanilla move packets). One log line at the first packet.

**Measured:** a two-player ship session on a dedicated server: 1,356 player moves on the network thread with 1.0.39, none with 1.0.40 (1,359 packets queued, none dropped or failed).

**Fixed in 1.0.49.** An `Error` thrown by a Valkyrien Skies packet handler stopped the server, since vanilla's task loop catches exceptions only. It is now caught like an exception; out-of-memory and similar virtual machine errors still pass.

---

### valkyrien_client_ship_chunk_unload

**Since:** 1.0.46 · **Target:** Valkyrien Skies 2.4.11 · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`ClientShipChunkUnloadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrien_client_chunks/ClientShipChunkUnloadMixin.java), [`LevelTickerListsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrien_client_chunks/LevelTickerListsAccessor.java)

**Unload the block entities of ship chunks the client drops (Valkyrien Skies).** Valkyrien Skies keeps ship chunks in its own table on the client and, when the server tells the client to forget one (the player moved away) or a ship is unloaded, it takes the chunk out of that table without unloading its block entities, as Minecraft does for every other chunk. Their tickers stay in the level and keep ticking every client tick, and they keep the old chunk in memory. When the ship comes back, its chunks arrive again as new chunks with new block entities: after the ship has left and returned N times, every ticking block entity on it (chests, beacons, Create machines, Mekanism machines...) ticks N + 1 times per tick on the client. Now the chunk Valkyrien Skies has just taken out of its table gets Minecraft's own clearAllBlockEntities, the block-entity part of a normal chunk unload (Valkyrien Skies' own version of that method is what runs). Nothing else about ship chunks changes.

**Idea:** Valkyrien Skies PR #1407 / issue #1403 (1.20.1/main, unreleased), idea text only

**Measured:** client rig with a player-built ship, 4 leave/return cycles: without the switch every block entity on the ship ticked 5 times per client tick after the 4th return (845 tickers for the ship's 169) and the old chunks stayed in memory; with it 1 time (169 tickers), none while the ship is away, the old chunks collected

---

### valkyrien_client_chunk_drop

**Since:** 1.0.46 · **Target:** Valkyrien Skies 2.4.11 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`ClientChunkDropMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrien_client_chunks/ClientChunkDropMixin.java)

**Let the client unload the world chunks the server forgets (Valkyrien Skies).** Valkyrien Skies cancels the client's chunk unload for every chunk, not only for its ship chunks. A world chunk the server stops sending (the player moved on) therefore stays loaded on the client: mods that track chunks get no client ChunkEvent.Unload, its block entities keep ticking every client tick, and the chunk stays in memory until a later chunk happens to take its place. Now Valkyrien Skies' cancel is made only for ship chunks (its own isChunkInShipyard test); every other chunk is unloaded by Minecraft's own code, exactly as without Valkyrien Skies. Ship chunks keep Valkyrien Skies' handling (and valkyrien_client_ship_chunk_unload).

**Idea:** ours (found while measuring valkyrien_client_ship_chunk_unload)

**Measured:** client rig, 12 one-chunk steps away from a player-built ship and back: without the switch the client kept the chunks the server forgot on the way (153 more held after the walk, 114 more live block-entity tickers, 0 client chunk unload events); with it they were unloaded (433 chunk unload events, none held), the area reloaded on the way back and the ship loaded and rendered as before

---

### valkyrien_entity_unload_snapshot

**Since:** 1.0.49 · **Target:** Valkyrien Skies 2.4.11 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`ValkyrienUnloadSnapshotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_unload_safety/ValkyrienUnloadSnapshotMixin.java)

**Valkyrien Skies' entity unloading survives chunk changes during it.** Valkyrien Skies replaces the server's entity unload walk with its own loop over the same list, with the same problem: a mod that changes chunks while entities unload breaks the loop, Valkyrien Skies prints the error and skips the whole unload round, again and again. Its loop now runs with the waiting changes of the switch above (the same chunks, the same order, the same error handling). Fix: no more printed unload errors and skipped unload rounds in that situation; nothing else changes.

**Idea:** Collections Of Optimizations (vanilla.snapshotEntityUnloads), idea text only

**Measured:** offline on the real classes with Valkyrien Skies 2.4.11's own loop (Ryzen 9 3900X): 40 worlds of 576 chunks without such a mod: the same unloads as without the switch; 200 worlds with a mod that shows and hides chunks while entities unload: without the switch Valkyrien Skies printed the error and gave up the round in 110 of them and 191 left chunks loaded that had to unload; with it all 200 ended as intended.

---

### valkyrien_block_registration_lazy_cache

**Since:** 1.0.50 · **Target:** Valkyrien Skies 2.4.11 (with ModernFix's lazy block-state cache) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BlockBehaviourPropertiesAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrien_block_registration/BlockBehaviourPropertiesAccessor.java), [`PropertiesSolidAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrien_block_registration/PropertiesSolidAccessor.java), [`RegisterAllBlockStatesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/valkyrien_block_registration/RegisterAllBlockStatesMixin.java)

**Valkyrien Skies: block registration leaves ModernFix's block-state caches unbuilt.** At every world start Valkyrien Skies registers every block state of the game and asks each one whether it is solid and for its collision shape. With ModernFix those two questions are the first reads of a state's cache, so they build the whole cache of every state in the pack (occlusion shapes, face tests, light values), which ModernFix would otherwise build only for the states the game really uses. With the switch the two answers are computed the way the cache build computes them: the collision shape is asked of the block with the same arguments, under ModernFix's own lock and build flag, so a block whose shape looks at another state sees what it would see inside the build. The cache itself stays unbuilt. A state whose cache exists, a state whose cache build would fail, a game without ModernFix or with another ModernFix build run the original calls. Valkyrien Skies gets the same two answers for every state. Exact variant: the cache of a block state that nothing else asks for is not built at world start; ModernFix builds it, as it does for every state, at the first other read.

**Idea:** ours

**Measured:** starting a new world on the dedicated server, two runs per setting on an otherwise idle Core Ultra 9 285K (24 cores, 64 GB): the server's own start time 16.0 s with the switch and 23.5 s without, launch to ready 103.0 s instead of 112.3 s. 1,132,213 isSolid answers and 228,488 collision shapes were given without building a cache; a run that compared every answer with the built cache found 0 differences in 2,131,559, and the digest of all answers equals that of a run with the helper passing through.

**Fixed in 1.1.0.** Blocks with an offset function get the cache test again, so a broken block reports its error at world start, as without this control.

---

## Known upstream behaviour that is *not* changed

The September 2026 bug review confirmed several VS 2.4.11 defects that this mod leaves alone because a safe fix needs a physical-movement oracle that does not exist yet: ship dragging can move an entity into solid terrain (`EntityDragger.dragEntitiesWithShips` sets the position without resolving world collision); a scale change combined with pitch can produce a NaN yaw and cancel otherwise valid dragging; the solver's upper foot slice has inverted bounds; and transformed polygon bounds include shipyard coordinates. Also deliberately unchanged: VS core's physics pipeline and phase validator, the per-entity drag loop, the single-worker terrain-baking pool, `MixinPOIManager`, and the physics-thread settings. VS itself (upstream 2.4.11) and every addon JAR are untouched by this mod.
