# Mystical Agriculture

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Six controls for **Mystical Agriculture 7.0.24** (mod id `mysticalagriculture`): the five essence furnaces find their smelting recipe from an index instead of walking every smelting recipe of the pack on every tick they burn, an idle Soul Extractor answers "no recipe" at once instead of testing every soul extraction recipe against its empty input slot, and the per-tick reads of every player's augments and active augment abilities run without streams, rebuilt slot keys or re-parsed ids. Seeds, essences and crop blocks also format their name key once per crop instead of on every name look-up. The sixth is a trade-off that ships switched off, for packs where another mod's changes to the recipe look-up or the ingredient test make the idle Soul Extractor check stand aside: a Soul Extractor with an empty input looks no recipe up at all, so a recipe whose input accepts an empty slot no longer runs from nothing. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mysticalagriculture_ability_cache_lean`](#mysticalagriculture_ability_cache_lean) | Mystical Agriculture 7.0.24 | BOTH | 1.0.49 | opt |
| [`mysticalagriculture_augment_lookup_lean`](#mysticalagriculture_augment_lookup_lean) | Mystical Agriculture 7.0.24 | BOTH | 1.0.49 | opt |
| [`mysticalagriculture_crop_name_key_memo`](#mysticalagriculture_crop_name_key_memo) | Mystical Agriculture 7.0.24 | BOTH | 1.0.49 | opt |
| [`mysticalagriculture_essence_furnace_recipe_index`](#mysticalagriculture_essence_furnace_recipe_index) | Mystical Agriculture 7.0.24 | BOTH | 1.0.49 | opt |
| [`mysticalagriculture_soul_extractor_empty_skip`](#mysticalagriculture_soul_extractor_empty_skip) | Mystical Agriculture 7.0.24 with Cucumber 7.0.16 | SERVER | 1.0.49 | change |
| [`mysticalagriculture_soul_extractor_idle_skip`](#mysticalagriculture_soul_extractor_idle_skip) | Mystical Agriculture 7.0.24 with Cucumber 7.0.16 | SERVER | 1.0.49 | opt |

---

### mysticalagriculture_essence_furnace_recipe_index

**Since:** 1.0.49 · **Target:** Mystical Agriculture 7.0.24 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MysticalAgricultureFurnaceIndexMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/vanilla_cooking_recipe_index/MysticalAgricultureFurnaceIndexMixin.java)

**Mystical Agriculture essence furnaces from the recipe index.** The five essence furnaces look up their smelting recipe on every tick they burn or hold fuel and input, each time with a walk over every smelting recipe of the pack. The switch answers that lookup from the one-slot cooking recipe index above: the same recipe, so the furnace behaves the same.

**Idea:** Collections Of Optimizations (mysticalagriculture.cacheFurnaceRecipe), idea text only

With Collections Of Optimizations: COO's mysticalagriculture.cacheFurnaceRecipe makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the index above (17,039 -> 24.5 ns per lookup over 1,000 smelting recipes on Ryzen 9 3900X); the furnace's call checked on its bytecode (one lookup per tick, its result only unwrapped)

---

### mysticalagriculture_ability_cache_lean

**Since:** 1.0.49 · **Target:** Mystical Agriculture 7.0.24 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`AbilityCacheLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/AbilityCacheLeanMixin.java)

**Mystical Agriculture: a player's active augment abilities are gathered with one loop instead of a stream.** For every player on every tick, on the server and on your game, Mystical Agriculture asks its ability cache which augment abilities the player has active, and answers by building the player's key and running a stream, a filter, a map and a collector over the whole cache. The switch builds the key the same way and walks the same entries in the same order with one plain loop into a new set: the same abilities in the same order, and every caller still gets its own set.

**Idea:** Collections Of Optimizations (mysticalagriculture.leanAbilityCache), idea text only

With Collections Of Optimizations: COO's mysticalagriculture.leanAbilityCache makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mystical Agriculture 7.0.24's own cache (Ryzen 9 3900X): 6,000 random caches and players (server and client, a player without a profile): the same sets in the same order and the same errors. Against the mod's own class (no code of ours; four fresh JVMs): 8 augments, the player in 3: stock 287.4 ns 808 B -> 113.4 ns 296 B per call (2.54x); an empty cache: stock 85.0 ns 440 B -> 16.5 ns 120 B (5.14x).

---

### mysticalagriculture_augment_lookup_lean

**Since:** 1.0.49 · **Target:** Mystical Agriculture 7.0.24 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`AugmentLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/AugmentLookupMixin.java)

**Mystical Agriculture: augment slots are read without rebuilding their keys and parsing their ids every time.** Every tick Mystical Agriculture reads the augments of every tool a player carries and of the four armour pieces they wear, on the server and on your game: per slot it builds the text "Augment-" plus the slot number twice, parses the stored id into a new resource location for the augment registry, and for the armour it builds a list per piece and copies them into a fifth. The switch makes the same reads and the same registry questions in the same order, with the slot keys built once and each id's location parsed once (a broken id still fails exactly as before and is never kept), and gathers the armour's augments straight into the one list it returns. The same augments in the same order, a new list for every caller. An item without any tag never reaches the switch.

**Idea:** Collections Of Optimizations (mysticalagriculture.leanAugmentLookup), idea text only

With Collections Of Optimizations: COO's mysticalagriculture.leanAugmentLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mystical Agriculture 7.0.24's own code (Ryzen 9 3900X): 3,000 random tools and armour sets (no tag, unknown, broken and foreign ids, slots past the item's count): the same augment objects or the same error on every slot and list. Against the mod's own class (no code of ours; four fresh JVMs): a tool with 3 of 4 slots filled: stock 614.1 ns 904 B -> 143.7 ns 80 B per call (4.23x); a tool with a tag but no augment: 61.5 ns 248 B -> 20.4 ns 24 B (3.01x); four armour pieces with 2 augments each: 1,739.6 ns 2,544 B -> 372.1 ns 80 B (4.67x); plain armour: 27.5 ns 88 B -> 14.0 ns 24 B (1.96x); armour with a tag but no augment: 174.9 -> 58.7 ns (2.99x).

---

### mysticalagriculture_crop_name_key_memo

**Since:** 1.0.49 · **Target:** Mystical Agriculture 7.0.24 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CropNameKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/CropNameKeyMixin.java)

**Mystical Agriculture: a crop's name key is formatted once instead of on every name look-up.** Every time a seed, an essence or a crop block of Mystical Agriculture shows its name (a hovered item every frame, a recipe viewer listing every seed and essence), the crop formats its translation key from its id with String.format. The switch makes the key once per crop and keeps it, and still hands out a new name each time. A crop of an add-on class that works out its name differently gets its key made again on every call, by joining the same parts (the same text, without the format call); a crop with its own display name runs the mod's code untouched.

**Idea:** Collections Of Optimizations (mysticalagriculture.memoCropNameKey), idea text only

With Collections Of Optimizations: COO's mysticalagriculture.memoCropNameKey makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mystical Agriculture 7.0.24's own Crop (Ryzen 9 3900X): 3,000 crops (plain, with a display name, an add-on class with its own name, one without an id): equal names, a new one per call, the same errors; 20,000 keys made both ways: the same text. Against the mod's own class (no code of ours; four fresh JVMs): no display name: stock 163.2 ns 584 B -> 23.9 ns 144 B per call (6.92x); an add-on class with its own name: 184.4 ns 592 B -> 52.4 ns 264 B (3.53x).

---

### mysticalagriculture_soul_extractor_idle_skip

**Since:** 1.0.49 · **Target:** Mystical Agriculture 7.0.24 with Cucumber 7.0.16 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`SoulRecipeScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/SoulRecipeScanMixin.java), [`RecipeManagerProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/RecipeManagerProbeMixin.java), [`IngredientProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/IngredientProbeMixin.java), [`SoulRecipeProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/SoulRecipeProbeMixin.java)

**Mystical Agriculture: an idle Soul Extractor finds no recipe without scanning every soul extraction recipe.** A Soul Extractor looks its recipe up on every tick, also with nothing in its input slot: it scans every soul extraction recipe, wraps its inventory once per recipe and tests each recipe's input against the empty slot, and finds nothing. The switch answers "no recipe" at once, exactly when the scan could not find one: the input slot is empty and, for the recipes loaded right now (checked again after every reload and tag change), every soul extraction recipe is Mystical Agriculture's own and none of their inputs accepts an empty slot. Every other look-up, also of other machines, runs as the mod makes it. It steps aside (one line in the log) when another mod changes the recipe look-up or the ingredient test (for example a recipe-selection mod or ModernFix's ingredient speed-up); mysticalagriculture_soul_extractor_empty_skip below is the opt-in alternative for such packs.

**Idea:** Collections Of Optimizations (mysticalagriculture.skipIdleSoulExtractor), idea text only

**Measured:** offline on Cucumber 7.0.16's recipe cache and Mystical Agriculture 7.0.24's recipes (Ryzen 9 3900X): 12,000 look-ups over 1,871 recipe sets (inputs that accept an empty slot, other recipe classes, stale and foreign remembered recipes, reloads and tag changes, the other mods' changes): the same answer and remembered recipe every time. Against Cucumber's own class (no code of ours; four fresh JVMs): an idle extractor with 20 soul recipes: stock 419.8 ns 312 B -> 5.9 ns 0 B per look-up (70x), with 60 recipes: 1,277.3 -> 6.8 ns (187x); where the scan runs either way (an input that matches nothing, recipes that cannot be proven, the other mods' changes, other machines' recipe types) the median ratio stays between 0.983 and 1.004 (two copies of the mod's own class against each other: 0.996 to 1.034).

---

### mysticalagriculture_soul_extractor_empty_skip

**Since:** 1.0.49 · **Target:** Mystical Agriculture 7.0.24 with Cucumber 7.0.16 · **Side:** SERVER · **Kind:** change

**Mixins:** [`SoulExtractorEmptyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/SoulExtractorEmptyMixin.java), [`CachedRecipeAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mysticalagriculture_coo49/CachedRecipeAccessor.java)

**Mystical Agriculture: a Soul Extractor with an empty input slot looks no recipe up at all.** For packs where mysticalagriculture_soul_extractor_idle_skip has to step aside (another mod changed the recipe look-up or the ingredient test): a Soul Extractor with nothing in its input slot answers "no recipe" at once and forgets the recipe it remembered, without testing it and without the scan of every soul extraction recipe.

**Trade-off** (off by default): a soul extraction recipe whose input accepts an empty slot (an empty input, or a tag that holds air) no longer runs with nothing in the input; with the switch off the extractor runs such a recipe from nothing. Every other recipe works as before.

**Idea:** Collections Of Optimizations (mysticalagriculture.skipIdleSoulExtractor), idea text only

With Collections Of Optimizations: COO's mysticalagriculture.skipIdleSoulExtractor makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mystical Agriculture 7.0.24's Soul Extractor (Ryzen 9 3900X): 4,000 look-ups: a filled input identical; an empty input answered no recipe, where the original found one 379 times, every one a recipe whose input accepts an empty slot. This switch off, then on (mysticalagriculture_soul_extractor_idle_skip off): an idle extractor with 60 recipes 1,276.2 ns 344 B -> 1.8 ns 0 B per look-up; a filled input 16.6 -> 18.1 ns (the check).

**Ships switched off.** Set the key to `true` to use it.
