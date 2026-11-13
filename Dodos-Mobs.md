# Dodo's Mobs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 561-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

One control for **Dodo's Mobs 1.0.1 beta** (mod id `dodosmobs`), client-side: the search for screen-shake entities that Dodo's Mobs runs on every frame walks no entity sections while the world holds none of them. The camera moves exactly as before, and while something shakes the screen the search runs in full. The switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`dodosmobs_shake_scan_presence_gate`](#dodosmobs_shake_scan_presence_gate) | Dodo's Mobs 1.0.1 beta | CLIENT | 1.0.49 | opt |

---

### dodosmobs_shake_scan_presence_gate

**Since:** 1.0.49 · **Target:** Dodo's Mobs 1.0.1 beta · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`DodosShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/DodosShakeGateMixin.java)

**Dodo's Mobs: the camera-shake search walks no entity sections while nothing shakes.** Every frame Dodo's Mobs looks for its screen-shake entities within 20 blocks of the player. vanilla_entity_class_count_layer now counts them; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera is moved exactly as before; while something shakes the screen the search runs in full.

**Idea:** Collections Of Optimizations (dodosmobs.cacheShakeScan), idea text only

With Collections Of Optimizations: COO's dodosmobs.cacheShakeScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 426 ns and 328 bytes per frame with 300 mobs around, 23 ns and 72 bytes with the switch (Core Ultra 9 285K). The eight gates of this group: 5,040 searches compared on the game's own level and entity classes, the same entities in the same order and the same profiler counts every time.
