# Distant Horizons and Ryoamic Lights

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 82-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Nine controls: seven in **Distant Horizons 3.3.2** and two in **Ryoamic Lights 0.2.3+mc1.20.1**. These include the 1.0.25 C2ME direct-read integration and 1.0.26 ignored-dimension key cache. Content-mod fixes for work inside DH generation regions are documented under [[Structures and world generation]].

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`distanthorizons_c2me_direct_reads`](#distanthorizons_c2me_direct_reads) | Distant Horizons 3.3.2 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.25 | opt |
| [`distanthorizons_cloud_pass_invariants`](#distanthorizons_cloud_pass_invariants) | Distant Horizons 3.3.2 | CLIENT | 1.0.23 | opt |
| [`distanthorizons_cloud_scalars`](#distanthorizons_cloud_scalars) | Distant Horizons 3.3.2 | BOTH | 1.0.4 | opt |
| [`distanthorizons_ignored_dimension_match`](#distanthorizons_ignored_dimension_match) | Distant Horizons 3.3.2 | BOTH | 1.0.6 | opt |
| [`distanthorizons_render_param_inverse_reuse`](#distanthorizons_render_param_inverse_reuse) | Distant Horizons 3.3.2 | CLIENT | 1.0.21 | opt |
| [`distanthorizons_rough_surface_xz_cache`](#distanthorizons_rough_surface_xz_cache) | Distant Horizons 3.3.2 | BOTH | 1.0.23 | opt |
| [`distanthorizons_update_queue_wait`](#distanthorizons_update_queue_wait) | Distant Horizons 3.3.2 | BOTH | 1.0.26 | opt |
| [`ryoamiclights_block_entity_lock_skip`](#ryoamiclights_block_entity_lock_skip) | Ryoamic Lights 0.2.3+mc1.20.1 | CLIENT | 1.0.21 | opt |
| [`ryoamiclights_chunk_iteration`](#ryoamiclights_chunk_iteration) | Ryoamic Lights 0.2.3+mc1.20.1 | CLIENT | 1.0.3 | opt |

---

### distanthorizons_cloud_scalars

**Since:** 1.0.4 · **Script (1.0.19 and earlier):** `furious4-CloudRenderHandler.js`
**Patched:** `com.seibel.distanthorizons.core.render.renderer.CloudRenderHandler.shouldCloudBeCulled`
**Mixins (since 1.0.20):** [`CloudParamsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/CloudParamsAccessor.java), [`CloudRenderHandlerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/CloudRenderHandlerMixin.java)

**What upstream did.** Distant Horizons' cloud culling built private temporary vectors for each cloud-corner test.

**What the patch does.** Performs the same operations on scalar locals through two private helpers, keeping the original arithmetic, the camera and look callbacks, the subclass callbacks, normalisation, the distance and visibility thresholds, corner order and the near-cloud exemption.

**What stays the same.** Every culling decision. The class is client rendering code; a dedicated server never loads it, which is why the switch is listed as BOTH without any server effect.

**Measured.** Warmed cloud-cull 38.92 → 37.41 ns (−3.9 %, 24 B both); cold (interpreted) **906.65 → 470.17 ns (−48.1 %) and 480 → 64 B**. Warmed HotSpot already removes most of these temporaries, so the gain is mainly on the cold path (the first frames after a shader or renderer reload).

---

### distanthorizons_ignored_dimension_match

**Since:** 1.0.6 · **Script (1.0.19 and earlier):** `furious6-IgnoredDimensionCsvHandler.js`
**Patched:** `com.seibel.distanthorizons.core.config.eventHandlers.IgnoredDimensionCsvHandler.dimensionNameShouldBeIgnored`
**Mixin (since 1.0.20):** [`IgnoredDimensionCsvHandlerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/IgnoredDimensionCsvHandlerMixin.java)

**What upstream did.** Every ignored-dimension check copied the part of the dimension name after the first `@` into a new `String` before comparing it with each configured entry.

**What the patch does.** Compares the suffix in place with an exact-length, case-insensitive `regionMatches`.

**What stays the same.** Null and empty lists, immediate configuration updates, and the render-cancellation and fog/fade callbacks that consume the answer; the configured ignored dimensions are untouched.

**Measured.** Prefixed ignored-dimension hit 27.99 → 21.15 ns and non-match 23.30 → 10.80 ns; **72 → 0 B per check**.

---

### ryoamiclights_chunk_iteration

**Since:** 1.0.3 · **Side:** CLIENT · **Scripts (1.0.19 and earlier):** `furious3-BlockEntityMixin.js`, `furious3-EntityMixin.js`
**Patched:** `org.thinkingstudio.ryoamiclights.mixin.lightsource.BlockEntityMixin` and `EntityMixin` (`scheduleTrackedChunksRebuild`)
**Mixins (since 1.0.20):** [`EntityChunkRebuildMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ryoamiclights/EntityChunkRebuildMixin.java), [`BlockEntityChunkRebuildMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ryoamiclights/BlockEntityChunkRebuildMixin.java)

**What upstream did.** Ryoamic Lights (dynamic lighting) tracks the chunks a light source touched in a `LongOpenHashSet` and, on every rebuild, iterated it through the **boxing** iterator, allocating a `Long` for every chunk position.

**What the patch does.** Calls `LongIterator.nextLong()` instead. The world lookup, source membership check, locks, brightness calculation, update interval and rebuild order are unchanged.

**What stays the same.** Every rebuild request in the original order, including tracked-set mutations and world guards.

**Measured.** Block-entity loop **40.3 → 30.5 ns (−24.3 %)**; the entity loop was neutral. A warmed JIT already removes the boxing in some runs (48 → 0 B in one repeat); the interpreter-only loop measured 232 → 40 B for eight chunks. Kept because it is exact and never slower.

---

### distanthorizons_render_param_inverse_reuse

**Since:** 1.0.21 · **Side:** CLIENT · **Mixin:** [`RenderParamInverseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/RenderParamInverseMixin.java) · **Helper:** [`bons.furious.patch.distanthorizons.MatrixMemo`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/distanthorizons/MatrixMemo.java)
**Patched:** `com.seibel.distanthorizons.api.methods.events.sharedParameterObjects.DhApiRenderParam.update` (the ten-argument form)

**What upstream did.** For every LOD buffer it draws, Distant Horizons updates one shared `DhApiBeforeBufferRenderEvent` parameter object. Each update inverts two 4×4 matrices and multiplies two more, although the inputs are the same for every buffer of a render pass.

**What the patch does.** Redirects the two `invert()` calls and the `multiply()` call inside `update` into a small memo per parameter object that remembers the last inputs (exact float bits) and result of each operation, and copies the result when the inputs are identical. `invert` and `multiply` are deterministic, so every field of the parameter object gets exactly the value the original update computes, including Distant Horizons' own result for singular matrices.

**What stays the same.** Every field of the parameter object, the order of the event listeners and what they see. Randomized inputs with singular, NaN, infinite and negative-zero matrices, parents changed between buffers and listeners writing into the output matrices gave bit-identical fields. One thing worth knowing: for the same inputs, a NaN produced by JIT-compiled code can carry a different payload than one from the interpreter; that is the JVM, not the patch, and both are NaN.

**Measured.** 76 → 51 ns per buffer update on the transformed class in a plain JVM (−33 %); the review model measured 83 → 38 ns. In two client profiles the inversions were 0.47 % / 0.46 % of the render thread. In the 1.0.21 client run, 9,146 of 338,378 live buffer-render events were sampled and compared with a recomputation: all identical.

---

### ryoamiclights_block_entity_lock_skip

**Since:** 1.0.21 · **Side:** CLIENT · **Mixin:** [`BlockEntityLockSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ryoamiclights/BlockEntityLockSkipMixin.java) · **Helper:** [`bons.furious.patch.ryoamiclights.IdentityEquality`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/ryoamiclights/IdentityEquality.java)
**Patched:** `org.thinkingstudio.ryoamiclights.RyoamicLights.addLightSource` and `containsLightSource`

**What upstream did.** With block-entity light sources enabled, every ticking block entity asks `containsLightSource` twice per client tick, and each call takes and releases the global read lock to look in the light-source set.

**What the patch does.** `addLightSource`, the only way into that set, sets a sticky flag before its write lock whenever a block entity is about to be added. While the flag is clear, `containsLightSource` answers `false` for a block entity whose class keeps `Object`'s `equals` and `hashCode` (checked once per class through `MethodHandles`) without taking the lock. The world check still runs first; entities, block entities with their own equality, and everything after the first block-entity light source keep the original locked lookup. Both method bodies are otherwise Ryoamic Lights' own (MIT).

**What stays the same.** Every answer: 2,000 randomized add/remove traces, including a block-entity class with an unusual `equals`, agreed with the original, and in the 1.0.21 client run all 376 loaded block entities gave the same answer as a locked lookup of the set.

**Measured.** 6.3 → 3.0 ns per uncontended check, two per block-entity tick. In two client profiles the check was 0.31 % / 0.25 % of the render thread, almost all of it from block-entity ticks.

---

### distanthorizons_rough_surface_xz_cache

**Since:** 1.0.23 · **Side:** BOTH (the client's generator plan uses this generator; a dedicated server's chunks-only plan does not) · **Mixin:** [`RoughSurfaceDensityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/RoughSurfaceDensityMixin.java) · **Helpers:** [`bons.furious.patch.distanthorizons.RoughSurfaceDensity`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/distanthorizons/RoughSurfaceDensity.java), [`bons.pure.terrain.XzCache`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/terrain/XzCache.java)
**Patched:** DH's `DhRoughSurfaceGenerator$GenParams` constructor (the density field is replaced with our cached copy) and `isNoiseSolidAtBlockPos`

**What upstream did.** DH's rough-surface generator finds each LOD column's surface with about 35 density probes at different heights, and each probe evaluates the whole terrain density, including the parts that depend only on x and z (continents, erosion, ridges and the splines over them).

**What the patch does.** When DH prepares a level, the density is copied once with a per-thread cache on every part that reads only x and z: the same value at the same x and z, without recomputing it at each height. The copy is only used when the density contains only vanilla function types (Tectonic's reviewed `Invert` counts as vanilla; see `DensityAudit`) and when 256 probes of the copy and the original returned the same bits; otherwise DH keeps the original and logs why.

**What stays the same.** The densities: 21,000 in-game densities bit-identical; DH's own surface search is unchanged.

**Measured.** In game the overworld density (Tectonic terrain) keeps 36,205 two-dimensional parts cached; 494 µs instead of 3,351 µs per LOD column. The Nether caches 304 parts, other dimensions 18-3,972. DH world generation spent 82 % of its time in these probes in review 8.

---

### distanthorizons_cloud_pass_invariants

**Since:** 1.0.23 · **Side:** CLIENT · **Mixins:** [`CloudPassInvariantsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/CloudPassInvariantsMixin.java), [`GenericRenderPassMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/GenericRenderPassMixin.java) · **Helper:** [`bons.furious.patch.distanthorizons.CloudPass`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/distanthorizons/CloudPass.java)
**Patched:** DH's `CloudRenderHandler.preRender` (two lookups redirected), marked per pass in `GlGenericObjectRenderer.render`; `ClientLevelWrapper.getCloudColor` fingerprinted

**What upstream did.** DH draws its clouds as 363 box groups, and every group's per-frame preparation asked for the client level wrapper (a synchronized map lookup) and computed the cloud colour as a new `Color`.

**What the patch does.** Both answers are the same for every group of a frame, so within one generic-object render pass the first answers are reused for the other groups (the same immutable `Color` object for all of them). Outside that pass, or for another level or partial tick, every call goes through to DH's own lookups.

**What stays the same.** The wrapper and the colour: 2,000 passes × 363 groups identical offline; in game the remembered wrapper and colour were used in every one of 1,994 passes.

**Measured.** The two lookups were 2.7-3.3 % of the render thread and 5.6 MB/s of allocation in review 8.


---

### distanthorizons_c2me_direct_reads

**Since:** 1.0.25 · **Target:** Distant Horizons 3.3.2 with C2ME 0.2.0+alpha.12 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`DistantHorizonsDirectReadsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/c2me_compat/DistantHorizonsDirectReadsMixin.java)

For its distant terrain, Distant Horizons reads chunks that are already saved, normally itself, on its own worker threads. Whenever C2ME is installed it switches every level ("C2ME detected" in the log) to queueing those reads on Minecraft's single chunk IO thread, and the chunk parsing that follows then runs on that thread too, in the same queue as the game's own chunk loads and saves. The reason is C2ME's replacement chunk IO; c2me.toml in this pack switches that off, and C2ME's async chunk IO and reduced-allocation serializer as well. While those three C2ME modules are off (read from C2ME's own enabled flags), Distant Horizons keeps its direct reads, exactly as without C2ME. Nothing changes when any of them is on, when another C2ME version is installed, or when C2ME is not installed.

**Measured:** in a client copy of a saved world (C2ME installed as here), all 625 saved chunks around the player read on Distant Horizons' direct path were identical to Minecraft's IO-thread reads; on 8 threads they took 48-165 ms against 236-455 ms queued on the IO thread (warm files, 5 runs), and Distant Horizons' chunk parsing no longer runs on that thread, which the game's own chunk loads and saves share.


---

### distanthorizons_update_queue_wait

**Since:** 1.0.26 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`UpdateQueueWaitMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/UpdateQueueWaitMixin.java)

Distant Horizons holds every chunk update back for 250 ms. Its update-queue thread only slept when both of its queues were empty, so while the closest update was still inside that window the thread popped it, put it back and went straight round again: busy work on a full core for as long as updates were waiting (during loading, pregeneration and after every burst of block changes). A round that does no work now parks the thread for about a millisecond. Same updates, same order, same LOD data; a due update leaves the queue at most about a millisecond (plus the OS timer tick) later, against the 250 ms DH waits anyway.

**Measured:** offline on Distant Horizons' own queue and loop thread, 600 updates left in the same order, each exactly once; while they waited out the debounce the queue thread used 203 ms of CPU, now less than one 16 ms timer tick, and a due update left 1.9 ms (mean) instead of 3.9 ms after its debounce. In game, with the switch alternating every 2 s while the world loaded and the player travelled, the queue thread used 0-2% of a core instead of 10-12% (two runs).
