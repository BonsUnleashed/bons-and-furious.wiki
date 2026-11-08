# Bosses of Mass Destruction

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Bosses of Mass Destruction 1.1.2** (mod id `bosses_of_mass_destruction`): the ward, monolith and levitation scans are skipped while no such block exists. Since 1.0.49 a gameplay fix that ships switched off runs its player tick handler once per tick instead of twice: the Lich then reads ten ticks of your movement instead of five, and levitation blocks check your flight once per tick. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`bomd_block_cache_presence`](#bomd_block_cache_presence) | Bosses of Mass Destruction 1.1.2 | BOTH | 1.0.30 | opt |
| [`bomd_player_tick_end_only`](#bomd_player_tick_end_only) | Bosses of Mass Destruction 1.1.2 | SERVER | 1.0.49 | change |

---

### bomd_block_cache_presence

**Since:** 1.0.30 · **Target:** Bosses of Mass Destruction 1.1.2 · **Side:** BOTH (the scans run on the server) · **Kind:** opt

**Mixins:** [`ChunkBlockCacheCountMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/ChunkBlockCacheCountMixin.java), [`MobWardSpawnGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/MobWardSpawnGateMixin.java), [`MonolithExplosionGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/MonolithExplosionGateMixin.java), [`LevitationFlightGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c2/LevitationFlightGateMixin.java)

**Bosses of Mass Destruction: ward, monolith and levitation scans skipped while no such block exists.** BOMD keeps a list of its mob wards, monoliths and levitation blocks per world, and searches it all the time: 81 chunks around every spot where a mob is about to spawn (for a mob ward), 81 chunks around every explosion (for a monolith), and the chunks around every player on every tick (for a levitation block). Each search built a pile of small objects even when the world has none of these blocks, which is the usual case. The list now also keeps a count per block type, updated in the only two places the list changes. While the count is zero the search can find nothing, so it is skipped; as soon as one such block exists BOMD's own search runs as before. Same spawns, same explosion power, same flight. A player who logs out while flying in a levitation beam keeps flight on relog, as before. With Collections Of Optimizations 5.8: COO's mob ward and monolith gates (bmd.leanWardSpawnScan, bmd.leanMonolithExplosionScan) read COO's own block tracker, which COO leaves out next to Bons and Furious, so on their own they would let monsters spawn right next to a mob ward and keep explosions next to a monolith at full power. Bons and Furious leaves those two gates out whenever COO leaves its tracker out; this switch makes the same checks exactly. One log line names each gate left out.

**Measured:** offline on BOMD's own classes, 360,000 checks: the counts always matched the list, and spawn checks, explosion power and flight (abilities, packets) were identical over 20,000 random worlds with and without these blocks; with none placed, spawn check 728 -> 13 ns, explosion 712 -> 24 ns, player tick 373 -> 15 ns.

---

### bomd_player_tick_end_only

**Since:** 1.0.49 · **Target:** Bosses of Mass Destruction 1.1.2 · **Side:** SERVER · **Kind:** change

**Mixin:** [`PlayerTickPhaseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/bomd_c49/PlayerTickPhaseMixin.java)

**Bosses of Mass Destruction player tick once per tick.** The mod's player tick handler has no phase test, so it runs twice per player per server tick (the START and the END post): the Lich's ten-sample movement history of each player gets two samples per tick and so covers five ticks instead of ten, and the levitation block's flight check runs twice. With the switch on the START post returns before the handler and the END post runs it unchanged.

**Gameplay fix** (off by default): the Lich reads ten ticks of your movement instead of five, and levitation blocks check your flight once per tick; nothing else in the handler changes.

**Idea:** Collections Of Optimizations (bmd.singlePlayerTickPhase), idea text only

With Collections Of Optimizations: COO's bmd.singlePlayerTickPhase makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 83,848 player tick posts in 2,000 random sequences through the real handler wrapper: flag off = every START and END post reaches the handler, flag on = exactly the END posts, same objects and order (0 failures, Ryzen 9 3900X)

**Ships switched off.** Set the key to `true` to use it.
