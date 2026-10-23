# Zeta

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Zeta 1.0-24 (with Quark 4.0-460)** (mod id `zeta`), the library of Quark: in every chunk a big Quark stone cluster touches, the cluster's shape is tested before Quark's block check, which is skipped where the cluster cannot reach. The same blocks are placed in the same order. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`zeta_cluster_bounds_first`](#zeta_cluster_bounds_first) | Zeta 1.0-24 with Quark 4.0-460 | BOTH | 1.0.46 | opt |

---

### zeta_cluster_bounds_first

**Since:** 1.0.46 · **Target:** Zeta 1.0-24 with Quark 4.0-460 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`ClusterBoundsFirstMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/zeta_clusters/ClusterBoundsFirstMixin.java)

**Quark stone clusters test their shape before reading the block.** For every block of each chunk a big stone cluster touches, Zeta asked Quark's block check (a block read and a chain of ten replace rules) before its own ellipsoid test, which rejects most of those blocks at once. The ellipsoid value is now computed first, the same way, and Quark's check is skipped where the cluster cannot reach; that check only reads, so the same blocks are placed in the same order. Quark's underground styles and other mods' clusters are left as they are.

**Idea:** ours

**Measured:** 1,939 -> 1,417 us per chunk a stone cluster touches (26.9% less) against the build without the switch (separate JVMs, medians of 9 rounds x 48 chunks, Core Ultra 9 285K; 24.8% interleaved in one JVM there, 36.7% on Ryzen 9 3900X), 58,581 -> 6,399 block reads per chunk, allocation unchanged. Same blocks in the same order in 3,120 generator calls per run (12 cases, both pack modes, both sides); 6,413,945 skipped positions re-checked, 0 mismatches.
