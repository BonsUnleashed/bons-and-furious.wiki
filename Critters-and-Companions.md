# Critters and Companions

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Seven controls for **Critters and Companions 2.3.5 (Minecraft 1.20.1)** (mod id `crittersandcompanions`): mobs that avoid red pandas skip the search while their level has none. Since 1.0.49 the koi luck search around each player walks no entity sections while the level holds no koi (one switch for 2.3.5 and one for 2.7.1, whose classes moved), and on both builds the pearl necklace lookup walks the inventory in one loop instead of six stream steps and the silk leash drawing opens no new iterator for entities nobody leashes; on 2.7.1 a critter's behaviour is also read straight from its list. A trade-off that ships switched off lets idle otters (and on 2.7.1 leaf insects) look for dropped food only every few ticks, so a dropped item can be noticed a few ticks later. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`crittersandcompanions271_koi_luck_presence_gate`](#crittersandcompanions271_koi_luck_presence_gate) | Critters and Companions 2.7.1 | SERVER | 1.0.49 | opt |
| [`crittersandcompanions_behaviour_fast_path`](#crittersandcompanions_behaviour_fast_path) | Critters and Companions 2.7.1 | BOTH | 1.0.49 | opt |
| [`crittersandcompanions_food_scan_interval`](#crittersandcompanions_food_scan_interval) | Critters and Companions 2.3.5 and 2.7.1 | SERVER | 1.0.49 | change |
| [`crittersandcompanions_koi_luck_presence_gate`](#crittersandcompanions_koi_luck_presence_gate) | Critters and Companions 2.3.5 | SERVER | 1.0.49 | opt |
| [`crittersandcompanions_leash_render_empty_skip`](#crittersandcompanions_leash_render_empty_skip) | Critters and Companions 2.3.5 and 2.7.1 | CLIENT | 1.0.49 | opt |
| [`crittersandcompanions_necklace_loop`](#crittersandcompanions_necklace_loop) | Critters and Companions 2.3.5 and 2.7.1 | BOTH | 1.0.49 | opt |
| [`crittersandcompanions_red_panda_gate`](#crittersandcompanions_red_panda_gate) | Critters and Companions 2.3.5 (Minecraft 1.20.1) | BOTH | 1.0.30 | opt |

---

### crittersandcompanions_red_panda_gate

**Since:** 1.0.30 · **Target:** Critters and Companions 2.3.5 (Minecraft 1.20.1) · **Side:** BOTH (where mob AI runs) · **Kind:** opt

**Mixin:** [`AvoidEntityGoalRedPandaMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_c2/AvoidEntityGoalRedPandaMixin.java)

**Critters and Companions: mobs that avoid red pandas skip the search while their level has none.** Critters and Companions makes bees, endermen, iron golems, llamas, polar bears, spiders, vexes and wolves avoid tame, alert red pandas. Every other tick each of these mobs searched a 33 x 7 x 33 area for a red panda. While the mob's level holds no red panda at all, that search can only come back empty, so the goal now answers the way it does after an empty search (nothing to avoid, goal not started) without searching. With a red panda anywhere in the level it runs as before. Requires vanilla_entity_class_count_layer; with that switch off this one changes nothing. -Dbons_and_furious.crittersAndCompanionsRedPandaGate.shadow=true runs the original next to the gate and logs any difference (for testing).

**Measured:** offline on Minecraft's own goal and entity search, 2,000 calls with and without the gate gave the same answers; 709 -> 33 ns and 501 -> 0 bytes per call.

---

### crittersandcompanions_koi_luck_presence_gate

**Since:** 1.0.49 · **Target:** Critters and Companions 2.3.5 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`CacKoiLuckGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/CacKoiLuckGateMixin.java)

**Critters and Companions: the koi luck search walks no entity sections while no koi exists.** Every server tick Critters and Companions searches the area around each player for koi fish and gives Luck when it finds three. vanilla_entity_class_count_layer now counts koi; while the player's level holds none, the search leaves out its walk over the entity sections (see vanilla_entity_walk_skip). Luck is given exactly as before.

**Idea:** Collections Of Optimizations (crittersandcompanions.koiLuckScanInterval), idea text only

**Measured:** 295 -> 59 ns and 289 -> 136 bytes per player tick with 300 mobs around (Core Ultra 9 285K).

---

### crittersandcompanions271_koi_luck_presence_gate

**Since:** 1.0.49 · **Target:** Critters and Companions 2.7.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`CacKoiLuck271GateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goal_presence_gates/CacKoiLuck271GateMixin.java)

**Critters and Companions (2.7.1): the koi luck search walks no entity sections while no koi exists.** The same as crittersandcompanions_koi_luck_presence_gate for the 2.7.1 build, whose classes moved to a new package. Each build lacks the other one's classes, so only the switch for the installed build applies.

**Idea:** Collections Of Optimizations (crittersandcompanions.koiLuckScanInterval), idea text only

With Collections Of Optimizations: COO's crittersandcompanions.koiLuckScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the same search and the same numbers as the 2.3.5 switch; the wrapped 2.7.1 handler differs from the original only at the wrapped call (offline, the 2.7.1 jar).

---

### crittersandcompanions_necklace_loop

**Since:** 1.0.49 · **Target:** Critters and Companions 2.3.5 and 2.7.1 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`NecklaceLoopEterdeltaMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_coo49/NecklaceLoopEterdeltaMixin.java), [`NecklaceLoopBonsaiMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_coo49/NecklaceLoopBonsaiMixin.java)

**Critters and Companions: the pearl necklace lookup walks the inventory once.** Critters and Companions asks "which pearl necklace does this player wear?" for every player a targeting mob considers and for every swimming player on every tick, and answers with six chained stream steps over the inventory and the extra equipment slots. The switch walks the same items in the same order with one loop and keeps the first necklace of the highest level, exactly as the streams did, so the same necklace (or none) comes back for every player. None of Critters and Companions' code is copied.

**Idea:** Collections Of Optimizations (crittersandcompanions.memoNecklaceLookup), idea text only

With Collections Of Optimizations: COO's crittersandcompanions.memoNecklaceLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real 2.3.5 class: 5,000 random players (inventories and extra slots) and 20,000 random item lists: the same necklace object every time, one extra-slot lookup per call as before; one lookup over 36 slots 1,119 ns and 752 bytes -> 667 ns and 512 bytes (Ryzen 9 3900X, Ryzen 9 3900X, interleaved medians).

---

### crittersandcompanions_leash_render_empty_skip

**Since:** 1.0.49 · **Target:** Critters and Companions 2.3.5 and 2.7.1 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`LeashEmptyEterdeltaMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_coo49/LeashEmptyEterdeltaMixin.java), [`LeashEmptyBonsaiMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_coo49/LeashEmptyBonsaiMixin.java)

**Critters and Companions: no iterator for entities nobody leashes.** After a living entity is drawn, Critters and Companions draws the silk leashes tied to it, and opens a new iterator over its (nearly always empty) list of leash holders to do so, for every drawn entity on every frame. The switch hands that loop the shared empty iterator when the list is empty: the loop ends at once, as before, and a list with holders keeps its own iterator. Nothing drawn changes. None of Critters and Companions' code is copied.

**Idea:** Collections Of Optimizations (crittersandcompanions.skipEmptyLeashRender), idea text only

With Collections Of Optimizations: COO's crittersandcompanions.skipEmptyLeashRender makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline: the transformed renderer's only iterator call goes through the switch (2.3.5 and 2.7.1); one empty leash loop 4.12 ns and 32 bytes -> 0.78 ns and 0 bytes (Ryzen 9 3900X, Ryzen 9 3900X, interleaved medians).

---

### crittersandcompanions_food_scan_interval

**Since:** 1.0.49 · **Target:** Critters and Companions 2.3.5 and 2.7.1 · **Side:** SERVER · **Kind:** change

**Mixins:** [`FoodScanEterdeltaMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_coo49/FoodScanEterdeltaMixin.java), [`FoodScanBonsaiOtterMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_coo49/FoodScanBonsaiOtterMixin.java), [`FoodScanBonsaiLeafMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_coo49/FoodScanBonsaiLeafMixin.java)

**Critters and Companions: idle otters look for dropped food less often.** An otter (and in 2.7.1 a leaf insect) with nothing in its mouth looks for every dropped item within 8 blocks of it each time its food goal is checked (every other tick). With the switch on an idle critter searches only every few ticks; in between it sees no food, as an empty search does. A critter that already found food keeps searching on every check while it goes for the item.

**Trade-off** (off by default): a dropped item can be noticed up to (value - 1) ticks later than before, and an item that disappears again within that time may be missed by an idle otter.

**Value:** game ticks between the searches of an idle critter, default 4 (COO's default), range 1-200 (1 or 2 = as before)

**Idea:** Collections Of Optimizations (crittersandcompanions.critterItemScanInterval), idea text only

With Collections Of Optimizations: COO's crittersandcompanions.critterItemScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real 2.3.5 goal over 400 random item timelines of 600 ticks: every search answers what the world holds, running goals search on every check; at 4: items noticed at most 3 ticks later (largest seen 2), idle searches 74,018 -> 38,227 (1.9x fewer); at 8: at most 7 later (largest seen 6), 74,018 -> 20,305 (3.6x fewer).

**Ships switched off.** Set the key to `true` to use it.

---

### crittersandcompanions_behaviour_fast_path

**Since:** 1.0.49 · **Target:** Critters and Companions 2.7.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BehaviourFastPathBonsaiMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/crittersandcompanions_coo49/BehaviourFastPathBonsaiMixin.java)

**Critters and Companions: a critter's behaviour is read straight from its list.** Critters and Companions 2.7.1 keeps a list of behaviours on every entity, and its critters' models and goals ask that list for one behaviour by class, wrapping the answer in two Optional objects on the way. The switch hands back a behaviour that is there directly; a missing one (and a list of a modded kind) still goes through Critters and Companions' own code, with its own error. Same answers, same errors. None of Critters and Companions' code is copied.

**Idea:** Collections Of Optimizations (crittersandcompanions.fastBehaviourLookup), idea text only

With Collections Of Optimizations: COO's crittersandcompanions.fastBehaviourLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline against the mod's own class in the same run: 4,000 random behaviour lists give the same answers, walks and errors (48,000 lookups); one lookup 6.5-7.7 ns and 32 bytes -> 3.2-5.8 ns and none in three runs (Ryzen 9 3900X, interleaved medians). The empty-list walk and the Optional lookup were measured too and are left alone: no dependable gain there.
