# Embeddium and ImmediatelyFast

Seven client-side controls inside two optimization mods: five for **Embeddium 0.3.31+mc1.20.1** (chunk-mesh upload bookkeeping and vertex serializer lookups) and two for **ImmediatelyFast 1.5.5** (layer ordering, and a known-safe core shader that keeps HUD batching on). "Even the optimizer has more to give": these paths still built stream pipelines, temporary lists and substrings on every region upload or layer sort in the tested pack. The changes remove that scaffolding; they do not change which meshes upload, when they become visible, or how draw commands are issued.

| Key | Patched | Since | Result |
|---|---|---|---|
| [`embeddium_upload_classification`](#embeddium_upload_classification) | `RenderRegionManager.uploadMeshes` | 1.0.12 | −59.2 % with 8 outputs |
| [`embeddium_lazy_completed_jobs`](#embeddium_lazy_completed_jobs) | `RenderSectionManager.uploadChunks` collector | 1.0.12 | 32 → 0 B per idle frame |
| [`embeddium_pending_upload_sum`](#embeddium_pending_upload_sum) | `GlBufferArena.upload` | 1.0.12 | −58.3 % on the growth path |
| [`embeddium_direct_upload_preparation`](#embeddium_direct_upload_preparation) | `RenderRegionManager` private upload routes → `GlBufferArena` | 1.0.14 | −55.5 % preparing an empty index upload |
| [`embeddium_serializer_lookup_snapshot`](#embeddium_serializer_lookup_snapshot) | `VertexSerializerRegistryImpl.find` | 1.0.21 | −26 % per warm lookup, no read lock |
| [`immediatelyfast_offset_layer_prefixes`](#immediatelyfast_offset_layer_prefixes) | `BatchableBufferSource.getLayerOrder` | 1.0.14 | −46.4 % horse, −30.0 % villager |
| [`immediatelyfast_known_core_shaders`](#immediatelyfast_known_core_shaders) | `MixinGameRenderer.checkForCoreShaderModifications` | 1.0.22 | HUD batching stays on with Call of Yucutan |

All are **CLIENT** only. The switches fingerprint the exact 0.3.31 / 1.5.5 methods; other builds are skipped with one `WARN`. Embedded Block Entities, Oculus and Valkyrien Skies also modify `RenderSectionManager`; their call sites are preserved and the native transformed class was audited.

---

### embeddium_upload_classification

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-classification.js`
**Patched:** `me.jellysquid.mods.sodium.client.render.chunk.region.RenderRegionManager.uploadMeshes`
**Mixin (since 1.0.20):** [`RenderRegionManagerClassifyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium/RenderRegionManagerClassifyMixin.java)

**What upstream did.** For each region upload, Embeddium created one stream-filtered list of the outputs that need a full upload, performed those uploads, then created a second stream-filtered list of index-only resort uploads. Two stream pipelines per region, every frame that has finished chunk builds.

**What the patch does.** Collects each list directly with ordered loops. The two passes are deliberately kept **on opposite sides of the full-upload call**, because an output's classification flag is mutable and may change during the first pass; turning this into a single early partition would be wrong. The result lists keep the unmodifiable contract of `Stream.toList()`. The fast path is limited to ordinary `ChunkBuildOutput` instances; custom subclasses fall back to the original pipeline.

**What stays the same.** Region iteration, the private upload calls, the read-only list contract, element identity and order, and classification changes between the phases. Native tests covered full, index-only and mixed uploads, buffer growth, failure paths, custom outputs, and the EBE and Oculus integrations.

**Measured.** classification-0 87.04 → 6.99 ns (−92.0 %, 448 → 0 B); classification-8 **151.23 → 61.63 ns (−59.2 %, 504 → 160 B)**; classification-64 744.53 → 456.16 ns (−38.7 %, 1,032 → 768 B). These isolate the list processing, not GPU upload time.

---

### embeddium_lazy_completed_jobs

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-collector.js`
**Patched:** `me.jellysquid.mods.sodium.client.render.chunk.RenderSectionManager` (a new private lazy collector used by `uploadChunks`)
**Mixin (since 1.0.20):** [`RenderSectionManagerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium/RenderSectionManagerMixin.java)

**What upstream did.** `collectChunkBuildResults` allocated an `ArrayList` *before* polling its concurrent queue, and `uploadChunks` returned immediately when that list came back empty. On every frame with no completed chunk build, that is an allocation for nothing.

**What the patch does.** Adds a separate private lazy helper for `uploadChunks` only: it polls once first, uses an internal empty sentinel on a miss, and allocates the list only on the first result. The research had missed that `destroy` also calls the original collector; that method and the original collector/shutdown contract are left intact, and no public collection-returning API changes.

**What stays the same.** Exactly the same poll sequence, unwrap and exception order, upload processing and deletion. No separate queue-size or peek check, no new wait and no batch-size cap.

**Measured.** collector-idle 11.69 → 8.39 ns (−28.2 %, **32 → 0 B**). This is primarily an idle-allocation cleanup (12 ms inclusive in the reference profile).

---

### embeddium_pending_upload_sum

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-arena.js`
**Patched:** `me.jellysquid.mods.sodium.client.gl.arena.GlBufferArena.upload`
**Mixin (since 1.0.20):** [`GlBufferArenaPendingSumMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium/GlBufferArenaPendingSumMixin.java)

**What upstream did.** When the first upload attempt does not fit and the arena must grow, Embeddium built a second stream to sum the byte lengths of the remaining uploads.

**What the patch does.** Replaces only that sum with an ordered local `long` accumulator. The original `LinkedList`, the upload attempts, staging flushes, capacity policy, retry and final exception are untouched; signed `long` overflow, the division by stride and the final `int` cast are preserved.

**Measured.** arena-size-sum 187.37 → 78.06 ns (−58.3 %, 280 → 0 B). This runs only on the capacity-growth path, so the expected benefit in play is small.

---

### embeddium_direct_upload_preparation

**Since:** 1.0.14 · **Scripts (1.0.19 and earlier):** `furious14-arena.js` plus a coordinated extension of `furious10-classification.js`; each switch is checked separately and all on/off combinations were tested
**Patched:** the private mesh and resort upload routes of `RenderRegionManager`, feeding `GlBufferArena.upload`
**Mixins (since 1.0.20):** [`GlBufferArenaMappedUploadsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium/GlBufferArenaMappedUploadsMixin.java), [`RenderRegionManagerDirectUploadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium/RenderRegionManagerDirectUploadMixin.java)

**What upstream did.** To hand vertex and index uploads to the arena, Embeddium built stream pipelines over its own local `ArrayList`s (map, filter out null index buffers, collect) into a `LinkedList` inside the arena. There are three such owned routes: vertex uploads, mesh index uploads and resort index uploads.

**What the patch does.** Adds an internal list-based route that constructs the **same ordered `LinkedList`** directly. The existing public stream entry point stays for other callers.

**What stays the same.** When the arena buffer is captured, the separation between the vertex and index phases, omission of null indices, incremental removal of successful uploads, retry order, resize and staging-buffer flushes, and the bytes that reach the GPU (verified by readback after growth). This is separate from `embeddium_upload_classification` and `embeddium_pending_upload_sum`, which remain unchanged in behaviour.

**Measured.** Empty filtered index-upload preparation through the real arena/staging path **168.47 → 74.94 ns (−55.5 %, 400 → 88 B)**; non-empty GPU upload and resize behaviour were checked separately for correctness.

---

### immediatelyfast_offset_layer_prefixes

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** `furious14-substrings.js`
**Patched:** `net.raphimc.immediatelyfast.feature.core.BatchableBufferSource.getLayerOrder`
**Mixin (since 1.0.20):** [`BatchableBufferSourceLayerOrderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immediatelyfast/BatchableBufferSourceLayerOrderMixin.java)

**What upstream did.** When sorting horse and villager render layers, ImmediatelyFast stripped the common texture-path prefix with `substring`, then performed further prefix checks on the new string, allocating twice per comparison.

**What the patch does.** Replaces the suffix-string constructions with `String.startsWith(suffix, offset)` against the original path.

**What stays the same.** Every ordering branch, every special layer priority and the comparator behaviour. Tests included exact prefixes, truncated paths, matching and non-matching suffixes and Unicode paths.

**Measured.** Horse layer ordering **28.85 → 15.46 ns (−46.4 %, 64 → 0 B)**; villager layer ordering 39.82 → 27.88 ns (−30.0 %, 64 → 0 B). Sorting cost outside these branches is unaffected.

**Fixed in 1.0.20.** From 1.0.14 to 1.0.19 the patch left the third villager check (`profession_level/`) without its offset, so villager level badges got layer order 1 (the villager base layer) instead of ImmediatelyFast's 4 and were batched with the base layer. The mixin puts all three villager checks at the right offset; 49 texture-path cases, covering every horse and villager path shape, give the installed ImmediatelyFast order.

---

### embeddium_serializer_lookup_snapshot

**Since:** 1.0.21 · **Mixin:** [`SerializerLookupSnapshotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium/SerializerLookupSnapshotMixin.java)
**Patched:** `me.jellysquid.mods.sodium.client.render.vertex.serializers.VertexSerializerRegistryImpl.find`

**What upstream did.** Every copy between two vertex formats (text glyphs, entity cuboids, sprite expanders) looks up its serializer in a map guarded by a `StampedLock`, taking and releasing a read lock for each lookup.

**What the patch does.** Entries are only ever added to that map, never replaced or removed. A hit is now answered from an immutable copy of the map published through a volatile field; a miss runs the original locked lookup, which also refreshes the copy when the map has grown (Oculus writes its four serializers straight into the map, which the size check picks up). The method body is otherwise Embeddium's own (LGPL-3.0).

**What stays the same.** The serializer object returned: 400 randomized traces and a four-reader / one-writer stress test of 8 million lookups always returned the same object, and in the 1.0.21 client run every cached key and a missing key answered the same through the patch as through the locked map.

**Measured.** 7.6 → 5.7 ns per warm, uncontended lookup on the transformed class (−26 %; the review model measured 7.2 → 4.2 ns). In two client profiles the lookup was 0.17 % / 0.21 % of the render thread.

---

### immediatelyfast_known_core_shaders

**Since:** 1.0.22 · **Mixin:** [`KnownCoreShaderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immediatelyfast/KnownCoreShaderMixin.java) · **Helper:** [`bons.furious.patch.immediatelyfast.KnownCoreShaders`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/immediatelyfast/KnownCoreShaders.java)
**Patched:** the resource lookups inside ImmediatelyFast's `MixinGameRenderer.checkForCoreShaderModifications` (wrapped; `CoreShaderBlacklist` fingerprinted)

**What upstream did.** ImmediatelyFast switches HUD batching off after every resource reload when a non-vanilla pack replaces one of the core shaders on its blacklist. Call of Yucutan 1.0.13 replaces `rendertype_entity_translucent_cull.fsh` through Forge's combined `mod_resources` pack, which cannot carry ImmediatelyFast's compatibility metadata, so HUD batching was off in every session of the pack this was built in (84 logs since August).

**What the patch does.** That one file is vanilla's shader plus one per-pixel branch (alpha 254/255 = unlit, an emissive marker) and uses the same inputs and uniforms, so it is recognised by its exact SHA-256 and no longer counts against HUD batching. Any other file at that path, or any other blacklisted shader, is decided by ImmediatelyFast as before. The log says `… is a known batching-safe file; it does not switch HUD batching off`.

**What stays the same.** What the HUD draws: with batching on, the HUD with Call of Yucutan's emissive items rendered the same as unbatched (screenshots in the rig runs).

**Measured.** HUD batching stays on in game (`runtimeConfig.hud_batching=true`). HUD draw submission was about 1.1 % of the render thread in earlier profiles, so up to about 1 % (a ceiling, not a measurement).

---

## Candidates that were measured and withheld

For completeness, three Embeddium/ImmediatelyFast ideas were fully implemented, passed their correctness tests, and were **not shipped** because native timing regressed or did not improve:

- *Embeddium scalar section bounds* (`ClonedChunkSection.copyBlockEntities`, 1.0.12 batch): HotSpot already removed the temporary `BoundingBox`; the final run was +23.2 % slower with equal allocation.
- *Embeddium sparse draw commands* (`DefaultChunkRenderer.addDrawCommands`, 1.0.14 batch): identical command bytes and faster sparse sections, but dense batches regressed about 4.6 % (ZGC) and 13.6 % (repeat).
- *ImmediatelyFast fallback-buffer lookup* (`BatchableBufferSource.getOrCreateBufferBuilder`, 1.0.14 batch): 7.8 % slower on the native hot path; a variant was 31.6 % slower and allocated 32 B. HotSpot had already eliminated the original iterator.

Their patches and switches are absent from every release; the original methods stay active.
