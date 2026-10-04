# EntityCulling, ChunkSending and Colorwheel

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 165-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for three small performance and rendering mods, added in 1.0.23. EntityCulling's patched classes are the bundled OcclusionCulling library (MIT), so that mixin carries a modified copy of the methods it replaces; Colorwheel is LGPL-3.0 and its one method is carried the same way; ChunkSending is All Rights Reserved, so its mixin holds only two injectors that call our own helper and ChunkSending's code stays in its jar.

| Key | Target | Side | Since | Result |
|---|---|---|---|---|
| [`entityculling_dirty_cache_reset`](#entityculling_dirty_cache_reset) | EntityCulling 1.10.5, `ArrayOcclusionCache` | CLIENT | 1.0.23 | 64 → 18 µs per reset, about 100 per second |
| [`chunksending_expiry_queue`](#chunksending_expiry_queue) | ChunkSending 3.7, packet-cache expiry | BOTH | 1.0.23 | a queue instead of a walk over every cached packet per tick |
| [`colorwheel_phase_labels`](#colorwheel_phase_labels) | Colorwheel 1.3.0, `ClrwlDrawManager.setPhase` | CLIENT | 1.0.23 | 81-141 → 1.5-9 ns per phase change |

---

### entityculling_dirty_cache_reset

**Since:** 1.0.23 · **Side:** CLIENT · **Mixin:** [`DirtyCacheResetMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/entityculling/DirtyCacheResetMixin.java)
**Patched:** `com.logisticscraft.occlusionculling.cache.ArrayOcclusionCache` (reset and the four state writes; the whole class is fingerprinted)

**What upstream did.** Before every culling pass (about 96 per second) the 4 MiB occlusion cache (at the 128-block tracing distance) was wiped with a full fill, although a pass only writes the voxels its rays visit.

**What the patch does.** The cache notes each byte it writes for the first time since the last reset, and the reset zeroes exactly those bytes; after more than 8,192 such bytes it uses the full fill. The method bodies are the library's own (MIT) with the dirty list added.

**What stays the same.** After every reset the cache is all zeros, as before, and every read between resets sees the same state: offline 300 culling passes (5.9 million cache operations) were identical to the installed class. Loaded and exercised in the 1.0.23 client run.

**Measured.** A reset costs 18 µs instead of 64 µs with 2,000 touched voxels; it filled 4 MiB about 100 times a second before.

---

### chunksending_expiry_queue

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`ExpiryQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chunksending/ExpiryQueueMixin.java) · **Helper:** [`bons.furious.patch.chunksending.ChunkSendingExpiry`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/chunksending/ChunkSendingExpiry.java)
**Patched:** ChunkSending's `EventHandler.addToClear` and `clearExpiredPacketCaches` (two injectors; the original code stays)

**What upstream did.** Every cached chunk packet is registered with a five-minute deadline, and at the start of every server tick ChunkSending walked all registered packets to drop the few that had expired, so the walk grew with the number of cached chunks.

**What the patch does.** Deadlines are also kept in arrival order, which is deadline order, and each tick only takes the expired ones from the front; a packet registered again keeps its newer deadline. The same packets are dropped in the same tick as before.

**What stays the same.** Which caches are cleared when: offline 30,000 ticks cleared exactly the caches of the original walk; in game every cached chunk packet waiting for expiry (453) had its queue record.

**Measured.** The sweep was 2.0-2.5 % of the server thread in review 8.

---

### colorwheel_phase_labels

**Since:** 1.0.23 · **Side:** CLIENT · **Mixin:** [`PhaseLabelMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/colorwheel/PhaseLabelMixin.java) · **Helper:** [`bons.furious.patch.colorwheel.PhaseLabels`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/colorwheel/PhaseLabels.java)
**Patched:** `dev.djefrey.colorwheel.ClrwlDrawManager.setPhase`

**What upstream did.** Colorwheel rebuilt the debug label of its render phase with three string operations on every Flywheel phase change.

**What the patch does.** Each of the 26 labels is built once, with the same expression, and reused. The method body is otherwise Colorwheel's own (LGPL-3.0).

**What stays the same.** All 26 labels, checked against the original expression; loaded and exercised in the 1.0.23 client run.

**Measured.** 81-141 → 1.5-9 ns per phase change (1.6 MB/s of allocation before).
