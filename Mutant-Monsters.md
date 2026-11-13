# Mutant Monsters

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Mutant Monsters 8.0.7** (mod id `mutantmonsters`): the creeper-minion shoulder check skips empty shoulders. Since 1.0.49 the limit check made before a mutant's body part, an endersoul fragment or a creeper minion egg joins the world counts a list kept per entity type instead of walking every entity of the dimension. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mutantmonsters_empty_shoulder_skip`](#mutantmonsters_empty_shoulder_skip) | Mutant Monsters 8.0.7 | BOTH | 1.0.30 | opt |
| [`mutantmonsters_spawn_limit_index`](#mutantmonsters_spawn_limit_index) | Mutant Monsters 8.0.7 | SERVER | 1.0.49 | opt |

---

### mutantmonsters_empty_shoulder_skip

**Since:** 1.0.30 · **Target:** Mutant Monsters 8.0.7 · **Side:** BOTH (every player tick, on the server and on each client) · **Kind:** opt

**Mixin:** [`PlayerEventsHandlerShoulderMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mutantmonsters_c2/PlayerEventsHandlerShoulderMixin.java)

**Mutant Monsters: the creeper-minion shoulder check skips empty shoulders.** On every player tick Mutant Monsters looks at both shoulders for its creeper minion, which hisses now and then. It turned the shoulder's entity name into an id and looked it up in the entity list even when the shoulder was empty (no name at all), which can only find nothing. Empty shoulders now skip that lookup. A shoulder with anything named on it (a parrot, a minion, anything else) still goes through Mutant Monsters' own check, unchanged.

**Measured:** offline on Mutant Monsters' own class, 200,000 player ticks with every kind of shoulder (empty, parrots, minions, silenced, broken names, client and server) gave the same sounds, random numbers and errors; a player tick with two empty shoulders 49.4 -> 8.3 ns and 48 -> 0 bytes.

---

### mutantmonsters_spawn_limit_index

**Since:** 1.0.49 · **Target:** Mutant Monsters 8.0.7 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`EntityLookupTypeCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mutantmonsters_c49/EntityLookupTypeCountMixin.java), [`LevelEntityGetterAdapterAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mutantmonsters_c49/LevelEntityGetterAdapterAccessor.java), [`SpawnLimitMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mutantmonsters_c49/SpawnLimitMixin.java)

**Mutant Monsters counts its limited mobs without walking every entity.** Before a mutant's body part, endersoul fragment or creeper minion egg joins the world, Mutant Monsters counts the ones already there to keep within its limit, by walking every entity of the dimension. The switch keeps a list per entity type in step with the game's own entity table and counts that list instead; the count, and so the decision, is the same.

**Idea:** Collections Of Optimizations (mutantmonsters.leanSpawnLimitScan), idea text only

With Collections Of Optimizations: COO's mutantmonsters.leanSpawnLimitScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Mutant Monsters 8.0.7 and 8.0.8 (Ryzen 9 3900X): 72,000 spawn decisions in 300 random worlds with adds, removals, reused ids and type changes were the same with the switch on and off; one decision among 2,000 entities 15,571 -> 506 ns.

**Fixed in 1.0.50.** This control looked up methods of an entity's class by listing all of them. On a dedicated server that listing fails when one of the methods names a class that only clients have, so once a Mutant Monsters body part, endersoul fragment or creeper minion egg had spawned in a level, adding such an entity there (Rats' mounts, for example) failed, which can stop the server. It now asks about the one method it needs.
