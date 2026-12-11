# Wither Reincarnated

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Wither Reincarnated 1.0.5** (mod id `witherreincarnated`): its possession checks, thousands per tick in a crowd, keep their answer per entity instead of walking the entity's capability providers twice each time, and mobs that were never possessed skip their possession tick. While a world holds no wither, the mobs' search for a wither to flee from and the client's wither music skip their walk over the entities; with a wither anywhere in that world both run as before. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`witherreincarnated_possession_handles`](#witherreincarnated_possession_handles) | Wither Reincarnated 1.0.5 | BOTH | 1.0.49 | opt |
| [`witherreincarnated_wither_scan_presence_gate`](#witherreincarnated_wither_scan_presence_gate) | Wither Reincarnated 1.0.5 | BOTH | 1.0.49 | opt |

---

### witherreincarnated_possession_handles

**Since:** 1.0.49 · **Target:** Wither Reincarnated 1.0.5 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`WitherPossessedHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/WitherPossessedHandlesMixin.java)

**Wither Reincarnated's possession checks reuse each entity's handle.** Wither Reincarnated asks whether a mob is possessed from its team, ally, attack, wander and sound hooks and eight AI goals, thousands of times per tick in a crowd, and runs a possession tick for every mob every tick; each ask walks all of the entity's capability providers twice. The answer is now kept in forge_capability_handle_layer's table and handed out again while the entity's capabilities are valid and unchanged, and a mob that has never been possessed (nothing would change in its possession tick) skips that tick.

**Idea:** Collections Of Optimizations (witherreincarnated.fastPossessionChecks), idea text only

With Collections Of Optimizations: COO's witherreincarnated.fastPossessionChecks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** a possession check 43.30 -> 12.10 ns on mobs with the data and 30.09 -> 5.65 ns on entities without it, the possession tick of a never-possessed mob 42.03 -> 9.87 ns (Core Ultra 9 285K); 93,565 asks and 20,000 twin ticks identical, 105,379 shadow checks without a mismatch.

---

### witherreincarnated_wither_scan_presence_gate

**Since:** 1.0.49 · **Target:** Wither Reincarnated 1.0.5 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`AvoidWitherScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/witherreincarnated_coo49/AvoidWitherScanMixin.java), [`WitherMusicScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/witherreincarnated_coo49/WitherMusicScanMixin.java)

**Wither Reincarnated: no wither searches while no wither exists.** Wither Reincarnated makes mobs flee from withers: every mob that is not undead looks for a wither within 64 blocks every other tick, searching a 129-block cube of entities each time. On the client its wither music looks at every entity of the world every tick to find withers. While a world holds no wither at all (Bons and Furious keeps a count of the withers in each world), the mobs' search skips its walk over the entities and the music skips its look; with a wither anywhere in that world both run exactly as shipped, so fleeing and the music are unchanged.

**Idea:** Collections Of Optimizations (witherreincarnated.skipIdleWitherScans), idea text only

With Collections Of Optimizations: COO's witherreincarnated.skipIdleWitherScans makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Wither Reincarnated 1.0.5 (Ryzen 9 3900X): 1,100 random worlds with withers added, moved and removed: 13,696 mob checks and 4,800 client ticks gave the same answers, the same music and the same stops; per mob check with 300 other mobs around 2,899 -> 48.5 ns, per client tick with 1,000 entities 2,064 -> 49.0 ns; with a wither in the world the same as before (2,792 and 2,809 ns, 4,316 and 4,309 ns)
