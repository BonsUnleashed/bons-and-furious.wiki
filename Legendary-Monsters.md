# Legendary Monsters

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Legendary Monsters 2.2.2** (mod id `legendary_monsters`), both client-side. One is a fix: the camera-shake listener no longer throws when there is no local player. Since 1.0.45 the camera-shake and camera-zoom searches walk no entity sections while nothing shakes or zooms. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`legendary_monsters_camera_null_guard`](#legendary_monsters_camera_null_guard) | Legendary Monsters 2.2.2 | CLIENT | 1.0.30 | fix |
| [`legendary_monsters_shake_scan_presence_gate`](#legendary_monsters_shake_scan_presence_gate) | Legendary Monsters 2.2.2 | CLIENT | 1.0.45 | opt |

---

### legendary_monsters_camera_null_guard

**Since:** 1.0.30 · **Target:** Legendary Monsters 2.2.2 · **Side:** CLIENT · **Kind:** fix

**Mixin:** [`CameraSetupNullGuardMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/legendarymonsters_c2/CameraSetupNullGuardMixin.java)

**Legendary Monsters: the camera-shake listener no longer throws when there is no local player.** Legendary Monsters' camera listener read the local player's age one line before checking that there is a player, so a camera event without one (possible when another mod renders a world with its own camera) threw an error out of the camera setup. Without a player the listener now does nothing, which is what the rest of it already did in that case; with a player it runs unchanged.

**Measured:** offline on Legendary Monsters' own class: without a player the original throws and the fixed listener returns; with a player both run the same code; switching it off brings the original error back.

---

### legendary_monsters_shake_scan_presence_gate

**Since:** 1.0.45 · **Target:** Legendary Monsters 2.2.2 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`LegendaryMonstersShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_shake_gate/LegendaryMonstersShakeGateMixin.java)

**Legendary Monsters: the camera-shake and camera-zoom searches walk no entity sections while nothing shakes or zooms.** Every frame Legendary Monsters looks for its camera-shake entities within 20 blocks of the player, and in third person for its camera-zoom entities. vanilla_entity_class_count_layer now counts both; while the level holds none of the searched kind, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). Works inside legendary_monsters_camera_null_guard.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option legendarymonsters.cacheShakeScan changes the same searches. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 588 ns (shake) and 401 ns (zoom) per frame with 300 mobs around, 26 and 14 ns with the switch (Core Ultra 9 285K).
