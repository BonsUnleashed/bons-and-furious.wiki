# Flywheel

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Flywheel 1.0.5 (inside Create 6.0.8)** (mod id `flywheel`), a client-side fix: Flywheel's data for a level is freed together with that level, so the Create contraptions the client has seen, and the previous world after a dimension change, no longer stay in memory. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`flywheel_level_attached_weak_keys`](#flywheel_level_attached_weak_keys) | Flywheel 1.0.5 (inside Create 6.0.8) | CLIENT | 1.0.46 | fix |

---

### flywheel_level_attached_weak_keys

**Since:** 1.0.46 · **Target:** Flywheel 1.0.5 (inside Create 6.0.8) · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`LevelAttachedPinsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flywheel_level_attached/LevelAttachedPinsMixin.java), [`LevelAttachedWeakKeysMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flywheel_level_attached/LevelAttachedWeakKeysMixin.java)

**Free Flywheel's per-level data with its level (Create contraptions, dimension changes).** Flywheel keeps one visualization manager per level in a cache that only an explicit removal empties. Every Create contraption the client renders gets its own small render level, Flywheel makes a manager for it, and nothing ever removes it: each contraption the client has seen stays in memory with its entity and render level, and after a dimension change the previous world (ClientLevel and its player) stays too, until the next resource reload. Flywheel's development branch switched the cache to weak keys. On Flywheel 1.0.5 weak keys alone free nothing: each manager keeps a reference to its own level, so the level stays reachable through the cache. Now the cache holds levels and managers weakly and each manager is attached to its level instead: as long as anything uses a level, its manager is the same object as before, created once; when nothing references the level any more, level and manager are freed together. Removal by Flywheel itself (a level unload, a resource reload) runs exactly as before. The switch stays on if a later Flywheel only adds weak keys.

**Idea:** Flywheel PR #320 (weak keys, 1.20.1/dev, unreleased), Create #9858, AllTheLeaks #78, idea text only; the managers attached to their levels are ours

**Measured** (offline on Flywheel 1.0.5's LevelAttached, Guava 31.1 and Create's real classes): 3 worlds unloaded, each with a contraption render level: old ClientLevels still in memory 3 of 3 as shipped, 3 of 3 with weak keys alone, 0 of 3 with the switch (also 0 of 3 on top of a weak-keys-only Flywheel); every cache operation (failing loads, 16 threads loading one key, reset order) answers exactly as Flywheel's; 200 live levels through 20 full GCs: 0 managers lost. Lookup (Ryzen 9 3900X, separate JVMs, 3 rounds each): 15.9-16.8 ns as shipped, 15.2-15.4 ns with the switch, 0 bytes either way.
