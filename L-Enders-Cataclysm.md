# L_Ender's Cataclysm

> **Minecraft 1.20.1 / Forge:** this page documents that build and its measurements. For the separate 211-control Minecraft 1.21.1 port, see [[Minecraft 1.21.1 NeoForge]].

Thirteen controls for **L_Ender's Cataclysm 3.16** (mod id `cataclysm`), twelve of them added in 1.0.36. On both sides: capabilities are kept on the entity, area attacks and the Monstrous Helm look for targets only when they can act, and Coral Golems read their swim flag first. On the server: the leg probes of Clawdians and Ancient Remnants are skipped (only the client reads the leg heights), and the Leviathan's rift and the Netherite Monstrosities break blocks with less work. On the client: beams look for entities only on the server, the arm-pose event is built only when a listener can act, idle bosses skip their keyframe pass, shield layers reuse the pose just computed, item renderers are reused, and a fix lets the lightning and sound caches release old worlds. Its models are drawn with [[Lionfish API]], which has two more controls for them. Since 1.0.45 its camera-shake search walks no entity sections while nothing shakes, and since 1.0.46 its capability lookups keep the value they found. Every switch checks the code it would change against the tested build; another build is left untouched with one `WARN` line (see [[How the patches are applied]]).

| Key | Target | Side | Since | Kind |
|---|---|---|---|---|
| [`cataclysm_area_attack_scans`](#cataclysm_area_attack_scans) | L_Ender's Cataclysm 3.16 | BOTH | 1.0.36 | opt |
| [`cataclysm_beam_client_scans`](#cataclysm_beam_client_scans) | L_Ender's Cataclysm 3.16 | CLIENT | 1.0.36 | opt |
| [`cataclysm_boss_block_breaking`](#cataclysm_boss_block_breaking) | L_Ender's Cataclysm 3.16 | SERVER | 1.0.36 | opt |
| [`cataclysm_capability_handles`](#cataclysm_capability_handles) | L_Ender's Cataclysm 3.16 | BOTH | 1.0.36 | opt |
| [`cataclysm_client_leaks`](#cataclysm_client_leaks) | L_Ender's Cataclysm 3.16 | CLIENT | 1.0.36 | fix |
| [`cataclysm_coral_swim_checks`](#cataclysm_coral_swim_checks) | L_Ender's Cataclysm 3.16 | BOTH | 1.0.36 | opt |
| [`cataclysm_helm_scan`](#cataclysm_helm_scan) | L_Ender's Cataclysm 3.16 | BOTH | 1.0.36 | opt |
| [`cataclysm_idle_animate_skip`](#cataclysm_idle_animate_skip) | L_Ender's Cataclysm 3.16 | CLIENT | 1.0.36 | opt |
| [`cataclysm_item_renderer_reuse`](#cataclysm_item_renderer_reuse) | L_Ender's Cataclysm 3.16 | CLIENT | 1.0.36 | opt |
| [`cataclysm_pose_hand_events`](#cataclysm_pose_hand_events) | L_Ender's Cataclysm 3.16 | CLIENT | 1.0.36 | opt |
| [`cataclysm_server_leg_solver`](#cataclysm_server_leg_solver) | L_Ender's Cataclysm 3.16, Lionfish API 2.8 | SERVER | 1.0.36 | opt |
| [`cataclysm_shake_scan_presence_gate`](#cataclysm_shake_scan_presence_gate) | L_Ender's Cataclysm 3.16 | CLIENT | 1.0.45 | opt |
| [`cataclysm_shield_layer_pose`](#cataclysm_shield_layer_pose) | L_Ender's Cataclysm 3.16, Lionfish API 2.8 | CLIENT | 1.0.36 | opt |

---

### cataclysm_item_renderer_reuse

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CataclysmRendererMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/item_renderers/CataclysmRendererMixin.java)

**Cataclysm item renderer reuse.** Every draw of a Cataclysm item with a 3D model (weapons, shields, altars, ...) built a new item renderer: seven dummy block entities plus Cataclysm's skull models baked from the model set. The renderer only reads those skull models afterwards, so one renderer per item is now kept and reused on the render thread; it is dropped at every resource reload, so it always holds what a new one would bake. Same draw calls and pixels.

**Idea:** Collections Of Optimizations (cataclysm.shareItemRenderer), idea text only

**Measured:** the skull bake comes on top of the ~250-400 ns and 1.4 KB other sites spend per draw; proven from its code (it cannot be built outside the game); the in-game shadow check confirms it.

---

### cataclysm_capability_handles

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`ModCapabilitiesLookupMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/ModCapabilitiesLookupMixin.java), [`ModCapabilitiesValueMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/ModCapabilitiesValueMixin.java), [`CapabilityProviderTokenStateAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/CapabilityProviderTokenStateAccessor.java), [`LivingEntityTokenHandlesMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/LivingEntityTokenHandlesMixin.java)

**Cataclysm capabilities kept on the entity.** Cataclysm asks every living entity for its hook, charge and render-rush capabilities every tick on both sides, each time walking the entity's capability providers twice (0.29-0.74% of the integrated server thread, measured with ModernFix's faster capabilities). The first answer is now kept on the entity with the provider set it came from, in one table shared by every mod-private capability, and handed out while the entity's capabilities are valid, the provider set is the same object and the answer has not been invalidated: the very object the walk returns. Since 1.0.46 the kept entry also holds the value itself, so Cataclysm's whole lookup is answered from it (Cataclysm's own checks still run first), and an ask that found nothing is kept as well. Mod entities with their own getCapability, and anything else, ask the entity as before. -Dbons_and_furious.cataclysmCapabilityHandles.values=false keeps the 1.0.36 form; ...cataclysmCapabilityHandles.shadow=true checks every answer against a real lookup (for testing).

**Idea:** Collections Of Optimizations (cataclysm.cacheCapabilities), idea text only; shared token table and value form: ours

**Measured:** 1.0.46 on real classes with ModernFix's dispatcher and 25 providers per mob, 48.0 -> 23.2 ns per lookup (1.0.44's form: 31.9), with cold caches 327 -> 188 ns (1.0.44's form: 273); 281,169 checks identical, shadow 118,486 checks, 0 mismatches (Ryzen 9 5900X).

---

### cataclysm_area_attack_scans

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`SandstormScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/SandstormScanMixin.java), [`AshenBreathScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/AshenBreathScanMixin.java), [`EarthQuakeScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/EarthQuakeScanMixin.java), [`PhantomHalberdScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/PhantomHalberdScanMixin.java), [`VoidRuneScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/VoidRuneScanMixin.java)

**Cataclysm area attacks look for targets only when they can hurt.** Sandstorms, ashen breath, earthquakes, phantom halberds and void runes search for living entities every tick but can hurt them only on every 3rd or 5th tick; on the other ticks the code that walks the result only reads. On those ticks the search is not made. Attacks that look up their caster on the first hit keep searching until that lookup is settled.

**Idea:** Collections Of Optimizations (cataclysm.scanOnlyOnDamageTicks), idea text only; caster lookup rule: ours

**Measured:** 0.28-3.1 us -> 0.07-1.05 us per attack and tick with 11-43 mobs around; 30,000 cases identical (Ryzen 9 3900X).

---

### cataclysm_beam_client_scans

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`DeathLaserScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/DeathLaserScanMixin.java), [`MiniAbyssBlastScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/MiniAbyssBlastScanMixin.java)

**Cataclysm beams look for entities only on the server.** The death laser and the mini abyss blast collect every living entity along their beam every tick on both sides, but only the server uses that list. On the client the block trace (which places the beam's end and sparks) still runs and the entity search is skipped.

**Idea:** Collections Of Optimizations (cataclysm.skipClientBeamEntityScan), idea text only

**Measured:** 1.15-2.2 us -> 0.73-1.73 us per beam and client tick with 8-40 mobs near the beam; 8,000 cases identical (Ryzen 9 3900X).

---

### cataclysm_server_leg_solver

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16, Lionfish API 2.8 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`ClawdianLegsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/ClawdianLegsMixin.java), [`AncientRemnantLegsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/AncientRemnantLegsMixin.java), [`AncientAncientRemnantLegsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/AncientAncientRemnantLegsMixin.java)

**Cataclysm leg solvers only where legs are drawn.** Clawdians and both Ancient Remnants probe the ground under each leg every tick on both sides. The leg heights are read only by Cataclysm's client models (every reader in the pack checked), so the server no longer runs the probe.

**Idea:** Collections Of Optimizations (cataclysm.skipServerLegSolver), idea text only

**Measured:** 0.56-0.59 us (Clawdian) and 0.20 us (Remnants) -> 0.015 us per entity and server tick; 9,000 cases, the probe never changed anything but the legs (Ryzen 9 3900X).

---

### cataclysm_coral_swim_checks

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** BOTH · **Kind:** opt

**Mixins:** [`CoralGolemSwimMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/CoralGolemSwimMixin.java), [`CoralssusSwimMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/CoralssusSwimMixin.java)

**Coral golems read their swim flag first.** Every tick a Coral Golem or Coralssus asks the level for a collision check and then reads its own swim flag; when the flag already decides the answer (nearly every tick), the collision check is not asked. Same flag changes as before.

**Idea:** Collections Of Optimizations (cataclysm.swimCheckFirst), idea text only

**Measured:** 2.2-2.8 us -> 0.02 us per golem and tick; 80,000 cases identical (Ryzen 9 3900X).

---

### cataclysm_helm_scan

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** BOTH · **Kind:** opt

**Mixin:** [`MonstrousHelmScanMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/MonstrousHelmScanMixin.java)

**The Monstrous Helm looks around only when it triggers.** Every tick a Monstrous Helm collects the entities around its wearer but uses them only when the wearer is at half health or less and the helm is off cooldown. The same test now comes first and the collection is made only when it passes.

**Idea:** Collections Of Optimizations (cataclysm.lazyMonstrousHelmScan), idea text only

**Measured:** 0.20-0.44 us -> 0.04 us per wearer and tick with 8-40 mobs around; 20,000 cases identical (Ryzen 9 3900X).

---

### cataclysm_boss_block_breaking

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** SERVER · **Kind:** opt

**Mixins:** [`RiftBlockBreakingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/RiftBlockBreakingMixin.java), [`MonstrosityBlockBreakingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/MonstrosityBlockBreakingMixin.java), [`OldMonstrosityBlockBreakingMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm/OldMonstrosityBlockBreakingMixin.java)

**Leaner block breaking for the Leviathan's rift and the Netherite Monstrosities.** The Leviathan's dimensional rift reads 29,791 positions every tick it lives (block, block above, block entity); each block it reads was the "block above" of the step before. That read is reused while nothing could have changed the level in between, and no Monstrosity or rift loop asks for a block entity where the block is air (its test is false there). Same blocks broken in the same order with the same random draws. Only stale leftovers of an old chunk at air positions are no longer cleaned up by these loops.

**Idea:** Collections Of Optimizations (cataclysm.leanRiftBlockBreaking / leanMonstrosityBlockBreaking), idea text only

**Measured:** rift 1.26-1.41 ms -> 0.81-1.11 ms per tick, Monstrosity breaking 14-22% faster outside water; 640 calls with identical writes, falling blocks and random state (Ryzen 9 3900X).

---

### cataclysm_pose_hand_events

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CataclysmPoseHandSkipMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/CataclysmPoseHandSkipMixin.java)

**Cataclysm's arm-pose event only when a listener can act.** Cataclysm builds and posts an arm-pose event twice per humanoid model per frame. Its only listener in the pack moves the arms only while the entity uses an item with Annihilators or Immolators in both hands. While the bus holds only that listener and the entity is not using an item, the event is not built: posting it would change nothing. Any other listener on the bus, or an entity using an item, posts as before.

**Idea:** Collections Of Optimizations (cataclysm.skipIdleArmPoseEvent), idea text only; live listener check: ours

**Measured:** with citadel_pose_hand_events, 132.3 ns, 176 B -> 67.7 ns, 48 B per pair of arm poses; 60,001 checks identical, shadow 82,254 checks, 0 mismatches (Core Ultra 9 285K).

---

### cataclysm_idle_animate_skip

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`IgnisIdleAnimateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/IgnisIdleAnimateMixin.java), [`LeviathanIdleAnimateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/LeviathanIdleAnimateMixin.java), [`AncientRemnantIdleAnimateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/AncientRemnantIdleAnimateMixin.java), [`EnderGuardianIdleAnimateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/EnderGuardianIdleAnimateMixin.java), [`AmethystCrabIdleAnimateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/AmethystCrabIdleAnimateMixin.java)

**Idle Cataclysm bosses skip their keyframe pass.** The animate methods of Ignis, the Leviathan, the Ancient Remnant, the Ender Guardian and the Amethyst Crab are too large for the JIT and run interpreted every frame: 1,500 to 6,700 keyframe calls that all do nothing while the boss plays no attack (read from the bytecode: no writes, every animation constant made fresh). Right after the animator is reset, the rest of the method is skipped while no animation plays; idle movement after it is untouched.

**Idea:** Collections Of Optimizations (cataclysm.skipIdleAnimate), idea text only

**Measured:** idle animate 55.9 / 57.7 / 62.4 / 24.8 / 24.0 us -> 0.2-0.4 us per call; no change while attacking; 7,505 checks identical (Core Ultra 9 285K).

---

### cataclysm_shield_layer_pose

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16, Lionfish API 2.8 · **Side:** CLIENT · **Kind:** opt

**Mixins:** [`IgnisModelPoseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/IgnisModelPoseMixin.java), [`IgnisShieldLayerPoseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/IgnisShieldLayerPoseMixin.java), [`RevenantModelPoseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/RevenantModelPoseMixin.java), [`RevenantLayerPoseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/RevenantLayerPoseMixin.java), [`HarbingerModelPoseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/HarbingerModelPoseMixin.java), [`HarbingerShieldLayerPoseMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/HarbingerShieldLayerPoseMixin.java)

**Cataclysm shield layers reuse the pose just computed.** Every frame the Ignis and the Ignited Revenant are drawn, their shield layer poses a second copy of the model with the same arguments the renderer just used (for the Ignis that is its 56 KB animation code, run interpreted), and the powered Harbinger's shield layer poses the renderer's own model a second time. These poses depend only on the entity, the frame and those arguments, and nothing in between touches the renderer's model, so when the renderer's model was just posed for this entity with the same arguments, the layer copies that pose (or keeps it, for the Harbinger) instead.

**Idea:** Collections Of Optimizations (cataclysm.reuseLayerPose), idea text only; argument check and copy: ours

**Measured:** shield layer per frame: Ignis attacking 81.3 us -> 0.9 us, idle 4.3-4.8 -> 2.7-3.4 us; Harbinger 3.2-3.4 -> 0.15-0.9 us; Ignited Revenant attacking 2.3 -> 0.7 us, idle 2.5-2.8 us -> 1.2-3.5 us (noisy); 30,000 frames with bit-identical poses (Ryzen 9 3900X).

---

### cataclysm_client_leaks

**Since:** 1.0.36 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** CLIENT · **Kind:** fix

**Mixins:** [`ClientProxyLeakHooksMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/ClientProxyLeakHooksMixin.java), [`LightningRenderMapsMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/LightningRenderMapsMixin.java), [`SandstormSoundAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/SandstormSoundAccessor.java), [`ItemTickableSoundAccessor`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/cataclysm_client/ItemTickableSoundAccessor.java)

**Cataclysm's lightning and sound caches let go of old worlds.** Five lightning effects (Boltstrike, the death laser, Maledictus' circle, the Scylla's anchor and eye sparks) and the sandstorm / Meat Shredder sounds keep every entity they ever drew or played in client caches, and through those entities the world they were in, until the next resource reload. When an entity leaves the client world its entries are now dropped, and when the client world unloads the caches are cleared. Differences you could notice: a lightning entity that leaves view and comes back within seconds starts with fresh bolts, and after a world change a new storm never inherits an old storm's sound.

**Idea:** Collections Of Optimizations (cataclysm.pruneLightningRenders, cataclysm.sandstormSoundCleanup), idea text only

**Measured:** bug reproduced on the real classes: with the switch off the old world stays reachable after it unloads; with it on it is collected (Ryzen 9 3900X).

---

### cataclysm_shake_scan_presence_gate

**Since:** 1.0.45 · **Target:** L_Ender's Cataclysm 3.16 · **Side:** CLIENT · **Kind:** opt

**Mixin:** [`CataclysmShakeGateMixin`](https://github.com/BonsUnleashed/bons-and-furious/blob/main/src/bons/furious/mixin/client_shake_gate/CataclysmShakeGateMixin.java)

**Cataclysm: the camera-shake search walks no entity sections while nothing shakes.** Every frame Cataclysm looks for its screen-shake entities within 20 blocks of the player. vanilla_entity_class_count_layer now counts them; while the level holds none, the search is answered without walking the entity sections (see vanilla_entity_walk_skip). The camera is moved exactly as before; while a boss shakes the screen the search runs in full.

**Idea:** Collections Of Optimizations, idea text only

With Collections Of Optimizations (tested 5.1, client): its option cataclysm.cacheShakeScan changes the same search. While that option is on and COO's own mixin plugin applies its copy, this switch steps aside; otherwise this switch applies and leaves COO's copy out. One log line says which.

**Measured:** 474 ns and 792 bytes per frame with 300 mobs around, 14 ns and 72 bytes with the switch (Core Ultra 9 285K).
