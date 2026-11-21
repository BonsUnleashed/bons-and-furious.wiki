# More Artifacts

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **More Artifacts 1.5.5** (mod id `moreartifacts`). One is a fix: nine of its player maps only grew, so every player who logged in stayed in memory. They now let go of players who left. Since 1.0.49 the equip check that runs twice per player tick reads the curio slots once instead of searching them again for each of its 49 artifacts. A trade-off that ships switched off runs that check once per tick, at its end, so damage taken in the tick an artifact is put on or taken off still uses the previous totals. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`moreartifacts_equip_state_single_pass`](#moreartifacts_equip_state_single_pass) | More Artifacts 1.5.5 (Curios 5.14.1) | BOTH | 1.0.49 | opt |
| [`moreartifacts_equip_tick_end_only`](#moreartifacts_equip_tick_end_only) | More Artifacts 1.5.5 | BOTH | 1.0.49 | change |
| [`stale_player_map_purge_moreartifacts`](#stale_player_map_purge_moreartifacts) | More Artifacts 1.5.5 | BOTH | 1.0.45 | fix |

---

### stale_player_map_purge_moreartifacts

**Since:** 1.0.45 · **Target:** More Artifacts 1.5.5 · **Side:** BOTH · **Kind:** fix

**Mixins:** [`MoreArtifactsDamageEventsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsDamageEventsMixin.java), [`MoreArtifactsUtilsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsUtilsMixin.java), [`MoreArtifactsTeleportMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsTeleportMixin.java), [`MoreArtifactsNecroplasmMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsNecroplasmMixin.java), [`MoreArtifactsSpectreMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsSpectreMixin.java)

**More Artifacts lets go of players who left.** Nine of More Artifacts' player maps (damage bonuses, equipped artifacts, heal and teleport cooldowns, amulet cooldowns) only grow, so every player who logged in stayed in memory. Now a server drops a player's entries at logout, a respawned player takes over its predecessor's entries (same id, same values), and a client empties them when the session ends; maps that both the client and a built-in server write are changed only while one thread can touch them.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only

**Measured:** scripted server, client and single-player sessions on the real classes: the same answers on and off (Core Ultra 9 285K).

---

### moreartifacts_equip_state_single_pass

**Since:** 1.0.49 · **Target:** More Artifacts 1.5.5 (Curios 5.14.1) · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MaEquipStateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/moreartifacts_coo49/MaEquipStateMixin.java)

**More Artifacts: the equip check reads the curio slots once.** Twice per player tick, on the client and the server, More Artifacts checks which of its 49 artifacts the player wears, and it searches all of the player's curio slots once for every artifact, 49 full searches per check. When nothing in those slots is about to change (no slot size update pending, Curios' own inventory), the switch reads the slots once and lets More Artifacts check only the artifacts it found there; the artifacts it did not find are exactly the ones those searches would not have found (a player without curio slots wears none). The result, the shields check and the damage totals are the same as before.

**Idea:** Collections Of Optimizations (moreartifacts.fastEquipState), idea text only

With Collections Of Optimizations: COO's moreartifacts.fastEquipState makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** against More Artifacts' own unmodified classes, one JVM per arm x 3 pairs (Ryzen 9 3900X, Ryzen 9 3900X): 8 slot types x 2 slots, nothing worn 4,947 -> 197 ns per equip check (25x), 3 worn 5,265 -> 441 ns (12x), 1 slot 867 -> 33 ns, no curio slots 87 -> 21 ns, another inventory implementation (stands aside) 5,328 -> 4,192 ns (0.984 in one JVM); a player tick (start + end) 10,841 -> 929 ns; 4,000 random players identical to the unmodified method.

---

### moreartifacts_equip_tick_end_only

**Since:** 1.0.49 · **Target:** More Artifacts 1.5.5 · **Side:** BOTH · **Kind:** change

**Mixin:** [`MaTickEndMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/moreartifacts_coo49/MaTickEndMixin.java)

**More Artifacts: the equip check runs once per player tick.** More Artifacts compares the player's worn artifacts with the last ones and recomputes its damage totals at the start and at the end of every player tick. With the switch on it does that at the end of the tick only.

**Trade-off** (off by default): an artifact put on or taken off counts from the end of the player's next tick instead of its start, so damage taken during that one tick (fire, lava, falling, drowning, poison) still uses the previous totals.

**Idea:** Collections Of Optimizations (moreartifacts.tickEndPhaseOnly), idea text only

With Collections Of Optimizations: COO's moreartifacts.tickEndPhaseOnly makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** against More Artifacts' own unmodified classes, one JVM per arm x 3 pairs (Ryzen 9 3900X, Ryzen 9 3900X): a player tick (start + end, 2 artifacts worn) 10,783 -> 503 ns with this switch and the single pass on, 10,841 -> 929 ns with the single pass alone; in 200 random players x 40 ticks every end-of-tick total is the same, and 920 of 8,000 start-of-tick totals still had the previous artifacts (each after a change just before that tick).

**Ships switched off.** Set the key to `true` to use it.
