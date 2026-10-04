# Embeddium and ImmediatelyFast

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Sixteen client-side controls inside two optimization mods: thirteen for **Embeddium 0.3.31+mc1.20.1** and three for **ImmediatelyFast 1.5.5**. The new 1.0.26 controls cover hidden Fusion faces, weighted model selection and fluid vertex buffers. These gains are on top of the work those optimization mods already do; the hidden-face control reduced the tested chunk-meshing workload by 25% with byte-identical vertices and indices.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`embeddium_direct_upload_preparation`](#embeddium_direct_upload_preparation) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.14 | opt |
| [`embeddium_draw_batch_cache`](#embeddium_draw_batch_cache) | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt |
| [`embeddium_entity_sort_radix`](#embeddium_entity_sort_radix) | Embeddium 0.3.31 | CLIENT | 1.0.30 | opt |
| [`embeddium_lazy_completed_jobs`](#embeddium_lazy_completed_jobs) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt |
| [`embeddium_merged_draws`](#embeddium_merged_draws) | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt |
| [`embeddium_pending_upload_sum`](#embeddium_pending_upload_sum) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt |
| [`embeddium_search_replay`](#embeddium_search_replay) | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt |
| [`embeddium_section_cache_prefix_cleanup`](#embeddium_section_cache_prefix_cleanup) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.26 | opt |
| [`embeddium_serializer_lookup_snapshot`](#embeddium_serializer_lookup_snapshot) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.21 | opt |
| [`embeddium_sprite_tick_frame_times`](#embeddium_sprite_tick_frame_times) | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.29 | opt |
| [`embeddium_upload_classification`](#embeddium_upload_classification) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt |
| [`embeddium_visible_faces_first`](#embeddium_visible_faces_first) | Embeddium 0.3.31 with Fusion 1.3.14+a | CLIENT | 1.0.26 | opt |
| [`embeddium_weighted_pick_table`](#embeddium_weighted_pick_table) | Embeddium 0.3.31 (Minecraft 1.20.1 weighted block models) | CLIENT | 1.0.26 | opt |
| [`immediatelyfast_idle_layer_skip`](#immediatelyfast_idle_layer_skip) | ImmediatelyFast 1.5.5+1.20.4 (Forge) | CLIENT | 1.0.28 | opt |
| [`immediatelyfast_known_core_shaders`](#immediatelyfast_known_core_shaders) | ImmediatelyFast 1.5.5 | CLIENT | 1.0.22 | opt |
| [`immediatelyfast_offset_layer_prefixes`](#immediatelyfast_offset_layer_prefixes) | ImmediatelyFast 1.5.5 | CLIENT | 1.0.14 | opt |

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


---

### embeddium_section_cache_prefix_cleanup

**Since:** 1.0.26 · **Target:** Embeddium 0.3.31+mc1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`SectionCachePrefixCleanupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_cache/SectionCachePrefixCleanupMixin.java)

Embeddium keeps up to 512 cloned chunk sections for its chunk builders and, every frame, checked every one of them for having gone unused for 5 seconds. The cache is ordered by last use (a section that is used again moves to the end), so the expired sections are always the oldest ones at its front: the check now removes from the front and stops at the first section that is still in use. The same sections are removed in the same order. If the clock ever runs backwards, or the order is not confirmed, the original full check runs until a check of the whole cache confirms the order again.

**Measured:** 3.1 million offline checks against Embeddium's own class, 0 differences; a cleanup with 512 cached sections 772 -> 45 ns. The full check was 2.0% of the render thread while flying over new terrain.


---

### embeddium_visible_faces_first

**Since:** 1.0.26 · **Target:** Embeddium 0.3.31 with Fusion 1.3.14+a · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`VisibleFacesFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_meshing/VisibleFacesFirstMixin.java), [`EntryModelsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_meshing/EntryModelsMixin.java), [`VariantAllowlistMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_meshing/VariantAllowlistMixin.java)

Embeddium builds each face's quads first and asks afterwards whether the face can be seen, throwing the quads away when it cannot. For Fusion's connected-texture models that ran the whole texture pipeline for faces hidden behind other blocks. For models made only of known parts (vanilla simple and weighted models, Fusion's base models and Fusion's random-offset groups of those), a hidden face now returns no quads straight away, and a visible face is not asked twice. Hidden faces never draw anything, and a visible face's quads do not depend on what was skipped, because the random source is reset for every face. Every other model keeps the original order.

**Measured:** in game with this pack's resource packs, meshing the 733 non-empty sections around the player took 3.9 s instead of 5.2 s per full rebuild (median of 6 alternating rounds), and every section's vertex and index data came out byte-identical.


---

### embeddium_weighted_pick_table

**Since:** 1.0.26 · **Target:** Embeddium 0.3.31 (Minecraft 1.20.1 weighted block models) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`WeightedPickTableMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_meshing/WeightedPickTableMixin.java)

A block with weighted random models (xali's sand has 28 variants, netherrack 36) picks its variant for every face and render-layer query by walking the list until the drawn number runs out. The model now keeps the running totals of its weights, built once, and finds the variant with a short search. The random draw is the same call as before; weights are never negative, so the first total above the drawn number is exactly where the walk stopped, and a negative draw still picks the first entry.

**Measured:** in a harness running Embeddium's and Fusion's own classes, a mix of real variant lists picked in 34 ns instead of 81 (2.4x faster) and netherrack's 36 variants 1.6x faster; lists that nearly always stop at the first entry stay about the same; no allocation. Picking was about 2-3% of chunk meshing time.

In-game section comparisons found no differing vertex/index data. The isolated in-game timing difference was inside the rig's noise; the method-level speedup above is not a demonstrated whole-meshing or FPS gain. The separate BonsFusion changes are not part of this JAR.

---

### immediatelyfast_idle_layer_skip

**Since:** 1.0.28 · **Target:** ImmediatelyFast 1.5.5+1.20.4 (Forge) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BatchableBufferSourceIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immediatelyfast/BatchableBufferSourceIdleMixin.java)

**ImmediatelyFast flushes skip idle layers.** ImmediatelyFast's batching buffer source ends every fixed layer (29 in vanilla, more with mods) on each flush, wrapping each one in a new one-element set although almost none were drawn into. In the review-8 profile that class was 2.5-4.2% of the render thread's allocation. A flush now leaves out a layer only when ending it could not draw or change anything but one Iris flag, which ends where ImmediatelyFast leaves it. Fixed builders are ended without the set, lookups are single, drawn fallback sets are reused, and new sources start small. Subclasses keep ImmediatelyFast's code in full.

**Measured:** GUI flush 1,179 ns and 2,152 B -> 743 ns and 504 B; world flush 1,422 ns and 2,811 B -> 1,101 ns and 1,163 B, on real classes; 478,984 checks identical.


---

### embeddium_sprite_tick_frame_times

**Since:** 1.0.29 · **Target:** Embeddium 0.3.31 (Minecraft 1.20.1) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`SpriteTickerFrameTimesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_sprites/SpriteTickerFrameTimesMixin.java)

**Invisible animated textures advance from a copy of their frame times.** With Embeddium's "animate only visible textures", every animated texture that was not drawn since the last tick still steps its frame counter once per tick. To read the current frame's length Embeddium walks four separate objects (animation, frame list, its array, frame), and with a pack's 2,000-3,000 animated textures they are cold in the CPU cache every tick. The frame lengths never change (the list and its entries are immutable), so each texture now copies them once into a small array and steps from that: the same counters, in the same order, to the same values. Textures on screen, the option turned off, and any list that is not one of the immutable kinds still use Embeddium's code.

**Measured:** offline on the transformed classes 3.6 million checks over 3,000 texture pairs and 400 ticks (423,468 steps on the new path) all identical; 94-138 -> 49-79 ns per texture per tick with a cold cache and 17-27 -> 6-14 ns warm (2,500-10,000 textures, the client's ZGC and ParallelGC), no allocation. Embeddium's step was 2.5-7.3% of the render thread in the 1.0.26 client recording.


---

### embeddium_draw_batch_cache

**Since:** 1.0.30 · **Target:** Embeddium 0.3.31 (Minecraft 1.20.1) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`DefaultChunkRendererBatchCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_draw/DefaultChunkRendererBatchCacheMixin.java), [`SectionRenderDataStorageVersionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_draw/SectionRenderDataStorageVersionMixin.java), [`ChunkRenderListAccessMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_draw/ChunkRenderListAccessMixin.java)

**Terrain draw commands are reused while nothing they come from changes.** Every frame, and with Oculus shadows twice, Embeddium rebuilds each region's list of draw commands from its sections' mesh data. Each region pass now keeps the commands of its last two builds with everything they were built from: its mesh data's version (bumped by every upload, removal, resort and buffer move), the list of sections, the pass, the face-culling setting and the camera's position relative to the region's sections as Embeddium's face test sees it. When all of these are equal the kept commands are copied back instead of rebuilt; they are the same commands, byte for byte. A build whose inputs changed costs a little more than before (the copy that is kept).

**Idea:** Sodium 0.7 draw-batch caching, idea text only

**Measured:** 2,690,603 checks over 300,000 builds (uploads, removals, resorts, buffer moves, list and camera changes, both passes, switch toggles), 0 mismatches; unchanged regions 80-89% less time (hot 503 -> 58 us, cold 1,498 -> 262 us per frame for 432 regions), changed regions +14-28%; 2.0% of the render thread with a still camera (1.6% shadow pass)


---

### embeddium_merged_draws

**Since:** 1.0.30 · **Target:** Embeddium 0.3.31 (Minecraft 1.20.1) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`DefaultChunkRendererMergeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_draw/DefaultChunkRendererMergeMixin.java)

**Touching terrain draw commands are merged.** Embeddium issues one draw command per face direction of every section, even when consecutive commands read vertex ranges that touch (a section's face directions are stored back to back). In the solid and cutout passes such commands are now issued as one, which draws the same triangles in the same order with the same vertex numbers. Sorted translucent passes are left alone. A shader pack that reads per-draw numbers (gl_PrimitiveID, gl_DrawID, gl_BaseVertex) keeps the unmerged commands; the pack's files are checked once when it is loaded. With embeddium_draw_batch_cache on, the merge runs only when a region's commands are rebuilt.

**Idea:** Sodium 0.7 combined draw commands, idea text only

**Measured:** 1,000,000 command lists (311 million commands, edge cases) and 120,701 real builds, each merge equal to an independent triangle-by-triangle expansion, 0 mismatches; draw commands 54,418 -> 30,680 (main view) and 93,107 -> 15,640 (shadow pass) per frame in the bench world; the merge costs 3.4-4.3 ns per command when it runs; in game with a shader pack and the graphics card at 96% load, about 1% more frames per second (ahead in all three paired runs)


---

### embeddium_search_replay

**Since:** 1.0.30 · **Target:** Embeddium 0.3.31 (Minecraft 1.20.1) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`OcclusionCullerReplayMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_search/OcclusionCullerReplayMixin.java), [`RenderSectionManagerEpochMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_search/RenderSectionManagerEpochMixin.java), [`ViewportAccessMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_search/ViewportAccessMixin.java), [`RenderSectionInfoEpochMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_search/RenderSectionInfoEpochMixin.java)

**A section search whose inputs are all unchanged replays the previous one.** Every frame Embeddium searches the chunk sections outward from the camera to find the ones to draw, and with Oculus shadows it searches twice (shadow pass and main view). With a still view it repeats the same walk. A search depends only on the section links, the sections' visibility data, the camera section, the occlusion setting, the distance test's inputs and the frustum's own numbers. Once a view stands still, the switch records a search (the sections it reported, in order, with their answers) under a key of all those inputs, bit for bit. A later search with exactly that key stamps the same sections with the new frame and reports them to Embeddium's own list builder in the same order, so render lists, rebuild queues and the translucency check come out as before. Any change, an unknown frustum or list builder, or another mod's mixin on these classes runs the full search; a view that keeps moving is only checked now and then.

**Idea:** Sodium 0.6.1 graph-search gating and Iris's shadow-list reuse, idea text only

**Measured:** 120,209,862 checks against the shipped class over 12,000 searches (still, moving, turning, sun steps, link and build-state changes, loads, switch toggles), 0 mismatches; still view 58-68% less time per search (hot 65 -> 21 and 106 -> 37 us, cold 193 -> 78 and 378 -> 158 us); moving view +0.5-0.6 us per search hot, +4-6 us cold (1-3%); the search is 14.3% of the render thread with a still camera in the 1.0.26 recording (10.6% shadow pass)


---

### embeddium_entity_sort_radix

**Since:** 1.0.30 · **Target:** Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`VertexSorterRadixMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_sorting/VertexSorterRadixMixin.java)

**Translucent quad sort by packed keys.** Embeddium orders every translucent quad buffer that is sorted on upload (translucent entities, items, beacon beams; with Oculus each batched segment) with a merge sort over an index array that compares squared distances through the index. For keys without NaN that is exactly the stable "farthest first" order. From 64 quads on, the switch packs each distance and its index into one long and sorts those with a byte-wise radix sort, which gives that same order; shorter buffers and any NaN key still go through Embeddium's own sort, and only the returned array is allocated.

**Idea:** Sodium 0.7.0's faster vertex sorting (radix sort), idea text only

**Measured:** 218,751 checks + 2 x 265,634 (both packed-sort paths), 0 mismatches; 1.5-1.7x at 96 quads, 2-2.8x at 256, 3-3.9x at 1,024, 3.5-5.8x at 16,384 (sort incl. distances, ParallelGC and ZGC), a third less allocation; below 64 quads unchanged (one length test); 0.25% of the render thread in an entity-heavy scene before, near 0 elsewhere
