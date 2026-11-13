# ChunkSending

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **ChunkSending 3.7** (mod id `chunksending`): cached chunk packets expire from a queue instead of a pass over every entry each tick. ChunkSending is All Rights Reserved, so the expiry queue's mixin holds only two injectors that call our own helper; ChunkSending's code stays in its jar. Since 1.0.49 a trade-off that ships switched off keeps no packet copies while fewer than two players are online: the server holds less memory while you play alone, but a chunk you walk back into within five minutes is built again instead of reusing its copy. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind | Result |
|---|---|---|---|---|---|
| [`chunksending_expiry_queue`](#chunksending_expiry_queue) | ChunkSending 3.7 | BOTH | 1.0.23 | opt | a queue instead of a walk over every cached packet per tick |
| [`chunksending_solo_no_packet_cache`](#chunksending_solo_no_packet_cache) | Chunk Sending 3.7 | SERVER | 1.0.49 | change | alone 56.27 → 25.45 ns per handler pair, nothing stored; 0.35 ns more with two players |

---

### chunksending_expiry_queue

**Since:** 1.0.23 · **Side:** BOTH · **Mixin:** [`ExpiryQueueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chunksending/ExpiryQueueMixin.java) · **Helper:** [`bons.furious.patch.chunksending.ChunkSendingExpiry`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/patch/chunksending/ChunkSendingExpiry.java)
**Patched:** ChunkSending's `EventHandler.addToClear` and `clearExpiredPacketCaches` (two injectors; the original code stays)

**What upstream did.** Every cached chunk packet is registered with a five-minute deadline, and at the start of every server tick ChunkSending walked all registered packets to drop the few that had expired, so the walk grew with the number of cached chunks.

**What the patch does.** Deadlines are also kept in arrival order, which is deadline order, and each tick only takes the expired ones from the front; a packet registered again keeps its newer deadline. The same packets are dropped in the same tick as before.

**What stays the same.** Which caches are cleared when: offline 30,000 ticks cleared exactly the caches of the original walk; in game every cached chunk packet waiting for expiry (453) had its queue record.

**Measured.** The sweep was 2.0-2.5 % of the server thread in review 8.

---

### chunksending_solo_no_packet_cache

**Since:** 1.0.49 · **Target:** Chunk Sending 3.7 · **Side:** SERVER · **Kind:** change

**Mixin:** [`ChunkSendingSoloMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/chunksending_solo/ChunkSendingSoloMixin.java)

**Chunk Sending keeps no packet copies while you are alone.** Chunk Sending keeps a copy of every chunk packet it sends for five minutes (a few dozen kilobytes each) so that the next player who needs that chunk gets the copy instead of a new build. With this on, while fewer than two players are online nothing is copied or reused and every packet is built as without the cache; caching resumes with a second player.

**Trade-off** (off by default): the server holds less memory while you play alone, but a chunk you walk back into within five minutes is built again instead of reusing its copy (a little more server work when you move back and forth). The packets sent are byte for byte the same either way; it stays off by default because with two or more players online the check adds a tiny cost to every chunk sent (0.35 ns).

**Idea:** Collections Of Optimizations (chunksending.cacheOnlyWhenShared), idea text only

With Collections Of Optimizations: COO's chunksending.cacheOnlyWhenShared makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the merged ChunkMap with Chunk Sending's handlers (Ryzen 9 3900X): 64 combinations of players online (0-3), server thread or not, a stored copy or none, an empty or filled packet holder: 258 checks, 0 mismatches (shadow run: 260 checks, nothing differs, counter exact); the check costs 0.35 ns per handler pair with two players (56.20 -> 56.55 ns) and alone the pair takes 25.45 ns instead of 56.27 ns because nothing is served or stored; the memory freed is measured in game

**Ships switched off.** Set the key to `true` to use it.
