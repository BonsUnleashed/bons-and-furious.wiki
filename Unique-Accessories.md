# Unique Accessories

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Unique Accessories 1.3.3 (Curios 5.14.1)** (mod id `uniqueaccessories`), all server-side: the Waist Warmer check looks at freezing first, so an entity that is not freezing no longer searches its curio slots every tick, and the Rose of Temptation cleanup leaves out its scan of all mobs within 32 blocks of each player while the world holds no lured mob. One is a trade-off that ships switched off: lured mobs get a new path every few ticks (10 by default) instead of every tick, so they walk toward where the player was up to that many ticks ago. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`uniqueaccessories_rose_cleanup_candidates`](#uniqueaccessories_rose_cleanup_candidates) | Unique Accessories 1.3.3 (Curios 5.14.1) | SERVER | 1.0.49 | opt |
| [`uniqueaccessories_rose_repath_interval`](#uniqueaccessories_rose_repath_interval) | Unique Accessories 1.3.3 | SERVER | 1.0.49 | change |
| [`uniqueaccessories_waist_warmer_frozen_first`](#uniqueaccessories_waist_warmer_frozen_first) | Unique Accessories 1.3.3 (Curios 5.14.1) | SERVER | 1.0.49 | opt |

---

### uniqueaccessories_waist_warmer_frozen_first

**Since:** 1.0.49 · **Target:** Unique Accessories 1.3.3 (Curios 5.14.1) · **Side:** SERVER · **Kind:** opt

**Mixin:** [`UaWaistWarmerGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/uniqueaccessories_coo49/UaWaistWarmerGateMixin.java)

**Unique Accessories: the Waist Warmer check skips entities that are not freezing.** Every living entity searches its curio slots for a Waist Warmer on every server tick, only to thaw it when it is freezing. When the curio slots are not about to change size, the switch looks at the freezing first: an entity that is not freezing no longer searches its slots (with or without a Waist Warmer nothing would have happened), and a freezing one gets its answer from the shared curio check, which finds the same Waist Warmer without building a list. An entity without curio slots answers as before, and every other entity searches its slots exactly as before (the same search, with no second look-up of its slots), so the Waist Warmer works exactly as it did.

**Idea:** Collections Of Optimizations (uniqueaccessories.leanWaistWarmerScan), idea text only

With Collections Of Optimizations: COO's uniqueaccessories.leanWaistWarmerScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** against Unique Accessories' own unmodified class, one JVM per arm x 3 pairs (Ryzen 9 3900X, Ryzen 9 3900X): an entity without curio slots 5.1 -> 5.2 ns (the timer's step; 0.997 in one JVM), a player with 6 slots not freezing 108.5 -> 24.5 ns, with 1 slot 31.2 -> 19.6 ns, a freezing player 95.3 -> 51.6 ns, another inventory implementation 96.4 -> 91.0 ns; 4,000 random entities identical to the unmodified handler.

---

### uniqueaccessories_rose_cleanup_candidates

**Since:** 1.0.49 · **Target:** Unique Accessories 1.3.3 (Curios 5.14.1) · **Side:** SERVER · **Kind:** opt

**Mixins:** [`UaRoseCleanupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/uniqueaccessories_coo49/UaRoseCleanupMixin.java), [`UaEntityLoadRoseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/uniqueaccessories_coo49/UaEntityLoadRoseMixin.java), [`UaRoseDataAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/uniqueaccessories_coo49/UaRoseDataAccessor.java), [`UaServerLevelRoseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/uniqueaccessories_coo49/UaServerLevelRoseMixin.java)

**Unique Accessories: the Rose of Temptation cleanup scans only while a mob is lured.** For every player on every server tick Unique Accessories scans all mobs within 32 blocks to end Rose of Temptation speed boosts that have run out. The switch remembers, per world, which mobs got a boost (or came back from the save with one) and leaves the scan out while that world holds none of them: then there is nothing it could end. While a lured mob is around the scan runs as before, so every boost ends as it did. Exact variant: the scans left out no longer give the mobs near a player an empty ForgeData entry.

**Idea:** Collections Of Optimizations (uniqueaccessories.skipRoseCleanupScan), idea text only

With Collections Of Optimizations: COO's uniqueaccessories.skipRoseCleanupScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** against Unique Accessories' own unmodified class, one JVM per arm x 3 pairs (Ryzen 9 3900X, Ryzen 9 3900X): 200 mobs around a player with no lured mob 3,369 -> 134 ns per cleanup (25x), a whole player tick without a Rose 5,846 -> 2,713 ns; with a lured mob around (the scan runs) 3,270 -> 3,237 ns, the boost of a lured mob 62.5 -> 61.0 ns, 3.3 ns added to an entity load; 300 random worlds x 40 steps identical to the unmodified mod.

---

### uniqueaccessories_rose_repath_interval

**Since:** 1.0.49 · **Target:** Unique Accessories 1.3.3 · **Side:** SERVER · **Kind:** change

**Mixin:** [`UaRoseRepathMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/uniqueaccessories_coo49/UaRoseRepathMixin.java)

**Unique Accessories: Rose of Temptation mobs get a new path every few ticks.** While a player holds or wears a Rose of Temptation, every lured mob is sent a new path to the player on every tick. With the switch on a lured mob gets a new path only when it has finished or lost its path, or when the set number of ticks has passed.

**Trade-off** (off by default): lured mobs walk toward where the player was up to that many ticks ago.

**Value:** ticks between new paths, default 10 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (uniqueaccessories.roseRepathInterval), idea text only

With Collections Of Optimizations: COO's uniqueaccessories.roseRepathInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** at the default 10, 9 of every 10 path requests of a lured mob are left out (moveTo calls 60,720 -> 7,580 over 200 random worlds x 120 ticks; 200,000 -> 20,000 in the bench); with path finding stubbed out the bench's player tick with 5 lured mobs takes 823 -> 1,552 ns (Ryzen 9 3900X, Ryzen 9 3900X), while in game each request left out is a path search.

**Ships switched off.** Set the key to `true` to use it.
