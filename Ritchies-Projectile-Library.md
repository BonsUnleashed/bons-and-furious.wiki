# Ritchie's Projectile Library

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Ritchie's Projectile Library 2.1.1** (mod id `ritchiesprojectilelib`), server-side: a projectile chunk manager that holds nothing skips its tick until something is queued, so an idle level no longer reads its forced chunks and config values on every server tick or rewrites an empty file at every autosave. Everything the manager loads, forces and saves is the same. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`rpl_idle_chunk_manager_skip`](#rpl_idle_chunk_manager_skip) | Ritchie's Projectile Library 2.1.1 | SERVER | 1.0.49 | opt |

---

### rpl_idle_chunk_manager_skip

**Since:** 1.0.49 · **Target:** Ritchie's Projectile Library 2.1.1 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`ChunkManagerIdleMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/rpl_c49/ChunkManagerIdleMixin.java)

**Idle Ritchie's Projectile Library chunk managers skip their tick.** Every level runs the library's projectile chunk manager on every server tick, even when it holds nothing: it reads the level's forced chunks and four config values, builds a set, trims its four collections and marks itself for saving, so every autosave writes an empty file for every level. A manager that already ran one full tick while empty now skips its tick until something is queued. Exact variant: an idle manager is no longer marked for saving every tick, so its empty file is not rewritten on every autosave; everything it loads, forces and saves is the same.

**Idea:** Collections Of Optimizations (ritchiesprojectilelib.skipIdleChunkTick), idea text only

With Collections Of Optimizations: COO's ritchiesprojectilelib.skipIdleChunkTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** an idle manager's tick 49.9 -> 4.9 ns and 440 -> 0 B per level and server tick; a manager holding 8 loaded chunks unchanged (101.1 -> 101.4 ns, 608 -> 608 B); Ryzen 9 3900X, median of 9 alternating JVM rounds
