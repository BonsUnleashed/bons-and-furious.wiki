# Celestial Core

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Celestial Core 1.6.1 (and 1.5.8)** (mod id `celestial_core`): on every tick of every dropped item on the server, Celestial Core now reads the block under the item first and skips its transformation recipe search when no transformation recipe uses that block, so items transform exactly as before. A gameplay fix that ships switched off lets a dropped item use the transformation recipe of the block it lies on, where as shipped only the first of two or more such recipes (from a datapack or KubeJS) can ever work. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`celestialcore_transform_lookup_precheck`](#celestialcore_transform_lookup_precheck) | Celestial Core 1.6.1 (and 1.5.8) | BOTH | 1.0.49 | opt |
| [`celestialcore_transformation_recipe_match`](#celestialcore_transformation_recipe_match) | Celestial Core 1.6.1 (and 1.5.8) | BOTH | 1.0.49 | change |

---

### celestialcore_transformation_recipe_match

**Since:** 1.0.49 · **Target:** Celestial Core 1.6.1 (and 1.5.8) · **Side:** BOTH · **Kind:** change

**Mixins:** [`CelestialRecipeLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/celestialcore_match_c49/CelestialRecipeLookupMixin.java), [`FluidRecipeBlockMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/celestialcore_match_c49/FluidRecipeBlockMixin.java), [`StatRecipeBlockMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/celestialcore_match_c49/StatRecipeBlockMixin.java)

**Celestial Core: dropped items use the transformation recipe of the block they lie on.** Celestial Core turns dropped items into other items when they lie on a recipe's block. Its recipe lookup accepts every transformation recipe, so it always hands back the first one, and the item is then left alone unless it lies on that first recipe's block: with two or more transformation recipes (from a datapack or KubeJS) only one of them can ever work.

**Gameplay fix** (off by default): the lookup for a dropped item skips the transformation recipes whose block it does not lie on, so the item uses the first recipe whose block is under it; with Celestial Core's single own recipe nothing changes.

**Idea:** Collections Of Optimizations (celestialcore.matchStatBlockRecipe), idea text only

With Collections Of Optimizations: COO's celestialcore.matchStatBlockRecipe makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes of both builds: 6,000 random item ticks per build give exactly the outcome of the shipped code run on only the recipes whose block is under the item (13,613 and 15,504 checks, 0 failures), the shipped outcome wherever its own pick lies under the item, and a later recipe transforming items in 172 (1.6.1) and 796 (1.5.8) ticks where the shipped code did nothing. Cost of the switch, an item on stone, against the unmodified handler (Core Ultra 9 285K): one recipe 69.3 -> 84.1 ns, five recipes 67.4 -> 114.5 ns per item tick; with celestialcore_transform_lookup_precheck on (the default) 18.1 to 19.4 ns either way (12 rounds, interleaved, median)

**Ships switched off.** Set the key to `true` to use it.

**Since 1.1.2** this switch steps aside next to fastvalus 9.0.0, whose recipe cache does not know the block under the item and could reuse one answer for an item on another block.

---

### celestialcore_transform_lookup_precheck

**Since:** 1.0.49 · **Target:** Celestial Core 1.6.1 (and 1.5.8) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CelestialTransformPrecheckMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/celestialcore_precheck_c49/CelestialTransformPrecheckMixin.java), [`RecipeManagerByTypeAccess`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/celestialcore_precheck_c49/RecipeManagerByTypeAccess.java)

**Celestial Core: dropped items skip the transformation lookup where nothing can transform.** On every tick of every dropped item on the server, Celestial Core builds a container and searches its transformation recipes, and only then looks at the block under the item (1.5.8: also the block below it), which almost never is a recipe's block. The switch reads those same blocks first, as Celestial Core would, and stops there when none of them belongs to any transformation recipe, or when there is no such recipe at all; otherwise Celestial Core runs as before. Items transform exactly as before.

**Idea:** Collections Of Optimizations (celestialcore.leanItemTransformScan), idea text only

**Measured:** offline on the real classes of both builds (Ryzen 9 3900X): 6,000 random item ticks each (0 to 3 recipes, items on and off recipe blocks, removed items, other mods' recipes) give the same items, spawns, block changes and chunk lookups (12,008 checks per build, 0 failures); one item tick with one recipe 138.0 -> 32.6 ns and 416 -> 24 bytes (1.5.8: 163.4 -> 48.2 ns, 464 -> 72 bytes), without recipes 75.8 -> 10.0 ns and 312 -> 0 bytes (12 rounds, interleaved, median).
