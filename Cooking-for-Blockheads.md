# Cooking for Blockheads

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Cooking for Blockheads 16.0.15 (Minecraft 1.20.1)** (mod id `cookingforblockheads`). One is a fix: its compat data no longer piles up on every world join and `/reload`. Since 1.0.49 the oven looks up its smelting results in a recipe index instead of walking every smelting recipe of the pack, and each recipe-book refresh of a cooking table answers "not found" at once for items the kitchen does not hold, instead of searching every slot of every counter, fridge and basket for them. A gameplay fix that ships switched off lights oven door handles from the block in front of the oven instead of the block north of it, so on ovens facing south, east or west against a wall they no longer render dark. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cookingforblockheads_compat_reload_once`](#cookingforblockheads_compat_reload_once) | Cooking for Blockheads 16.0.15 (Minecraft 1.20.1) | BOTH | 1.0.30 | fix |
| [`cookingforblockheads_oven_facing_from_state`](#cookingforblockheads_oven_facing_from_state) | Cooking for Blockheads 16.0.15 | BOTH | 1.0.49 | change |
| [`cookingforblockheads_oven_result_index`](#cookingforblockheads_oven_result_index) | Cooking for Blockheads 16.0.15 | BOTH | 1.0.49 | opt |
| [`cookingforblockheads_recipe_book_item_index`](#cookingforblockheads_recipe_book_item_index) | Cooking for Blockheads 16.0.15 | BOTH | 1.0.49 | opt |

---

### cookingforblockheads_compat_reload_once

**Since:** 1.0.30 · **Target:** Cooking for Blockheads 16.0.15 (Minecraft 1.20.1) · **Side:** BOTH (server data reload; singleplayer shares it) · **Kind:** fix

**Mixins:** [`JsonCompatLoadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c2/JsonCompatLoadMixin.java), [`CookingRegistryAddMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c2/CookingRegistryAddMixin.java), [`KitchenConnectorAddMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c2/KitchenConnectorAddMixin.java)

**Cooking for Blockheads: compat data no longer piles up on every world join and /reload.** Cooking for Blockheads reads its compat files (tools, water and milk items, non-food recipes, oven fuels and recipes, toaster recipes, kitchen connector blocks) with a server reload listener, so they load again at every server start, every singleplayer world joined in one session and every /reload, and every load added all entries again: the lists and the oven and toaster tables grow (a sink offers each water item once per load), and after a data pack edit old and new oven values coexist and table order decides which one is used. Now an entry that repeats one an earlier compat load added is not added again, and a changed oven fuel time, oven result or toaster result replaces the earlier value in place. The first load is exactly as before; duplicates inside one load and everything other mods or Cooking for Blockheads itself register through its API are kept untouched. An entry the files no longer list stays, as before.

**Measured:** offline on the real loader with Cooking for Blockheads' own 16 compat files and one test file: the original grew from 21 entries to 40, 60, 79, 98 and 117 over six loads (the sink offered 13 water items instead of 2); with the switch the first load was identical and every later load left the same objects in place. 600 random load sequences (2,382 loads, changed data, duplicates, API registrations in between) matched a reference model in all 19,056 collection states.

---

### cookingforblockheads_oven_result_index

**Since:** 1.0.49 · **Target:** Cooking for Blockheads 16.0.15 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CookingForBlockheadsOvenIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_cooking_recipe_index/CookingForBlockheadsOvenIndexMixin.java)

**Cooking for Blockheads oven results from the recipe index.** The oven looks up the smelting result of each of its nine slots every frame while its screen is open, for every hopper insert test and for every finished item, each time with a walk over every smelting recipe of the pack. The switch answers that lookup from the one-slot cooking recipe index above: the same recipe, so the same result.

**Idea:** Collections Of Optimizations (cookingforblockheads.cacheOvenSmeltingResult), idea text only

With Collections Of Optimizations: COO's cookingforblockheads.cacheOvenSmeltingResult makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the index above (17,039 -> 24.5 ns per lookup over 1,000 smelting recipes on Ryzen 9 3900X); the oven's call checked on its bytecode (one lookup per call, its result only unwrapped)

---

### cookingforblockheads_recipe_book_item_index

**Since:** 1.0.49 · **Target:** Cooking for Blockheads 16.0.15 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`RecipeBookIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c49/RecipeBookIndexMixin.java), [`SourceSearchIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c49/SourceSearchIndexMixin.java), [`FridgeProviderStacksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c49/FridgeProviderStacksMixin.java), [`CuttingBoardProviderStackMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c49/CuttingBoardProviderStackMixin.java), [`SinkProviderStacksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c49/SinkProviderStacksMixin.java), [`MilkJarProviderStacksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_c49/MilkJarProviderStacksMixin.java)

**Cooking for Blockheads: recipe book searches skip items the kitchen does not hold.** Every time a cooking table's recipe book changes (a click, an item moved), the server checks every food recipe of the game against the kitchen: for each ingredient and each item it accepts, it walks every slot of every counter, fridge, basket and inventory looking for that item. The switch first notes once which items the kitchen holds at all (with what fridges, cutting boards, sinks and milk jars can hand out); an item that is not among them is answered "not found" at once, which is what the walk answers. Items the kitchen does hold are searched exactly as before, so the recipe book shows the same recipes, sources and counts. A kitchen with a storage provider of a kind the switch does not know is searched as before.

**Idea:** Collections Of Optimizations (cookingforblockheads.indexRecipeBookScan), idea text only

With Collections Of Optimizations: COO's recipe-book index (MixinRecipeBookMenu, option cookingforblockheads.indexRecipeBookScan) is read by COO's own MixinCookingRegistry, which COO leaves out next to Bons and Furious, so on its own it would build an index on every recipe-book refresh that nothing reads. Bons and Furious leaves it out whenever COO leaves that companion out; this switch makes the same skip with its own index. One log line says so. With Collections Of Optimizations: COO's cookingforblockheads.indexRecipeBookScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Ryzen 9 3900X): 600 random kitchens built twice from one seed, 80 searches each (311,556 searched items, 123,655 answered by the index): the same sources, slots, stacks and simulated use counts (55,879 checks, 0 failures); one recipe-book refresh of 300 recipes over a 257-slot kitchen 2.006 -> 0.174 ms and 172,926 -> 85,238 bytes (9 rounds, interleaved, median).

---

### cookingforblockheads_oven_facing_from_state

**Since:** 1.0.49 · **Target:** Cooking for Blockheads 16.0.15 · **Side:** BOTH (seen on the client) · **Kind:** change

**Mixin:** [`OvenFacingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cookingforblockheads_oven_c49/OvenFacingMixin.java)

**Cooking for Blockheads: oven door handles take their light from the block in front of the oven.** An oven remembers which way it faces only after its first server tick, and only for the plain oven, never for a dyed one; your game never learns it, so it treats every oven as facing north and lights the door handles from the block north of the oven. An oven facing south, east or west against a wall gets its handle light from inside the wall and the handles render dark. With the switch on the oven answers the direction its block faces.

**Gameplay fix** (off by default): the door handles of ovens facing south, east or west, and of dyed ovens, are lit like the rest of the oven's front.

**Idea:** Collections Of Optimizations (cookingforblockheads.ovenFacingFromState), idea text only

With Collections Of Optimizations: COO's cookingforblockheads.ovenFacingFromState makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Cooking for Blockheads' own oven: every facing of the plain and the dyed oven with the remembered direction empty, equal or stale, 125 cases: the block's facing with the switch on, Cooking for Blockheads' answer with it off; its renderer is the only reader (Ryzen 9 3900X).

**Ships switched off.** Set the key to `true` to use it.
