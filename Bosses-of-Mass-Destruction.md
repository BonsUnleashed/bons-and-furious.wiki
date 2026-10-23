# Bosses of Mass Destruction

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Bosses of Mass Destruction 1.1.2** (mod id `bosses_of_mass_destruction`): the ward, monolith and levitation scans are skipped while no such block exists. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`bomd_block_cache_presence`](#bomd_block_cache_presence) | Bosses of Mass Destruction 1.1.2 | BOTH | 1.0.30 | opt |

---

### bomd_block_cache_presence

**Since:** 1.0.30 · **Target:** Bosses of Mass Destruction 1.1.2 · **Side:** BOTH (the scans run on the server) · **Kind:** opt

**Mixins:** [`ChunkBlockCacheCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/ChunkBlockCacheCountMixin.java), [`MobWardSpawnGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/MobWardSpawnGateMixin.java), [`MonolithExplosionGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/MonolithExplosionGateMixin.java), [`LevitationFlightGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/LevitationFlightGateMixin.java)

**Bosses of Mass Destruction: ward, monolith and levitation scans skipped while no such block exists.** BOMD keeps a list of its mob wards, monoliths and levitation blocks per world, and searches it all the time: 81 chunks around every spot where a mob is about to spawn (for a mob ward), 81 chunks around every explosion (for a monolith), and the chunks around every player on every tick (for a levitation block). Each search built a pile of small objects even when the world has none of these blocks, which is the usual case. The list now also keeps a count per block type, updated in the only two places the list changes. While the count is zero the search can find nothing, so it is skipped; as soon as one such block exists BOMD's own search runs as before. Same spawns, same explosion power, same flight. A player who logs out while flying in a levitation beam keeps flight on relog, as before.

**Measured:** offline on BOMD's own classes, 360,000 checks: the counts always matched the list, and spawn checks, explosion power and flight (abilities, packets) were identical over 20,000 random worlds with and without these blocks; with none placed, spawn check 728 -> 13 ns, explosion 712 -> 24 ns, player tick 373 -> 15 ns.
