# Xaero's Map - Waystones Compatibility

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 567-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Xaero's Map - Waystones Compatibility 1.1 (with Xaero's Minimap)** (mod id `w2w2`), client-side: a waypoint world of Xaero's Minimap that waystone updates changed is written to disk once, at the end of the client tick and before you log out or a world unloads, instead of in full after every update. It is a trade-off that ships switched off: a game crash inside the tick of a waystone update loses that tick's waypoint changes. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`w2w2_waypoint_save_coalesce`](#w2w2_waypoint_save_coalesce) | Xaero's Map - Waystones Compatibility 1.1 (with Xaero's Minimap) | CLIENT | 1.0.49 | change |

---

### w2w2_waypoint_save_coalesce

**Since:** 1.0.49 · **Target:** Xaero's Map - Waystones Compatibility 1.1 (with Xaero's Minimap) · **Side:** CLIENT · **Kind:** change

**Mixin:** [`XaeronSaveMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/w2w2_coo49/XaeronSaveMixin.java)

**Xaero's Map - Waystones Compatibility: waystone waypoints are written to disk once per client tick.** Every waystone update your client receives makes the mod add or edit its waypoint and then write the whole waypoint world of Xaero's Minimap to disk, so ten updates in one tick are ten full writes of the same file. With the switch the waypoint changes at once as before, but each changed waypoint world is written once, at the end of the client tick, and also before you log out or a world unloads.

**Trade-off** (off by default): a waypoint file is written at the end of the tick instead of at every update, so a game crash inside the tick of a waystone update loses that tick's waypoint changes.

**Idea:** Collections Of Optimizations (w2w2.deferWaypointSave), idea text only

With Collections Of Optimizations: COO's w2w2.deferWaypointSave makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on the mod's own transformed class and a model of 800 client sessions (136,481 waystone updates, logouts and world unloads in the middle of a tick, failing saves, calls from other threads): after every tick end, logout and world unload each waypoint file holds what the mod's own last write held; 138,644 writes became 18,881, and 100 updates in one tick are 1 write instead of 100 (Core Ultra 9 285K).

**Ships switched off.** Set the key to `true` to use it.
