# Oculus

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Twenty-five client-side controls for **Oculus 1.8.0** (the Forge port of Iris). They remove repeated work inside the shader pipeline: vertex conversion, uniform and sampler bookkeeping, shadow-frustum construction and the batched-entity-rendering order manager. Apart from one fix, none of the controls before 1.0.49 changes what a shader receives or draws; every one of them was verified against real GL state or bit-for-bit output comparisons. Since 1.0.36 entity vertices in Oculus's shader layout are written in one step, and the fix gives text drawn through Embeddium the normal, tangent and mid-texture data of its own vertices. Since 1.0.49 five trade-offs ship switched off: four save work in the shadow pass by leaving banner patterns, enchantment glint, name tags and sign text out of the shadow map (coloured shadows lose the pattern and glint tints, and text casts no letter-shaped shadows), and one keeps the game's own entity buffers on frames that use no shader pack (where see-through parts of different entities overlap, they can be drawn in another order). Since 1.1.3 the quads of a mob's model are written into the vertex buffer whole. Since 1.1.4 a change of dimension with a shader pack is much shorter: the finished shader texts are kept in a file, the pack's textures stay on the graphics card and its block numbers are kept. Programs the graphics driver has not had yet are compiled on several threads (Windows with an NVIDIA card), and the memory of the shader parser is given back.

| Key | Patched | Since | Result |
|---|---|---|---|
| [`oculus_entity_vertex_reuse`](#oculus_entity_vertex_reuse) | `ModelToEntityVertexSerializer.serialize` | 1.0.4 | −31…34 % per quad batch |
| [`oculus_program_traversal`](#oculus_program_traversal) | `ProgramUniforms`, `ProgramSamplers` | 1.0.4 | −7…9 % per program update |
| [`oculus_shadow_edge_vectors`](#oculus_shadow_edge_vectors) | `AdvancedShadowCullingFrustum.addEdgePlane` | 1.0.6 | cold-path allocation only |
| [`oculus_empty_sampler_fast_return`](#oculus_empty_sampler_fast_return) | `IrisRenderSystem.unbindAllSamplers` | 1.0.8 | 35.04 → 1.39 ns when empty |
| [`oculus_primitive_uniform_locations`](#oculus_primitive_uniform_locations) | `CustomUniforms.push` | 1.0.12 | −36.8 % with 24 uniforms |
| [`oculus_empty_transparency_graphs`](#oculus_empty_transparency_graphs) | `GraphTranslucencyRenderOrderManager.getRenderOrder` | 1.0.12 | −79.9 % with empty graphs |
| [`oculus_primitive_buffer_affinities`](#oculus_primitive_buffer_affinities) | `FullyBufferedMultiBufferSource` affinities | 1.0.14 | −51…55 % per lookup |
| [`oculus_reuse_empty_graphs`](#oculus_reuse_empty_graphs) | `GraphTranslucencyRenderOrderManager.reset` | 1.0.14 | 166.37 → 16.38 ns, 808 → 0 B |
| [`oculus_phase_labels`](#oculus_phase_labels) | `IrisRenderingPipeline.setPhase` | 1.0.21 | 32 → 1.4 ns per phase change |
| [`oculus_dh_instance_lookup`](#oculus_dh_instance_lookup) | `LodRendererEvents.getInstance` | 1.0.23 | no `Optional` chain per DH render event |
| [`oculus_shadow_search_replay`](#oculus_shadow_search_replay) | `MixinAdvancedShadowCullingFrustum, MixinBoxCullingFrustum` | 1.0.30 | shadow pass 60-68 % less time per still-view search |
| [`oculus_shadow_outline_discard`](#oculus_shadow_outline_discard) | `ShadowRenderer, MixinRenderBuffers` | 1.0.30 | outline buffer stays at its first-pass size (2 MB → 4 MB after 60 passes before) |
| [`oculus_entity_vertex_direct`](#oculus_entity_vertex_direct) | `BufferBuilder, VertexConsumer` | 1.0.36 | 61.5 → 56.8 ns per entity vertex with a shader pack |
| [`oculus_glyph_extended_vertex_fix`](#oculus_glyph_extended_vertex_fix) | `GlyphExtVertexSerializer, QuadViewEntity` | 1.0.36 | fix: text vertices get the normal, tangent and mid-texture data of their own quad |
| [`oculus_shadow_skip_banner_patterns`](#oculus_shadow_skip_banner_patterns) | `BannerRenderer, IrisApi` | 1.0.49 | skips only while Oculus draws the shadow map (offline check); frame time saved depends on the shader pack |
| [`oculus_shadow_skip_name_tags`](#oculus_shadow_skip_name_tags) | `EntityRenderer, IrisApi` | 1.0.49 | skips only while Oculus draws the shadow map (offline check); frame time saved depends on the shader pack |
| [`oculus_shadow_skip_sign_text`](#oculus_shadow_skip_sign_text) | `SignRenderer, IrisApi` | 1.0.49 | skips only while Oculus draws the shadow map (offline check); frame time saved depends on the shader pack |
| [`oculus_shadow_skip_item_glint`](#oculus_shadow_skip_item_glint) | `ItemStack, RenderSystem` | 1.0.49 | skips only in the render thread's shadow pass (offline check); frame time saved depends on the shader pack |
| [`oculus_vanilla_buffers_without_shaders`](#oculus_vanilla_buffers_without_shaders) | `MixinLevelRenderer, MixinRenderBuffers` | 1.0.49 | never chose the game's buffers for a frame that then used a shader pack (18,791 random frames, offline) |
| [`oculus_entity_quad_direct`](#oculus_entity_quad_direct) | `BufferBuilder, VertexConsumer` | 1.1.3 | 464 → 283 ns per EMF quad, 322 → 110 ns per GeckoLib quad |
| [`oculus_shader_text_saved`](#oculus_shader_text_saved) | `TransformPatcher, VanillaParameters` | 1.1.4 | 6.1 → 0.9 s per world with the next three controls |
| [`oculus_parser_memory_freed`](#oculus_parser_memory_freed) | `PipelineManager, TransformPatcher` | 1.1.4 | 956 → 14 MB kept after three worlds |
| [`oculus_custom_textures_kept`](#oculus_custom_textures_kept) | `CustomTextureManager, NativeImageBackedCustomTexture` | 1.1.4 | 0.95 s → at most 4 ms per later world |
| [`oculus_block_ids_kept`](#oculus_block_ids_kept) | `BlockMaterialMapping, WorldRenderingSettings` | 1.1.4 | 0.2-0.45 s → 0 per change of world |
| [`oculus_parallel_program_compile`](#oculus_parallel_program_compile) | `IrisRenderingPipeline, ShaderCreator` | 1.1.4 | 27.8 → 8.2 s for shaders the driver has not had |

All are **CLIENT** only; a dedicated server never loads these classes. Every switch fingerprints the Oculus 1.8.0 methods it touches; another Oculus build is left untouched with one `WARN`.

---

### oculus_entity_vertex_reuse

**Since:** 1.0.4 · **Script (1.0.19 and earlier):** `furious4-ModelToEntityVertexSerializer.js`
**Patched:** `net.irisshaders.iris.compat.sodium.impl.vertex_format.ModelToEntityVertexSerializer.serialize`
**Mixin (since 1.0.20):** [`EntityVertexSerializerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/EntityVertexSerializerMixin.java)

**What upstream did.** When Embeddium's model vertices are converted to Oculus' entity vertex format, the serializer re-read the UVs, the shader ids and the runtime stride **for every vertex of a quad**, and copied each vertex through a generic `memCopy`.

**What the patch does.** Reads those values once per quad and reuses them for its four vertices, and copies the fixed 36-byte vertex directly. The original `memCopy` is kept for overlapping ranges.

**What stays the same.** Float addition order, tangent math, the 56-byte runtime stride, every attribute and every padding byte. Random raw inputs, partial counts and overlapping buffers produced equal output.

**Measured.** vertex-4 **60.30 → 41.76 ns (−30.7 %)**, vertex-64 969.72 → 648.79 ns (−33.1 %), vertex-256 3,920.09 → 2,599.90 ns (−33.7 %), with zero allocation both ways.

**Since 1.0.30.** Works together with Accelerated Rendering, which moves three of these offsets: its change now applies on top of this patch. Before, the two crashed the game when entities were drawn with shaders on.

---

### oculus_program_traversal

**Since:** 1.0.4 · **Scripts (1.0.19 and earlier):** `furious4-ProgramUniforms.js`, `furious4-ProgramSamplers.js`
**Patched:** `net.irisshaders.iris.gl.program.ProgramUniforms.updateStage` / `removeListeners` and `ProgramSamplers.update` / `removeListeners`
**Mixins (since 1.0.20):** [`ProgramSamplersTraversalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/ProgramSamplersTraversalMixin.java), [`ProgramUniformsTraversalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/ProgramUniformsTraversalMixin.java)

**What upstream did.** On every shader program change, the uniform and sampler updates iterated Guava `ImmutableList`s through temporary iterators.

**What the patch does.** Indexes the same immutable lists in order. Mutable initializer lists keep their iterator traversal, because their contract differs.

**What stays the same.** Every uniform update, listener reset, timing guard, active-program assignment and texture-state restoration.

**Measured.** uniforms-0 3.69 → 3.45 ns, uniforms-1 7.39 → 6.52 ns (24 → 0 B), uniforms-16 75.72 → 69.19 ns (−8.6 %), uniforms-64 312.24 → 288.62 ns (−7.6 %). A small, per-program-switch saving.

---

### oculus_shadow_edge_vectors

**Since:** 1.0.6 · **Script (1.0.19 and earlier):** `furious6-AdvancedShadowCullingFrustum.js`
**Patched:** `net.irisshaders.iris.shadows.frustum.advanced.AdvancedShadowCullingFrustum.addEdgePlane`
**Mixin (since 1.0.20):** [`ShadowEdgePlaneMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/ShadowEdgePlaneMixin.java)

**What upstream did.** Building the advanced shadow frustum allocated two `Vector3f` cross products per edge plane.

**What the patch does.** Reuses two private truncated vectors after their original values are no longer needed.

**What stays the same.** The JOML operations, getter order, plane insertion, every culling decision, and the Distant Horizons and Embeddium adapters that hook this class.

**Measured.** Interpreted edge probe 323.20 → 297.13 ns and 176 → 128 B; the warmed complete constructor was 222.50 → 218.29 ns with equal allocation (1,456 B). The benefit is limited to the path before JIT compilation; it is kept because it is exact and free once warm.

---

### oculus_empty_sampler_fast_return

**Since:** 1.0.8 · **Script (1.0.19 and earlier):** `furious8-samplers.js`
**Patched:** `net.irisshaders.iris.gl.IrisRenderSystem.initRenderer`, `bindSamplerToUnit`, `unbindAllSamplers`
**Mixin (since 1.0.20):** [`SamplerCleanupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/SamplerCleanupMixin.java)

**What upstream did.** `unbindAllSamplers` scanned every texture unit's cached sampler even when the cache was already empty, which is the common case between passes.

**What the patch does.** A private, conservative flag records that a non-zero sampler *may* be bound: it is set on a successful cache write, and cleared on renderer initialisation and after a complete cleanup. When the flag is clear a small guard returns immediately; otherwise it calls an exact copy of the original cleanup body. A failed cleanup keeps the flag conservative (set), so nothing can be skipped wrongly.

**What stays the same.** Every OpenGL call, cache write and error behaviour of the occupied case, and the binding cache's treatment of external GL calls.

**Measured.** Empty sampler cleanup **35.04 → 1.39 ns** wall (thread CPU 34.72 → 2.48 ns); the occupied path (bind one sampler and clear) is unchanged at 353.15 → 355.20 ns. Verified with 3,000 sampler patterns using actual OpenGL binding queries, repeated clears, invalid indices and renderer re-initialisation.

---

### oculus_primitive_uniform_locations

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-uniforms.js`
**Patched:** `net.irisshaders.iris.uniforms.custom.CustomUniforms.push`
**Mixin (since 1.0.20):** [`CustomUniformsPushMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/CustomUniformsPushMixin.java)

**What upstream did.** Custom-uniform upload invoked `Object2IntMap.forEach(BiConsumer)`. With the fastutil 8.5.9 that Minecraft bundles, that adapts each primitive location through an `Integer` box and a callback adapter for every uniform, every push.

**What the patch does.** Uses `Object2IntMaps.fastForEach` and `Entry.getIntValue()` to feed the same `CachedUniform.pushIfChanged(int)` call. For Oculus' own `Object2IntOpenHashMap` this is the same fast-entry visitation in the same order; unknown map implementations keep the original call. This is separate from `oculus_program_traversal`, which covers the built-in uniform lists.

**What stays the same.** Uniform order, locations, dirty flags and values; real shader uniform values matched in the native fixture, including null keys, collisions, arbitrary integer values and callback failure order.

**Measured.** uniforms-0 28.30 → 21.92 ns (−22.6 %, 48 → 24 B); uniforms-24 **193.05 → 122.00 ns (−36.8 %, 408 → 0 B)**.

---

### oculus_empty_transparency_graphs

**Since:** 1.0.12 · **Script (1.0.19 and earlier):** `furious10-graphs.js`
**Patched:** `net.irisshaders.batchedentityrendering.impl.ordering.GraphTranslucencyRenderOrderManager.getRenderOrder`
**Mixin (since 1.0.20):** [`TransparencyGraphOrderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/TransparencyGraphOrderMixin.java)

**What upstream did.** The batched-entity-rendering order manager keeps one dependency graph per transparency category (six) and topologically sorts each one to decide draw order. It processed all six even when a graph had no vertices, allocating the feedback sets, sort lists and result appends for nothing.

**What the patch does.** Skips the feedback-set / topological-sort / append block **only for zero-vertex graphs**. Populated graphs, including cyclic ones, run the unchanged algorithm with cycle removal, in the same category order, producing the same fresh mutable result list.

**Measured.** graphs-0 (all six empty) **279.94 → 56.27 ns (−79.9 %, 1,184 → 32 B)**; graphs-6 (all populated) 5,512.18 → 5,142.42 ns (−6.7 %, 20,776 → 20,008 B). Populated-graph timing varied between runs; the reliable saving is the empty work. Tested with Oculus' actual bundled Ithaka graph classes.

---

### oculus_primitive_buffer_affinities

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** `furious14-affinities.js`
**Patched:** `net.irisshaders.batchedentityrendering.impl.FullyBufferedMultiBufferSource` (the `affinities` map and its `getBuffer` path)
**Mixin (since 1.0.20):** [`BufferAffinitiesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/BufferAffinitiesMixin.java)

**What upstream did.** Oculus assigns render types to 32 existing segmented builders through an access-ordered `LinkedHashMap<RenderType, Integer>`. The map is cleared after preparation and repopulated every frame, allocating linked entries and boxed integers again; full-map eviction also called `remove` after an iterator had already removed the entry.

**What the patch does.** Replaces that private bookkeeping map with fastutil's `Object2IntLinkedOpenHashMap`: `getAndMoveToLast` for access-ordered hits, a missing-value sentinel outside 0–31, and `removeFirstInt` for eviction. It preserves **object** equality (not identity), access order, builder-number assignment, the 32-entry bound and the existing clear point; the actual builders are untouched. Entity Texture Features injects into the surrounding `getBuffer`; those input and return hooks remain intact and the production method with them passes separate output tests.

**Measured** (normalised per lookup; raw rows measured batches of 16 or 64): 16 active keys **53.20 → 23.99 ns (−54.9 %)**; 64-key churn 262.69 → 128.13 ns (−51.2 %, 52 → 0 B). The research model compared 100,000 mixed hits, misses, evictions and clears including null keys, equal-but-distinct keys and deliberate hash collisions; the native fixture verified LRU equality and order.

---

### oculus_reuse_empty_graphs

**Since:** 1.0.14 · **Script (1.0.19 and earlier):** a coordinated extension inside `furious10-graphs.js` (the file checks this switch separately from `oculus_empty_transparency_graphs`; all four on/off combinations were tested)
**Patched:** `GraphTranslucencyRenderOrderManager.reset`
**Mixin (since 1.0.20):** [`TransparencyGraphResetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/TransparencyGraphResetMixin.java)

**What upstream did.** `reset()` discarded all six category graphs and constructed six replacements every time, even when none contained a vertex, and cloned `TransparencyType.values()` on each reset.

**What the patch does.** Keeps an existing graph when it is empty and constructs a fresh one for every non-empty category, iterating a private fixed enumeration of the six categories. Occupied categories therefore still get fresh graphs; no enlarged graph from a past scene is retained.

**What stays the same.** `begin`, group boundaries, edge weights, ordering and `currentTypes` behaviour; cyclic graphs, repeated resets and subsequent reuse were tested with the bundled graph implementation.

**Measured.** All-empty graph reset **166.37 → 16.38 ns (−90.2 %), 808 → 0 B**.

---

### oculus_phase_labels

**Since:** 1.0.21 · **Mixin:** [`PhaseLabelMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/PhaseLabelMixin.java) · **Helper:** [`bons.furious.patch.oculus.PhaseLabels`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/oculus/PhaseLabels.java)
**Patched:** `net.irisshaders.iris.pipeline.IrisRenderingPipeline.setPhase`

**What upstream did.** `setPhase` runs whenever the render state changes phase (entities, block entities, particles, terrain layers, sky: hundreds of times a frame) and rebuilt the phase's GL debug-group label each time with `toLowerCase`, `replace` and `capitalize`.

**What the patch does.** Builds the 24 labels once, with the same expression, and issues the same `popGroup` / `pushGroup` calls in the same order. The method body is otherwise Oculus' own (LGPL-3.0).

**What stays the same.** All 24 labels (checked in the 1.0.21 client run against the original expression) and the debug-group calls.

**Measured.** 32 → 1.4 ns per phase change; 0.14 % / 0.06 % of the render thread in two client profiles.

---

### oculus_dh_instance_lookup

**Since:** 1.0.23 · **Mixin:** [`DhInstanceLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus/DhInstanceLookupMixin.java)
**Patched:** `net.irisshaders.iris.compat.dh.LodRendererEvents.getInstance` (with `PipelineManager.getPipeline` / `getPipelineNullable` and `DHCompat.getInstance` fingerprinted)

**What upstream did.** Every Distant Horizons render event Oculus handles looked up its shader compatibility object through a chain of two or three `Optional` objects.

**What the patch does.** The same lookup with plain null checks, returning the same object in every case. The method body is otherwise Oculus' own (LGPL-3.0).

**What stays the same.** The instance: in game it matched the original lookup with shaders on, off and reloaded.

**Measured.** No more `Optional`s on that path, which was 3.3 MB/s of render-thread allocation in review 8.

---

### oculus_shadow_search_replay

**Since:** 1.0.30 · **Target:** Oculus 1.8.0 (Minecraft 1.20.1) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ShadowFrustumMarkerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/embeddium_search/ShadowFrustumMarkerMixin.java)

**The section search replay also serves Oculus's shadow pass.** Lets embeddium_search_replay replay the shadow pass's search too. Oculus's shadow frusta answer the visibility test from their own numbers only, which this switch's fingerprints confirm for Oculus 1.8.0, and the replay keys those numbers bit for bit. The shadow frustum follows the sun, which moves at most once per game tick, so with a still view the shadow search replays between ticks (two to four of every five frames at 60-100 FPS). Nothing in Oculus changes; with another Oculus build the shadow pass searches as before.

**Idea:** Iris's draft to skip the shadow-pass search, idea text only

**Measured:** in the embeddium_search_replay harness with all six Oculus shadow frusta, 0 mismatches; shadow pass 60-68% less time per still-view search (hot 65 -> 21 us, cold 193 -> 78 us)


---

### oculus_shadow_outline_discard

**Since:** 1.0.30 · **Target:** Oculus 1.8.0 (with or without ImmediatelyFast 1.5.5) · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`ShadowOutlineDiscardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_outline/ShadowOutlineDiscardMixin.java), [`OutlineSourceAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_outline/OutlineSourceAccessor.java), [`BufferSourceAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_outline/BufferSourceAccessor.java)

**Shader shadow pass outline discard.** Oculus renders the shadow pass with its own render buffers, and nothing ever ends their outline batch. Armor renderers that pick the outline buffer themselves (GeckoLib 4.8.4 and AzureLib armor: Ars Nouveau, Mowzie's Mobs, Fantasy Armor, Goblin's Tyranny and more) write a glowing wearer's outline into it on every shadow pass, so it grows without limit (with ImmediatelyFast) or is later drawn into the shadow buffers (without it). The switch ends that pending outline batch at the end of each shadow pass without drawing it: what ending the batch does, minus the draw. The main pass, which draws the real glow outline from its own buffers, is untouched.

**Idea:** ImmediatelyFast 1.6.9 / 1.8.5 (shadow pass outline buffer clearing), idea text only

**Measured:** reproduced offline (600 outline quads per pass: 144,000 vertices and 2 MB -> 4 MB after 60 passes, on both the vanilla and the ImmediatelyFast buffer source); with the switch the buffer stays at its first-pass size and the next pass writes the same bytes as a fresh buffer (925 checks, 0 failures)

---

### oculus_entity_vertex_direct

**Since:** 1.0.36 · **Target:** Oculus 1.8.0 + Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EntityVertexDirectMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_entity_vertex/EntityVertexDirectMixin.java)

**Oculus: entity, item and block-entity vertices in Oculus's shader vertex layout are written in one step.** With a shader pack on, Oculus extends Minecraft's entity vertex layout to 56 bytes, so Minecraft's fast vertex write no longer applies: every entity, item and block-entity vertex drawn through a BufferBuilder goes element by element (position, colour, texture, overlay, light, normal), each step a call through interfaces that has many implementations in a big pack. For exactly that layout, at the start of a vertex, the switch writes the same values at the same offsets directly, with the same element steps, and then finishes the vertex as before, so Oculus's normal, tangent and id data and every other mod's end-of-vertex hook still run and the buffer bytes are identical; any other layout or state keeps the old path.

**Idea:** ours

**Measured:** one arm per JVM with the call sites already shared as in game, 8 JVM pairs: 61.5 -> 56.8 ns per vertex (faster in 8 of 8), 0 bytes either way; both arms interleaved in one JVM: 105.7 -> 63.8 ns and 48 -> 0 bytes per vertex (Ryzen 9 3900X). 400 random buffer sessions, 603,781 operations compared byte for byte with the old path: 0 differences (Core Ultra 9 285K and Ryzen 9 3900X).

---

### oculus_glyph_extended_vertex_fix

**Since:** 1.0.36 · **Target:** Oculus 1.8.0 (+ Embeddium 0.3.31) · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`GlyphExtSerializerFixMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_glyph_fix/GlyphExtSerializerFixMixin.java)

**Oculus: text drawn through Embeddium under a shader pack gets the normal, tangent and mid-texture data of its own vertices [FIX].** With a shader pack on, Oculus adds a normal, a tangent and the glyph's mid-texture coordinate to every text vertex (name tags, signs, map labels). On Embeddium's fast text path Oculus computes them from the bytes after the glyph quad and writes them into vertices 2-4 and into the slot after the quad, while vertex 1 keeps whatever was in the buffer (Embeddium reserves that slot, so nothing outside the buffer is written). The switch hands Oculus the quad's own last vertex for reading and writing, so all four vertices get exactly the bytes Oculus's own BufferBuilder path writes for the same glyph; positions, colours, texture coordinates, light and ids are untouched.

**Idea:** Oculus PR #760 (merged, unreleased), idea text only

**Measured:** 20,000 random glyph quads: all 20,000 differed from Oculus's own path before (25.9 bytes per quad, and every quad wrote into the next vertex slot), 0 after (Core Ultra 9 285K).

---

### oculus_shadow_skip_banner_patterns

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 and Oculus 1.8.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`BannerPatternShadowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/BannerPatternShadowMixin.java)

**Oculus: banner patterns left out of the shadow map.** While Oculus draws the shadow map, banners, banner items and shields render their whole pattern stack again: up to 16 layers that each repeat the flag model. With this on, only the base cloth is drawn into the shadow map; the normal view is unchanged. Without Oculus it does nothing.

**Trade-off** (off by default): pattern colours no longer tint coloured shadows; the shape of the shadow stays the same.

**Idea:** Collections Of Optimizations (oculus.skipBannerPatternsInShadowPass), idea text only

With Collections Of Optimizations: COO's oculus.skipBannerPatternsInShadowPass makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline, the decision follows Oculus's shadow-pass flag in every checked case (Ryzen 9 3900X); the frame time it saves depends on the shader pack and is measured in game.

**Ships switched off.** Set the key to `true` to use it.

---

### oculus_shadow_skip_name_tags

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) and Oculus 1.8.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`NameTagShadowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/NameTagShadowMixin.java)

**Oculus: name tags left out of the shadow map.** While Oculus draws the shadow map, every visible name tag is drawn twice more as text (a see-through pass and a normal one). With this on, name tags are left out of the shadow map; the normal view and the name tag event are unchanged. Without Oculus it does nothing.

**Trade-off** (off by default): name tags no longer cast letter-shaped shadows.

**Idea:** Collections Of Optimizations (oculus.skipNameTagsInShadowPass), idea text only

With Collections Of Optimizations: COO's oculus.skipNameTagsInShadowPass makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline, the decision follows Oculus's shadow-pass flag in every checked case (Ryzen 9 3900X); the frame time it saves depends on the shader pack and is measured in game.

**Ships switched off.** Set the key to `true` to use it.

---

### oculus_shadow_skip_sign_text

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 and Oculus 1.8.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`SignTextShadowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/SignTextShadowMixin.java)

**Oculus: sign text left out of the shadow map.** While Oculus draws the shadow map, every sign and hanging sign within shadow distance draws up to four lines of text per side again. With this on, sign text is left out of the shadow map; the sign boards still cast their shadows and the normal view is unchanged. Without Oculus it does nothing.

**Trade-off** (off by default): sign text no longer casts letter-shaped shadows.

**Idea:** Collections Of Optimizations (oculus.skipSignTextInShadowPass), idea text only

With Collections Of Optimizations: COO's oculus.skipSignTextInShadowPass makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline, the decision follows Oculus's shadow-pass flag in every checked case (Ryzen 9 3900X); the frame time it saves depends on the shader pack and is measured in game.

**Ships switched off.** Set the key to `true` to use it.

---

### oculus_shadow_skip_item_glint

**Since:** 1.0.49 · **Target:** Minecraft 1.20.1 (Forge 47.4.28) and Oculus 1.8.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`ItemGlintShadowMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/ItemGlintShadowMixin.java)

**Oculus: enchantment glint left out of the shadow map.** While Oculus draws the shadow map, every enchanted item and armour piece is drawn a second time with its glint layer. With this on, the glint layer is left out of the shadow map; the items themselves still cast their shadows, and other threads and the normal view are unchanged. Without Oculus it does nothing.

**Trade-off** (off by default): the enchantment sheen no longer tints coloured shadows; glint never writes depth, so the shape of the shadow stays the same.

**Idea:** Collections Of Optimizations (oculus.skipGlintInShadowPass), idea text only

With Collections Of Optimizations: COO's oculus.skipGlintInShadowPass makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline, the decision follows Oculus's shadow-pass flag on the render thread and never applies on another thread (Ryzen 9 3900X); the frame time it saves depends on the shader pack and is measured in game.

**Ships switched off.** Set the key to `true` to use it.

---

### oculus_vanilla_buffers_without_shaders

**Since:** 1.0.49 · **Target:** Oculus 1.8.0 · **Side:** CLIENT · **Kind:** change

**Mixin:** [`BatchedNoPackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_passes/BatchedNoPackMixin.java)

**Oculus: vanilla entity buffers while no shader pack is loaded.** Oculus routes all entity drawing through its batched buffers on every frame, also when no shader pack is loaded. With this on, a frame that is known to use no shader pack keeps the game's own entity buffers. With a shader pack, and on the first frame after a pack or dimension change, Oculus's batching stays. Without Oculus it does nothing.

**Trade-off** (off by default): without a shader pack, where see-through parts of different entities overlap they can be drawn in another order.

**Idea:** Collections Of Optimizations (oculus.skipBatchingWithoutShaders), idea text only

With Collections Of Optimizations: COO's oculus.skipBatchingWithoutShaders makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Oculus's own pipeline manager, the frame prediction never chose the game's buffers for a frame that then used a shader pack (18,791 random frames, Ryzen 9 3900X); the frame time it saves is measured in game.

**Ships switched off.** Set the key to `true` to use it.

---

### oculus_entity_quad_direct

**Since:** 1.1.3 · **Target:** Oculus 1.8.0 with Embeddium 0.3.31 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EntityQuadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_entity_quad/EntityQuadMixin.java)

**Oculus: mobs cost less with shaders on (whole quads written at once).** With a shader pack, a mob model that is drawn corner by corner puts every corner into the vertex buffer in nine small steps, and after each fourth corner Oculus reads the quad back to add its own data. The switch writes a whole corner at once and finishes the quad directly. The bytes in the buffer are the same as before, so the picture is the same. It serves every mod that draws this way (Entity Model Features, GeckoLib, Citadel, Lionfish API) and works on top of oculus_entity_vertex_direct. It steps aside for any other format, for a pending default colour and when it finds a hook of an unknown mod on one of the steps it replaces.

**Idea:** ours

**Measured:** outside the game, with model cubes from resource packs and oculus_entity_vertex_direct on both times: a quad of Entity Model Features 464 -> 283 ns and a quad of GeckoLib 322 -> 110 ns (Ryzen 9 3900X), 241 -> 128 ns and 206 -> 86 ns (Core Ultra 9 285K). 4.4 million vertices compared with the normal way, every byte the same. The gain in frames per second is not measured yet.

---

### oculus_shader_text_saved

**Since:** 1.1.4 · **Target:** Oculus 1.8.0 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`SavedPatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/SavedPatchMixin.java), [`SavedSourceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/SavedSourceMixin.java)

**Oculus: finished shader texts are kept in a file.** Entering a world makes Oculus prepare the shader pack's programs: every source goes through a preprocessor and a parser before the graphics driver gets it. With a large shader pack that takes seconds for each world, again after every start of the game. The result depends only on the sources and the settings, so it is kept in the game folder (bons_and_furious_cache/shader_texts.bin, at most 256 MB) and used the next time. A changed shader pack, option, driver or Oculus version is prepared anew. The file can be deleted at any time.

**Idea:** ours

**Measured:** this pack with a large shader pack (about 520 mods, 1920x1080) on a Ryzen 9 3900X with an RTX 3080, this switch and the next three together: the shaders of a world took 4.5 s while the file was still empty and 0.9 s after the next start of the game, instead of 6.1 s (average of eight worlds). The graphics driver knew all programs already; for those it does not know yet see oculus_parallel_program_compile. Ten changes of world: 1.5 instead of 3.8 s (median). Game runs that prepared every kept text again compared 6,076, a test harness 635,000 more, and found 0 differences.

---

### oculus_parser_memory_freed

**Since:** 1.1.4 · **Target:** Oculus 1.8.0 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`ParserForgetsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/ParserForgetsMixin.java), [`ParserLentMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/ParserLentMixin.java)

**Oculus: the shader parser's memory is given back when a world's shaders are ready.** To rewrite a shader pack's programs, Oculus reads them into large syntax trees and keeps the last 400 until the game is closed. With a large pack that has programs of its own for each world this grows by up to half a gigabyte per world you enter, to about three gigabytes, and nothing asks for them again. With the switch the trees go as soon as a world's programs are ready. The finished programs stay (oculus_shader_text_saved); without that switch this one does nothing. Later starts of the game find the finished programs in the file and need no trees.

**Idea:** ours

**Measured:** test harness, the programs of three worlds: 14 instead of 956 MB stayed in memory. This pack, the shaders of eight worlds prepared in one session, all four switches together: 5.4 instead of 8.8 GB in use afterwards. It saves memory; more frames were not measured.

---

### oculus_custom_textures_kept

**Since:** 1.1.4 · **Target:** Oculus 1.8.0 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`KeptTexturesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/KeptTexturesMixin.java), [`UnpackedAheadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/UnpackedAheadMixin.java), [`PackLoadedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/PackLoadedMixin.java), [`PipelineStandsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/PipelineStandsMixin.java)

**Oculus: a shader pack's textures stay on the graphics card when you change worlds.** Oculus throws all of a shader pack's own textures away when you leave a world, then unpacks and uploads the same files again for the next one. With the switch they stay on the graphics card and the next world uses them. Textures nobody needs any more are released when another shader pack is loaded, or as soon as a world is drawn without them (shaders off); in the main menu they wait for the next world. The unpacked copy in memory is freed after the upload.

**Idea:** ours

**Measured:** test harness on a Ryzen 9 5900X with this pack's shader pack: 0.2 s for the first world and at most 4 ms for every later one, instead of 0.95 s for each world. Game runs that read the kept textures back from the graphics card compared 288 of them with their files and found 0 differences.

---

### oculus_block_ids_kept

**Since:** 1.1.4 · **Target:** Oculus 1.8.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BlockIdsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/BlockIdsMixin.java)

**Oculus: the shader pack's block numbers are worked out once, not at every change of world.** A shader pack numbers blocks (block.properties). Oculus works the number of every block state out again for each world you enter and compares the result with the one it has. It cannot change while the shader pack stays loaded, so the switch keeps it.

**Idea:** ours

**Measured:** this pack on a Ryzen 9 3900X, ten changes of world: 0.2 to 0.45 s for each without the switch, nothing with it. Game runs that worked the numbers out again compared 22 sets of them (476,167 block states each) and found 0 differences.

---

### oculus_parallel_program_compile

**Since:** 1.1.4 · **Target:** Oculus 1.8.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ProgramsAheadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oculus_world_change/ProgramsAheadMixin.java)

**Oculus: shader programs the graphics driver has not had yet are compiled on several threads.** Every world has about ninety shader programs of its own, and the graphics driver turns them into code for the card one after the other. It keeps the results, so later starts are quick, but after a change of the shader pack, of one of its options, of Oculus or of the driver every world takes long once, and the game stands still. With the switch up to eight threads, each with a small hidden window, let the driver compile those programs side by side first; Oculus then makes its programs as always, and the driver has them ready. Which programs the driver has had is noted in bons_and_furious_cache/driver_programs.bin, which can be deleted at any time. Only on Windows with an NVIDIA card and at least six processor threads, and only together with oculus_shader_text_saved. When the driver does not give the game what the threads made (its shader cache may be off), the switch notices that and is not tried for a week.

**Idea:** ours

**Measured:** test program with the real driver on a Ryzen 9 5900X with an RTX 3080, the 68 different programs of one world: 4 to 6 s with eight threads instead of 20.5 s. This pack on a Ryzen 9 3900X with an RTX 3080, shaders the driver had never seen: 8.2 instead of 27.8 s for the shaders of the world you join, 9.5 instead of 26.3 s for the next world; 1 to 2 s after the next start of the game. While the list of known programs is still empty, a world whose programs the driver does know costs 0.9 s more, once.
