# Structurify

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Structurify 2.0.34+mc1.20.1** (mod id `structurify`): its height cache no longer keeps unloaded chunks in memory, structure-set settings are looked up with one map walk, and each checked structure start is remembered once instead of four times. Since 1.0.49 the terrain heights its structure checks sample are kept in a small fixed table per thread instead of a linked map, with no new objects on a hit. A trade-off that ships switched off returns a structure set's filtered list at once while it cannot have changed, instead of copying and comparing the set's list for every chunk, so during a `/reload` a structure check already running on another thread may still see the list from before. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`structurify_check_memo_slim`](#structurify_check_memo_slim) | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.30 | opt |
| [`structurify_height_cache`](#structurify_height_cache) | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.2 | opt |
| [`structurify_height_cache_primitive`](#structurify_height_cache_primitive) | Structurify 2.0.34 | SERVER | 1.0.49 | opt |
| [`structurify_set_data_single_lookup`](#structurify_set_data_single_lookup) | Structurify 2.0.34+mc1.20.1 | BOTH | 1.0.23 | opt |
| [`structurify_set_entries_reuse`](#structurify_set_entries_reuse) | Structurify 2.0.34 | SERVER | 1.0.49 | change |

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

### structurify_set_data_single_lookup

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`StructureSetDataLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify/StructureSetDataLookupMixin.java) · **Helper:** [`bons.furious.patch.structurify.SetDataLookup`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/structurify/SetDataLookup.java)
**Patched:** the two map calls inside Structurify's `RandomSpreadUtil.getStructureSetData` (redirected; no Structurify code is in our source, its licence is CC BY-NC-ND 4.0)

**What upstream did.** Every structure placement check asks Structurify for the set's spacing, separation, salt and frequency, and each answer walked Structurify's structure-set `TreeMap` twice (`containsKey`, then `get`).

**What the patch does.** The first walk reads the value and hands it to the second; a missing key returns nothing exactly as before, and a different map (a config reload in between) is read for real.

**What stays the same.** Every answer: in game all 1,073 structure sets answered identically with the switch on and off; 203,467 offline lookups identical.

**Measured.** One map walk instead of two; the lookups were 1.3 % of worker time in review 8.

**Since 1.0.49** the lookup answers from a hash index of Structurify's structure set map, rebuilt when the map changes, instead of walking the map.

---

### structurify_check_memo_slim

**Since:** 1.0.30 · **Target:** Structurify 2.0.34+mc1.20.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`StructureCheckMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify_c2/StructureCheckMemoMixin.java)

**Structurify: each checked structure start is remembered once instead of four times.** Structurify remembers, per structure and chunk, whether a structure start passed its overlap, biome and flatness checks, and never forgets it during a session. Besides the overall answer it also stored each of the three partial answers in a map of its own, and nothing ever reads those three maps: they are only written inside the overall computation, which runs once per start. The three checks now run exactly as before, in the same order and with the same results, but their partial answers are no longer stored, so every structure start checked during a session (new ones and every start loaded from disk) keeps one entry instead of four for as long as the server runs. Whether Structurify's checks are switched on or off does not matter.

**Measured:** on Structurify's own class, 333 instead of 83 bytes kept per checked structure start (100,000 starts; a long pregeneration checks hundreds of thousands), and 1,272 instead of 564 bytes allocated for each first check; 60,004 checks against the untransformed class with identical answers and maps, 8 threads, and 920,940 shadow comparisons.

---

### structurify_height_cache_primitive

**Since:** 1.0.49 · **Target:** Structurify 2.0.34 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`HeightCacheHandlerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify_height_c49/HeightCacheHandlerMixin.java)

**Lean terrain height cache for Structurify.** Structurify remembers the terrain heights its structure checks sample in a per-thread map: every lookup builds a new key object, hashes three objects, walks and relinks a linked hash map and returns a boxed number. The same heights now live in a small fixed table per thread (16,384 entries, like Structurify's map), with no allocation on a hit and the chunk or region a height belongs to still held only weakly. A height is a fixed function of where and how it is asked, so the remembered and the freshly computed answers are always the same; Structurify's own map stays empty.

**Idea:** Collections Of Optimizations (structurify.leanHeightCache), idea text only

**Measured:** offline on Structurify 2.0.34 (Ryzen 9 3900X): 400,000 random height questions (two generators, three random states, six accessors, every heightmap type, extreme coordinates) gave the pure answer with the switch on and off and the same digest as Structurify alone; a released accessor is collected while the table holds its entries; a repeated question 105.9 -> 61.1 ns and 53 -> 2 bytes, a new one 193.6 -> 107.4 ns and 192 -> 72 bytes.

---

### structurify_set_entries_reuse

**Since:** 1.0.49 · **Target:** Structurify 2.0.34 · **Side:** SERVER · **Kind:** change

**Mixins:** [`StructureSetEntriesReuseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify_set_reuse/StructureSetEntriesReuseMixin.java), [`StructurifyAnswerAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/structurify_set_reuse/StructurifyAnswerAccess.java)

**Structurify's structure set entries reused while they cannot have changed.** World generation asks every structure set for its list of structures for every chunk. With Structurify each such question copies the set's list and compares the copy with the one it kept, then returns its own filtered list. With this on, that answer is kept with the list it came from and returned at once while the set still holds that very list, the list cannot change (an unmodifiable one) and Structurify's own answer is still the same one (a config change resets it); every other question goes to Structurify as before.

**Trade-off** (off by default): while /reload runs, a structure check already running on another thread may still see the structure list from before the reload.

**Idea:** Collections Of Optimizations (structurify.cacheStructureSetEntries), idea text only

**Measured:** offline on the real StructureSet with Structurify's own mixin applied (Ryzen 9 3900X): 2,000 sets, 40 questions each with config resets and changing lists in between, every answer the same list as without the switch (240,000 checks); one question 58.89 -> 6.06 ns and 88 -> 0 bytes (15 rounds, interleaved, median).

**Ships switched off.** Set the key to `true` to use it.
