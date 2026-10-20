# Celestisynth

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Celestisynth 1.3.4** (mod id `celestisynth`), a client-side fix: the animation layers of players who left their world are freed instead of staying in memory with that world. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`stale_player_map_purge_celestisynth`](#stale_player_map_purge_celestisynth) | Celestisynth 1.3.4 | CLIENT | 1.0.45 | fix |

---

### stale_player_map_purge_celestisynth

**Since:** 1.0.45 · **Target:** Celestisynth 1.3.4 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`CelestisynthAnimatorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/CelestisynthAnimatorMixin.java)

**Celestisynth's animation layers let go of players who left.** Celestisynth keeps three animation layers for every player the client ever creates and never removes them: every respawn, dimension change and every other player who came into view stayed in memory with their world, and one of its checks walks all of them. A player's layers now go when it leaves its world, when its world is replaced by a dimension change, or when the session ends. Celestisynth only ever asks about players of the current world, so every answer stays the same.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only

**Measured:** scripted client session on the real classes: the same answers on and off; 6 layer sets kept before, 1 after (Core Ultra 9 285K).
