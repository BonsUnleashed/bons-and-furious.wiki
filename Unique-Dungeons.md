# Unique Dungeons

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Unique Dungeons 0.70.3.2** (mod id `uniquedungeons`), both fixes: its item-cooldown map lets go of players who left, so a server no longer keeps every player who ever logged in and a client no longer keeps the first world of its session. A second, client-only switch lets the records of other players go when they leave view. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`stale_player_map_purge_uniquedungeons`](#stale_player_map_purge_uniquedungeons) | Unique Dungeons 0.70.3.2 | BOTH | 1.0.45 | fix |
| [`stale_player_map_purge_uniquedungeons_remote`](#stale_player_map_purge_uniquedungeons_remote) | Unique Dungeons 0.70.3.2 | CLIENT | 1.0.45 | fix |

---

### stale_player_map_purge_uniquedungeons

**Since:** 1.0.45 · **Target:** Unique Dungeons 0.70.3.2 · **Side:** BOTH · **Kind:** fix

**Mixin:** [`UniqueDungeonsCooldownMapMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/UniqueDungeonsCooldownMapMixin.java)

**Unique Dungeons' cooldown map lets go of players who left.** Unique Dungeons keeps one item-cooldown record per player in a map that only grows. A server kept every player who ever logged in (inventory, connection and all) until it restarted; a client kept the first player of each session, and through it that session's first world, plus every other player it had seen. In single player the client and the built-in server also wrote the map at the same time without a lock, which can lose or mix up records. Now a player's record goes when they log out; a respawned or dimension-changed player takes over the record under the same entity id, exactly as the mod already did; a client's records go when the session ends; and the map is filled under a lock. Every answer for a player who can still ask stays the same; a player of a later session who happens to get an old session's id no longer inherits its stale record. Other players' records on a client: stale_player_map_purge_uniquedungeons_remote.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only; the id-aware design is ours

**Measured:** on the real classes, scripted server, client and single-player sessions gave the same answers on and off, the server session also on the classes a dedicated server loads; departed players and old worlds became collectable; 8 threads filling the map: 4 to 81 players with two records per 19,200 before, none after; the lock adds 1.3 to 2.3 ns per lookup (about 12 vs 14 ns, Core Ultra 9 285K).

---

### stale_player_map_purge_uniquedungeons_remote

**Since:** 1.0.45 · **Target:** Unique Dungeons 0.70.3.2 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`UniqueDungeonsRemoteCooldownsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/UniqueDungeonsRemoteCooldownsMixin.java)

**Unique Dungeons' client map lets go of other players at once.** On a client connected to a server, Unique Dungeons keeps an empty cooldown record for every other player it has seen, and through it that player and their world, until the session ends. Other players never get a cooldown on your client and an empty record answers exactly like a new one, so another player's record now goes as soon as they leave view or you change dimension. Works only together with stale_player_map_purge_uniquedungeons, which hands the map over; a switch of its own because what it relies on exists only in the client's copy of the mod.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only; the id-aware design is ours

**Measured:** scripted client session on the real classes: the same answers on and off; the departed player's record stayed before and was gone after (Core Ultra 9 285K).
