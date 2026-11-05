# Terra Curio

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Terra Curio 0.2.0 (0.1.13 for two controls)** (mod id `terra_curio`; Terra Curio 0.1.13 still used the mod id `confluence`, and two of the controls are for that build): its attribute replacement table, asked about every living entity on every tick on the client and the server, answers from a copy made once it is filled, without taking its lock, so in single player the two threads no longer wait for each other. When a hostile mob picks the only player of a level as its new target, the search for a player in reach with more aggro is left out, since it could only find that same player. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`terracurio013_aggro_scan_solo_gate`](#terracurio013_aggro_scan_solo_gate) | Terra Curio 0.1.13 (mod id confluence) | SERVER | 1.0.49 | opt |
| [`terracurio013_attribute_map_snapshot`](#terracurio013_attribute_map_snapshot) | Terra Curio 0.1.13 (mod id confluence) | BOTH | 1.0.49 | opt |
| [`terracurio_aggro_scan_solo_gate`](#terracurio_aggro_scan_solo_gate) | Terra Curio 0.2.0 | SERVER | 1.0.49 | opt |
| [`terracurio_attribute_map_snapshot`](#terracurio_attribute_map_snapshot) | Terra Curio 0.2.0 | BOTH | 1.0.49 | opt |

---

### terracurio_aggro_scan_solo_gate

**Since:** 1.0.49 · **Target:** Terra Curio 0.2.0 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`TerraAggroSoloGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terracurio_coo49/TerraAggroSoloGateMixin.java)

**Terra Curio: the aggro retarget pass skips a level with one player.** Whenever a hostile mob picks a player as its new target, Terra Curio looks through every player of that level for one in reach with more aggro and moves the mob onto that player. When the new target is the only player in the level, that search can only find the new target itself, so it can never change anything; the switch then leaves it out (the mob's follow range is still read, as before). With two or more players, or a target that is not the level's player, the search runs as before, so mobs pick the same targets as they did.

**Idea:** Collections Of Optimizations (terracurio.skipIdleAggroScan), idea text only

**Measured:** against Terra Curio's own unmodified class, one JVM per arm x 3 pairs (Ryzen 9 3900X, Ryzen 9 3900X): a mob targeting the level's only player 67.9 -> 11.2 ns per target change (6.1x; slime 69.9 -> 12.3 ns), with 232 -> 0 B; a mob targeting one of two players (the search runs) 78.9 -> 64.7 ns, target changes the handler's own tests end (not a hostile mob, not a player) 4.98 -> 4.98 ns; 6,000 random worlds identical to the unmodified handler.

---

### terracurio_attribute_map_snapshot

**Since:** 1.0.49 · **Target:** Terra Curio 0.2.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`TerraAttributeMapSnapshotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terracurio_coo49/TerraAttributeMapSnapshotMixin.java)

**Terra Curio: attribute replacement lookups without the table lock.** Terra Curio asks its attribute replacement table (filled once while the game starts) about every living entity on every tick, on the client and the server, and every question takes the table's lock, so in single player the two threads wait for each other. The switch answers from a copy of the table made when Terra Curio has finished filling it; while the table is being filled, or when filling it failed, the table itself answers, so every answer is the same as before.

**Idea:** Collections Of Optimizations (terracurio.leanAttributeMap), idea text only

**Measured:** against Terra Curio's own unmodified class, one JVM per arm x 3 pairs (Ryzen 9 3900X, Ryzen 9 3900X): one question 9.53 -> 7.55 ns (1.26x), two threads asking at once 59.7 -> 7.9 ns (7.6x), before the table is filled 9.44 -> 9.07 ns; 400 random configs (and getter calls during the fill) answer exactly as the unmodified table.

---

### terracurio013_aggro_scan_solo_gate

**Since:** 1.0.49 · **Target:** Terra Curio 0.1.13 (mod id confluence) · **Side:** SERVER · **Kind:** opt

**Mixin:** [`Terra013AggroSoloGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terracurio013_coo49/Terra013AggroSoloGateMixin.java)

**Terra Curio 0.1.13: the aggro retarget pass skips a level with one player.** The same switch as terracurio_aggro_scan_solo_gate, for the older Terra Curio build that still uses the mod id confluence. Whenever a hostile mob picks a player as its new target, Terra Curio looks through every player of that level for one in reach with more aggro and moves the mob onto that player. When the new target is the only player in the level, that search can only find the new target itself, so it can never change anything; the switch then leaves it out (the mob's follow range is still read, as before). With two or more players, or a target that is not the level's player, the search runs as before, so mobs pick the same targets as they did.

**Idea:** Collections Of Optimizations (terracurio.skipIdleAggroScan), idea text only

With Collections Of Optimizations: COO's terracurio.skipIdleAggroScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** against Terra Curio 0.1.13's own unmodified class, one JVM per arm x 3 pairs (Ryzen 9 3900X, Ryzen 9 3900X): a mob targeting the level's only player 66.4 -> 10.8 ns per target change (6.1x; slime 70.4 -> 12.0 ns), with 232 -> 0 B; a mob targeting one of two players (the search runs) 74.0 -> 68.2 ns, target changes the handler's own tests end 4.97 -> 4.96 ns; 6,000 random worlds identical to the unmodified handler.

---

### terracurio013_attribute_map_snapshot

**Since:** 1.0.49 · **Target:** Terra Curio 0.1.13 (mod id confluence) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`Terra013AttributeMapSnapshotMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/terracurio013_coo49/Terra013AttributeMapSnapshotMixin.java)

**Terra Curio 0.1.13: attribute replacement lookups without the table lock.** The same switch as terracurio_attribute_map_snapshot, for the older Terra Curio build that still uses the mod id confluence. Terra Curio asks its attribute replacement table (filled once while the game starts) about every living entity on every tick, on the client and the server, and every question takes the table's lock, so in single player the two threads wait for each other. The switch answers from a copy of the table made when Terra Curio has finished filling it; while the table is being filled, or when filling it failed, the table itself answers, so every answer is the same.

**Idea:** Collections Of Optimizations (terracurio.leanAttributeMap), idea text only

With Collections Of Optimizations: COO's terracurio.leanAttributeMap makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** against Terra Curio 0.1.13's own unmodified class, one JVM per arm x 3 pairs (Ryzen 9 3900X, Ryzen 9 3900X): one question 9.49 -> 7.23 ns (1.31x), two threads asking at once 57.4 -> 7.9 ns (7.3x), before the table is filled 9.50 -> 9.14 ns; 400 random configs (and getter calls during the fill) answer exactly as the unmodified table.
