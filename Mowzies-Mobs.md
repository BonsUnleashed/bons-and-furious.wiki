# Mowzie's Mobs

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 260-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Two controls for **Mowzie's Mobs 1.7.3** (mod id `mowziesmobs`): its capabilities are kept on the entity instead of being looked up three times per tick (since 1.0.46 with the value itself), and since 1.0.45 its camera-shake search walks no entity sections while nothing shakes. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`mowziesmobs_capability_handles`](#mowziesmobs_capability_handles) | Mowzie's Mobs 1.7.3 | BOTH | 1.0.28 | opt |
| [`mowziesmobs_shake_scan_presence_gate`](#mowziesmobs_shake_scan_presence_gate) | Mowzie's Mobs 1.7.3 | CLIENT | 1.0.45 | opt |

---

### mowziesmobs_capability_handles

**Since:** 1.0.28 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CapabilityHandlerLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityHandlerLookupMixin.java), [`CapabilityHandlerValueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityHandlerValueMixin.java), [`CapabilityProviderStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/CapabilityProviderStateAccessor.java), [`LivingEntityCapabilityHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/mowziesmobs/LivingEntityCapabilityHandlesMixin.java)

**Mowzie's Mobs capabilities kept on the entity.** Mowzie's Mobs asks every living entity for its frozen, living and ability capabilities three times per tick, and the client again per rendered entity, each time walking the entity's capability providers twice. The first answer is now kept on the entity with the provider set it came from, and handed out while the entity's capabilities are valid, the provider set is the same object and the answer has not been invalidated. That is the very object the walk returns. Since 1.0.46 the kept entry also holds the value itself, so Mowzie's whole lookup is answered from it (Mowzie's own checks still run first), and an ask that found nothing is kept as well: the ability capability, which only players have, no longer walks every mob's providers every tick. Mod entities with their own getCapability, and anything else, ask the entity as before. -Dbons_and_furious.mowziesmobsCapabilityHandles.values=false keeps the 1.0.28 form; ...mowziesmobsCapabilityHandles.shadow=true checks every answer against a real lookup (for testing).

**Measured:** on real classes with ModernFix's dispatcher and 25 providers per mob, 40.3 -> 12.0 ns per lookup (1.0.44's form: 32.1), with cold caches 252 -> 71 ns (1.0.44's form: no gain); 281,169 checks identical, shadow 107,515 checks, 0 mismatches (Ryzen 9 5900X).

**Fixed in 1.0.46.** From 1.0.28 to 1.0.42 one rule of this control did not cover every kept answer: an entity class whose own `getCapability` answers Mowzie's capabilities depending on its state could get a kept answer where Mowzie's Mobs would have asked again. No mod in the reference pack has such an entity class. Since 1.0.46 the rule covers every answer.

---

### mowziesmobs_shake_scan_presence_gate

**Since:** 1.0.45 · **Target:** Mowzie's Mobs 1.7.3 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`MowziesShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_shake_gate/MowziesShakeGateMixin.java)

**Mowzie's Mobs: the camera-shake search walks no entity sections while nothing shakes.** Every frame Mowzie's Mobs looks for its camera-shake entities within 20 blocks of the player. vanilla_entity_class_count_layer now counts them; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera is moved exactly as before.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option mowziesmobs.cacheCameraShakeScan changes the same search. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 471 ns and 792 bytes per frame with 300 mobs around, 14 ns and 72 bytes with the switch (Core Ultra 9 285K).
