# Brutality

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Brutality 0.8.4** (mod id `brutality`), a client-side fix: its throw-animation modifiers no longer keep old player objects, and with them their worlds, after a session ends. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`stale_player_map_purge_brutality`](#stale_player_map_purge_brutality) | Brutality 0.8.4 | CLIENT | 1.0.45 | fix |

---

### stale_player_map_purge_brutality

**Since:** 1.0.45 · **Target:** Brutality 0.8.4 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`BrutalityAnimationHelperMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/BrutalityAnimationHelperMixin.java)

**Brutality's throw animations let go of old players.** Brutality keeps a speed and a mirror modifier per player in two maps that only grow. A returning player (same entity id) takes over the old player's modifiers, as Brutality already did, and the maps are emptied when the session ends, so the old player objects and their worlds can go. A player of a later session with a colliding id no longer inherits stale modifiers.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only

**Measured:** scripted client session on the real classes: the same answers on and off (Core Ultra 9 285K).
