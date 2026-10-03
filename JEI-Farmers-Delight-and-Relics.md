# JEI, Farmer's Delight and Relics

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 82-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Controls added in 1.0.26. Every target is optional; the tested builds and per-control measurements are below.


| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`farmersdelight_tool_action_items`](#farmersdelight_tool_action_items) | Farmer's Delight 1.20.1-1.3.4 | BOTH | 1.0.26 | opt |
| [`jei_server_item_registry`](#jei_server_item_registry) | JEI 15.59.0.212 + Forge 47.4.16 | CLIENT | 1.0.26 | opt |
| [`jei_typed_stack_cache`](#jei_typed_stack_cache) | JEI 15.59.0.212 | CLIENT | 1.0.26 | opt |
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
