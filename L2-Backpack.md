# L2 Backpack

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **L2 Backpack 2.6.0** (mod id `l2backpack`): to show how full a bag is (its count and its open or closed look, twice per bag icon per frame and on every insert), L2 Backpack counts the stored entries directly instead of rebuilding every stored item of the bag, up to 256 stacks; every bag shows the same count. What building those stacks did besides the count (other mods' capability set-up for each stack, the damage value written into a stored tool that has none) now waits until the bag is opened or changed. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`l2backpack_bag_count_from_nbt`](#l2backpack_bag_count_from_nbt) | L2 Backpack 2.6.0 | BOTH | 1.0.49 | opt |

---

### l2backpack_bag_count_from_nbt

**Since:** 1.0.49 · **Target:** L2 Backpack 2.6.0 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`BagOccupiedMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/l2backpack_coo49/BagOccupiedMixin.java)

**L2 Backpack: bags count their used slots from the stored list.** To show how full a bag is (its count and its open or closed look, twice per bag icon per frame, and on every insert) L2 Backpack rebuilds every stored item of the bag, up to 256 stacks, only to count the ones that are not empty. The switch counts the stored entries directly, with the same rules a rebuilt stack follows (same slots, same "unknown or unreadable item is empty", the last entry for a slot wins), so every bag shows the same count. The parsed form of each item id it reads is remembered (at most 4,096 ids, about 1 MB when full). Exact variant: counting no longer builds the stored stacks, so what building them does besides the count (other mods' capability set-up for each stack, the damage value written into a stored tool's tag that has none) waits until the bag is opened or changed.

**Idea:** Collections Of Optimizations (l2backpack.leanBagCount), idea text only

With Collections Of Optimizations: COO's l2backpack.leanBagCount makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline (Ryzen 9 3900X, Ryzen 9 3900X): 30,000 random bags (no tag, broken lists, unknown, unreadable and air ids, out-of-range and repeated slots, zero and negative counts, stored tools with and without damage, upgraded sizes) give the same count and the same errors. Against L2 Backpack's unmodified bag class (stock; 12 interleaved rounds, median): a full 64-slot bag of cobblestone 8,992 -> 2,969 ns and 11,584 -> 0 bytes per count, a full 256-slot bag with enchanted swords 42,914 -> 12,898 ns and 46,144 -> 0 bytes, an empty bag 99 -> 20 ns; a bag class with its own content list (the switch stands aside) 9,144 -> 9,118 ns
