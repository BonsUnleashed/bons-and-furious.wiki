# Goety Hostility

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Goety Hostility 1.4.4** (mod id `goetyhostility`): a Squall Golem that already has a target leaves out the walk of the wake-up search it runs on every tick, whose answer cannot change anything while it has one, and the Wildfire's check of the eight blocks below it stops at the first block that is not air. On the client, the per-entity boss-music check returns at once for every entity but the Wildfire. Every answer stays the same. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`goetyhostility_boss_music_class_gate`](#goetyhostility_boss_music_class_gate) | Goety Hostility 1.4.4 | CLIENT | 1.0.49 | opt |
| [`goetyhostility_squall_golem_scan_skip`](#goetyhostility_squall_golem_scan_skip) | Goety Hostility 1.4.4 | BOTH | 1.0.49 | opt |
| [`goetyhostility_wildfire_drop_probe_lean`](#goetyhostility_wildfire_drop_probe_lean) | Goety Hostility 1.4.4 | BOTH | 1.0.49 | opt |

---

### goetyhostility_boss_music_class_gate

**Since:** 1.0.49 · **Target:** Goety Hostility 1.4.4 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`GoetyHostilityBossMusicGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goety_boss_music_gates/GoetyHostilityBossMusicGateMixin.java)

**Goety Hostility: the per-entity boss-music check returns at once for every entity but the Wildfire.** Every client tick Goety Hostility runs a check for every living entity: it reads Goety's boss-music option, looks up the entity's Goety data twice, may ask the target's owner and tests an entity-type tag, and acts (the Wildfire's theme) only for its Wildfire. For any other entity the check now returns at its start; the Wildfire's theme starts exactly as before.

**Idea:** Collections Of Optimizations (goetyhostility.leanBossMusicTick), idea text only

**Measured:** offline on the handler's bytecode: its only effects (4 instructions) sit inside the Wildfire test; the handler for another entity now costs 6.9 ns and no memory per call (Ryzen 9 3900X).

---

### goetyhostility_squall_golem_scan_skip

**Since:** 1.0.49 · **Target:** Goety Hostility 1.4.4 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`GhSquallGolemScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetyhostility_coo49/GhSquallGolemScanMixin.java)

**Goety Hostility: a Squall Golem with a target skips its wake-up search.** A Squall Golem standing guard searches every living creature within 6 blocks of it on every tick for a player that can see it, which keeps it awake. While the golem has a target it stays awake whatever the search finds, and the answer is used for nothing else. With the switch, while the golem has a target, the search still runs (the level's own hooks and counters see it) but leaves out its walk over the entities (see vanilla_entity_walk_skip) and the player and line of sight checks after it; without a target everything runs as before.

**Idea:** Collections Of Optimizations (goetyhostility.leanGolemProximityScan), idea text only

With Collections Of Optimizations: COO's goetyhostility.leanGolemProximityScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes and the game's own level (Ryzen 9 3900X): the targeting rule checked on Goety's real code for players, other creatures, golems and game modes; 300 random worlds with golems, creatures and players: the walk left out exactly in the 152 searches of a golem with a target, the same profiler counts, the stock search in the other 148 (930 checks, 0 failures); per search with a target and 300 pigs around 878.0 ns and 528 B -> 31.2 ns and 72 B (11 rounds, interleaved, median); a golem without a target (the search runs in full) against the shipped call (Core Ultra 9 285K): 417.9 -> 415.9 ns beside 300 pigs, 72.5 -> 73.7 ns beside 10.

---

### goetyhostility_wildfire_drop_probe_lean

**Since:** 1.0.49 · **Target:** Goety Hostility 1.4.4 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`GhWildfireDropProbeMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/goetyhostility_coo49/GhWildfireDropProbeMixin.java)

**Goety Hostility: the Wildfire's drop check stops at the first solid block.** The Wildfire boss checks whether the eight blocks below it are all air, and reads all eight, each from a new block position, even after a block that is not air has decided the answer. The switch reads the same column from the top with one reusable position and answers at the first block that is not air: the same answer, from the same first blocks, with fewer reads.

**Idea:** Collections Of Optimizations (goetyhostility.leanWildfireDropProbe), idea text only

With Collections Of Optimizations: COO's goetyhostility.leanWildfireDropProbe makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real class (Ryzen 9 3900X): 600 random columns (all air, and the first solid block at every height from 0 to 7): the same answers, the switch reading the first blocks of the original's reads in the same order (1,811 checks, 0 failures); per check against the shipped Wildfire class (Core Ultra 9 285K; 11 rounds, interleaved, median): a solid block 3 below 50.5 -> 25.2 ns, all eight blocks air 49.4 -> 47.0 ns, standing on a block 49.9 -> 8.9 ns.
