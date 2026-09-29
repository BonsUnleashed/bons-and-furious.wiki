# Distant Horizons and Ryoamic Lights

Three small, exact optimizations: two in **Distant Horizons 3.2.0-b** and one in **Ryoamic Lights 0.2.3+mc1.20.1**. The larger Distant Horizons work in this mod is not here but on [[Structures and world generation]]: the six generation-context fixes exist because content mods misbehave *inside Distant Horizons' generation regions*.

| Key | Target | Side | Since | Result |
|---|---|---|---|---|
| [`distanthorizons_cloud_scalars`](#distanthorizons_cloud_scalars) | DH `CloudRenderHandler.shouldCloudBeCulled` | BOTH (client code) | 1.0.4 | cold path −48 %, warm −3.9 % |
| [`distanthorizons_ignored_dimension_match`](#distanthorizons_ignored_dimension_match) | DH `IgnoredDimensionCsvHandler.dimensionNameShouldBeIgnored` | BOTH | 1.0.6 | 72 → 0 B per check |
| [`ryoamiclights_chunk_iteration`](#ryoamiclights_chunk_iteration) | `BlockEntityMixin` / `EntityMixin` rebuild loops | CLIENT | 1.0.3 | −24.3 % block-entity loop |

---

### distanthorizons_cloud_scalars

**Since:** 1.0.4 · **Script:** [`furious4-CloudRenderHandler.js`](https://github.com/dialectikproductions/bons-and-furious/blob/main/resources/coremods/furious4-CloudRenderHandler.js)
**Patched:** `com.seibel.distanthorizons.core.render.renderer.CloudRenderHandler.shouldCloudBeCulled`

**What upstream did.** Distant Horizons' cloud culling built private temporary vectors for each cloud-corner test.

**What the patch does.** Performs the same operations on scalar locals through two private helpers, keeping the original arithmetic, the camera and look callbacks, the subclass callbacks, normalisation, the distance and visibility thresholds, corner order and the near-cloud exemption.

**What stays the same.** Every culling decision. The class is client rendering code; a dedicated server never loads it, which is why the switch is listed as BOTH without any server effect.

**Measured.** Warmed cloud-cull 38.92 → 37.41 ns (−3.9 %, 24 B both); cold (interpreted) **906.65 → 470.17 ns (−48.1 %) and 480 → 64 B**. Warmed HotSpot already removes most of these temporaries, so the gain is mainly on the cold path (the first frames after a shader or renderer reload).

---

### distanthorizons_ignored_dimension_match

**Since:** 1.0.6 · **Script:** [`furious6-IgnoredDimensionCsvHandler.js`](https://github.com/dialectikproductions/bons-and-furious/blob/main/resources/coremods/furious6-IgnoredDimensionCsvHandler.js)
**Patched:** `com.seibel.distanthorizons.core.config.eventHandlers.IgnoredDimensionCsvHandler.dimensionNameShouldBeIgnored`

**What upstream did.** Every ignored-dimension check copied the part of the dimension name after the first `@` into a new `String` before comparing it with each configured entry.

**What the patch does.** Compares the suffix in place with an exact-length, case-insensitive `regionMatches`.

**What stays the same.** Null and empty lists, immediate configuration updates, and the render-cancellation and fog/fade callbacks that consume the answer; the configured ignored dimensions are untouched.

**Measured.** Prefixed ignored-dimension hit 27.99 → 21.15 ns and non-match 23.30 → 10.80 ns; **72 → 0 B per check**.

---

### ryoamiclights_chunk_iteration

**Since:** 1.0.3 · **Side:** CLIENT · **Scripts:** [`furious3-BlockEntityMixin.js`](https://github.com/dialectikproductions/bons-and-furious/blob/main/resources/coremods/furious3-BlockEntityMixin.js), [`furious3-EntityMixin.js`](https://github.com/dialectikproductions/bons-and-furious/blob/main/resources/coremods/furious3-EntityMixin.js)
**Patched:** `org.thinkingstudio.ryoamiclights.mixin.lightsource.BlockEntityMixin` and `EntityMixin` (`scheduleTrackedChunksRebuild`)

**What upstream did.** Ryoamic Lights (dynamic lighting) tracks the chunks a light source touched in a `LongOpenHashSet` and, on every rebuild, iterated it through the **boxing** iterator, allocating a `Long` for every chunk position.

**What the patch does.** Calls `LongIterator.nextLong()` instead. The world lookup, source membership check, locks, brightness calculation, update interval and rebuild order are unchanged.

**What stays the same.** Every rebuild request in the original order, including tracked-set mutations and world guards.

**Measured.** Block-entity loop **40.3 → 30.5 ns (−24.3 %)**; the entity loop was neutral. A warmed JIT already removes the boxing in some runs (48 → 0 B in one repeat); the interpreter-only loop measured 232 → 40 B for eight chunks. Kept because it is exact and never slower.
