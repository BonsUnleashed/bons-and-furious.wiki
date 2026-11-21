# Immersive Optimization

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Immersive Optimization 0.2.0** (mod id `immersive_optimization`), client-side: with its block entity option on, Immersive Optimization looks up two shared maps for every ticking block entity on every tick to decide whether it ticks; the client now keeps those answers in front of the maps and drops them whenever the mod's worker clears or adds to them, so every block entity ticks exactly when it did before. With that option off, as Immersive Optimization ships it, nothing changes. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`immersiveoptimization_be_priority_front_cache`](#immersiveoptimization_be_priority_front_cache) | Immersive Optimization 0.2.0 | CLIENT | 1.0.49 | opt |

---

### immersiveoptimization_be_priority_front_cache

**Since:** 1.0.49 · **Target:** Immersive Optimization 0.2.0 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`TickSchedulerFrontCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/immersiveoptimization_c49/TickSchedulerFrontCacheMixin.java)

**Immersive Optimization's block entity schedule answers from a front cache.** With its block entity option on, Immersive Optimization decides for every ticking block entity, every tick, whether it ticks: two lookups in shared maps (the dimension's data, then the chunk's priority under a boxed key whose hash makes neighbouring chunks collide). The client now keeps the answers of those two lookups in front of the shared maps and drops them whenever the mod's worker clears or adds to those maps, so every block entity ticks exactly when it did before; the mod's other checks (its setting, forced chunks, the game time) still run on every call.

**Idea:** Collections Of Optimizations (immersiveoptimization.fastBlockEntitySchedule, the Immersive Optimization part of vanilla.scheduleClientBlockEntities), idea text only; keeping the shared maps and the worker's clear schedule as they are is ours

With Collections Of Optimizations: COO's MixinTickSchedulerBlockEntities also changes TickScheduler.shouldTick in a way that cannot run together with this switch. While COO's option immersiveoptimization.fastBlockEntitySchedule is on and COO's own mixin plugin applies it, this switch steps aside; otherwise this switch applies and leaves COO's change out. One log line says which.

**Measured:** with the block entity option on, 2,000 block entities in 300 chunks: 65.0 -> 21.8 ns per block entity and tick; with the mod's default (option off) unchanged (1.00 -> 1.00 ns); Ryzen 9 3900X, median of 9 alternating JVM rounds
