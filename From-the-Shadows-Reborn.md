# From the Shadows Reborn

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **From the Shadows Reborn 2.9** (mod id `fromtheshadows`): the plague doctor mask check it runs for every living entity on every tick, on both sides, looks at the side and the four armour slots first and stops at once on the client or when no mask is worn, instead of building two lists of the entity's equipment each time. On the client, its screen-shake search on every frame walks no entity sections while no screen-shake entity exists. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`fromtheshadows_mask_tick_precheck`](#fromtheshadows_mask_tick_precheck) | From the Shadows Reborn 2.9 | BOTH | 1.0.49 | opt |
| [`fromtheshadows_shake_scan_presence_gate`](#fromtheshadows_shake_scan_presence_gate) | From the Shadows Reborn 2.9 | CLIENT | 1.0.49 | opt |

---

### fromtheshadows_mask_tick_precheck

**Since:** 1.0.49 · **Target:** From the Shadows Reborn 2.9 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`FtsMaskTickMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/fromtheshadows_coo49/FtsMaskTickMixin.java)

**From the Shadows Reborn: the mask check skips entities without the mask.** From the Shadows checks every living entity on every tick, on both sides, for its plague doctor mask, building two lists of the entity's equipment each time, but it only ever acts on the server and only for an entity that wears the mask in an armour slot. The check now looks at the side and the four armour slots first: on the client, or when the mask is not there, it stops at once; otherwise it runs as before, so everything the mask does is unchanged.

**Idea:** Collections Of Optimizations (fromtheshadows.skipUnmaskedTick), idea text only

With Collections Of Optimizations: COO's fromtheshadows.skipUnmaskedTick makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** offline on From the Shadows Reborn 2.9 (Ryzen 9 3900X): 4,000 entities with and without the mask on both sides gave the same results (218 plague cures with and without the switch); per entity tick 180.9 -> 10.5 ns on the server (488 -> 0 bytes) and 223.5 -> 4.4 ns on the client (560 -> 0 bytes)

---

### fromtheshadows_shake_scan_presence_gate

**Since:** 1.0.49 · **Target:** From the Shadows Reborn 2.9 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`FromTheShadowsShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/FromTheShadowsShakeGateMixin.java)

**From the Shadows Reborn: the camera-shake search walks no entity sections while nothing shakes.** Every frame From the Shadows looks for its screen-shake entities within 20 blocks of the player. vanilla_entity_class_count_layer now counts them; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera is moved exactly as before; while something shakes the screen the search runs in full.

**Idea:** Collections Of Optimizations (fromtheshadows.cacheShakeScan), idea text only

With Collections Of Optimizations: COO's fromtheshadows.cacheShakeScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 444 ns and 328 bytes per frame with 300 mobs around, 32 ns and 72 bytes with the switch (Core Ultra 9 285K).
