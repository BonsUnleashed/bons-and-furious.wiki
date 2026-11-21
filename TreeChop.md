# TreeChop

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **TreeChop 0.19.0** (mod id `treechop`), a server-side fix: with "prevent chop recursion" on, a player who logged out no longer stays in the server's memory. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`stale_player_map_purge_treechop`](#stale_player_map_purge_treechop) | TreeChop 0.19.0 | SERVER | 1.0.45 | fix |

---

### stale_player_map_purge_treechop

**Since:** 1.0.45 · **Target:** TreeChop 0.19.0 · **Side:** SERVER · **Kind:** fix

**Mixin:** [`TreeChopNoChopRecursionMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/TreeChopNoChopRecursionMixin.java)

**TreeChop forgets players who logged out.** With "prevent chop recursion" on, TreeChop records the last chop tick of every player in a map that only grows, so every player who ever chopped a tree stayed in the server's memory (inventory, connection and all) until a restart. Now a player's entry goes when they log out, and a respawned player takes over its predecessor's entry under the same entity id (the answer TreeChop already gave). Players who are online get exactly the same answers.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only; TreeChop added here

**Measured:** scripted server session on the real classes: the same answers on and off; 3 players kept after two logouts before, 1 (the one online) after (Core Ultra 9 285K).
