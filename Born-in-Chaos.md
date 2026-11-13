# Born in Chaos

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Born in Chaos 1.7.5** (mod id `born_in_chaos_v1`): the Bonescaller Staff, the Missionary Hat, the Pumpkin Staff and the Spider Bite search the entities around their carrier on every tick for minions to tame, and while the level holds none of the minions an item tames, that search skips its walk over the entity sections and finds nothing, as it would have. It works through [`vanilla_entity_class_count_layer`](Minecraft#vanilla_entity_class_count_layer). The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`borninchaos_minion_scan_presence_gate`](#borninchaos_minion_scan_presence_gate) | Born in Chaos 1.7.5 | BOTH | 1.0.49 | opt |

---

### borninchaos_minion_scan_presence_gate

**Since:** 1.0.49 · **Target:** Born in Chaos 1.7.5 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`BicBonescallerStaffScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mod_scan_presence_gates/BicBonescallerStaffScanMixin.java), [`BicMissionaryHatScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mod_scan_presence_gates/BicMissionaryHatScanMixin.java), [`BicPumpkinStaffScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mod_scan_presence_gates/BicPumpkinStaffScanMixin.java), [`BicSpiderBiteScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mod_scan_presence_gates/BicSpiderBiteScanMixin.java)

**Born in Chaos: the minion items stop walking the entity sections while none of their minions exist.** Every tick, for every player or mob carrying one, the Bonescaller Staff, the Missionary Hat, the Pumpkin Staff and the Spider Bite search every entity within 2.5 to 6.5 blocks, sort them by distance and tame the carrier's minions among them (baby skeletons, spiritual assistants, Mr. Pumpkins, baby spiders). vanilla_entity_class_count_layer now counts those minions; while the level holds none of the ones an item tames, its search leaves out the walk over the entity sections (see vanilla_entity_walk_skip) and the item finds nothing to tame, as it would in the full list. With such a minion anywhere in the level the search runs in full.

**Idea:** Collections Of Optimizations (borninchaos.narrowMinionScans), idea text only

With Collections Of Optimizations: COO's borninchaos.narrowMinionScans makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the game's own level and Born in Chaos' own procedures, 300 mobs around: Bonescaller Staff 868 ns and 845 bytes -> 288 ns and 584 bytes per carrier tick, Pumpkin Staff 1,137 ns and 882 bytes -> 210 ns and 552 bytes; the three gates of this group: 5,760 calls compared, the same results, exceptions and profiler counts (Ryzen 9 3900X).
