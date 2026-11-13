# L2 Archery

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **L2 Archery 2.5.0** (mod id `l2archery`): every L2 Archery arrow item keeps its texture location instead of looking its name up in Forge's item registry for each arrow on every frame, and bows keep the parsed form of each upgrade id instead of parsing the id strings again on every read. While the held bow, its upgrades and its enchantments stay the same and the stat config was not reloaded, the bow zoom reuses its zoom amount and time instead of building the bow's whole stat set twice on every frame. Arrows, upgrades and zoom come out the same. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`l2archery_arrow_texture_memo`](#l2archery_arrow_texture_memo) | L2 Archery 2.5.0 | CLIENT | 1.0.49 | opt |
| [`l2archery_bow_upgrades_memo`](#l2archery_bow_upgrades_memo) | L2 Archery 2.5.0 | BOTH | 1.0.49 | opt |
| [`l2archery_fov_config_memo`](#l2archery_fov_config_memo) | L2 Archery 2.5.0 | CLIENT | 1.0.49 | opt |

---

### l2archery_arrow_texture_memo

**Since:** 1.0.49 · **Target:** L2 Archery 2.5.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`ArrowTextureMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2archery_coo49/ArrowTextureMemoMixin.java)

**L2 Archery: arrows keep their texture location.** For every L2 Archery arrow on screen, on every frame, the arrow renderer looks the arrow item's name up in Forge's item registry and builds the texture location anew. The switch keeps the location per arrow item and hands it out again; an item's registry name never changes, so the location is the same.

**Idea:** Collections Of Optimizations (l2archery.cacheArrowTexture), idea text only

With Collections Of Optimizations: COO's l2archery.cacheArrowTexture makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 20,000 random arrow renders (L2 arrows, other arrows that fall back to the starter arrow, an item without a registry name) give an equal location and the same errors (20,004 checks, 0 failures); against the unmodified L2 Archery renderer one lookup 41.3 -> 3.2 ns and 24 -> 0 bytes (an L2 arrow; an arrow drawn with the starter arrow's texture 42.7 -> 3.2 ns) (Ryzen 9 3900X, 12 interleaved rounds, median)

---

### l2archery_bow_upgrades_memo

**Since:** 1.0.49 · **Target:** L2 Archery 2.5.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BowUpgradesMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2archery_coo49/BowUpgradesMemoMixin.java)

**L2 Archery: bows keep their parsed upgrade ids.** Several times per rendered L2 bow per frame and every tick while drawing, L2 Archery reads the bow's upgrade list again and parses each upgrade id string (splitting it and checking every character) before it looks the upgrade up in its registry. The switch keeps the parsed id of each id string and hands it out again; the list read, the lookups and a bow without upgrades run as before. A parsed id is a value made from the string alone and the registry finds the upgrade by that value, so the answer is the same.

**Idea:** Collections Of Optimizations (l2archery.cacheBowUpgrades), idea text only

With Collections Of Optimizations: COO's l2archery.cacheBowUpgrades makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 30,000 random reads (tagless bows, unknown and invalid ids, lists edited in place or replaced, entries of another type, a changed registry) give the same upgrades in the same order, the same errors and the same tag afterwards (60,014 checks, 0 failures; shadow mode: 31,707 kept ids, 0 mismatches); against the unmodified L2 Archery class a bow with two upgrades 233.5 -> 92.4 ns and 352 -> 80 bytes per read, five upgrades 521.4 -> 173.8 ns, a bow without upgrades the same (11.2 ns); an id seen for the first time costs one more lookup, once (measured with the id cache full, the worst case: 2 new ids 357.8 -> 380.4 ns) (Ryzen 9 3900X, 12 interleaved rounds, median)

---

### l2archery_fov_config_memo

**Since:** 1.0.49 · **Target:** L2 Archery 2.5.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`BowFovMemoMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2archery_coo49/BowFovMemoMixin.java)

**L2 Archery: the bow zoom keeps the numbers of the held bow's upgrades.** On every frame while an L2 bow is in the main hand, drawn or not, the zoom handler collects the bow's upgrades and enchantments and then builds the bow's whole stat set twice to read two numbers, the zoom amount and its time. The switch still collects the upgrades and enchantments on every frame; while they are the same as when the numbers were read (same bow, same upgrades and enchantments in the same order) and the stat config was not reloaded, it hands back those two numbers, and the zoom is worked out from them as before. Other data of the bow (damage, energy) does not matter.

**Idea:** Collections Of Optimizations (l2archery.skipIdleBowFov), idea text only

With Collections Of Optimizations: COO's l2archery.skipIdleBowFov makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 30,000 frames (edited, copied and other bows, stat config reloads, stat upgrades and enchantments, a zero zoom time) give bit-identical zoom numbers and factors (210,017 checks, 0 failures; shadow mode: 25,053 kept answers, 0 mismatches), and 20,000 random frames of the whole handler give the same FOV bit for bit; against the unmodified L2 Archery handler a held bow with two upgrades and Power III 643.9 -> 577.1 ns and 1,080 -> 936 bytes per frame, a plain L2 bow 97.5 -> 55.5 ns, no L2 bow in the main hand the same (4.3 ns); the frame right after the held bow changes reads the numbers anew, once per change (a plain bow 92.1 -> 100.7 ns, the bow with upgrades 641.7 -> 646.2 ns) (Ryzen 9 3900X, 12 interleaved rounds, median)
