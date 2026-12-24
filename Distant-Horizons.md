# Distant Horizons

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Thirty controls for **Distant Horizons 3.3.2** (mod id `distanthorizons`). They cover cloud culling and cloud groups, the rough-surface generator, LOD building and loading (biome memo, pooled names, lock-free reads, sorted faces, air flags), biome blending, the update queue, direct chunk reads next to C2ME, since 1.0.36 LOD saving without a lock per byte and tint blending without working out the same positions again, and two fixes: one empties its biome caches when a world is left, the other asks a server again for a reply that was lost while joining. Two more fixes, added in 1.0.46, free old worlds that its save folder map and keyed level cache kept after dimension changes. A trade-off added in 1.1.0, which ships switched off, reads and writes LOD light values without the lock Distant Horizons takes for every single value to report its own threading bugs. Since 1.1.1 the LOD texture lookups of a client read a published copy of Distant Horizons' texture table instead of waiting for its lock. Since 1.1.4 a changed chunk is read once instead of block by block several times, its light is spread only as far as it can reach, and only the columns that changed are looked through again: a chunk of land took 2.8 instead of 9.4 ms on a Ryzen 9 5900X. Saved sections are read straight from their bytes, and on a client the fog colour is worked out once per frame and clouds that a shader pack hides are not prepared. These seven were written for and tested with 3.3.2; where the code of another build differs they are skipped. Distant Horizons 3.4.1 rewrote much of the code the older controls change: there twelve keep working (`distanthorizons_c2me_direct_reads`, `distanthorizons_lod_biome_memo` and `distanthorizons_join_config_resend` accept it since 1.1.2), and eleven, `distanthorizons_texture_registry_reads` and `distanthorizons_update_queue_wait` among them, are skipped until a later release supports 3.4. The fixes that other mods need inside Distant Horizons' generation regions are explained on [[Generation context fixes]]. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`distanthorizons_adjacent_face_skip`](#distanthorizons_adjacent_face_skip) | Distant Horizons 3.3.2 | CLIENT | 1.0.29 | opt |
| [`distanthorizons_biome_blend_memo`](#distanthorizons_biome_blend_memo) | Distant Horizons 3.3.2 | CLIENT | 1.0.28 | opt |
| [`distanthorizons_block_light_reach`](#distanthorizons_block_light_reach) | Distant Horizons 3.3.2 | BOTH | 1.1.4 | opt |
| [`distanthorizons_c2me_direct_reads`](#distanthorizons_c2me_direct_reads) | Distant Horizons 3.3.2 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.25 | opt |
| [`distanthorizons_chunk_update_snapshot`](#distanthorizons_chunk_update_snapshot) | Distant Horizons 3.3.2 | BOTH | 1.1.4 | opt |
| [`distanthorizons_cloud_pass_invariants`](#distanthorizons_cloud_pass_invariants) | Distant Horizons 3.3.2 | CLIENT | 1.0.23 | opt |
| [`distanthorizons_cloud_scalars`](#distanthorizons_cloud_scalars) | Distant Horizons 3.3.2 | CLIENT | 1.0.4 | opt |
| [`distanthorizons_fog_color_once`](#distanthorizons_fog_color_once) | Distant Horizons 3.3.2 | CLIENT | 1.1.4 | opt |
| [`distanthorizons_hidden_clouds`](#distanthorizons_hidden_clouds) | Distant Horizons 3.3.2 with Oculus 1.8.0 | CLIENT | 1.1.4 | opt |
| [`distanthorizons_ignored_dimension_match`](#distanthorizons_ignored_dimension_match) | Distant Horizons 3.3.2 | BOTH | 1.0.6 | opt |
| [`distanthorizons_join_config_resend`](#distanthorizons_join_config_resend) | Distant Horizons 3.3.2 | CLIENT | 1.0.34 | fix |
| [`distanthorizons_keyed_level_pins`](#distanthorizons_keyed_level_pins) | Distant Horizons 3.3.2 | CLIENT | 1.0.46 | fix |
| [`distanthorizons_light_section_lock_skip`](#distanthorizons_light_section_lock_skip) | Distant Horizons 3.3.2 | BOTH | 1.1.0 | change |
| [`distanthorizons_light_source_palette`](#distanthorizons_light_source_palette) | Distant Horizons 3.3.2 | BOTH | 1.1.4 | opt |
| [`distanthorizons_lod_biome_memo`](#distanthorizons_lod_biome_memo) | Distant Horizons 3.3.2 | BOTH | 1.0.28 | opt |
| [`distanthorizons_pooled_string_index`](#distanthorizons_pooled_string_index) | Distant Horizons 3.3.2 | BOTH | 1.0.29 | opt |
| [`distanthorizons_quad_sort_keys`](#distanthorizons_quad_sort_keys) | Distant Horizons 3.3.2 | CLIENT | 1.0.29 | opt |
| [`distanthorizons_render_param_inverse_reuse`](#distanthorizons_render_param_inverse_reuse) | Distant Horizons 3.3.2 | CLIENT | 1.0.21 | opt |
| [`distanthorizons_rough_surface_xz_cache`](#distanthorizons_rough_surface_xz_cache) | Distant Horizons 3.3.2 | BOTH | 1.0.23 | opt |
| [`distanthorizons_save_folder_weak_keys`](#distanthorizons_save_folder_weak_keys) | Distant Horizons 3.3.2 | CLIENT | 1.0.46 | fix |
| [`distanthorizons_saved_lod_direct_read`](#distanthorizons_saved_lod_direct_read) | Distant Horizons 3.3.2 | BOTH | 1.1.4 | opt |
| [`distanthorizons_section_update_changed_columns`](#distanthorizons_section_update_changed_columns) | Distant Horizons 3.3.2 | BOTH | 1.1.4 | opt |
| [`distanthorizons_sql_script_lookup_index`](#distanthorizons_sql_script_lookup_index) | Distant Horizons 3.3.2 | BOTH | 1.0.30 | opt |
| [`distanthorizons_texture_registry_reads`](#distanthorizons_texture_registry_reads) | Distant Horizons 3.3.2 | CLIENT | 1.1.1 | opt |
| [`distanthorizons_tint_neighbour_index`](#distanthorizons_tint_neighbour_index) | Distant Horizons 3.3.2 | CLIENT | 1.0.36 | opt |
| [`distanthorizons_unlocked_byte_stream`](#distanthorizons_unlocked_byte_stream) | Distant Horizons 3.3.2 | BOTH | 1.0.29 | opt |
| [`distanthorizons_unlocked_output_stream`](#distanthorizons_unlocked_output_stream) | Distant Horizons 3.3.2 | BOTH | 1.0.36 | opt |
| [`distanthorizons_update_queue_wait`](#distanthorizons_update_queue_wait) | Distant Horizons 3.3.2 | BOTH | 1.0.26 | opt |
| [`distanthorizons_world_change_biome_reset`](#distanthorizons_world_change_biome_reset) | Distant Horizons 3.3.2 | BOTH | 1.0.30 | fix |
| [`distanthorizons_wrapper_air_flag`](#distanthorizons_wrapper_air_flag) | Distant Horizons 3.3.2 with Forge 47.4.28 (47.4.16 too) | BOTH | 1.0.29 | opt |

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

### distanthorizons_render_param_inverse_reuse

**Since:** 1.0.21 · **Side:** CLIENT · **Mixin:** [`RenderParamInverseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/RenderParamInverseMixin.java) · **Helper:** [`bons.furious.patch.distanthorizons.MatrixMemo`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/distanthorizons/MatrixMemo.java)
**Patched:** `com.seibel.distanthorizons.api.methods.events.sharedParameterObjects.DhApiRenderParam.update` (the ten-argument form)

**What upstream did.** For every LOD buffer it draws, Distant Horizons updates one shared `DhApiBeforeBufferRenderEvent` parameter object. Each update inverts two 4×4 matrices and multiplies two more, although the inputs are the same for every buffer of a render pass.

**What the patch does.** Redirects the two `invert()` calls and the `multiply()` call inside `update` into a small memo per parameter object that remembers the last inputs (exact float bits) and result of each operation, and copies the result when the inputs are identical. `invert` and `multiply` are deterministic, so every field of the parameter object gets exactly the value the original update computes, including Distant Horizons' own result for singular matrices.

**What stays the same.** Every field of the parameter object, the order of the event listeners and what they see. Randomized inputs with singular, NaN, infinite and negative-zero matrices, parents changed between buffers and listeners writing into the output matrices gave bit-identical fields. One thing worth knowing: for the same inputs, a NaN produced by JIT-compiled code can carry a different payload than one from the interpreter; that is the JVM, not the patch, and both are NaN.

**Measured.** 76 → 51 ns per buffer update on the transformed class in a plain JVM (−33 %); the review model measured 83 → 38 ns. In two client profiles the inversions were 0.47 % / 0.46 % of the render thread. In the 1.0.21 client run, 9,146 of 338,378 live buffer-render events were sampled and compared with a recomputation: all identical.

---

### distanthorizons_rough_surface_xz_cache

**Since:** 1.0.23 · **Side:** BOTH (the client's generator plan uses this generator; a dedicated server's chunks-only plan does not) · **Mixin:** [`RoughSurfaceDensityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/RoughSurfaceDensityMixin.java) · **Helpers:** [`bons.furious.patch.distanthorizons.RoughSurfaceDensity`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/distanthorizons/RoughSurfaceDensity.java), [`bons.pure.terrain.XzCache`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/pure/terrain/XzCache.java)
**Patched:** DH's `DhRoughSurfaceGenerator$GenParams` constructor (the density field is replaced with our cached copy) and `isNoiseSolidAtBlockPos`

**What upstream did.** DH's rough-surface generator finds each LOD column's surface with about 35 density probes at different heights, and each probe evaluates the whole terrain density, including the parts that depend only on x and z (continents, erosion, ridges and the splines over them).

**What the patch does.** When DH prepares a level, the density is copied once with a per-thread cache on every part that reads only x and z: the same value at the same x and z, without recomputing it at each height. The copy is only used when the density contains only vanilla function types (Tectonic's reviewed `Invert` counts as vanilla; see `DensityAudit`) and when 256 probes of the copy and the original returned the same bits; otherwise DH keeps the original and logs why.

**What stays the same.** The densities: 21,000 in-game densities bit-identical; DH's own surface search is unchanged.

**Measured.** In game the overworld density (Tectonic terrain) keeps 36,205 two-dimensional parts cached; 494 µs instead of 3,351 µs per LOD column. The Nether caches 304 parts, other dimensions 18-3,972. DH world generation spent 82 % of its time in these probes in review 8.

**Since 1.0.30.** The copy is made the first time Distant Horizons probes a level's surface instead of when it sets up each level: the reference pack's dedicated server holds 8.7 MB less, and 100,000 densities were bit-identical between the original, the copy made on first use and the copy made up front.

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

---

### distanthorizons_lod_biome_memo

**Since:** 1.0.28 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`LodBiomeMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/LodBiomeMemoMixin.java)

**Distant Horizons LOD building reuses the biome of the quart.** When Distant Horizons turns a chunk into LOD data it asks the biome of every block of every column, about 100,000 to 150,000 times per chunk, while the biome only changes every four blocks. Within one chunk conversion the previous answer is handed back when the next block is in the same column and the same quart, which is the very call that produced it. Only Distant Horizons' own Forge chunk wrapper is shortened; any other wrapper is asked every time.

**Measured:** 22.7 -> 11.5 ns per biome lookup on real chunk palettes (3.4 -> 1.7 ms per LOD chunk); 9,615,910 checks identical.

---

### distanthorizons_biome_blend_memo

**Since:** 1.0.28 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BiomeBlendMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons/BiomeBlendMemoMixin.java)

**Distant Horizons biome blending reuses a repeated colour.** For the nearest LOD rings Distant Horizons blends each point's grass, foliage and water tint over its neighbours (49 samples at the default radius) and looks up each sample's colour through three concurrent maps, although neighbours mostly share one biome. Within one point the block and the colour resolver are fixed, so the previous sample's colour is reused while the biome object is the same; "no colour" is never reused.

**Measured:** 733 -> 186 ns per tinted LOD point (49 samples, 4.5 biome changes per point).

---

### distanthorizons_pooled_string_index

**Since:** 1.0.29 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`PooledStringIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dh_loader/PooledStringIndexMixin.java), [`StringPoolClearMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dh_loader/StringPoolClearMixin.java)

**Distant Horizons: the biome and block names of saved LOD data are found in a table instead of letter by letter.** Each time Distant Horizons reads LOD data back from its database, it turns every stored biome and block name into one shared text through a tree with a step per letter (about 40 steps per name, each a locked lookup). A table keyed by the whole name now returns the text that tree already made; a name it has not seen yet still goes through the tree once. Every caller gets the very same text as before.

**Measured:** offline on Distant Horizons' own classes with the 840 LOD sections of the test world and synthetic data, 8 threads included: the same text in every case; reading a stored block entry 1.3-1.5 -> 0.85-1.0 us (one name 0.71 -> 0.15 us). In the test flight the letter-by-letter lookup took about 11% of the LOD loader threads.

---

### distanthorizons_wrapper_air_flag

**Since:** 1.0.29 · **Target:** Distant Horizons 3.3.2 with Forge 47.4.28 (47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`WrapperAirFlagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dh_loader/WrapperAirFlagMixin.java)

**Distant Horizons: each block-state wrapper remembers whether it is air.** When Distant Horizons turns LOD data into render data it asks the block of every data point whether it is air. With Forge that question goes from the block state to its block and back, two slow memory reads when they are not cached, while every other answer it needs is already stored in its wrapper. The wrapper now stores the air answer as well, for every block that uses Forge's standard air check (a fixed property of the state). Blocks with their own air check (Ars Nouveau's intangible air, Immersive Engineering's fake light) are still asked every time.

**Measured:** offline on Distant Horizons' own wrapper class: the same answer in every case, including a block whose answer changes; per data point 6.3 -> 2.3 ns with everything cached and 59-73 -> 9-10 ns from cold memory. In the test flight the air check took about 7% of the LOD loader threads.

---

### distanthorizons_adjacent_face_skip

**Since:** 1.0.29 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`AdjacentFaceSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dh_loader/AdjacentFaceSkipMixin.java)

**Distant Horizons: the side faces of LOD columns skip neighbour slots that cannot change them.** For each side face of each LOD column, Distant Horizons walks every slot of the neighbouring column to work out the face's lighting: all 16 slots at the finest level although real columns hold one or two points, and every point below the face, which only copies the light list unchanged. The walk now stops after the neighbour's last point and passes over points that lie wholly below the face. The faces, their light and their order stay the same.

**Measured:** offline on Distant Horizons' own classes: identical render data for 30,000 single faces (broken and unsorted columns included) and for 111 LOD sections of the test world; building the render data of a section 5.1-6.0 -> 4.0-4.5 ms at the finest levels and 4.5-6.1 -> 3.9-5.4 ms further out with this switch alone, 3.1-4.4 ms together with the next one. In the test flight these faces took about 23% of the LOD loader threads.

---

### distanthorizons_quad_sort_keys

**Since:** 1.0.29 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`QuadSortKeysMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dh_loader/QuadSortKeysMixin.java)

**Distant Horizons: LOD faces are sorted by their position numbers before merging.** Before merging neighbouring LOD faces, Distant Horizons sorts each direction's faces with a comparison that opens both face objects every time. Every face already carries its position as one number, so the faces are now sorted by those numbers, with their place in the list as tie-breaker, which keeps equal faces in exactly the order the original sort leaves them. Lists of more than 65,536 faces or anything unusual still use the original sort.

**Measured:** offline on Distant Horizons' own classes: identical order and merges for 900 lists of up to 70,000 faces and for 111 LOD sections of the test world; the merge step 0.74-1.19 -> 0.55-0.68 ms per section, the render data of a section further out 4.5-6.1 -> 3.8-5.2 ms with this switch alone. In the test flight this sort took about 8% of the LOD loader threads.

---

### distanthorizons_unlocked_byte_stream

**Since:** 1.0.29 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`UnlockedByteStreamMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/dh_loader/UnlockedByteStreamMixin.java)

**Distant Horizons: saved LOD data is read from memory without locking for every single byte.** Distant Horizons reads LOD data back from its database one byte at a time (numbers, block and biome names) through a Java in-memory stream whose every read takes a lock, although only the reading thread ever sees that stream. That stream is now a version of the same Java class that reads the same bytes in the same way without the lock.

**Measured:** offline on Distant Horizons' own classes: the 840 LOD sections of the test world read back identically, and 160,000 random reads (end of data included) gave the same results; reading a saved section 0.69 -> 0.50 ms, a stored block entry 0.88 -> 0.61 us (together with the name table above 1.05 -> 0.60 us).

---

### distanthorizons_sql_script_lookup_index

**Since:** 1.0.30 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`DhSqlScriptLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/module_resources/DhSqlScriptLookupMixin.java)

**Distant Horizons SQL scripts found without searching every jar.** Every Distant Horizons database (four per dimension) reads DH's 13 update-script files when it opens. Forge looks such files up by asking each of the ~530 jars in turn, so loading a world here spent about 7 s of the server thread (our own recording) on those lookups. Now the folder is listed once in every jar and later lookups read that list. The same jar entry is found and read every time; jars cannot change while the game runs, and anything the list cannot answer exactly (a mod folder on disk, a file a multi-release jar redirects) is still asked directly.

**Idea:** lazyyyyy (faster resource lookups for named mods), idea text only

**Measured:** offline on Forge's own class loader over this pack's 506 jars, 66,640 checks identical (31,856 names incl. every root file, jar order, multi-release redirects, a live folder); 13 script lookups 10.5-16.3 -> 0.7-0.9 ms per database (one-time listing set-up about 50-70 ms).

**Since 1.0.33.** In 1.0.30 this control switched itself off at every start. The lookup index it shares with two other controls first checks the versions of two Forge libraries, and it could not read the version of one of them, so it logged `game-layer resource index off` and left the original lookups in place. It reads that version correctly now and the control runs.

---

### distanthorizons_world_change_biome_reset

**Since:** 1.0.30 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** fix

**Mixins:** [`SharedApiWorldChangeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_c2/SharedApiWorldChangeMixin.java), [`BiomeWrapperCachesReadyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_c2/BiomeWrapperCachesReadyMixin.java), [`BlockBiomePairCachesReadyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_c2/BlockBiomePairCachesReadyMixin.java), [`TintCachesReadyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_c2/TintCachesReadyMixin.java)

**Distant Horizons: biome caches are emptied when a world is left, so the next world's distant terrain uses its own biomes.** Distant Horizons keeps five static biome caches (biome wrappers by biome and by name, block/biome pairs, and the client's biome-by-name and tint-colour tables) that it never clears. After leaving a world or a server, the next world's distant terrain was tinted with the previous world's biomes (grass, foliage and water colours and coldness come out wrong whenever the next world or server defines a biome differently), and the previous world's whole biome registry stayed in memory until the game was closed. The caches are now emptied where Distant Horizons already resets its other world state: right after it clears its block textures when a world is unloaded, and again just before a new world's worker threads start. They refill on demand from the current world, exactly as after a fresh start; within one world nothing changes. Since 1.0.34 the reset never loads a Distant Horizons class (on the first world of a session it did, just as the server's first Distant Horizons message arrived, and that message was lost: no distant terrain from the server), and the caches keyed by name are emptied only before the next world starts.

**Measured:** offline on Distant Horizons' own classes through its real world change: before the fix all five caches kept the old world's entries, the next world's plains resolved to the old world's biome and that biome was never freed; with the fix every cache was empty after the unload, the next world got its own entries and the old biome was garbage collected.

---

### distanthorizons_join_config_resend

**Since:** 1.0.34 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`SharedApiJoinConfigResendMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_c2/SharedApiJoinConfigResendMixin.java)

**Distant Horizons: a server reply lost while joining is asked for again, so distant terrain streams in from the server.** When joining a server, Distant Horizons sends its settings to the server while it creates its client world, and only afterwards starts the threads that handle the server's messages. A reply that arrives in between is dropped (a bare "warn" line in the log). That reply is the only one that tells Distant Horizons the server can send distant terrain, so without it only the chunks along the player's own path get distant terrain. Once those threads exist, the settings are sent again if no reply was handled yet; the server answers every time, and that answer is handled. When the first reply was only late, the same settings simply arrive twice. Singleplayer is not affected.

**Measured:** a dedicated server with a large pack, three joins per case with Distant Horizons 3.3.2. With the client held 3 s at login, so that the server registers it first (the order that loses the reply): switch off, the reply was lost in 2 of 3 joins, and in both Distant Horizons asked the server for no distant terrain; switch on, it was lost in 3 of 3 joins and all 3 handled the answer to the second sending 8-9 ms after Distant Horizons started. Without the hold the first reply came 0.7-1.6 s after the start, so the settings were sent and answered twice in all 3 joins, and all 3 got full support from the server.

---

### distanthorizons_unlocked_output_stream

**Since:** 1.0.36 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`UnlockedOutputStreamMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_streams/UnlockedOutputStreamMixin.java)

**Distant Horizons LOD saving without a lock per byte.** Every LOD blob Distant Horizons saves (column data, edges, generation steps, id map) is written into a plain java.io.ByteArrayOutputStream, mostly one varint byte at a time, and every single write takes that stream's monitor. The stream DH creates is now a ByteArrayOutputStream subclass with the same buffer, growth and bounds rules but no monitor. DH writes and closes it on one thread inside one method and nothing else touches it, so the saved bytes are the same bytes. The saving-side partner of distanthorizons_unlocked_byte_stream.

**Idea:** ours

**Measured:** DH's own DTO building on 840 real LOD sections of a pack world, 11 interleaved rounds (Core Ultra 9 285K): 1240 -> 919 us per section with Z_STD_BLOCK (-26%; a second run on a busier worker 2502 -> 2186 us), 1050 -> 750 us uncompressed (-29%); every blob byte identical in all four compression modes (2.24 million checks, 0 differences)

---

### distanthorizons_tint_neighbour_index

**Since:** 1.0.36 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`TintColumnsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_tint/TintColumnsMixin.java)

**Distant Horizons tint blending without re-deriving positions.** For the nearest LODs Distant Horizons blends each tinted point's biome colour over its 49 neighbouring columns, and every one of those lookups rebuilds the same position maths (packed section positions, four corner checks, a new block position object, the relative column). The lookup now does the data-source part once per tinted point with DH's own methods and the per-block part with DH's exact integer arithmetic, then reads and scans the column exactly as DH does, so every answer is DH's answer; unusual detail levels go to DH's own method.

**Idea:** ours

**Measured:** 1.66 million lookups at every detail level and coordinate edge plus 28,800 tinted points, 0 differences; 105 -> 77 ns per lookup (-27%) and DH's tryGetBlockTint 5.2 -> 4.3 us per tinted point (-18%) (Core Ultra 9 285K)

---

### distanthorizons_save_folder_weak_keys

**Since:** 1.0.46 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`SaveStructureWeakKeysMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_level_wrappers/SaveStructureWeakKeysMixin.java)

**Free old worlds from Distant Horizons' save folder map.** On a server, Distant Horizons remembers the save folder of every level it loads in a map that is emptied only when you leave the server. Each entry keeps the level's wrapper, and the wrapper keeps the whole old world (its ClientLevel with the player, chunks and entities), so every dimension change left one more world in memory. The map now holds the wrappers weakly and the folders as before: while Distant Horizons still uses a level it gets the very same folder object, computed once, and an old level it no longer uses can be freed. No entry is removed, so the "Started DHLevel ... with saves at" log line reads exactly the same.

**Idea:** ours

**Measured:** offline on Distant Horizons 3.3.2's own classes (Core Ultra 9 285K), 6 dimension changes overworld/nether: old worlds still in memory 6 of 6 as shipped, 1 of 6 with this switch alone, 0 of 6 together with distanthorizons_keyed_level_pins; every folder, folder object, failure and log text the same as shipped; a folder lookup takes 5.8 ns as shipped and 6.9-7.5 ns now (Distant Horizons makes two per level load).

---

### distanthorizons_keyed_level_pins

**Since:** 1.0.46 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`ClientLevelKeyedPinsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_level_wrappers/ClientLevelKeyedPinsMixin.java), [`KeyedLevelCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_level_wrappers/KeyedLevelCacheMixin.java)

**Free old worlds from Distant Horizons' keyed level cache.** On a server with Distant Horizons, every client level gets a server-keyed wrapper, cached per level in a weak map. The wrapper holds its level, so the weak entry never clears: the last world of every other dimension stayed in memory until you went back there (with space travel, one per planet visited). The wrapper is now attached to its level instead of being held by the cache: the cache answers with the same wrapper for as long as the level is in use, and level and wrapper are freed together once nothing else uses them.

**Idea:** ours

**Measured:** offline on Distant Horizons 3.3.2's own classes (Core Ultra 9 285K): after 6 dimension changes 1 old world was still held by this cache as shipped, 0 with the switch; every lookup returns the same wrapper as shipped; 15.8-16.0 ns per lookup as shipped, 16.0-16.4 ns now, 0 bytes either way.

---

### distanthorizons_light_section_lock_skip

**Since:** 1.1.0 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** change

**Mixin:** [`LightSectionLockSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_light_check/LightSectionLockSkipMixin.java)

**Distant Horizons: light sections skip their thread-check lock.** Distant Horizons stores the light of every chunk it turns into LOD data in sections, and every single light value it reads or writes takes and releases a lock first. The lock is not there to wait for anything: when it is already taken, Distant Horizons throws an error, to catch its own code using one section from two threads at once. In this pack the lock was a fifth to a quarter of the LOD builder thread's time. With the switch the light values are read and written without the lock.

**Trade-off** (off by default): a light section used from two threads at once (a Distant Horizons bug) is no longer reported with an error, and that bug can then do damage unnoticed: the section's light can collapse to one wrong value, or two threads can hand the same light array back to Distant Horizons' pool, so that two sections overwrite each other's light and the wrong light is saved into the LOD data.

**Idea:** ours

**Measured:** recorded with JFR while a dedicated server pregenerated squares in the Nether, on the Moon and on Mars (an otherwise idle Ryzen 9 3900X (12 cores, 32 GB)): the lock calls were 22 %, 34 % and 31 % of Distant Horizons' LOD builder thread without the switch and 0 % with it, time the thread spends building LOD data instead. No error in any run with the switch on.

**Ships switched off.** Set the key to `true` to use it.

---

### distanthorizons_texture_registry_reads

**Since:** 1.1.1 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`TextureRegistryPublishMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_texture_reads/TextureRegistryPublishMixin.java), [`FaceTileIdsReadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_texture_reads/FaceTileIdsReadMixin.java), [`TileCountReadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_texture_reads/TileCountReadMixin.java)

**Distant Horizons: LOD textures are looked up without waiting for a lock.** With textured LODs on (Distant Horizons' default), every data point of every nearby LOD section asks one shared table which textures its faces use, and the game's render thread asks the same table on every frame how many textures exist. Each question takes the table's lock. The LOD loader threads ask up to tens of thousands of times per section, so the render thread regularly waits behind them. With the switch the table also publishes its contents for readers, and these two questions read that copy instead of taking the lock. New textures are still registered under Distant Horizons' own lock and get the same numbers, and the same textures are uploaded before anything that uses them is drawn.

**Idea:** ours

**Measured:** a flight of 114 s over new terrain in a new world, client in this pack (about 520 mods, Tectonic terrain, C2ME) with shaders, on an otherwise idle Ryzen 9 3900X (12 cores, 32 GB) with an RTX 3080, one run per setting: without the switch the render thread waited 13 times for 10 ms or more for this lock (0.3 s) and the LOD loader threads 1.1 s; with it nothing waited for it, and all 22.6 million lookups were answered from the published copy. Two runs that asked both ways compared 19.0 and 26.5 million lookups and found 0 differences.

**On Distant Horizons 3.4.1**, which replaced the texture table this switch reads, the switch is skipped until a later release supports 3.4. It works on Distant Horizons 3.3.2, the build it was written for.

---

### distanthorizons_light_source_palette

**Since:** 1.1.4 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`LightSourceScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_chunk_lod/LightSourceScanMixin.java)

**Distant Horizons: a chunk's light sources are found by kind of block.** For every changed chunk Distant Horizons asks for all light sources in it and in the eight chunks around it. The game answers by asking all 4,096 blocks of each section that could hold one, and with lava and glowing plants in the caves that is most sections. With the switch each kind of block is asked once; only blocks whose light depends on their place are asked one by one. The same places come out, in the same order.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X, real chunk classes, world height -64 to 832: with this switch and the next three a changed chunk took 2.8 instead of 9.4 ms on land, 2.5 instead of 8.2 ms in the ocean, 5.2 instead of 21.7 ms in high mountains and 3.6 instead of 14.5 ms in terrain like the Nether's. Recorded with JFR while a dedicated server pregenerated 2 x 1,024 new chunks in this pack (about 520 mods, Tectonic terrain, C2ME), two runs per setting on a Core Ultra 9 285K (24 cores, 64 GB) that had other work to do as well: with these four and the switch for saved sections Distant Horizons' threads fell from 9.4 % to 6.2 % of the server's CPU samples. Server runs that searched both ways compared 50,692 searches and found 0 differences.

---

### distanthorizons_block_light_reach

**Since:** 1.1.4 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BlockLightReachMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_chunk_lod/BlockLightReachMixin.java)

**Distant Horizons: light that cannot reach a chunk is not worked out for it.** To light a changed chunk, Distant Horizons spreads the light of nine chunks and keeps the middle one. Light loses at least one step per block, so most of what comes from the other eight ends before it gets there. With the switch that part is left out, and the rest is spread in plain arrays. The chunk's light is the same, block by block.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X, real chunk classes, world height -64 to 832: with the switch before this one, a chunk's light took 1.6 instead of 6.2 ms on land, 1.5 instead of 5.1 ms in the ocean and 3.4 instead of 14.8 ms in high mountains. Server runs that worked it out both ways compared the light of 5,954 chunks and found 0 differences.

---

### distanthorizons_chunk_update_snapshot

**Since:** 1.1.4 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ChunkCopyColumnsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_chunk_lod/ChunkCopyColumnsMixin.java), [`ChunkCopyQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_chunk_lod/ChunkCopyQueueMixin.java)

**Distant Horizons: a changed chunk is read once instead of block by block, several times.** When a chunk changes, Distant Horizons finds its highest blocks, works out a number that tells whether anything changed, and turns it into columns for the distant view. Each step fetches every block one by one. With the switch the chunk is read once and all steps work from that copy. Heights, number and columns are the same.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X, real chunk classes, world height -64 to 832: the columns of a land chunk took 0.24 instead of 1.96 ms, its heights and its number 0.25 instead of 0.65 ms. Server runs that worked them out both ways compared 27,287 results and found 0 differences.

---

### distanthorizons_section_update_changed_columns

**Since:** 1.1.4 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`SectionUpdateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_chunk_lod/SectionUpdateMixin.java), [`SkyLightResetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_chunk_lod/SkyLightResetMixin.java)

**Distant Horizons: only the changed part of a distant section is looked through again.** Each changed chunk is merged into a section of 16 chunks, and then Distant Horizons looks through the whole section for blocks nobody can see and numbers its block types again, point by point. With the switch it only looks at columns that changed or have a changed neighbour, and looks each block type up once. The sections are the same.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X, real chunk classes, world height -64 to 832: this step took 0.47 instead of 0.89 ms per changed land chunk and 0.74 instead of 1.38 ms in high mountains. Server runs that looked at every column anyway compared 11.9 million of them and found 0 differences.

---

### distanthorizons_saved_lod_direct_read

**Since:** 1.1.4 · **Target:** Distant Horizons 3.3.2 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`KnownEntriesResetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_chunk_lod/KnownEntriesResetMixin.java), [`SavedSectionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_chunk_lod/SavedSectionMixin.java)

**Distant Horizons: saved distant sections are read straight from their bytes.** Sections of the distant view that come from the disk were read byte by byte through a stream, and the text of each block type was taken apart and looked up again in every section. With the switch the bytes are read directly, and block types seen before are known by their bytes. The sections are the same.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X: 0.72 instead of 1.03 ms per saved section. Server runs that read both ways compared 8,400 sections and found 0 differences.

---

### distanthorizons_fog_color_once

**Since:** 1.1.4 · **Target:** Distant Horizons 3.3.2 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`FogColorCallMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_frame/FogColorCallMixin.java), [`FogColorWatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_frame/FogColorWatchMixin.java)

**Distant Horizons: the fog colour is worked out once per frame instead of four times.** Every level-of-detail pass (solid and see-through, for the picture and for the shader pack's shadow map) has the game work out the fog colour again: biome colours around the camera, sky, weather and an event many mods listen to. Within one frame the answer is the same. With the switch the work is done once and its result stands until something else changes the fog colour. Under water, in a dimension whose fog changes from call to call (The Bumblezone), or with a mod installed whose part in the fog colour has not been checked, nothing is left out.

**Idea:** ours

**Measured:** recorded with JFR in this pack with a large shader pack (about 520 mods, 1920x1080, a Ryzen 9 3900X with an RTX 3080), standing at a base, beside a ship and in flight: the fog colour for Distant Horizons fell from 1.2 % to 0.5 % of the render thread's samples, in flight from 2.0 % to 0.8 %. A game run that worked it out every time anyway compared 100,000 calls and found 0 differences.

---

### distanthorizons_hidden_clouds

**Since:** 1.1.4 · **Target:** Distant Horizons 3.3.2 with Oculus 1.8.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`HiddenCloudsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/distanthorizons_frame/HiddenCloudsMixin.java)

**Distant Horizons: clouds a shader pack hides are no longer prepared.** Distant Horizons keeps its clouds as 363 boxes and works out place, colour and visibility of each one several times per frame. A shader pack with its own clouds switches them off, but only after that work. With the switch a hidden cloud is not prepared at all. As soon as the clouds are wanted again they are back. Beacon beams and other mods' boxes are untouched.

**Idea:** ours

**Measured:** recorded with JFR in this pack with a large shader pack (about 520 mods, 1920x1080, a Ryzen 9 3900X with an RTX 3080), standing at a base, beside a ship and in flight: getting the hidden clouds ready took 0.4 % of the render thread's samples, in flight 0.7 %; with the switch 0. A game run that asked for every hidden cloud group anyway checked 1 million of them and found none that would have been drawn.
