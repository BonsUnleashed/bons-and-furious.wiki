# Summonity

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Four controls for **Summonity 0.1.7.1 (0.1.7 the same)** (mod id `summonity`), all server-side: a summoned copper drone keeps the ids of its two support bonuses instead of building them from a hashed text twice per tick. Three are trade-offs that ship switched off: an owner's minion list is searched once per tick and shared by the later asks of that tick (a minion crossing the search box's edge or changing owner is seen a tick later), the Stardust Dragon reuses its part list for up to 4 ticks (a part that leaves its box or comes in with a loaded chunk is noticed later), and idle minions look for a target only every few ticks (every 4th by default), so they notice a new target a little later. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`summonity_dragon_parts_memo`](#summonity_dragon_parts_memo) | Summonity 0.1.7.1 (0.1.7 the same) | SERVER | 1.0.49 | change |
| [`summonity_drone_modifier_id_memo`](#summonity_drone_modifier_id_memo) | Summonity 0.1.7.1 (0.1.7 the same) | SERVER | 1.0.49 | opt |
| [`summonity_idle_target_scan_interval`](#summonity_idle_target_scan_interval) | Summonity 0.1.7.1 (and 0.1.7) | SERVER | 1.0.49 | change |
| [`summonity_owned_minions_tick_memo`](#summonity_owned_minions_tick_memo) | Summonity 0.1.7.1 (0.1.7 the same) | SERVER | 1.0.49 | change |

---

### summonity_drone_modifier_id_memo

**Since:** 1.0.49 · **Target:** Summonity 0.1.7.1 (0.1.7 the same) · **Side:** SERVER · **Kind:** opt

**Mixin:** [`SummonityDroneIdMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/summonity_coo49/SummonityDroneIdMixin.java)

**Summonity: copper drones keep their two support bonus ids.** A summoned copper drone works out the ids of its two support bonuses (armor and speed) twice per tick, each time by building a text, hashing it and making a new id from the hash, and the answer depends on nothing but the drone's own id. With the switch the two answers are kept on the drone and handed out again while its id is the same object; a drone whose id changes gets new answers. The kept ids are equal to new ones in every way the game compares them.

**Idea:** Collections Of Optimizations (summonity.memoDroneModifierIds), idea text only

With Collections Of Optimizations: COO's summonity.memoDroneModifierIds makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real drone method: 3,000 drones with random and changing ids, 72,000 asks per arm, every answer equal (94,956 kept answers handed out); one ask 287.6 ns and 544 B -> 25.1 ns and 16 B (Ryzen 9 3900X, interleaved medians).

---

### summonity_owned_minions_tick_memo

**Since:** 1.0.49 · **Target:** Summonity 0.1.7.1 (0.1.7 the same) · **Side:** SERVER · **Kind:** change

**Mixin:** [`SummonityOwnedMinionsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/summonity_coo49/SummonityOwnedMinionsMixin.java)

**Summonity: an owner's minion list is searched once per tick.** Summoned minions ask for their owner's minion list several times per tick (formation slots, focus targets, slot counts), and every ask searches all mobs in a 257 block box around the owner. With the switch the first ask of a tick searches as shipped and the later asks of the same owner in the same tick get that list; in a tick in which a summoned minion joined or left a world every ask searches as shipped, so summons and deaths are seen at once.

**Trade-off** (off by default): within one tick, a minion or owner crossing the box's edge, a minion changing owner or a minion loaded with its chunk is seen at the next tick.

**Idea:** Collections Of Optimizations (summonity.cacheOwnedMinionScans), idea text only

With Collections Of Optimizations: COO's summonity.cacheOwnedMinionScans makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real minion helper with three owners, minions and zombies over 2,000 ticks of random summons, deaths, moves, owner changes and asks: 15,531 asks, 15,138 identical, the other 393 only after a move or owner change earlier in the same tick; every ask of the 1,433 ticks with a summon or a death searched as shipped; with ten minions and 300 other mobs, twelve asks per tick 8,550 ns and 7,528 B -> 718 ns and 630 B per ask (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### summonity_dragon_parts_memo

**Since:** 1.0.49 · **Target:** Summonity 0.1.7.1 (0.1.7 the same) · **Side:** SERVER · **Kind:** change

**Mixin:** [`SummonityDragonPartsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/summonity_coo49/SummonityDragonPartsMixin.java)

**Summonity: the Stardust Dragon reuses its part list for a few ticks.** The Stardust Dragon's head searches every dragon entity in a box 64 blocks around itself for its own body parts when it moves its body and again when it attacks, every tick. With the switch the list found by its chain repair or by an earlier search is reused while it is less than 5 ticks old and every part in it is still in the world; a part the head spawns makes it search again.

**Trade-off** (off by default): for up to 4 ticks a part that leaves the 64 block box, or a part added by other means (such as chunk loading), is noticed later.

**Idea:** Collections Of Optimizations (summonity.cacheDragonParts), idea text only

With Collections Of Optimizations: COO's summonity.cacheDragonParts makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real dragon wrappers over 4,000 ticks of random part removals, respawns and chain repairs: the kept list reused 6,017 times, only while younger than 5 ticks with no part removed, searched as shipped 6,763 times; a head's two part searches among 300 zombies 7,544 ns and 4,466 B -> 974 ns and 506 B per tick (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### summonity_idle_target_scan_interval

**Since:** 1.0.49 · **Target:** Summonity 0.1.7.1 (and 0.1.7) · **Side:** SERVER · **Kind:** change

**Mixin:** [`SummonityIdleScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/summonity_coo49/SummonityIdleScanMixin.java)

**Summonity: idle minions look for a target every few ticks.** A summoned minion without a target searches every mob within its owner's minion range for the nearest valid one on every tick. With the switch an idle minion searches only on every Nth tick (spread over the minions by their ids) and keeps no target in between; commanded targets and the target it already has are handled as before.

**Trade-off** (off by default): an idle minion notices a new target up to N-1 ticks later.

**Value:** ticks between an idle minion's target searches, default 4 (COO's default), range 1-100; 1 searches every tick.

**Idea:** Collections Of Optimizations (summonity.idleTargetScanInterval), idea text only

With Collections Of Optimizations: COO's summonity.idleTargetScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real search wrappers of all 20 minion classes: 8,000 asks, searched as shipped exactly on the scan ticks (5,021) and answered empty otherwise (2,979; with the value 2: 5,998 and 2,002); 20 idle copper golems among 300 zombies 43,111 ns and 34,938 B -> 11,565 ns and 10,480 B per tick at the value 4 (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.
