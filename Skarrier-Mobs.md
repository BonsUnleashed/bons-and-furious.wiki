# Skarrier Mobs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Skarrier Mobs 1.1.2 (also 1.0.6 for four controls)** (mod id `skarrier_mobs`): twenty-five area searches in eleven Skarrier mobs' tick procedures collect only the entities their loops act on instead of collecting and sorting every entity in the box, and the daylight-burn and Resisteel tool tag keys are made once instead of being built from text on every test. Three are trade-offs that ship switched off: the Carnager's and Endorah's bound searches stop giving nearby entities an empty ForgeData compound, the Resisteel set handler leaves entities that never wore Resisteel alone (they no longer get its five zero numbers in their saved data), and target-near searches test the mob's own target alone (near the edge of the loaded area or on a Valkyrien Skies ship the answer can differ). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`skarriermobs_constant_tag_keys`](#skarriermobs_constant_tag_keys) | Skarrier Mobs 1.1.2 (also 1.0.6) | BOTH | 1.0.49 | opt |
| [`skarriermobs_region_scan_narrowing`](#skarriermobs_region_scan_narrowing) | Skarrier Mobs 1.1.2 (1.0.6 the same) | BOTH | 1.0.49 | opt |
| [`skarriermobs_region_scan_narrowing_all`](#skarriermobs_region_scan_narrowing_all) | Skarrier Mobs 1.1.2 (1.0.6 the same) | BOTH | 1.0.49 | change |
| [`skarriermobs_resisteel_set_lean`](#skarriermobs_resisteel_set_lean) | Skarrier Mobs 1.1.2 (1.0.6 the same) | BOTH | 1.0.49 | change |
| [`skarriermobs_target_proximity_scan_lean`](#skarriermobs_target_proximity_scan_lean) | Skarrier Mobs 1.1.2 | BOTH | 1.0.49 | change |

---

### skarriermobs_region_scan_narrowing

**Since:** 1.0.49 · **Target:** Skarrier Mobs 1.1.2 (1.0.6 the same) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`NarrowBreacherMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowBreacherMixin.java), [`NarrowCarnagerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowCarnagerMixin.java), [`NarrowCarnifloreMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowCarnifloreMixin.java), [`NarrowZombifloreMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowZombifloreMixin.java), [`NarrowFloreHeadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowFloreHeadMixin.java), [`NarrowFloreHeadTrailMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowFloreHeadTrailMixin.java), [`NarrowSereneMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowSereneMixin.java), [`NarrowSorcererMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowSorcererMixin.java), [`NarrowStoneGolemMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowStoneGolemMixin.java), [`NarrowTrawlerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowTrawlerMixin.java), [`NarrowTunnelGoreMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowTunnelGoreMixin.java)

**Skarrier Mobs: area searches collect only the entities their loops act on.** Twenty-five searches in eleven Skarrier mobs' tick procedures (Tunnel Gore's reach 100 to 125 blocks) collect every entity in their box, sort the whole list by distance and loop over it, and each loop starts by skipping every element that is not what it acts on (a player, a monster, a living entity, a flore head, an entity type in a tag). With the switch each search keeps only those elements: the same walk over the same sections, so the loop sees exactly the elements it acted on before, in the same order, and does the same with each; the others are no longer collected and sorted.

**Idea:** Collections Of Optimizations (skarriermobs.narrowRegionScans), idea text only

With Collections Of Optimizations: COO's skarriermobs.narrowRegionScans makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real procedures (Skarrier Mobs 1.1.2 and 1.0.6): every site's bytecode checked (25 of 25 in both builds); 16,800 random searches with vanilla's section walk: the narrowed list equalled the original list filtered by the loop's test in all of them (467,340 elements no longer collected); Tunnel Gore's 100 block player search among 300 entities 30,417.1 ns and 14,840 B -> 8,217.6 ns and 6,984 B, Serene's 32 block monster search 5,963.2 -> 4,236.5 ns (Ryzen 9 3900X, interleaved medians).

---

### skarriermobs_region_scan_narrowing_all

**Since:** 1.0.49 · **Target:** Skarrier Mobs 1.1.2 (1.0.6 the same) · **Side:** BOTH · **Kind:** change

**Mixins:** [`NarrowAllCarnagerMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowAllCarnagerMixin.java), [`NarrowAllEndorahBodyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/NarrowAllEndorahBodyMixin.java), [`EntityBoundDataAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/EntityBoundDataAccessor.java)

**Skarrier Mobs: the Carnager's and Endorah's bound searches leave other entities' data alone.** Four more searches (the Carnager's 5 block rider search, the Endorah body's three 10 block head searches) collect every entity in their box, sort them, and skip every element whose saved data does not name this mob; reading that data creates an empty ForgeData compound on every entity in the box that had none, which is then saved with it. With the switch the search keeps only the entities whose saved data names this mob, read without creating anything: the loop acts on the same entities in the same order.

**Trade-off** (off by default): the other entities near these mobs no longer get an empty ForgeData compound in their saved data (nothing reads it).

**Idea:** Collections Of Optimizations (skarriermobs.narrowRegionScans), idea text only

With Collections Of Optimizations: COO's skarriermobs.narrowRegionScans makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real procedures (both builds, 4 of 4 sites checked): twin worlds, 2,400 searches: the same entities kept in the same order in every one, the saved data identical except 3,725 empty compounds only the original created; an Endorah body's head search beside a pen of 150 mobs 10,714.5 ns and 4,256 B -> 3,177.5 ns and 856 B (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### skarriermobs_resisteel_set_lean

**Since:** 1.0.49 · **Target:** Skarrier Mobs 1.1.2 (1.0.6 the same) · **Side:** BOTH · **Kind:** change

**Mixins:** [`ResisteelSetLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/ResisteelSetLeanMixin.java), [`EntityResisteelDataAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/EntityResisteelDataAccessor.java)

**Skarrier Mobs: the Resisteel set handler leaves entities that never wore Resisteel alone.** The Resisteel armour handler runs for every living entity (every 10th tick in 1.1.2, every tick in 1.0.6): it writes five Resisteel numbers into the entity's saved data, creating that data when needed, and when nothing is worn it removes two effects, which tells every listener of effect removals twice. With the switch an entity that wears no Resisteel piece, has neither effect and holds no Resisteel number other than zero is left alone; wearers and former wearers run as shipped.

**Trade-off** (off by default): such entities no longer get the five zero numbers (nor, when nothing else wrote any, a ForgeData compound) in their saved data, and listeners no longer hear the removal of effects that were not there; everything that reads the numbers still reads 0.

**Idea:** Collections Of Optimizations (skarriermobs.leanResisteelSetTracking), idea text only

With Collections Of Optimizations: COO's skarriermobs.leanResisteelSetTracking makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real handler, twin mobs: 20,000 random cases each on 1.1.2 and 1.0.6, every one ran in both arms; 15,136 and 13,853 identical (wearers, active effects, non-zero or non-double keys, off ticks), the other 4,864 and 6,147 exactly the documented difference; the handler on a mob with the five zero keys 175.8 -> 71.0 ns, on a mob without saved data 183.5 -> 30.9 ns (Ryzen 9 3900X, interleaved medians; offline the two effect removal events are not dispatched to any listener, which the game does).

**Ships switched off.** Set the key to `true` to use it.

---

### skarriermobs_target_proximity_scan_lean

**Since:** 1.0.49 · **Target:** Skarrier Mobs 1.1.2 · **Side:** BOTH · **Kind:** change

**Mixins:** [`TargetOnlyFirstSiteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/TargetOnlyFirstSiteMixin.java), [`TargetOnlyBothSitesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/TargetOnlyBothSitesMixin.java), [`TargetOnlyFourthSiteMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/TargetOnlyFourthSiteMixin.java), [`TargetOnlyFloreHeadMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/TargetOnlyFloreHeadMixin.java), [`TargetOnlyEndorahBodyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skarriermobs_coo49/TargetOnlyEndorahBodyMixin.java)

**Skarrier Mobs: target-near searches test the target alone.** Eighteen searches in fifteen Skarrier mobs' tick procedures (3 to 18 blocks, every tick, on the server and the client) collect and sort every entity in a box only to learn whether the mob's own target is among them. With the switch the answer is the target alone when it is in this level, not removed, in a section the search walks and inside the box, else nothing. On Skarrier Mobs 1.0.6 the switch stands down (its searches sit elsewhere).

**Trade-off** (off by default): a target in a loaded but inactive section at the edge of the loaded area, or a target or mob on a Valkyrien Skies ship, can count as near where the search would not, or the other way round.

**Idea:** Collections Of Optimizations (skarriermobs.leanTargetProximityScans), idea text only

With Collections Of Optimizations: COO's skarriermobs.leanTargetProximityScans makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real procedures (18 of 18 sites checked): 6,000 random cases: 4,930 identical (938 target near, 3,992 not, removed targets, targets in another level and wide targets among them), 1,070 the documented case (the target's section not active); a 10 block target search 478.3 ns and 744 B -> 89.9 ns and 328 B (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### skarriermobs_constant_tag_keys

**Since:** 1.0.49 · **Target:** Skarrier Mobs 1.1.2 (also 1.0.6) · **Side:** BOTH · **Kind:** opt

**Mixins:** [`SkarrierDaylightBurnTagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_constant_tag_keys/SkarrierDaylightBurnTagMixin.java), [`SkarrierResisteelToolsTagMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mcreator_constant_tag_keys/SkarrierResisteelToolsTagMixin.java)

**Skarrier Mobs tag keys made once.** Skarrier Mobs tests every living entity against two tags (its daylight-burn list and its Resisteel tools) and builds each tag key from text on every call: a location parse, a new key object and a lookup in the game's key table, which hands back the same key object every time. The switch makes each of the two keys once and hands that same object back, so every test runs with the very key it got before and gives the same answer.

**Idea:** Collections Of Optimizations (skarriermobs.leanDaylightBurnScan, skarriermobs.leanResisteelToolScan), idea text only

**Measured:** 81.0 -> 8.1 ns and 168 -> 0 B per daylight-burn test, 79.9 -> 10.5 ns and 160 -> 0 B per tool test on JDK 21 (JDK 25: 67.8 -> 7.7 ns, 69.4 -> 10.0 ns), median of 11 interleaved rounds on Core Ultra 9 285K
