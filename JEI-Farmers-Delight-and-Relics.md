# JEI, Farmer's Delight and Relics

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Controls added in 1.0.26 and 1.0.30. Every target is optional; the tested builds and per-control measurements are below.


| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`farmersdelight_overlay_lookup_memo`](#farmersdelight_overlay_lookup_memo) | Farmer's Delight 1.3.4 (on Forge 47.4.16) | CLIENT | 1.0.30 | opt |
| [`farmersdelight_tool_action_items`](#farmersdelight_tool_action_items) | Farmer's Delight 1.20.1-1.3.4 | BOTH | 1.0.26 | opt |
| [`jei_baked_index_background_grams`](#jei_baked_index_background_grams) | JEI 15.59.0.212 | CLIENT | 1.0.30 | opt |
| [`jei_server_item_registry`](#jei_server_item_registry) | JEI 15.59.0.212 + Forge 47.4.16 | CLIENT | 1.0.26 | opt |
| [`jei_sort_index_keys`](#jei_sort_index_keys) | JEI 15.59.0.212 | CLIENT | 1.0.30 | opt |
| [`jei_typed_stack_cache`](#jei_typed_stack_cache) | JEI 15.59.0.212 | CLIENT | 1.0.26 | opt |
| [`relics_fluid_walk_scan`](#relics_fluid_walk_scan) | Relics 1.20.1-0.8.0.13 | BOTH | 1.0.30 | opt |
| [`relics_foreign_capability_fast_path`](#relics_foreign_capability_fast_path) | Relics 1.20.1-0.8.0.13 | BOTH | 1.0.26 | opt |

---

### farmersdelight_tool_action_items

**Since:** 1.0.26 · **Target:** Farmer's Delight 1.20.1-1.3.4 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ToolActionItemsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight/ToolActionItemsMixin.java), [`ToolActionSerializerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight/ToolActionSerializerMixin.java), [`RecipeLoadPassMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight/RecipeLoadPassMixin.java)

The cutting board's tool ingredients ("strip with an axe", "cut with a knife") each built their item list by creating a stack of every registered item and asking whether it can perform the action. 625 recipes in this pack use them with 7 actions, so every recipe load (world load, server start, /reload, and a client reading the recipes when it joins a server) went through the whole item registry 625 times. Within one recipe load the first ingredient for an action now runs as before and records which items matched; the following ones create new stacks of exactly those items and check them again, so every ingredient gets the same items in the same order, as stacks of its own. What is skipped: the throwaway stacks of the items that do not match, and what three other mods do to such a stack while it is created (a random id, randomly rolled relic stats, a developer-only counter), none of which outlives the stack.

**Measured:** in game on this pack, with the switch off and on alternating in one game, rebuilding all recipes took 1.4 s instead of 5.5-6.4 s on the client and 1.2 s instead of 3.6 s on the server, and decoding the server's recipe list took 0.4 s instead of 8.8 s; the tool-action ingredients came out identical every time. Offline: 12 483 instead of 784 375 tool checks for the pack's 625 ingredients.


---

### jei_server_item_registry

**Since:** 1.0.26 · **Target:** JEI 15.59.0.212 + Forge 47.4.16 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`ServerItemRegistryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei/ServerItemRegistryMixin.java)

For every stack of every recipe slot it indexes, JEI checks that the server knows the item, and built a new wrapper around Forge's item registry for each check (a map lookup and an allocation). The wrapper of the active item registry is now kept once that registry exists. Forge never replaces or removes that registry object (a sync with a server changes its contents in place), so the check itself is unchanged.

**Measured:** offline with JEI's own platform code and Forge's registry manager, every vanilla item plus unregistered items, before and after removing items from the registry: identical answers; 18.6 -> 12.3 ns per check. 1.1% of the main thread while JEI starts before.


---

### jei_typed_stack_cache

**Since:** 1.0.26 · **Target:** JEI 15.59.0.212 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`TypedStackCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei/TypedStackCacheMixin.java)

JEI kept the ItemStack of every listed or indexed ingredient in one shared cache that forgets an entry one second after its last use. While JEI starts nearly every lookup is for a new ingredient, and every insert walked the cache's expiry list. Each ingredient now keeps its own stack under the same one-second rule, with the cache's behaviour for several threads asking at once and for errors: the same stack object within a second of the last use, a new one after it.

**Measured:** offline against the cache library itself with a test clock, 930 000 lookups including every error case and two threads loading at once: identical results; 830 -> 130 ns per lookup while JEI indexes recipes, 100 -> 38 ns for repeated lookups. 4.8% of the main thread while JEI starts (about 2.4 s) before.


---

### relics_foreign_capability_fast_path

**Since:** 1.0.26 · **Target:** Relics 1.20.1-0.8.0.13 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ForeignCapabilityFastPathMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/relics/ForeignCapabilityFastPathMixin.java)

Relics attaches a capability to every player, and Forge asks it about every capability any mod queries on a player (Tinkers' Construct does so for each HUD overlay every frame). For each such question it built a LazyOptional with its lock and listener set (128 bytes) that Forge then discarded, answering with the shared empty LazyOptional. A query for any other capability now gets that same empty LazyOptional at once; queries for Relics' own capability run unchanged.

**Measured:** offline on Relics' own class, every other capability returned the identical object, Relics' own capability behaved as before; 128 -> 0 bytes and 17 -> 2 ns per query. 1.5-2.9 MB/s of render-thread allocation before.

---

### jei_baked_index_background_grams

**Since:** 1.0.30 · **Target:** JEI 15.59.0.212 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`BakedIndexBuilderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/BakedIndexBuilderMixin.java), [`BakedIndexAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/BakedIndexAccessor.java)

**JEI search index grams built in the background.** When you join a world, JEI builds its search index on the render thread ("Building ingredient filter", 2.6-4.3 s here). For every name and tooltip word it collects, its index builder later works out every 1-, 2- and 3-letter piece of the word and lists which words contain it, all in one go at the end (about a fifth of that time). Now the words are also handed, as they are collected, to one background thread that works out the same lists while the render thread is still asking the mods for tooltips; at the end JEI builds its index with those lists. The background thread only reads the finished words, never mod code. The lists hold the same words in the same order and the index is laid out exactly as before, so search results are identical. Large indexes only (16,384+ words).

**Idea:** JEIOptimizer and Just Enough Threads (building JEI's index on other threads), idea text only

**Measured:** offline on JEI's own classes, 2,324,956 checks (2.3 million searches over name, tooltip, mod and tag indexes and 154 edge-case sets) identical, incl. the internal map layout; with 1.5 us of tooltip work per word the 487,810-word tooltip index took 1,199 -> 845 ms in total and its final build step 398 -> 23 ms (loaded machine).


---

### jei_sort_index_keys

**Since:** 1.0.30 · **Target:** JEI 15.59.0.212 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`IngredientSorterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/IngredientSorterMixin.java), [`SorterComparatorsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/SorterComparatorsAccessor.java), [`SortingConfigAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/SortingConfigAccessor.java), [`MappedSortingConfigAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/MappedSortingConfigAccessor.java)

**JEI ingredient list sorted by precomputed keys.** When you join a world JEI sorts its ingredient list (about 40,000 entries here) by mod name, ingredient type and creative-menu position. For every comparison it looks both mod names up again in its list of all mod names, one by one, about 1.3 million times per sort. Now each entry's sort keys are worked out once, with JEI's own functions, and the list is sorted by them. Entries with equal keys keep their order, as before, so the list comes out in exactly the same order. Other sort settings (tag, armour, durability) still use JEI's own sort.

**Idea:** JEIOptimizer (cheaper single-threaded JEI index build), idea text only; the keyed sort itself is ours

**Measured:** offline on JEI's own sorter and config classes, 425 sorts (873,838 list positions: this pack's item list with every supported stage order, synthetic lists with ties, partial order files, lists JEI had not seen) came out identical, incl. the list's change counter and the config files written; this pack's list sorted in 383-688 ms -> 63-126 ms (loaded machine).


---

### farmersdelight_overlay_lookup_memo

**Since:** 1.0.30 · **Target:** Farmer's Delight 1.3.4 (on Forge 47.4.16) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`NourishmentOverlayLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight_c2/NourishmentOverlayLookupMixin.java), [`ComfortOverlayLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight_c2/ComfortOverlayLookupMixin.java)

**Farmer's Delight: the HUD listeners reuse their overlay lookup.** Farmer's Delight's nourishment and comfort HUD listeners run for every HUD element Forge draws, every frame, and each looked its own element up again in Forge's overlay table to compare it with the element being drawn. Each listener now remembers its last answer together with the id it asked for and the table the answer came from, and hands it back while both are the very same objects. Forge's table can never change (a rebuilt table is a new object) and the id is a fixed ResourceLocation, so the answer is the one Forge gives; any other id or table, and every lookup before Forge has built its table, goes to Forge as before. -Dbons_and_furious.farmersdelightOverlayLookupMemo.shadow=true asks Forge on every reused answer and logs any difference (for testing).

**Measured:** offline on Farmer's Delight's own listeners and Forge's own table, 400,000 lookups and 47,500 HUD events with the table rebuilt, shortened and swapped and Farmer's Delight's ids reassigned, identical to the original; 7.0 -> 3.2 ns per listener call, and 124 -> 62 ns with the CPU's L1/L2 caches cleared before every call (median of 9 rounds), 0 bytes either way. About 100 listener calls per frame with 51 HUD elements.


---

### relics_fluid_walk_scan

**Since:** 1.0.30 · **Target:** Relics 1.20.1-0.8.0.13 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`RelicsFluidWalkMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fluidwalk_c2/RelicsFluidWalkMixin.java)

**Relics: the fluid-walk check is skipped where none of its cells holds a fluid.** Relics checks, for every mob that moves without rising, whether it stands on a fluid it can walk over (for the Aqua and Magma Walker relics). Each check built 13 small arrays and 12 block positions, about 0.75 KB of garbage, even with no fluid anywhere near, which is most of the time. A small check now reads the same 12 cells first, in the same order, without garbage: when none of them holds a fluid, Relics' answer is already known (the movement stays as it is, no event) and its check is skipped. Near a fluid, or when the cells reach into the next chunk, Relics' own check runs as before. None of Relics' code is copied.

**Measured:** offline on the transformed Entity, 1.5 million checks with identical results, events, mob state and chunk bookkeeping; dry ground 111 -> 67 ns and 736 -> 0 bytes per check, unchanged near fluids and on chunk edges. Before, the check was 1.9% of the server thread's allocation in our pack.
