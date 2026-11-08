# Primitive Mobs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Primitive Mobs 1.0.4** (mod id `primitive_mobs`): villagers stop searching for goblins to flee from, and sheepmen for zombified piglins, while their level holds none; the mobs flee exactly as before. It works through [`vanilla_goal_class_presence_gate`](Minecraft#vanilla_goal_class_presence_gate). The second is a trade-off that ships switched off: villagers are not given the flee-from-goblins goal at all, so they no longer run from goblins. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`primitivemobs_avoid_presence_gate`](#primitivemobs_avoid_presence_gate) | Primitive Mobs 1.0.4 (mod id primitive_mobs) | BOTH | 1.0.49 | opt |
| [`primitivemobs_skip_villager_goblin_avoid`](#primitivemobs_skip_villager_goblin_avoid) | Primitive Mobs 1.0.4 | SERVER | 1.0.49 | change |

---

### primitivemobs_avoid_presence_gate

**Since:** 1.0.49 · **Target:** Primitive Mobs 1.0.4 (mod id primitive_mobs) · **Side:** BOTH (where mob AI runs) · **Kind:** opt

**Mixins:** [`PrimitiveMobsGoblinVouchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/PrimitiveMobsGoblinVouchMixin.java), [`PrimitiveMobsSheepmanVouchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/PrimitiveMobsSheepmanVouchMixin.java)

**Primitive Mobs: villagers and sheepmen stop searching for goblins and zombified piglins while none exist.** Primitive Mobs gives every villager a goal that flees from goblins and every sheepman one that flees from zombified piglins; each searches around the mob every other tick. This switch marks those goals for vanilla_goal_class_presence_gate: while the level holds no goblin (or no zombified piglin, counted only while Primitive Mobs is installed), the search leaves out its entity walk. The mobs flee exactly as before.

**Idea:** Collections Of Optimizations (primitivemobs.villagerGoblinAvoidInterval, primitivemobs.sheepmanPiglinAvoidInterval), idea text only

With Collections Of Optimizations: COO's primitivemobs.sheepmanPiglinAvoidInterval, primitivemobs.villagerGoblinAvoidInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 247 -> 51 ns and 249 -> 168 bytes per goal check with 300 mobs around (Core Ultra 9 285K).

---

### primitivemobs_skip_villager_goblin_avoid

**Since:** 1.0.49 · **Target:** Primitive Mobs 1.0.4 · **Side:** SERVER · **Kind:** change

**Mixin:** [`VillagerGoblinAvoidSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/primitivemobs_coo49/VillagerGoblinAvoidSkipMixin.java)

**Primitive Mobs: villagers are not given the flee-from-goblins goal.** Primitive Mobs gives every villager that joins a server level a vanilla flee goal against its goblins. The goal selector asks that goal every other tick, and each ask searches a box of about 17 x 8 x 17 blocks around the villager for goblins, for every villager, for as long as it lives. With the switch that goal is not added; nothing else of the mod's join handler changes.

**Trade-off** (off by default): villagers no longer run from goblins.

**Idea:** Collections Of Optimizations (primitivemobs.skipVillagerGoblinAvoid), idea text only

With Collections Of Optimizations: COO's primitivemobs.skipVillagerGoblinAvoid makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real join handler with Forge's classes: 6,000 villager, zombie and pig joins on server and client levels, every one as expected (switch off: exactly the shipped goal on server villagers and nothing else anywhere; on: no goal); a villager's goal selector tick among 300 mobs without goblins 331.9 ns and 208 B -> 18.4 ns and 96 B (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.
