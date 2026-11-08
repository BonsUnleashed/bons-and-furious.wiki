# Creatures and Beasts: Unofficial Port

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for **Creatures and Beasts: Unofficial Port 1.7.10** (mod id `cnb`), all server-side: cactems look for an elder, and for an elder to follow, less often, cactem elders reuse their heal search and look for dropped totems of undying less often, and friendly sporelings look for items to convert less often. All five are trade-offs that ship switched off: each one leaves out repeated searches of a large box around the mob, and at the defaults a mob can react up to half a second to two seconds later. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cnb_cactem_become_elder_scan_interval`](#cnb_cactem_become_elder_scan_interval) | Creatures and Beasts: Continued 1.7.10 | SERVER | 1.0.49 | change |
| [`cnb_cactem_follow_elder_scan_interval`](#cnb_cactem_follow_elder_scan_interval) | Creatures and Beasts: Continued 1.7.10 | SERVER | 1.0.49 | change |
| [`cnb_cactem_heal_scan_reuse`](#cnb_cactem_heal_scan_reuse) | Creatures and Beasts: Continued 1.7.10 | SERVER | 1.0.49 | change |
| [`cnb_cactem_trade_scan_interval`](#cnb_cactem_trade_scan_interval) | Creatures and Beasts: Continued 1.7.10 | SERVER | 1.0.49 | change |
| [`cnb_sporeling_convert_scan_interval`](#cnb_sporeling_convert_scan_interval) | Creatures and Beasts: Continued 1.7.10 | SERVER | 1.0.49 | change |

---

### cnb_cactem_become_elder_scan_interval

**Since:** 1.0.49 · **Target:** Creatures and Beasts: Continued 1.7.10 · **Side:** SERVER · **Kind:** change

**Mixin:** [`CactemBecomeElderScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnb_coo49/CactemBecomeElderScanMixin.java)

**Creatures and Beasts: cactems look for an elder less often.** Every adult cactem that is not an elder asks the level for every cactem in a 65 x 33 x 65 block box on every goal check (every other tick), only to learn whether an elder is near; in a village one always is. After a check that found an elder, the switch answers "an elder is near" for the next checks without the search.

**Trade-off** (off by default): a cactem whose elder has just died or walked off can take up to that many checks longer (about two seconds at 20) to become an elder itself. A value of 1 is the original.

**Value:** goal checks per search, default 20 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (cnb.cactemBecomeElderScanInterval), idea text only

With Collections Of Optimizations: COO's cnb.cactemBecomeElderScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real goal classes with vanilla's entity search, two copies of 150 random worlds: 60,000 checks, 58,603 identical, the other 1,397 the documented delay, 42,557 searches left out (at 2: 80 delayed); a check in a cactem village (20 cactems, 300 pigs) 1,956.7 ns and 1,824 B -> 102.8 ns and 91 B (Ryzen 9 3900X, medians).

**Ships switched off.** Set the key to `true` to use it.

---

### cnb_cactem_follow_elder_scan_interval

**Since:** 1.0.49 · **Target:** Creatures and Beasts: Continued 1.7.10 · **Side:** SERVER · **Kind:** change

**Mixin:** [`CactemFollowElderScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnb_coo49/CactemFollowElderScanMixin.java)

**Creatures and Beasts: cactems look for an elder to follow less often.** Every cactem that is not an elder asks the level for every cactem in a 65 x 9 x 65 block box on every goal check to find an elder at least 20 blocks away to walk to; in a village the elder is nearer, so the answer is no. After a check that answered no, the switch answers no for the next checks without the search.

**Trade-off** (off by default): a cactem can start walking to an elder up to that many checks later (about one second at 10). A value of 1 is the original.

**Value:** goal checks per search, default 10 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (cnb.cactemFollowElderScanInterval), idea text only

With Collections Of Optimizations: COO's cnb.cactemFollowElderScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real goal classes, two copies of 150 random worlds: 60,000 checks, 59,151 identical, the other 849 the documented delay, 42,820 searches left out (at 2: 90 delayed); a check in a cactem village 2,416.6 ns and 1,856 B -> 244.4 ns and 200 B (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### cnb_cactem_heal_scan_reuse

**Since:** 1.0.49 · **Target:** Creatures and Beasts: Continued 1.7.10 · **Side:** SERVER · **Kind:** change

**Mixin:** [`CactemHealScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnb_coo49/CactemHealScanMixin.java)

**Creatures and Beasts: cactem elders reuse their heal search.** A cactem elder's heal goal asks the level for every cactem in a 33 x 9 x 33 block box up to three times a tick to find one at half health or less. The switch keeps the last search's cactems for the next calls: health and elder state are still read live, a cactem that walked out of range drops out at once, and a removed cactem or a change of level searches again at once.

**Trade-off** (off by default): a hurt cactem that walks into an elder's range can be noticed up to that many calls later (about half a second at 10). A value of 1 is the original.

**Value:** calls per search, default 10 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (cnb.cactemHealScanInterval), idea text only

With Collections Of Optimizations: COO's cnb.cactemHealScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real goal classes, two copies of 150 random worlds: 60,000 calls, 59,633 identical, the other 367 a hurt cactem that came into range within the last 9 calls, 53,959 searches left out (at 2: 40); a call in a cactem village 893.8 ns and 728 B -> 320.4 ns and 198 B (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### cnb_cactem_trade_scan_interval

**Since:** 1.0.49 · **Target:** Creatures and Beasts: Continued 1.7.10 · **Side:** SERVER · **Kind:** change

**Mixin:** [`CactemTradeScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnb_coo49/CactemTradeScanMixin.java)

**Creatures and Beasts: cactem elders look for dropped totems less often.** A cactem elder's trade goal asks the level for every item entity in a 33 x 7 x 33 block box on every goal check to find a dropped totem of undying to walk to, which is almost never there. After a search that found none, the switch answers no for the next checks without the search; a search that finds one is never held back.

**Trade-off** (off by default): a totem dropped near an elder can be noticed up to that many checks later (about one second at 10). A value of 1 is the original.

**Value:** goal checks per search, default 10 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (cnb.cactemTradeScanInterval), idea text only

With Collections Of Optimizations: COO's cnb.cactemTradeScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real goal classes, two copies of 150 random worlds: 60,000 checks, 58,876 identical, the other 1,124 the documented delay, 29,230 searches left out (at 2: 135 delayed); a check with no totem around 1,104.4 ns and 904 B -> 116.3 ns and 105 B (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.

---

### cnb_sporeling_convert_scan_interval

**Since:** 1.0.49 · **Target:** Creatures and Beasts: Continued 1.7.10 · **Side:** SERVER · **Kind:** change

**Mixin:** [`SporelingConvertScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cnb_coo49/SporelingConvertScanMixin.java)

**Creatures and Beasts: friendly sporelings look for items to convert less often.** Every friendly sporeling that is not sitting asks the level for every item entity in a 33 x 7 x 33 block box on every goal check to find dirt or a cursed enchanted item to convert, which is almost never there. After a search that found nothing, the switch answers no for the next checks without the search; a search that finds an item is never held back.

**Trade-off** (off by default): an item dropped near a sporeling can be noticed up to that many checks later (about one second at 10). A value of 1 is the original.

**Value:** goal checks per search, default 10 (COO's default), range 1-200

**Idea:** Collections Of Optimizations (cnb.sporelingConvertScanInterval), idea text only

With Collections Of Optimizations: COO's cnb.sporelingConvertScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real goal classes, two copies of 150 random worlds: 60,000 checks, 59,094 identical, the other 906 the documented delay, 26,177 searches left out (at 2: 116 delayed); a check with nothing to convert 1,399.7 ns and 1,032 B -> 155.9 ns and 118 B (Ryzen 9 3900X, interleaved medians).

**Ships switched off.** Set the key to `true` to use it.
