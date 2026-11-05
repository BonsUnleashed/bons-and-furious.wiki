# Myths & Legends

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Myths & Legends 1.0.6 (0.0.8.8 for one control)** (mod id `mythsandlegends`), both client-side: the per-frame search for its screen-shake effect entities within 20 blocks of the player skips its walk over the entity sections while the level holds none of them, and the camera moves exactly as before. It works through [`vanilla_entity_class_count_layer`](Minecraft#vanilla_entity_class_count_layer). The second switch makes the same change for the older 0.0.8.8 build; only the one for the installed build applies. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mythsandlegends_legacy_shake_scan_presence_gate`](#mythsandlegends_legacy_shake_scan_presence_gate) | Myths & Legends 0.0.8.8 | CLIENT | 1.0.49 | opt |
| [`mythsandlegends_shake_scan_presence_gate`](#mythsandlegends_shake_scan_presence_gate) | Myths & Legends 1.0.6 | CLIENT | 1.0.49 | opt |

---

### mythsandlegends_shake_scan_presence_gate

**Since:** 1.0.49 · **Target:** Myths & Legends 1.0.6 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`MythsShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/MythsShakeGateMixin.java)

**Myths & Legends: the camera-shake search walks no entity sections while nothing shakes.** Every frame Myths & Legends looks for its screen-shake effect entities within 20 blocks of the player. vanilla_entity_class_count_layer now counts them; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera is moved exactly as before; while something shakes the screen the search runs in full. The older 0.0.8.8 build has its own switch below.

**Idea:** Collections Of Optimizations (mythsandlegends.cacheShakeScan), idea text only

**Measured:** 367 ns and 328 bytes per frame with 300 mobs around, 32 ns and 72 bytes with the switch (Core Ultra 9 285K).

---

### mythsandlegends_legacy_shake_scan_presence_gate

**Since:** 1.0.49 · **Target:** Myths & Legends 0.0.8.8 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`MythsLegacyShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/shake_gates_c49/MythsLegacyShakeGateMixin.java)

**Myths & Legends (0.0.8.8): the camera-shake search walks no entity sections while nothing shakes.** The same as mythsandlegends_shake_scan_presence_gate for the older 0.0.8.8 build, whose camera handler lives in another class (EventBusClientEvents). Each build lacks the other one's class, so only the switch for the installed build applies; the other one stands aside without a message.

**Idea:** Collections Of Optimizations (mythsandlegends.cacheShakeScan), idea text only

**Measured:** the same search and the same numbers as the 1.0.6 switch; the wrapped 0.0.8.8 handler differs from the original only at the wrapped call (offline, the 0.0.8.8 jar).
