# EEEAB's Mobs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 564-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **EEEAB's Mobs 0.98.1** (mod id `eeeabsmobs`): the stun, frenzy, electricity and ability data it looks up on every living entity every tick is kept per entity and handed out again while the entity's capabilities are valid and unchanged, instead of two walks over all of the entity's capability providers per lookup. On the client, its camera-shake search on every frame walks no entity sections while no camera-shake entity exists. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`eeeabsmobs_capability_handles`](#eeeabsmobs_capability_handles) | EEEAB's Mobs 0.98.1 | BOTH | 1.0.49 | opt |
| [`eeeabsmobs_shake_scan_presence_gate`](#eeeabsmobs_shake_scan_presence_gate) | EEEAB's Mobs 0.98.1 | CLIENT | 1.0.49 | opt |

---

### eeeabsmobs_capability_handles

**Since:** 1.0.49 · **Target:** EEEAB's Mobs 0.98.1 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`EeeabCapabilityHandlerHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/capability_callers/EeeabCapabilityHandlerHandlesMixin.java)

**EEEAB's Mobs reuses each entity's capability handles.** EEEAB's Mobs looks up its stun, frenzy, electricity and ability data on every living entity every tick, and each lookup walks all of the entity's capability providers twice. The answer is now kept in forge_capability_handle_layer's table (also the "has none" answer for entities that do not carry it) and handed out again while the entity's capabilities are valid and unchanged: the same answer without the walks.

**Idea:** Collections Of Optimizations (eeeabsmobs.singleCapabilityLookup), idea text only; ours removes both walks

With Collections Of Optimizations: COO's eeeabsmobs.singleCapabilityLookup makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** the four lookups of a mob 49.44 -> 17.46 ns (Core Ultra 9 285K, 25 other providers per entity); 93,671 asks identical, 69,108 shadow checks without a mismatch.

---

### eeeabsmobs_shake_scan_presence_gate

**Since:** 1.0.49 · **Target:** EEEAB's Mobs 0.98.1 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`EeeabsShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/EeeabsShakeGateMixin.java)

**EEEAB's Mobs: the camera-shake search walks no entity sections while nothing shakes.** Every frame EEEAB's Mobs looks for its camera-shake entities within 20 blocks of the player. vanilla_entity_class_count_layer now counts them; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera is moved exactly as before; while something shakes the screen the search runs in full.

**Idea:** Collections Of Optimizations (eeeabsmobs.cacheShakeScan), idea text only

With Collections Of Optimizations: COO's eeeabsmobs.cacheShakeScan makes the same change. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 430 ns and 328 bytes per frame with 300 mobs around, 26 ns and 72 bytes with the switch (Core Ultra 9 285K).
