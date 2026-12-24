# Embeddium

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seventeen controls for **Embeddium 0.3.31+mc1.20.1** (mod id `embeddium`), all client-side. They cover chunk upload bookkeeping, vertex serializer lookups, hidden faces of connected-texture models, random block-model variants, sprite ticks and, since 1.0.30, section searches that are replayed while nothing changed, draw commands that are reused and merged, and a faster sort for translucent quads. One fix, added in 1.0.36, makes chunk mesh buffers grow by what they need instead of jumping to 105 MB or more of native memory. Since 1.0.45, without a shader pack, each chunk shader source is read once. Since 1.0.50 chunk meshing leaves out the model step of a block none of whose six faces can be seen, before its model is asked for anything; Fusion's models take part through [`fusion_hidden_block_models`](Fusion#fusion_hidden_block_models). Since 1.1.3 the question whether a model can be left out that way is answered once per model, not for every block, and an array that already holds only air is not filled with air again. These gains come on top of the work Embeddium already does; the hidden-face control reduced the tested chunk-meshing workload by 25 % with byte-identical vertices and indices. Embedded Block Entities, Oculus and Valkyrien Skies also modify `RenderSectionManager`; their call sites are preserved and the transformed class was audited. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`embeddium_air_section_fill`](#embeddium_air_section_fill) | Embeddium 0.3.31 | CLIENT | 1.1.3 | opt |
| [`embeddium_direct_upload_preparation`](#embeddium_direct_upload_preparation) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.14 | opt |
| [`embeddium_draw_batch_cache`](#embeddium_draw_batch_cache) | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt |
| [`embeddium_entity_sort_radix`](#embeddium_entity_sort_radix) | Embeddium 0.3.31 | CLIENT | 1.0.30 | opt |
| [`embeddium_hidden_block_skip`](#embeddium_hidden_block_skip) | Embeddium 0.3.31 | CLIENT | 1.0.50 | opt |
| [`embeddium_lazy_completed_jobs`](#embeddium_lazy_completed_jobs) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt |
| [`embeddium_merged_draws`](#embeddium_merged_draws) | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt |
| [`embeddium_mesh_buffer_growth_fix`](#embeddium_mesh_buffer_growth_fix) | Embeddium 0.3.31 | CLIENT | 1.0.36 | fix |
| [`embeddium_pending_upload_sum`](#embeddium_pending_upload_sum) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt |
| [`embeddium_search_replay`](#embeddium_search_replay) | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.30 | opt |
| [`embeddium_section_cache_prefix_cleanup`](#embeddium_section_cache_prefix_cleanup) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.26 | opt |
| [`embeddium_serializer_lookup_snapshot`](#embeddium_serializer_lookup_snapshot) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.21 | opt |
| [`embeddium_shader_source_memo`](#embeddium_shader_source_memo) | Embeddium 0.3.31 | CLIENT | 1.0.45 | opt |
| [`embeddium_sprite_tick_frame_times`](#embeddium_sprite_tick_frame_times) | Embeddium 0.3.31 (Minecraft 1.20.1) | CLIENT | 1.0.29 | opt |
| [`embeddium_upload_classification`](#embeddium_upload_classification) | Embeddium 0.3.31+mc1.20.1 | CLIENT | 1.0.12 | opt |
| [`embeddium_visible_faces_first`](#embeddium_visible_faces_first) | Embeddium 0.3.31 with Fusion 1.3.14+a | CLIENT | 1.0.26 | opt |
| [`embeddium_weighted_pick_table`](#embeddium_weighted_pick_table) | Embeddium 0.3.31 (Minecraft 1.20.1 weighted block models) | CLIENT | 1.0.26 | opt |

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

### embeddium_serializer_lookup_snapshot

**Since:** 1.0.21 · **Mixin:** [`SerializerLookupSnapshotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium/SerializerLookupSnapshotMixin.java)
**Patched:** `me.jellysquid.mods.sodium.client.render.vertex.serializers.VertexSerializerRegistryImpl.find`

**What upstream did.** Every copy between two vertex formats (text glyphs, entity cuboids, sprite expanders) looks up its serializer in a map guarded by a `StampedLock`, taking and releasing a read lock for each lookup.

**What the patch does.** Entries are only ever added to that map, never replaced or removed. A hit is now answered from an immutable copy of the map published through a volatile field; a miss runs the original locked lookup, which also refreshes the copy when the map has grown (Oculus writes its four serializers straight into the map, which the size check picks up). The method body is otherwise Embeddium's own (LGPL-3.0).

**What stays the same.** The serializer object returned: 400 randomized traces and a four-reader / one-writer stress test of 8 million lookups always returned the same object, and in the 1.0.21 client run every cached key and a missing key answered the same through the patch as through the locked map.

**Measured.** 7.6 → 5.7 ns per warm, uncontended lookup on the transformed class (−26 %; the review model measured 7.2 → 4.2 ns). In two client profiles the lookup was 0.17 % / 0.21 % of the render thread.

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

Embeddium builds each face's quads first and asks afterwards whether the face can be seen, throwing the quads away when it cannot. For Fusion's connected-texture models that ran the whole texture pipeline for faces hidden behind other blocks. For Fusion's random-offset model groups (the way Fusion's Embeddium renderer hands over its model-modifier blocks) whose parts are all vanilla simple models, Fusion's base models or vanilla weighted models of those two, a hidden face now returns no quads straight away, and a visible face is not asked twice. Hidden faces never draw anything, and a visible face's quads do not depend on what was skipped, because the random source is reset for every face. Every other model, plain vanilla and Fusion models outside such a group included, keeps the original order.

**Measured:** in game with this pack's resource packs, meshing the 733 non-empty sections around the player took 3.9 s instead of 5.2 s per full rebuild (median of 6 alternating rounds), and every section's vertex and index data came out byte-identical.

**Fixed in 1.1.0.** Next to Illusion with Fusion, Mixin dropped Illusion's face-visibility redirect, because this control changes the same call. It now steps aside next to Illusion, with one log line.

---

### embeddium_weighted_pick_table

**Since:** 1.0.26 · **Target:** Embeddium 0.3.31 (Minecraft 1.20.1 weighted block models) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`WeightedPickTableMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_meshing/WeightedPickTableMixin.java)

A block with weighted random models (xali's sand has 28 variants, netherrack 36) picks its variant for every face and render-layer query by walking the list until the drawn number runs out. The model now keeps the running totals of its weights, built once, and finds the variant with a short search. The random draw is the same call as before; weights are never negative, so the first total above the drawn number is exactly where the walk stopped, and a negative draw still picks the first entry. With Embeddium's own weighted-model change turned off (its mixin.features.model setting) there is nothing to replace, and the models stay exactly as Minecraft ships them (1.0.30-1.0.33 stopped the game there).

**Measured:** in a harness running Embeddium's and Fusion's own classes, a mix of real variant lists picked in 34 ns instead of 81 (2.4x faster) and netherrack's 36 variants 1.6x faster; lists that nearly always stop at the first entry stay about the same; no allocation. Picking was about 2-3% of chunk meshing time.

In-game section comparisons found no differing vertex/index data. The isolated in-game timing difference was inside the rig's noise; the method-level speedup above is not a demonstrated whole-meshing or FPS gain. The separate BonsFusion changes are not part of this JAR.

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

**Fixed in 1.1.0.** Next to Chunks Fade In (and Chunk Animator's Embeddium compat), freshly loaded chunks could stay half transparent while the camera stood still: this control replayed remembered draw commands instead of running Embeddium's command fill, where those mods advance their fade. It now steps aside next to them, with one log line, and stands down whenever another mod has changed that method.

**Changed in 1.1.2.** The check that makes this control stand down when another mod changes Embeddium's command fill now also sees changes made with MixinExtras hooks (`@WrapOperation`, `@ModifyExpressionValue`, `@WrapWithCondition` and the like), which Mixin applies after the check had looked. Chunks Fade In 3.0.27 changes the method that way; until now only its own compatibility row made the control step aside next to it.

**Fixed in 1.1.3.** Next to Oculus this control had switched itself off in 1.1.2: its new check could not read one of Oculus' changes. It works there again.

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

---

### embeddium_mesh_buffer_growth_fix

**Since:** 1.0.36 · **Target:** Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`ChunkMeshGrowthMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_mesh_growth/ChunkMeshGrowthMixin.java)

**Embeddium: chunk mesh buffers grow by the amount they need instead of the vertex size squared [FIX].** When one chunk section produces more than 131,072 vertices of one kind (dense foliage, big modded blocks), Embeddium's mesh builder grows its buffer, but the requested size is multiplied by the vertex size twice: the buffer jumps from 2.6 MB to 105 MB (vanilla vertex layout) or from 3.7 MB to 206 MB (Oculus layout) of native memory in one step, per meshing thread (Sodium fixed this in 0.5.12 after an out-of-memory report). The switch passes the size in vertices, so the buffer doubles as intended; the mesh bytes are identical.

**Idea:** Sodium 0.5.12 changelog, idea text only

**Measured:** 640,000 vertices pushed into one builder: identical mesh bytes; one growth to 104,857,600 bytes before, three doublings to 20,971,520 bytes after (vanilla layout); 205,520,896 -> 29,360,128 bytes with the Oculus layout (Core Ultra 9 285K).

---

### embeddium_shader_source_memo

**Since:** 1.0.45 · **Target:** Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ShaderLoaderSourceMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_shader_sources/ShaderLoaderSourceMemoMixin.java)

**Embeddium reads each chunk shader source once.** Without a shader pack, Embeddium reads its chunk shader sources again on every renderer reload (world join, dimension change, F3+A, video settings), and Forge's module class loader looks for each file in every mod jar (672 here). The text of a shader read successfully is now kept and returned on later reads; a missing or unreadable shader still throws every time. Jar contents cannot change while the game runs, so the text is the same. Idle with a shader pack (Oculus). Since 1.0.50.1 it steps aside when another mod changes what Embeddium's shader loader returns (Luxium: Let there be light gives one shader another text for its water pass).

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option embeddium.cacheShaderSources remembers the same shader sources. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured** (Core Ultra 9 285K, 672 modules): one renderer reload's 7 reads 3.96 ms -> 0.025 ms, 9.3 MB -> 0.2 KB allocated

**Fixed in 1.0.50.1.** With 1.0.50 the game stopped at world load next to Luxium: Let there be light 2.8.0 and 2.8.4 (`No uniform exists with name: u_LuxiumWaterSceneColor`). While Luxium compiles its water pass, it gives the same terrain shader a different text, and this control had kept the first text it read. It now steps aside next to Luxium, with one log line. It also stands down for the rest of the session, with one log line naming the mixin, when any other mod changes Embeddium's shader loader; more than thirty mods do, among them Chunks Fade In, Immersive Portals, Colorful Lighting and Shimmer. On 1.0.50 and older, `embeddium_shader_source_memo=false` avoids the crash.

---

### embeddium_hidden_block_skip

**Since:** 1.0.50 · **Target:** Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`BlockRendererOcclusionAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_hidden_blocks/BlockRendererOcclusionAccessor.java), [`BlockRendererRegistryAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_hidden_blocks/BlockRendererRegistryAccessor.java), [`MeshingTaskHiddenBlockMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_hidden_blocks/MeshingTaskHiddenBlockMixin.java), [`SimpleBakedModelCulledOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_hidden_blocks/SimpleBakedModelCulledOnlyMixin.java), [`WeightedBakedModelCulledOnlyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_hidden_blocks/WeightedBakedModelCulledOnlyMixin.java)

**Embeddium: a block with no visible face skips the model step.** When Embeddium builds the mesh of a chunk section it asks the model of every block for its model data and its render layers and walks the model once per layer. Only inside that walk, face by face, does it test whether the face can be seen. Underground and inside walls most blocks have no face that can be seen (88 to 96 % of the model blocks in our test world), and for models with connected textures the model data alone is a scan of the block's neighbours. With the switch a block skips the model step when none of its six faces is drawn, by the renderer's own test with the same arguments, and its model can only produce quads that belong to a face. Nothing was going to be drawn for such a block. Its fluid, its block entity and its part in the visibility graph are handled as before. Known models are vanilla models without free-standing quads and weighted models made of those; Fusion's models join through fusion_hidden_block_models. Every other model keeps the original code, and so does every block of a model that Fabric's rendering API draws itself. With a mod that registers its own block renderers with Embeddium (CodeChickenLib) the switch leaves every block alone and says so in one log line. Since 1.1.3 the answer whether a model can only produce such quads is worked out once per baked model and kept in it. Working it out for every block walked every part of a connected-texture model each time.

**Idea:** ours

**Measured:** in game with this pack's resource packs (most terrain drawn through Fusion's connected textures) on a Ryzen 9 3900X (32 GB, RTX 3080), every section around the player meshed with the switch off and on, alternating, 6 rounds, at two places: a full rebuild of 730 sections took 2,890 ms instead of 5,156 ms and one of 924 sections 3,321 ms instead of 7,963 ms, with 87 % and 95 % less memory allocated; without shaders 2,836 ms instead of 4,849 ms and 3,660 ms instead of 7,742 ms. Every section's vertex, range and index data came out byte-identical. 89.7 % and 95.8 % of the model blocks were skipped; a run that asked 12,626,912 skipped blocks for quads without a face found none. Since 1.1.3, full pack on a Core Ultra 9 285K, six alternating rounds: a full rebuild of 342 sections took 379 ms instead of 596 ms with the answer asked anew, one of 1,014 sections 960 ms instead of 1,307 ms, again byte-identical.

**Fixed in 1.1.0.** Blocks with a block entity take the stock path, so Fancy World Animations removes its finished animations (the jukebox) again instead of drawing them every frame, and the control steps aside next to Illusion, whose redirect sits in the same code.

---

### embeddium_air_section_fill

**Since:** 1.1.3 · **Target:** Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`WorldSliceAirMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_air_sections/WorldSliceAirMixin.java)

**Embeddium: arrays that already hold only air are not filled with air again.** Before Embeddium builds a chunk section it copies the section and its 26 neighbours into arrays of 4,096 blocks each. For an empty neighbour it writes air into all 4,096 places, even when the array still holds only air from the section built before. With the switch each array remembers that it is all air and the fill is left out. The arrays hold the same blocks in every case.

**Idea:** Collections Of Optimizations (embeddium.keepAirSections), idea text only; the code is ours

**Measured:** 108,000 section copies against the original class: every array the same. Copying one empty section into an array that is already all air 1,197 -> 8 ns.

**With Collections Of Optimizations 6.0.19** this control steps aside while that mod's option `embeddium.keepAirSections` is on, with one log line, because both make the same change. The rule comes from its patch list and option texts; the two mods were not run together.

---

## Candidates that were measured and withheld

For completeness, two Embeddium ideas were fully implemented, passed their correctness tests, and were **not shipped** because native timing regressed or did not improve:

- *Embeddium scalar section bounds* (`ClonedChunkSection.copyBlockEntities`, 1.0.12 batch): HotSpot already removed the temporary `BoundingBox`; the final run was +23.2 % slower with equal allocation.
- *Embeddium sparse draw commands* (`DefaultChunkRenderer.addDrawCommands`, 1.0.14 batch): identical command bytes and faster sparse sections, but dense batches regressed about 4.6 % (ZGC) and 13.6 % (repeat).

Their patches and switches are absent from every release; the original methods stay active.
