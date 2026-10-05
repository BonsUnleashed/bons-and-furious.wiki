# JEI

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **JEI 15.59.0.212** (mod id `jei`), all client-side: each ingredient keeps its own display stack, the item registry is looked up once instead of for every recipe slot, part of the search index is built in the background, and the ingredient list is sorted by keys worked out in advance. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`jei_baked_index_background_grams`](#jei_baked_index_background_grams) | JEI 15.59.0.212 | CLIENT | 1.0.30 | opt |
| [`jei_server_item_registry`](#jei_server_item_registry) | JEI 15.59.0.212 + Forge 47.4.16 | CLIENT | 1.0.26 | opt |
| [`jei_sort_index_keys`](#jei_sort_index_keys) | JEI 15.59.0.212 | CLIENT | 1.0.30 | opt |
| [`jei_typed_stack_cache`](#jei_typed_stack_cache) | JEI 15.59.0.212 | CLIENT | 1.0.26 | opt |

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
