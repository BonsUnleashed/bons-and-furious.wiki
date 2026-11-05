# Zeta

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Zeta 1.0-24 (with Quark 4.0-460)** (mod id `zeta`), the library of Quark: in every chunk a big Quark stone cluster touches, the cluster's shape is tested before Quark's block check, which is skipped where the cluster cannot reach. The same blocks are placed in the same order. Since 1.0.49, while a structure generates, Zeta asks its block replacement functions (Quark's gold bars and variant chests) about each block from an array instead of walking a hash set, empty buckets included. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`zeta_cluster_bounds_first`](#zeta_cluster_bounds_first) | Zeta 1.0-24 with Quark 4.0-460 | BOTH | 1.0.46 | opt |
| [`zeta_structure_function_array`](#zeta_structure_function_array) | Zeta 1.0-24 | SERVER | 1.0.49 | opt |

---

### zeta_cluster_bounds_first

**Since:** 1.0.46 · **Target:** Zeta 1.0-24 with Quark 4.0-460 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ClusterBoundsFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/zeta_clusters/ClusterBoundsFirstMixin.java)

**Quark stone clusters test their shape before reading the block.** For every block of each chunk a big stone cluster touches, Zeta asked Quark's block check (a block read and a chain of ten replace rules) before its own ellipsoid test, which rejects most of those blocks at once. The ellipsoid value is now computed first, the same way, and Quark's check is skipped where the cluster cannot reach; that check only reads, so the same blocks are placed in the same order. Quark's underground styles and other mods' clusters are left as they are.

**Idea:** ours

**Measured:** 1,939 -> 1,417 us per chunk a stone cluster touches (26.9% less) against the build without the switch (separate JVMs, medians of 9 rounds x 48 chunks, Core Ultra 9 285K; 24.8% interleaved in one JVM there, 36.7% on Ryzen 9 3900X), 58,581 -> 6,399 block reads per chunk, allocation unchanged. Same blocks in the same order in 3,120 generator calls per run (12 cases, both pack modes, both sides); 6,413,945 skipped positions re-checked, 0 mismatches.

---

### zeta_structure_function_array

**Since:** 1.0.49 · **Target:** Zeta 1.0-24 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`StructureFunctionArrayMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/zeta_lean/StructureFunctionArrayMixin.java)

**Zeta's structure block replacement without a hash set walk.** While a structure generates, Zeta asks each of its block replacement functions (Quark's gold bars and variant chests) about every block the structure places, walking a hash set of them, empty buckets included, every time. With this on it walks an array copy of the same functions in the same order, taken again whenever a function is added, and the first function that answers wins as before.

**Idea:** Collections Of Optimizations (zeta.leanStructureReplacement), idea text only

With Collections Of Optimizations: COO's zeta.leanStructureReplacement makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 33.3-42.7 -> 18.9-25.3 ns and 32 -> 24 bytes per structure block with two functions (five runs, each 37-45 % faster); answers and call order equal over 300 random sequences, 18,000 calls (Ryzen 9 3900X)
