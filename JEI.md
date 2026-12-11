# JEI

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Eleven controls for **JEI 15.59.0.212** (mod id `jei`), all client-side: each ingredient keeps its own display stack, the item registry is looked up once instead of for every recipe slot, part of the search index is built in the background, and the ingredient list is sorted by keys worked out in advance. Since 1.0.33, brewing recipes are found by their ID while JEI builds its recipe list, tooltip search words are read without regex matching, and JEI's hidden anvil and grindstone menus skip synchronization scans nobody observes. Since 1.0.42, optional recipe deferral moves anvil-book and grindstone work until after joining; it ships off because those recipes appear later. Since 1.0.46 it also works with JEI 15.62 and newer. Since 1.0.45 and 1.0.46 three fixes stop JEI from keeping old worlds in memory after respawns and dimension changes (the list of unsupported menus, and the fake anvil and grindstone menus). `jei_server_item_registry` and `jei_sort_index_keys` stand down on JEI 15.62 and newer, which make the same changes (one from our pull request), and keep working on older builds. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`jei_anvil_menu_player_release`](#jei_anvil_menu_player_release) | JEI 15.71.0.224 (15.59.0.212 too) | CLIENT | 1.0.46 | fix |
| [`jei_baked_index_background_grams`](#jei_baked_index_background_grams) | JEI 15.59.0.212 | CLIENT | 1.0.30 | opt |
| [`jei_brewing_lookup`](#jei_brewing_lookup) | JEI 15.59.0.212 | CLIENT | 1.0.31 | opt |
| [`jei_grindstone_menu_player_release`](#jei_grindstone_menu_player_release) | JEI 15.71.0.224 (15.59.0.212 too) | CLIENT | 1.0.46 | fix |
| [`jei_hidden_menu_sync`](#jei_hidden_menu_sync) | JEI 15.59.0.212 / Minecraft 1.20.1 | CLIENT | 1.0.31 | opt |
| [`jei_join_recipe_deferral`](#jei_join_recipe_deferral) | JEI 15.71.0.224 (15.59.0.212 too) | CLIENT | 1.0.42 | opt |
| [`jei_server_item_registry`](#jei_server_item_registry) | JEI 15.59.0.212 + Forge 47.4.16 | CLIENT | 1.0.26 | opt |
| [`jei_sort_index_keys`](#jei_sort_index_keys) | JEI 15.59.0.212 | CLIENT | 1.0.30 | opt |
| [`jei_tooltip_words`](#jei_tooltip_words) | JEI 15.59.0.212 | CLIENT | 1.0.31 | opt |
| [`jei_typed_stack_cache`](#jei_typed_stack_cache) | JEI 15.59.0.212 | CLIENT | 1.0.26 | opt |
| [`jei_unsupported_menu_weak_set`](#jei_unsupported_menu_weak_set) | Just Enough Items 15.59.0.212 | CLIENT | 1.0.45 | fix |

---

### jei_server_item_registry

**Since:** 1.0.26 · **Target:** JEI 15.59.0.212 + Forge 47.4.16 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`ServerItemRegistryMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei/ServerItemRegistryMixin.java)

For every stack of every recipe slot it indexes, JEI checks that the server knows the item, and built a new wrapper around Forge's item registry for each check (a map lookup and an allocation). The wrapper of the active item registry is now kept once that registry exists. Forge never replaces or removes that registry object (a sync with a server changes its contents in place), so the check itself is unchanged. JEI 15.62.0.218 and newer keep the registry wrapper themselves (JEI PR 4525); there this switch stands down.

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

**Since 1.1.2.** JEI 15.74 and newer no longer have the search index this control prepares, so on those builds this control stands down with one `INFO` line (`fixed upstream in jei 15.74.0.229, stands down`). On older builds it works as before.

---

### jei_sort_index_keys

**Since:** 1.0.30 · **Target:** JEI 15.59.0.212 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`IngredientSorterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/IngredientSorterMixin.java), [`SorterComparatorsAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/SorterComparatorsAccessor.java), [`SortingConfigAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/SortingConfigAccessor.java), [`MappedSortingConfigAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_search/MappedSortingConfigAccessor.java)

**JEI ingredient list sorted by precomputed keys.** When you join a world JEI sorts its ingredient list (about 40,000 entries here) by mod name, ingredient type and creative-menu position. For every comparison it looks both mod names up again in its list of all mod names, one by one, about 1.3 million times per sort. Now each entry's sort keys are worked out once, with JEI's own functions, and the list is sorted by them. Entries with equal keys keep their order, as before, so the list comes out in exactly the same order. Other sort settings (tag, armour, durability) still use JEI's own sort. JEI 15.62 and newer sort with an index map of their own; there this switch stands down.

**Idea:** JEIOptimizer (cheaper single-threaded JEI index build), idea text only; the keyed sort itself is ours

**Measured:** offline on JEI's own sorter and config classes, 425 sorts (873,838 list positions: this pack's item list with every supported stage order, synthetic lists with ties, partial order files, lists JEI had not seen) came out identical, incl. the list's change counter and the config files written; this pack's list sorted in 383-688 ms -> 63-126 ms (loaded machine).

---

### jei_brewing_lookup

**Since:** 1.0.31 · **Target:** JEI 15.59.0.212 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BrewingLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_startup/BrewingLookupMixin.java)

**JEI: find an existing brewing recipe by its ID during recipe generation.** JEI checks new brewing recipes against those already found. A lookup belonging to that one build replaces repeated scans of the growing recipe set. The original set still controls membership and iteration order; recipe factories, ingredients and outputs are unchanged. Custom recipe classes, missing IDs and iterator mutations use the original scan. Nothing is cached across recipe builds or world joins.

**Measured:** transformed-code checks compare identity and order during 20,000 random set mutations. In a focused worker measurement, 10,000 lookups over 5,000 recipes took 0.64 ms instead of 253 ms; this is not a whole-pack timing.

---

### jei_tooltip_words

**Since:** 1.0.31 · **Target:** JEI 15.59.0.212 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`TooltipWordsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_startup/TooltipWordsMixin.java)

**JEI: read tooltip search words without regex matching or temporary split arrays.** Formatting codes and spaces are scanned directly, producing the same search words in the same set order. Tooltip callbacks, component text and JEI's locale conversion stay on their original thread and run afresh. Dynamic tooltips, language changes, repeated spaces and leading empty words retain JEI's original behavior. Since 1.0.34 every tooltip line is read with the same type check as JEI's own method (1.0.33 refused a line of plain formatted text that JEI itself accepts).

**Measured:** 20,000 randomized tooltip lists across four locales matched the original transformed JEI method. A focused worker measurement of 30,000 lines took 7.86 ms instead of 12.40 ms, not a whole-pack timing.

**Since 1.1.2.** JEI 15.74 and newer no longer split tooltip lines into words, so on those builds this control stands down with one `INFO` line (`fixed upstream in jei 15.74.0.229, stands down`). On older builds it works as before.

---

### jei_hidden_menu_sync

**Since:** 1.0.31 · **Target:** JEI 15.59.0.212 / Minecraft 1.20.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`AnvilSimulationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_startup/AnvilSimulationMixin.java), [`GrindstoneSimulationMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_startup/GrindstoneSimulationMixin.java), [`HiddenMenuSyncMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_startup/HiddenMenuSyncMixin.java)

**JEI: skip synchronization scans on its unobserved anvil and grindstone simulation menus.** Only JEI's own fake menus qualify, and only while they have no listeners or network synchronizer. Every recipe calculation and slot change still runs, with the anvil and grindstone events. What is skipped is the menu's change scan, which keeps a copy of every slot to notice changes. That scan was also where Forge first set up the item capabilities of JEI's input stacks (AttachCapabilitiesEvent); with the switch this happens when a stack is first used instead, as for any item. If an addon attaches an observer, the scan catches up first, so the observer starts from the current state. Without the switch it would also be told about changes left from anvil steps that end without a result, which vanilla does not scan. No mod in this pack observes these menus. Real player menus are unchanged; generated repair and enchantment recipes stay in JEI. Verified in the full-pack fixture with full-NBT recipe comparisons and a listener attached after a hidden update.

---

### jei_join_recipe_deferral

**Since:** 1.0.42 · **Target:** JEI 15.71.0.224 (15.59.0.212 too) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`VanillaPluginDeferralMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_deferral/VanillaPluginDeferralMixin.java), [`AnvilRecipeMakerDeferralMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_deferral/AnvilRecipeMakerDeferralMixin.java), [`GrindstoneRecipeMakerDeferralMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_deferral/GrindstoneRecipeMakerDeferralMixin.java), [`RecipeManagerInternalDeferralMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_deferral/RecipeManagerInternalDeferralMixin.java)

**JEI: anvil book and grindstone recipes are built after joining, a little each frame.** JEI 15.59 builds its anvil enchanted-book recipes and its grindstone repair and disenchanting recipes by simulating an anvil or a grindstone for every enchantable item at every level, all while you join a world. In a large pack that holds the join for 10 to 20 seconds and can run past a server's login timeout. With this switch JEI starts as usual with everything else, including its anvil repair recipes, and the anvil book and grindstone recipes are built afterwards in a 2 ms slice of each frame, with JEI's own code and in JEI's own order. Recipes other mods add to those two types are held and added right after them, so the final lists are the same. Off by default because those recipes show up in JEI a minute or two after joining instead of at once. Steps aside when JEI is started off the render thread (Just Enough Threads does that) and when FastJEI is installed (it leaves the disenchanting recipes out on purpose). JEI 15.62 and newer show one disenchanting recipe per enchantment and level; it is built the same way, in JEI's order.

**Idea:** ours

**Measured:** full-pack client: JEI's vanilla recipe step during the join 16 -> 8 s; "Starting JEI took" 52 -> 30 s under load. The 124,817 deferred recipes then took about a minute, 12 s of render-thread work in all. Full-NBT recipe dumps: grindstone recipes identical in order, anvil recipes the same set (their order already varies between unpatched runs).

**Ships switched off.** Set the key to `true` to use it.

**Since 1.0.44** a deferral that JEI stops midway (when you leave a world while it runs, for example) clears all of its state.

---

### jei_unsupported_menu_weak_set

**Since:** 1.0.45 · **Target:** Just Enough Items 15.59.0.212 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`RecipeTransferManagerWeakSetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_menu_weak/RecipeTransferManagerWeakSetMixin.java)

**JEI no longer keeps old worlds alive after a respawn or dimension change.** The first time JEI looks for a recipe transfer handler for your inventory (a recipe opened from the inventory), it notes the inventory menu in a list of menus that have no menu type, and it never lets go of it. The menu holds your player and the player holds the whole client world, and every respawn and dimension change makes a new player, so each one left a complete old world (chunks, entities) in memory until JEI restarted. The list now lets a menu go once nothing else uses it, the moment it could never be asked about again, so every answer JEI gets from it stays the same; menu classes with their own idea of equality are kept exactly as before.

**Idea:** Collections Of Optimizations (jei.weakUnsupportedContainers), idea text only

With Collections Of Optimizations (tested 5.1, client): its option jei.weakUnsupportedContainers replaces the same menu set. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** bug reproduced on the real classes: with the switch off 3 of 3 old worlds stay reachable after three new players, with it on 0 of 3; 17,040 answers over 80 call sequences identical; shadow mode 6,208,069 checks, 0 differences; a repeat lookup 14.4 ns before and 13.6 ns after (Core Ultra 9 285K).

**Since 1.1.2.** JEI 15.75 and newer no longer keep the set of unsupported menus that this control holds weakly, so on those builds this control stands down with one `INFO` line (`fixed upstream in jei 15.75.0.244, stands down`). On older builds it works as before.

---

### jei_anvil_menu_player_release

**Since:** 1.0.46 · **Target:** JEI 15.71.0.224 (15.59.0.212 too) · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`AnvilMenuReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_fake_menus/AnvilMenuReleaseMixin.java)

**Let JEI's fake anvil follow the current player.** JEI works out anvil results with one fake anvil menu that it builds for the player when it starts and keeps until you log out. A dimension change or a respawn gives the client a new player, so the menu kept the old player, and with it the old world, in memory for the rest of the session. When Forge reports the new player (or a logout), a fake anvil that belongs to someone else is now released with JEI's own reset, the same one JEI does at logout, and JEI builds a new one for the current player the next time it shows an anvil cost. The recipes JEI builds are unchanged; the only visible difference is that an anvil cost shown after a respawn that changed creative mode follows the current mode, as it does after a world join.

**Idea:** ours

**Measured:** offline on JEI's own classes, 15.71 and 15.59 (Core Ultra 9 285K): after 6 dimension changes the first player and world stayed in memory as shipped (1 of 6), 0 with the switch; anvil costs and results identical in every step without a game mode change; a level cost lookup 7.2-7.8 ns as shipped and 7.0-7.9 ns now when nothing changed, about 5.2 us either way when the anvil has to recompute.

**Since 1.1.2.** JEI 15.75 and newer release their fake anvil menu themselves when the player respawns or changes dimension, so on those builds this control stands down with one `INFO` line (`fixed upstream in jei 15.75.0.244, stands down`). On older builds it works as before.

---

### jei_grindstone_menu_player_release

**Since:** 1.0.46 · **Target:** JEI 15.71.0.224 (15.59.0.212 too) · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`GrindstoneMenuReleaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/jei_fake_menus/GrindstoneMenuReleaseMixin.java)

**Let JEI's fake grindstone follow the current player.** JEI's grindstone recipes are computed with a fake grindstone menu built for the player at JEI's start and kept until logout, so after a dimension change or a respawn it kept the old player and the old world in memory. It is now released with JEI's own reset when Forge reports a new player or a logout. JEI reads it only while it starts, so nothing JEI shows changes.

**Idea:** ours

**Measured:** offline on JEI's own classes, 15.71 and 15.59 (Core Ultra 9 285K), together with the anvil switch: the old player and world released after the first dimension change; JEI's next start builds the menu for the current player.

**Since 1.1.2.** JEI 15.75 and newer release their fake grindstone menu themselves when the player respawns or changes dimension, so on those builds this control stands down with one `INFO` line (`fixed upstream in jei 15.75.0.244, stands down`). On older builds it works as before.
