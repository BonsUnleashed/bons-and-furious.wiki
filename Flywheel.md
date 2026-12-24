# Flywheel

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Flywheel 1.0.5 (inside Create 6.0.8)** (mod id `flywheel`), all client-side. One is a fix: Flywheel's data for a level is freed together with that level, so the Create contraptions the client has seen, and the previous world after a dimension change, no longer stay in memory. Since 1.0.49 each task the render thread hands to Flywheel's worker threads wakes one idle worker without a shared lock, so the render thread no longer waits on that lock behind a low-priority worker, and no worker sleeps on while a task waits. Since 1.1.4 the workers run above normal priority, so on a busy computer the render thread no longer waits for a worker that lost its processor (no effect on Linux). Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`flywheel_level_attached_weak_keys`](#flywheel_level_attached_weak_keys) | Flywheel 1.0.5 (inside Create 6.0.8) | CLIENT | 1.0.46 | fix |
| [`flywheel_worker_parking`](#flywheel_worker_parking) | Flywheel 1.0.5 (in Create 6.0.8) | CLIENT | 1.0.49 | opt |
| [`flywheel_worker_priority`](#flywheel_worker_priority) | Create 6.0.8 (Flywheel 1.0.5) | CLIENT | 1.1.4 | opt |

---

### flywheel_level_attached_weak_keys

**Since:** 1.0.46 · **Target:** Flywheel 1.0.5 (inside Create 6.0.8) · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`LevelAttachedPinsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flywheel_level_attached/LevelAttachedPinsMixin.java), [`LevelAttachedWeakKeysMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flywheel_level_attached/LevelAttachedWeakKeysMixin.java)

**Free Flywheel's per-level data with its level (Create contraptions, dimension changes).** Flywheel keeps one visualization manager per level in a cache that only an explicit removal empties. Every Create contraption the client renders gets its own small render level, Flywheel makes a manager for it, and nothing ever removes it: each contraption the client has seen stays in memory with its entity and render level, and after a dimension change the previous world (ClientLevel and its player) stays too, until the next resource reload. Flywheel's development branch switched the cache to weak keys. On Flywheel 1.0.5 weak keys alone free nothing: each manager keeps a reference to its own level, so the level stays reachable through the cache. Now the cache holds levels and managers weakly and each manager is attached to its level instead: as long as anything uses a level, its manager is the same object as before, created once; when nothing references the level any more, level and manager are freed together. Removal by Flywheel itself (a level unload, a resource reload) runs exactly as before. The switch stays on if a later Flywheel only adds weak keys.

**Idea:** Flywheel PR #320 (weak keys, 1.20.1/dev, unreleased), Create #9858, AllTheLeaks #78, idea text only; the managers attached to their levels are ours

**Measured** (offline on Flywheel 1.0.5's LevelAttached, Guava 31.1 and Create's real classes): 3 worlds unloaded, each with a contraption render level: old ClientLevels still in memory 3 of 3 as shipped, 3 of 3 with weak keys alone, 0 of 3 with the switch (also 0 of 3 on top of a weak-keys-only Flywheel); every cache operation (failing loads, 16 threads loading one key, reset order) answers exactly as Flywheel's; 200 live levels through 20 full GCs: 0 managers lost. Lookup (Ryzen 9 3900X, separate JVMs, 3 rounds each): 15.9-16.8 ns as shipped, 15.2-15.4 ns with the switch, 0 bytes either way.

---

### flywheel_worker_parking

**Since:** 1.0.49 · **Target:** Flywheel 1.0.5 (in Create 6.0.8) · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`ParallelTaskExecutorParkingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flywheel_workers/ParallelTaskExecutorParkingMixin.java), [`WorkerThreadParkingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flywheel_workers/WorkerThreadParkingMixin.java)

**Flywheel's worker threads sleep and wake without a shared lock.** For every task the render thread hands to Flywheel's worker threads it takes a lock and wakes every sleeping worker, and the workers all take the same lock again on their way out of sleep; when chunk generation keeps every core busy, the render thread can wait there behind a low-priority worker. A worker that found no work just before a task arrived can also sleep on with that task queued. With this on, a worker with nothing to do marks itself idle and parks, each new task wakes one idle worker without any lock, and no worker sleeps through a waiting task. Exact variant: only how idle workers sleep and are woken (park and unpark instead of the lock); every task still runs exactly once, from the same queue in the same order, and Flywheel's own waiting for its tasks is unchanged.

**Idea:** Collections Of Optimizations (flywheel.parkWorkers), idea text only

With Collections Of Optimizations: COO's flywheel.parkWorkers makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** handing a task to the workers 93.3 -> 65.6 ns (-30 %), render thread blocked on the lock 0.05 -> 0 times per 1000 tasks, no extra allocation; single tasks without the render thread's help: 3 of 4000 never woke a worker within 200 ms before, 0 with this (Core Ultra 9 285K)

---

### flywheel_worker_priority

**Since:** 1.1.4 · **Target:** Create 6.0.8 (Flywheel 1.0.5) · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`WorkerPriorityMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/flywheel_workers/WorkerPriorityMixin.java)

**Create: the render thread no longer waits for helpers that lost their processor.** Create's moving parts are prepared by up to ten helper threads, in tiny tasks of a few microseconds, and the render thread waits for the last one in every frame. The helpers run below normal priority, so on a busy computer Windows takes the processor away from them in the middle of a task and the frame waits 5-30 ms. With the switch they run at above normal priority. The tasks and their results are the same. No effect on Linux, where Java ignores thread priorities.

**Idea:** ours

**Measured:** this pack at a base with Create machines on a Ryzen 9 3900X with an RTX 3080, the switch turned on and off while the game ran: with all 24 processor threads busy 3.4 % less work per frame, and the frame time that 95 % of the frames stay under 9 % shorter. With 16 busy threads or fewer, and in flight on an idle computer, no measurable difference.
