# Hostile Villages

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 171-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Hostile Villages 1.20.1-5.7** (mod id `hostilevillages`), both fixes for server freezes: villager replacement no longer queues spawns in the live world from Distant Horizons generation, and its spawn queue waits for unfinished village chunks instead of making the server thread wait for them. Background on [[Generation context fixes]]. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`hostilevillages_distant_generation_queue`](#hostilevillages_distant_generation_queue) | Hostile Villages 1.20.1-5.7 | BOTH | 1.0.11 | fix |
| [`hostilevillages_pending_chunk_queue`](#hostilevillages_pending_chunk_queue) | Hostile Villages 1.20.1-5.7 | BOTH | 1.0.24 | fix |

---

### hostilevillages_distant_generation_queue

**Target:** Hostile Villages 1.20.1-5.7 · **Side:** BOTH · **Since:** 1.0.11 (first as a patched JAR 2026-09-10) · **Kind:** fix
**Patched:** `com.hostilevillages.event.EventHandler.replaceEntityOnSpawn` — 1.0.19 script `bons_and_furious-EventHandler.js`; helper [`agentcraft.hostilevillages.DistantGenerationCompat`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/agentcraft/hostilevillages/DistantGenerationCompat.java)
**Mixin (since 1.0.20):** [`DistantGenerationQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hostilevillages/DistantGenerationQueueMixin.java)

**What upstream did.** Hostile Villages replaces the villagers a village places. `replaceEntityOnSpawn` queues the replacement mob together with `accessor.getLevel()`, which is the **live** `ServerLevel`, and the next live `LevelTickEvent` adds and finalises it there. For a village generated inside a Distant Horizons temporary region, the queue carried a temporary entity into the live world, where `Slime.finalizeSpawn` / `refreshDimensions` forced chunk loading on the server thread.

**What the patch does.** When the accessor belongs to Distant Horizons' generation-region hierarchy (`DhLitWorldGenRegion_forge` or a subclass), the method returns before the queue, the village state and the random draws.

**What stays the same.** Ordinary `ServerLevel` spawning and vanilla `WorldGenRegion` replacement are unchanged. Distant Horizons already discards the temporary entities of its own regions, so nothing that would have been kept is lost.

**Measured.** Fixes a server freeze: one **84.3-second tick** in the reproduction. Evidence: 346 original / 352 patched bytecode assertions, 96 identical ordinary scenarios and 12,000 concurrent Distant Horizons calls; the native Distant Horizons FEATURES replay (12 threads) then ran 3,700 ticks in 184.999 s (20 TPS) with no live-chunk waits.

---

### hostilevillages_pending_chunk_queue

**Since:** 1.0.24 · **Target:** Hostile Villages 1.20.1-5.7 · **Side:** BOTH · **Kind:** fix

**Mixins:** [`PendingChunkQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/hostilevillages/PendingChunkQueueMixin.java)

Hostile Villages replaces the villagers a structure template creates: worldgen threads put the replacement mob into a list, and at the end of every level tick EventHandler.addToWorld empties it, adding each mob and calling finalizeSpawn with getCurrentDifficultyAt(mob position). Vanilla reads the chunk there whenever it holds a full-status ticket, also while it is still generating, so for a village that a pregenerator or a player's view distance had asked for, the server thread waited for that chunk and its neighbours behind the whole worker queue. The loop now stops at a queue head whose chunk is in exactly that state and processes it, and everything behind it, on a later tick: once the chunk is finished, or once nothing asks for it any more (the original reads no chunk then either). Queue order and the mobs are unchanged; an entry that has held the queue for five minutes is processed with the original call, and since 1.0.34 a queue this switch is holding is drained once with the original call when the server stops (before 1.0.34 the mobs still held then were never added, and the stopped world stayed referenced). The list becomes a synchronized list, because worldgen threads add to it while the server thread removes from it. Mobs join seconds later than before, which no player can see (an unfinished chunk is not shown); the local difficulty and Hostile Villages' per-village extras (Mending chest piece, loot minecarts) are taken at that later moment, from the village data set current then (the next village's, if one started generating in between).

**Measured:** Fixes a server freeze: during a Chunk Pregenerator run with C2ME off, a 41 s freeze and 2-12 s stalls every one to three minutes; every server-thread chunk wait in a 10-minute recording (19 of 19) was this call.

Controlled queued-mob reproduction: the original held a tick for 8.4–17.0 s; the patch kept the longest tick at 46 ms (47 ms with C2ME). The six mobs joined after their chunks finished. This is a specific reproduction, not a whole-pack tick-rate multiplier.
