# Sky Arena

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 556-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Three controls for **Sky Arena 1.3.6** (mod id `skyarena`), all server-side: the battle altar's search for the squares it may pull a stray mob back to walks the arena with one reusable position instead of building a new one for every block it asks about; the squares and where mobs land are the same. One is a fix: the altar forgets players who respawned or logged out, so their old player objects no longer stay in memory until a restart. One is a trade-off that ships switched off: altars reuse that search for a few ticks (20 by default), so a square built over or cleared in that time can still be chosen and a mob may land in a new block and be pushed out of it. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`skyarena_spawn_scan_cache_ticks`](#skyarena_spawn_scan_cache_ticks) | Sky Arena 1.3.6 | SERVER | 1.0.49 | change |
| [`skyarena_spawn_scan_lean`](#skyarena_spawn_scan_lean) | Sky Arena 1.3.6 | SERVER | 1.0.49 | opt |
| [`stale_player_map_purge_skyarena`](#stale_player_map_purge_skyarena) | Sky Arena 1.3.6 | SERVER | 1.0.49 | fix |

---

### skyarena_spawn_scan_lean

**Since:** 1.0.49 · **Target:** Sky Arena 1.3.6 · **Side:** SERVER · **Kind:** opt

**Mixin:** [`AltarSpawnScanLeanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skyarena_coo49/AltarSpawnScanLeanMixin.java)

**Sky Arena: the altar's spawn-square sweep without throwaway positions.** To find the squares it may pull a stray mob back to, the battle altar sweeps every column of the arena circle (4,000+ columns at radius 36) and asks the world for up to eight blocks per column, building a new position object for the column and for every block it asks about; during a battle it does that once per stray mob per tick. The sweep now walks the same squares with one reusable position: the same blocks are asked in the same order, the same tests decide, and the list of squares is the same, so where mobs land does not change.

**Idea:** Collections Of Optimizations (skyarena.leanSpawnScan), idea text only

With Collections Of Optimizations: COO's skyarena.leanSpawnScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Sky Arena 1.3.6 (Ryzen 9 3900X): 600 random arenas (both arena kinds, settings changed in mid sweep, a missing player): the same 5,067,930 block lookups in the same order and the same 444,664 squares; one sweep at radius 20 140.0 -> 111.5 us (55 -> 37 KB), radius 36 446.6 -> 363.3 us (178 -> 119 KB), a water-and-air arena 744.7 -> 495.0 us (1,335 -> 127 KB), interleaved medians

---

### skyarena_spawn_scan_cache_ticks

**Since:** 1.0.49 · **Target:** Sky Arena 1.3.6 · **Side:** SERVER · **Kind:** change

**Mixin:** [`AltarSpawnScanCacheMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skyarena_coo49/AltarSpawnScanCacheMixin.java)

**Sky Arena: altars reuse their spawn-square sweep for a short while.** During a battle the altar pulls every mob that strayed too far back to a free square, and to choose the square it sweeps the whole arena again for every stray mob on every tick (a mob that cannot be pulled back pays it 20 times a second). With the switch on an altar keeps the squares whose blocks passed for a few ticks and only checks the player's distance afresh on each pull; the wave start always sweeps.

**Trade-off** (off by default): a square that was built over or cleared during the last few ticks can still be chosen (or not yet), so a mob may land in a new block and be pushed out of it; the player's position is always current.

**Value:** ticks a sweep is reused, default 20 (COO's default), range 0-1200 (0 and 1: only within the tick of the sweep)

**Idea:** Collections Of Optimizations (skyarena.spawnScanCacheTicks), idea text only

With Collections Of Optimizations: COO's skyarena.spawnScanCacheTicks makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Sky Arena 1.3.6 (Ryzen 9 3900X): 300 battles of 120 ticks with blocks placed and broken and the player moving: at 20 ticks 92,333 of 106,920 pull-backs identical and the other 14,587 only after a block change inside the window, at 2 ticks 939, at 0 none; a battle tick with five strays at radius 36 2,248 -> 129 us (809 -> 176 KB)

**Ships switched off.** Set the key to `true` to use it.

---

### stale_player_map_purge_skyarena

**Since:** 1.0.49 · **Target:** Sky Arena 1.3.6 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`AltarPlayerMapsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/skyarena_coo49/AltarPlayerMapsMixin.java)

**Sky Arena forgets players who logged out.** The battle altar keeps two lists keyed on player objects (which altar a player lit, and when a player was last told the difficulty) for as long as the server runs. A respawn keeps the old player object in them and a logout leaves its entry, so every respawn or logout of an altar user kept a dead player (inventory, connection and all) in memory until a restart. Now a respawned player takes over its predecessor's entries and a player's entries go when they log out, after Sky Arena's own logout handling has used them. Players who are online get exactly the same answers.

**Idea:** Collections Of Optimizations (skyarena.pruneAltarPlayerMaps), idea text only

**Measured:** offline on Sky Arena 1.3.6 (Ryzen 9 3900X): four player objects through logins, a dimension change, a respawn, logouts and two altars: the online players got the same answers; the lists kept 3 entries and 2 of the 4 player objects without the fix, none with it
