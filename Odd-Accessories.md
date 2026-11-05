# Odd Accessories

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Odd Accessories 1.1.6** (mod id `oddaccessories`), all server-side: the Suspicious Bag and the chest rolls of Odd Accessories' loot modifier keep their reward list between rolls instead of running every registered item through four filters each time, and the same random seed still gives the same reward; carried or worn Guts and Clay Vessels check their name every tick without parsing the stored name text. Three are trade-offs that ship switched off: the Fiberglass Cloak clears mob aggro, and re-sends an unchanged action-bar indicator, only every few ticks, and the Collectible Meal Toy searches the mobs in its range only on its own path and pulse ticks, so a mob can keep its target a few ticks longer and the indicator can come back a little late after another action-bar text. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`oddaccessories_bag_reward_pool_memo`](#oddaccessories_bag_reward_pool_memo) | Odd Accessories 1.1.6 | SERVER | 1.0.49 | opt |
| [`oddaccessories_cloak_action_bar_interval`](#oddaccessories_cloak_action_bar_interval) | Odd Accessories 1.1.6 | SERVER | 1.0.49 | change |
| [`oddaccessories_cloak_aggro_scan_interval`](#oddaccessories_cloak_aggro_scan_interval) | Odd Accessories 1.1.6 | SERVER | 1.0.49 | change |
| [`oddaccessories_meal_toy_scan_gate`](#oddaccessories_meal_toy_scan_gate) | Odd Accessories 1.1.6 | SERVER | 1.0.49 | change |
| [`oddaccessories_name_update_memo`](#oddaccessories_name_update_memo) | Odd Accessories 1.1.6 | SERVER | 1.0.49 | opt |

---

### oddaccessories_bag_reward_pool_memo

**Since:** 1.0.49 · **Target:** Odd Accessories 1.1.6 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`OddBagPoolMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oddaccessories_coo49/OddBagPoolMixin.java)

**Odd Accessories: the Suspicious Bag keeps its reward list between rolls.** Every Suspicious Bag opened and every chest roll that Odd Accessories' loot modifier rewards builds the reward list anew: it runs every registered item (tens of thousands in a large pack) through four filters (Odd Accessories' own items, its exclusions, the bag blacklist and the disabled curios). The switch keeps the last list and uses it again while the item registry, the config's load state, the disabled-curios list and the bag blacklist (the same list with the same contents) are unchanged; any change, a registry rebuild included, builds it again. The draw then picks from the same items in the same order, so the same random seed gives the same reward.

**Idea:** Collections Of Optimizations (oddaccessories.memoBagRewardPool), idea text only

With Collections Of Optimizations: COO's oddaccessories.memoBagRewardPool makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Odd Accessories' own bag (Ryzen 9 3900X): 1,500 random worlds, 22,330 twin draws (20,098 rewards, 2,232 empty lists) identical including the random generator's state afterwards, between 22,670 changes (config unloaded and reloaded, blacklist edited in place or replaced, new disabled list, registry rebuilt or grown); a roll over 20,000 registered items 246.2 -> 0.21 us and 6,238 -> 518 bytes (15 interleaved rounds, median).

---

### oddaccessories_cloak_aggro_scan_interval

**Since:** 1.0.49 · **Target:** Odd Accessories 1.1.6 · **Side:** SERVER · **Kind:** change

**Mixin:** [`OddCloakAggroIntervalMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oddaccessories_coo49/OddCloakAggroIntervalMixin.java)

**Odd Accessories: the Fiberglass Cloak clears mob aggro every few ticks.** While its wearer sneaks with few enough mobs close by, the Fiberglass Cloak searches every mob within 12 blocks on every tick and makes those that target the wearer forget it (target, last attacker, anger). With the switch that search runs on one tick in N (each wearer on its own tick) and is left out in between; the cloak's own count of the mobs close by, its invisibility and its messages run every tick as before.

**Trade-off** (off by default): a mob that starts targeting a cloaked wearer keeps that target up to N - 1 ticks longer before the cloak clears it (at 4: up to 0.15 seconds). A value of 1 is the original.

**Value:** ticks between the cloak's clear-aggro searches, default 4 (COO's default), range 1-100

**Idea:** Collections Of Optimizations (oddaccessories.cloakAggroScanInterval), idea text only

With Collections Of Optimizations: COO's oddaccessories.cloakAggroScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Odd Accessories' own cloak (Ryzen 9 3900X): 150 twin scripts, 12,000 ticks: on search ticks every call equals the switch-off run, on the 7,843 others only the search and its clears are missing; every mob that targeted the wearer was cleared at most 3 ticks later (at 2: 1 tick); a cloak tick with 200 mobs around 4.39 -> 1.75 us (15 interleaved rounds, median).

**Ships switched off.** Set the key to `true` to use it.

---

### oddaccessories_meal_toy_scan_gate

**Since:** 1.0.49 · **Target:** Odd Accessories 1.1.6 · **Side:** SERVER · **Kind:** change

**Mixin:** [`OddMealToyGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oddaccessories_coo49/OddMealToyGateMixin.java)

**Odd Accessories: the Collectible Meal Toy searches only on its own update ticks.** The Collectible Meal Toy searches every mob in its range on every tick of its wearer: baby undead get Weakness and lose their target, walk toward the wearer on the toy's path ticks (every 10th) and show particles on its pulse ticks (every 80th game tick). With the switch the search runs only on those path and pulse ticks.

**Trade-off** (off by default): a baby undead can keep its target up to 9 ticks longer, and its Weakness (20 ticks) is renewed every 10 ticks instead of every tick, so it never runs out but its effect updates are sent less often.

**Idea:** Collections Of Optimizations (oddaccessories.gateMealToyScan), idea text only

With Collections Of Optimizations: COO's oddaccessories.gateMealToyScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Odd Accessories' own toy (Ryzen 9 3900X): 150 twin scripts, 18,000 ticks: on path and pulse ticks every call equals the switch-off run, the other 16,050 ticks only drop the search with its Weakness and target clears; a toy tick with 200 mobs around 6.59 -> 0.95 us (15 interleaved rounds, median).

**Ships switched off.** Set the key to `true` to use it.

---

### oddaccessories_name_update_memo

**Since:** 1.0.49 · **Target:** Odd Accessories 1.1.6 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`OddGutsNameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oddaccessories_coo49/OddGutsNameMixin.java), [`OddClayVesselNameMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oddaccessories_coo49/OddClayVesselNameMixin.java)

**Odd Accessories: Guts and Clay Vessel names are checked without parsing them.** Every tick, for every carried or worn Guts or Clay Vessel, Odd Accessories builds the name the item should have (Guts with a formatted number), reads the item's current name, which parses its stored name text each time, and writes the name only when they differ. With the switch a stored name text that is exactly what writing this name stores is known to read back as this name, so the parse is left out, and the Guts number text is reused while the number and the format language stay the same. Any other stored name (none, another name, other formatting, broken text) is read as before, so the item's tags end up the same.

**Idea:** Collections Of Optimizations (oddaccessories.nameUpdateInterval), idea text only

With Collections Of Optimizations: COO's oddaccessories.nameUpdateInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Odd Accessories' own items (Ryzen 9 3900X): 4,000 twin stacks (no tag, no display, the exact name, another name, equivalent, plain-string or broken name text) end with identical tags; a Guts tick with its name set 1,464.6 -> 149.7 ns and 7,112 -> 288 bytes, a Clay Vessel tick 910.0 -> 113.4 ns and 6,328 -> 240 bytes (15 interleaved rounds, median).

---

### oddaccessories_cloak_action_bar_interval

**Since:** 1.0.49 · **Target:** Odd Accessories 1.1.6 · **Side:** SERVER · **Kind:** change

**Mixins:** [`OddCloakActionBarMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oddaccessories_coo49/OddCloakActionBarMixin.java), [`OddCloakBarStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/oddaccessories_coo49/OddCloakBarStateMixin.java)

**Odd Accessories: the Fiberglass Cloak re-sends an unchanged indicator every few ticks.** While its wearer sneaks, the Fiberglass Cloak sends the player an action-bar indicator on every tick, each one a chat packet: a circle while too many mobs are close for the cloak to work, "(-)" while cloaked. With the switch an indicator that differs from the last one sent to that player is sent at once, and the same one again only after N ticks. The action bar keeps a text at full strength for 40 of its 60 ticks, so the indicator stays fully shown.

**Trade-off** (off by default): when another action-bar text replaces the indicator, it can come back up to N - 1 ticks late, and after the cloak stops it fades up to N - 1 ticks earlier. A value of 1 is the original.

**Value:** ticks between re-sends of an unchanged indicator, default 10 (COO's default), range 1-100

**Idea:** Collections Of Optimizations (oddaccessories.cloakActionBarInterval), idea text only

With Collections Of Optimizations: COO's oddaccessories.cloakActionBarInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Odd Accessories' own cloak (Ryzen 9 3900X): 150 twin scripts, 30,000 ticks with mobs walking in and out of the cloak's range: 27,451 indicators sent as shipped, 3,323 with the switch at 10 and 9,932 at 3, every change sent at once (589), every other call identical, the indicator shown at full strength on every tick the cloak sent it; at 1 identical to the original. A cloaked player's cloak tick with its packet built and encoded 617 -> 294 ns and 730 -> 323 ns (two runs, 15 interleaved rounds, median).

**Ships switched off.** Set the key to `true` to use it.
