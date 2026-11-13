# Blood Magic

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Blood Magic 3.3.8-50** (mod id `bloodmagic`): in furnace mode, the alchemical reaction chamber finds its smelting recipe through Bons and Furious' cooking recipe index instead of walking every smelting recipe of the pack on every tick. On the server, chambers reuse one copy of the ARC recipe list per recipe table instead of copying it on every ask, and master routing nodes check the connections of networks of 16 nodes or more with a hash set, with the same search and answers. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`bloodmagic_arc_furnace_recipe_memo`](#bloodmagic_arc_furnace_recipe_memo) | Blood Magic 3.3.8-50 | BOTH | 1.0.49 | opt |
| [`bloodmagic_arc_recipe_list_memo`](#bloodmagic_arc_recipe_list_memo) | Blood Magic 3.3.8-50 | SERVER | 1.0.49 | opt |
| [`bloodmagic_routing_visited_set`](#bloodmagic_routing_visited_set) | Blood Magic 3.3.8-50 | SERVER | 1.0.49 | opt |

---

### bloodmagic_arc_furnace_recipe_memo

**Since:** 1.0.49 · **Target:** Blood Magic 3.3.8-50 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BmArcFurnaceRecipeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bloodmagic_coo49/BmArcFurnaceRecipeMixin.java)

**Blood Magic: the reaction chamber's furnace mode finds its smelting recipe from an index.** In furnace mode (a furnace tool in, no ARC recipe for the input) Blood Magic's alchemical reaction chamber looks up the smelting recipe for its input on every tick: a walk over every smelting recipe of the pack. The lookup now goes to Bons and Furious' cooking recipe index, which answers the same recipe from a table per input item while its checks allow (the lookup and the recipes' matching code exactly as shipped, the same recipe table, no tag reload); otherwise it runs as before. Mods that change the lookup itself (BCLib, Polymorph, Kiwi) make the index stand aside.

**Idea:** Collections Of Optimizations (bloodmagic.cacheArcFurnaceRecipe), idea text only

With Collections Of Optimizations: COO's bloodmagic.cacheArcFurnaceRecipe makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Blood Magic 3.3.8-50: 7,656 lookups over random smelting tables in the chamber's own container, the same recipe as the shipped lookup every time; an idle chamber with 1,000 smelting recipes 16,539.5 -> 54.6 ns per tick (Ryzen 9 3900X)

---

### bloodmagic_arc_recipe_list_memo

**Since:** 1.0.49 · **Target:** Blood Magic 3.3.8-50 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`BmArcRecipeListMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bloodmagic_coo49/BmArcRecipeListMixin.java), [`BmRecipeManagerProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bloodmagic_coo49/BmRecipeManagerProbeMixin.java)

**Blood Magic: the ARC recipe list is built once per recipe table.** Every alchemical reaction chamber holding an input and a tool asks Blood Magic for its ARC recipe every tick, and each ask copies the list of all ARC recipes before walking it. On the server the copy made for the current recipe table is now handed out again while that table is unchanged (the same immutable table, no tag or data pack reload); Blood Magic only reads the list. Client levels, tables another mod keeps in mutable maps, and a list lookup changed by another mod run as before.

**Idea:** Collections Of Optimizations (bloodmagic.cacheArcRecipeList), idea text only

With Collections Of Optimizations: COO's bloodmagic.cacheArcRecipeList makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Blood Magic 3.3.8-50: 3,600 chamber asks, each made three times, over 322 random tables (server and client levels, immutable and mutable tables, reloads, tag rebinds): identical answers. Per ask with 97 ARC recipes against the class as shipped (Ryzen 9 3900X, idle, one JVM per case): on the server stock 824.0 -> ours 581.3 ns, ratio 1.414, A/A spread 0.972-1.033; a table another mod keeps mutable (runs as shipped) stock 1,032.2 -> ours 895.1 ns, ratio 1.150, A/A spread 0.976-1.027 (0.982 and 0.992 with every case in one JVM); client levels stock 957.2 -> ours 936.5 ns, ratio 1.012, A/A spread 0.989-1.025

---

### bloodmagic_routing_visited_set

**Since:** 1.0.49 · **Target:** Blood Magic 3.3.8-50 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`BmRoutingVisitedSetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bloodmagic_coo49/BmRoutingVisitedSetMixin.java)

**Blood Magic: routing networks check their connections with a hash set.** A master routing node checks on every routing tick that each input and output node of its network is still connected, with a search whose list of visited nodes is walked from the start for every connection it meets. In a network of 16 nodes or more, a search that has visited 16 nodes now also keeps them in a hash set and answers "visited already?" from it; networks under 16 nodes keep the list exactly as shipped. The search, its order and its answers are unchanged.

**Idea:** Collections Of Optimizations (bloodmagic.fastRoutingConnectivity), idea text only

With Collections Of Optimizations: COO's bloodmagic.fastRoutingConnectivity makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Blood Magic 3.3.8-50: 300 random networks (cycles, duplicate links, mutable positions, disabled nodes), 8,629 searches: identical answers, block lookups and visit order. Per node check against the search as shipped (Ryzen 9 3900X, idle, one JVM per case): 10 nodes stock 427.8 -> ours 416.8 ns, ratio 1.025, A/A spread 0.987-1.008; 50 nodes stock 3,768.9 -> ours 2,773.1 ns, ratio 1.363; 200 nodes stock 45,362.1 -> ours 9,366.9 ns, ratio 4.790 (more short-lived bytes there for the hash set)
