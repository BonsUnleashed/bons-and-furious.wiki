# More Artifacts

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **More Artifacts 1.5.5** (mod id `moreartifacts`), a fix: nine of its player maps only grew, so every player who logged in stayed in memory. They now let go of players who left. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`stale_player_map_purge_moreartifacts`](#stale_player_map_purge_moreartifacts) | More Artifacts 1.5.5 | BOTH | 1.0.45 | fix |

---

### stale_player_map_purge_moreartifacts

**Since:** 1.0.45 · **Target:** More Artifacts 1.5.5 · **Side:** BOTH · **Kind:** fix

**Mixins:** [`MoreArtifactsDamageEventsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsDamageEventsMixin.java), [`MoreArtifactsUtilsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsUtilsMixin.java), [`MoreArtifactsTeleportMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsTeleportMixin.java), [`MoreArtifactsNecroplasmMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsNecroplasmMixin.java), [`MoreArtifactsSpectreMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/stale_player_maps/MoreArtifactsSpectreMixin.java)

**More Artifacts lets go of players who left.** Nine of More Artifacts' player maps (damage bonuses, equipped artifacts, heal and teleport cooldowns, amulet cooldowns) only grow, so every player who logged in stayed in memory. Now a server drops a player's entries at logout, a respawned player takes over its predecessor's entries (same id, same values), and a client empties them when the session ends; maps that both the client and a built-in server write are changed only while one thread can touch them.

**Idea:** Collections Of Optimizations (vanilla.purgeStalePlayerMaps), idea text only

**Measured:** scripted server, client and single-player sessions on the real classes: the same answers on and off (Core Ultra 9 285K).
