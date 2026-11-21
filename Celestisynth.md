# Celestisynth

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Celestisynth 1.3.4** (mod id `celestisynth`). One is a client-side fix: the animation layers of players who left their world are freed instead of staying in memory with that world. Since 1.0.49 its entity data lookups, several per entity per tick and per frame, reuse each entity's capability handle instead of walking all of its capability providers every time. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`celestisynth_capability_handles`](#celestisynth_capability_handles) | Celestisynth 1.3.4 | BOTH | 1.0.49 | opt |
| [`stale_player_map_purge_celestisynth`](#stale_player_map_purge_celestisynth) | Celestisynth 1.3.4 | CLIENT | 1.0.45 | fix |

---

### stale_player_map_purge_celestisynth

**Since:** 1.0.45 · **Target:** Celestisynth 1.3.4 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`CelestisynthAnimatorMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/CelestisynthAnimatorMixin.java)

**Celestisynth's animation layers let go of players who left.** Celestisynth keeps three animation layers for every player the client ever creates and never removes them: every respawn, dimension change and every other player who came into view stayed in memory with their world, and one of its checks walks all of them. A player's layers now go when it leaves its world, when its world is replaced by a dimension change, or when the session ends. Celestisynth only ever asks about players of the current world, so every answer stays the same.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only

**Measured:** scripted client session on the real classes: the same answers on and off; 6 layer sets kept before, 1 after (Core Ultra 9 285K).

---

### celestisynth_capability_handles

**Since:** 1.0.49 · **Target:** Celestisynth 1.3.4 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`CelestisynthProviderHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/CelestisynthProviderHandlesMixin.java)

**Celestisynth reuses each entity's capability handle.** Celestisynth looks up its entity data from its visibility hooks, its living tick and three render hooks, several times per entity per tick and per frame, and each lookup walks all of the entity's capability providers. The answer is now kept in forge_capability_handle_layer's table and handed out again while the entity's capabilities are valid and unchanged: the same answer without the walk.

**Idea:** Collections Of Optimizations (celestisynth.fastCapabilityLookup), idea text only

With Collections Of Optimizations: COO's celestisynth.fastCapabilityLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 34.83 -> 6.70 ns per lookup (Core Ultra 9 285K, 25 other providers per entity); 93,521 asks identical, 74,945 shadow checks without a mismatch.
