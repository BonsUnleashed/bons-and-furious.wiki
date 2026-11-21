# Too Many Bows

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Too Many Bows 4.1.2** (mod id `too_many_bows`): every item stack shrink in the game, on every thread, skips its Origins quiver search (a shared lock and a map search) while that map has never had an entry, which without Origins is always, and the arrow lookup for players skips its set-up lock once the set-up has run. Every answer is the same. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`manybows_origins_quiver_gate`](#manybows_origins_quiver_gate) | Too Many Bows 4.1.2 | BOTH | 1.0.49 | opt |

---

### manybows_origins_quiver_gate

**Since:** 1.0.49 · **Target:** Too Many Bows 4.1.2 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`OriginsQuiverGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/manybows_coo49/OriginsQuiverGateMixin.java)

**Too Many Bows: stack shrinks skip the empty Origins quiver lookup.** Too Many Bows hands every shrink of every item stack in the game, on every thread, to its Origins quiver support, which takes one shared lock and searches a map of tracked quiver arrows. The map only gets entries when an Origins (Apoli) inventory power holds an arrow; without Origins, or before such an arrow was ever used, it is empty and every search finds nothing. Its arrow lookup for players also takes a lock on every call for a set-up that runs once. The switch skips the search until the map has had its first entry (a flag that is never cleared again), and skips the set-up lock once the set-up has finished: every answer is the same. None of Too Many Bows' code is copied.

**Idea:** Collections Of Optimizations (manybows.skipInactiveOriginsQuiver), idea text only

With Collections Of Optimizations: COO's manybows.skipInactiveOriginsQuiver makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the real classes, 800 random call sequences (with and without an inventory power stand-in, 343 of them tracking arrows) give identical results and quiver contents; a stack shrink 6.92 -> 0.44 ns, with two threads at once 61.2 -> 0.58 ns per call; a player's arrow count without Origins 14.5 -> 2.4 ns (Core Ultra 9 285K, interleaved medians).
