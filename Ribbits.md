# Ribbits

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Ribbits 3.0.2** (mod id `ribbits`). One is a fix: removing a maraca player that is not in the audience list no longer throws. Since 1.0.45 gardeners and fishermen skip the block reads of their search in sections where it cannot match. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`ribbits_goal_search_sections`](#ribbits_goal_search_sections) | Ribbits 3.0.2 | SERVER | 1.0.45 | opt |
| [`ribbits_performer_absent_guard`](#ribbits_performer_absent_guard) | Ribbits 3.0.2 | BOTH | 1.0.30 | fix |

---

### ribbits_performer_absent_guard

**Since:** 1.0.30 · **Target:** Ribbits 3.0.2 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`PerformerAbsentGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ribbits_c2/PerformerAbsentGuardMixin.java)

**Ribbits: removing a maraca player that is not in the audience list no longer throws.** Ribbits removes a maraca performer by walking that performer's audience list without checking that there is one, so removing a performer it no longer tracks threw an error on the server thread. A missing list is now treated as an empty audience; for a tracked performer everything happens as before, in the same order. The situation is not known to occur with Forge 1.20.1's item handling, so this is a guard.

**Measured:** offline on Ribbits' own class: an untracked performer makes the original throw and the fixed method return; performers with an empty or a three-player audience give the same calls and the same result in both. With Collections Of Optimizations (tested 4.6): its option ribbits.fixPerformerCrash guards the same lookup. While that option is on, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which (since 1.0.36).

---

### ribbits_goal_search_sections

**Since:** 1.0.45 · **Target:** Ribbits 3.0.2 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`RibbitWaterCropsSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ribbits_search/RibbitWaterCropsSearchMixin.java), [`RibbitFishSearchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/ribbits_search/RibbitFishSearchMixin.java)

**Ribbits: gardeners and fishermen skip block reads where their search cannot match.** Every gardener and fisherman Ribbit looks for crops or water around it every other tick during the day: up to 11,979 blocks, nearest first, each read and tested. The search now visits the same blocks in the same order with the same chunk lookups, but skips the read and the test in 16-block sections that hold no crop (gardeners) or no water (fishermen), and, for a gardener whose watering cooldown is running, everywhere, since its test fails there anyway. The block it finds is the same. A level type that reads blocks its own way keeps the original search and is named once in the log.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1): its options ribbits.waterCropsScanInterval and fishScanInterval add scan intervals to the same two searches (a behaviour change; they are numbers, which this switch cannot read). While COO's own mixin plugin applies those copies, this switch steps aside; otherwise this switch applies and leaves COO's copies out. One log line says which.

**Measured:** offline on the transformed goals, Level and ServerLevel with every other mod's mixins on them (Core Ultra 9 285K): 2,400 searches by day and night, with and without the cooldown, with test crops whose age check is another mod's code, with and without Radium (14,402 and 14,403 checks, 0 differences). A full search with nothing to find: 236 us -> 113 us (gardener) and 243 us -> 107 us (fisherman); a gardener on cooldown by a farm: 240 us -> 79 us.
