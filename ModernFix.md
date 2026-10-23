# ModernFix

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Six controls for **ModernFix 5.27.77 and 5.27.89** (mod id `modernfix`): the stronghold position cache is given back while C2ME is installed, the model-location set is walked in order, each cube definition remembers the cube ModernFix shares for it, and JEI's creative tabs are counted with a hash index. Since 1.0.45 its mod-file caches are built ahead in the background, and since 1.0.46 its capability dispatcher skips providers that provably cannot answer. On 5.27.89 the stronghold control stands down, because that build keeps the cache next to C2ME itself. How an option is given back is explained on [Radium Re-Reforged](Radium-Re-Reforged#how-an-option-is-given-back). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`modernfix_bake_location_order`](#modernfix_bake_location_order) | ModernFix 5.27.77 | CLIENT | 1.0.30 | opt |
| [`modernfix_c2me_cache_strongholds`](#modernfix_c2me_cache_strongholds) | ModernFix 5.27.77 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt |
| [`modernfix_capability_guards`](#modernfix_capability_guards) | ModernFix 5.27.89 (5.27.77 too: its capability classes are byte-identical) | BOTH | 1.0.46 | opt |
| [`modernfix_cube_bake_memo`](#modernfix_cube_bake_memo) | ModernFix 5.27.77 (compact_entity_models) | CLIENT | 1.0.30 | opt |
| [`modernfix_pack_cache_prebuild`](#modernfix_pack_cache_prebuild) | ModernFix 5.27.77 (Forge 47.4.28, 47.4.16 too) | BOTH | 1.0.45 | opt |
| [`modernfix_represented_tabs_index`](#modernfix_represented_tabs_index) | ModernFix 5.27.77 with JEI 15.59.0.212 | CLIENT | 1.0.30 | opt |

---

### modernfix_c2me_cache_strongholds

**Since:** 1.0.22 · **Side:** BOTH · **Mixin:** [`StrongholdCacheOptionTrigger`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/c2me_compat/StrongholdCacheOptionTrigger.java)
**Patched:** ModernFix's `mixin.perf.cache_strongholds` option (no method of ModernFix's is changed)

**What upstream did.** ModernFix switches off its stronghold position cache whenever C2ME is installed. That cache stores the concentric-ring (stronghold) positions of each dimension in the world folder, so a world load reads them instead of searching biomes for every ring position again.

**What the patch does.** C2ME 0.2.0+alpha.12 does not touch ring placement in any of its 20 module jars, so with exactly that C2ME build (version-pinned at runtime) the cache is switched back on; with another C2ME version, or when C2ME was not the only reason, it stays off. Nothing changes without C2ME (the cache is already on then).

**What stays the same.** The positions: the cache is ModernFix's own code with ModernFix's own invalidation.

**Measured.** With C2ME installed, every ring set of every level was read from the cache ("Using cached stronghold positions" × 10). A miss costs about 5 s of ring search per 128-position set at world load (four sets per load in the pack this was built for). Load-time only.

**Since 1.0.46.** ModernFix 5.27.89 and newer keep the stronghold cache on next to C2ME themselves (ModernFix pull request 696), so on those builds this control stands down with one `INFO` line (`fixed upstream in modernfix 5.27.89, stands down`). On older builds it works as before.

---

### modernfix_bake_location_order

**Since:** 1.0.30 · **Target:** ModernFix 5.27.77 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LocationOrderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/modernfix_bake/LocationOrderMixin.java)

**ModernFix model-location set walked in order.** On every resource load (game start, F3+T, resource pack changes) ModernFix shows the mods' model-bake handlers a list of every model location in the game, about 2.4 million here, kept in a linked hash set. Several mods walk all of it (Alex's Mobs, MrCrayfish's Furniture, Mekanism, Refined Storage), and walking that set means jumping through 48 MB of tables, two cache misses per entry: 0.35 to 0.6 s per mod at start-up. Now the same set also remembers its entries in the order they went in, and a walk reads that list instead. It is still the very same set (adds, lookups, sizes are its own), the walk returns the same entries in the same order, and if anything ever changed the set other than an add, it simply walks the old way again.

**Idea:** found in our own launch profile (ModernFix's emulated bake event, 6.6 s); no outside mod

**Measured:** offline, 2,700,159 checks identical (ModernFix's own bake helper and every registry view switch on and off, 120,000 random set operations, 2.3 million entries); one full walk over 2.25 million entries 350 -> 19 ms, the mods' own walks 333-816 -> 21-346 ms (about 1.5 s less per resource load, measured with the game's garbage collector).

---

### modernfix_cube_bake_memo

**Since:** 1.0.30 · **Target:** ModernFix 5.27.77 (compact_entity_models) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CubeBakeMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/armorbake_c2/CubeBakeMemoMixin.java)

**ModernFix: each cube definition remembers the cube ModernFix shares for it.** ModernFix already gives every bake of the same cube the same shared cube object, but to find it, it built a 15-value key (with 13 boxed numbers) and hashed and compared all of it for every cube on every bake. Each cube definition now remembers the cube it was given, with the texture size and the values that can change (its position, size and visible faces), and hands it back while they are unchanged: the very object ModernFix would find. Any change goes through ModernFix again. It stays off without ModernFix's cube sharing. One rare difference inside the game: if two threads bake equal cubes for the very first time at the same moment, ModernFix ends up with two equal cubes and this switch may keep handing out the other one; they are identical geometry, so nothing looks different. -Dbons_and_furious.modernfixCubeBakeMemo.shadow=true asks ModernFix every time and logs any other object (for testing).

**Measured:** offline on all 257 vanilla and armour layers, the same cube objects as ModernFix hands out, also after positions, sizes and face sets were changed in place; with vanilla_layer_bake_streamless 6.2 -> 1.3 us and 7.6 -> 2.4 KB per layer bake, and 6.9 -> 1.3 us and 11.5 -> 2.4 KB against the unchanged game code (median of 7 rounds).

---

### modernfix_represented_tabs_index

**Since:** 1.0.30 · **Target:** ModernFix 5.27.77 with JEI 15.59.0.212 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`RepresentedTabsIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/modernfix_c2/RepresentedTabsIndexMixin.java)

**ModernFix: JEI's represented creative tabs are counted with a hash index.** With ModernFix's JEI-backed creative search, the first search inside a creative tab with a search bar (once per JEI session) decides which tabs JEI represents by asking, for every JEI item stack and every creative tab, whether the tab's items contain it: tens of thousands of stacks times every tab, each check hashing the item and its NBT. Now one pass records which tabs hold an item stack with a given hash, and the same check runs, in the same order, only where it can find a match: a stack can only equal an element with the same hash. Same counts, same result. Tabs whose item set is not vanilla's own kind, and empty stacks, get the full check as before. -Dbons_and_furious.modernfixRepresentedTabsIndex.shadow=true counts both ways and logs any difference (for testing).

**Measured:** offline on ModernFix's own method with 163 creative tabs (31,000 items) and 30,000 JEI stacks, counts identical for the full scene, 60 random sub-scenes and a tab changed during the count, and the same represented tabs; 2.8% of the checks are still needed; 899 -> 176 ms for the one-time count (median of 5 rounds).

---

### modernfix_pack_cache_prebuild

**Since:** 1.0.45 · **Target:** ModernFix 5.27.77 (Forge 47.4.28, 47.4.16 too) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`PathPackResourcesPrebuildMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/modernfix_pack_prebuild/PathPackResourcesPrebuildMixin.java), [`ResourcePackLoaderPrebuildMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/modernfix_pack_prebuild/ResourcePackLoaderPrebuildMixin.java)

**ModernFix's mod-file caches built ahead in the background.** ModernFix builds each mod file's resource cache (a tree of the jar's files) on the first lookup, on whichever thread lists first, while other threads asking about the same jar wait: at client start a few hundred jar walks inside the first resource reload, and every singleplayer world load walks every jar again. As soon as Forge has made the mod-file packs, a small background pool now builds the same caches with ModernFix's own code; ModernFix's lookup gets the finished cache instead of an empty one and stores it itself, at the same moment as before (a build that has not started yet is left to ModernFix). A finished cache is reused by the next load of the same jar. Mods loaded from folders are never built ahead. Idle when ModernFix's resource pack cache is switched off.

**Idea:** Collections Of Optimizations (index mod files in the background), idea text only; doing it with ModernFix's cache: ours

**Measured** (Core Ultra 9 285K, 619 client mod files, 8 listing threads): a first reload starting 250 ms after the packs are made 440 -> 269 ms, at 500 ms 700 -> 512 ms (equal when it starts at once); second load (singleplayer world) 182 -> 6 ms; 791,112 observations of every client and server mod pack identical (0 mismatches)

---

### modernfix_capability_guards

**Since:** 1.0.46 · **Target:** ModernFix 5.27.89 (5.27.77 too: its capability classes are byte-identical) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`DispatcherGeneratorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/modernfix_capability_guards/DispatcherGeneratorMixin.java)

**Capability provider guards in ModernFix's dispatcher.** Every capability query on an entity, item stack or block entity asks the attached providers one by one until one answers. ModernFix's generated dispatcher could skip providers that cannot answer, but that analysis is BETA and off at its default GA level (its BETA level also re-sorts providers and trusts bytecode it never checked). This switch turns the analysis on at GA and keeps it only for providers whose getCapability, as it really runs (no mixin touches the class), provably answers every other capability with the empty singleton, writes nothing and cannot throw; every other provider is asked exactly as before. Same answers, same objects, same order, same exceptions; provider order never changes. Stands down when ModernFix runs at BETA or its bytecode_analysis option is off.

**Idea:** ModernFix's own BETA capability analysis (installed target) and NeoForge 20.3's capability rework, idea text only

**Measured:** real ModernFix 5.27.89 dispatchers, 25 providers each (17 accepted / 8 refused classes): 23.8-26.7 -> 16.9-17.5 ns per query with 32,768 entities (cold), 13.2-16.3 -> 10.9-11.6 ns with 2,048 (warm), 7 B both; 113 of 181 pack provider classes accepted (this PC, workers busy); 160,000 queries and 103,286 shadow checks, 0 mismatches
