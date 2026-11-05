# Faunify

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Faunify 1.3.3 (and 1.1.3 for one control)** (mod id `faunify`): a millipede segment whose parent segment has not arrived yet asks the client's entity list for it by id, instead of searching every entity in a box 101 blocks wide on every tick and frame. One is a trade-off that ships switched off: mice (and in 1.3.3 beeflies, dragonflies and silk moths) find nearby players in the world's player list instead of searching the entities around them, so players come in the order they joined rather than by where they stand, fake players some mods place are not seen and the part Valkyrien Skies adds to the search for ships is left out. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`faunify_millipede_parent_uuid_lookup`](#faunify_millipede_parent_uuid_lookup) | Faunify 1.3.3 | CLIENT | 1.0.49 | opt |
| [`faunify_player_proximity_scan_lean`](#faunify_player_proximity_scan_lean) | Faunify 1.1.3 and 1.3.3 | BOTH | 1.0.49 | change |

---

### faunify_millipede_parent_uuid_lookup

**Since:** 1.0.49 · **Target:** Faunify 1.3.3 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`MillipedeParentLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/faunify_coo49/MillipedeParentLookupMixin.java), [`LevelEntityGetterAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/faunify_coo49/LevelEntityGetterAccessor.java)

**Faunify: a millipede segment finds its missing parent by its id.** A millipede body segment needs the segment in front of it. When that one is not there yet (a chunk is still loading, or the head is farther away than the client follows entities), Faunify searches every entity in a box 101 blocks wide for it, on every tick and again on every frame, for every segment, until the parent shows up. The switch asks the client's own list of entities by id instead and accepts the answer only where the box search would have found it, so the same parent (or none) comes back. Faunify 1.1.3 has no millipede: there the switch does nothing. Exact variant: if two client entities share the parent's id (Minecraft warns about that in the log), the switch can pick the other one.

**Idea:** Collections Of Optimizations (faunify.millipedeParentScanInterval), idea text only

With Collections Of Optimizations: COO's faunify.millipedeParentScanInterval makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Minecraft's real client entity storage (Ryzen 9 3900X): the same parent or none in all 27,888 of 30,000 random trials without a shared id (16,956 with the parent at a box or section edge); a missing parent with 0 / 50 / 300 entities around costs 119 / 1,103 / 4,701 ns per search before and 50 / 47 / 46 ns after.

---

### faunify_player_proximity_scan_lean

**Since:** 1.0.49 · **Target:** Faunify 1.1.3 and 1.3.3 · **Side:** BOTH (the critters' goals run on the server) · **Kind:** change

**Mixins:** [`PlayerScanMouseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/faunify_coo49/PlayerScanMouseMixin.java), [`PlayerScanBeeflyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/faunify_coo49/PlayerScanBeeflyMixin.java), [`PlayerScanDragonflyMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/faunify_coo49/PlayerScanDragonflyMixin.java), [`PlayerScanSilkMothFlightMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/faunify_coo49/PlayerScanSilkMothFlightMixin.java), [`PlayerScanSilkMothTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/faunify_coo49/PlayerScanSilkMothTickMixin.java)

**Faunify: critters look for nearby players in the player list.** Mice (and in Faunify 1.3.3 also beeflies, dragonflies and silk moths) look for players near them by searching every entity in the chunk sections around them, every other tick each. The switch answers those searches from the level's own list of players instead: the players close enough who are not spectating.

**Trade-off** (off by default): the players come in the order they joined, not in the order of where they stand, so in multiplayer a mouse can go for another player who carries seeds than before, and a dragonfly can pick the other of two players standing exactly as far away; with Valkyrien Skies the part of the search it adds on ships is skipped; fake players that some mods place in the world are not seen, and a player resized to more than 4 blocks can be seen where the old search missed them.

**Idea:** Collections Of Optimizations (faunify.leanPlayerProximityScan), idea text only

With Collections Of Optimizations: COO's faunify.leanPlayerProximityScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on Minecraft's real entity storage (Ryzen 9 3900X): the same players in all 20,000 random searches (250 of them found players; 32 of the 52 that found two or more listed them in another order); a mouse's search with 1 / 4 players online and 50 mobs around costs 135 / 146 ns before and 13 / 23 ns after, with 16 players online and no mobs around 33 ns before and 62 ns after.

**Ships switched off.** Set the key to `true` to use it.
