# Farmer's Delight

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Farmer's Delight 1.20.1-1.3.4** (mod id `farmersdelight`): tool-action ingredients scan the item registry once per action and recipe load instead of once each, and the HUD listeners reuse their overlay lookup. Since 1.0.45 baskets look for items without rebuilding boxes and streams. Since 1.0.49 the client's copies of the animals it tempts with its food, such as horses and rabbits, no longer get a tempt goal when they come into view, since goals never run on the client; the server adds its goals as before. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`farmersdelight_basket_query_direct`](#farmersdelight_basket_query_direct) | Farmer's Delight 1.20.1-1.3.4 | SERVER | 1.0.45 | opt |
| [`farmersdelight_client_tempt_goal_skip`](#farmersdelight_client_tempt_goal_skip) | Farmer's Delight 1.3.4 | BOTH | 1.0.49 | opt |
| [`farmersdelight_overlay_lookup_memo`](#farmersdelight_overlay_lookup_memo) | Farmer's Delight 1.3.4 (on Forge 47.4.28, 47.4.16 too) | CLIENT | 1.0.30 | opt |
| [`farmersdelight_tool_action_items`](#farmersdelight_tool_action_items) | Farmer's Delight 1.20.1-1.3.4 | BOTH | 1.0.26 | opt |

---

### farmersdelight_tool_action_items

**Since:** 1.0.26 · **Target:** Farmer's Delight 1.20.1-1.3.4 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ToolActionItemsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight/ToolActionItemsMixin.java), [`ToolActionSerializerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight/ToolActionSerializerMixin.java), [`RecipeLoadPassMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight/RecipeLoadPassMixin.java)

The cutting board's tool ingredients ("strip with an axe", "cut with a knife") each built their item list by creating a stack of every registered item and asking whether it can perform the action. 625 recipes in this pack use them with 7 actions, so every recipe load (world load, server start, /reload, and a client reading the recipes when it joins a server) went through the whole item registry 625 times. Within one recipe load the first ingredient for an action now runs as before and records which items matched; the following ones create new stacks of exactly those items and check them again, so every ingredient gets the same items in the same order, as stacks of its own. What is skipped: the throwaway stacks of the items that do not match, and what three other mods do to such a stack while it is created (a random id, randomly rolled relic stats, a developer-only counter), none of which outlives the stack. It applies only when AllTheLeaks, AzureLib and Relics are installed as well (the combination it was audited and tested in); when one of them is missing the switch stays off and Farmer's Delight runs unchanged.

**Measured:** in game on this pack, with the switch off and on alternating in one game, rebuilding all recipes took 1.4 s instead of 5.5-6.4 s on the client and 1.2 s instead of 3.6 s on the server, and decoding the server's recipe list took 0.4 s instead of 8.8 s; the tool-action ingredients came out identical every time. Offline: 12 483 instead of 784 375 tool checks for the pack's 625 ingredients.

**Fixed in 1.0.46.** This control also checks other mods' hooks on the same item code (AzureLib, Relics and AllTheLeaks). Up to 1.0.42 it applied only when all three were installed. Since 1.0.46 a checked mod that is not installed counts as checked; one that is installed must still be the tested build.

---

### farmersdelight_overlay_lookup_memo

**Since:** 1.0.30 · **Target:** Farmer's Delight 1.3.4 (on Forge 47.4.28, 47.4.16 too) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`NourishmentOverlayLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight_c2/NourishmentOverlayLookupMixin.java), [`ComfortOverlayLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight_c2/ComfortOverlayLookupMixin.java)

**Farmer's Delight: the HUD listeners reuse their overlay lookup.** Farmer's Delight's nourishment and comfort HUD listeners run for every HUD element Forge draws, every frame, and each looked its own element up again in Forge's overlay table to compare it with the element being drawn. Each listener now remembers its last answer together with the id it asked for and the table the answer came from, and hands it back while both are the very same objects. Forge's table can never change (a rebuilt table is a new object) and the id is a fixed ResourceLocation, so the answer is the one Forge gives; any other id or table, and every lookup before Forge has built its table, goes to Forge as before. -Dbons_and_furious.farmersdelightOverlayLookupMemo.shadow=true asks Forge on every reused answer and logs any difference (for testing).

**Measured:** offline on Farmer's Delight's own listeners and Forge's own table, 400,000 lookups and 47,500 HUD events with the table rebuilt, shortened and swapped and Farmer's Delight's ids reassigned, identical to the original; 7.0 -> 3.2 ns per listener call, and 124 -> 62 ns with the CPU's L1/L2 caches cleared before every call (median of 9 rounds), 0 bytes either way. About 100 listener calls per frame with 51 HUD elements. With Collections Of Optimizations (tested 4.6, client): its option farmersdelight.cacheOverlayLookup remembers the same overlay lookups. While that option is on, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which (since 1.0.36).

---

### farmersdelight_basket_query_direct

**Since:** 1.0.45 · **Target:** Farmer's Delight 1.20.1-1.3.4 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`BasketCaptureItemsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight_basket/BasketCaptureItemsMixin.java)

**Farmer's Delight: baskets look for items without rebuilding boxes and streams.** A basket with nothing to pick up searches for items every tick: it turned its collection shape back into a new list of boxes, then streamed each box into an entity search and collected the results. The same entity search now runs once per box, in the same order and with the same arguments, before any item is picked up as before; the boxes of Farmer's Delight's fixed shapes are remembered, and no stream is built. The items found and their order are the same.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1): its options farmersdelight.leanBasketScan and skipNoopItemSync (one mixin) change the same basket capture. While any of them is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the transformed class (Core Ultra 9 285K): 20,000 searches with real and test baskets, one- to three-box shapes and live and removed items (80,000 checks, 0 differences). An idle basket: 97 ns and 648 bytes per tick before, 19 ns and 104 bytes with the switch (5 items in reach: 148 ns -> 49 ns).

---

### farmersdelight_client_tempt_goal_skip

**Since:** 1.0.49 · **Target:** Farmer's Delight 1.3.4 · **Side:** BOTH (acts on the client) · **Kind:** opt

**Mixin:** [`ClientTemptGoalSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/farmersdelight_coo49/ClientTemptGoalSkipMixin.java)

**Farmer's Delight: no tempt goals are built for client copies of animals.** When a horse, donkey, rabbit or other animal Farmer's Delight tempts with its food comes into view, Farmer's Delight also gives the client's copy of that animal a new tempt goal (a food list, the goal itself and a search through the animal's goals). Animals on the client never run their goals and goals are not sent anywhere, so that work is thrown away. The switch skips it on the client; the server adds its goals exactly as before. Exact variant: the client's copies of those animals carry no Farmer's Delight tempt goal (nothing on the client reads them: checked across the installed client mods).

**Idea:** Collections Of Optimizations (farmersdelight.skipClientTemptGoals), idea text only

With Collections Of Optimizations: COO's farmersdelight.skipClientTemptGoals makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class: client level, rabbit with its tempt goal: the original adds the goal, the switch leaves the animal as it was; server level: the same goals with and without the switch. One client-side rabbit join 394.8 ns and 1,384 bytes -> 8.4 ns and 24 bytes (Core Ultra 9 285K, Core Ultra 9 285K, interleaved medians). Of 135 places in the installed client mods that read an animal's goals, 9 classes also name tempt goals; none reads them on the client for these animals.
