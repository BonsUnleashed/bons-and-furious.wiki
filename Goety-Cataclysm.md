# Goety Cataclysm

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0)** (mod id `goety_cataclysm`): an idle Draugr Necromancer's summon check no longer walks every creature around it to count its servants, and Goety Cataclysm's pass over the golem types on every world and dimension unload, which changes nothing, is skipped. One is a fix: its five golem types are registered once instead of on every world and dimension load, so its own list of them no longer grows by five entries each time. One is a gameplay fix that ships switched off: the Ring of Want's bonus for kills of Cataclysm creatures tests the creature's name key instead of its displayed name, which almost never contains the word cataclysm, so the bonus applies to every creature of L_Ender's Cataclysm and Goety Cataclysm as intended. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`goety_cataclysm_golem_types_once`](#goety_cataclysm_golem_types_once) | Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0 with Goety 2.5.58.4) | BOTH | 1.0.49 | fix |
| [`goety_cataclysm_golem_unload_skip`](#goety_cataclysm_golem_unload_skip) | Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0) | BOTH | 1.0.49 | opt |
| [`goety_cataclysm_summon_goal_scan_after_check`](#goety_cataclysm_summon_goal_scan_after_check) | Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0 with Goety 2.5.58.4) | BOTH | 1.0.49 | opt |
| [`goety_cataclysm_want_looting_key_check`](#goety_cataclysm_want_looting_key_check) | Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0) | BOTH | 1.0.49 | change |

---

### goety_cataclysm_summon_goal_scan_after_check

**Since:** 1.0.49 · **Target:** Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0 with Goety 2.5.58.4) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`GcDraugrSummonScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goety_summon_coo49/GcDraugrSummonScanMixin.java)

**Goety Cataclysm: an idle Draugr Necromancer's summon check skips its servant count.** The Draugr Necromancer asks on every AI check whether to summon servants. It first counts every living servant of its own within 64 blocks (16 up and down), walking every creature around it, and only then asks the rest of the test (a living target within 12 blocks, no spell being cast, no cooldown), which answers no whenever it is idle. With the switch the rest of the test is asked first, once, and its answer is used where the goal asks it; when it answers no, the count still runs (the level's own hooks and counters see it) but leaves out its walk over the creatures (see vanilla_entity_walk_skip), and the check answers no as before. When it answers yes the count runs as before.

**Idea:** Collections Of Optimizations (goetycataclysm.leanNecromancerSummonCheck), idea text only

With Collections Of Optimizations: COO's goetycataclysm.leanNecromancerSummonCheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real goal and Goety Cataclysm's own Draugr Necromancer on the game's own level (Core Ultra 9 285K): 400 random states (targets near, far, dead or none, casting, cooldowns, owned and stray servants): the same answers as an independent model and as the original, the same profiler counts, the walk left out exactly when the rest of the test answers no (part of 16,861 checks, 0 failures); the same code in 1.20-1.7.0; against the shipped goal (three copies each, Ryzen 9 3900X, 9 rounds, interleaved, median): an idle Draugr Necromancer among 300 creatures 6,641.6 -> 42.4 ns per check, among 10 671.2 -> 43.1 ns; with a target close by 6,717.0 -> 6,674.3 ns and 697.7 -> 702.7 ns.

---

### goety_cataclysm_golem_types_once

**Since:** 1.0.49 · **Target:** Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0 with Goety 2.5.58.4) · **Side:** BOTH · **Kind:** fix

**Mixin:** [`GcGolemTypesOnceMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetycataclysm_coo49/GcGolemTypesOnceMixin.java)

**Goety Cataclysm: its golem types are registered once, not on every world load.** Goety Cataclysm adds its five golem types (Ender Golem, Coral Golem, three Coralssus kinds) on every world and dimension load. Goety keeps the first registration of each name, but Goety Cataclysm's own list of its types grows by five entries on every load, and the unload sweep walks that list against every golem type. With the switch the registration runs once, on the first load that completes; the golem types, their molds and their order are the same.

**Idea:** Collections Of Optimizations (goetycataclysm.registerGolemsOnce), idea text only

With Collections Of Optimizations: COO's goetycataclysm.registerGolemsOnce makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes in three separate games (as shipped, switch on, switch off), Forge's enum extension applied to Goety's GolemType (Core Ultra 9 285K): 40 world loads: the same 15 golem types in the same order with the same mold classes in every game, the same molds for all 13 golem block states, Goety Cataclysm's list 200 entries as shipped and 5 with the switch (83 checks, 0 failures); a later world load 814.5 ns and 192 B -> 293.0 ns and 16 B (11 rounds, interleaved, median).

---

### goety_cataclysm_golem_unload_skip

**Since:** 1.0.49 · **Target:** Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`GcGolemUnloadSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetycataclysm_coo49/GcGolemUnloadSkipMixin.java)

**Goety Cataclysm: the world unload sweep that changes nothing is skipped.** On every world and dimension unload Goety Cataclysm copies Goety's golem type list and, for each of its own types, builds a copy of it without that type, then drops every copy: nothing is changed or kept. The switch skips the sweep.

**Idea:** Collections Of Optimizations (goetycataclysm.skipGolemUnloadSweep), idea text only

With Collections Of Optimizations: COO's goetycataclysm.skipGolemUnloadSweep makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes (Core Ultra 9 285K): the sweep's code writes nothing (census), and in the three games the golem types and Goety Cataclysm's list are the same after unloads; one unload after 50 world loads 352.9 ns and 472 B -> 4.8 ns and 32 B (11 rounds, interleaved, median).

---

### goety_cataclysm_want_looting_key_check

**Since:** 1.0.49 · **Target:** Goety Cataclysm 1.20-1.9.2 (and 1.20-1.7.0) · **Side:** BOTH (the loot is decided on the server) · **Kind:** change

**Mixin:** [`GcWantLootingKeyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetycataclysm_coo49/GcWantLootingKeyMixin.java)

**Goety Cataclysm: the Ring of Want counts Cataclysm creatures in every language.**

**Gameplay fix** (off by default): Goety Cataclysm's Ring of Want bonus for kills of Cataclysm creatures decides by looking for "cataclysm" in the creature's displayed name, which is a name like "Ender Golem" (in any language) and almost never contains the word, so the bonus does not apply. With this on, the test reads the creature's name key (entity.cataclysm.ender_golem and the like) instead, so the bonus applies to every creature of L_Ender's Cataclysm and Goety Cataclysm as intended; names that are not translation keys are tested as before.

**Idea:** Collections Of Optimizations (goetycataclysm.fixWantLootingCheck), idea text only

With Collections Of Optimizations: COO's goetycataclysm.fixWantLootingCheck makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real loot handler: all 124 vanilla entity types have a translatable description of their name key; a Cataclysm creature "Wave" (key entity.cataclysm.wave) and a Goety Cataclysm golem were missed as shipped and counted with the switch; a vanilla zombie stays not counted; a literal name containing "cataclysm" counts either way (139 checks, 0 failures).

**Ships switched off.** Set the key to `true` to use it.
