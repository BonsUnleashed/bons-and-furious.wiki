# Radium, ModernFix and C2ME

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 82-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Five controls for the existing performance stack: four added in 1.0.22 and one in 1.0.25. Radium Re-Reforged and ModernFix disable some options when C2ME is installed, even where the overlapping C2ME module is off. Four controls restore compatible optimizations while respecting explicit user settings; the fifth repairs Radium player chunk tracking. C2ME itself is inspected, not patched.

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`modernfix_c2me_cache_strongholds`](#modernfix_c2me_cache_strongholds) | ModernFix 5.27.77 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt |
| [`radium_c2me_chunk_access`](#radium_c2me_chunk_access) | Radium Re-Reforged 0.14.3 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt |
| [`radium_c2me_player_chunk_tick`](#radium_c2me_player_chunk_tick) | Radium Re-Reforged 0.14.3 with C2ME 0.2.0+alpha.12 | BOTH | 1.0.22 | opt |
| [`radium_experimental_tickets_spawning`](#radium_experimental_tickets_spawning) | Radium Re-Reforged 0.14.3 | BOTH | 1.0.25 | opt |
| [`radium_untrack_chunk_hooks`](#radium_untrack_chunk_hooks) | Radium Re-Reforged 0.14.3 | BOTH | 1.0.22 | fix |

## How an option is given back

Radium and ModernFix decide their mixins from live option objects while Mixin prepares their configs. Our config `bons_and_furious.c2me_compat.mixins.json` has priority 900, so Mixin prepares it after every config plugin has loaded (that is when Radium and ModernFix build their options) and before theirs (default 1000). Its plugin, [`C2meCompatPlugin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/compat/C2meCompatPlugin.java), flips an option back on only when **all** of these hold: C2ME was the only reason it was off, your own Radium or ModernFix config file does not set it, the C2ME module that replaces it really is off (read from C2ME's own module entry point), and every guarded method matches the tested builds. Each restore logs one `INFO` line (`<key> switched Radium's <option> back on …`); every other outcome logs why it left the option alone. With another C2ME version, or without C2ME, nothing changes.

---

### radium_c2me_chunk_access

**Since:** 1.0.22 · **Side:** BOTH · **Mixins:** [`ChunkAccessOptionTrigger`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/c2me_compat/ChunkAccessOptionTrigger.java), [`RadiumChunkSchedulingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/c2me_compat/RadiumChunkSchedulingMixin.java)
**Patched:** Radium's `mixin.world.chunk_access` option; Radium's `ServerChunkManagerMixin.getChunkBlocking` (three redirects to vanilla's `ChunkHolder.getOrScheduleFuture`)

**What upstream did.** Radium switches off its fast `ServerChunkCache.getChunk` / `Level.getChunk` path whenever C2ME's `opts.chunk_access` sub-mod is installed, because that C2ME module rewrites the same methods. The all-in-one C2ME jar always installs the sub-mod, also when `c2me.toml` sets `generalOptimizations.optimizeAsyncChunkRequest = false`, and then neither version runs.

**What the patch does.** While that C2ME module is off and C2ME was the only reason, Radium's option is switched back on. A chunk status that still has to be scheduled then goes through `ChunkHolder.getOrScheduleFuture`, as in vanilla, so C2ME's per-holder lock and parent-status ordering still apply. Nothing changes when C2ME's module is on, when C2ME is not installed or when Radium's own config sets the option.

**What stays the same.** The chunks returned: in every rig run 507 lookups returned the same chunk objects as the chunk holders, and far chunks still generated to `FULL` through the scheduling path. Radium's own methods merged with C2ME's `beforeAwaitChunk` redirect and our three redirects, with C2ME's return hooks at all three returns.

**Measured.** In game with C2ME installed (best of 5 × 1,000,000 calls, 3 runs per arm): `getChunk(create=true)` on loaded chunks 46 vs 81 ns, `getBlockState` 73 vs 133 ns. The replaced vanilla path was 1.2-1.7 % of the integrated server thread in a client profile.

---

### radium_c2me_player_chunk_tick

**Since:** 1.0.22 · **Side:** BOTH · **Mixin:** [`PlayerChunkTickOptionTrigger`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/c2me_compat/PlayerChunkTickOptionTrigger.java)
**Patched:** Radium's `mixin.world.player_chunk_tick` option (no method of Radium's is changed)

**What upstream did.** Radium switches off its player chunk tracking whenever C2ME's `notickvd` sub-mod is installed, also when `c2me.toml` sets `noTickViewDistance.enabled = false`.

**What the patch does.** While that module is off, Radium's option is switched back on: a player who crosses into another chunk only visits the chunks that enter or leave their view, instead of calling `updateChunkTracking` (with a new `ChunkPos` and packet holder) for every chunk of both view squares.

**What stays the same.** Which chunks the client holds: no chunk the server tracks was missing on the client in the rig runs. (After a move the client keeps 74-78 chunks the server no longer tracks in both arms; that is vanilla 1.20.1's chunk-ring behaviour, not this switch.)

**Measured.** A 26-step move test called `updateChunkTracking` 75,394-85,946 times with vanilla code and 1,458 times with the option on (only the real changes); time in `ChunkMap.move` about 10-20 % lower, the rest is packet work. `move` was 0.8 % of the server thread and 1.4 % of its allocations during flight in the JFR.

---

### radium_untrack_chunk_hooks

**Since:** 1.0.22 · **Side:** BOTH · **Mixin:** [`RadiumUntrackHookMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/c2me_compat/RadiumUntrackHookMixin.java)
**Patched:** Radium's `ThreadedAnvilChunkStorageMixin.stopWatchingChunk` (one redirect to vanilla's `ChunkMap.updateChunkTracking`)

**What upstream did.** Radium's player chunk tracking drops a chunk that leaves a player's view with `ServerPlayer.untrackChunk` directly and skips `ChunkMap.updateChunkTracking`, which other mods hook: SecurityCraft 1.10.1 keeps a chunk tracked while a camera shown on a frame still needs it, so that hook never saw Radium's drops.

**What the patch does.** The drop goes through `updateChunkTracking(player, pos, packet cache, wasLoaded = true, load = false)`, which calls `untrackChunk` exactly as before when no mod cancels it. Applies whenever Radium's `mixin.world.player_chunk_tick` applies, with or without C2ME. This is a `[FIX]`: it changes which hook sees a drop, not what is dropped.

**What stays the same.** Every drop that no mod cancels: in game all 1,458 chunk drops of the move test went through `updateChunkTracking` and reached `untrackChunk`.

**Measured.** No timing claim; the extra call is one method hop per dropped chunk.

---

### modernfix_c2me_cache_strongholds

**Since:** 1.0.22 · **Side:** BOTH · **Mixin:** [`StrongholdCacheOptionTrigger`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/c2me_compat/StrongholdCacheOptionTrigger.java)
**Patched:** ModernFix's `mixin.perf.cache_strongholds` option (no method of ModernFix's is changed)

**What upstream did.** ModernFix switches off its stronghold position cache whenever C2ME is installed. That cache stores the concentric-ring (stronghold) positions of each dimension in the world folder, so a world load reads them instead of searching biomes for every ring position again.

**What the patch does.** C2ME 0.2.0+alpha.12 does not touch ring placement in any of its 20 module jars, so with exactly that C2ME build (version-pinned at runtime) the cache is switched back on; with another C2ME version, or when C2ME was not the only reason, it stays off. Nothing changes without C2ME (the cache is already on then).

**What stays the same.** The positions: the cache is ModernFix's own code with ModernFix's own invalidation.

**Measured.** With C2ME installed, every ring set of every level was read from the cache ("Using cached stronghold positions" × 10). A miss costs about 5 s of ring search per 128-position set at world load (four sets per load in the pack this was built for). Load-time only.


---

### radium_experimental_tickets_spawning

**Since:** 1.0.25 · **Target:** Radium Re-Reforged 0.14.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`RadiumExperimentalOptionTrigger`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/c2me_compat/RadiumExperimentalOptionTrigger.java)

Radium's mixin.experimental.chunk_tickets (ticket expiry looks only at chunks with expiring tickets) and mixin.experimental.spawning (the mob cap count walks the entity sections in chunk order) are both on by default in later Lithium versions. lithium.properties cannot switch on just these two: Radium copies a user-set parent's value onto every child option, so mixin.experimental=true also switches on the experimental entity block caching, whatever the child lines say, and its block_touching part skips Valkyrien Skies', Bumblezone's and Dimensional Doors' block-contact hooks. This switch sets Radium's live options after that copy: the experimental group on, its entity part off. Nothing changes when lithium.properties or another mod sets any of these options. No mod in this pack removes the timed tickets that make chunk_tickets throw (Lithium #535/#571).

**Measured:** in the client and server rigs Radium applied its chunk_tickets and spawning mixins and none of its entity block caching. The code they replace was 0.9-1.7% (ticket expiry) and 0.4-0.8% (mob cap count) of the integrated server thread in the 2026-10-01 client recordings, 0.24% and 0.35% of busy time in a dedicated-server profile.
