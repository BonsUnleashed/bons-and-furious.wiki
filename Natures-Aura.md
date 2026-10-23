# Nature's Aura

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Nature's Aura 39.4** (mod id `naturesaura`), a server-side fix: a chunk a player stopped watching leaves the list of chunks that wait for their aura data, so the list no longer grows with every chunk flown past. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`naturesaura_watched_chunk_purge`](#naturesaura_watched_chunk_purge) | Nature's Aura 39.4 | SERVER | 1.0.45 | fix |

---

### naturesaura_watched_chunk_purge

**Since:** 1.0.45 · **Target:** Nature's Aura 39.4 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`CommonEventsWatchMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/naturesaura_watch/CommonEventsWatchMixin.java)

**Nature's Aura forgets chunks you stopped watching.** Nature's Aura sends a chunk's aura data once the chunk ticks, and keeps every chunk a player starts watching in a list until then; nothing removed a chunk the player stopped watching. With a view distance above the simulation distance every chunk flown past stayed in the list for good, also across logouts, and the whole list is walked every ten ticks. A chunk now leaves the list when the player stops watching it. The world is unchanged and the regular sends come at the same moment as before; only late or duplicate sends for chunks no longer watched are gone.

**Idea:** Collections Of Optimizations (naturesaura.resolveWatchedChunks), idea text only; keeping the send timing is ours

With Collections Of Optimizations (tested 5.1): its options naturesaura.resolveWatchedChunks and fastAuraChunkSweep (one mixin) change the same watched-chunk list. While any of them is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** on the real classes, 400 chunks out and 200 back at radius 8: 10,489 entries before, 289 (the watched chunks) after, the watched entries identical at all 600 steps; the every-10-ticks walk 23,245 ns vs 675 ns (Core Ultra 9 285K).
